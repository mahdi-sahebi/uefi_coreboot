# SMMSTORE

![Summary card](cards/smmstore.png)

SMMSTORE is persistent firmware storage mediated by System Management Mode.
It gives UEFI variable services a protected backing region instead of allowing
ordinary DXE code to write the flash directly. G4DEL reserves a 256 KiB
SMMSTORE region and uses the v2 interface.

**Owner:** coreboot SMMSTORE region/driver and the EDK2 variable-store
consumer. **Used by:** coreboot reserves and services the flash region; EDK2
uses it for UEFI variable persistence.

## Source links

- Coreboot configuration and region integration: [`src/drivers/smmstore/Kconfig`](../../../src/drivers/smmstore/Kconfig), [`src/mainboard/gooxi/g4del/board.fmd`](../../../src/mainboard/gooxi/g4del/board.fmd).
- EDK2-facing implementation: [`SmmStore.c`](../../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/Library/SmmStoreLib/SmmStore.c), [`SmmStoreFvbRuntime.c`](../../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SmmStoreFvb/SmmStoreFvbRuntime.c).

## How to inspect it

Verify the `SMMSTORE` FMAP area, `CONFIG_SMMSTORE_SIZE`, and SMMSTORE v2
configuration in the build. Runtime persistence still requires a controlled
write/reboot/read test.

See [the detailed SMMSTORE guide](../../01_uefi_concepts/smmstore/smmstore.md).
