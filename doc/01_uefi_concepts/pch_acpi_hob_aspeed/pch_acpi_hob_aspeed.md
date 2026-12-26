# PCH, ACPI, HOB, and ASPEED communication

![Visual table of contents for PCH, ACPI, HOB, and ASPEED communication](g4del_boot_menu-pch_acpi_hob_aspeed.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This page follows one chain from the PCH to the BMC/ASPEED side and then into
EDK2: the PCH LPC/eSPI link carries SuperIO I/O cycles, coreboot configures
the ASPEED SuperIO serial path, coreboot generates ACPI tables, and EDK2
converts those tables into HOBs for DXE and runtime services.

The dedicated [ASPEED AST2600 / G4DEL integration page](../aspeed/aspeed.md)
covers the hardware responsibilities, enablement, and practical inspection
commands. The narrow pages remain the reference for each topic:
[PCH](../pch/pch.md), [ACPI](../acpi/acpi.md), [HOB](../hob/hob.md),
[Boot enablement](../../g4del_boot_menu/boot_enablement.md), and [ME/CSE](../me_cse/me_cse.md).

## End-to-end chain

```mermaid
flowchart TD
    A["PCH LPC/eSPI decode<br/>DMI LPCIO registers + eSPI CS1"] --> B["ASPEED SuperIO at 0x2e/0x2f<br/>SUART1 at 0x2f8"]
    B --> C["coreboot serial console<br/>and IPMI KCS path"]
    A --> D["coreboot ramstage<br/>ACPI tables + coreboot table"]
    D --> E["EDK2 SEC<br/>early serial/VGA from coreboot table"]
    D --> F["EDK2 PEI<br/>BlSupportPei parses coreboot records"]
    F --> G["gUefiSystemTableInfoGuid<br/>ACPI/SMBIOS table addresses"]
    F --> H["gUefiAcpiBoardInfoGuid<br/>PM, reset, timer, MCFG ECAM"]
    G --> I["AcpiPlatformDxe<br/>installs XSDT/RSDT tables"]
    H --> J["AcpiTimerLib + ResetSystemLib<br/>PCIe ECAM libraries"]
    B --> K["EDK2 BDS<br/>Pnp16550 COM1/COM2 console"]
```

## PCH LPC/eSPI to the ASPEED SuperIO

G4DEL uses the PCH LPC/eSPI controller to reach the ASPEED BMC/SuperIO. The
first board-specific setup is in
[`bootblock.c`](../../../src/mainboard/gooxi/g4del/bootblock.c):

- Lines 16–18 define DMI LPC I/O decode registers `0x2770`/`0x2774` and the
  SuperIO configuration port `0x2e`.
- Lines 26–35 open COM1 (`0x3f8`), COM2 (`0x2f8`), and the `0x2e/0x2f`
  SuperIO index/data window through PCR and the PCH LPC config registers.
- Line 36 also writes the decode enables to the eSPI chip-select-1 enable
  register.
- Lines 39–40 create `PNP_DEV(0x2e, AST2400_SUART1)` and call
  `aspeed_enable_serial()` with `CONFIG_TTYS0_BASE`.

The board device tree then describes the same SuperIO path:

| Field | Value | Source |
| --- | --- | --- |
| SuperIO chip | `superio/aspeed/ast2400` | [`devicetree.cb:8`](../../../src/mainboard/gooxi/g4del/devicetree.cb#L8) |
| Transfer mode | `use_espi = 1` | [`devicetree.cb:9`](../../../src/mainboard/gooxi/g4del/devicetree.cb#L9) |
| Serial function | `pnp 2e.2` | [`devicetree.cb:10`](../../../src/mainboard/gooxi/g4del/devicetree.cb#L10) |
| Serial base | `io 0x60 = 0x2f8` | [`devicetree.cb:11`](../../../src/mainboard/gooxi/g4del/devicetree.cb#L11) |
| IRQ | `irq 0x70 = 0x03` | [`devicetree.cb:12`](../../../src/mainboard/gooxi/g4del/devicetree.cb#L12) |
| IPMI KCS | `pnp ca2.0`, BMC I2C address `0x20`, timeout `60` | [`devicetree.cb:18-22`](../../../src/mainboard/gooxi/g4del/devicetree.cb#L18) |

[`src/superio/aspeed/common/early_serial.c`](../../../src/superio/aspeed/common/early_serial.c)
uses the ASPEED entry key `0xA5` twice and exit key `0xAA`; its
`aspeed_enable_serial()` at line 45 enables the selected UART and sets the
I/O base. The AST2400 code
([`src/superio/aspeed/ast2400/superio.c`](../../../src/superio/aspeed/ast2400/superio.c))
also handles `use_espi` at lines 19 and 92 and disables SUART3/SUART4 in that
mode.

The comments in `bootblock.c` say “AST2600”, while Kconfig selects
`SUPERIO_ASPEED_AST2400` and the code uses the AST2400 SUART1 binding. This is
a naming/source mismatch, not proof of the physical BMC part. The board also
selects `DRIVERS_ASPEED_AST2050` and `DRIVERS_ASPEED_AST_COMMON` for graphics.

## Serial and SOL path into EDK2

The current `.config` enables serial console and builds EDK2 for the same
UART base:

| Configuration | Observed value |
| --- | --- |
| `CONFIG_CONSOLE_SERIAL` | `y` |
| `CONFIG_UART_FOR_CONSOLE` | `1` |
| `CONFIG_TTYS0_BASE` | `0x2f8` |
| `CONFIG_TTYS0_BAUD` / `CONFIG_CONSOLE_SERIAL_115200` | `115200` |
| `CONFIG_TTYS0_LCS` | `3` (8 data bits, no parity, 1 stop bit) |
| `CONFIG_DRIVERS_UART_8250IO` | `y` |
| `CONFIG_EDK2_SERIAL_SUPPORT` | `y` |
| `CONFIG_EDK2_HAVE_2ND_UART` | `y` |

The build passes that path to EDK2 in two steps:

1. [`payloads/external/Makefile.mk:264`](../../../payloads/external/Makefile.mk#L264)
   sets `CONFIG_EDK2_SERIAL_ON_SUPERIO` from `CONFIG_DRIVERS_UART_8250IO`.
2. [`payloads/external/edk2/Makefile:48-54`](../../../payloads/external/edk2/Makefile#L48)
   adds `-D SOL_UART_BASE=$(CONFIG_TTYS0_BASE)`, serial-terminal flags, and
   `-D UART_ON_SUPERIO=TRUE` when that setting is `y`.

In [`DasharoPayloadPkg.dsc`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dsc)
the defaults `SOL_UART_BASE = 0x3f8` at line 44 and
`UART_ON_SUPERIO = FALSE` at line 59 are therefore overridden by the G4DEL
build. The PCDs become `PcdSerialOnSuperIo = TRUE` and
`PcdSerialRegisterBase = 0x2f8` (lines 554 and 617). The local build's
`UEFIPAYLOAD.txt` and build log record the same `UART_ON_SUPERIO=TRUE`,
`PcdSerialOnSuperIo=1`, and `PcdSerialRegisterBase=0x2f8` values.

There are two serial consumers before the full DXE console is ready:

- **SEC:** [`SecSerialPortLib.c:74`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/SecSerialPortLib/SecSerialPortLib.c#L74)
  reads `CB_TAG_SERIAL` from the coreboot table and copies its base, stride,
  and I/O-versus-MMIO type. The compile-time fallback is
  `SEC_UART_DEFAULT_BASE`, set from `SOL_UART_BASE`. It does not configure the
  baud rate; the source comment notes coreboot has already done that.
- **DXE/BDS:** `PlatformConsole.c` tests `PcdSerialOnSuperIo` at lines 257 and
  390. When true, it registers PnP 16550 COM1 and COM2 device paths at
  `0x2f8` through `RegisterUartConsole()`. The build also includes
  `PciSioSerialDxe.inf` and `SerialDxe.inf` under the SuperIO condition in
  the FDF.

No ASPEED-specific C driver exists under `DasharoPayloadPkg`. Coreboot talks
to the ASPEED SuperIO directly; EDK2 uses the generic 16550 serial path and
the PCD/device-path selection above. The IPMI KCS block at `0xca2` is a
separate BMC management path, not the serial console.

## ACPI tables from coreboot

Coreboot builds the ACPI tables on the board side. The DSDT includes the
SPR-SP uncore tables and the PCH table under `\_SB.PC00` in
[`dsdt.asl:22-29`](../../../src/mainboard/gooxi/g4del/dsdt.asl#L22). The ACPI
table set includes DSDT, SSDTs, MADT, FADT, FACS, and MCFG.

For power and reset, `soc_fill_fadt()` in
[`src/soc/intel/xeon_sp/spr/soc_acpi.c:37`](../../../src/soc/intel/xeon_sp/spr/soc_acpi.c#L37)
uses `ACPI_BASE_ADDRESS` as `pmbase` and fills:

- `pm_tmr_blk = pmbase + PM1_TMR`
- `pm2_cnt_blk = pmbase + PM2_CNT`
- extended PM I/O fields through `fill_fadt_extended_pm_io()`

The fixed FADT fields also carry the PM1 control/event/status blocks, GPE0
base, reset register, reset value, and MCFG ECAM entry. Coreboot publishes
the RSDP/ACPI table location in a coreboot table record for the payload.

## Coreboot table to EDK2 HOBs

SEC uses the coreboot table only for early serial and framebuffer setup. The
platform HOBs used by DXE come from PEI, after `BlSupportPei` parses the
coreboot records:

- `ParseSystemTable()` at
  [`BlSupportPei.c:1287`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c#L1287)
  reads the coreboot ACPI and SMBIOS table addresses. On success, line 1299
  creates `gUefiSystemTableInfoGuid` with `SYSTEM_TABLE_INFO`.
- `ParseAcpiInfo()` at line 328 reads the RSDP, scans RSDT and then XSDT for
  the FADT and MCFG table, and extracts the fields shown below.
- [`BlSupportPei.c:1353`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c#L1353)
  creates `gUefiAcpiBoardInfoGuid` with `ACPI_BOARD_INFO`.

| FADT/MCFG field | `ACPI_BOARD_INFO` field | Main consumer |
| --- | --- | --- |
| `Pm1aCntBlk` | `PmCtrlRegBase` | `ResetSystemLib` for S5 power-off |
| `Pm1aEvtBlk` | `PmEvtBase` | ACPI power/reset code |
| `Gpe0Blk + Gpe0BlkLen/2` | `PmGpeEnBase` | ACPI event handling |
| `PmTmrBlk` | `PmTimerRegBase` | `AcpiTimerLib` |
| `ResetReg.Address` / `ResetValue` | `ResetRegAddress` / `ResetValue` | `ResetSystemLib` |
| MCFG base address and bus span | `PcieBaseAddress` / `PcieBaseSize` | PCIe ECAM access libraries |

The structure is defined in
[`AcpiBoardInfoGuid.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Guid/AcpiBoardInfoGuid.h).
The consumers are [`AcpiTimerLib.c:56`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/AcpiTimerLib/AcpiTimerLib.c#L56),
[`ResetSystemLib.c:37`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/ResetSystemLib/ResetSystemLib.c#L37),
[`BasePciExpressLib/PciExpressLib.c:97`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/BasePciExpressLib/PciExpressLib.c#L97),
and
[`BasePciLibPciExpress/PciLib.c:77`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/BasePciLibPciExpress/PciLib.c#L77).

DXE then uses the HOBs:

- [`BlSupportDxe.c:249`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportDxe/BlSupportDxe.c#L249)
  finds `gUefiSystemTableInfoGuid` and installs the SMBIOS configuration
  table. Its graphics section also reads `gEfiGraphicsInfoHobGuid`.
- [`AcpiPlatformDxe/AcpiPlatform.c:479`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/AcpiPlatformDxe/AcpiPlatform.c#L479)
  finds `gUefiSystemTableInfoGuid`, installs tables from XSDT first, falls
  back to RSDT, and installs FACS/DSDT as required. It also registers
  EndOfDxe and ExitBootServices handling.
- `ResetSystemLib` writes the FADT reset register or PM1 control register for
  reset and S5 power-off. Wrong values here point back to the coreboot FADT
  and LPC/PM base configuration before changing EDK2.

For the full table and runtime details, use [ACPI](../acpi/acpi.md) and [HOB](../hob/hob.md).

## Verification boundary and quick checks

What is verified from source and local build:

- The LPC/eSPI decode values, AST2400 SuperIO binding, and `0x2f8` UART base
  are in the board and SoC source.
- The build enables `UART_ON_SUPERIO=TRUE` and `PcdSerialOnSuperIo=1`; the
  local UEFI payload map shows `PcdSerialRegisterBase=0x2f8`.
- `BlSupportPei` creates the two platform HOBs, and DXE consumers read them.
- `AcpiPlatformDxe` installs tables from XSDT/RSDT, and the reset/timer/PCIe
  libraries use the ACPI board HOB.

What still requires a board capture:

- That the PCH link really reaches the BMC/ASPEED at `0x2f8` and `0x2e/0x2f`
  on this board revision and firmware.
- That the serial/SOL path is continuous from coreboot through SEC, PEI,
  DXE, BDS, Shell, and an OS.
- The actual ACPI HOB values and whether the OS sees the same PM, reset, and
  ECAM resources.
- The real AST part and any vendor-specific BMC or IPMI behavior.

Useful inspection points:

- Coreboot serial log: check the board/SuperIO setup and whether control
  reaches `payload_load` and `payload_run`.
- UEFI Shell: `pci`, `devtree`, and `drivers` show enumerated LPC/SuperIO
  paths; `g4diag run acpi` checks the ACPI path.
- OS: inspect `/sys/firmware/acpi/tables` and `lspci -s 00:1f.0`; do not
  assume a source selection proves the live hardware route.

## Source links

- [`src/mainboard/gooxi/g4del/bootblock.c`](../../../src/mainboard/gooxi/g4del/bootblock.c)
- [`src/mainboard/gooxi/g4del/devicetree.cb`](../../../src/mainboard/gooxi/g4del/devicetree.cb)
- [`src/mainboard/gooxi/g4del/Kconfig`](../../../src/mainboard/gooxi/g4del/Kconfig)
- [`src/superio/aspeed/common/early_serial.c`](../../../src/superio/aspeed/common/early_serial.c)
- [`src/superio/aspeed/ast2400/superio.c`](../../../src/superio/aspeed/ast2400/superio.c)
- [`payloads/external/Makefile.mk`](../../../payloads/external/Makefile.mk)
- [`payloads/external/edk2/Makefile`](../../../payloads/external/edk2/Makefile)
- [`DasharoPayloadPkg.dsc`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dsc)
- [`SecSerialPortLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/SecSerialPortLib/SecSerialPortLib.c)
- [`PlatformConsole.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformConsole.c)
- [`src/mainboard/gooxi/g4del/dsdt.asl`](../../../src/mainboard/gooxi/g4del/dsdt.asl)
- [`src/soc/intel/xeon_sp/spr/soc_acpi.c`](../../../src/soc/intel/xeon_sp/spr/soc_acpi.c)
- [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c)
- [`BlSupportDxe.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportDxe/BlSupportDxe.c)
- [`AcpiPlatform.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/AcpiPlatformDxe/AcpiPlatform.c)
- [`AcpiBoardInfoGuid.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Guid/AcpiBoardInfoGuid.h)

## Related pages

- [PI platform initialization](../pi/platform_initialization/pi_platform_initialization.md)
- [Coreboot initialization](../../03_coreboot_initialization/coreboot_initialization.md)
- [PCH](../pch/pch.md)
- [ACPI](../acpi/acpi.md)
- [HOB](../hob/hob.md)
- [Boot enablement](../../g4del_boot_menu/boot_enablement.md)
- [ME/CSE](../me_cse/me_cse.md)
- [BIOS inspection](../../04_bios_inspection/bios_inspection.md)
