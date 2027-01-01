# PCH: LPC/eSPI, SPI, SATA, USB, and low-speed I/O

![Visual table of contents for PCH: LPC/eSPI, SPI, SATA, USB, and low-speed I/O](g4del_boot_menu-pch.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The Platform Controller Hub (PCH) is the chip that bundles the legacy and
low-speed interfaces on a server board: LPC/eSPI (SuperIO/BMC), SPI flash,
SMBus, SATA, USB, GbE, and a set of PCI Express root ports. G4DEL is a
Sapphire Rapids-SP (`spr`) board with an Intel PCH; the CPU's IIO PCIe root
ports are separate from the PCH root ports.

Source map:

- [`src/soc/intel/xeon_sp/spr/chipset.cb`](../../../src/soc/intel/xeon_sp/spr/chipset.cb)
  — SoC/PCH PCI device topology and IDs.
- [`src/mainboard/gooxi/g4del/devicetree.cb`](../../../src/mainboard/gooxi/g4del/devicetree.cb)
  — board overrides (AST2400 SuperIO, IPMI).
- [`src/mainboard/gooxi/g4del/bootblock.c`](../../../src/mainboard/gooxi/g4del/bootblock.c)
  — early LPC/eSPI decode and SOL UART setup.
- [`src/mainboard/gooxi/g4del/include/sprsp_ac_iio.h`](../../../src/mainboard/gooxi/g4del/include/sprsp_ac_iio.h)
  — CPU IIO/PCIe stack routing table; currently the Archer City dual-socket
  table pending verified G4DEL routing.

## Short description

The Intel Platform Controller Hub (PCH) is the board's southbridge-style I/O
controller. It supplies the low-speed and platform-management functions that
the CPU does not provide directly: LPC/eSPI, SPI flash, SMBus, SATA, USB,
PCH-rooted PCIe ports, PMC/power management, GbE, and thermal/audio devices.
The Sapphire Rapids CPU's IIO root ports are a separate PCIe fabric, so a
device on a CPU IIO port and a device on a PCH root port can have different
lane routing, reset, power, and ACPI paths.

In this tree, coreboot describes the PCH in
[`chipset.cb`](../../../src/soc/intel/xeon_sp/spr/chipset.cb), applies G4DEL
overrides in [`devicetree.cb`](../../../src/mainboard/gooxi/g4del/devicetree.cb),
and opens the early LPC/eSPI and UART windows in
[`bootblock.c`](../../../src/mainboard/gooxi/g4del/bootblock.c). Later PCI and
ACPI code exposes the initialized functions to EDK2 and the OS. The official
Intel [Sapphire Rapids register data sheet](https://cdrdv2-public.intel.com/814094/814094__SPR_Data_Sheet_Vol_2_Registers_Rev_001.pdf)
is the hardware-register reference; the [coreboot PNP/LPC guide](https://doc.coreboot.org/superio/common/pnp.html)
provides the relevant LPC/Super I/O model. Board-specific routing remains
source- and schematic-dependent.

## PCI topology in the board source

The SoC chipset definition lists the PCH functions at bus 0:

| Bus:dev.fn | Device ID | Function |
| --- | --- | --- |
| `00:09.0` .. `00:13.0` | `1bb9` .. `1bb3` | PCH PCIe root ports #1–#11 |
| `00:14.0` | `1bcd` | PCH USB 3.0 xHCI controller |
| `00:14.2` | `1bce` | PCH PMC shared RAM |
| `00:16.0`, `16.1`, `16.4`, `16.5` | `1be0`, `1be1`, `1be4`, `1be5` | ME HECI functions |
| `00:17.0`, `18.0`, `19.0` | `1ba2`, `1bf2`, `1bd2` | PCH SATA controllers (AHCI) |
| `00:1a.0`, `1b.0` | `1bb4`, `1bb5` | PCH PCIe root ports #12–#13 |
| `00:1f.0` | `1b81` | PCH eSPI/LPC controller |
| `00:1f.1` | `1bc6` | PCH P2SB (private configuration space bridge) |
| `00:1f.2` | `1bc7` | PCH PMC |
| `00:1f.3` | `1bc8` | PCH audio |
| `00:1f.4` | `1bc9` | PCH SMBus |
| `00:1f.5` | `1bca` | PCH SPI controller |
| `00:1f.6` | `1bcb` | PCH GbE |
| `00:1f.7` | `1bcc` | PCH thermal (TH) |

The CPU complex also has IIO root ports in the `00:01.0..00:08.0` range. When
tracing a PCIe device, first distinguish a CPU IIO root port from a PCH root
port; their power, lane, and ACPI routing differ. The board README states the
IIO table uses Archer City until G4DEL routing is verified on hardware.

The PCH's `00:1f.0` is configured as an eSPI controller in this source. The
PCH SPI flash controller (`00:1f.5`) owns the BIOS flash and works with the
SPI descriptor/fmap regions; see [Flash descriptor](../flash_descriptor/flash_descriptor.md) and
[Board FMD and flash layout](../board_fmd/board_fmd_and_flash_layout.md).

## LPC/eSPI and the AST UART

`bootblock.c` opens the legacy I/O decode windows before the full PCI/ACPI
setup. It writes the LPC I/O decode and enable registers through both PCR and
PCI config space, enables eSPI chip-select 1, and enables the AST2400 SUART1
at `0x2f8`:

```c
/* Open I/O windows for COM1 (0x3f8) and COM2 (0x2f8). */
const uint16_t lpciod = LPC_IOD_COMB_RANGE | LPC_IOD_COMA_RANGE;
const uint16_t lpcioe = LPC_IOE_SUPERIO_2E_2F |
                       LPC_IOE_COMB_EN | LPC_IOE_COMA_EN;
...
pci_write_config16(PCH_DEV_LPC, LPC_IO_DECODE, lpciod);
pci_write_config16(PCH_DEV_LPC, LPC_IO_ENABLES, lpcioe);
pci_write_config16(PCH_DEV_LPC, ESPI_CS1_ENABLE, lpcioe);
```

The board's `devicetree.cb` attaches the SuperIO at LPC config port `0x2e`,
with the serial function at I/O `0x2f8` IRQ 3. The comment in `bootblock.c`
mentions "AST2600" while the Kconfig selects `SUPERIO_ASPEED_AST2400` and the
code uses AST2400 SUART1. Treat that naming mismatch as a source/comment
discrepancy; check the actual AST part and the SOL wiring before changing the
decode or UART configuration.

The G4DEL defconfig selects the console/serial options and `CONFIG_TTYS0_BASE`
is propagated into FSP, coreboot, and the EDK2 payload build. There is also an
IPMI path (`IPMI_KCS`, BMC at I2C address `0x20`) attached to the AST/BMC
side; it is separate from the x86 UART path.

## SATA, USB, SMBus, and PCH firmware

- **SATA**: three AHCI functions (`17.0`, `18.0`, `19.0`) are listed in the
  chipset. The EDK2 payload includes `SataControllerDxe`, `AtaBusDxe`, and
  `AtaAtapiPassThru`; the FDF also includes NVMe support, so do not assume
  `/dev/sda` came from the PCH.
- **USB**: the xHCI controller at `14.0` is driven by `XhciDxe` on the EDK2
  side. Legacy UHCI/EHCI and USB mass-storage/keyboard drivers are also in the
  DXEFV. G4DEL's custom diagnostics enumerate USB devices; see [USB](../../g4del_boot_menu/usb.md).
- **SMBus**: `00:1f.4` and the PCH SMBus driver provide board-management
  access. The mainboard code does not add custom SMBus devices beyond the
  generic chipset setup; verify bus/address from the schematic before probing
  a device.
- **SPI**: `00:1f.5` is the SPI controller. The descriptor defines the BIOS,
  GbE, ME, and device-ext regions; `ifdtool`/`flashrom` access must respect the
  region locks described in [ME and CSE](../me_cse/me_cse.md).
- **P2SB/PMC**: `1f.1` and `1f.2` are hidden infrastructure functions used for
  PCR access, power management, and sideband config; they are not normal OS
  peripherals.

## EDK2 side

The DXE payload discovers the PCH through generic PCI enumeration:

- `PciHostBridgeDxe` + `PciBusDxe` create PCI root bridges and enumerate
  devices.
- `PciPlatformDxe` and the SoC/PCH PCI platform code supply board policy.
- `PciSioSerialDxe` or `SerialDxe` handles serial output, depending on the
  selected UART path; the G4DEL serial console is the AST SOL UART.
- Storage/USB/network stacks bind to the enumerated PCI functions.

PCH-related serial messages during PEI/DXE usually come from the generic PCI
and controller drivers. Check the FDF section for the exact driver list and
use [BIOS inspection](../../04_bios_inspection/bios_inspection.md) to inspect the built DXEFV.

## Inspecting the PCH

From Linux (when booted from the same firmware):

```sh
lspci -nn -s 00:1f.0
lspci -nn -s 00:1f.4
lspci -nn -s 00:1f.5
lspci -nn | grep -E 'SATA|USB|Ethernet|PCI bridge'
lspci -vv -s 00:14.0 | grep -E 'Kernel driver|BAR|Capabilities'
setpci -s 00:1f.0 0x80.w
```

From the UEFI Shell:

```text
FS0:\> pci
FS0:\> devtree
FS0:\> drivers
FS0:\> g4diag run all
```

For a static ROM check, locate the `PchSpi`/PCI driver modules in DXEFV and
compare them with `DasharoPayloadPkg.fdf`; a driver present in the source is
not necessarily included in a given build.

## Source links

- [`chipset.cb`](../../../src/soc/intel/xeon_sp/spr/chipset.cb)
- [`devicetree.cb`](../../../src/mainboard/gooxi/g4del/devicetree.cb)
- [`bootblock.c`](../../../src/mainboard/gooxi/g4del/bootblock.c)
- [`sprsp_ac_iio.h`](../../../src/mainboard/gooxi/g4del/include/sprsp_ac_iio.h)
- [`soc_acpi.c`](../../../src/soc/intel/xeon_sp/spr/soc_acpi.c)

## Related pages

- [ACPI](../acpi/acpi.md)
- [PCH, ACPI, and ME/CSE comparison](../pch_acpi_me_comparison.md)
- [PCI](../../g4del_boot_menu/pci.md)
- [USB](../../g4del_boot_menu/usb.md)
- [ME and CSE](../me_cse/me_cse.md)
- [Flash descriptor](../flash_descriptor/flash_descriptor.md)
- [BIOS inspection](../../04_bios_inspection/bios_inspection.md)
