# Logo and boot splash

![Summary card](../images/cards/coreboot/logo.png)

The logo is a bitmap asset packaged into CBFS. Coreboot can publish logo data
and framebuffer information through its table/CBMEM handoff; EDK2 may use the
same display path for the splash and menu.

**Owner:** coreboot packages the logo and publishes the handoff metadata;
EDK2 consumes the framebuffer/logo path for UEFI graphics.

## G4DEL paths

- Input asset: [`Documentation/coreboot_logo.bmp`](../../Documentation/coreboot_logo.bmp).
- Coreboot logo/table handling: [`src/lib/coreboot_table.c`](../../src/lib/coreboot_table.c).
- Build setting: [`payloads/external/edk2/Kconfig`](../../payloads/external/edk2/Kconfig).
- Detailed notes: [Boot splash](../g4del_boot_menu/boot_splash.md).

## How to inspect it

Confirm the input file, CBFS `BOOTSPLASH`/logo entries, table logo record, and
EDK2 graphics settings. A packaged logo is not evidence of visible output.
