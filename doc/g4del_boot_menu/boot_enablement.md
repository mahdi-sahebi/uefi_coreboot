# Boot enablement: serial/SOL, graphics, and boot menu

![Visual table of contents for Boot enablement: serial/SOL, graphics, and boot menu](../images/cards/g4del_boot_menu-boot_enablement.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This page describes the configuration and source-level path that the 127-commit
coreboot branch enables for the Gooxi G4DEL, together with the paired EDK2
`feature/boot-menu` behavior. It is **source/build verification**, not a
physical-board or QEMU runtime report. See the
[README](README.md#current-status) for the evidence boundary,
[glossary.md](glossary.md) for terms, and
[evidence_and_images.md](evidence_and_images.md) for image provenance.

## Boot chain and output path

```mermaid
flowchart TD
    R["x86 reset"] --> BB["bootblock: AST2600 SIO 0x2e/0x2f\nCOM1 0x3f8, COM2 0x2f8, SUART1 0x2f8"]
    BB --> VR["Coreboot version + build-date banner"]
    VR --> RM["romstage: FSP-M SerialIoUartDebugEnable\nbase = CONFIG_TTYS0_BASE (0x2f8)"]
    RM --> MEM["Memory init (FSP-M, DDR training)"]
    MEM --> RS["ramstage: FSP-S / silicon / devices"]
    RS --> DIAG["BS_PAYLOAD_LOAD: [GX-CONFIG], [GX-FMAP], [GX-GFX]"]
    DIAG --> PL["Payload: EDK2 UEFIPAYLOAD.fd in CBFS COREBOOT"]
    PL --> SEC["EDK2 SEC/PEI: HOBs, memory, UART"]
    SEC --> DXE["DXE: console, drivers, graphics, ACPI, USB"]
    DXE --> BDS["PlatformBootManagerAfterConsole:\nlogo, connect devices, diagnostics"]
    BDS --> MENU["BootManagerMenuApp:\nboot-device list, timeout 10 s"]
    MENU -->|"returns (F11)"| FP["FrontPage:\nBoot Menu / Settings / Shell / Continue"]
    MENU -->|"timeout or Enter"| DEV["EfiBootManagerBoot selected device"]
    FP -->|"Continue"| DEV
```

The current default is the **boot-device list**, not the front page: on the
normal non-fast-boot, non-quiet-boot, non-FUM path, `PlatformBootManagerAfterConsole`
loads the boot-list application first. If that application returns (for
example after F11), BDS loads the front page.

The retained historical flow diagram is the older capture-oriented view. Read
it together with the current Mermaid diagram and source map:

![Coreboot through EDK2 menu and Shell](../g4del/images/boot-flow.png)

*PNG rendering of the historical boot-flow diagram; [SVG source](../g4del/images/boot-flow.svg).*

### Checkpoint interpretation

Coreboot logs `[GX-CONFIG]`, `[GX-FMAP]`, and `[GX-GFX]` before payload load.
EDK2 adds `GX-*` checkpoints for SEC/PEI discovery, PEIM and DXE dispatch,
memory services, BDS console/device connection, USB, GOP/logo, menu, and
Shell. The last unmatched nested entry, not merely the last line, identifies
the active stage:

- A PEIM entry followed by a PPI callback entry without a return points at
  that callback, which may be nested inside PPI installation.
- A DXE `load begin` without `load end` points at image load/decompression,
  authentication, or allocation; driver entry has not been reached.
- A DXE driver start without return points at that driver and its nested
  protocol callbacks.
- Pending dispatcher images require dependency inspection; a FALSE operand
  alone is not a failed dependency expression because OR/NOT expressions may
  still succeed.

These markers establish source/build coverage only. They do not prove that a
given checkpoint appears on the board or that the operation completed.

## Coreboot board configuration

The G4DEL Kconfig and `.config` above the build snapshot establish:

| Setting | Effective value | Meaning |
| --- | --- | --- |
| `MAINBOARD_PART_NUMBER` / `MAINBOARD_DIR` | `G4DEL` / `gooxi/g4del` | G4DEL target identity. |
| `MAINBOARD_VERSION` | `port-0.1` | Bring-up version string. |
| `ROM_SIZE` / `COREBOOT_ROMSIZE_KB` | `0x04000000` / `65536` | 64 MiB flash image. |
| `IFD_CHIPSET` | `lbg` | Intel LBG PCH descriptor layout assumptions. |
| `FSP_FD_PATH` | `3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd` | Eagle Stream FSP binary. |
| `CPU_INTEL_SOCKET_LGA4677` | selected | Sapphire Rapids socket support. |
| `MAX_SOCKET` | `2` | Maximum configured sockets, not measured populated sockets. |
| `DIMM_MAX` | `32` | Maximum configured DIMM slots; not measured installed memory. |
| `EDK2_BOOT_TIMEOUT` | `10` | 10-second boot-device countdown in the payload build. |
| `GENERIC_LINEAR_FRAMEBUFFER` | selected | Export linear framebuffer to the payload. |
| `DRIVERS_ASPEED_AST2050` | selected | ASPEED graphics support. |
| `SMMSTORE_V2` / `CONFIG_SMMSTORE_SIZE` | selected / `0x40000` | 256 KiB preserve SMMSTORE. |
| `BOOTSPLASH_REGION_LOGO_FILE` | `Documentation/coreboot_logo.bmp` | Source logo for the CBFS BOOTSPLASH region. |
| `CONSOLE_OVERRIDE_LOGLEVEL` | selected (`ERROR` in source) | Keep early coreboot diagnostics visible. |

`CONFIG_BOOTSPLASH_IMAGE` is not set and separate `CONFIG_BOOTSPLASH` is not
set; the G4DEL logo setting is the region-input option used by this port.
The defconfig selects `CONFIG_EDK2_DEBUG=y`, `CONFIG_EDK2_CBMEM_LOGGING=y`,
`CONFIG_EDK2_DISABLE_TPM=y`, and leaves `CONFIG_EDK2_FULL_SCREEN_SETUP`
unset. It passes a custom build parameter setting EDK2 debug print levels to
`0x80000000`.

### Serial and SOL

Earlier board notes describe missing or misdirected serial output. The
source history changed the AST2600 SuperIO configuration port from `0x4E` to
`0x2e` (`112ed6ccd0`; the final `aa5a13cfeb` bootblock retains
`ASPEED_SIO_PORT 0x2e`). Current bootblock code:

- Opens PCH LPC I/O windows for COM1 (`0x3f8`) and COM2 (`0x2f8`).
- Enables SuperIO decode at `0x2e/0x2f`, the SuperIO path that the captured
  working SOL setup used.
- Selects AST2400-compatible SUART1 (`AST2400_SUART1`) at
  `CONFIG_TTYS0_BASE = 0x2f8`.
- Enables `CONFIG_CONSOLE_SERIAL` at 115200 baud through
  `CONFIG_UART_FOR_CONSOLE=1` and `CONFIG_TTYS0_BASE=0x2f8`.

`romstage.c` sets `FspmConfig.SerialIoUartDebugEnable=1` and
`SerialIoUartDebugIoBase=CONFIG_TTYS0_BASE`, keeping FSP-M diagnostics on the
same `0x2f8` UART. `ramstage.c` logs boot configuration and FMAP lookup
results before payload load. The G4DEL EDK2 build options configure:

- `CONFIG_EDK2_HAVE_2ND_UART=y` for a second UART.
- `CONFIG_EDK2_DUAL_SERIAL_DEBUG=y`, passed as `GX_DUAL_SERIAL_DEBUG=TRUE`,
  mirroring EDK2 warning/error diagnostics to both I/O UARTs with bounded
  secondary-port polling.
- `CONFIG_EDK2_DASHARO_SERIAL_REDIRECTION_DEFAULT_ENABLE=y` and
  `CONFIG_EDK2_DASHARO_SERIAL_REDIRECTION2_DEFAULT_ENABLE=y` for serial
  console redirection.
- `CONFIG_EDK2_PRINT_SOL_STRINGS=y`.

These are configuration and source facts. No retained board trace in this
branch establishes that all reset-to-OS checkpoints appear on the G4DEL UART.

### Graphics and framebuffer

The graphics path is intentionally linear-framebuffer based:

- Coreboot selects `GENERIC_LINEAR_FRAMEBUFFER` and enables the ASPEED
  graphics driver; board code does not select native VGA init.
- When `GENERIC_LINEAR_FRAMEBUFFER` is enabled for `BOARD_GOOXI_G4DEL`, the
  EDK2 Makefile passes `-D GOOXI_G4DEL_LINEAR_GRAPHICS=TRUE`.
- EDK2's BlSupport Pei module consumes the coreboot framebuffer HOB and
  installs the Graphics Output Protocol path; the Dasharo front page and boot
  list then render through GOP/ConOut.
- The G4DEL EDK2 splash source is packaged as the payload logo; the CBFS
  BOOTSPLASH region is a separate 1 MiB logo region.
- The paired EDK2 history fixes framebuffer logging after OS handoff,
  skips logs before the framebuffer backup is saved, guards DXE VGA
  diagnostics across EBS, and stops mirroring VGA redraws to serial.

Source-level correctness does not prove that GOP mode setting, logo output,
menu drawing, or framebuffer restore works on this board. The default
`GOOXI_G4DEL_USB_DIAGNOSTICS` build flag is removed by `aa5a13cfeb`, so the
experimental USB driver-status/inventory screens are not built by default;
the EDK2-side bounded stall/connect path remains available for boot-device
discovery.

### USB diagnostics and enumeration

`aa5a13cfeb` removes the default `GOOXI_G4DEL_USB_DIAGNOSTICS` build flag, so
the experimental inventory/status overlay is not part of the normal image.
The EDK2 source retains `G4delUsbDiagnostics.c` and the bounded
connect/settle path used during boot-device discovery. The overlay was
BSP-only; commit notes describe a processor-count/PCD and single-processor USB
Shell investigation, but neither establishes the production CPU count.

The 2026-11-02 SOL capture showed repeated `Pool.c(721)` and
`MemoryAllocationLib.c(821)` assertions while BDS enumerated USB interfaces.
That capture still reached the UEFI Shell, launched Kali GRUB from USB, and
ended at the Linux EFI stub. The source-level cause was ownership:
`UsbGetSupportedLanguages()` returns a table maintained by the USB bus driver,
but the G4DEL inventory freed that table after reading USB strings. The fix
retains the table and frees only the string returned by
`UsbGetStringDescriptor()`. A separate row-format bug omitted the
descriptor-status conversion, shifting later arguments to the wrong
conversion.

This is a source fix for the observed firmware memory error, not a claim that
Kali's stall is solved. The next board test must capture SOL from power-on
through OS launch, confirm the pool assertions are absent, and retry both Kali
paths. In the UEFI Shell, use `devices`, `drivers`, `pci`, `map -r`, and
`map -b`; `lsusb` is a Linux command and is not available there.

## Boot menu and front page

The following flow is implemented in the paired EDK2 checkout and selected by
`CONFIG_EDK2_TAG_OR_REV="origin/feature/boot-menu"`. It is verified from
source, not from an on-board input/display capture.

### Boot-device list (`BootManagerMenuApp`)

- On the normal non-fast/non-quiet/non-FUM path, BDS automatically launches
  the boot-device list after logo and device connection.
- The list shows active, non-hidden **real boot devices**. Firmware-volume
  application options, including the Shell and UiApp options, are filtered
  out; the application itself is also excluded. Those functions are reached
  through shortcuts instead.
- The first visible device is selected and highlighted by default.
- A 10-second countdown (`PcdPlatformBootTimeOut`) is displayed. Up/Down
  changes the selected device while counting and updates the countdown text
  for that device; the running timeout is preserved. When it reaches zero,
  the highlighted device is booted. Enter boots the highlighted device
  immediately.
- `ESC` or `F2` opens setup; `F3` launches the Shell; `F5` restarts; `F6`
  shuts down. `F11` exits the boot list, after which BDS falls back to the
  front page.
- When the list returns from a launched application, it redraws and restarts
  the countdown on the selected item. If no boot options exist at all, the
  application returns `EFI_NOT_FOUND`; zero visible items produce an empty
  boot list.

### Front page (`DasharoPayloadPkg/FrontPage`)

The front page provides four actions: **Boot Menu**, **UEFI Settings**,
**UEFI Shell**, and **Continue**. Up/Down selects an action and Enter invokes
it. The front page uses `PcdPlatformBootTimeOut` for its own countdown;
selecting **Continue** boots the first active, non-hidden, non-application,
non-FV-file boot option. If no such option exists, it reports that no
bootable device was found or the attempt failed.

From BDS's key registration and the front-page input loop:

| Key | BDS/front-page effect |
| --- | --- |
| `F11` | Always-available key to launch the front page from BDS (and `F11` in the boot list returns to the caller). |
| `F12` | Boot Menu key (`CONFIG_EDK2_BOOT_MENU_KEY` default `0x0016`); from the front page opens the boot-device list. |
| `ESC` / `F2` | Setup key alias; from the front page opens UEFI Settings (the setup/UiApp path via `PcdBootManagerMenuFile`). |
| `F3` | Direct Shell shortcut, added for the front page and also handled in the boot list. |
| Up/Down | Highlight the previous/next boot device or front-page action. |
| Enter | Boot the highlighted device or invoke the highlighted front-page action. |
| `F5` / `F6` | In the boot list: restart / shutdown. |

The payload key PCDs default to `BOOT_MENU_KEY=0x0016` (F12),
`SETUP_MENU_KEY=0x0017` (ESC), and `FRONT_PAGE_KEY=0x0015` (F11). The
coreboot side passes its configured boot/setup keys in the EDK2 build and
selects the Dasharo feature set. The `feature/boot-menu` source changed the
normal path to auto-launch the boot-device list while keeping the front page
as fallback; it also keeps the front-page `F3` Shell shortcut.

### What remains unproven

No retained G4DEL hardware/QEMU test in this documentation set shows the boot
list appearing, the 10-second countdown, keyboard arrows changing the
highlight, Enter/timeout booting the intended device, filtering of
Shell/UiApp, shortcut keys, front-page fallback, Shell access, serial
mirroring, USB enumeration after the pool-ownership fix, or a completed OS
handoff. Those are the first checks for the next board run, together with
capturing the exact build and flash-image hashes and distinguishing
serial-console output from linear-framebuffer output.

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](README.md) · [Glossary](glossary.md) · [Evidence and images](evidence_and_images.md) · [Commit audit](commit_audit.md)
