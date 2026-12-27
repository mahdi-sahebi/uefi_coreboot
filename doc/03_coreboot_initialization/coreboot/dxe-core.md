# DXE core

![Summary card](cards/dxe-core.png)

DXE Core consumes the PEI HOB list, creates UEFI boot and runtime services,
dispatches DXE drivers, installs protocols, and prepares the platform for the
boot-device manager.

**Owner:** EDK2 DXE Core. Coreboot has already handed off at this point.

## Source links

- [`DxeMain.c`](../../../payloads/external/edk2/workspace/dasharo/MdeModulePkg/Core/Dxe/DxeMain/DxeMain.c) — DXE entry and dispatcher setup.
- [G4DEL DXE guide](../../12_dxe_core/dxe_core.md) — repository-specific driver and protocol notes.

## How to inspect it

Use the first DXE entry marker, driver dispatch messages, protocol installation,
and the transition to BDS. DXE services are available only after this stage.
