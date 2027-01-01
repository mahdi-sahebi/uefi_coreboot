# Flash Descriptor and Intel flash regions

![Visual table of contents for Flash Descriptor and Intel flash regions](g4del_boot_menu-flash_descriptor.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The Gooxi G4DEL uses a 64 MiB SPI flash divided by an Intel Flash Descriptor
(IFD, also called the descriptor region) into descriptor, GbE, ME, device
expansion, and BIOS regions. Coreboot does not invent these boundaries: the
descriptor on the flash defines them, and `board.fmd` must agree with the
descriptor the image is built for. This page explains the descriptor
structure, the observed metadata from the local input in this checkout, and
the preservation rules used by the G4DEL build.

The byte-level layout of the board's BIOS region is on
[board.fmd and flash layout](../board_fmd/board_fmd_and_flash_layout.md); the ME image
inside the ME region is on [ME/CSE](../me_cse/me_cse.md).

![G4DEL Flash Descriptor region map: 64 MiB total](g4del_flash_descriptor_regions.png)

*PNG region map generated for this page; offsets and sizes are layout metadata, not a flash readback.*

## Descriptor location and the flash map

The descriptor is stored at the base of flash in the `SI_DESC` region (the
first 4 KiB of the 64 MiB device in the G4DEL layout). The IFD contains a
header and a `frba` region table with 16 `FLREG` entries for IFD v2
(`FLREG0`–`FLREG15`). Each region register encodes a base and limit in 4 KiB
units:

```text
base  = ((flreg & 0x7fff) << 12)
limit = (((flreg >> 16) & 0x7fff) << 12) | 0xfff
```

A region whose base field is `0x7fff` is unused. The observed values for the
local input decode as follows; active windows match the child regions
in [`board.fmd`](../../../src/mainboard/gooxi/g4del/board.fmd).

| Register / region | Register value | Decoded window | G4DEL role |
| --- | ---: | --- | --- |
| `FLREG0` (descriptor) | `0x00000000` | `0x00000000`–`0x00000fff` (4 KiB) | `SI_DESC`; holds the IFD itself. |
| `FLREG1` (BIOS) | `0x3fff3000` | `0x03000000`–`0x03ffffff` (16 MiB) | `SI_BIOS`; coreboot-controlled area. |
| `FLREG2` (ME) | `0x2fef0003` | `0x00003000`–`0x02feffff` (50,253,824 bytes) | `SI_ME`; Intel Management Engine region. |
| `FLREG3` (GbE) | `0x00020001` | `0x00001000`–`0x00002fff` (8 KiB) | `SI_GBE`; GbE configuration region. |
| `FLREG4` (Platform Data) | `0x00007fff` | unused | `SI_PDR` is not present in `board.fmd`. |
| `FLREG5` (Device Exp1) | `0x2fff2ff0` | `0x02ff0000`–`0x02ffffff` (64 KiB) | `SI_DEVICEEXT`; reserved even though no blob is currently configured. |
| `FLREG6` (Secondary BIOS) | `0x00007fff` | unused | `SI_BIOS2`. |
| `FLREG7` (Reserved) | `0x00007fff` | unused | — |
| `FLREG8` (EC) | `0x00007fff` | unused | `SI_EC`. |
| `FLREG9` (Device Exp2) | `0x00007fff` | unused | `SI_DEVICEEXT2`. |
| `FLREG10` (IE) | `0x00007fff` | unused | `SI_IE`. |
| `FLREG11` (10GbE_0) | `0x00007fff` | unused | `SI_10GBE0`. |
| `FLREG12` (10GbE_1) | `0x00007fff` | unused | `SI_10GBE1`. |
| `FLREG13` (Reserved) | `0x00007fff` | unused | — |
| `FLREG14` (Reserved) | `0x00007fff` | unused | — |
| `FLREG15` (PTT) | `0x00007fff` | unused | `SI_PTT`. |

The descriptor header in the inspected input reports `FLMAP0=0x00040003`,
`FLMAP1=0x50100608`, `FLMAP2=0x00000230`, and `FLCOMP=0x249c30f7`. Those
values encode the flash-region base/size fields used by `ifdtool` to locate
the descriptor components; the component density field corresponds to a
64 MiB device. Always decode from the actual descriptor rather than assuming
these constants apply to another board's flash.

## What the descriptor contains

The Intel descriptor is a structured header, not an arbitrary blob. The
source in this tree that decodes it is
[`util/ifdtool/ifdtool.h`](../../../util/ifdtool/ifdtool.h) and
[`util/ifdtool/ifdtool.c`](../../../util/ifdtool/ifdtool.c). The main fields are:

- **FLMAP0/1/2**: locations and counts of the flash-region base addresses,
  component section, master section, and other descriptor components.
- **FLCOMP**: component density and platform generation information.
- **FLREG0–FLREG15**: base/limit windows for descriptor, BIOS, ME, GbE,
  platform data, expansion, EC, 10GbE, and other region slots.
- **Component and master sections**: describe the SPI flash components and
  the masters allowed to access regions.
- **Engine and platform straps**: board-specific security and configuration
  fields; the descriptor is not just a partition table.

The descriptor's region windows and `board.fmd` are two views of the same
partitioning. A changed IFD window with an unchanged FMD, or the reverse, can
make an image inspect correctly in one tool and fail to boot or flash
correctly on hardware.

## Observed local input and tool invocation

The checked-out build input is:

```text
deps/blobs/mainboard/asrock/spc741d8/descriptor.bin
```

A local, git-ignored copy exists at
`deps/blobs/mainboard/gooxi/g4del/descriptor.bin`. The two files are
byte-identical: 4096 bytes with SHA-256
`a71b8c312544d2e0be8e0148d7ad52053e2735ca663a2a55e1c6637fdc6553b4`.
The build configuration points at the tracked ASRock path.

It was inspected as follows (output summarized above):

```text
build/util/ifdtool/ifdtool -p lbg -d deps/blobs/mainboard/asrock/spc741d8/descriptor.bin
```

Important boundary: this file is a tracked **ASRock SPC741D8-region input**
used by the current G4DEL build path after `45a926bece`. It is not a verified
readback from a G4DEL board's factory flash. Its descriptor values are useful
evidence for what the current build consumes, not proof of the board's
programmed IFD. Do not claim otherwise on a board acceptance record.

`ifdtool` is the supported inspection tool in this tree; its layout
documentation is at
[coreboot IFD/layout documentation](https://doc.coreboot.org/util/ifdtool/layout.html).
The G4DEL build invokes `ifdtool` during image assembly through
[`src/southbridge/intel/common/firmware/Makefile.mk`](../../../src/southbridge/intel/common/firmware/Makefile.mk).

### `ifdtool` inspection options and commands

Use `-p lbg` because this build selects the LBG IFD-v2 decode. Modes are
mutually exclusive (`ifdtool` rejects more than one mode per run), and only
`-d`, `-t`, `-h`, and `-v` are read-only. `-f` and `-F` write the named
metadata layout/template file; `-x` writes extracted region files into the
current working directory.

| Option | Effect | Safe use on standalone `descriptor.bin`? |
| --- | --- | --- |
| `-p lbg` | Select platform-specific IFD-v2 parsing and HAP/field quirks used by the G4DEL build. | Yes; put before or with the mode flag. |
| `-d` | Dump signature/header, `FLMAP`s, `FLREG` regions and sizes, component/master settings, straps, VSCC, and OEM bytes. Read-only. | Yes. |
| `-t` | Validate active IFD regions against the image's FMAP. Read-only, but requires both IFD and FMAP. | No: only on a complete 64 MiB built/extracted image. |
| `-f <file>` | Export IFD region windows as a flashrom layout file. | Yes: reads descriptor metadata only; writes `<file>`. |
| `-F <file>` | Export IFD region windows as an FMD template with base/size placeholders. | Yes: reads descriptor metadata only; writes `<file>`. |
| `-x` | Extract every active IFD region to fixed `flashregion_*.bin` filenames in the current directory. | No: only on a full image containing all region bytes; use an empty temporary directory. |
| `-h` / `-v` | Show full usage or binary version. | Yes. |

Do not use write/modify modes for inspection: `-i`, `-n`, `-s`, `-D`, `-e`,
`-l`, `-r`, `-u`, `-M`, `-S`/`-V`, `-g`, and `-E` are for injecting,
rewriting, locking/unlocking, frequency/density changes, or strap/GPR0
changes. `-x` on a standalone 4 KiB descriptor is invalid because the buffer
does not contain the other regions.

```sh
ROOT=/home/uefi/workspace/uefi_coreboot
IMG="$ROOT/deps/blobs/mainboard/asrock/spc741d8/descriptor.bin"
TOOL="$ROOT/build/util/ifdtool/ifdtool"

# Read-only descriptor dump (the inspection command used for this page).
"$TOOL" -p lbg -d "$IMG"

# Discover all supported options and the version.
"$TOOL" -h
"$TOOL" -v

# Metadata exports from the standalone descriptor (safe; writes named files).
"$TOOL" -p lbg -f /tmp/g4del-ifd-layout.txt "$IMG"
"$TOOL" -p lbg -F /tmp/g4del-ifd-template.fmd "$IMG"

# For a COMPLETE 64 MiB image only: extract regions into a clean directory.
FULL_IMG=/path/to/full-64MiB-image.bin
rm -rf /tmp/g4del-ifd-extract
mkdir -p /tmp/g4del-ifd-extract
(cd /tmp/g4del-ifd-extract && "$TOOL" -p lbg -x "$FULL_IMG")

# For a COMPLETE image with an FMAP: read-only IFD-vs-FMAP validation.
"$TOOL" -p lbg -t "$FULL_IMG"
```

On this input, `-f` reports the five active windows (`fd`, `bios`, `me`,
`gbe`, `devexp`), while `-x` on a complete image corresponds to the fixed
filenames `flashregion_0_flashdescriptor.bin`, `flashregion_1_bios.bin`,
`flashregion_2_intel_me.bin`, `flashregion_3_gbe.bin`, and
`flashregion_5_device_exp.bin`. All extracted offsets are relative to the
full image and must be checked against `board.fmd`; standalone descriptor
inspection stops at metadata decoding.

## Byte layout, map registers, and C structures

The descriptor is a 4 KiB little-endian binary. Its first 16 bytes are
reserved/`0xff`; the descriptor signature is at flash offset `0x10`, not at
offset zero. The authoritative C declarations for this tree are in
[`util/ifdtool/ifdtool.h`](../../../util/ifdtool/ifdtool.h); they describe the
on-disk structures consumed by `ifdtool`, not an Intel SDK header. Intel PCH
datasheets describe the corresponding hardware registers and descriptor
sections.

The top-level signature/map header is declared as:

```c
struct __packed fdbar {
	uint32_t flvalsig;  /* 0x0ff0a55a on disk at flash + 0x10 */
	uint32_t flmap0;
	uint32_t flmap1;
	uint32_t flmap2;
	uint32_t flmap3;    /* 500 series and later only */
};
```

`ifdtool` reads the whole input file into a newly allocated byte buffer
`char *image` of `size` bytes. It treats that buffer as raw bytes and casts
the packed C structures onto selected offsets: `find_fd()` scans the raw
buffer in 4-byte steps for the 32-bit signature
`0x0ff0a55a` (little-endian bytes `5a a5 f0 0f`) and returns a `struct fdbar *`
at the matching byte offset. All `FLMAP` pointers below are byte offsets from
the **beginning of that image buffer**, not from the `fdbar` pointer at
`0x10`. The G4DEL layout places the descriptor region at image offset 0, so
both a full 64 MiB image and a standalone 4 KiB `descriptor.bin` use the same
absolute offsets (`0x30`, `0x40`, `0x80`, `0x100`, `0x300`, `0xefc`).

The raw `uint32_t` map words contain both pointer fields and count fields.
For readability, these are the on-disk bitfield layouts (illustrative: the
actual `ifdtool` code uses shifts/masks, and C bitfield layout is
compiler/endian-dependent):

```c
/* Little-endian bitfield views of the raw FLMAP words. */
union ifd_flmap0 {
	uint32_t raw;
	struct {
		uint32_t fcba     : 8;  /* bits  7:0   component section pointer */
		uint32_t nc       : 2;  /* bits  9:8   component count - 1 */
		uint32_t reserved : 6;  /* bits 15:10 */
		uint32_t frba     : 8;  /* bits 23:16  region section pointer */
		uint32_t nr       : 3;  /* bits 26:24  NR field (not used here) */
		uint32_t reserved2: 5;  /* bits 31:27 */
	} __packed bits;
};

union ifd_flmap1 {
	uint32_t raw;
	struct {
		uint32_t fmba       : 8; /* bits  7:0  master section pointer */
		uint32_t nm         : 2; /* bits  9:8  NM field */
		uint32_t reserved   : 6; /* bits 15:10 */
		uint32_t fpsba      : 8; /* bits 23:16 PCH strap section pointer */
		uint32_t strap_len  : 8; /* bits 31:24 strap dword count */
	} __packed bits;
};

union ifd_flmap2 {
	uint32_t raw;
	struct {
		uint32_t fmsba      : 8;  /* bits  7:0 processor strap pointer */
		uint32_t psl        : 16; /* bits 23:8 PSL (ifdtool label) */
		uint32_t reserved   : 8;  /* bits 31:24 */
	} __packed bits;
};
```

For the observed words:

- `flmap0=0x00040003`: `fcba=0x03`, `nc=0` (`component_count=nc+1=1`),
  `frba=0x04`, `nr=0`.
- `flmap1=0x50100608`: `fmba=0x08`, `nm=2`, `fpsba=0x10`,
  `strap_len=0x50` (80).
- `flmap2=0x00000230`: `fmsba=0x30`, `psl=0x0002`.

This build selects the tree's generic `IFD_CHIPSET="lbg"` parser setting
(`ifdtool -p lbg`), which uses the IFD v2 field layout. For this input, only
`flvalsig`, `flmap0`, `flmap1`, and `flmap2` form the 16-byte header at
`0x10`–`0x1f`; `flmap3` is not present (bytes `0x20`–`0x2f` are `0xff`). The five section pointer fields in the three
`FLMAP` words are stored in 16-byte units (`field << 4`):

| Field | Source | Observed raw | Offset from image start | Section |
| --- | --- | ---: | ---: | --- |
| `FCBA` | `FLMAP0[7:0]` | `0x03` | `0x30` | Component section (`struct fcba`). |
| `FRBA` | `FLMAP0[23:16]` | `0x04` | `0x40` | Region section (`struct frba`). |
| `FMBA` | `FLMAP1[7:0]` | `0x08` | `0x80` | Master section (`struct fmba`). |
| `FPSBA` | `FLMAP1[23:16]` | `0x10` | `0x100` | PCH strap section (`struct fpsba`). |
| `FMSBA` | `FLMAP2[7:0]` | `0x30` | `0x300` | Processor strap section (`struct fmsba`). |

The observed map words are `FLMAP0=0x00040003`, `FLMAP1=0x50100608`, and
`FLMAP2=0x00000230`. `FLMAP1[31:24]=0x50` is the strap count (80 dwords in this
input); other count fields are decoded by `ifdtool -d`. The upper map at the
fixed offset `0xefc` (`FLUMAP1=0xc0ff32df`) gives the VSCC table base
`0xdf0` and length `50` (decimal).

### Raw image reads used by `ifdtool`

The descriptor header check and section discovery in
[`util/ifdtool/ifdtool.c`](../../../util/ifdtool/ifdtool.c) reduce to this C
logic (the real functions also perform `PTR_IN_RANGE()` bounds checks):

```c
/* Locate the 16-byte header inside the raw image buffer. */
static struct fdbar *find_fd(char *image, int size)
{
	int i, found = 0;

	for (i = 0; i < (size - 4); i += 4) {
		if (*(uint32_t *)(image + i) == 0x0FF0A55A) {
			found = 1;
			break;
		}
	}
	if (!found)
		return NULL;
	struct fdbar *fdb = (struct fdbar *)(image + i);
	return PTR_IN_RANGE(fdb, image, size) ? fdb : NULL;
}

/* Pointer fields are stored in 16-byte units and are relative to image. */
#define FLMAP_PTR(raw) (((raw) & 0xffu) << 4)
struct fcba  *fcba  = (struct fcba  *)(image + FLMAP_PTR(fdb->flmap0));
struct frba  *frba  = (struct frba  *)(image + FLMAP_PTR(fdb->flmap0 >> 16));
struct fmba  *fmba  = (struct fmba  *)(image + FLMAP_PTR(fdb->flmap1));
struct fpsba *fpsba = (struct fpsba *)(image + FLMAP_PTR(fdb->flmap1 >> 16));
struct fmsba *fmsba = (struct fmsba *)(image + FLMAP_PTR(fdb->flmap2));
uint32_t *flumap1    = (uint32_t *)(image + 4096 - 256 - 4);
```

`find_fcba()`, `find_frba()`, `find_fmba()`, `find_fpsba()`, and
`find_fmsba()` each call `find_fd()` and cast the computed offset to their
section struct. `find_fpsba()` also checks that the full strap region
(`fpsba + strap_len * 4` bytes) stays within the image bounds. `dump_fd()` treats the five pointers as required: if any is
missing or out of range, it prints `FD is corrupted!` and does not dump those
sections. The upper map (`FLUMAP1`) is not located by an `FLMAP` pointer; it is
always at `0xefc` relative to image start, and the VSCC table address is
`FLMAP_PTR(flumap1)` (`0xdf0` here). The 256-byte OEM section is also fixed at
`image + 0xf00`.

That pointer table is a decoder view, not a serialized C object: C pointers
cannot be cast from an IFD because the on-disk fields store encoded offsets,
and section offsets are not fixed across descriptors. To cast directly onto
the first byte of the image, the structure must instead contain the raw bytes
at explicit byte offsets. For this observed 4 KiB input that fixed-layout
overlay is given after the section definitions below; a cast only exposes raw
fields, so counts and sizes still require the small decode loop shown with it.

The metadata section set itself is fixed by the format; `ifdtool` does not
read a directory of section entries. What varies is the number of valid region
slots (derived from the gap after `FRBA`), the number of PCH strap dwords
(`FLMAP1[31:24]`), and the VSCC table length (`FLUMAP1[15:8]`), plus which
region entries are active. The section and table C structures are:

```c
/* util/ifdtool/ifdtool.h */
#define MAX_REGIONS   16
#define MAX_REGIONS_OLD 5
#define MAX_PCHSTRP   1024

enum flash_regions {
	REGION_DESC,       /* 0 */
	REGION_BIOS,       /* 1 */
	REGION_ME,         /* 2 */
	REGION_GBE,        /* 3 */
	REGION_PDR,        /* 4 */
	REGION_DEV_EXP1,   /* 5 */
	REGION_BIOS2,      /* 6 */
	REGION_EC = 8,     /* 8 */
	REGION_DEV_EXP2,   /* 9 */
	REGION_IE,         /* 10 */
	REGION_10GB_0,     /* 11 */
	REGION_10GB_1,     /* 12 */
	REGION_PTT = 15,   /* 15 */
};

struct __packed frba {              /* region section */
	uint32_t flreg[MAX_REGIONS];    /* 16 x 4 bytes */
};

struct __packed fcba {              /* component section */
	uint32_t flcomp;
	uint32_t flill;
	uint32_t flpb;
};

struct __packed fpsba {             /* PCH straps; count from FLMAP1 */
	uint32_t pchstrp[MAX_PCHSTRP];
};

#define FLMSTR_WR_SHIFT_V1 24
#define FLMSTR_WR_SHIFT_V2 20
#define FLMSTR_RD_SHIFT_V1 16
#define FLMSTR_RD_SHIFT_V2 8

struct __packed fmba {              /* master section */
	uint32_t flmstr1;
	uint32_t flmstr2;
	uint32_t flmstr3;
	uint32_t flmstr4;
	uint32_t flmstr5;
	uint32_t flmstr6;
};

struct __packed fmsba {             /* processor strap section */
	uint32_t data[8];
};

struct vscc {                       /* ME VSCC entry */
	uint32_t jid;
	uint32_t vscc;
};

struct vtba {                       /* fixed-size ifdtool view */
	struct vscc entry[8];
};
```

For this exact observed 4 KiB descriptor, a packed, byte-exact overlay can be
cast directly onto the image buffer (descriptor at offset 0). It has no C
pointer fields; all sections are inline byte ranges:

```c
struct __packed ifd_raw_4k {
	uint8_t reserved_000[0x10];   /* 0x000..0x00f */
	uint32_t flvalsig;            /* 0x010 */
	uint32_t flmap0;              /* 0x014 */
	uint32_t flmap1;              /* 0x018 */
	uint32_t flmap2;              /* 0x01c */
	uint8_t reserved_020[0x10];   /* 0x020..0x02f */
	struct fcba fcba;             /* 0x030..0x03b, 12 bytes */
	uint8_t reserved_03c[4];      /* 0x03c..0x03f */
	struct frba frba;             /* 0x040..0x07f, 16 x flreg */
	struct fmba fmba;             /* 0x080..0x097, 6 masters */
	uint8_t gap_098[0x68];        /* 0x098..0x0ff */
	uint32_t pchstrp[80];         /* 0x100..0x23f, strap_len 0x50 */
	uint8_t gap_240[0xc0];        /* 0x240..0x2ff */
	struct fmsba fmsba;           /* 0x300..0x31f, 8 dwords */
	uint8_t gap_320[0xad0];       /* 0x320..0xdef */
	struct vscc vscc_table[25];   /* 0xdf0..0xeb7, VTL 50 / 2 */
	uint8_t gap_eb8[0x44];        /* 0xeb8..0xefb */
	uint32_t flumap1;             /* 0xefc..0xeff */
	uint8_t oem[0x100];           /* 0xf00..0xfff, 256 bytes */
};

_Static_assert(sizeof(struct ifd_raw_4k) == 0x1000, "4 KiB descriptor");
_Static_assert(offsetof(struct ifd_raw_4k, flvalsig) == 0x10, "");
_Static_assert(offsetof(struct ifd_raw_4k, fcba) == 0x30, "");
_Static_assert(offsetof(struct ifd_raw_4k, frba) == 0x40, "");
_Static_assert(offsetof(struct ifd_raw_4k, fmba) == 0x80, "");
_Static_assert(offsetof(struct ifd_raw_4k, pchstrp) == 0x100, "");
_Static_assert(offsetof(struct ifd_raw_4k, fmsba) == 0x300, "");
_Static_assert(offsetof(struct ifd_raw_4k, vscc_table) == 0xdf0, "");
_Static_assert(offsetof(struct ifd_raw_4k, flumap1) == 0xefc, "");
_Static_assert(offsetof(struct ifd_raw_4k, oem) == 0xf00, "");
```

This fixed-layout overlay is valid only for this observed input; a different
descriptor can place sections at different offsets. On strict-alignment
architectures, copy bytes with `memcpy()` into the structure rather than
dereferencing an unaligned packed pointer.

`struct region` is a host-side decoded helper, not serialized bytes:

```c
struct region {
	int base, limit, size, type;
};
```

### Partition count and size metadata

There is no explicit on-disk `n_regions` or per-region `size[]` field in this
IFD v2 input. The metadata is the fixed `struct frba` slot array plus fixed
layout spacing and the base/limit encoded in each `flreg`:

- `flmap0[7:0]` gives `FCBA` (`0x30`), `flmap0[23:16]` gives `FRBA` (`0x40`),
  `flmap1[7:0]` gives `FMBA` (`0x80`), `flmap1[23:16]` gives `FPSBA`
  (`0x100`), and the upper map is fixed at `4096 - 256 - 4 = 0xefc`.
- `ifdtool` derives the number of usable region slots with
  `max_regions_from_fdbar()`: sort those section starts and divide the gap
  from `FRBA` to the next section by 4 bytes per register. Here the next
  section is `FMBA=0x80`, so
  `MIN((0x80 - 0x40) / 4, MAX_REGIONS) = MIN(16, 16) = 16` slots.
- `FLMAP0[26:24]` is the `NR` field and reads as `0` here, but this tree does
  not use `NR` to size the region section; it uses the derived slot count
  above. Do not treat `NR` as the active partition count.
- A region is active when its decoded `size` is nonzero. `flreg=0x00007fff`
  has base field `0x7fff` and zero limit field, so `limit < base` and
  `size=0`; it represents an unused slot. On this input 5 of the 16 slots are
  active: descriptor `0x1000` bytes, BIOS `0x01000000` bytes, ME `0x02fed000`
  bytes, GbE `0x2000` bytes, and Device Exp1 `0x10000` bytes. The other 11
  slots are unused (`size=0`).

The exact `ifdtool` count and size logic is:

```c
/* Count usable region registers from the sorted section offsets. */
static int max_regions_from_fdbar(const struct fdbar *fdb)
{
	const size_t fcba  = (fdb->flmap0 & 0xff) << 4;
	const size_t fmba  = (fdb->flmap1 & 0xff) << 4;
	const size_t frba  = ((fdb->flmap0 >> 16) & 0xff) << 4;
	const size_t fpsba = ((fdb->flmap1 >> 16) & 0xff) << 4;
	const size_t flumap = 4096 - 256 - 4; /* 0xefc */
	size_t sorted[5] = { fcba, fmba, frba, fpsba, flumap };

	qsort(sorted, 5, sizeof(size_t), sort_compare);
	for (size_t i = 0; i < 4; i++) {
		if (sorted[i] == frba)
			return MIN((sorted[i + 1] - sorted[i]) / 4,
				   MAX_REGIONS);
	}
	return 0;
}

/* Decode one flreg into a byte base/limit/size (IFD v2). */
uint32_t flreg = frba->flreg[region_type];
region.base  = (flreg & 0x7fff) << 12;
region.limit = ((flreg & 0x7fff0000) >> 4) | 0xfff;
region.size  = region.limit - region.base + 1;
if (region.size < 0)
	region.size = 0;
```

A decoded metadata view that records both capacities and decoded sizes is
loaded from the raw overlay (or from `ifdtool`'s pointer arithmetic for a
general descriptor):

```c
/* Host-side decoded view; not an on-disk structure. */
struct ifd_region_meta {
	enum flash_regions id;
	uint32_t flreg;      /* raw register from frba.flreg[id] */
	uint32_t base;       /* (flreg & 0x7fff) << 12 */
	uint32_t limit;      /* (((flreg >> 16) & 0x7fff) << 12) | 0xfff */
	uint32_t size;       /* limit >= base ? limit - base + 1 : 0 */
	bool present;        /* size != 0 */
};

struct ifd_meta {
	uint32_t flvalsig;
	uint32_t flmap0;
	uint32_t flmap1;
	uint32_t flmap2;
	uint32_t fcba, frba, fmba, fpsba, fmsba;
	uint8_t component_count;   /* ((flmap0 >> 8) & 3) + 1 == 1 */
	unsigned int region_slots; /* derived from FRBA gap == 16 */
	unsigned int region_count; /* present entries == 5 */
	struct ifd_region_meta regions[MAX_REGIONS];
};

static void ifd_decode_raw(const struct ifd_raw_4k *raw,
			   struct ifd_meta *out)
{
	const uint32_t fcba = (raw->flmap0 & 0xffu) << 4;
	const uint32_t frba = ((raw->flmap0 >> 16) & 0xffu) << 4;
	const uint32_t fmba = (raw->flmap1 & 0xffu) << 4;
	const uint32_t fpsba = ((raw->flmap1 >> 16) & 0xffu) << 4;
	const uint32_t flumap = 0xefc;
	const uint32_t offs[4] = { fcba, fmba, fpsba, flumap };
	uint32_t next = UINT32_MAX;

	*out = (struct ifd_meta){0};
	out->flvalsig = raw->flvalsig;
	out->flmap0 = raw->flmap0;
	out->flmap1 = raw->flmap1;
	out->flmap2 = raw->flmap2;
	out->fcba = fcba;
	out->frba = frba;
	out->fmba = fmba;
	out->fpsba = fpsba;
	out->fmsba = (raw->flmap2 & 0xffu) << 4;
	out->component_count = ((raw->flmap0 >> 8) & 3u) + 1u;

	for (unsigned int i = 0; i < 4; i++)
		if (offs[i] > frba && offs[i] < next)
			next = offs[i];
	if (next != UINT32_MAX) {
		out->region_slots = (next - frba) / 4;
		if (out->region_slots > MAX_REGIONS)
			out->region_slots = MAX_REGIONS;
	}

	for (unsigned int i = 0; i < MAX_REGIONS; i++) {
		struct ifd_region_meta *r = &out->regions[i];
		r->id = (enum flash_regions)i;
		if (i >= out->region_slots)
			continue;
		r->flreg = raw->frba.flreg[i];
		r->base = (r->flreg & 0x7fffu) << 12;
		r->limit = (((r->flreg >> 16) & 0x7fffu) << 12) | 0xfffu;
		if (r->limit >= r->base)
			r->size = r->limit - r->base + 1;
		r->present = r->size != 0;
		if (r->present)
			out->region_count++;
	}
}

/* Cast directly onto the image/descriptor start (0x0 in this input). */
const struct ifd_raw_4k *raw = (const struct ifd_raw_4k *)image;
struct ifd_meta meta;
ifd_decode_raw(raw, &meta);
/* meta.region_slots == 16, meta.region_count == 5,
 * meta.regions[0].size == 0x1000, [1].size == 0x01000000, ... */
```

For IFD v2, a region register is decoded with the `0x7fff` base/limit mask
shown above (`base = (flreg & 0x7fff) << 12`). `fpsba.pchstrp[]` is an array of
platform strap words: `FLMAP1[31:24]` declares how many are valid, so the
fixed `MAX_PCHSTRP` capacity is not the section size. On this input
`FPSBA=0x100`, the strap count is 80, so the strap section occupies
`0x100`–`0x23f`; the `lbg` parser's HAP bit is bit 16 of strap 53
(`pchstrp[53]` at `0x1d4`, bit 16 = byte `0x1d6`), observed clear.

The observed section map is:

| Descriptor offset | Structure | Observed bytes/data |
| ---: | --- | --- |
| `0x10` | `fdbar` header (`flvalsig`..`flmap2`) | signature `0x0ff0a55a`; `FLMAP0=0x00040003`, `FLMAP1=0x50100608`, `FLMAP2=0x00000230`. |
| `0x30` | `fcba` (12 bytes) | `FLCOMP=0x249c30f7` (component 1 = 64 MiB, component 2 unused; 17 MHz read / 30 MHz read-ID, write/erase, and fast-read), `FLILL=0`, `FLPB=0`. |
| `0x40` | `frba` (16 x 4 bytes) | `flreg[0..15]` as listed in the region table. |
| `0x80` | `fmba` (6 x 4 bytes) | `FLMSTR1=0x05a0fb00`, `FLMSTR2=0x00c02d88`, `FLMSTR3=0x00800800`, `FLMSTR4=0xa20a2000`, `FLMSTR5=0x10010000`, `FLMSTR6=0x00000000`. |
| `0x100` | `fpsba` (80 valid dwords) | `PCHSTRP0..79`; HAP bit clear. |
| `0x300` | `fmsba` (8 dwords) | all `0xffffffff`; `ifdtool` prints these unlabelled as `????`. |
| `0xdf0` | `vtba` (ME VSCC entries) | VTL=50 decimal; 25 8-byte entries are present through `0xeb7`; `ifdtool`'s fixed `entry[8]` prints only the first eight (entry 0: JID `0x0000471f`, VSCC `0x20152015`). |
| `0xefc` | `FLUMAP1` (fixed word) | `0xc0ff32df`: low byte `0xdf` -> VTBA `0xdf0`; `VTL=(>>8)&0xff=50`. |
| `0xf00` | OEM section (256 bytes) | all `0xff` in this input. |

The `FLMSTR` registers are master permission masks. For IFD v2, read bits
start at shift 8 and write bits at shift 20 (`FLMSTR_RD_SHIFT_V2` and
`FLMSTR_WR_SHIFT_V2`); low region-index bits correspond to descriptor, BIOS,
ME, GbE, Platform Data, Device Exp1, and the other region indices. `ifdtool`
prints the meaningful masters for the platform (on this target:
`FLMSTR1` host CPU/BIOS, `FLMSTR2` Intel ME, `FLMSTR3` GbE, and `FLMSTR5`
EC). `FLMSTR4` and `FLMSTR6` are present in the 24-byte `fmba` but are not
assigned a named master by the `lbg` dump path.

A few bytes outside these parsed sections are non-`0xff` (for example the
block beginning at `0xc00`); `ifdtool` does not decode them as one of the
named sections above. Preserve the descriptor as a byte-for-byte input rather
than reconstructing unknown bytes from a template.

## How the G4DEL build uses the descriptor

The Kconfig controls are in
[`src/southbridge/intel/common/firmware/Kconfig`](../../../src/southbridge/intel/common/firmware/Kconfig)
and are shown in [menuconfig](../../06_menuconfig/menuconfig.md):

- `CONFIG_HAVE_IFD_BIN=y` and `CONFIG_IFD_BIN_PATH` point at the descriptor
  input.
- `CONFIG_HAVE_ME_BIN=y` and `CONFIG_ME_BIN_PATH` supply the ME region.
- `CONFIG_HAVE_GBE_BIN=y` and `CONFIG_GBE_BIN_PATH` supply the GbE region.
- `CONFIG_HAVE_DEVICE_EXP1_BIN` is not set, so Device Exp1 has no blob input
  even though its window is part of the map.
- `CONFIG_DO_NOT_TOUCH_DESCRIPTOR_REGION=y` tells the build to preserve the
  descriptor rather than rewrite it.

The preservation rules are described in detail in the
[flash layout page](../board_fmd/board_fmd_and_flash_layout.md#preservation-and-build-input-rules).
In short: do not regenerate the descriptor for an unrelated board layout,
do not overwrite the ME/GbE/device regions accidentally, and do not copy
proprietary factory blobs into the repository. If you need to build from an
exact G4DEL factory image, extract the regions locally, verify their hashes
and lengths, point the build at the extracted files outside version control,
and compare the resulting layout and readback.

## Relationship to `board.fmd` and the ME region

`board.fmd` fixes the byte ranges coreboot will place in the flash image. Its
top-level `SI_ALL` block spans the descriptor, GbE, ME, and Device Exp1
windows; `SI_BIOS` spans the 16 MiB BIOS window. The `SI_ME` size is
`0x02fed000` bytes, which is shorter than the `0x03000000` `SI_ALL` span
because the descriptor, GbE, and Device Exp1 windows occupy the rest. The ME
region does not include the descriptor or GbE.

The local `me.bin` is shorter than the full `SI_ME` window. That is a
property of the supplied image, not an instruction to claim the remainder is
empty or valid. See [ME/CSE](../me_cse/me_cse.md) for the observed FPT/BPDT metadata and
the tool limitations, and [board.fmd](../board_fmd/board_fmd_and_flash_layout.md) for the
exact offsets and sizes.

## Verification checklist

1. Decode the descriptor with `ifdtool` and compare every region base/limit
   with [`board.fmd`](../../../src/mainboard/gooxi/g4del/board.fmd).
2. Confirm the descriptor region is not being regenerated accidentally and
   that the input hash/length is recorded with the build.
3. Confirm the ME, GbE, and Device Exp1 inputs match the exact board image
   being reproduced; label ASRock/tracked inputs as such.
4. After building, inspect the FMAP and CBFS layout. A successful assembly
   does not prove the board will accept the image: verify on a sacrificial or
   recoverable flash setup, with a full-chip readback hash.
5. Never use an external board's descriptor settings as evidence for G4DEL
   hardware behavior. The descriptor table here describes the selected build
   input.

## References

- [coreboot IFD/layout documentation](https://doc.coreboot.org/util/ifdtool/layout.html)
- [local IFD layout notes](../../../Documentation/util/ifdtool/layout.md)
- [coreboot flashmap documentation](https://doc.coreboot.org/lib/flashmap.html)
- [local coreboot flashmap notes](../../../Documentation/lib/flashmap.md)
- [coreboot Kconfig guide](https://doc.coreboot.org/getting_started/kconfig.html)
- [Intel EGS coreboot integration technical paper](https://cdrdv2-public.intel.com/778593/778593_Technical%20Paper_coreboot_Integration_on_EGS_Rev0_9.pdf)
- [Intel 300 Series/C240 PCH datasheet (Flash Descriptor example)](https://cdrdv2-public.intel.com/337347/337347_CNL_PCH_EDS_H_009.pdf)
- [`src/southbridge/intel/common/firmware/Kconfig`](../../../src/southbridge/intel/common/firmware/Kconfig)
- [`util/ifdtool/ifdtool.h`](../../../util/ifdtool/ifdtool.h)
- [`util/ifdtool/ifdtool.c`](../../../util/ifdtool/ifdtool.c)
- [`src/mainboard/gooxi/g4del/board.fmd`](../../../src/mainboard/gooxi/g4del/board.fmd)

---

## Documentation navigation

[Documentation index](../../README.md) · [Current G4DEL guide](../../g4del_boot_menu/README.md) · [Glossary](../../g4del_boot_menu/glossary.md) · [Evidence and images](../../g4del_boot_menu/evidence_and_images.md) · [Commit audit](../../g4del_boot_menu/commit_audit.md)
