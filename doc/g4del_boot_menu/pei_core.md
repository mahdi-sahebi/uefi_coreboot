# PEI: memory discovery and handoff preparation

![Visual table of contents for PEI: memory discovery and handoff preparation](../images/cards/g4del_boot_menu-pei_core.png)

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

Source: [`SmmStorePei.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/SmmStorePei/SmmStorePei.c)

- Parses the coreboot SMMSTORE record using `ParseSMMSTOREInfo()`.
- Splits the SMMSTORE region into NVRAM variable, FTW working, and FTW spare
  ranges and publishes them in a `gVariableFlashInfoHobGuid` HOB, with a
  matching PPI for consumers.
- Validates `MmioAddress`, `BlockSize`, and `NumBlocks` before using the
  geometry; `FaultTolerantWritePei` consumes the HOB next.

The full data path is described in [SMMSTORE](smmstore.md).

### `FaultTolerantWritePei`

Standard `MdeModulePkg/Universal/FaultTolerantWritePei/FaultTolerantWritePei.inf`.
It consumes the variable-flash information produced by `SmmStorePei`, recovers
the fault-tolerant write state, and produces `gEdkiiFaultTolerantWriteGuid`.
`BlSupportPei` checks for this HOB before deciding whether to force default
settings.

### `BlSupportPei`

Source: [`BlSupportPei.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c)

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
[`CbParseLib.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c),
which checks the `LBIO`/`coreboot` header checksum and locates the full table
through the `CB_TAG_FORWARD` record if needed. `ParseMemoryInfo()` also
handles Intel FSP memory-map tables (`TBMS`/`IPCA` signatures) when present.

## PEI to DXE

`DxeIplPeim` is the last important PEIM in the FDF:

- It finds the `DXE_CORE` file in DXEFV.
- It locates/allocates DXE memory and builds the final HOB list from the PEI
  HOB list.
- It switches to the DXE core entry point and passes the HOB list and DXE
  services table.

The `PEIFV`/`DXEFV` boundary is therefore not a reset boundary: it is a
handoff inside one coreboot-loaded EDK2 payload. The next page covers the
HOB format and its G4DEL-specific records: [HOB](hob.md).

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
[BIOS inspection](bios_inspection.md).

## Source links

- [`PeiMain.inf`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdeModulePkg/Core/Pei/PeiMain.inf)
- [`DxeIpl.inf`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdeModulePkg/Core/DxeIplPeim/DxeIpl.inf)
- [`FaultTolerantWritePei.inf`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdeModulePkg/Universal/FaultTolerantWritePei/FaultTolerantWritePei.inf)
- [`SmmStorePei.inf`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/SmmStorePei/SmmStorePei.inf)
- [`BlSupportPei.inf`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/BlSupportPei/BlSupportPei.inf)
- [`CbParseLib.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c)
- [`DasharoPayloadPkg.fdf`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/DasharoPayloadPkg.fdf)

## Related pages

- [PI firmware volume](pi_firmware_volume.md)
- [SEC core](sec_core.md)
- [HOB](hob.md)
- [DXE core](dxe_core.md)
- [SMMSTORE](smmstore.md)
- [BIOS inspection](bios_inspection.md)
