# USB and the G4DEL payload

![Visual table of contents for USB and the G4DEL payload](../images/cards/g4del_boot_menu-usb.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

USB support in the EDK2 payload is a stack of drivers, not a single driver:

1. `XhciDxe` binds to the PCI USB host controller and exposes an
   `EFI_USB2_HC_PROTOCOL`.
2. `UsbBusDxe` talks to the root hub, enumerates ports/devices, and creates
   `EFI_USB_IO_PROTOCOL` interfaces.
3. Class drivers bind to those interfaces: `UsbKbDxe` for keyboards,
   `UsbMassStorageDxe` for disks/flash drives, and the mouse drivers for
   pointing devices.
4. BDS connects devices, the UEFI Shell can inspect the resulting handles,
   and the boot manager creates boot options for bootable USB media.

The G4DEL PCH exposes an Intel USB 3.x xHCI controller at PCI `00:14.0`
(`8086:1bcd` in the SoC device list). Older/other platforms may also have
UHCI/EHCI controllers, so the payload package builds all three host-controller
drivers, but the live PCI list determines which one actually binds. See
[PCI](pci.md) for the bridge/resource view.

Specification: [UEFI 2.11 USB I/O and host-controller protocols](https://uefi.org/specs/UEFI/2.11/13_Protocols_EFI_USB.html).

## What is in the build

The G4DEL payload DSC/FDF includes:

| Component | Role |
| --- | --- |
| `MdeModulePkg/Bus/Pci/XhciDxe` | USB 3.x host controller driver |
| `MdeModulePkg/Bus/Pci/EhciDxe` | USB 2.0 EHCI host controller driver |
| `MdeModulePkg/Bus/Pci/UhciDxe` | USB 1.1 UHCI host controller driver |
| `MdeModulePkg/Bus/Usb/UsbBusDxe` | USB bus/root-hub and device enumeration |
| `MdeModulePkg/Bus/Usb/UsbKbDxe` | USB keyboard class driver |
| `MdeModulePkg/Bus/Usb/UsbMassStorageDxe` | USB mass-storage class driver |
| `MdeModulePkg/Bus/Usb/UsbMouseDxe` | Relative USB mouse driver |
| `MdeModulePkg/Bus/Usb/UsbMouseAbsolutePointerDxe` | Absolute-pointer USB driver |

`FtdiUsbSerialDxe` is conditional on `FTDI_USB_UART_SUPPORT`, which is `FALSE`
in the current `DasharoPayloadPkg.dsc`. Do not expect an FTDI USB-UART to appear
as a UEFI console unless a build explicitly enables that option. The G4DEL
config also passes `PcdCpuMaxLogicalProcessorNumber=1`; that is an EDK2 CPU
limit used during the single-core USB/Shell investigation, not a statement that
the server has one CPU.

Sources:

- [`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
- [`DasharoPayloadPkg.dsc`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dsc)
- [`configs/config.gooxi_g4del`](../../configs/config.gooxi_g4del)

## BDS connection path

The relevant EDK2 code is in
[`PlatformBootManager.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c).

In `PlatformBootManagerBeforeConsole()`:

- the platform connects PCI root bridges and display-class functions;
- displays are added to `ConOut`/`ErrOut`;
- PS/2 and serial handling are set up separately;
- `GxRunPrebootDiagnostics()` runs the board diagnostic checks before Shell
  registration in `PlatformBootManagerAfterConsole()` (this is the normal
  diagnostic dashboard, not the experimental USB overlay below).

In `PlatformBootManagerAfterConsole()` the normal USB connection is:

```c
if (!mFastBoot || FUMEnabled) {
  gBS->Stall (100 * 1000);       // 100 ms settle before enumeration
  EfiBootManagerConnectAll ();
  // optionally connect an FTDI USB-UART by device path
}
```

On the fast-boot path, full `ConnectAll()` is skipped. Required boot options
can still be connected by the boot manager, but a device attached only for
interactive Shell use may not have a driver bound yet. After devices are
connected, `EfiBootManagerRefreshAllBootOption()` refreshes boot entries and
the boot menu/Shell path continues. Use the [UEFI Shell](shell.md) or Boot
Manager to inspect the live result.

Connection is asynchronous in the sense that a device can appear after the
initial 100 ms settle. If a USB keyboard or flash disk does not appear at the
first check, wait for enumeration to finish (and verify the xHCI controller's
PCI command/BAR state) before changing driver code.

## The G4DEL USB diagnostic overlay

The file
[`G4delUsbDiagnostics.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/G4delUsbDiagnostics.c)
contains an optional two-page diagnostic display:

- **Driver status page** — lists `UhciDxe`, `EhciDxe`, `XhciDxe`, `UsbBusDxe`,
  `UsbMassStorageDxe`, `UsbKbDxe`, `UsbMouseDxe`, and
  `UsbMouseAbsolutePointerDxe`, with dispatcher discovery/init flags and
  load/start results. Those flags are dispatcher state, not proof of hardware
  binding.
- **USB inventory page** — walks `EFI_USB_IO_PROTOCOL` handles, groups
  interfaces by normalized device path, reads device/configuration/interface
  descriptors and string descriptors, and reports host-controller state,
  `EFI_BLOCK_IO_PROTOCOL`/`EFI_SIMPLE_FILE_SYSTEM_PROTOCOL` USB storage, and
  media/open-volume status.

Each page advances after about three seconds; Enter/Esc can skip to the next
stage/Shell. The serial log is the authoritative copy: look for `[GX-USB]`,
`[GX-USB-DEVICE]`, `[GX-USB-STORAGE]`, and `[GX-USB-DRIVER]` lines.

**It is not built by default.** The `.dsc` sets
`DEFINE GOOXI_G4DEL_USB_DIAGNOSTICS = FALSE`, and commit `aa5a13cfeb` removed
the board build's default diagnostic overlay while keeping linear graphics.
The `#if defined (GOOXI_G4DEL_USB_DIAGNOSTICS) && GOOXI_G4DEL_USB_DIAGNOSTICS`
branches therefore do not compile in the normal image. If enabled explicitly,
the overlay also forces the Boot Manager key option available, connects USB on
every path (including Fast Boot), and adds a one-second post-connect settle.
Do not describe those behaviors as part of the default boot flow.

The current normal path still logs a compact USB state via `GxLogUsbState()`
(host-controller count, USBIO count, and descriptor IDs) and still runs the
preboot diagnostic checks. A default build's normal boot behavior remains the
base path above.

## The pool-ownership bug found by the overlay

The 2026-11-02 SOL capture showed repeated
`MemoryAllocationLib.c(821)` assertions while BDS enumerated USB interfaces.
The investigation found two defects in the diagnostic code:

1. `UsbGetSupportedLanguages()` returns a pointer into the USB bus driver's
   `USB_DEVICE` object (`Dev->LangId`), not a caller-owned allocation. The
   diagnostic freed that table after reading strings. The fix leaves
   `Languages` owned by the bus driver and frees only the string returned by
   `UsbGetStringDescriptor()`.
2. The row formatter failed to convert the descriptor read status correctly.
   The fixed code records `DescriptorReady` from the device-descriptor read and
   reports `READY`/`ERROR` consistently.

The source fix is present, and the overlay is disabled by default. The
capture still reached the UEFI Shell, launched Kali GRUB from USB, and showed
Ubuntu activity, but the logs do not prove a post-fix, default-build USB boot.
A new capture must use a known ROM and either the normal path (if testing
production behavior) or a deliberate diagnostic build (if testing the overlay).
Do not present the old overlay screenshot as proof of the current default
image. See [problems and fixes](bugs_and_fixes.md) and
[boot enablement](boot_enablement.md#usb-diagnostics-and-enumeration).

## Inspecting USB from Linux

Read-only checks on a running Linux system:

```sh
lspci -nn -s 00:14.0                    # xHCI PCI identity
lspci -vv -s 00:14.0                    # BARs, capabilities, kernel driver
lsusb                                   # devices on the USB buses
lsusb -t                                # bus/port tree
ls /sys/bus/usb/devices                 # sysfs device names
dmesg | grep -i -E 'usb|xhci'           # enumeration/errors
lsblk -o NAME,TRAN,LOG-SEC               # USB block devices, if any
```

`lspci` showing the xHCI function only proves the PCI function exists. `lsusb`
proves a controller/device enumeration in that Linux boot. For UEFI behavior,
the Shell or the serial log must show the EDK2 `UsbIo`/`BlockIo` handles.

## Inspecting USB in the EDK2 Shell

The current G4DEL Shell does **not** provide a `usb` command. Use the standard
commands that are present:

```text
pci 00 14 00 -i        # xHCI PCI function and config space
dh -p USBIO            # USB I/O protocol handles (and descriptor dump)
dh -p USBHostController2
devices -b             # device handles/protocols
drivers -b             # bound drivers
map -r                 # mapped file-system devices after reconnecting
lsfs                   # list file systems in this Shell
```

`dh -p` uses the protocol names in the Shell's handle-parsing table (`USBIO`,
`USBHostController2`, etc.); it is case-insensitive in normal usage. If a
device is not listed, check:

1. PCI `00:14.0` exists, is enabled, and has a valid BAR (`pci 00 14 00 -i`).
2. `XhciDxe` is in the FV and its dispatcher load/start succeeded.
3. `UsbBusDxe` bound to the xHCI child handle and the root-hub port has a
   connected device.
4. The class driver (`UsbKbDxe`, `UsbMassStorageDxe`, etc.) loaded and bound.
5. For a bootable disk, `BlockIo`, `SimpleFileSystem`, and a mounted `fsX:`
   exist; a mass-storage interface alone does not prove a media-present
   filesystem.

`connect -r`/`reconnect -r` or `load` can deliberately rebind a driver; these
change runtime state and should be used only while debugging. Do not use a
Shell write command against a flash device while the boot manager or another
driver owns it.

## Verification checklist

For a controlled USB test record:

- ROM/branch/hash and whether `GOOXI_G4DEL_USB_DIAGNOSTICS` was enabled;
- `lspci -nn -s 00:14.0` and the coreboot PCI init lines;
- `lsusb -t` (Linux) or `dh -p USBIO` / `devices -b` (UEFI);
- whether Fast Boot skipped full connection;
- keyboard input success (not just a `UsbKbDxe` loaded status);
- USB storage media present, `OpenVolume` status, and a file listing;
- the exact boot path if a USB OS loader was launched.

Link this evidence to the [problem ledger P09](../g4del/problem_ledger.md)
rather than declaring USB fixed from a static source inspection.

## Source links

- [`DasharoPayloadPkg.dsc`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dsc)
- [`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
- [`PlatformBootManager.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c)
- [`G4delUsbDiagnostics.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/G4delUsbDiagnostics.c)
- [`UsbBus.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Bus/Usb/UsbBusDxe/UsbBus.c)

## Related pages

- [PCI](pci.md)
- [DXE core](../12_dxe_core/dxe_core.md)
- [Boot menu](boot_menu.md)
- [UEFI Shell](shell.md)
- [OS startup diagnosis](../g4del_os_startup.md)
- [BIOS inspection](../04_bios_inspection/bios_inspection.md)
- [Problems and fixes](bugs_and_fixes.md)
