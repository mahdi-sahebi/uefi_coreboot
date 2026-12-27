# ACPI: tables, power, and reset

![Visual table of contents for ACPI: tables, power, and reset](g4del_boot_menu-acpi.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

ACPI describes hardware and power-management interfaces to the operating
system. Coreboot generates the ACPI tables and publishes their addresses in
the coreboot table; the EDK2 payload copies/installs them so the OS can find
them. G4DEL is a dual-socket Sapphire Rapids (`spr`) Xeon platform with a
PCH, so the coreboot ACPI build includes both SPR-SP uncore/PCH tables and
common Intel PCH/sleep-state support.

Specification: [ACPI Specification 6.5](https://uefi.org/specs/ACPI/6.5/)
and [UEFI PI 1.8 ACPI table conventions](https://uefi.org/specs/PI/1.8A/V5_Table_Definitions.html).

## Short description

ACPI is the firmware-to-OS description of the machine. It tells the OS what
hardware exists, where it is, and which standard operations are available.
The items below have different jobs; they are not all power features:

- **Devices and buses:** describe CPUs, PCIe roots, USB, SATA, serial devices,
  and their addresses so the OS can match drivers to hardware.
- **Interrupts:** describe how a device signals the CPU, including interrupt
  controllers and routing. This lets the OS deliver a USB, storage, or network
  interrupt to the correct CPU handler.
- **Timers:** identify the PM timer and other clock sources. The OS uses them
  for timekeeping, scheduling, and timeout measurement; a timer is not a power
  state.
- **Memory mapped configuration:** the MCFG table gives PCIe ECAM base and
  size so software can access PCI configuration registers.
- **Power states:** describe sleep and wake behavior such as S0 working state,
  S3 suspend-to-RAM where supported, and S5 soft off. These are the ACPI
  features specifically concerned with power management.
- **Reset and shutdown:** the FADT supplies the reset register/value and PM1
  control information used to reset or power off the machine.
- **AML control methods:** DSDT/SSDT bytecode implements methods such as `_PTS`,
  `_WAK`, `_PRW`, and device `_STA`/`_CRS` descriptions. The OS evaluates these
  methods when it needs a device or sleep/wake operation.

On G4DEL, coreboot generates these tables and publishes their addresses in the
coreboot handoff. The EDK2 payload installs them through the EFI system table;
the OS then reads the RSDP/XSDT and evaluates the DSDT/SSDT AML. ACPI describes
and controls the platform after firmware initialization; it does not train
DRAM, replace the PCH, or run the ME/CSE firmware.

## Is ACPI responsible for reset and shutdown?

**ACPI defines the interface and the register values; it is not the complete
reset or shutdown implementation.** The actual write is performed by firmware
or the operating system through the hardware registers that ACPI describes.

| Operation | What ACPI supplies | Code that performs or prepares it on G4DEL |
| --- | --- | --- |
| Warm/system reset | FADT `ResetReg` address, access width, and `ResetValue` | EDK2 [`ResetSystemLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/ResetSystemLib/ResetSystemLib.c) writes the described reset register; coreboot builds the FADT in [`soc_acpi.c`](../../../src/soc/intel/xeon_sp/spr/soc_acpi.c) |
| Soft shutdown / S5 | FADT PM1 control block and the `_S5` sleep type encoded by the ACPI namespace | EDK2 `ResetSystemLib` writes `SLP_TYP_S5` and `SLP_EN` to PM1 control; the OS uses the same ACPI PM1 interface for a normal shutdown |
| Sleep and wake | `_Sx`/`_S5` definitions, `_PTS`, `_WAK`, wake sources such as `_PRW`, and PM event/GPE registers | The OS evaluates the AML methods; board AML is in [`platform.asl`](../../../src/mainboard/gooxi/g4del/acpi/platform.asl), while PCH PM registers are initialized by coreboot |
| Coreboot global reset | No ACPI table is required for this early/platform reset path | Coreboot uses [`spr/reset.c`](../../../src/soc/intel/xeon_sp/spr/reset.c) and its CSE/PMC reset helpers; this is separate from an OS ACPI reset request |

The data path is:

```text
coreboot soc_acpi.c
  → FADT fields + ACPI tables + coreboot ACPI record
  → BlSupportPei gUefiAcpiBoardInfoGuid HOB
  → EDK2 ResetSystemLib / AcpiTimerLib
  → reset register or PM1 control write
  → PCH hardware performs reset, S5, or wake transition
```

For reset, `ResetSystemLib` uses the FADT reset register when the table marks
one as valid. For shutdown, it uses the PM1 control base and the ACPI S5 sleep
type. The PCH performs the electrical transition after the register write;
ACPI does not itself toggle power rails. If reset or shutdown fails, inspect
the generated FADT values, the `gUefiAcpiBoardInfoGuid` HOB, and the EDK2
library's selected path before changing AML.

The main code path is [`dsdt.asl`](../../../src/mainboard/gooxi/g4del/dsdt.asl)
→ [`acpi/platform.asl`](../../../src/mainboard/gooxi/g4del/acpi/platform.asl)
plus the SPR/PCH includes → generated AML/tables → EDK2
[`AcpiPlatform.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/AcpiPlatformDxe/AcpiPlatform.c).
Use the [ACPI 6.5 specification](https://uefi.org/specs/ACPI/6.5/) for table,
namespace, sleep-state, and AML semantics; use the source links below for the
G4DEL-specific implementation.

## Coreboot side

The board enters ACPI through
[`src/mainboard/gooxi/g4del/Kconfig`](../../../src/mainboard/gooxi/g4del/Kconfig)
(`select HAVE_ACPI_TABLES`) and
[`dsdt.asl`](../../../src/mainboard/gooxi/g4del/dsdt.asl):

```asl
DefinitionBlock("dsdt.aml", "DSDT", ACPI_DSDT_REV_2, OEM_ID,
                ACPI_TABLE_CREATOR, 0x20110725)
{
    #include <acpi/dsdt_top.asl>
    #include "acpi/platform.asl"
    #include <soc/intel/common/block/acpi/acpi/globalnvs.asl>
    #include <cpu/intel/common/acpi/cpu.asl>
    #include <soc/intel/xeon_sp/spr/acpi/uncore.asl>
    Scope (\_SB.PC00) {
        #include <soc/intel/xeon_sp/spr/acpi/pch.asl>
    }
}
```

`acpi/platform.asl` adds `_SWS` wake sources, sleep-state methods, a Port 80
debug region (`0x80..0x81`), and currently minimal `_PTS`/`_WAK` methods.
The generated tables include DSDT, SSDTs, MADT, FADT, FACS, MCFG, and the
usual PCH/CPU devices. ACPI tables are board/firmware data, not Linux
Device Tree.

Useful static files and commands:

- [`src/mainboard/gooxi/g4del/dsdt.asl`](../../../src/mainboard/gooxi/g4del/dsdt.asl)
- [`src/mainboard/gooxi/g4del/acpi/platform.asl`](../../../src/mainboard/gooxi/g4del/acpi/platform.asl)
- `build/cbfstool build/coreboot.rom print` — locate ACPI/CBFS entries.
- `build/util/cbmem/cbmem -c` — check coreboot ACPI generation messages.
- `iasl -d build/dsdt.aml` (or the build's generated `.aml`) — disassemble
  for review; do not edit the generated binary.

## Passing tables to EDK2

| ACPI data | Coreboot-to-EDK2 carrier | EDK2 consumer | Purpose |
| --- | --- | --- | --- |
| XSDT/RSDT, DSDT, FACS, and companion tables | `gUefiSystemTableInfoGuid` from the coreboot table's ACPI record | `AcpiPlatformDxe`, ACPI table protocol drivers | Install the platform table set and follow XDSDT/DSDT plus XFirmwareCtrl/FirmwareCtrl |
| FADT timer, PM1 control/event/status, and reset registers | `gUefiAcpiBoardInfoGuid` from `ParseAcpiInfo()` | `AcpiTimerLib`, `ResetSystemLib` | Timer reads, reset writes, and S5 power-off |
| MCFG ECAM base and size | `gUefiAcpiBoardInfoGuid` | PCIe configuration libraries and PCI host bridge code | Optional firmware access to PCIe configuration space |
| BGRT | `BootGraphicsResourceTableDxe` after the graphics path supplies a logo | OS boot-graphics consumer | Describe the firmware splash image when one exists |

`BlSupportPei` supplies `gUefiSystemTableInfoGuid` from the coreboot RSDP
record (`ParseSystemTable()`), carrying the ACPI table base/size and SMBIOS
base/size. It also consumes the FADT through `ParseAcpiInfo()` and publishes
`gUefiAcpiBoardInfoGuid` with:

- FADT PM1 control/event/status-register bases
- PM timer base
- reset register address and reset value
- MCFG PCIe ECAM base and size

The ACPI board-info structure is in
[`AcpiBoardInfoGuid.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Guid/AcpiBoardInfoGuid.h).
`AcpiTimerLib`, `ResetSystemLib`, and the PCIe configuration libraries read
this HOB in DXE/runtime code; the HOB is therefore part of power-off, reset,
timer, and ECAM behavior, not just table enumeration.

`AcpiPlatformDxe`
([`AcpiPlatform.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/AcpiPlatformDxe/AcpiPlatform.c))
consumes `gUefiSystemTableInfoGuid` and installs tables from XSDT when
available, falling back to RSDT. For the FADT it follows XDSDT/DSDT and
XFirmwareCtrl/FirmwareCtrl to install FACS as well. It also registers
`AcpiEndOfDxeEvent` and an ExitBootServices notify callback for table/
hardware-signature handling. The DXE INF dependency is on
`gEfiAcpiTableProtocolGuid`, `gEfiAcpiSdtProtocolGuid`, and
`gEfiPciRootBridgeIoProtocolGuid`.

`BootGraphicsResourceTableDxe` adds BGRT when the graphics path provides a
logo; the splash/logo flow is documented in [Boot splash](../../21_boot_splash/boot_splash.md).

## Reset and power-off path

`ResetSystemLib`
([`ResetSystemLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/ResetSystemLib/ResetSystemLib.c))
uses the ACPI board-info HOB:

- reset writes the FADT reset register value (normally port `0xCF9`)
- power-off writes the PM1 control register (`PmCtrlRegBase`, typically the
  `0x604`/`0x1804` PCH ACPI base plus PM1_CNT offset) with the S5 sleep-type
  bits
- shutdown/reset requests from `BootManagerMenuApp` and setup reach this
  library through the standard EDK2 reset services

The actual register values come from the ACPI tables generated by coreboot;
if reset/poweroff is wrong, verify the FADT and the coreboot PCH LPC/PM base
configuration before changing EDK2 reset code.

## Runtime and OS-visible view

Linux reads the RSDP/ACPI tables exposed through the EFI system table and
`/sys/firmware/acpi/tables`. Common checks:

```sh
dmesg | grep -i -E 'ACPI|FADT|MADT|ECAM|MCFG'
ls /sys/firmware/acpi/tables
cat /sys/firmware/acpi/tables/FADT | od -Ax -tx1 | head
```

In the UEFI Shell, `acpidump` is not part of the default G4DEL build; use
`g4diag run acpi` for the G4DEL ACPI check and the UEFI Shell's `dmem`/
`mm` tools only for read-only inspection. See [BIOS inspection](../../04_bios_inspection/bios_inspection.md)
for tool locations.

## Bring-up caveats

The G4DEL board README records that an early coreboot log contained
socket and ACPI/VT-d assertions plus a missing TPM while still handing off to
EDK2. Those observations predate recent bring-up changes and require a fresh
reset-to-menu serial capture before being treated as current defects. Static
source inspection cannot prove that coreboot's ACPI tables are accepted by
EDK2 or the OS.

## Source links

- [ACPI 6.5 specification](https://uefi.org/specs/ACPI/6.5/)
- [UEFI 2.10 Runtime Services `ResetSystem()`](https://uefi.org/specs/UEFI/2.10/08_Services_Runtime_Services.html#reset-system)
- [`acpi_create_fadt()`](../../../src/acpi/acpi.c) and [`acpi_fadt_t`](../../../src/include/acpi/acpi.h)
- [`dsdt.asl`](../../../src/mainboard/gooxi/g4del/dsdt.asl)
- [`platform.asl`](../../../src/mainboard/gooxi/g4del/acpi/platform.asl)
- [`soc_acpi.c`](../../../src/soc/intel/xeon_sp/spr/soc_acpi.c) — G4DEL SPR FADT/PM timer fields
- [`spr/reset.c`](../../../src/soc/intel/xeon_sp/spr/reset.c) — coreboot global reset path
- [`AcpiPlatform.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/AcpiPlatformDxe/AcpiPlatform.c)
- [`AcpiBoardInfoGuid.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Guid/AcpiBoardInfoGuid.h)
- [`ResetSystemLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/ResetSystemLib/ResetSystemLib.c)
- [`UefiRuntimeLib.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Library/UefiRuntimeLib.h) — EDK2 wrapper for the UEFI `ResetSystem()` runtime service
- [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c)

## Related pages

- [HOB](../hob/hob.md)
- [DXE core](../../12_dxe_core/dxe_core.md)
- [PCH](../pch/pch.md)
- [PCH, ACPI, and ME/CSE comparison](../pch_acpi_me_comparison.md)
- [Boot splash](../../21_boot_splash/boot_splash.md)
- [OS startup diagnosis](../../g4del_os_startup.md)
- [Problems and fixes](../../g4del_boot_menu/bugs_and_fixes.md)
- [BIOS inspection](../../04_bios_inspection/bios_inspection.md)
