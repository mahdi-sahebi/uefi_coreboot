# UEFI Shell

![Visual table of contents for the UEFI Shell](../images/cards/g4del_boot_menu-shell.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The UEFI Shell is an EFI application that runs before an operating system. It
provides built-in commands for inspecting firmware devices, drivers, protocols,
PCI functions, memory maps, variables, and filesystems, and for launching EFI
programs. It is not Linux: commands such as `lsblk`, `lspci`, `dmesg`, and
`sudo` do not exist in the Shell.

For the package-level build path and runtime dispatch path, see
[ShellPkg build](../13_edk2_packages/shellpkg_build.md) and
[ShellPkg execution](../13_edk2_packages/shellpkg_execution.md).

## How G4DEL builds and starts it

- `CONFIG_EDK2_HAVE_EFI_SHELL=y` in the G4DEL `.config` enables Shell support.
  The EDK2 Makefile passes `-D SHELL_TYPE=NONE` only when that option is not
  `y`.
- [`DasharoPayloadPkg.dsc`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/DasharoPayloadPkg.dsc)
  defaults `SHELL_TYPE` to `BUILD_SHELL`, so the Shell is built from
  `ShellPkg/Application/Shell/Shell.inf` rather than taking a prebuilt binary
  from `ShellBinPkg`.
- The FDF includes the Shell in the firmware volume when `SHELL_TYPE` is
  `BUILD_SHELL`.
- The Shell file GUID is `7C04A583-9E3E-4F1C-AD65-E05268D0B4D1`
  (`gUefiShellFileGuid`).

BDS registers it in `PlatformBootManagerAfterConsole()`:

```c
SyncFvBootOption (PcdGetPtr (PcdShellFile), L"UEFI Shell", FALSE, FALSE);
```

That call confirms that a firmware-volume file exists and creates or updates a
boot option named `UEFI Shell`. The boot-device list filters firmware-volume
file options out of its visible device list, so the Shell is normally opened
with **F3** instead of being selected as a disk device. F3 first tries the
registered `UEFI Shell` option; if it is missing, it loads the file by GUID
directly from any firmware volume.

The normal flow is:

1. Boot Manager Menu opens with its 10-second countdown.
2. Press F3. The menu stops its timer, clears the screen, and starts Shell.
3. Use Shell commands or launch an OS loader manually.
4. Type `exit` (or select the Shell exit command) to return.
5. If the Shell was started from the menu, the menu redraws the boot options
   and starts a fresh countdown. The menu does not re-enumerate boot options
   after the Shell returns.

From setup, a registered Shell boot entry can also be selected through the
boot manager. The USB diagnostic overlay path, disabled by default, registered
the Shell with different arguments and logged the return; that is not the
current normal path.

## Startup files and first use

The Shell is interactive by default. On startup it looks for a script named
`startup.nsh` on mapped filesystems and may prompt with a short countdown
before running it. The G4DEL firmware does not package a `startup.nsh`; an
automatically run script appears only if one is present on a mapped volume.
Press ESC at the startup prompt to skip a script and reach the prompt.

At the prompt, start with read-only discovery:

```text
help
map
map -r
fs0:
ls
help bcfg
bcfg boot dump
```

`map` lists filesystem, block, and device mappings. `map -r` refreshes them,
which is useful after attaching or enumerating a USB disk. `fs0:` changes the
current directory to that mapping; use `map` to find the correct number instead
of assuming `fs0` is the intended disk. `help <command>` shows the syntax of
the Shell build actually in the image, which is the authoritative reference
for optional flags.

## Inspecting firmware and devices

Useful Shell commands on this platform:

| Area | Commands and caveats |
| --- | --- |
| Firmware and boot variables | `bcfg boot dump` lists boot entries; `dmpstore` inspects UEFI variables. Use `help bcfg` before changing an entry. |
| Device and driver state | `devices`, `drivers`, `dh`, and `dh -p <ProtocolName>` show handles, drivers, and protocol instances. `connect` and `reconnect` can retry binding. |
| PCI | `pci` lists functions known to EDK2. Syntax is `pci [Bus Dev [Func] [-s Seg] [-i] [-ec ID]]`; there is no `-b` switch. Example: `pci 00 14 00 -i`. |
| Memory | `memmap` shows the UEFI memory map. `dmem` dumps memory; use it only on addresses you understand. |
| Mapped storage | `map -r`, then `fsN:`, `ls`, `cd`, and `type <file>`. |
| Loaded images | `dh -p LoadedImage` and `dh -p DevicePath` help relate handles and device paths. |
| Diagnostics | `g4diag` has only `run [all|hob|memory|acpi|cpu|graphics|console|storage|boot]`; it has no `pci` or `usb` category. |

USB inspection has an extra layer: `dh -p USBIO` and
`dh -p USBHostController2` show USB I/O and host-controller handles, while
`devices` and `drivers` show whether class drivers bound. There is no built-in
`usb` command and no `lsusb`. See [USB](usb.md) and [PCI](pci.md).

Useful read-only Linux equivalents outside the firmware are `lsblk` for block
devices and `lspci` for the PCI tree. Comparing their output with the Shell is
often the fastest way to distinguish "firmware did not enumerate the device"
from "Linux did not bind a driver".

## Running EFI files and boot entries

The Shell can launch an EFI application or OS loader by typing its path, for
example:

```text
fs0:
cd \EFI\BOOT
BOOTX64.EFI
```

The firmware must have a driver for the filesystem and the executable must
match the EDK2 build's supported machine type. A successful launch may not
return: an OS loader takes over the machine and eventually calls
ExitBootServices(). A returned error from the Shell is a firmware/loader
startup failure, not a Linux kernel log.

`bcfg` changes persistent boot variables through the firmware's variable
services. On G4DEL those variables live in SMMSTORE, so edits survive a warm
reset and are visible on the next boot. Make a note of the original entry
before reordering or deleting one; a mistyped entry can make the system boot
the wrong device until setup or a recovery image is used.

On the G4DEL configuration, the serial console and linear-framebuffer console
are both possible output paths, and serial redirection is enabled by default.
The exact Shell prompt and keyboard behavior over serial or USB still need a
board capture. If input does not work, verify the keyboard's USB binding and
the serial terminal settings before changing Shell code.

## Common failure interpretation

- **F3 does nothing:** check that Shell support was built (`SHELL_TYPE` and
  `CONFIG_EDK2_HAVE_EFI_SHELL`), that the Shell is in the firmware volume, and
  that the key reaches the menu's input path.
- **A command is missing:** run `help`; different Shell builds include
  different command sets. A Linux-only command is expected to be missing.
- **A device appears in `map` but no filesystem:** it may be raw/unformatted,
  partitioned with an unsupported filesystem, or not yet enumerated. Compare
  `devices`, `map -r`, and Linux block-device output.
- **An EFI loader starts but the OS does not:** the Shell returns to the menu
  only when the image returns. Check the menu behavior and the OS boot trace;
  do not infer success from the Shell command prompt disappearing.
- **The display is garbled or the serial prompt is absent:** this is a console
  selection/mode issue in the firmware build, not evidence about the Shell's
  command implementation. Capture both VGA and SOL if possible.

## Verification boundary

The build wiring, file GUID, F3 fallback code, option registration, and exact
diag command categories are **verified statically** from the pinned sources.
The Shell's complete interactive behavior and every command above were not
re-run on the physical G4DEL during this documentation pass. Treat the
recommended diagnostic sequence as a test plan, not a completed hardware
result; see [Evidence and images](evidence_and_images.md).

---

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](README.md) · [Glossary](glossary.md) · [Evidence and images](evidence_and_images.md) · [Commit audit](commit_audit.md)
