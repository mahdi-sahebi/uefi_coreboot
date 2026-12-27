# ShellPkg: how the Shell is selected and built

`ShellPkg` is an EDK2 package; it is not the same thing as the final Shell
image. The G4DEL platform chooses the Shell variant in the platform DSC and
then places the selected module in the DXE firmware volume through the FDF.

## Build path

```text
DasharoPayloadPkg.dsc
  → SHELL_TYPE = BUILD_SHELL
  → ShellPkg/Application/Shell/Shell.inf
  → Shell libraries and command libraries
  → DasharoPayloadPkg.fdf / DXEFV
  → Shell EFI image in UEFIPAYLOAD.fd
```

The authoritative selection is [`DasharoPayloadPkg.dsc`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/DasharoPayloadPkg.dsc):

- `SHELL_TYPE` defaults to `BUILD_SHELL`.
- `ShellLib` and `BcfgCommandLib` are resolved from `ShellPkg`.
- `Shell.inf` is a component and uses `UefiShellCEntryLib` as its application
  entry wrapper.
- Command libraries are linked as `NULL` libraries, so their commands become
  part of the Shell image.
- `G4delDiagCommand.inf` adds the platform-specific `g4diag` dynamic command.

The component block is visible at
[`DasharoPayloadPkg.dsc:1087`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/DasharoPayloadPkg.dsc#L1087)
and the Shell component at
[`DasharoPayloadPkg.dsc:1113`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/DasharoPayloadPkg.dsc#L1113).
The module's source and file GUID are declared in
[`Shell.inf`](../../payloads/external/edk2/workspace/dasharo/ShellPkg/Application/Shell/Shell.inf).

## Firmware-volume placement

[`DasharoPayloadPkg.fdf:393`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/DasharoPayloadPkg.fdf#L393)
places `Shell.inf` in the DXE firmware volume when `SHELL_TYPE == BUILD_SHELL`.
The same FDF supports two alternatives:

| `SHELL_TYPE` | Result |
| --- | --- |
| `BUILD_SHELL` | Compile `ShellPkg/Application/Shell/Shell.inf` and its command libraries. |
| `MIN_BIN` | Place the prebuilt `ShellBinPkg/MinUefiShell` image. |
| `UEFI_BIN` | Place the prebuilt `ShellBinPkg/UefiShell` image. |
| `NONE` | Do not include a Shell image. |

Therefore, a Shell source directory alone does not prove that Shell is in the
payload. Confirm the DSC component, the FDF branch, and the generated DXEFV.

## Build inputs and output

- **Inputs:** `Shell.inf`, `ShellPkg.dec`, Shell library INF files, command
  library INF files, platform PCDs, and `SHELL_TYPE`.
- **Build output:** a PE/COFF UEFI application with file GUID
  `7C04A583-9E3E-4F1C-AD65-E05268D0B4D1` packaged in the DXE FV.
- **Runtime dependency:** the DXE environment must provide console, filesystem,
  Boot Services, and the protocols consumed by Shell commands.

Related runtime behavior is documented in
[ShellPkg execution](shellpkg_execution.md) and the user-facing
[UEFI Shell guide](../g4del_boot_menu/shell.md).
