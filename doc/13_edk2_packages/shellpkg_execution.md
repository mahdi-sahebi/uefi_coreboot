# ShellPkg: how the Shell is dispatched and executed

The Shell is a UEFI application. DXE does not run it as a DXE driver during
normal dispatch. DXE first installs the Boot Services and console protocols;
BDS then creates a load option for the Shell and starts its image when the boot
policy or the user selects it.

## Runtime path

```text
DXE Core / DXE drivers
  → BdsEntry()
  → PlatformBootManagerAfterConsole()
  → SyncFvBootOption(PcdShellFile, "UEFI Shell")
  → BootManagerMenuApp or F3
  → LoadImage() / StartImage()
  → Shell application entry
  → command loop or startup.nsh
```

## Registration in BDS

Dasharo registers the Shell after consoles are connected in
[`PlatformBootManager.c:2491`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c#L2491).
`SyncFvBootOption()` checks the Shell file GUID from `PcdShellFile` and creates
or updates the `UEFI Shell` boot option. The helper itself is at
[`PlatformBootManager.c:368`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c#L368).

The generic BDS entry is
[`BdsEntry.c`](../../payloads/external/edk2/workspace/dasharo/MdeModulePkg/Universal/BdsDxe/BdsEntry.c).
Dasharo's platform boot manager is invoked from that BDS environment; it is
not a second Shell entry point.

## Starting the image

The boot manager menu resolves the Shell load option and calls UEFI image
services. The Shell image is loaded from the firmware volume by its file GUID,
then its application entry is invoked by `StartImage()`. The Shell source is
[`Shell.c`](../../payloads/external/edk2/workspace/dasharo/ShellPkg/Application/Shell/Shell.c)
and the module contract is
[`Shell.inf`](../../payloads/external/edk2/workspace/dasharo/ShellPkg/Application/Shell/Shell.inf).

In the Dasharo menu, F3 selects the Shell path. The related front-page key
handling is in
[`FrontPage.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/FrontPage/FrontPage.c#L570),
while the boot-manager-menu application is
[`BootManagerMenu.c`](../../payloads/external/edk2/workspace/dasharo/MdeModulePkg/Application/BootManagerMenuApp/BootManagerMenu.c).

## Inputs and outputs at runtime

| Stage | Inputs | Outputs |
| --- | --- | --- |
| BDS registration | DXE Boot Services, `PcdShellFile`, Shell FV file | `UEFI Shell` boot option |
| Image start | Boot option/device path, Shell PE/COFF image, console protocols | Shell image handle and Shell protocols |
| Shell initialization | `EFI_SYSTEM_TABLE`, `EFI_SHELL_PARAMETERS_PROTOCOL`, filesystem/device protocols | Interactive prompt, command registry, mapped filesystems |
| Command execution | User command, `startup.nsh`, protocol/device state | Command output, EFI status, files/variables/device changes |
| Exit | `exit` command or returned application status | Control returns to the caller, usually BDS/menu; an OS loader may instead call `ExitBootServices()` |

The Shell's startup script is not embedded by this payload. If a mapped
filesystem contains `startup.nsh`, Shell may execute it during initialization;
otherwise it enters the interactive prompt. Commands are supplied by the
linked command libraries in the DSC, so the exact command set is build-specific.

## What must be true for execution

1. `SHELL_TYPE` must select `BUILD_SHELL`, `MIN_BIN`, or `UEFI_BIN`.
2. The FDF must place the selected Shell image in the DXE FV.
3. DXE must provide console and image services.
4. BDS must find `PcdShellFile` and register the FV boot option.
5. The input path (keyboard, serial, or menu key) must reach the boot manager.

If F3 does nothing, inspect these five boundaries in order; do not assume a
Shell source/build problem before proving the image is present and the BDS
option exists.
