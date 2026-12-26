# OS loader boundary

![Summary card](../images/cards/coreboot/os-loader.png)

The OS loader is outside coreboot. EDK2 BDS starts the selected EFI
application, which may be `BOOTX64.EFI`, a distribution loader, or another
firmware application. After the payload jump, no coreboot code runs.

**Owner:** EDK2 BDS and the selected EFI application. **Not owned by:**
coreboot after `payload_run()`.

## Source links

- Coreboot handoff boundary: [`src/lib/prog_loaders.c`](../../src/lib/prog_loaders.c).
- Generic EDK2 BDS entry: [`BdsEntry.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Universal/BdsDxe/BdsEntry.c).
- G4DEL boot policy: [`PlatformBootManager.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c).

## Exact boundary

The coreboot handoff boundary is [`payload_run()`](../../src/lib/prog_loaders.c).
Coreboot owns the stages before that function. EDK2 owns SEC/PEI/DXE/BDS and
the call that starts the selected EFI application.

## How to read logs

Coreboot markers describe hardware initialization, tables, CBMEM, and payload
loading. EDK2 markers describe HOBs, DXE, BDS, ExitBootServices, and the OS
image. Do not attribute an EDK2 failure to a coreboot stage without a marker
that proves the boundary was not crossed.
