# BDS

![Summary card](cards/bds.png)

Boot Device Selection applies platform policy after DXE has produced the
available handles and boot options. It displays the boot menu, handles setup
and Shell shortcuts, and starts the selected EFI application.

**Owner:** EDK2 BDS and G4DEL platform policy. Coreboot is no longer running.

## Source links

- [`BdsEntry.c`](../../../payloads/external/edk2/workspace/dasharo/MdeModulePkg/Universal/BdsDxe/BdsEntry.c) — generic BDS entry.
- [`PlatformBootManager.c`](../../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c) — G4DEL/Dasharo policy.
- [Boot menu guide](../../g4del_boot_menu/boot_menu.md) — current menu behavior and key paths.

## How to inspect it

Separate BDS messages from DXE driver dispatch. A successful BDS selection
means an EFI image was chosen; it does not prove that its OS loader succeeded.
