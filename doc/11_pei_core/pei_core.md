# PEI: memory discovery and handoff preparation

![Visual table of contents for PEI: memory discovery and handoff preparation](g4del_boot_menu-pei_core.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

PEI (Pre-EFI Initialization) runs after SEC and before DXE. Its job is to find
permanent RAM, set up a small PEI heap, dispatch PEIMs, and publish HOBs for
the DXE core. In `DasharoPayloadPkg`, the PEIFV starts with `PeiMain.inf`
followed by the G4DEL PEIMs required to parse the coreboot tables and variable
storage.

Reference: [UEFI PI Specification, Volume 1 — PEI](https://uefi.org/specs/PI/1.8A/V1_Overview.html)
and [PI Volume 2 — HOBs and PPI](https://uefi.org/specs/PI/1.8A/V2_Platform_Initialization.html).

## PEIFV dispatch sequence

The FDF comments make the ordering explicit:

```text
SecCore
PeiMain
Pcd
SmmStorePei
FaultTolerantWritePei
BlSupportPei
ReportStatusCodeRouterPei / StatusCodeHandlerPei
DxeIpl
FirmwarePerformancePei
```

`SEC` finds `PEI_CORE` (`PeiMain.inf`) by scanning the PEIFV for an
`EFI_FV_FILETYPE_PEI_CORE` file. `PeiMain` then discovers all firmware volumes,
loads PEIMs from the PEIFV, evaluates their dependency expressions, and calls
their entry points. `PeiCore` also builds the HOB list that is passed to DXE
through `DxeIpl`.

The early PEI heap and stack are the temporary RAM handed over by SEC. Later,
`BlSupportPei` locates usable conventional RAM from the coreboot memory map
and calls `PeiServicesInstallPeiMemory()`; PEI then migrates its heap/stack to
permanent memory via `SecTemporaryRamSupport()`.

## What the G4DEL PEIMs do

### `SmmStorePei`

Source: [`SmmStorePei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SmmStorePei/SmmStorePei.c)

- Parses the coreboot SMMSTORE record using `ParseSMMSTOREInfo()`.
- Splits the SMMSTORE region into NVRAM variable, FTW working, and FTW spare
  ranges and publishes them in a `gVariableFlashInfoHobGuid` HOB, with a
  matching PPI for consumers.
- Validates `MmioAddress`, `BlockSize`, and `NumBlocks` before using the
  geometry; `FaultTolerantWritePei` consumes the HOB next.

The full data path is described in [SMMSTORE](../01_uefi_concepts/smmstore/smmstore.md).

### `FaultTolerantWritePei`

Standard `MdeModulePkg/Universal/FaultTolerantWritePei/FaultTolerantWritePei.inf`.
It consumes the variable-flash information produced by `SmmStorePei`, recovers
the fault-tolerant write state, and produces `gEdkiiFaultTolerantWriteGuid`.
`BlSupportPei` checks for this HOB before deciding whether to force default
settings.

### `BlSupportPei`

Source: [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c)

This is the main coreboot-to-UEFI translation PEIM. It:

- Builds resource descriptor HOBs for conventional memory below 1 MiB, the
  VGA/MMIO hole (`0xA0000..0xFFFFF`), the local APIC range, and the high
  memory map returned by `ParseMemoryInfo()`.
- Picks a 64 MiB top-aligned region at the top of usable low memory as
  `PEI_MEM_SIZE` and installs it as PEI memory.
- Creates `gEfiMemoryTypeInformationGuid`, CPU, firmware-volume, graphics,
  SMMSTORE, TPM physical-presence, system-table, ACPI-board, firmware-
  performance, and capsule HOBs.
- Calls `PeiServicesSetBootMode()` with full configuration, default settings,
  or `BOOT_ON_FLASH_UPDATE` when capsules are detected.
- Masks the legacy 8259 PIC interrupts before handing off.
- Emits `[EDK2-DIAG]` and `[GX-...]` serial/VGA messages during each stage.

Representative HOB sources and consumers:

| HOB GUID | Produced by | Typical consumer |
| --- | --- | --- |
| `gVariableFlashInfoHobGuid` | `SmmStorePei` | `FaultTolerantWritePei`, variable drivers |
| `gEdkiiFaultTolerantWriteGuid` | `FaultTolerantWritePei` | `BlSupportPei`, FTW DXE |
| `gEfiMemoryTypeInformationGuid` | `BlSupportPei` | DXE memory-type accounting / boot manager |
| `gEfiGraphicsInfoHobGuid` | `BlSupportPei` via `ParseGfxInfo()` | `GraphicsOutputDxe` / GOP selection |
| `gEfiSmmStoreInfoHobGuid` | `BlSupportPei` | SMMSTORE DXE library |
| `gUefiSystemTableInfoGuid` | `BlSupportPei` | ACPI/SMBIOS platform setup |
| `gUefiAcpiBoardInfoGuid` | `BlSupportPei` | ACPI platform driver, reset/poweroff |
| `gEfiFirmwarePerformanceGuid` | `BlSupportPei` | Firmware performance tables |
| `gEfiTcgPhysicalPresenceInfoHobGuid` | `BlSupportPei` | TPM physical-presence services |
| `gEfiCapsuleGuid` / capsule HOBs | `BlSupportPei` | Capsule update / flash-update boot mode |

`BlSupportPei` obtains the coreboot table via
[`CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c),
which checks the `LBIO`/`coreboot` header checksum and locates the full table
through the `CB_TAG_FORWARD` record if needed. `ParseMemoryInfo()` also
handles Intel FSP memory-map tables (`TBMS`/`IPCA` signatures) when present.

## PEI problems addressed in DasharoPayloadPkg

### Coreboot memory ranges were mapped too simplistically

The original parser did not preserve the coreboot memory type and flags well
enough for PEI. Reserved, unusable, MMIO, firmware-device, and system-memory
ranges could be treated alike, causing inaccurate resource HOBs and unsafe
memory selection. Commit
[`2404b80f57f8`](https://github.com/mahdi-sahebi/uefi_edk2/commit/2404b80f57f8620219376a0ad9f5dd88eae28b63)
updated [`CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c)
to translate coreboot memory types and presence flags explicitly. The
corresponding [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c)
logic then emits the appropriate resource and allocation HOBs for RAM, MMIO,
firmware devices, and reserved ranges.

### Invalid PEI memory handoff could continue silently

Commit
[`93031d050506`](https://github.com/mahdi-sahebi/uefi_edk2/commit/93031d050506c7359cc719733b27c246429605c9)
changed `BlSupportPei` to check the result of `ParseMemoryInfo()`, reject a
low-memory map that cannot provide the configured `PEI_MEM_SIZE`, check the
return value from `PeiServicesInstallPeiMemory()`, and report the selected PEI
base and size. It also hardened SMMSTORE/FV geometry and graphics-HOB
allocation failures instead of relying only on `ASSERT`.

This makes the failure explicit with `EFI_OUT_OF_RESOURCES` or a diagnostic
message. It does not create RAM that coreboot did not report.

### Low memory was published as reserved instead of tested RAM

Linux/Kali later needs usable memory below 1 MiB for the real-mode trampoline.
The earlier PEI HOB described the range after the coreboot header as present
and initialized but omitted `EFI_RESOURCE_ATTRIBUTE_TESTED`; EDK2 GCD therefore
treated it as reserved. Commit
[`3164a9ddbbd3`](https://github.com/mahdi-sahebi/uefi_edk2/commit/3164a9ddbbd324b4e36f1b5976d2b343b3d29ae2)
kept the header page reserved and added `TESTED` to the remaining low-memory
resource HOB in [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c).

The source fix is verified, but a post-fix board boot still requires an EFI
`memmap -b` check and a Kali boot test.

### Invalid SMMSTORE geometry could reach FTW consumers

Commit
[`e202ffc01d`](https://github.com/mahdi-sahebi/uefi_edk2/commit/e202ffc01d8cea19a4efcb7178136605384012b2)
made [`SmmStorePei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SmmStorePei/SmmStorePei.c)
validate the MMIO base, block size/count, multiplication and address
overflows, minimum variable-store size, and the GUID HOB allocation before
publishing `gVariableFlashInfoHobGuid`. This prevents
`FaultTolerantWritePei` from consuming an invalid flash layout.

## PEI to DXE

`DxeIplPeim` is the last important PEIM in the FDF:

- It finds the `DXE_CORE` file in DXEFV.
- It locates/allocates DXE memory and builds the final HOB list from the PEI
  HOB list.
- It switches to the DXE core entry point and passes the HOB list and DXE
  services table.

The `PEIFV`/`DXEFV` boundary is therefore not a reset boundary: it is a
handoff inside one coreboot-loaded EDK2 payload. The next page covers the
HOB format and its G4DEL-specific records: [HOB](../01_uefi_concepts/hob/hob.md).

## How to observe PEI

```sh
# Capture the full serial log from reset, then search it for PEI markers.
grep -E '\[EDK2-DIAG\]|\[GX-|SEC|PEI|BLS|SMMSTORE' serial.log

# Coreboot's own console (separate from EDK2 serial output):
build/util/cbmem/cbmem -c
```

Useful serial checkpoints include `CHECKPOINT SEC entry`, `find PEI`, `BLS`
messages, `install PEI memory`, and `BlSupportPei complete`. The EDK2 output
does not automatically appear in `cbmem`; keep the serial capture for PEI
diagnostics. For a built ROM, inspect the payload FVs with `UEFIExtract` and
compare PEIM ordering in `DasharoPayloadPkg.fdf`; see
[BIOS inspection](../04_bios_inspection/bios_inspection.md).

## Source links

- [`PeiMain.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Pei/PeiMain.inf)
- [`DxeIpl.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/DxeIplPeim/DxeIpl.inf)
- [`FaultTolerantWritePei.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Universal/FaultTolerantWritePei/FaultTolerantWritePei.inf)
- [`SmmStorePei.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SmmStorePei/SmmStorePei.inf)
- [`BlSupportPei.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.inf)
- [`CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c)
- [`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf)

## Related pages

- [SEC versus PEI entry path](../10_sec_core/sec_pei_entry.md)
- [PI firmware volume](../01_uefi_concepts/pi/firmware_volume/pi_firmware_volume.md)
- [SEC core](../10_sec_core/sec_core.md)
- [HOB](../01_uefi_concepts/hob/hob.md)
- [DXE core](../12_dxe_core/dxe_core.md)
- [SMMSTORE](../01_uefi_concepts/smmstore/smmstore.md)
- [BIOS inspection](../04_bios_inspection/bios_inspection.md)

For the complete FDF-derived list and short responsibility of each always-listed
and conditional PEIM, see the [PEI module and PEIM inventory](drivers/README.md).
