# Coreboot table and CBMEM

![Summary card](../03_coreboot_initialization/coreboot/cards/coreboot-table-cbmem.png)

The coreboot table is a serialized handoff record. It describes memory,
console, framebuffer, ACPI pointers, CBMEM records, and other platform data.
CBMEM is the dynamic shared-memory area where coreboot keeps those records and
objects such as the console buffer, HOB pointer, and logo data.

**Owner:** coreboot writes the table and allocates CBMEM; EDK2 parses the
published records after payload entry.

## Source links

- [`src/lib/coreboot_table.c`](../../src/lib/coreboot_table.c) — table writer and record emitters.
- [`src/lib/imd_cbmem.c`](../../src/lib/imd_cbmem.c) — CBMEM allocator and recovery logic in this checkout. The requested `src/lib/cbmem.c` path is not present; CBMEM is split across `imd_cbmem.c`, `cbmem_console.c`, and `cbmem_stage_cache.c`.
- [`src/mainboard/gooxi/g4del/ramstage.c`](../../src/mainboard/gooxi/g4del/ramstage.c) — board diagnostics before payload load.

## How to inspect it

Use `cbmem -l`/`cbmem -c` on a running target and compare the table's memory,
framebuffer, and CBMEM references with the `[GX-FMAP]` diagnostics. EDK2's
`CbParseLib.c` parses this handoff; it does not make the table a UEFI protocol.
