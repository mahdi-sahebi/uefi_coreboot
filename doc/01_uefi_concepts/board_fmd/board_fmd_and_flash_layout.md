# G4DEL `board.fmd` and flash layout

![Visual table of contents for G4DEL `board.fmd` and flash layout](g4del_boot_menu-board_fmd_and_flash_layout.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The Gooxi G4DEL target uses a 64 MiB SPI flash image (`0x04000000` bytes).
[`src/mainboard/gooxi/g4del/board.fmd`](../../../src/mainboard/gooxi/g4del/board.fmd)
is the source-of-truth description of the layout; the build converts it into
an FMAP and uses the regions to assemble the ROM. The Intel descriptor region
windows are on the [Flash Descriptor page](../flash_descriptor/flash_descriptor.md).

This page documents the **layout, build-input policy, and validation
boundary**, not the current chip contents. An image is identified by its own
hash and, for a board test, by a full-chip readback hash.

## `board.fmd`

```text
FLASH 64M {
	SI_ALL@0x0 0x03000000 {
		SI_DESC@0x0 0x1000
		SI_GBE@0x1000 0x2000
		SI_ME@0x3000 0x2fed000
		SI_DEVICEEXT@0x2ff0000 0x10000
	}
	SI_BIOS@0x3000000 0x1000000 {
		SMMSTORE(PRESERVE) 256K
		BOOTSPLASH(CBFS) 1M
		FMAP 0x800
		COREBOOT(CBFS)
	}
}
```

In coreboot's flash-map description (FMD) language:

- `FLASH`, `SI_ALL`, and `SI_BIOS` are named regions with an explicit size.
- `NAME@offset size` places a region at a fixed offset inside its parent.
- A child without an explicit size, such as `COREBOOT(CBFS)`, fills the
  remaining space after its siblings.
- `(PRESERVE)` marks a region that update tools should preserve.
- `(CBFS)` marks a region that the coreboot build populates as a CBFS
  container.
- `FMAP` reserves space for the generated flash-map metadata itself.

The G4DEL Kconfig selects `BOARD_ROMSIZE_KB_65536` (64 MiB),
`FMDFILE="src/mainboard/$(CONFIG_MAINBOARD_DIR)/board.fmd"`, and
`SMMSTORE_V2` with `CONFIG_SMMSTORE_SIZE=0x40000`. The defconfig uses the
tracked ASRock SPC741D8 descriptor/ME/GbE inputs and does not select
`HAVE_DEVICE_EXP1_BIN`. Because the custom FMD describes the layout, the
ordinary `CBFS_SIZE` fallback is not the governing size for this board; see
[menuconfig](../../06_menuconfig/menuconfig.md) and
[`src/mainboard/gooxi/g4del/Kconfig`](../../../src/mainboard/gooxi/g4del/Kconfig).

## Resolved offsets and sizes

The child regions are laid out sequentially inside their parents. For a
64 MiB normalized flash, the resolved layout is:

| Region | Parent | Offset | Size (hex) | Size | Flags / purpose |
| --- | --- | ---: | ---: | ---: | --- |
| `FLASH` | — | `0x00000000` | `0x04000000` | 64 MiB | Whole SPI device. |
| `SI_ALL` | `FLASH` | `0x00000000` | `0x03000000` | 48 MiB | Intel descriptor/ME/GbE area. |
| `SI_DESC` | `SI_ALL` | `0x00000000` | `0x00001000` | 4 KiB | Intel Flash Descriptor. |
| `SI_GBE` | `SI_ALL` | `0x00001000` | `0x00002000` | 8 KiB | GbE configuration region. |
| `SI_ME` | `SI_ALL` | `0x00003000` | `0x02fed000` | 50,253,824 bytes (47.93 MiB) | ME region; fills the gap to `SI_DEVICEEXT`. |
| `SI_DEVICEEXT` | `SI_ALL` | `0x02ff0000` | `0x00010000` | 64 KiB | Device Exp1; no blob currently configured. |
| `SI_BIOS` | `FLASH` | `0x03000000` | `0x01000000` | 16 MiB | Coreboot-controlled BIOS region. |
| `SMMSTORE` | `SI_BIOS` | `0x03000000` | `0x00040000` | 256 KiB | `SMMSTORE(PRESERVE)`, SMMSTORE v2. |
| `BOOTSPLASH` | `SI_BIOS` | `0x03040000` | `0x00100000` | 1 MiB | `CBFS`, boot-logo asset region. |
| `FMAP` | `SI_BIOS` | `0x03140000` | `0x00000800` | 2 KiB | Generated flash-map metadata region. |
| `COREBOOT` | `SI_BIOS` | `0x03140800` | `0x00ebf800` | 15,464,448 bytes (14.75 MiB) | `CBFS`, coreboot stages, FSP, and payload. Ends at `0x04000000`. |

The last byte of `COREBOOT` is `0x03ffffff`, completing the 16 MiB
`SI_BIOS` region. The child sizes add to the parent size:
`0x40000 + 0x100000 + 0x800 + 0xebf800 = 0x1000000`.

![G4DEL BIOS-region layout: SI_BIOS children and total sizes](g4del_bios_region_layout.png)

*PNG layout of the BIOS region generated for this page; metadata only, not a
flash readback.*

## What the build and inspection tools show

`cbfstool <rom> layout` reports the populated CBFS/preserve sections by their
offsets. The current local build `build/coreboot.rom` (67,108,864 bytes,
modified `2026-12-26 04:59:41 +0400`, SHA-256
`687e6f87b666f5e5e94af8d84982cd29f2c6003d145191269e9531be4367d477`)
matches the boundaries above, including:

- `SI_DESC` at 0, `SI_GBE` at 4096, `SI_ME` at 12288, and `SI_DEVICEEXT` at
  50266112.
- `SMMSTORE` at 50331648 with preservation marking.
- `BOOTSPLASH` at 50593792.
- `COREBOOT` at 51644416 (`0x03140800`).

The generated FMAP metadata is not itself a `cbfstool layout` entry; its
offset is the boundary between `BOOTSPLASH` and `COREBOOT`. The generated
FMAP output records the region size (`0x1dc` bytes of metadata inside the
`0x800` slot in the checked configuration). The generated files are
`build/fmap.fmap`, `build/fmap.fmd`, `build/fmap_config.h`, and
`build/fmap.desc`. The older `build/09-26_boot-menu.rom` is no longer present;
use the current `build/coreboot.rom` above and rebuild if the source changes.
The [build guide](../../build.md) describes how to rebuild and inspect.

`src/mainboard/gooxi/g4del/ramstage.c` also records the runtime layout banner
using `CONFIG_ROM_SIZE` and the board directory; a banner is configuration
evidence, not a readback.

## FMAP format and C structures

An **FMAP** (flash map) is coreboot's own serialized partition table for a
firmware image. It is not an Intel standard and is separate from the Intel
Flash Descriptor: the IFD lives in `SI_DESC` at the start of flash and is
parsed by Intel hardware and tools such as `ifdtool`, while the FMAP lives at
`0x03140000` in `FMAP` and is consumed by coreboot, `cbfstool`, and flashing
tools. The G4DEL image contains both, and both must agree with `board.fmd`.

The format is documented in coreboot's
[flashmap documentation](https://doc.coreboot.org/lib/flashmap.html) and
[`Documentation/lib/flashmap.md`](../../../Documentation/lib/flashmap.md). The
build generates it from `board.fmd` through
[`util/cbfstool/fmap_from_fmd.c`](../../../util/cbfstool/fmap_from_fmd.c); the
on-disk definitions are in
[`src/commonlib/bsd/include/commonlib/bsd/fmap_serialized.h`](../../../src/commonlib/bsd/include/commonlib/bsd/fmap_serialized.h),
and the host/parser copy is
[`util/cbfstool/flashmap/fmap.h`](../../../util/cbfstool/flashmap/fmap.h).
The coreboot runtime reader is [`src/lib/fmap.c`](../../../src/lib/fmap.c).

All FMAP fields are little-endian. The exact packed C definitions are:

```c
#define FMAP_SIGNATURE  "__FMAP__"
#define FMAP_VER_MAJOR  1
#define FMAP_VER_MINOR  1
#define FMAP_STRLEN     32

enum fmap_flags {
	FMAP_AREA_STATIC     = 1 << 0, /* 0x0001 */
	FMAP_AREA_COMPRESSED = 1 << 1, /* 0x0002 */
	FMAP_AREA_RO         = 1 << 2, /* 0x0004 */
	FMAP_AREA_PRESERVE   = 1 << 3, /* 0x0008 */
};

struct fmap_area {
	uint32_t offset;                /* relative to struct fmap.base */
	uint32_t size;                  /* bytes */
	uint8_t  name[FMAP_STRLEN];     /* NUL-terminated, max 31 chars */
	uint16_t flags;
} __packed;

struct fmap {
	uint8_t  signature[8];          /* "__FMAP__", 8 bytes, no NUL */
	uint8_t  ver_major;             /* 1 */
	uint8_t  ver_minor;             /* 1 */
	uint64_t base;                  /* firmware base address */
	uint32_t size;                  /* firmware size in bytes */
	uint8_t  name[FMAP_STRLEN];     /* image name */
	uint16_t nareas;
	struct fmap_area areas[];
} __packed;
```

The header is 56 bytes and each area record is 42 bytes. The signatures at the
start of `build/fmap.fmap` are `5f 5f 46 4d 41 50 5f 5f` (`__FMAP__`), followed
by version bytes `01 01`. The generated 64 MiB G4DEL metadata interprets as
base `0x0`, size `0x04000000`, name `FLASH`, and `nareas=10`; its total length is
`56 + 10 * 42 = 476` bytes (`0x1dc`). That is the `FMAP_SIZE` value in
`build/fmap_config.h`; the containing `FMAP` slot is `0x800` bytes, so the
remaining bytes in the slot are padding. `build/fmap.fmap` is the serialized
form; `build/fmap.fmd` is the build tool's text descriptor input, not the
binary table.

The ten serialized area records are flat, not a tree. Parent/child hierarchy
is expressed by containment of offsets and sizes; there is no pointer or depth
field in `struct fmap_area`. The `FLASH` root is represented by the header's
name/size, not by an extra area record. The parsed records are:

| FMAP area | Offset | Size | Flags | Role |
| --- | ---: | ---: | ---: | --- |
| `SI_ALL` | `0x00000000` | `0x03000000` | `0x0000` | Parent span for descriptor, GbE, ME, and Device Exp1. |
| `SI_DESC` | `0x00000000` | `0x00001000` | `0x0000` | Intel flash descriptor. |
| `SI_GBE` | `0x00001000` | `0x00002000` | `0x0000` | GbE region. |
| `SI_ME` | `0x00003000` | `0x02fed000` | `0x0000` | ME region. |
| `SI_DEVICEEXT` | `0x02ff0000` | `0x00010000` | `0x0000` | Device Exp1. |
| `SI_BIOS` | `0x03000000` | `0x01000000` | `0x0000` | Parent span for BIOS subareas. |
| `SMMSTORE` | `0x03000000` | `0x00040000` | `0x0008` | `PRESERVE`; SMMSTORE v2. |
| `BOOTSPLASH` | `0x03040000` | `0x00100000` | `0x0000` | CBFS splash region. |
| `FMAP` | `0x03140000` | `0x00000800` | `0x0000` | This FMAP's own reserved slot. |
| `COREBOOT` | `0x03140800` | `0x00ebf800` | `0x0000` | CBFS coreboot/payload region. |

The `PRESERVE` bit is the only nonzero area flag in this generated FMAP.
`(CBFS)` is an FMD/build directive and does not appear as an FMAP flag; an FMD
`(PRESERVE)` directive is translated to `FMAP_AREA_PRESERVE` by
`fmap_from_fmd.c`. `FMAP_AREA_STATIC`, `FMAP_AREA_COMPRESSED`, and
`FMAP_AREA_RO` are defined by the format but not used here.

At runtime, `src/lib/fmap.c` locates the map using the generated `FMAP_OFFSET`
and `FMAP_SIZE`, checks the signature, and linearly scans
`fmap->areas[0 .. nareas-1]` to find regions and construct `region_device`
windows. The host `flashmap` library exposes `fmap_find()`, `fmap_print()`,
`fmap_create()`, `fmap_append_area()`, and `fmap_find_area()`; the build's
`fmap_from_fmd()` walks the FMD tree and appends absolute-offset records with
`fmap_append_area()`.

## Flash-map diagram

```mermaid
flowchart TB
  subgraph FLASH["FLASH 64 MiB: 0x00000000..0x04000000"]
    direction TB
    subgraph SIALL["SI_ALL 48 MiB: 0x00000000..0x03000000"]
      desc["SI_DESC 0x0000000, 4 KiB"]
      gbe["SI_GBE 0x00001000, 8 KiB"]
      me["SI_ME 0x00003000, 0x02FED000 (47.93 MiB)"]
      exp["SI_DEVICEEXT 0x02FF0000, 64 KiB"]
      desc --> gbe --> me --> exp
    end
    subgraph SIBIOS["SI_BIOS 16 MiB: 0x03000000..0x04000000"]
      smm["SMMSTORE (PRESERVE) 0x03000000, 256 KiB"]
      splash["BOOTSPLASH (CBFS) 0x03040000, 1 MiB"]
      fmap["FMAP 0x03140000, 2 KiB"]
      coreboot["COREBOOT (CBFS) 0x03140800, 0xEBF800"]
      smm --> splash --> fmap --> coreboot
    end
    SIALL --> SIBIOS
  end
```

The retained historical flash-map SVG is the older static view of the same
64 MiB layout:

![G4DEL 64 MiB flash map](../../g4del/images/flash-map.png)

*PNG rendering of the historical flash-map diagram; [SVG source](../../g4del/images/flash-map.svg).
It shows the same region family, but the tables above are the resolved current
`board.fmd` offsets.*

## Relationship to the Intel Flash Descriptor

The first regions in `SI_ALL` correspond to the descriptor region windows
documented on the [Flash Descriptor page](../flash_descriptor/flash_descriptor.md). `board.fmd`
fixes where the build places each blob; the descriptor in `SI_DESC` tells the
hardware which regions are valid. They must agree on a real board:

- `SI_DESC` is 4 KiB at the flash base.
- `SI_GBE`, `SI_ME`, and `SI_DEVICEEXT` follow at the fixed offsets above.
- `SI_BIOS` starts at 48 MiB (`0x03000000`) and is 16 MiB.

The current defconfig supplies tracked ASRock SPC741D8 inputs for descriptor,
ME, and GbE. Those inputs are build inputs, not verified G4DEL factory
contents. Device Exp1 is in the layout but `CONFIG_HAVE_DEVICE_EXP1_BIN` is
not set, so no blob is inserted.

## Preservation and build-input rules

### `SI_DESC`

- `CONFIG_DO_NOT_TOUCH_DESCRIPTOR_REGION=y` is selected in the G4DEL
  configuration.
- `HAVE_IFD_BIN=y` and `CONFIG_IFD_BIN_PATH` supply the descriptor image.
- The descriptor region must not be regenerated accidentally or overwritten
  by an unrelated board layout. The descriptor is an input to the image
  assembly, not a place for payload data.

### `SI_GBE` and `SI_ME`

- Both are supplied as build inputs through `CONFIG_GBE_BIN_PATH` and
  `CONFIG_ME_BIN_PATH`; `HAVE_ME_BIN` and `HAVE_GBE_BIN` are selected.
- The current G4DEL defconfig points to
  `deps/blobs/mainboard/asrock/spc741d8/{descriptor,me,gbe}.bin`. These are
  tracked-region inputs for the current bring-up build path established by
  `45a926bece`; they have not been verified as matching this G4DEL board's
  factory ROM.
- The ME region is populated from `me.bin` during image assembly. Do not
  infer the board's active ME version or configuration from the filename
  alone. The local `me.bin` is shorter than the full `SI_ME` window; see
  [ME/CSE](../me_cse/me_cse.md).

### `SI_DEVICEEXT`

- `5336bacb05` added `HAVE_DEVICE_EXP1_BIN` and `DEVICE_EXP1_BIN_PATH` so an
  `ifdtool` image assembly can preserve a factory Device Exp1 region when a
  blob is available.
- The current G4DEL defconfig has `# CONFIG_HAVE_DEVICE_EXP1_BIN is not set`;
  the 64 KiB region remains part of the map but no Device Exp1 blob is
  inserted. If building from an exact G4DEL factory image, extract the region
  locally, enable the option, point the path at the extracted file, and verify
  the readback. Do not commit extracted proprietary blobs.

### `SI_BIOS`

#### `SMMSTORE(PRESERVE)`

`SMMSTORE` occupies 256 KiB (`0x40000`) because `CONFIG_SMMSTORE_SIZE` is
`0x40000` and `SMMSTORE_V2` is selected. The `PRESERVE` flag instructs
flash-update tooling not to erase it when replacing the rest of the image.
The region is the persistent backing for the UEFI variable store; its block
geometry and protocol are described on the [SMMSTORE page](../smmstore/smmstore.md).
Preservation is a layout policy, not proof that a particular update tool
honored it or that variables survived a flash operation.

#### `BOOTSPLASH(CBFS)`

The 1 MiB `BOOTSPLASH` region is a CBFS container for the logo asset. The
G4DEL configuration sets
`CONFIG_BOOTSPLASH_REGION_LOGO_FILE="Documentation/coreboot_logo.bmp"`, and
the post-build `branding_bootsplash_region` rule adds `logo.bmp` to this
region using raw LZMA compression. Native `BOOTSPLASH`/`BOOTSPLASH_IMAGE` is
not selected. See [boot splash](../../21_boot_splash/boot_splash.md) for the full packaging and
handoff path; a packaged logo does not prove display.

#### `FMAP` and `COREBOOT`

`FMAP` is the generated flash-map metadata. `COREBOOT` is the remaining CBFS
region holding coreboot stages, FSP, and the EDK2 payload; those images are
inside this CBFS rather than in the factory `SI_ALL` area. Changing the
partition sizes above shifts the `COREBOOT` offset and must be paired with a
matching descriptor, a fresh build, and a layout check. Do not edit built ROMs
by hand to move regions.

## Validation steps

From the repository root, the intended checks are:

```sh
# Rebuild from the tracked board configuration.
make defconfig KBUILD_DEFCONFIG=configs/config.gooxi_g4del
make olddefconfig
make

# Verify the generated flash map and CBFS layout.
build/util/cbfstool/cbfstool build/coreboot.rom layout
build/util/cbfstool/cbfstool build/coreboot.rom print -r COREBOOT
build/util/cbfstool/cbfstool build/coreboot.rom print -r BOOTSPLASH
```

Also inspect `build/fmap.fmap` and the generated `fmap_config.h`. The
[build guide](../../build.md) covers host prerequisites and the IFD/ME/GbE input
paths. If you rebuild, record the new `build/coreboot.rom` modification time,
size, and SHA-256; the `2026-12-26` artifact cited above describes that build
only.

Physical acceptance requires flashing a recoverable board, reading back the
full chip, hashing it, and recording the readback separately from the build
artifact. None of the source/layout checks here substitute for that.

## Power-isolation ROM generator

`util/g4del_power_isolation.py` prepares byte-controlled diagnostic ROM
variants for the reported preboot power failure. It is a host-side image
generator, not a flasher and not a board test.

| Item | Value |
| --- | --- |
| ROM size | `0x04000000` (64 MiB) |
| Descriptor | `0x0000000..0x00001000` |
| GbE | `0x00001000..0x00003000` |
| ME | `0x00003000..0x02ff0000` |
| PT / BIOS boundary | `0x02ff0000` / `0x03000000` |
| SMMSTORE end | `0x03040000` |
| HAP byte offset | `0x1d6` |
| Intel descriptor signature | `0x5aa5f00f` |
| Working reference SHA-256 | `50001ff4303e7852b14f9e0ec7013d8e0db6cc9737db2f64f94f201bd4a0789d` |
| Failed reference SHA-256 | `cb0aae73fcaefdbf0d80d2e3ce05b6cc21709ea21e2dfb7b7323a7399a345d66` |

The script validates the reference size and SHA-256, computes changed regions,
and can inspect the result with `cbfstool` for `SI_DESC`, `SI_BIOS`,
`SMMSTORE`, and `COREBOOT`. It writes variants only under the requested output
path. The HAP and descriptor-permission differences remain a **hypothesis**
until a controlled flash, readback, and board capture establish an effect.

## Factory inspection tools

| Tool | What it establishes | Boundary |
| --- | --- | --- |
| `util/g4del_stock.py` | 64 MiB size, Intel descriptor signature, and presence/layout of `SI_DESC`, `SI_BIOS`, `SMMSTORE`, and `COREBOOT`; extraction/comparison support. | It does not prove the input is a G4DEL factory image or that a server contains it. Expected SMMSTORE/BOOTSPLASH sizes are `0x40000`/`0x100000`. |
| `doc/inspection/inspect_server_bin.py` | Read-only IFD/FMAP/region inspection, including signatures and region names. | It expects a 64 MiB image and records the reference SHA-256 `db303ef4cefe79372f508f061d4dafe79cb5d98cfcb84127a7297b4c88100465`; it does not flash or modify. |
| `util/g4del_bios_inventory.py` | Converts a UEFIExtract report into a metadata-only BIOS tree CSV. | It does not export firmware payloads or establish runtime behavior. |
| `ifdtool` | Decodes and validates the Intel Flash Descriptor: signature, `FLMAP` section pointers, `FLREG` regions and sizes, component/master settings, straps, and VSCC entries; `-x` can extract the enabled regions. | It parses IFD metadata only, not UEFI/ME payload semantics, and a successful decode is not a full-chip readback or boot proof. Use the platform selection matching the build (`-p lbg` for G4DEL). |
| `cbfstool` | Prints/inspects FMAP areas, CBFS contents, and the built or extracted image layout. | It assumes the image/FMAP is valid and does not establish that the board can boot or accept a flash write. |
| `binwalk` | Optional signature scanner for candidate headers, archives, compression, and embedded filesystem/file data in an image or region. | Heuristic and may produce false positives or miss signed, compressed, or encrypted data; it does not parse IFD boundaries and is not evidence of a structure without validation. |

### `ifdtool`

`ifdtool` is built with the repository tools and is the primary decoder for
the descriptor region and its region windows. Run one mode per invocation and
use `-p lbg` for the selected G4DEL IFD-v2 decode:

```sh
ROOT=/home/uefi/workspace/uefi_coreboot
TOOL="$ROOT/build/util/ifdtool/ifdtool"
IMG=/path/to/image

# Read-only descriptor/regions/straps/VSCC dump.
"$TOOL" -p lbg -d "$IMG"

# Read-only IFD-vs-FMAP validation on a complete 64 MiB image.
"$TOOL" -p lbg -t "$IMG"

# Export region metadata; writes the named output files.
"$TOOL" -p lbg -f /tmp/g4del-ifd-layout.txt "$IMG"
"$TOOL" -p lbg -F /tmp/g4del-ifd-template.fmd "$IMG"

# Extract active regions from a COMPLETE image only; writes into CWD.
rm -rf /tmp/g4del-ifd-extract && mkdir -p /tmp/g4del-ifd-extract
(cd /tmp/g4del-ifd-extract && "$TOOL" -p lbg -x "$IMG")

# Full option list.
"$TOOL" -h
```

Do not use `-x` on a standalone 4 KiB descriptor: it has no region payload
bytes. Avoid modifying options (`-i`, `-n`, `-s`, `-D`, `-e`, `-l`, `-r`, `-u`,
`-M`, `-S`/`-V`, `-g`, `-E`) for inspection. `-p lbg` matters because it
selects the IFD layout/field interpretation used by the G4DEL build. The
output reports descriptor fields and regions; compare those values with
`board.fmd`, and do not use the generic fallback as a substitute for the
selected platform decode. See [the complete option table and commands on the
Flash Descriptor page](../flash_descriptor/flash_descriptor.md#ifdtool-inspection-options-and-commands)
for `-p lbg`, `-d`, `-t`, `-f`, `-F`, `-x`, and read-only boundaries.

### `binwalk`

`binwalk` is an optional third-party extra, not a coreboot build dependency.
Check whether it is installed, then scan a full image or, preferably, each
separately extracted region:

```sh
command -v binwalk
binwalk /path/to/image-or-region.bin
# Optional recursive extraction; keep output in a separate work directory.
binwalk -eM /path/to/image-or-region.bin
```

When scanning an extracted region, `binwalk` offsets are relative to that
region file; add the region base from `regions.json` (or the layout tables in
this guide) to obtain absolute flash offsets. `binwalk` is useful for
triage—for example, noticing candidate `$FPT`, `$CPD`, `_FVH`, MZ, or
compression/archive signatures—but it is not an IFD parser and its hits must
be validated with `ifdtool`, FV/FFS parsing, or a format-specific parser.
High entropy or a signature match alone does not prove encryption, validity,
or board behavior. If `binwalk` is absent, the inspection helper records
`binwalk_unavailable.txt`; the scan remains optional.

SPI flash-operation tracing in `src/drivers/spi/spi_flash.c` records the actual
read/write/erase operations during a diagnostic run. It can show which offsets
were touched; it cannot by itself establish that a board reached or survived
the operation.

## Provenance workflow

1. Inspect the factory image locally with `ifdtool`/`g4del_stock.py`; record
   its full SHA-256 and the descriptor/GbE/ME/Device Exp1 sizes.
2. Record the exact coreboot commit, EDK2 resolved commit, defconfig, blob
   hashes, FSP input hash, and build command.
3. Build the 64 MiB image and record its SHA-256.
4. Before flashing, compare the planned layout with `board.fmd` and confirm
   `SI_DESC`, `SI_GBE`, `SI_ME`, and `SI_DEVICEEXT` policy.
5. After flashing, read the full chip back and record its SHA-256 with the
   capture. A build artifact hash does not identify the chip; a readback does.

Relevant historical references:
[factory image inventory](../../g4del/factory_image_inventory.md),
[offline image inspection](../../inspection/server_bin_memory_layout.md),
[preboot isolation](../../g4del_preboot_failure_isolation.md), and the
[flash-layout commits](../../g4del_boot_menu/commit_audit.md#key-review-notes).

## Related pages

- [Flash Descriptor](../flash_descriptor/flash_descriptor.md)
- [ME/CSE](../me_cse/me_cse.md)
- [SMMSTORE](../smmstore/smmstore.md)
- [Boot splash](../../21_boot_splash/boot_splash.md)
- [menuconfig](../../06_menuconfig/menuconfig.md)
- [Build and inspection guide](../../build.md)

## Documentation navigation

[Documentation index](../../README.md) · [Current G4DEL guide](../../g4del_boot_menu/README.md) · [Glossary](../../g4del_boot_menu/glossary.md) · [Evidence and images](../../g4del_boot_menu/evidence_and_images.md) · [Commit audit](../../g4del_boot_menu/commit_audit.md)
