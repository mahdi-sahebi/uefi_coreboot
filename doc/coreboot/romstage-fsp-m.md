# Romstage and FSP-M

![Summary card](../images/cards/coreboot/romstage-fsp-m.png)

Romstage runs before permanent DRAM is available. It supplies FSP-M with the
board's memory UPDs, invokes memory initialization/training, and establishes
the permanent-memory environment used by ramstage.

**Owner:** coreboot romstage plus Intel FSP-M. **Used by:** coreboot; EDK2
receives the resulting memory/HOB handoff later.

## G4DEL responsibilities

- Board UPD changes and IIO routing: [`src/mainboard/gooxi/g4del/romstage.c`](../../src/mainboard/gooxi/g4del/romstage.c).
- Sapphire Rapids romstage entry: [`src/soc/intel/xeon_sp/spr/romstage.c`](../../src/soc/intel/xeon_sp/spr/romstage.c).
- Generic FSP-M call and HOB/CBMEM reservation: [`src/drivers/intel/fsp2_0/memory_init.c`](../../src/drivers/intel/fsp2_0/memory_init.c).

## How to inspect it

Look for the FSP-M return status, memory-training messages, and the transition
to ramstage. Do not equate an FSP-M return with a complete OS memory map.
