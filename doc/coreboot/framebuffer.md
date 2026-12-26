# Framebuffer

![Summary card](../images/cards/coreboot/framebuffer.png)

A framebuffer is a memory window containing pixels plus geometry and stride
metadata. On G4DEL, coreboot configures the linear framebuffer path and
publishes its geometry in the coreboot table; EDK2/GOP then uses that display
information for graphics and boot-menu output.

**Owner:** coreboot publishes the framebuffer metadata; EDK2/GOP consumes it
for UEFI graphics.

## Source links

- [`lb_framebuffer()`](../../src/lib/coreboot_table.c) — exports framebuffer metadata.
- [`ramstage.c`](../../src/mainboard/gooxi/g4del/ramstage.c) — G4DEL graphics diagnostics.
- [Boot enablement](../g4del_boot_menu/boot_enablement.md#graphics-and-framebuffer) — current configuration and evidence limits.

## How to inspect it

Check framebuffer address, width, height, pitch, and pixel format in the table,
then compare them with EDK2 GOP diagnostics. Packaging a framebuffer does not
prove that a monitor displays it.
