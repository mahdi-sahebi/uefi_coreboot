# ASPEED AST2600 and G4DEL integration

ASPEED devices are board-management and display controllers, not an EDK2
replacement for the Intel PCH. On G4DEL, the firmware uses the ASPEED side for
the Super I/O serial/SOL path, IPMI/BMC access, and VGA/framebuffer output.

## Important source-identification note

The G4DEL `bootblock.c` comments call the Super I/O device “AST2600”, but the
checked-in implementation binds the Super I/O to `superio/aspeed/ast2400`, and
Kconfig selects the `DRIVERS_ASPEED_AST2050` VGA driver. Therefore the source
proves the configured interfaces, but does not by itself prove the physical
ASPEED silicon revision. Confirm the board schematic, PCI ID, and BMC part
number before treating every AST2600 feature as available.

| Evidence | What it proves |
| --- | --- |
| [`bootblock.c`](../../../src/mainboard/gooxi/g4del/bootblock.c) | The intended board comment, PCH decode windows, and SUART1 setup. |
| [`devicetree.cb`](../../../src/mainboard/gooxi/g4del/devicetree.cb) | The actual `ast2400` Super I/O binding, eSPI mode, UART address, and IPMI node. |
| [`Kconfig`](../../../src/mainboard/gooxi/g4del/Kconfig) | The selected AST2400 Super I/O and AST2050-compatible VGA driver. |

## Hardware responsibilities

| Hardware/function | Role in the platform | Source evidence |
| --- | --- | --- |
| BMC/IPMI KCS | Management communication between the host and the BMC; the board declares a KCS device, BMC I2C address `0x20`, and a 60-second boot timeout. | [`devicetree.cb:17-22`](../../../src/mainboard/gooxi/g4del/devicetree.cb#L17) and [`src/drivers/ipmi`](../../../src/drivers/ipmi) |
| LPC/eSPI Super I/O | Carries configuration-port and UART I/O cycles from the Intel PCH to the ASPEED device. | [`bootblock.c`](../../../src/mainboard/gooxi/g4del/bootblock.c), [`ast2400/superio.c`](../../../src/superio/aspeed/ast2400/superio.c) |
| SUART1 / COM2 | Firmware console and the board's SOL route at I/O base `0x2f8`, IRQ 3. | [`devicetree.cb:10-13`](../../../src/mainboard/gooxi/g4del/devicetree.cb#L10), [`early_serial.c`](../../../src/superio/aspeed/common/early_serial.c) |
| VGA / framebuffer | ASPEED PCI VGA initialization, VGA memory reservation, text mode, or a generic linear framebuffer for the payload. | [`ast2050.c`](../../../src/drivers/aspeed/ast2050/ast2050.c), [`ramstage.c`](../../../src/mainboard/gooxi/g4del/ramstage.c) |
| KBC, GPIO, mailbox, ILPC2AHB | Functions supported by the checked-in AST2400 Super I/O driver. They are not evidence that every function is enabled on G4DEL. | [`ast2400/superio.c`](../../../src/superio/aspeed/ast2400/superio.c) |

The graphics driver also has a shared AST implementation for framebuffer
setup. Its EDID path uses the AST GPIO/I2C implementation; G4DEL's generic
`platform_i2c_transfer()` fallback deliberately returns `-1` because no generic
I2C bus is configured for that path. See [`ramstage.c`](../../../src/mainboard/gooxi/g4del/ramstage.c).

## How Coreboot enables it

Coreboot owns the early hardware setup. The sequence is:

1. `bootblock_mainboard_early_init()` opens the PCH LPC/eSPI decode windows for
   COM1, COM2, and the Super I/O index/data ports `0x2e/0x2f`.
2. It selects AST2400-compatible SUART1 and calls
   [`aspeed_enable_serial()`](../../../src/superio/aspeed/common/early_serial.c)
   with `CONFIG_TTYS0_BASE`.
3. The devicetree describes Super I/O function `pnp 2e.2` at `0x2f8`, enables
   eSPI mode, and declares the IPMI KCS device.
4. Kconfig selects the Super I/O and AST VGA driver. The AST VGA driver matches
   the ASPEED AST2050 PCI VGA ID, reserves VGA memory, and initializes text or
   linear framebuffer output during ramstage.
5. Coreboot exports the console/framebuffer and platform tables to the EDK2
   payload. The diagnostic code records detected ASPEED PCI functions with the
   `[GX-GFX]` log prefix.

The relevant board selections are in
[`src/mainboard/gooxi/g4del/Kconfig`](../../../src/mainboard/gooxi/g4del/Kconfig):
`SUPERIO_ASPEED_AST2400`, `DRIVERS_ASPEED_AST2050`, `CONSOLE_SERIAL`, and the
IPMI KCS symbols. The actual low-level Super I/O programming is shared by
[`early_serial.c`](../../../src/superio/aspeed/common/early_serial.c) and
[`ast2400/superio.c`](../../../src/superio/aspeed/ast2400/superio.c).

## What EDK2 does, and does not do

There is no ASPEED-specific driver under the G4DEL `DasharoPayloadPkg` for the
Super I/O. EDK2 receives the platform state after Coreboot's payload handoff:

- EDK2 uses the generic serial path, with the serial register base passed by
  [`payloads/external/edk2/Makefile`](../../../payloads/external/edk2/Makefile).
  For G4DEL, `SOL_UART_BASE` and
  `PcdSerialRegisterBase` are set from `CONFIG_TTYS0_BASE`; when the relevant
  Coreboot option is enabled, the build defines `UART_ON_SUPERIO`.
- The Coreboot-to-EDK2 build-variable mapping is in
  [`payloads/external/Makefile.mk`](../../../payloads/external/Makefile.mk),
  where `CONFIG_EDK2_SERIAL_ON_SUPERIO` is derived from the 8250 I/O driver and
  the generic framebuffer setting is passed to the EDK2 build.
- EDK2's PEI/DXE code consumes the Coreboot table, framebuffer information,
  ACPI, and other handoff records. It does not re-program the AST Super I/O as
  part of this board integration. See the existing
  [PCH/ACPI/HOB/ASPEED handoff page](../pch_acpi_hob_aspeed/pch_acpi_hob_aspeed.md).

In short: Coreboot initializes and exposes the ASPEED hardware; EDK2 consumes
the resulting serial/display/platform interfaces and runs the boot manager.

## Working with the hardware

For the documented G4DEL path, use the following checks:

- Coreboot serial/SOL: connect to the board's SOL route using `115200 8N1`;
  the configured UART is COM2 at `0x2f8`. Look for `[GX-CONFIG]`, `[GX-GFX]`,
  and `[GX-FMAP]` messages in the Coreboot log.
- UEFI Shell: use `pci` to find the ASPEED VGA function, `drivers` and
  `devtree` to inspect loaded EDK2 drivers, and `dmpstore` for UEFI variables.
- Linux: use `lspci -nn` for the ASPEED VGA PCI ID,
  `dmesg | grep -iE 'aspeed|ast|ipmi|tty'` for driver messages, and
  `ipmitool mc info` / `ipmitool sel list` when the BMC/IPMI device is
  reachable and the operating system has permission to access it.

Do not write arbitrary values to `0x2e/0x2f`, `0x2f8`, or ASPEED MMIO registers
on a running production board. Those are shared firmware/management resources;
change the Coreboot devicetree/Kconfig and validate on a recovery-capable test
board instead.

## Evidence boundary and related documentation

The source links above establish what this checkout builds and calls. They do
not establish that the BMC is powered, that SOL wiring is physically complete,
or that every AST2600 block is routed on the board. Those require board-level
schematics, PCI enumeration, and runtime logs.

For the end-to-end platform context, read:

- [PCH, ACPI, HOB, and ASPEED communication](../pch_acpi_hob_aspeed/pch_acpi_hob_aspeed.md)
- [G4DEL boot enablement](../../g4del_boot_menu/boot_enablement.md)
- [G4DEL PCI devices](../../g4del_boot_menu/pci.md)
- [Coreboot initialization](../../03_coreboot_initialization/coreboot_initialization.md)
