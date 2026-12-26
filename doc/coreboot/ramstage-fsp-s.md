# Ramstage and FSP-S

![Summary card](../images/cards/coreboot/ramstage-fsp-s.png)

Ramstage executes with permanent memory. It enumerates devices, assigns
resources, creates tables, runs board diagnostics, and calls FSP-S for silicon
initialization before loading the payload.

**Owner:** coreboot ramstage plus Intel FSP-S. **Used by:** coreboot before
`payload_run()`; the EDK2 payload consumes the published tables afterward.

## G4DEL responsibilities

- G4DEL configuration and FMAP/framebuffer diagnostics: [`src/mainboard/gooxi/g4del/ramstage.c`](../../src/mainboard/gooxi/g4del/ramstage.c).
- Sapphire Rapids chip initialization: [`src/soc/intel/xeon_sp/spr/chip.c`](../../src/soc/intel/xeon_sp/spr/chip.c).
- FSP-S wrapper and return handling: [`src/drivers/intel/fsp2_0/silicon_init.c`](../../src/drivers/intel/fsp2_0/silicon_init.c).

## How to inspect it

Correlate `[GX-CONFIG]`, `[GX-GFX]`, `[GX-FMAP]`, FSP-S status, and device
enumeration messages. This is still coreboot; UEFI boot services do not exist.
