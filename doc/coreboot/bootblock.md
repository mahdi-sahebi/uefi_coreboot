# Bootblock

![Summary card](../images/cards/coreboot/bootblock.png)

Bootblock is the first C-capable coreboot stage. It initializes the timer,
console, basic SoC services, and board-specific early hardware, then calls
`run_romstage()`.

**Owner:** coreboot bootblock. **Used by:** coreboot before the EDK2 payload.

## G4DEL responsibilities

- Common ordering is in [`src/lib/bootblock.c`](../../src/lib/bootblock.c).
- Xeon-SP early setup is in [`src/soc/intel/xeon_sp/bootblock.c`](../../src/soc/intel/xeon_sp/bootblock.c).
- G4DEL opens LPC decode windows and configures AST2600 SUART1 at `0x2f8` in [`src/mainboard/gooxi/g4del/bootblock.c`](../../src/mainboard/gooxi/g4del/bootblock.c).

## How to inspect it

Use the bootblock start/end timestamps and the first `[COREBOOT]` banner. A
bootblock log proves console setup reached C code; it does not prove DRAM is
ready.
