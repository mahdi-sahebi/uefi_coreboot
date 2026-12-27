# UEFI concepts behind the G4DEL payload

![Visual table of contents for UEFI concepts behind the G4DEL payload](g4del_boot_menu-uefi_concepts.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The Gooxi G4DEL image boots coreboot first and then starts a custom
Dasharo/EDK2 UEFI payload. The payload is an EDK2 build based on
`DasharoPayloadPkg`, not a complete replacement for coreboot's early
initialization. Read [Coreboot initialization](../03_coreboot_initialization/coreboot_initialization.md)
and [FSP](../05_fsp/fsp.md) first for the CPU reset, temporary RAM, and DRAM init that
happen before this payload chapter. This page explains the UEFI and Platform
Initialization (PI) concepts needed to read the rest of the G4DEL
documentation, and maps each concept to the source in this checkout.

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
flowchart TB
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

The chart is vertical so the labels stay readable. Code links for each stage
are below.

## Code links for each flow stage

- **Reset vector** — x86 entry and switch to protected mode:
  [`src/cpu/x86/reset16.S`](../../src/cpu/x86/reset16.S) and
  [`src/cpu/x86/entry16.S`](../../src/cpu/x86/entry16.S).
- **Bootblock** — common boot order in
  [`src/lib/bootblock.c`](../../src/lib/bootblock.c), SoC setup in
  [`src/soc/intel/xeon_sp/bootblock.c`](../../src/soc/intel/xeon_sp/bootblock.c),
  and G4DEL LPC/serial setup in
  [`src/mainboard/gooxi/g4del/bootblock.c`](../../src/mainboard/gooxi/g4del/bootblock.c).
- **Romstage + FSP-M** — G4DEL memory UPDs in
  [`src/mainboard/gooxi/g4del/romstage.c`](../../src/mainboard/gooxi/g4del/romstage.c),
  SPR romstage in
  [`src/soc/intel/xeon_sp/spr/romstage.c`](../../src/soc/intel/xeon_sp/spr/romstage.c),
  and the FSP-M call in
  [`src/drivers/intel/fsp2_0/memory_init.c`](../../src/drivers/intel/fsp2_0/memory_init.c).
- **Ramstage + FSP-S** — G4DEL diagnostics in
  [`src/mainboard/gooxi/g4del/ramstage.c`](../../src/mainboard/gooxi/g4del/ramstage.c),
  SPR chip init in
  [`src/soc/intel/xeon_sp/spr/chip.c`](../../src/soc/intel/xeon_sp/spr/chip.c),
  and the FSP-S wrapper in
  [`src/drivers/intel/fsp2_0/silicon_init.c`](../../src/drivers/intel/fsp2_0/silicon_init.c).
- **Coreboot table + CBMEM** — table writer in
  [`src/lib/coreboot_table.c`](../../src/lib/coreboot_table.c), allocator in
  [`src/lib/imd_cbmem.c`](../../src/lib/imd_cbmem.c) (the allocator is split
  here; this checkout has no `src/lib/cbmem.c`), and the board ramstage in
  [`src/mainboard/gooxi/g4del/ramstage.c`](../../src/mainboard/gooxi/g4del/ramstage.c).
- **Payload load** — boot state in
  [`src/lib/hardwaremain.c`](../../src/lib/hardwaremain.c) and
  `payload_load()` / `payload_run()` in
  [`src/lib/prog_loaders.c`](../../src/lib/prog_loaders.c).
- **Payload entry + HOBs** — coreboot table parser in
  [`CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c)
  and HOB producer in
  [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c).
- **DXE core** — entry and dispatcher in
  [`DxeMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Dxe/DxeMain/DxeMain.c).
- **BDS** — generic entry in
  [`BdsEntry.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Universal/BdsDxe/BdsEntry.c)
  and G4DEL policy in
  [`PlatformBootManager.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c).
- **OS loader** — no coreboot code runs after the payload jump. The handoff
  boundary is `payload_run()` in
  [`src/lib/prog_loaders.c`](../../src/lib/prog_loaders.c); the selected UEFI
  application and OS loader are started by EDK2 BDS.

This split matters when reading logs. A message from coreboot happens before
UEFI services exist; a message from EDK2 happens after the handoff. The G4DEL
payload integration is pinned by coreboot Kconfig in
[`payloads/external/edk2/Kconfig`](../../payloads/external/edk2/Kconfig) and
described in the [current guide](../g4del_boot_menu/README.md) and
[build guide](../build.md).

## Where does `me.bin` fit?

`me.bin` is **not part of UEFI, EDK2, or the coreboot payload**. It is Intel
Management Engine firmware (also called CSE/CSME firmware) for the chipset's
separate management/security processor. Coreboot treats it as a board flash
input and places it in the Intel flash descriptor's `SI_ME` region before the
image is written to SPI flash. The ME processor can run independently of the
CPU reset-to-UEFI path described above, so `me.bin` is not loaded by SEC, PEI,
DXE, or BDS.

For G4DEL, the input is selected by `CONFIG_ME_BIN_PATH` in
[`configs/config.gooxi_g4del`](../../configs/config.gooxi_g4del). The build
inserts it with the Intel firmware rules in
[`src/southbridge/intel/common/firmware/Makefile.mk`](../../src/southbridge/intel/common/firmware/Makefile.mk),
using the `SI_ME` window declared by
[`src/mainboard/gooxi/g4del/board.fmd`](../../src/mainboard/gooxi/g4del/board.fmd).
The related descriptor and GbE inputs define the other protected regions; they
must remain consistent with the ME region and the board's factory image.

The ownership and boot boundary are therefore:

```text
me.bin -> SI_ME in SPI flash -> Intel CSE/ME processor

coreboot -> CPU/chipset initialization -> CBMEM/coreboot table
         -> EDK2 payload -> UEFI services -> BDS -> OS loader
```

The detailed blob layout, FPT/BPDT/CPD structures, provenance limits, and
inspection tools are documented in the [ME/CSE guide](me_cse/me_cse.md). In
particular, the tracked `me.bin` is a build input and does not by itself prove
that the G4DEL board's factory ME image, ME version, or security state is
correct.

## PI phases: SEC, PEI, DXE, and BDS

The PI specification divides firmware initialization into phases. The names
describe responsibilities, not a requirement that every firmware implement
every phase in the same way.

- **SEC (Security)**: the earliest phase after reset. It creates the initial
  execution environment and hands control onward. In this project the reset
  and early x86 environment are coreboot's bootblock/romstage, not a separate
  EDK2 SEC binary.
- **PEI (Pre-EFI Initialization)**: normally discovers permanent memory and
  produces a Hand-Off Block (HOB) list for the next phase. On G4DEL, coreboot's
  romstage and FSP-M have already initialized DRAM; G4DEL PEI establishes the
  EDK2 memory view, reserves its PEI ranges, and converts coreboot data into
  the HOBs EDK2 consumes.
- **DXE (Driver Execution Environment)**: has permanent memory, dispatches
  drivers, installs protocols, and provides UEFI boot and runtime services.
  This is the first full EDK2 execution environment in the payload. Its entry
  is implemented by
  [`MdeModulePkg/Core/Dxe/DxeMain/DxeMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Dxe/DxeMain/DxeMain.c).
- **BDS (Boot Device Selection)**: uses the DXE services to choose and start a
  boot option, run the platform boot manager, display the setup/boot UI, and
  fall back to the UEFI Shell. The EDK2 boot-manager driver is described in
  [`BdsDxe.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Universal/BdsDxe/BdsDxe.inf).

The sequence is the standard PI ordering. A coreboot payload starts directly
from an EDK2 payload entry that already runs in RAM; do not expect the full
EDK2 SEC/PEI firmware-volume boot path before DXE. The conversion of coreboot
data into HOBs is in the payload entry and `BlParseLib`/`CbParseLib` sources
referenced below.

## Why PEI and DXE appear to establish memory and ACPI again

They are consuming and republishing handoff data, not repeating coreboot's
hardware initialization:

| Layer | What actually happens on G4DEL | What it does not repeat |
| --- | --- | --- |
| Coreboot romstage + FSP-M | Trains DRAM, determines the physical memory map, and makes RAM usable | — this is the hardware memory initialization |
| Coreboot ramstage | Reserves CBMEM, enumerates devices, generates ACPI/SMBIOS tables, and publishes pointers in the coreboot table | — it creates the ACPI table bytes |
| EDK2 SEC/PEI payload entry | Reads the coreboot table and CBMEM, allocates the HOB list, creates resource/allocation HOBs, and calls `PeiServicesInstallPeiMemory()` for EDK2's allocator | It does not retrain DRAM or regenerate the ACPI AML |
| EDK2 DXE | Converts resource HOBs into the GCD/UEFI memory model, dispatches drivers, and installs the existing ACPI tables through `AcpiPlatformDxe` | It does not create a second independent ACPI design or initialize DRAM again |

### Memory has two meanings

- **Physical memory initialization:** FSP-M and coreboot configure the memory
  controller, train the DIMMs, and produce the usable/reserved ranges. This
  work must happen before the payload can run.
- **Firmware memory model:** PEI describes those already-working ranges with
  HOBs and selects a PEI allocation area. DXE turns the HOB attributes into
  GCD descriptors and later the EFI memory map. These structures are needed
  because EDK2 APIs cannot consume coreboot's `LB_TAG_MEMORY` records directly.

### ACPI has three representations

- **Generated table bytes:** coreboot builds DSDT/SSDT/FADT/MADT/MCFG and
  related tables from the board and PCH state.
- **Handoff pointer:** the coreboot table carries the RSDP/table address and
  size. PEI copies that information into `gUefiSystemTableInfoGuid` and the
  board PM/reset/ECAM values into `gUefiAcpiBoardInfoGuid`.
- **Installed OS interface:** DXE's `AcpiPlatformDxe` publishes the existing
  table set through the ACPI table protocol and EFI system table. The OS then
  reads the installed RSDP/XSDT; DXE is installing and exposing the tables,
  not regenerating the board's ACPI AML.

The handoff is therefore a format conversion and ownership change:

```text
coreboot/FSP hardware state
  → coreboot table + CBMEM + ACPI table bytes
  → PEI HOBs and PEI memory services
  → DXE GCD + ACPI table protocol + UEFI services
  → OS memory map and ACPI namespace
```

The G4DEL implementation is in EDK2 [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c),
[`CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c),
and [`AcpiPlatform.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/AcpiPlatformDxe/AcpiPlatform.c).
Coreboot's producer side is [`memory_init.c`](../../src/drivers/intel/fsp2_0/memory_init.c),
[`soc_acpi.c`](../../src/soc/intel/xeon_sp/spr/soc_acpi.c), and the
[`coreboot_table.c`](../../src/lib/coreboot_table.c) handoff builder.

## HOBs, coreboot tables, and CBMEM are three different carriers

### CBMEM subsection

CBMEM is the coreboot-owned memory area used for handoff records, console
buffers, tables, and other data shared with the payload. Continue with the
[CBMEM guide](cbmem.md) and the [Coreboot table + CBMEM guide](coreboot-table-cbmem.md)
for its allocator, tags, memory layout, and EDK2 translation.

These terms are easy to mix because all three pass data from early firmware to
later firmware.

| Carrier | Defined by | Lifetime and purpose |
| --- | --- | --- |
| coreboot tables | coreboot, tag-based binary records with an `LBIO` header | Built by coreboot ramstage; describe memory, consoles, framebuffer, FMAP, SMMSTORE, and other handoff data to the payload. |
| CBMEM | coreboot | A memory-resident allocator for coreboot's own structures, console ring, tables, logo, and payload data. The allocator is described in [CBMEM](cbmem.md). |
| HOB | PI specification | A memory list passed from an earlier firmware phase to a later one. Coreboot data is translated into HOBs for the EDK2 payload; drivers can consume them without knowing about coreboot tables. |

The EDK2 PI header
[`PiHob.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Pi/PiHob.h)
defines the HOB header and types, including handoff, memory allocation, GUID
extension, and firmware-volume HOBs (`EFI_HOB_TYPE_HANDOFF`,
`EFI_HOB_TYPE_MEMORY_ALLOCATION`, `EFI_HOB_TYPE_GUID_EXTENSION`, and
`EFI_HOB_TYPE_FV`). The payload's coreboot parser is
[`DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c),
with coreboot tag definitions in
[`DasharoPayloadPkg/Include/Coreboot.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Coreboot.h).
CBMEM tags and their conversion to the coreboot table are covered in
[CBMEM](cbmem.md).

## UEFI handles, protocols, and services

UEFI presents hardware and firmware features as objects reached through
handles. A handle is an opaque identifier; a protocol is an interface with a
GUID and a table of function pointers installed on one or more handles.

- **Protocol**: a named C interface, for example
  `EFI_GRAPHICS_OUTPUT_PROTOCOL` in
  [`GraphicsOutput.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Protocol/GraphicsOutput.h)
  or `EFI_FIRMWARE_VOLUME2_PROTOCOL` in
  [`FirmwareVolume2.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Protocol/FirmwareVolume2.h).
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
[`UefiSpec.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Uefi/UefiSpec.h).
In G4DEL terms, a protocol installed on an emulated storage or firmware-volume
handle is used by the boot manager and Shell; after the OS loader exits boot
services, the firmware is no longer the normal boot-services provider.

## Firmware volumes and FFS files

A firmware volume (FV) is a container of firmware files with metadata. A file
is described by a Firmware File System (FFS) header and has a file type. The
PI headers in this checkout define the volume header in
[`PiFirmwareVolume.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Pi/PiFirmwareVolume.h)
and file headers/types in
[`PiFirmwareFile.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Pi/PiFirmwareFile.h),
including raw, freeform, driver, and application file types
(`EFI_FV_FILETYPE_RAW`, `EFI_FV_FILETYPE_FREEFORM`, `EFI_FV_FILETYPE_DRIVER`,
and `EFI_FV_FILETYPE_APPLICATION`).

Two protocol families expose firmware volumes:

- `EFI_FIRMWARE_VOLUME2_PROTOCOL` reads files and sections out of an FV and is
  declared in
  [`FirmwareVolume2.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Protocol/FirmwareVolume2.h).
- `EFI_FIRMWARE_VOLUME_BLOCK_PROTOCOL` exposes an FV as a block device for
  reads, writes, and erase, and is declared in
  [`FirmwareVolumeBlock.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Protocol/FirmwareVolumeBlock.h).

The G4DEL variable store is the connection between the two worlds: the
coreboot `SMMSTORE` region is the flash backing storage, and the EDK2 side
wraps it in a firmware volume and uses `SmmStoreLib` to read and write blocks.
The details, including the UEFI variable-store header built by `EfiVarsLib`,
are on the [SMMSTORE page](smmstore/smmstore.md). Do not confuse the EDK2 FV wrapper
with coreboot's `COREBOOT(CBFS)` container: coreboot CBFS is not a PI FV.

## GOP, display, and the logo path

The Graphics Output Protocol (GOP) is the UEFI display abstraction. It is
defined as `EFI_GRAPHICS_OUTPUT_PROTOCOL` in
[`GraphicsOutput.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Protocol/GraphicsOutput.h)
and exposes a linear framebuffer mode, mode information, and a block-transfer
operation. A diagram of coreboot framebuffer handoff to GOP is in
[boot enablement](../g4del_boot_menu/boot_enablement.md#graphics-and-framebuffer).

In G4DEL, the payload receives the coreboot framebuffer information through
the coreboot table/CBMEM handoff. The EDK2 platform can then publish GOP and
let the logo module draw the UEFI boot logo. The logo source path used by
this board is the `BOOTSPLASH` region and coreboot-table logo record described
on the [boot splash page](../21_boot_splash/boot_splash.md); the EDK2 logo driver is
[`LogoDxe.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Logo/LogoDxe.inf)
with implementation in [`Logo.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Logo/Logo.c).
A source-level path proves the build can provide the image and protocol; it
does not prove that a particular monitor displayed it.

## BDS, boot manager, Shell, and OS handoff

BDS is where firmware becomes visibly interactive. The platform boot manager
collects boot options, applies timeouts and boot order, and may display a
front page or menu before calling `LoadImage()` and `StartImage()` on the
selected image.

| UEFI object | Role | Source in this checkout |
| --- | --- | --- |
| Boot options and boot order | Persistent policy for which image to try; exposed through UEFI variables. | Variable services are defined in [`UefiSpec.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Uefi/UefiSpec.h); variable backing is described in [SMMSTORE](smmstore/smmstore.md). |
| Loaded image | The image handle and entry point produced by `LoadImage()`; described by `EFI_LOADED_IMAGE_PROTOCOL`. | [`LoadedImage.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Protocol/LoadedImage.h) |
| Simple file system | Locates and reads files on a boot device. | [`SimpleFileSystem.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Protocol/SimpleFileSystem.h) |
| UEFI Shell | An EFI application used for diagnostics and manual boot commands. | Built from EDK2 ShellPkg when `CONFIG(EDK2_HAVE_EFI_SHELL)` is enabled; the G4DEL configuration defaults this on for `BOARD_ASROCK_SPC741D8` in [`payloads/external/edk2/Kconfig`](../../payloads/external/edk2/Kconfig). |
| Boot manager | Enumerates and dispatches boot options and the platform UI. | [`BdsDxe.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Universal/BdsDxe/BdsDxe.inf) |

The OS loader is itself a UEFI application. Until it calls
`ExitBootServices()` the firmware owns boot services and may show the menu or
Shell. A failure before that call can be a UEFI payload or policy problem; a
failure after it is an OS/loader or handoff problem. The G4DEL boot-enablement
notes separate those phases in [boot enablement](../g4del_boot_menu/boot_enablement.md).

## G4DEL-specific handoff map

The following table connects the generic concepts above to the concrete G4DEL
implementation. All rows are based on source, not on a fresh board capture.

| UEFI/PI concept | G4DEL implementation | Further reading |
| --- | --- | --- |
| UEFI payload identity | EDK2 `DasharoPayloadPkg`, built from the pinned external repository/branch configured in coreboot. | [Build guide](../build.md), [current guide](../g4del_boot_menu/README.md) |
| Coreboot-to-payload data | coreboot tables and CBMEM entries, parsed by `CbParseLib` and converted to HOBs. | [CBMEM](cbmem.md) |
| UEFI variable backing | SMMSTORE v2 backed by the 256 KiB preserved `SMMSTORE` region, wrapped as an FV for variables. | [SMMSTORE](smmstore/smmstore.md), [`board.fmd`](board_fmd/board_fmd_and_flash_layout.md) |
| Boot splash/logo | Coreboot packages `logo.bmp` in the `BOOTSPLASH` CBFS region and publishes it by coreboot-table tag; EDK2 logo support consumes it. | [Boot splash](../21_boot_splash/boot_splash.md) |
| Boot menu and Shell | EDK2 BDS menu/front page and Shell, controlled by the EDK2/Dasharo Kconfig options. | [Boot enablement](../g4del_boot_menu/boot_enablement.md), [menuconfig](../06_menuconfig/menuconfig.md) |
| Flash and ME inputs | 64 MiB image assembled from `board.fmd`, with IFD/ME/GbE preservation rules. | [Flash Descriptor](flash_descriptor/flash_descriptor.md), [board.fmd](board_fmd/board_fmd_and_flash_layout.md), [ME/CSE](me_cse/me_cse.md) |

## Reading boundary

This page describes concepts and source paths in the checked-out tree. It
does not assert that a freshly built image boots, that a display is detected,
or that the local factory-derived blobs match the board's actual SPI flash.
For current status and evidence limits, use the [current G4DEL guide](../g4del_boot_menu/README.md)
and [evidence page](../g4del_boot_menu/evidence_and_images.md).

## Source and specification links

- [UEFI Specification 2.10 (PDF)](https://uefi.org/sites/default/files/resources/UEFI_Spec_2_10_Aug29.pdf)
- [UEFI PI Specification 1.8 (PDF)](https://uefi.org/sites/default/files/resources/UEFI_PI_Spec_1_8_March3.pdf)
- [TianoCore EDK2 repository](https://github.com/tianocore/edk2)
- [coreboot payload documentation](https://doc.coreboot.org/payloads.html)
- [coreboot Kconfig guide](https://doc.coreboot.org/getting_started/kconfig.html)
- Local EDK2 platform description: [`DasharoPayloadPkg.dsc`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dsc)
- Local coreboot payload selection: [`payloads/external/edk2/Kconfig`](../../payloads/external/edk2/Kconfig)

---

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](../g4del_boot_menu/README.md) · [Glossary](../g4del_boot_menu/glossary.md) · [Evidence and images](../g4del_boot_menu/evidence_and_images.md) · [Commit audit](../g4del_boot_menu/commit_audit.md)
