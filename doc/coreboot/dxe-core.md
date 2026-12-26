# DXE core

![Summary card](../images/cards/coreboot/dxe-core.png)

DXE Core consumes the PEI HOB list, creates UEFI boot and runtime services,
dispatches DXE drivers, installs protocols, and prepares the platform for the
boot-device manager.

**Owner:** EDK2 DXE Core. Coreboot has already handed off at this point.

## Source links

- [`DxeMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Dxe/DxeMain/DxeMain.c) — DXE entry and dispatcher setup.
- [G4DEL DXE guide](../g4del_boot_menu/dxe_core.md) — repository-specific driver and protocol notes.

## How to inspect it

Use the first DXE entry marker, driver dispatch messages, protocol installation,
and the transition to BDS. DXE services are available only after this stage.
