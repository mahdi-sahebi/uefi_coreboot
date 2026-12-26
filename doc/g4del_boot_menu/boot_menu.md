# Boot menu and key handling

![Visual table of contents for Boot menu and key handling](../images/cards/g4del_boot_menu-boot_menu.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The G4DEL EDK2 payload has a timed, text-mode boot-device chooser called
**Boot Manager Menu** (`BootManagerMenuApp`). It is the first interactive
screen on the normal boot path: BDS connects devices, refreshes boot options,
and then launches the menu. The menu lists bootable devices, counts down ten
seconds, and boots the highlighted device when the timer expires or when the
user presses Enter.

Do not confuse the two similarly named components:

- **Boot Manager Menu** (`BootManagerMenuApp`, GUID
  `EEC25BDC-67F2-4D95-B1D5-F81B2039D11D`) is the boot-device list described
  on this page.
- **Boot Manager Menu File** (`PcdBootManagerMenuFile`, GUID
  `462CAA21-7614-4503-836E-8AB6F4662331`) is the setup application `UiApp`.
  EDK2's existing ESC/F2 setup path uses that PCD.

Source:
[`PlatformBootManager.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c)
and
[`BootManagerMenu.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Application/BootManagerMenuApp/BootManagerMenu.c).

## When it runs

`PlatformBootManagerAfterConsole()` first registers boot options, displays
the logo, connects devices, and refreshes options. It then auto-launches the
menu only when all three conditions are true:

```c
if (!mFastBoot && !mQuietBoot && !FUMEnabled) {
  LaunchFvApplication (&mBootMenuFile);
}
```

There is no `BootMenuEnable` check in this auto-launch condition. The
`BootMenuEnable` variable only controls whether the F12 prompt is printed.
Likewise, `PcdPlatformBootTimeOut == 0` does not prevent the menu from
opening; it disables the countdown timer so the menu waits for a key. The
G4DEL build passes `CONFIG_EDK2_BOOT_TIMEOUT=10`, so
`PcdPlatformBootTimeOut` is `10`.

On a fast-boot, quiet-boot, or firmware-update path the menu is skipped and
normal BDS boot policy continues. The ESC/F2 and F12 key options are still
registered as standard EDK2 key options; whether BDS acts on one depends on
the active boot path.

## Screen and filtering

The centered menu title is `Please select boot device:`. It shows:

| Key | On-screen help |
| --- | --- |
| Up / Down | `Up/Down: select   ENTER: boot` |
| F3 / ESC or F2 | `F3: Shell   ESC/F2: EDK2 Menu` |
| F5 / F6 | `F5: Restart   F6: Shutdown` |

The list excludes options that are not usable as a direct boot entry:

- a missing option or missing device path;
- the menu application's own image path;
- firmware-volume files, detected by a `MEDIA_PIWG_FW_FILE_DP` node anywhere
  in the device path (this hides `UiApp` and the registered UEFI Shell);
- hidden options (`LOAD_OPTION_HIDDEN`);
- inactive options (missing `LOAD_OPTION_ACTIVE`).

An option without a description is also skipped when the visible list is
built. This filter does not explicitly inspect `LOAD_OPTION_CATEGORY_APP` for
ordinary disk applications; the firmware-volume test is the app filter in
this application.

The first visible item is selected when the menu opens. If there are no boot
options at all, the application returns `EFI_NOT_FOUND` before drawing the
menu. If boot options exist but all are filtered out, it draws an empty list
with the help lines, starts no countdown (no visible raw item maps), and waits
for a shortcut key.

## Keys and timer

| Input | Current behavior |
| --- | --- |
| Up / Down | Move the selection, wrapping at the ends. The running timeout is preserved; the countdown line changes to the newly highlighted device. |
| Enter | Boot the highlighted visible option immediately. |
| F3 | Launch the UEFI Shell. One way is the registered FV Shell option described below. |
| ESC or F2 | Open setup through `EfiBootManagerGetBootManagerMenu()`, which resolves `PcdBootManagerMenuFile` (`UiApp`). |
| F5 | Cold restart through `gRT->ResetSystem (EfiResetCold, ...)`. |
| F6 | Shutdown through `gRT->ResetSystem (EfiResetShutdown, ...)`. |
| Other keys | Ignored. The timer continues. |

The timer is a one-second periodic event. Each tick decrements the remaining
seconds. At zero, the menu prints `Booting <device> in 0 seconds...`, stalls
500 ms, clears the screen, and calls `EfiBootManagerBoot()` for the highlighted
option. If that call returns, the menu is drawn again and a fresh countdown
starts.

Launching Shell, setup, or reset from the menu stops the timer. If the called
application returns (for example, Shell `exit` or leaving setup), the menu
redraws and restarts the full configured countdown. Only unhandled keys leave
the timer running; there is no "any key cancels the countdown for good"
behavior.

`PcdPlatformBootTimeOut` values `0` and `0xFFFF` disable the countdown.
Durations depend on the UEFI timer event and firmware timer calibration, so
the screen is not a stopwatch.

## Shell and setup shortcuts

`LaunchShell()` first searches the current raw boot-option array for an option
whose description is exactly `UEFI Shell` and whose path contains a
firmware-volume file node. If found, it boots that option through
`EfiBootManagerBoot()`. Otherwise it looks up the Shell file GUID
`7C04A583-9E3E-4F1C-AD65-E05268D0B4D1` in any firmware volume, calls
`LoadImage()` and `StartImage()`, then unloads the image when it returns. This
fallback keeps F3 useful even if the Shell boot option is absent or inactive.
See [UEFI Shell](shell.md).

`LaunchSetup()` asks the boot manager for its configured setup/menu option,
logs its option number and description, boots it, and frees the option. It
uses the standard `UiApp` path, so changed setup variables are handled by the
same HII and boot-manager code as a normal setup launch. The boot list is not
re-enumerated after setup returns; it redraws the options loaded when the menu
opened.

## Registration and shortcuts

In `PlatformBootManagerBeforeConsole()`:

- `PcdSetupMenuKey` (`0x0017`, ESC) and `SCAN_F2` are mapped to the
  `UiApp` boot-manager option returned by `EfiBootManagerGetBootManagerMenu()`.
- `PcdBootMenuKey` (`0x0016`, F12) is mapped to the hidden `BootManagerMenuApp`
  option returned by `GetBootManagerMenuAppOption()`.
- `PlatformBootManagerAfterConsole()` registers the FV Shell option with
  description `UEFI Shell` (unless the removed USB diagnostic overlay is
  compiled in). It does not register a front-page key in the current tree.

Key remapping uses the normal coreboot EDK2 options
`CONFIG_EDK2_BOOT_MENU_KEY` and `CONFIG_EDK2_SETUP_MENU_KEY`. The default values
above are fixed PCDs in
[`DasharoPayloadPkg.dec`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dec)
unless overridden by the build.

## Historical front page and current status

The repository retains the Dasharo front-page application
(`DasharoPayloadPkg/FrontPage`) and compiles it into the firmware volume. It
was an earlier default screen with **Boot Menu**, **UEFI Settings**, **UEFI
Shell**, and **Continue** actions and its own F3/F12/F2/ESC handling.

However, commit `88fb535c9b` in the EDK2 checkout removed the F11 front-page
registration and launch path. There is now:

- no `PcdFrontPageKey` key binding or `PcdFrontPageKey` consumer in BDS;
- no auto-launch fallback to `PcdFrontPageFile` when the boot list returns;
- no F11 handler in `BootManagerMenuApp`;
- a `FrontPage` binary that is built but not reachable through the normal
  boot path.

`PcdFrontPageFile`, `PcdFrontPageKey`, and `PcdBootDeviceListFile` remain in
the DSC/DEC but are not used by the current BDS. Treat the front page and any
older documentation that promises F11 fallback as historical. The current
in-tree help strings contain only the three lines listed above.

The same commit also changed DXE image handoff: images loaded from a firmware
volume (recognized by a `MEDIA_PIWG_FW_FILE_DP` path) are treated as firmware
UI and do not trigger the OS-image framebuffer handoff. Shell and firmware
applications therefore remain visible instead of being restored behind an OS
loader's display transition.

## Verification boundary

The launch condition, filtering, keys, countdown, string text, shell fallback,
and front-page removal above are **verified statically** from the pinned EDK2
checkout. `CONFIG_EDK2_BOOT_TIMEOUT=10` and the key values are verified from
the G4DEL configuration. There is no retained board capture of the current
menu, its countdown, Up/Down selection, or each shortcut. A board test must
also distinguish serial-console input from USB/PS2 keyboard input and record
the exact firmware image; see [Evidence and images](evidence_and_images.md).

---

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](README.md) · [Glossary](glossary.md) · [Evidence and images](evidence_and_images.md) · [Commit audit](commit_audit.md)
