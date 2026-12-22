# UEFI concepts behind the G4DEL payload

![Visual table of contents for UEFI concepts behind the G4DEL payload](../images/cards/g4del_boot_menu-uefi_concepts.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The Gooxi G4DEL image boots coreboot first and then starts a custom
Dasharo/EDK2 UEFI payload. The payload is an EDK2 build based on
`DasharoPayloadPkg`, not a complete replacement for coreboot's early
initialization. This page explains the UEFI and Platform Initialization (PI)
concepts needed to read the rest of the G4DEL documentation, and maps each
concept to the source in this checkout.

The high-level statements below follow the official [UEFI Specification
2.10](https://uefi.org/sites/default/files/resources/UEFI_Spec_2_10_Aug29.pdf),
[UEFI PI Specification 1.8](https://uefi.org/sites/default/files/resources/UEFI_PI_Spec_1_8_March3.pdf),
and the EDK2 headers cited inline. G4DEL behavior is supported by source
links; it is not a hardware observation.

## Coreboot and UEFI split the boot into two firmware worlds

Coreboot's job is limited and deliberately ends at handoff. It brings up the
CPU, memory, and enough silicon to locate and start a payload. The payload
then has the standard UEFI boot environment and starts the operating-system
loader or an EFI application.

| Stage | Owner in this image | What it does |
| --- | --- | --- |
| Reset/early init | coreboot bootblock and romstage (with FSP-M) | Starts from the reset vector, configures early silicon, brings up DRAM. |
| Main init | coreboot ramstage (with FSP-S) | Enumerates devices, writes ACPI/SMBIOS tables, builds the coreboot table and CBMEM. |
| Payload handoff | coreboot `payload_load` path | Places the EDK2 UEFI payload in memory and jumps to its entry point. |
| UEFI services and boot | EDK2 `DasharoPayloadPkg` | Builds HOBs from coreboot data, starts the DXE core, enumerates boot devices, shows the boot UI, and launches the OS loader or Shell. |
| OS | OS loader | Calls `ExitBootServices()` and owns the machine. |

```mermaid
flowchart LR
  R["Reset vector"] --> BB["coreboot bootblock"]
  BB --> RS["romstage + FSP-M\nDRAM init"]
  RS --> RM["ramstage + FSP-S\nsilicon, ACPI, tables"]
  RM --> CT["coreboot table + CBMEM\nframebuffer, SMMSTORE, logo"]
  CT --> PL["payload load\nEDK2 UEFI payload"]
  PL --> HOB["payload entry\nbuilds HOB list"]
  HOB --> DXE["DXE core\nprotocols, drivers"]
  DXE --> BDS["BDS\nboot manager, front page, Shell"]
  BDS --> OS["OS loader\nExitBootServices()"]
  subgraph CB["coreboot"]
    BB
    RS
    RM
    CT
  end
  subgraph UF["EDK2 / UEFI payload"]
    HOB
    DXE
    BDS
    OS
  end
```

This split matters when reading logs. A message from coreboot happens before
UEFI services exist; a message from EDK2 happens after the handoff. The G4DEL
payload integration is pinned by coreboot Kconfig in
[`payloads/external/edk2/Kconfig`](../../payloads/external/edk2/Kconfig) and
described in the [current guide](README.md) and
[build guide](../build.md).

## PI phases: SEC, PEI, DXE, and BDS

The PI specification divides firmware initialization into phases. The names
describe responsibilities, not a requirement that every firmware implement
every phase in the same way.

- **SEC (Security)**: the earliest phase after reset. It creates the initial
  execution environment and hands control onward. In this project the reset
  and early x86 environment are coreboot's bootblock/romstage, not a separate
  EDK2 SEC binary.
- **PEI (Pre-EFI Initialization)**: discovers and initializes permanent memory
  and produces a Hand-Off Block (HOB) list for the next phase. On G4DEL,
  coreboot's romstage and FSP-M perform this role for DRAM, and the payload
  entry converts coreboot table data into the HOBs EDK2 consumes.
- **DXE (Driver Execution Environment)**: has permanent memory, dispatches
  drivers, installs protocols, and provides UEFI boot and runtime services.
  This is the first full EDK2 execution environment in the payload. Its entry
  is implemented by
  [`MdeModulePkg/Core/Dxe/DxeMain/DxeMain.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdeModulePkg/Core/Dxe/DxeMain/DxeMain.c).
- **BDS (Boot Device Selection)**: uses the DXE services to choose and start a
  boot option, run the platform boot manager, display the setup/boot UI, and
  fall back to the UEFI Shell. The EDK2 boot-manager driver is described in
  [`BdsDxe.inf`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdeModulePkg/Universal/BdsDxe/BdsDxe.inf).

The sequence is the standard PI ordering. A coreboot payload starts directly
from an EDK2 payload entry that already runs in RAM; do not expect the full
EDK2 SEC/PEI firmware-volume boot path before DXE. The conversion of coreboot
data into HOBs is in the payload entry and `BlParseLib`/`CbParseLib` sources
referenced below.

## HOBs, coreboot tables, and CBMEM are three different carriers

These terms are easy to mix because all three pass data from early firmware to
later firmware.

| Carrier | Defined by | Lifetime and purpose |
| --- | --- | --- |
| coreboot tables | coreboot, tag-based binary records with an `LBIO` header | Built by coreboot ramstage; describe memory, consoles, framebuffer, FMAP, SMMSTORE, and other handoff data to the payload. |
| CBMEM | coreboot | A memory-resident allocator for coreboot's own structures, console ring, tables, logo, and payload data. The allocator is described in [CBMEM](cbmem.md). |
| HOB | PI specification | A memory list passed from an earlier firmware phase to a later one. Coreboot data is translated into HOBs for the EDK2 payload; drivers can consume them without knowing about coreboot tables. |

The EDK2 PI header
[`PiHob.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Pi/PiHob.h)
defines the HOB header and types, including handoff, memory allocation, GUID
extension, and firmware-volume HOBs (`EFI_HOB_TYPE_HANDOFF`,
`EFI_HOB_TYPE_MEMORY_ALLOCATION`, `EFI_HOB_TYPE_GUID_EXTENSION`, and
`EFI_HOB_TYPE_FV`). The payload's coreboot parser is
[`DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c),
with coreboot tag definitions in
[`DasharoPayloadPkg/Include/Coreboot.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Include/Coreboot.h).
CBMEM tags and their conversion to the coreboot table are covered in
[CBMEM](cbmem.md).

## UEFI handles, protocols, and services

UEFI presents hardware and firmware features as objects reached through
handles. A handle is an opaque identifier; a protocol is an interface with a
GUID and a table of function pointers installed on one or more handles.

- **Protocol**: a named C interface, for example
  `EFI_GRAPHICS_OUTPUT_PROTOCOL` in
  [`GraphicsOutput.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Protocol/GraphicsOutput.h)
  or `EFI_FIRMWARE_VOLUME2_PROTOCOL` in
  [`FirmwareVolume2.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Protocol/FirmwareVolume2.h).
  A protocol instance is installed on a handle and located with
  `LocateProtocol()` or `HandleProtocol()`.
- **Handle database**: drivers publish services on handles; later drivers and
  applications find them by protocol GUID. Handle-based discovery is why an
  EDK2 driver can consume a block device, GOP display, or variable-store
  backend without hard-coding the board.
- **Boot services**: available while firmware owns the platform, including
  memory allocation, protocol installation, image loading, and console I/O.
  They disappear when the OS loader calls `ExitBootServices()`.
- **Runtime services**: remain available after `ExitBootServices()`, for
  example variable access and reset. Their implementation must be safe after
  the OS has taken control.

The service tables and boot/runtime split are declared in
[`UefiSpec.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Uefi/UefiSpec.h).
In G4DEL terms, a protocol installed on an emulated storage or firmware-volume
handle is used by the boot manager and Shell; after the OS loader exits boot
services, the firmware is no longer the normal boot-services provider.

## Firmware volumes and FFS files

A firmware volume (FV) is a container of firmware files with metadata. A file
is described by a Firmware File System (FFS) header and has a file type. The
PI headers in this checkout define the volume header in
[`PiFirmwareVolume.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Pi/PiFirmwareVolume.h)
and file headers/types in
[`PiFirmwareFile.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Pi/PiFirmwareFile.h),
including raw, freeform, driver, and application file types
(`EFI_FV_FILETYPE_RAW`, `EFI_FV_FILETYPE_FREEFORM`, `EFI_FV_FILETYPE_DRIVER`,
and `EFI_FV_FILETYPE_APPLICATION`).

Two protocol families expose firmware volumes:

- `EFI_FIRMWARE_VOLUME2_PROTOCOL` reads files and sections out of an FV and is
  declared in
  [`FirmwareVolume2.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Protocol/FirmwareVolume2.h).
- `EFI_FIRMWARE_VOLUME_BLOCK_PROTOCOL` exposes an FV as a block device for
  reads, writes, and erase, and is declared in
  [`FirmwareVolumeBlock.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Protocol/FirmwareVolumeBlock.h).

The G4DEL variable store is the connection between the two worlds: the
coreboot `SMMSTORE` region is the flash backing storage, and the EDK2 side
wraps it in a firmware volume and uses `SmmStoreLib` to read and write blocks.
The details, including the UEFI variable-store header built by `EfiVarsLib`,
are on the [SMMSTORE page](smmstore.md). Do not confuse the EDK2 FV wrapper
with coreboot's `COREBOOT(CBFS)` container: coreboot CBFS is not a PI FV.

## GOP, display, and the logo path

The Graphics Output Protocol (GOP) is the UEFI display abstraction. It is
defined as `EFI_GRAPHICS_OUTPUT_PROTOCOL` in
[`GraphicsOutput.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Protocol/GraphicsOutput.h)
and exposes a linear framebuffer mode, mode information, and a block-transfer
operation. A diagram of coreboot framebuffer handoff to GOP is in
[boot enablement](boot_enablement.md#graphics-and-framebuffer).

In G4DEL, the payload receives the coreboot framebuffer information through
the coreboot table/CBMEM handoff. The EDK2 platform can then publish GOP and
let the logo module draw the UEFI boot logo. The logo source path used by
this board is the `BOOTSPLASH` region and coreboot-table logo record described
on the [boot splash page](boot_splash.md); the EDK2 logo driver is
[`LogoDxe.inf`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdeModulePkg/Logo/LogoDxe.inf)
with implementation in [`Logo.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdeModulePkg/Logo/Logo.c).
A source-level path proves the build can provide the image and protocol; it
does not prove that a particular monitor displayed it.

## BDS, boot manager, Shell, and OS handoff

BDS is where firmware becomes visibly interactive. The platform boot manager
collects boot options, applies timeouts and boot order, and may display a
front page or menu before calling `LoadImage()` and `StartImage()` on the
selected image.

| UEFI object | Role | Source in this checkout |
| --- | --- | --- |
| Boot options and boot order | Persistent policy for which image to try; exposed through UEFI variables. | Variable services are defined in [`UefiSpec.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Uefi/UefiSpec.h); variable backing is described in [SMMSTORE](smmstore.md). |
| Loaded image | The image handle and entry point produced by `LoadImage()`; described by `EFI_LOADED_IMAGE_PROTOCOL`. | [`LoadedImage.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Protocol/LoadedImage.h) |
| Simple file system | Locates and reads files on a boot device. | [`SimpleFileSystem.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Protocol/SimpleFileSystem.h) |
| UEFI Shell | An EFI application used for diagnostics and manual boot commands. | Built from EDK2 ShellPkg when `CONFIG(EDK2_HAVE_EFI_SHELL)` is enabled; the G4DEL configuration defaults this on for `BOARD_ASROCK_SPC741D8` in [`payloads/external/edk2/Kconfig`](../../payloads/external/edk2/Kconfig). |
| Boot manager | Enumerates and dispatches boot options and the platform UI. | [`BdsDxe.inf`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdeModulePkg/Universal/BdsDxe/BdsDxe.inf) |

The OS loader is itself a UEFI application. Until it calls
`ExitBootServices()` the firmware owns boot services and may show the menu or
Shell. A failure before that call can be a UEFI payload or policy problem; a
failure after it is an OS/loader or handoff problem. The G4DEL boot-enablement
notes separate those phases in [boot enablement](boot_enablement.md).

## G4DEL-specific handoff map

The following table connects the generic concepts above to the concrete G4DEL
implementation. All rows are based on source, not on a fresh board capture.

| UEFI/PI concept | G4DEL implementation | Further reading |
| --- | --- | --- |
| UEFI payload identity | EDK2 `DasharoPayloadPkg`, built from the pinned external repository/branch configured in coreboot. | [Build guide](../build.md), [current guide](README.md) |
| Coreboot-to-payload data | coreboot tables and CBMEM entries, parsed by `CbParseLib` and converted to HOBs. | [CBMEM](cbmem.md) |
| UEFI variable backing | SMMSTORE v2 backed by the 256 KiB preserved `SMMSTORE` region, wrapped as an FV for variables. | [SMMSTORE](smmstore.md), [`board.fmd`](board_fmd_and_flash_layout.md) |
| Boot splash/logo | Coreboot packages `logo.bmp` in the `BOOTSPLASH` CBFS region and publishes it by coreboot-table tag; EDK2 logo support consumes it. | [Boot splash](boot_splash.md) |
| Boot menu and Shell | EDK2 BDS menu/front page and Shell, controlled by the EDK2/Dasharo Kconfig options. | [Boot enablement](boot_enablement.md), [menuconfig](menuconfig.md) |
| Flash and ME inputs | 64 MiB image assembled from `board.fmd`, with IFD/ME/GbE preservation rules. | [Flash Descriptor](flash_descriptor.md), [board.fmd](board_fmd_and_flash_layout.md), [ME/CSE](me_cse.md) |

## Reading boundary

This page describes concepts and source paths in the checked-out tree. It
does not assert that a freshly built image boots, that a display is detected,
or that the local factory-derived blobs match the board's actual SPI flash.
For current status and evidence limits, use the [current G4DEL guide](README.md)
and [evidence page](evidence_and_images.md).

## Source and specification links

- [UEFI Specification 2.10 (PDF)](https://uefi.org/sites/default/files/resources/UEFI_Spec_2_10_Aug29.pdf)
- [UEFI PI Specification 1.8 (PDF)](https://uefi.org/sites/default/files/resources/UEFI_PI_Spec_1_8_March3.pdf)
- [TianoCore EDK2 repository](https://github.com/tianocore/edk2)
- [coreboot payload documentation](https://doc.coreboot.org/payloads.html)
- [coreboot Kconfig guide](https://doc.coreboot.org/getting_started/kconfig.html)
- Local EDK2 platform description: [`DasharoPayloadPkg.dsc`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/DasharoPayloadPkg.dsc)
- Local coreboot payload selection: [`payloads/external/edk2/Kconfig`](../../payloads/external/edk2/Kconfig)

---

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](README.md) · [Glossary](glossary.md) · [Evidence and images](evidence_and_images.md) · [Commit audit](commit_audit.md)
