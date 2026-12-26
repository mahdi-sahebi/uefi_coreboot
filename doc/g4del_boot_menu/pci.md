# PCI and PCIe on G4DEL

![Visual table of contents for PCI and PCIe on G4DEL](../images/cards/g4del_boot_menu-pci.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

PCI/PCIe is how coreboot and the EDK2 payload see the chipset, ASPEED VGA,
USB, SATA/NVMe, network, and add-in-card functions. A PCI address is written
`bus:device.function` (for example `00:1f.0` or `02:00.0`). Each function has
configuration space: vendor/device ID, class code, command/status, BARs, and
capabilities. A PCI-to-PCI bridge also has bus windows that tell software which
I/O and memory ranges belong behind it.

This page explains two different jobs that are easy to mix up:

- **Coreboot assigns resources**: it enumerates devices, chooses bus numbers
  and BAR placement, and records the result in coreboot tables.
- **EDK2 consumes the assignment**: the payload scans the already-programmed
  BARs and bridge windows instead of reassigning them.

Specifications: [PCI Express Base Specification](https://pcisig.com/specifications)
and [UEFI PI 1.8 PCI Host Bridge Resource Allocation](https://uefi.org/specs/PI/1.8A/V4_EFI_System_Table.html).

## What coreboot configures

The G4DEL port uses the Intel Sapphire Rapids Xeon-SP (`soc/intel/xeon_sp/spr`)
PCI topology. The SoC device list is in
[`src/soc/intel/xeon_sp/spr/chipset.cb`](../../src/soc/intel/xeon_sp/spr/chipset.cb);
the board-specific additions are in
[`src/mainboard/gooxi/g4del/devicetree.cb`](../../src/mainboard/gooxi/g4del/devicetree.cb).

Important pieces:

- **CPU/IIO root ports** are the PCIe controllers integrated in the Xeon-SP
  socket. The G4DEL board currently supplies the Archer City IIO port table in
  [`sprsp_ac_iio.h`](../../src/mainboard/gooxi/g4del/include/sprsp_ac_iio.h).
  The table controls slot present/hidden (`SLOTIMP`, `SLOTPSP`) and bifurcation;
  it is an inherited board input, not proof of the physical G4DEL slot wiring.
  `romstage.c` passes it to FSP-M through
  [`soc_config_iio()`](../../src/soc/intel/xeon_sp/spr/romstage.c).
- **PCH root ports** are the LPC/eSPI, SATA, USB xHCI, HDA, SMBus, SPI, GbE,
  and PCH PCIe root-port functions listed in the SoC `chipset.cb`. Their
  `device pci xx.y` entries are bus 0 devices, not bus numbers.
- **Board devices** include the ASPEED Super I/O under the PCH LPC function
  (`1f.0`) and the IPMI/KCS interface. The ASPEED VGA function is discovered as
  a PCI display controller; the old captures show vendor/device `1a03:2000`,
  but the current board log is the evidence to use before changing the driver
  match. See [PCH](../01_uefi_concepts/pch/pch.md) and [BIOS inspection](../04_bios_inspection/bios_inspection.md).

FSP configures PCIe root-port link/bifurcation parameters during memory
initialization. Coreboot's resource allocator then assigns bus numbers, I/O
windows, 32-bit MMIO, and (when needed) MMIO above 4 GiB. G4DEL selects
top-down allocation with `CONFIG_RESOURCE_ALLOCATION_TOP_DOWN=y` in
[`configs/config.gooxi_g4del`](../../configs/config.gooxi_g4del); Xeon-SP also
defaults `ALWAYS_ALLOW_ABOVE_4G_ALLOCATION` on. That is why a Linux capture can
show a 64-bit BAR such as `0x200000000000` even when low MMIO space exists.

ECAM/MMCONF is the memory-mapped PCI configuration space. The SoC defaults to
`CONFIG_ECAM_MMCONF_BASE_ADDRESS=0x80000000` and
`CONFIG_ECAM_MMCONF_BUS_NUMBER=256` for one- and two-socket parts (512 is
selected for four-socket configurations). `BlSupportPei` carries the resulting
MCFG base/size into `gUefiAcpiBoardInfoGuid`; EDK2's
[`BasePciExpressLib`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/BasePciExpressLib/PciExpressLib.c)
uses that HOB, not a hard-coded `0x80000000`.

## How EDK2 consumes coreboot's assignment

The payload includes `PciHostBridgeDxe` followed by `PciBusDxe`. The `.dsc`
also sets:

```ini
gEfiMdeModulePkgTokenSpaceGuid.PcdPciDisableBusEnumeration|TRUE
```

That tells EDK2 PCI bus enumeration not to rewrite BARs or bridge windows. The
platform implementation is
[`PciHostBridgeSupport.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PciHostBridgeLib/PciHostBridgeSupport.c):

1. `ScanForRootBridges()` walks every bus/device/function using `PciRead*`.
2. It reads PCI-to-PCI bridge I/O, memory, and prefetchable-memory windows.
3. It probes each device's BARs to find the apertures already programmed by
   coreboot.
4. It creates `PCI_ROOT_BRIDGE` instances with `ResourceAssigned = TRUE`, so
   `PciBusDxe` can create `PciIo` handles without allocating new resources.

This is a **consumer**, not a second resource allocator. A device missing from
EDK2 usually means coreboot did not enumerate it, its BAR/bridge window was not
decoded, or the payload filtered/disabled the driver. It is not fixed by
changing an EDK2 BAR-assignment PCD. `PcdPciDisableBusEnumeration` is already
`TRUE`; do not set it false unless you are deliberately testing an EDK2-owned
resource allocation path.

The Host Bridge scan also attaches ACPI/PCI attributes such as VGA memory and
I/O decoding, ISA I/O, and VGA palette snooping. Those attributes are flags
for EDK2 drivers; they do not create new PCI addresses.

## Option ROM policy

[`PciPlatformDxe.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/PciPlatformDxe/PciPlatformDxe.c)
installs `EFI_PCI_PLATFORM_PROTOCOL`. Its `PciGetPciRom()` is what `PciBusDxe`
asks before executing a card's expansion ROM. The policy is:

| Condition | Option ROM policy | Notes |
| --- | --- | --- |
| `OptionRomPolicy=0` | Disable all option ROMs | `OptionRomPolicy` lives in the `DasharoSystemFeatures` variable namespace |
| `OptionRomPolicy=1` | Enable all option ROMs | Check each function's ROM BAR and PCIR header before blaming policy |
| `OptionRomPolicy=2` | Enable VGA option ROMs only | Non-VGA expansion ROMs remain disabled |
| Variable absent | Use `PcdLoadOptionRoms` | The build default is `TRUE` |
| Fast Boot active | Allow only VGA option ROMs | Applies when the base policy would otherwise enable all ROMs |

`PciGetPciRom` locates the ROM BAR, saves and temporarily enables it, reads the
ROM image, checks the PCIR signature/length, and restores the BAR when done.
A broken or absent option ROM should therefore be investigated with the
variable value, the VGA function's vendor/device ID, and the ROM BAR contents.
Do not change EDK2 core PCI enumeration to work around a missing ROM.

The G4DEL graphics path normally uses the coreboot framebuffer/HOB and EDK2
GOP, not an option ROM; see [Boot splash](../21_boot_splash/boot_splash.md) and
[boot enablement](../../doc/g4del_boot_menu/boot_enablement.md).

## Observing PCI from Linux and the UEFI Shell

Linux commands are read-only unless you use `setpci` in write mode:

```sh
lspci -nn                         # device list with vendor:device IDs
lspci -tv                         # bridge tree and bus numbers
lspci -vv -s 00:14.0              # xHCI capabilities/BARs (root may be needed)
lspci -xxx -s 00:1f.0             # dump config space (read-only)
lspci -vvv -s 02:00.0             # VGA/display function details
```

`setpci` can write configuration space. Use it only for a documented,
controlled experiment with recovery available; prefer `lspci -xxx` for
inspection.

Inside the EDK2 Shell, the built-in `pci` command syntax is:

```text
pci
pci 00 00 00 -i
pci 00 1f 00 -i
pci 00 1f 00 -s 0
pci 00 00 00 -i -ec 10
```

Arguments are `Bus Dev [Func]`; `-s` is the PCI segment, `-i` asks for
interpreted information, and `-ec` interprets a PCIe extended capability.
There is no `-b` option in the current Shell `pci` command, even though some
older dated investigation notes use `pci -b`. Use the syntax from the Shell's
own `help pci`.

Useful Shell context:

- The G4DEL diagnostic command accepts only
  `g4diag run [all|hob|memory|acpi|cpu|graphics|console|storage|boot]`; there is
  no `pci` or `usb` category, so use `g4diag run all` for its full bundle.
- `devices -b`, `drivers -b`, `dh -p PciIo`, and `map -r` to connect EDK2
  devices/drivers and list mapped handles.
- `pci` alone lists functions known to the running EDK2 image. It does not
  prove Linux or Windows will bind a driver to them.

If you inspect a saved image instead of a live system, use `ifdtool -p lbg -d`
for the flash descriptor and `cbfstool print -r COREBOOT` for the payload
contents; see [BIOS inspection](../04_bios_inspection/bios_inspection.md). That cannot replace a
live PCI inventory.

## Reading a PCI capture correctly

- **`00:00.0` vs `08:00.0`**: the first number is the bus. PCH devices are
  normally on bus 0; CPU IIO root ports and devices behind them can have
  other bus numbers assigned by coreboot. Do not assume a `chipset.cb`
  `device pci 0x` label is a bus number.
- **Vendor/device `8086:...`** identifies Intel functions. `1a03:2000` is an
  ASPEED display function observed in older captures; confirm the current
  function with `lspci -nn` or `[GX-GFX]` before changing a driver ID.
- **BAR addresses** show the assignment made by coreboot/FSP. A 64-bit BAR
  above 4 GiB is normal with top-down allocation; it is not by itself a fault.
- **Bridge windows** must contain the downstream BARs. If a device has a BAR
  but its parent bridge window does not cover it, inspect the coreboot
  resource allocation log and the corresponding `chipset.cb`/IIO settings.
- **Missing devices** require checking coreboot device enablement, FSP IIO
  configuration, link training, and the physical slot/board wiring. A static
  `chipset.cb` entry is not proof that a slot is populated or linked.

## G4DEL verification checklist

For a new board or ROM, collect the following from the **same** image:

1. Coreboot console: PCI device init lines, root-port/IIO messages, and any
   `resource`/BAR allocation errors.
2. `lspci -nn` and `lspci -tv` from Linux, or the EDK2 Shell `pci` list.
3. The ASPEED VGA function's vendor/device and BARs, plus the framebuffer base
   reported by coreboot and EDK2.
4. The xHCI controller (`00:14.0`) and any attached USB devices; see
   [USB](usb.md).
5. The exact ROM path/hash and whether the option-ROM policy variable is set.

Record the PCI output with the firmware revision and build hash. A PCI list
from a Fedora run proves what that Linux kernel saw for that run, not what the
currently flashed SPI contains. The historical PCI/VGA inventory constraints
are summarized in the [boot-flow report](../g4del/boot_flow_memory_map.md) and
the [problem ledger](../g4del/problem_ledger.md).

## Source links

- [PCI-SIG specifications](https://pcisig.com/specifications)
- [UEFI PI 1.8A](https://uefi.org/specs/PI/1.8A/)
- [`chipset.cb`](../../src/soc/intel/xeon_sp/spr/chipset.cb)
- [`devicetree.cb`](../../src/mainboard/gooxi/g4del/devicetree.cb)
- [`sprsp_ac_iio.h`](../../src/mainboard/gooxi/g4del/include/sprsp_ac_iio.h)
- [`spr/romstage.c`](../../src/soc/intel/xeon_sp/spr/romstage.c)
- [`PciHostBridgeSupport.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PciHostBridgeLib/PciHostBridgeSupport.c)
- [`PciPlatformDxe.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/PciPlatformDxe/PciPlatformDxe.c)
- [`DasharoPayloadPkg.dsc`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dsc)

## Related pages

- [PCH](../01_uefi_concepts/pch/pch.md)
- [BIOS inspection](../04_bios_inspection/bios_inspection.md)
- [DXE core](../12_dxe_core/dxe_core.md)
- [USB](usb.md)
- [Boot splash](../21_boot_splash/boot_splash.md)
