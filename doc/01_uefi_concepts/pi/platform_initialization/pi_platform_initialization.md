# PI platform initialization: SEC, PEI, DXE, and BDS

![Visual table of contents for PI platform initialization: SEC, PEI, DXE, and BDS](g4del_boot_menu-pi_platform_initialization.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

On G4DEL, coreboot initializes the CPU, memory, and main hardware first.
It then loads the EDK2 `UEFIPAYLOAD.fd` and jumps into its SEC entry. Inside
that payload, the EDK2 PI flow runs SEC, PEI, DXE, and BDS before an operating
system loader can start.

This page connects the full path and names the exact source functions. It is
source/build analysis only. No successful reset-to-OS run is proven here.

## What “PI phase” means in EDK2

PI (Platform Initialization) is the staged firmware architecture that turns a
processor reset or bootloader jump into a UEFI environment. It is a sequence
of cooperating cores, not one function and not one package:

- **SEC** has the smallest environment. It establishes a temporary stack and
  reports the boot firmware volume and temporary RAM to PEI through
  [`EFI_SEC_PEI_HAND_OFF`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Pi/PiPeiCis.h).
- **PEI** owns early memory and dispatches PEIMs. It publishes PPIs and a
  **HOB list**, whose layout is defined in
  [`PiHob.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Pi/PiHob.h).
- **DXE IPL** is the bridge PEIM: it locates DXE Core, creates the permanent
  hand-off stack, and transfers the HOB list to DXE.
- **DXE** creates the UEFI Boot Services environment, installs protocols, and
  dispatches drivers. Its core interfaces are defined in
  [`PiDxeCis.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Pi/PiDxeCis.h).
- **BDS** is the boot-device-selection policy after DXE architectural
  services are ready. BDS is implemented by UEFI/EDK2 modules rather than
  being a separate PI core; its generic entry is
  [`BdsEntry()`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Universal/BdsDxe/BdsEntry.c).

The hand-off objects are the important boundaries: SEC passes a
`EFI_SEC_PEI_HAND_OFF`, PEI accumulates PPIs and HOBs, DXE consumes the HOB
list and installs UEFI protocols, and BDS consumes those protocols to select
the next boot application. A source file being present in the tree does not
mean it runs; the module must also be selected by the DSC and placed in an FV
by the FDF.

Related background: [UEFI concepts](../../uefi_concepts.md),
[PI firmware volume](../../pi/firmware_volume/pi_firmware_volume.md), [SEC core](../../../10_sec_core/sec_core.md),
[PEI core](../../../11_pei_core/pei_core.md), [DXE core](../../../12_dxe_core/dxe_core.md), [HOB](../../hob/hob.md), and
[Boot menu](../../../g4del_boot_menu/boot_menu.md).

## Phase overview

| Phase | Entry in this tree | Main job on G4DEL | Output used by the next phase |
| --- | --- | --- | --- |
| Coreboot handoff | `payload_load()` and `payload_run()` in `src/lib/prog_loaders.c` | Find, load, and jump to the CBFS payload; prepare the handoff argument | Loaded `UEFIPAYLOAD.fd` and payload entry argument |
| SEC | `SecEntry.nasm` → `SecStartup()` → `SecStartupPhase2()` | Temporary stack, early serial/VGA setup, library constructors, IDT, and locating PEI Core | `EFI_SEC_PEI_HAND_OFF` and temporary-RAM PPI list |
| PEI | `PeiCore()` and dispatched PEIMs | Establish PEI memory, parse coreboot tables, install resource/platform HOBs, and run variable/FTW support | HOB list, PEI memory information, and PPI state |
| DXE | `DxeMain()` after `DxeIpl` | Build GCD memory space, initialize services, dispatch DXE drivers, and install protocols/configuration tables | DXE services, ACPI/GOP/storage/console protocols, and boot options |
| BDS | `BdsEntry()` and `PlatformBootManagerLib` | Register console devices, build boot options, handle timeout/menu policy, and launch an OS loader or Shell | An application or OS loader selected from the boot policy |

## 1. Coreboot enters the payload

Coreboot's boot-state table puts `BS_PAYLOAD_LOAD` before `BS_PAYLOAD_BOOT`
in [`src/lib/hardwaremain.c`](../../../../src/lib/hardwaremain.c). The handlers are
short:

- `bs_payload_load()` calls `payload_load()`.
- `bs_payload_boot()` calls `payload_run()`.

`payload_load()` at
[`src/lib/prog_loaders.c:662`](../../../../src/lib/prog_loaders.c#L662) locates the
CBFS payload, maps it, and loads the Simple ELF (`CBFS_TYPE_SELF`) into RAM at
`payload_selfload()` line 689. If the payload type is unsupported or no entry
was loaded, it stops with an error rather than calling invalid code.

`payload_run()` at
[`src/lib/prog_loaders.c:1155`](../../../../src/lib/prog_loaders.c#L1155) performs
the final handoff. In the current tree it:

1. Calls `boot_successful()`, emits coreboot handoff markers, and records the
   jump timestamp.
2. Gets a HOB-list pointer from `fsp_get_hob_list()`, with a fallback to
   `cbmem_find(CBMEM_ID_HOB_POINTER)`.
3. Stops with `die()` if no HOB-list pointer exists.
4. Enters the payload at `prog_entry(payload)` and passes the saved
   HOB-list pointer as the argument.

The last point matters when reading older notes. SEC's early serial and VGA
helpers try to read this argument as a coreboot-table header and, if that
fails, scan low memory from `0x10` to `0xFF0` for a valid `LBIO` table. They
do not turn that argument into the main PI HOB list. PEI later reads the
coreboot tables through `CbParseLib`.

## 2. Firmware volumes and module order

[`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
puts the payload into the outer 16 MiB BIOS region. The EDK2 firmware-device
layout used by this build is:

| Region | Offset inside payload FD | Size | Contents |
| --- | ---: | ---: | --- |
| `PEIFV` | `0x00000000` | `0x00090000` | SEC core, PEI Core, PEI libraries/PEIMs, and `DxeIpl` |
| `DXEFV` | `0x00090000` | `0x00DA0000` | DXE Core, DXE drivers, BDS, Shell, and platform applications |

The meaningful PEI order is visible in the FDF:

1. `DasharoPayloadPkg/SecCore/SecCore.inf`
2. `MdeModulePkg/Core/Pei/PeiMain.inf`
3. `MdeModulePkg/Universal/PCD/Pei/Pcd.inf`
4. `DasharoPayloadPkg/SmmStorePei/SmmStorePei.inf`
5. `MdeModulePkg/Universal/FaultTolerantWritePei/FaultTolerantWritePei.inf`
6. `DasharoPayloadPkg/BlSupportPei/BlSupportPei.inf`
7. `MdeModulePkg/Core/DxeIplPeim/DxeIpl.inf`

The FDF comments state the dependency directly: SMMSTORE PEI publishes the
variable-flash-info HOB, Fault Tolerant Write consumes it, and BlSupportPei
consumes the FTW completion GUID. Moving or removing these modules changes
the data available to later PEI code. The physical FV format and file lookup
are explained in [PI firmware volume](../../pi/firmware_volume/pi_firmware_volume.md).

## 3. SEC: first payload code

The PEIFV starts with `SecCore.inf`. Because SEC has no ordinary C
`ENTRY_POINT` field, the image entry symbol is `_ModuleEntryPoint` in its
assembly source:
[`SecCore/Ia32/SecEntry.nasm`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/Ia32/SecEntry.nasm):

| Assembly step | Line | What it does |
| --- | ---: | --- |
| Read entry argument | 42 | Saves the bootloader argument from the incoming stack. |
| Install temporary stack | 47 | Uses `PcdPayloadStackTop` as the new stack top. |
| Push arguments | 52–67 | Passes the bootloader argument, payload FD base, stack base `BASE_512KB`, and stack size `SIZE_64KB`. |
| Enter C code | 72 | Calls `SecStartup()`. |

[`SecMain.c:77`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/SecMain.c#L77)
is `SecStartup()`. It performs these G4DEL-specific and standard steps:

- Configures early serial with `SecSerialPortConfigure()` and prints the
  coreboot/version banners.
- Configures early linear VGA text with
  `edkii_vga_configure_from_coreboot()`.
- Runs SEC library constructors and initializes the floating-point unit.
- Builds a temporary IDT in the temporary RAM area.
- Fills `EFI_SEC_PEI_HAND_OFF` with the boot FV base, temporary RAM base,
  PEI heap size, stack base, and stack size.
- Calls `InitializeDebugAgent()` with callback `SecStartupPhase2()`.

`SecStartupPhase2()` calls `FindAndReportEntryPoints()` in
[`FindPeiCore.c:234`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/FindPeiCore.c#L234)
and invokes the discovered `PeiCore()` entry from
[`PeiMain.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Pei/PeiMain.inf).
SEC also publishes the
temporary-RAM migration PPI, which re-bases the stack/heap when PEI moves out
of temporary RAM.

The early serial and VGA helpers are documented in
[PCH, ACPI, HOB, and ASPEED](../../pch_acpi_hob_aspeed/pch_acpi_hob_aspeed.md) and
[Boot enablement](../../../g4del_boot_menu/boot_enablement.md). Their `BootloaderParameter` handling is
not the same as the normal PEI HOB contract.

## 4. PEI: build memory and platform HOBs

PEI Core's entry is `PeiCore()` at
[`PeiMain.c:349`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Pei/PeiMain/PeiMain.c#L349).
It initializes memory services and creates the PEI HOB list with a handoff
information table. It then dispatches PEIMs from the discovered firmware
volumes. The detailed PEI flow is in [PEI core](../../../11_pei_core/pei_core.md).

G4DEL's main bridge from coreboot to PI is `BlSupportPei`:

- `ParseSystemTable()` reads the coreboot ACPI and SMBIOS table records.
- `BlSupportPei.c:1299` publishes `gUefiSystemTableInfoGuid`.
- `ParseAcpiInfo()` reads the FADT and MCFG to fill `ACPI_BOARD_INFO`.
- `BlSupportPei.c:1353` publishes `gUefiAcpiBoardInfoGuid`.
- Memory, graphics, SMMSTORE, variable-flash, TPM physical-presence, and
  performance records become additional HOBs. See [HOB](../../hob/hob.md) for the full
  table.

At the end of PEI, `DxeIpl` finds or loads the DXE Core, creates the final
handoff stack, and calls `HandOffToDxeCore()` at
[`DxeLoad.c:928`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/DxeIplPeim/DxeLoad.c#L928).

## 5. DXE: services, drivers, and tables

`DxeLoadCore()` is at
[`DxeLoad.c:537`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/DxeIplPeim/DxeLoad.c#L537).
It prepares the DXE environment and reaches `HandOffToDxeCore()`. The
architecture-specific function at
[`DxeHandoff.c:207`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/DxeIplPeim/DxeHandoff.c#L207)
prepares the new stack and uses `SwitchStack()` at line 348 to enter
`DxeCoreEntryPoint` with the final HOB list.

`DxeMain()` at
[`DxeMain.c:1328`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Dxe/DxeMain/DxeMain.c#L1328)
then:

1. Reads vector-handoff data from the incoming HOB list.
2. Calls `CoreInitializeMemoryServices()` and
   `CoreInitializeGcdServices()` to build the DXE memory map.
3. Installs the HOB list in the UEFI configuration table with
   `gEfiHobListGuid`.
4. Initializes events, the image service, and the DXE dispatcher.
5. Runs `CoreDispatcher()` at line 1709 so DXE drivers can install protocols.

Platform consumers include:

- `BlSupportDxe` at
  [`BlSupportDxe.c:249`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportDxe/BlSupportDxe.c#L249),
  which consumes `gUefiSystemTableInfoGuid` for SMBIOS and handles graphics
  PCDs.
- `AcpiPlatformDxe`, which consumes `gUefiSystemTableInfoGuid` at
  [`AcpiPlatform.c:479`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/AcpiPlatformDxe/AcpiPlatform.c#L479)
  and installs tables from XSDT first, then RSDT if needed.
- `AcpiTimerLib`, `ResetSystemLib`, and the PCIe libraries, which consume
  `gUefiAcpiBoardInfoGuid`.

The driver list and protocol model are covered in [DXE core](../../../12_dxe_core/dxe_core.md) and
[EDK2 packages](../../../13_edk2_packages/edk2_packages.md).

## 6. BDS: console, menu, and boot selection

After the architectural protocols are available, the DXE dispatcher calls
BDS through `gEfiBdsArchProtocolGuid`. `BdsEntry()` is at
[`BdsEntry.c:702`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Universal/BdsDxe/BdsEntry.c#L702).
Its main actions are:

- Call `PlatformBootManagerBeforeConsole()` at line 966.
- Call `PlatformBootManagerAfterConsole()` at line 1014. The G4DEL
  implementation registers UART console devices and builds boot options.
- Wait for the boot timeout. The wait callback is
  `PlatformBootManagerWaitCallback()` and the timeout event calls the
  platform callback every second.
- Look up the boot-manager menu at line 1077 and launch it or an ordinary
  boot option according to the platform policy.

G4DEL policy lives in
[`PlatformBootManager.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c):
`PlatformBootManagerBeforeConsole()` at line 1173,
`PlatformBootManagerAfterConsole()` at line 2298,
`PlatformBootManagerWaitCallback()` at line 2571, and
`PlatformBootManagerUnableToBoot()` at line 2622. Console device
registration is in
[`PlatformConsole.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformConsole.c).

The actual menu, countdown, hotkeys, Shell, and OS-selection behavior is on
[Boot menu](../../../g4del_boot_menu/boot_menu.md) and [UEFI Shell](../../../g4del_boot_menu/shell.md). Source flow does not
prove that the menu renders, keyboard input works, or an OS boots.

## Trace points and failure boundaries

Useful phase markers already present in the source include:

| Marker or path | Source area | What it tells you |
| --- | --- | --- |
| `[GX] ... payload_load` / `payload_run` | `src/lib/prog_loaders.c` | Coreboot found/loaded the payload and reached the jump. |
| `[EDK2-DIAG] CHECKPOINT SEC` | `SecCore/SecMain.c` | SEC received its arguments and entered C code. |
| `[GX-SEC]` | SEC serial/VGA helpers | Coreboot table, serial, or framebuffer setup problem. |
| `[GX-DXE] DXE entry` / `[GX-BDS]` | DXE Core and platform diagnostics | DXE entry, HOB handling, dispatcher, or BDS transition. |
| `Detected Acpi Table` / `PmCtrl` / `Reset` debug lines | `BlSupportPei.c` | The parsed coreboot ACPI values used to build HOBs. |
| `[Bds]BdsWait` | `BdsEntry.c` | BDS reached the timeout wait loop. |

An early stop before any SEC line points to the coreboot payload jump or the
payload image itself. SEC lines followed by silence can be an early
temporary-RAM, serial/VGA, or PEI-entry fault. DXE/BDS silence can be caused
by missing HOB data, a driver dependency, console setup, or boot-option
policy. Always compare the serial log with the exact local image hash.

## Source links

- [`src/lib/hardwaremain.c`](../../../../src/lib/hardwaremain.c)
- [`src/lib/prog_loaders.c`](../../../../src/lib/prog_loaders.c)
- [`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
- [`SecEntry.nasm`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/Ia32/SecEntry.nasm)
- [`SecMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/SecMain.c)
- [`FindPeiCore.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/FindPeiCore.c)
- [`PeiMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Pei/PeiMain/PeiMain.c)
- [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c)
- [`DxeLoad.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/DxeIplPeim/DxeLoad.c)
- [`DxeHandoff.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/DxeIplPeim/DxeHandoff.c)
- [`DxeMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Dxe/DxeMain/DxeMain.c)
- [`BdsEntry.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Universal/BdsDxe/BdsEntry.c)
- [`PlatformBootManager.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c)
- [`PlatformConsole.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformConsole.c)
- [UEFI PI Specification 1.8](https://uefi.org/specs/PI/1.8A/)

## Related pages

- [Coreboot initialization](../../../03_coreboot_initialization/coreboot_initialization.md)
- [PCH, ACPI, HOB, and ASPEED](../../pch_acpi_hob_aspeed/pch_acpi_hob_aspeed.md)
- [SEC core](../../../10_sec_core/sec_core.md)
- [PEI core](../../../11_pei_core/pei_core.md)
- [DXE core](../../../12_dxe_core/dxe_core.md)
- [HOB](../../hob/hob.md)
- [ACPI](../../acpi/acpi.md)
- [Boot menu](../../../g4del_boot_menu/boot_menu.md)
- [Evidence and images](../../../g4del_boot_menu/evidence_and_images.md)
