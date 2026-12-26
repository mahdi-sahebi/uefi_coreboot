# Boot splash and the G4DEL logo path

![Visual table of contents for Boot splash and the G4DEL logo path](g4del_boot_menu-boot_splash.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The G4DEL image carries the coreboot logo in a dedicated 1 MiB `BOOTSPLASH`
CBFS region and passes it to the EDK2 UEFI payload through a coreboot-table
record. The build also has a separate, native coreboot graphical splash
feature; on this board the native feature is off and the logo is consumed by
the UEFI payload's logo path. This page separates those two mechanisms and
records the exact packaging and handoff evidence.

The enclosing flash layout is on the [board.fmd page](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md) and the
UEFI graphics concepts are on [UEFI concepts](../01_uefi_concepts/uefi_concepts.md). Display
bring-up itself is covered in [boot enablement](../g4del_boot_menu/boot_enablement.md).

## Two different boot-splash mechanisms

Coreboot and EDK2 can each draw a splash image. Do not conflate them.

| Mechanism | Kconfig / source | Current G4DEL state | What it does |
| --- | --- | --- | --- |
| Native coreboot bootsplash | `CONFIG_BOOTSPLASH`, `CONFIG_BOOTSPLASH_IMAGE`, `src/lib/bootsplash.c`, `src/include/bootsplash.h` | `CONFIG_BOOTSPLASH` not set, `CONFIG_BOOTSPLASH_IMAGE` not set | Coreboot itself draws an image from a `bootsplash.jpg`/CBFS bootsplash file before handing off. |
| Coreboot-table logo for the EDK2 payload | `CONFIG_BOOTSPLASH_REGION_LOGO_FILE`, `tianocore_logo_load()` in `src/lib/coreboot_table.c` | `Documentation/coreboot_logo.bmp` | Coreboot packages `logo.bmp` into the `BOOTSPLASH` region and advertises the logo CBMEM buffer through `LB_TAG_LOGO`; the UEFI payload's logo support consumes it. |
| EDK2 boot logo | EDK2 `MdeModulePkg/Logo/LogoDxe.inf`, `Logo.c` | `CONFIG_EDK2_BOOTSPLASH_FILE` points at the same `Documentation/coreboot_logo.bmp` | The UEFI logo driver picks the logo source and draws it through GOP. |

The important G4DEL distinction is that enabling the UEFI logo path is not
the same as selecting native `CONFIG_BOOTSPLASH`. The current configuration
uses the second and third rows, not the native bootsplash.

## Packaging into the `BOOTSPLASH` region

The region is declared in
[`src/mainboard/gooxi/g4del/board.fmd`](../../src/mainboard/gooxi/g4del/board.fmd):

```text
SI_BIOS@0x3000000 0x1000000 {
	SMMSTORE(PRESERVE) 256K
	BOOTSPLASH(CBFS) 1M
	FMAP 0x800
	COREBOOT(CBFS)
}
```

Resolved in the 64 MiB layout, `BOOTSPLASH` starts at `0x03040000` (relative
to flash) and is 1 MiB (`0x00100000`). It is a CBFS container, not a raw
fixed image at the start of the region. The post-build rule in the root
[`Makefile`](../../Makefile) (`branding_bootsplash_region`, controlled by
`CONFIG_BOOTSPLASH_REGION_LOGO_FILE`) removes any prior `BOOTSPLASH/logo.bmp`
and adds the configured file with:

- CBFS region `BOOTSPLASH`,
- file name `logo.bmp`,
- raw file type (`-t raw`),
- LZMA compression (`-c lzma`).

The exact command shape is `cbfstool ... add -r BOOTSPLASH -n logo.bmp -t raw
-c lzma` with the configured path. The Makefile removes the old file first so
repeated builds or updated logo inputs replace it cleanly. The generic CBFS
format and region add/remove semantics are documented in the
[coreboot CBFS documentation](https://doc.coreboot.org/lib/cbfs.html).

The default logo input on the G4DEL board is
[`Documentation/coreboot_logo.bmp`](../../Documentation/coreboot_logo.bmp),
a generic coreboot logo rather than Gooxi vendor artwork. It is referenced
by both `CONFIG_BOOTSPLASH_REGION_LOGO_FILE` and
`CONFIG_EDK2_BOOTSPLASH_FILE` in the current configuration. Do not claim it
is a vendor logo or a boot-screen screenshot.

## Handoff to the payload

Coreboot has two related but distinct pieces on the EDK2 path:

1. The logo file is stored in the `BOOTSPLASH` CBFS region as `logo.bmp`.
2. `tianocore_logo_load()` in
   [`src/lib/coreboot_table.c`](../../src/lib/coreboot_table.c) allocates a
   CBMEM buffer with ID `CBMEM_ID_TIANOCORE_LOGO` (`0x42475254`) and loads
   `logo.bmp` into it using `cbfs_unverified_area_alloc("BOOTSPLASH",
   "logo.bmp", logo_cbmem_allocator, ...)`.

The loader is a CBMEM-ready hook. If the CBFS file is missing or the CBMEM
allocation fails, the function returns an error and logs a diagnostic rather
than inventing a logo. The successful path creates a CBMEM logo region and
adds the coreboot-table logo record: `add_cbmem_pointers()` maps the CBMEM ID
to `LB_TAG_LOGO` (`0x00a0`), and the payload's
[`CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c)
looks up `CB_TAG_LOGO`. The EDK2 logo driver is built from
[`LogoDxe.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Logo/LogoDxe.inf)
with implementation in
[`Logo.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Logo/Logo.c).

This split gives two independent failure points:

| Failure | Where to check | Evidence needed |
| --- | --- | --- |
| Logo missing from flash | `cbfstool print -r BOOTSPLASH`; Makefile rule; `CONFIG_BOOTSPLASH_REGION_LOGO_FILE` | Build layout and CBFS listing. |
| Logo at wrong size/format | CBFS file size/type/compression and decode result | File hash/format check and image build log. |
| Logo loaded but not published | `tianocore_logo_load()` diagnostics; blank `LB_TAG_LOGO`/CBMEM region | Coreboot console/CBMEM dump. |
| Payload cannot render | `CB_TAG_LOGO` parse, GOP initialization, EDK2 logo driver, display output | Payload serial log and physical screen check. |

The packaged logo and the mapped logo CBMEM buffer are source/build evidence;
they do not prove that the payload reached BDS or that a monitor showed the
image.

## Evidence from the local 2026-12-26 build

The local `build/coreboot.rom` (67,108,864 bytes, modified
`2026-12-26 04:59:41 +0400`, SHA-256
`687e6f87b666f5e5e94af8d84982cd29f2c6003d145191269e9531be4367d477`)
was inspected with `cbfstool`. Its `BOOTSPLASH` region is at `50593792`
(`0x03040000`) and is 1 MiB. The region/file inspection found `logo.bmp` as
raw LZMA data with:

- compressed size: 5,172 bytes,
- decompressed size: 200,138 bytes,
- region: `BOOTSPLASH`,
- name: `logo.bmp`.

That is packaging evidence: the file is present and LZMA-compressed as the
Makefile rule intends. It is not proof of physical display or of what is
currently flashed on the board. The older `build/09-26_boot-menu.rom` is no
longer present in this checkout; do not cite it as the current artifact.

## Build-time verification

The intended checks are:

```sh
# Confirm the region and the logo file inside it.
build/util/cbfstool/cbfstool build/coreboot.rom layout
build/util/cbfstool/cbfstool build/coreboot.rom print -r BOOTSPLASH

# Inspect the logo file's size/compression without changing regions.
build/util/cbfstool/cbfstool build/coreboot.rom extract -r BOOTSPLASH \
  -n logo.bmp -f /tmp/g4del-logo.bmp
```

The extract step is read-only with respect to the ROM; compare the extracted
file to the configured input and record the ROM hash. The full build
procedure, including IFD/ME/GbE inputs, is in the [build guide](../build.md).
The generated flashmap and preservation details are in
[board.fmd](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md).

## Relationship to GOP and the boot menu

The logo is only the first display step. UEFI Graphics Output Protocol (GOP)
must be initialized for the payload to draw the logo and boot menu; the
graphics handoff is described in
[boot enablement](../g4del_boot_menu/boot_enablement.md#graphics-and-framebuffer) and in
[UEFI concepts](../01_uefi_concepts/uefi_concepts.md#gop-display-and-the-logo-path). If the
display stays dark, check in this order:

1. Coreboot framebuffer information in the coreboot table/CBMEM.
2. GOP installation in the EDK2 payload.
3. The logo file and `LB_TAG_LOGO` handoff.
4. EDK2 BDS/front-page and boot-menu output.
5. Physical cable/monitor and board-specific display routing.

Do not diagnose a dark screen as a missing logo until GOP and the
framebuffer handoff are confirmed.

## Related pages

- [UEFI concepts](../01_uefi_concepts/uefi_concepts.md)
- [CBMEM](../01_uefi_concepts/cbmem.md) — `LB_TAG_LOGO`, CBMEM logo buffer.
- [board.fmd](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md) — `BOOTSPLASH(CBFS) 1M` at `0x03040000`.
- [menuconfig](../06_menuconfig/menuconfig.md) — `BOOTSPLASH_REGION_LOGO_FILE`, native vs EDK2
  logo options.
- [Boot enablement](../g4del_boot_menu/boot_enablement.md) — graphics, GOP, front page, menu,
  Shell.
- [Problems and fixes](../g4del_boot_menu/bugs_and_fixes.md) — observed graphics/splash issues
  and their evidence limits.
- [evidence and images](../g4del_boot_menu/evidence_and_images.md) — tracked logo asset and
  capture provenance.
