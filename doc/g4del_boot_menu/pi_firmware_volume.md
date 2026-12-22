# PI firmware volumes in the G4DEL EDK2 payload

![Visual table of contents for PI firmware volumes in the G4DEL EDK2 payload](../images/cards/g4del_boot_menu-pi_firmware_volume.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The `DasharoPayloadPkg` payload is an EDK2 Platform Initialization (PI)
firmware image. Unlike coreboot's CBFS container, a PI firmware volume (FV)
is a byte container made of Firmware File System (FFS) files and sections.
The descriptor that builds the G4DEL FVs is
[`DasharoPayloadPkg.fdf`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/DasharoPayloadPkg.fdf),
and the component selection is in
[`DasharoPayloadPkg.dsc`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/DasharoPayloadPkg.dsc).

Official background: [UEFI PI Specification, Volume 3 — Firmware
Volumes](https://uefi.org/specs/PI/1.8A/V3_Code_Definitions.html), the
[EDK2 Build Specification](https://github.com/tianocore-docs/edk2-BuildSpecification),
and the [EDK2 DEC/DSC/FDF reference](https://github.com/tianocore-docs/edk2-BuildSpecification/releases).

## What a firmware volume contains

| PI object | Definition in this tree | Meaning |
| --- | --- | --- |
| Firmware Volume (FV) | [`MdePkg/Include/Pi/PiFirmwareVolume.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Pi/PiFirmwareVolume.h) | A contiguous block of flash/ROM with an `EFI_FIRMWARE_VOLUME_HEADER`, block map, and checksum. |
| FFS file | [`MdePkg/Include/Pi/PiFirmwareFile.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Pi/PiFirmwareFile.h) | A file header, type, attributes, size, state, and content sections. Types include freeform, PEIM, DXE driver, application, and raw. |
| Section | Same header | A typed chunk inside a file, such as PE32, UI name, dependency expression (`DXE_DEPEX` / `PEI_DEPEX`), compression, or raw data. |
| Protocol/PPI | [`MdePkg/Include/Pi/PiHob.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Pi/PiHob.h), [`MdePkg/Include/Uefi/UefiSpec.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Uefi/UefiSpec.h) | Interfaces installed by PEIMs/drivers on handles or via the PEI PPI database. |
| HOB | `PiHob.h` | A handoff block passed from PEI to DXE and later phases. |

A CBFS stage or payload stored inside coreboot's `COREBOOT` region is **not**
the same thing as a PI FV. Coreboot packages the built `UEFIPAYLOAD.fd` as one
CBFS payload item; EDK2 then discovers the PEIFV and DXEFV inside that PI
image.

## G4DEL payload image layout

The first line of the FDF defines the FD image and two FVs:

```text
[FD.UefiPayload]
BaseAddress = 0x800000
Size        = 0xE30000        # ~14.2 MiB payload FD
BlockSize   = 0x1000
0x00000000  | 0x090000        # PEIFV at +0x000000
FV = PEIFV
0x00090000  | 0xDA0000        # DXEFV at +0x090000
FV = DXEFV
```

`PEIFV` holds the early PEI modules; `DXEFV` holds the DXE core and drivers.
The payload is embedded in the coreboot `COREBOOT` CBFS region, not at the
SPI chip offset `0x800000`. The coreboot build controls where the CBFS
payload is placed; use `cbfstool layout -w` and `cbfstool print -r COREBOOT`
to see it.

## PEIFV module order

`DasharoPayloadPkg.fdf` documents a strict ordering dependency:

```text
1. SecCore
2. PeiMain
3. Pcd
4. SmmStorePei          -> produces gVariableFlashInfoHobGuid
5. FaultTolerantWritePei -> consumes gVariableFlashInfoHobGuid
6. BlSupportPei         -> consumes gEdkiiFaultTolerantWriteGuid
7. ReportStatusCodeRouterPei / StatusCodeHandlerPei
8. DxeIpl               -> dispatches DXE
9. FirmwarePerformancePei
```

The relative ordering is required because an earlier PEIM exposes the HOB/PPI
the later one consumes. Optional TPM, Opal, SATA-password, and other security
modules are conditional on the DSC feature flags. `SmmStorePei` and
`BlSupportPei` are G4DEL-specific Dasharo modules; `PeiMain` and `DxeIpl` are
standard `MdeModulePkg` components. See [SMMSTORE](smmstore.md) and
[PEI core](pei_core.md).

## DXEFV contents

The `APRIORI DXE` block forces the device-path, PCD, report-status, and
status-code-handler drivers to run before ordinary DXE dispatch. After
`MdeModulePkg/Core/Dxe/DxeMain.inf`, the FV includes:

- Platform policy and diagnostics: `DasharoPayloadPkg/BlSupportDxe`,
  `SmmStoreFvb`, `AcpiPlatformDxe`, `PlatformBootManagerLib`-backed BDS and
  `G4delDiagCommand` when Shell is built.
- Console/UI/input: `ConPlatformDxe`, `ConSplitterDxe`, `GraphicsConsoleDxe`,
  `TerminalDxe`, `Ps2KeyboardDxe`, `SerialDxe` (or `PciSioSerialDxe`), and the
  optional `CrScreenshotDxe`.
- Graphics: `GraphicsOutputDxe` or the platform GOP policy path, `LogoDxe`,
  and boot splash support.
- Storage: PCIe/NVMe/AHCI/SCSI/USB mass-storage stacks, FAT/exFAT/ext2/ext4
  filesystem drivers, and the SMMSTORE-backed variable/FVB drivers.
- Applications: `UiApp`, `BootManagerMenuApp`, `FrontPage`, optional APU
  configuration UI, and the UEFI Shell/dynamic commands.
- Security/ACPI/PCI/network/TPM/capsule modules as enabled by the DSC.

## How the FDF, DSC, and build outputs relate

| File | Role |
| --- | --- |
| `DasharoPayloadPkg.dsc` | Selects libraries, PCDs, compiler flags, and the `[Components]` list. It defines feature defaults such as `SHELL_TYPE`, `USE_PLATFORM_GOP`, `LOAD_OPTION_ROMS`, and the boot timeout. |
| `DasharoPayloadPkg.dec` | Declares package GUIDs, token space, and public PCDs. |
| `DasharoPayloadPkg.fdf` | Turns selected DSC modules into FFS files inside `PEIFV` and `DXEFV`, adds APRIORI dependencies and optional binary files. |
| `payloads/external/edk2/Makefile` | Invokes the EDK2 build, passes coreboot's PCDs (serial, graphics, boot timeout), and installs `UEFIPAYLOAD.fd` for coreboot. |
| `build/UEFIPAYLOAD.fd` | Built payload FD; local artifact and not tracked. |

Build and inspect:

```sh
cd /home/uefi/workspace/uefi_coreboot
make -j"$(nproc)"
ls -l build/UEFIPAYLOAD.fd build/util/cbfstool/cbfstool
build/util/cbfstool/cbfstool build/coreboot.rom print -r COREBOOT | \
  grep -E 'fallback/payload|fsp.*bin|build_info'
```

To inspect the PI volumes themselves, use UEFIExtract in a clean temporary
directory (see [BIOS inspection](bios_inspection.md)); do not confuse the
outer CBFS payload file with the internal PEIFV/DXEFV. The EDK2 build log and
the FDF are the authoritative mapping of module to FV.

## Source and specification links

- [PI 1.8 specification](https://uefi.org/specs/PI/1.8A/)
- [EDK2 `PiFirmwareVolume.h`](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Pi/PiFirmwareVolume.h)
- [EDK2 `PiFirmwareFile.h`](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Pi/PiFirmwareFile.h)
- [EDK2 `PiHob.h`](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Pi/PiHob.h)
- [DasharoPayloadPkg.fdf](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
- [DasharoPayloadPkg.dsc](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/DasharoPayloadPkg.dsc)

## Related pages

- [UEFI concepts](uefi_concepts.md)
- [SEC core](sec_core.md)
- [PEI core](pei_core.md)
- [HOB](hob.md)
- [DXE core](dxe_core.md)
- [EDK2 packages](edk2_packages.md)
- [BIOS inspection](bios_inspection.md)
