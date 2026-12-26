# Payload load

![Summary card](../images/cards/coreboot/payload-load.png)

Payload loading is the last coreboot-owned preparation step. The boot-state
machine writes tables, locates the configured payload in CBFS, validates and
relocates it, then prepares its entry point and arguments.

**Owner:** coreboot. **Used by:** coreboot loads the EDK2 payload; EDK2 begins
executing only after `payload_run()`.

## Source links

- [`src/lib/hardwaremain.c`](../../src/lib/hardwaremain.c) — `BS_PAYLOAD_LOAD` and `BS_PAYLOAD_BOOT` states.
- [`src/lib/prog_loaders.c`](../../src/lib/prog_loaders.c) — `payload_load()` and `payload_run()`.

## How to inspect it

The `[GX] ... phase=payload_load` marker means the loader was entered. The
`payload_run()` handoff marker is the boundary where coreboot stops executing;
an entry marker alone is not proof that EDK2 completed initialization.
