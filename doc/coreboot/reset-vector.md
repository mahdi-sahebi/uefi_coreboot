# Reset vector

![Summary card](../images/cards/coreboot/reset-vector.png)

The reset vector is the CPU's x86 entry point after reset. It runs from the
reset-mapped flash address with no usable C environment, preserves the BIST
value, clears stale translation state, loads the early descriptor state, and
switches from 16-bit real mode toward protected-mode coreboot entry.

**Owner:** coreboot x86 assembly. **Used by:** coreboot before C code and
before the EDK2 payload exists.

## Responsibility

Establish the minimum CPU execution environment and branch to the bootblock.
It does not initialize DRAM, enumerate devices, or enter UEFI.

## Source links

- [`src/cpu/x86/reset16.S`](../../src/cpu/x86/reset16.S) — reset section and jump to `_start16bit`.
- [`src/cpu/x86/entry16.S`](../../src/cpu/x86/entry16.S) — 16-bit entry, BIST preservation, TLB reset, descriptor setup, and mode transition.

## How to inspect it

Read the first POST markers and the earliest serial output. A failure here
usually produces no normal coreboot log because the console is not initialized.
