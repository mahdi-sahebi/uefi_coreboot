# BIOS inspection and firmware tools

![Visual table of contents for BIOS inspection and firmware tools](g4del_boot_menu-bios_inspection.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This is the primary toolbox page for the Gooxi G4DEL coreboot/EDK2 work. It
explains which tools inspect a factory `server.bin`, a built `coreboot.rom`,
a standalone descriptor, or a firmware volume; which arguments are useful;
and which commands can change an image. Other sections link back to the
commands here instead of repeating the tool reference.

> **Evidence rule.** An inspection command reads an image and explains its
> contents; it does not prove that the inspected image is currently flashed on
> a board, that a menu renders, or that an OS boots. Record the image size and
> SHA-256 alongside every output.

## Install, build, and locate the tools

Coreboot tools are built with the firmware tree under `build/util/`; they can
also be built standalone from their `util/` Makefiles:

```sh
cd /home/uefi/workspace/uefi_coreboot
# Usually produced by the firmware build:
ls build/util/ifdtool/ifdtool build/util/cbfstool/cbfstool
# Or build individual utilities explicitly:
make -C util/ifdtool
make -C util/cbfstool
make -C util/cbmem
make -C util/smmstoretool
make -C util/smmstore_debug
make -C util/bucts
make -C util/nvramtool
```

The coreboot source also contains Python inspection helpers:

- [`util/ifdtool`](../../util/ifdtool/) — Intel Flash Descriptor parser and
  manipulator.
- [`util/cbfstool`](../../util/cbfstool/) — coreboot CBFS/FMAP tool, including
  `fmaptool` for compiling FMD files.
- [`util/cbmem`](../../util/cbmem/) — read CBMEM and coreboot tables from a
  running Linux system (or from a saved memory dump).
- [`util/smmstoretool`](../../util/smmstoretool/) and
  [`util/smmstore_debug`](../../util/smmstore_debug/) — SMMSTORE v2 inspection
  and SMI tests.
- [`util/bucts`](../../util/bucts/) and [`util/nvramtool`](../../util/nvramtool/)
  — legacy boot-block/NVRAM helpers; they are not the main G4DEL flash-layout
  inspection path.
- [`util/g4del_stock.py`](../../util/g4del_stock.py) — G4DEL stock-image layout
  validator/extractor.
- [`util/g4del_bios_inventory.py`](../../util/g4del_bios_inventory.py) — turns
  a UEFIExtract report into metadata-only CSV.
- [`util/g4del_power_isolation.py`](../../util/g4del_power_isolation.py) —
  builds controlled non-flashing diagnostic ROM variants.
- [`doc/inspection/inspect_server_bin.py`](../inspection/inspect_server_bin.py)
  — read-only IFD/FMAP/region inspector used with the factory image.
- External optional tools: [UEFITool/UEFIExtract](https://github.com/LongSoft/UEFITool),
  [binwalk](https://github.com/ReFirmLabs/binwalk), and `strings`.

Never commit a factory `server.bin`, extracted ME/descriptor/GbE/Device Exp1
bytes, a full SPI readback, or credentials. Keep extraction output in a
separate work directory such as `/tmp/g4del-inspect/`.

## Quick command map

| Question | Read-only command |
| --- | --- |
| What is in the whole flash layout? | `ifdtool -p lbg -d IMAGE` |
| What are the IFD regions and sizes? | `ifdtool -p lbg -f OUT.txt IMAGE` |
| Does the IFD agree with the FMAP? | `ifdtool -p lbg -t IMAGE` on a full image |
| What is inside the BIOS CBFS? | `cbfstool IMAGE layout -w` / `cbfstool IMAGE print -r COREBOOT` |
| What is in CBMEM on a live system? | `cbmem -l`, `cbmem -c`, `cbmem -x`, `cbmem -t` |
| What is inside SMMSTORE? | `smmstoretool rom list IMAGE` (read-only) |
| What are the G4DEL preservation regions? | `python3 util/g4del_stock.py IMAGE` |
| What is the FMAP? | `cbfstool IMAGE layout -w` or read generated `build/fmap.fmap` |
| What are the UEFI volumes/files? | `UEFIExtract IMAGE` in a work directory |
| What are the strings/platform markers? | `strings -a IMAGE \| grep -i ...` |
| What PCI devices exist? | Linux `lspci -nn`, EDK2 Shell `pci` |
| What USB devices exist? | Linux `lsusb -t`, EDK2 Shell `usb` (if built) |

## `ifdtool`: Intel Flash Descriptor

`ifdtool` is built from [`util/ifdtool/ifdtool.c`](../../util/ifdtool/ifdtool.c).
The G4DEL layout uses `-p lbg` (Lewisburg PCH) because `CONFIG_IFD_CHIPSET`
is `lbg`. The usage is:

```text
usage: ifdtool [-vhdix?] <filename>
  -d | --dump                          dump Intel firmware descriptor
  -f | --layout <filename>             dump regions into a flashrom layout file
  -F | --fmap-layout <filename>        dump IFD regions into an FMD template
  -t | --validate                      validate IFD layout against FMAP
  -x | --extract                       extract Intel FD modules
  -i | --inject <region>:<module>      inject a module into a region
  -n | --newlayout <filename>          update regions using a layout file
  -O | --output <filename>             output filename
  -s | --spifreq <17|20|30|33|48|50>   set SPI frequency
  -D | --density <512|1|2|4|8|16|32|64> set chip density
  -C | --chip <0|1|2>                  select SPI chip
  -e | --em100                         set SPI frequency to 20 MHz and disable DUAL
  -l | --lock                          lock descriptor and ME region
  -r | --read                          enable CPU/BIOS read access for ME
  -u | --unlock                        unlock descriptor and ME region
  -p | --platform <platform>           add platform-specific quirks
  -S | --setpchstrap <n>               write a PCH strap (with -V)
  -V | --newvalue <value>              value for -S
  -v | --version                       print version
  -h | --help                          print help
```

Read-only operations are `-d`, `-f`, `-F`, `-t`, `-h`, and `-v`. `-f` and
`-F` create output files but do not alter the input image. `-x` extracts
regions and can create substantial files. Write/modify modes (`-i`, `-n`,
`-s`, `-D`, `-e`, `-l`, `-r`, `-u`, `-M`, `-S`, `-V`, `-g`, `-E`) change
descriptor or image state and must not be used during read-only inspection.

The G4DEL inspection sequence is:

```sh
IMG=/home/uefi/workspace/gooxie_bios/server.bin
OUT=/tmp/g4del-inspect
mkdir -p "$OUT"
TOOL=build/util/ifdtool/ifdtool

# 1. Human-readable descriptor dump: FLMAPs, regions, straps, VSCC, OEM.
"$TOOL" -p lbg -d "$IMG"

# 2. Export region windows as a flashrom layout and an FMD template.
"$TOOL" -p lbg -f "$OUT/ifd.layout" "$IMG"
"$TOOL" -p lbg -F "$OUT/ifd.fmd" "$IMG"

# 3. Read-only layout/FMAP consistency check (full image only).
"$TOOL" -p lbg -t "$IMG"

# 4. Optional extraction; do this in a clean temp directory and do not commit.
mkdir -p "$OUT/extracted"
(cd "$OUT/extracted" && "$OLDPWD/$TOOL" -p lbg -x "$IMG")
ls -lh "$OUT/extracted"
```

A real dump from the archived `coreboot.rom` inspection is available in
[`logs/1405-03-08/analysis/ifdtool_dump.txt`](../../logs/1405-03-08/analysis/ifdtool_dump.txt).
That capture warned that `-p lbg` was omitted and inferred an incompatible
platform; it is historical evidence, not a current G4DEL validation. Its
shape illustrates the fields to read:

```text
FLMAP0:    0x00040003
  NR:      0
  FRBA:    0x40
  NC:      1
  FCBA:    0x30
FLMAP1:    0x50100608
  ISL:     0x50
  FPSBA:   0x100
  NM:      2
  FMBA:    0x80
FLMAP2:    0x00000230
  PSL:     0x0002
  FMSBA:   0x300
  FLUMAP1:   0xc0ff32df
```

### `ifdtool -d server.bin`: command and output

For a factory or server SPI image named `server.bin`, use `-d` to decode the
Intel Flash Descriptor at the beginning of the image. The `-d` option is
read-only: it prints descriptor registers and permissions to standard output;
it does not extract the ME region, decode CBFS, or modify `server.bin`.
Redirecting output to a text file is safe:

```sh
TOOL=build/util/ifdtool/ifdtool
IMAGE=/path/to/server.bin

"$TOOL" -p lbg -d "$IMAGE" | tee /tmp/server-ifdtool-d.txt
```

`-p lbg` selects the Lewisburg PCH interpretation used by the Sapphire
Rapids-SP G4DEL configuration. Omitting it can make `ifdtool` infer an older
or incompatible platform and produce misleading fields. The exact numeric
values are image-specific. A normal G4DEL `server.bin` dump has this shape:

```text
File /path/to/server.bin is 67108864 bytes
PCH Revision: ...
FLMAP0:    0x........
  NR:      ...
  FRBA:    0x...
  NC:      ...
  FCBA:    0x...
FLMAP1:    0x........
  ISL:     0x...
  FPSBA:   0x...
  NM:      ...
  FMBA:    0x...
FLMAP2:    0x........
  PSL:     0x....
  FMSBA:   0x...
FLUMAP1:   0x........
  Intel ME VSCC Table Length (VTL):        ...
  Intel ME VSCC Table Base Address (VTBA): 0x......

ME VSCC table:
  JID0:  0x........
  VSCC0: 0x........
  ...

Found Region Section
FLREG0:    0x........
  Flash Region 0 (Flash Descriptor): 00000000 - 00000fff
FLREG1:    0x........
  Flash Region 1 (BIOS):             ........ - ........
FLREG2:    0x........
  Flash Region 2 (Intel ME):         ........ - ........
FLREG3:    0x........
  Flash Region 3 (GbE):              ........ - ........
...

Found Component Section
...
Found PCH Strap Section
...
Found Master Section
FLMSTR1:   0x........ (Host CPU/BIOS)
FLMSTR2:   0x........ (Intel ME)
...
Found Processor Strap Section
...
```

Read the sections as follows:

| Output section | What it tells you |
| --- | --- |
| `File ... is ... bytes` | Whether the input is the expected full-chip size; G4DEL is normally 64 MiB (`67108864` bytes). |
| `PCH Revision` | The platform decoder selected by `-p lbg`; it is not the ME firmware version. |
| `FLMAP0/1/2` | Descriptor pointers and counts: where the region, component, master, and strap tables are located inside the first 4 KiB. |
| `FLUMAP1` and `ME VSCC table` | SPI component identification and erase/write capabilities used for the ME VSCC table. |
| `Found Region Section` / `FLREGn` | The descriptor's authoritative flash windows. Compare BIOS, ME, GbE, and Device Exp1 offsets with `board.fmd`; do not infer them from file names. |
| `Found Component Section` | SPI component density, frequency, and read/write characteristics. |
| `Found PCH Strap Section` | Platform strap values, including ME-disable/HAP-related status where supported. |
| `Found Master Section` / `FLMSTRn` | Read/write permissions for the host CPU, ME, GbE, and other masters. This is security policy, not merely a region map. |
| `Found Processor Strap Section` | Additional processor-side strap values when present. |

For the current G4DEL layout, the region output should be compared with these
expected windows from [`board.fmd`](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md):

```text
SI_DESC     @ 0x00000000  size 0x00001000
SI_GBE      @ 0x00001000  size 0x00002000
SI_ME       @ 0x00003000  size 0x02fed000
SI_DEVICEEXT@ 0x02ff0000  size 0x00010000
SI_BIOS     @ 0x03000000  size 0x01000000
```

The names above are coreboot/FMAP names; `ifdtool` may print the equivalent
Intel names (`Flash Descriptor`, `GbE`, `Intel ME`, `Device Exp1`, and `BIOS`)
and zero-based inclusive end addresses. Confirm the arithmetic before using
the output for extraction or image assembly. `ifdtool -d` alone does not prove
that the ME blob is valid or that this image was ever flashed on a board.

For the G4DEL 64 MiB image, the expected externally visible IFD regions are
`SI_DESC` at `0x0` (4 KiB), `SI_GBE` at `0x1000` (8 KiB), `SI_ME` at
`0x3000` (to `0x2ff0000`), `SI_DEVICEEXT` at `0x2ff0000` (64 KiB), and
`SI_BIOS` at `0x3000000` (16 MiB). The detailed layout and C structures are
in [Flash Descriptor](../01_uefi_concepts/flash_descriptor/flash_descriptor.md) and
[board.fmd](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md).

## `cbfstool`: CBFS and FMAP

[`util/cbfstool/cbfstool.c`](../../util/cbfstool/cbfstool.c) manages the
coreboot filesystem (CBFS) and the generated FMAP. Its commands are:

```text
add          add a component
add-flat-binary  add a 32-bit flat binary
add-payload  add a payload
add-stage    add a stage or architecture-specific stage
add-int      add an integer file
compact      compact a CBFS region
copy         copy a file between regions
create       create a CBFS region/image
extract      extract a file from a region
layout       show the region and FMAP layout
print        list files in a CBFS region
read         read a file from a region
remove       remove a file
write        write raw data to a region
expand       expand a region
truncate     truncate a region
```

Important options include `-r <region>`, `-H <offset>` (header offset), `-w`
(show read-only/FMAP regions), `-k` (machine-parseable layout), `-v` (verbose),
and `-h` (help). Use read-only commands first:

```sh
IMG=/home/uefi/workspace/uefi_coreboot/build/coreboot.rom
CBFS=build/util/cbfstool/cbfstool

# Show all layout regions, including non-writable metadata regions.
"$CBFS" "$IMG" layout -w

# List COREBOOT CBFS contents; -r selects the region.
"$CBFS" "$IMG" print -r COREBOOT

# Read one file to stdout; do not use extract on an untrusted image until
# you have confirmed the target directory and expected filename.
"$CBFS" "$IMG" read -r COREBOOT -f config
```

### `cbfstool layout -w` and `cbfstool print`

Use `layout -w` to see the FMAP regions in the complete image, including
read-only regions such as the descriptor and ME windows. Use `print -r
COREBOOT` to list the files inside the coreboot CBFS region:

```sh
CBFS=build/util/cbfstool/cbfstool
IMAGE=/path/to/server.bin       # or build/coreboot.rom

# Read-only FMAP/flash-region view.
"$CBFS" "$IMAGE" layout -w | tee /tmp/server-cbfstool-layout.txt

# Read-only CBFS file listing. Explicitly select COREBOOT when needed.
"$CBFS" "$IMAGE" print -r COREBOOT | tee /tmp/server-cbfstool-print.txt
```

The `layout` output describes the outer flash map. A typical 64 MiB G4DEL
coreboot image has output shaped like this (the offsets and sizes must be
checked against the actual image):

```text
This image contains the following sections that can be manipulated with this tool:

'SI_DESC' (size 4096, offset 0)
'SI_ME' (size 50253824, offset 12288)
'SI_PT' (size 65536, offset 50266112)
'BOOTSPLASH' (CBFS, size 1048576, offset 50331648)
'COREBOOT' (CBFS, size 15726592, offset 51382272)

It is possible to perform either the write action or the CBFS add/remove actions
on every section listed above. To see read-only sections as well, rerun with -w.
```

Interpret this as a hierarchy:

```text
complete SPI image
├── SI_DESC       Intel Flash Descriptor
├── SI_ME         Intel ME/CSE firmware region
├── SI_PT         platform/device-extension region
├── BOOTSPLASH    CBFS region for the logo, if configured
└── COREBOOT      CBFS region containing coreboot stages and payload
    ├── bootblock
    ├── fallback/romstage
    ├── fallback/postcar
    ├── fallback/ramstage
    ├── fallback/payload
    ├── fspt.bin / fspm.bin / fsps.bin
    └── config, revision, build_info, microcode, ACPI, and FIT data
```

The `print -r COREBOOT` output lists the inner CBFS directory. A real archived
G4DEL listing has this form:

```text
FMAP REGION: COREBOOT
Name                           Offset     Type           Size   Comp
cbfs_master_header             0x0        cbfs header        32 none
fallback/payload               0x80       simple elf    1067711 none
cpu_microcode_blob.bin         0x104bc0   microcode     1782784 none
intel_fit                      0x2b8040   intel_fit          80 none
fallback/romstage              0x2b80c0   stage           49160 none
fallback/ramstage              0x2c4180   stage          125835 LZMA (277148 decompressed)
config                         0x2e2dc0   raw              4299 LZMA (14955 decompressed)
revision                       0x2e3f00   raw               878 none
build_info                     0x2e42c0   raw               130 none
fallback/dsdt.aml              0x2e43c0   raw             18414 none
fspm.bin                       ...        fsp           ...     none
fsps.bin                       ...        fsp           ...     LZ4 (... decompressed)
fallback/postcar               ...        stage         ...     none
fspt.bin                       ...        fsp           ...     none
bootblock                      ...        bootblock     ...     none
```

The columns mean:

| Column | Meaning |
| --- | --- |
| `Name` | CBFS filename used by coreboot or the payload loader. `fallback/payload` is the EDK2 UEFI payload in this build. |
| `Offset` | Offset relative to the start of the selected `COREBOOT` CBFS region, not necessarily the absolute SPI offset. |
| `Type` | CBFS entry type, such as `stage`, `fsp`, `simple elf`, `microcode`, or `raw`. |
| `Size` | Stored size of the entry in the image. |
| `Comp` | Compression, or `none`; a parenthesized value is the decompressed size. |

`layout -w` and `print` are read-only. Do not confuse `print -r COREBOOT` with
`layout -w`: the first lists files inside one CBFS region, while the second
lists the outer FMAP/flash regions. To inspect a specific raw FMAP region,
use `read`, for example:

```sh
"$CBFS" "$IMAGE" read -r FMAP -f /tmp/server-fmap.bin
```

Important limitation: a factory UEFI `server.bin` may contain an Intel Flash
Descriptor but no coreboot FMAP/CBFS region. In that case `ifdtool` can still
decode the descriptor, but `cbfstool print -r COREBOOT` is not expected to
work. Use `cbfstool` on a coreboot-built image, or first confirm with
`layout -w` that a `COREBOOT` FMAP region exists. The repository does not store
the factory `server.bin`; the examples above are command/output shapes and
archived coreboot evidence, not a claim about an unprovided image.

The archived
[`logs/1405-03-08/analysis/cbfs_print.txt`](../../logs/1405-03-08/analysis/cbfs_print.txt)
shows the expected print format:

```text
FMAP REGION: COREBOOT
Name                           Offset     Type           Size   Comp
cbfs_master_header             0x0        cbfs header        32 none
fallback/payload               0x80       simple elf    1067545 none
cpu_microcode_blob.bin         0x104b00   microcode     1782784 none
intel_fit                      0x2b7f80   intel_fit          80 none
fallback/romstage              0x2b8000   stage           49160 none
fallback/ramstage              0x2c40c0   stage          126605 LZMA (278952 decompressed)
...
(empty)                        0x6562c0   null          8950948 none
```

`layout -w` on a current G4DEL build should show `SMMSTORE` (preserve),
`BOOTSPLASH`, `COREBOOT`, and the AMD/Intel IFD windows. `print -r COREBOOT`
should list `fallback/payload`, the FSP components, and the coreboot stages.
For a modern build, also inspect the generated FMAP files under `build/`:
`fmap.fmap` (binary), `fmap.fmd` (source FMD copy), `fmap_config.h`, and
`fmap.desc`.

## G4DEL Python inspectors

The repository includes read-only helpers whose usage is self-documenting:

```sh
python3 util/g4del_stock.py --help
python3 util/g4del_stock.py /home/uefi/workspace/gooxie_bios/server.bin
python3 util/g4del_stock.py /home/uefi/workspace/gooxie_bios/server.bin \
  --verify-layout
python3 util/g4del_stock.py /home/uefi/workspace/gooxie_bios/server.bin \
  --extract /tmp/g4del-blobs
python3 util/g4del_bios_inventory.py --help
python3 util/g4del_power_isolation.py --help
```

`g4del_stock.py` checks that the image is exactly 64 MiB, starts with the
Intel descriptor signature, prints per-region SHA-256 values, and optionally
validates the FMAP layout and extracts non-BIOS regions. `--extract` writes
sensitive files and is not part of normal read-only inspection.

`g4del_bios_inventory.py IMAGE REPORT OUTPUT.csv` consumes a text report from
UEFIExtract and writes a metadata CSV. It does not extract firmware payloads.
`g4del_power_isolation.py` accepts only two pinned 64 MiB reference ROMs and
creates non-flashing diagnostic variants; read the printed help and the
[build guide](../build.md) before using it.

## `cbmem`, `fmap`, SMMSTORE, and boot-override tools

### `cbmem`

Run `cbmem` on the target Linux system (needs root and `/dev/mem` access) or
against a matching coredump. The useful flags are in
[`util/cbmem/cbmem.c`](../../util/cbmem/cbmem.c):

```text
-c, --console             print CBMEM console
-1, --oneboot             console for the last boot only
-2, --2ndtolast           console before the last boot
-B, --loglevel <level>    maximum loglevel; '+' includes unleveled lines
-C, --coverage             dump coverage information
-l, --list                 print CBMEM table of contents
-x, --hexdump              hexdump of CBMEM area
-r, --rawdump <ID>         dump a specific CBMEM ID (hex)
-t, --timestamps           print timestamps
-T, --parseable-timestamps print parseable timestamps
-S, --stacked-timestamps   print stacked timestamps
-a, --add-timestamp <ID>   append timestamp
-L, --tcpa-log             print TPM log
-V, --verbose              verbose debugging output
-v, --version              print version
-h, --help                 print help
```

```sh
# Read-only on a live target:
cbmem -l           # table of contents / CBMEM IDs
cbmem -c           # console ring
cbmem -x           # hexdump
cbmem -t           # timestamps
cbmem -L           # TPM log, if present
```

A saved coreboot console is also useful offline:
[`logs/1405-03-22/coreboot_data.md`](../../logs/1405-03-22/coreboot_data.md)
and [`logs/1405-03-08/4_coreboot_hob.txt`](../../logs/1405-03-08/4_coreboot_hob.txt)
record earlier handoff/HOB observations.

### FMAP: coreboot's flash map

FMAP is coreboot's serialized flash-partition table. It records the absolute
offset and size of named regions such as `SI_ME`, `BOOTSPLASH`, `FMAP`, and
`COREBOOT`, so coreboot and host tools can find those regions without
hard-coding every offset. FMAP is **not** the Intel Flash Descriptor: the IFD
is interpreted by the chipset, while FMAP is generated and consumed by
coreboot tooling.

The G4DEL FMAP is generated from
[`src/mainboard/gooxi/g4del/board.fmd`](../../src/mainboard/gooxi/g4del/board.fmd):

```text
FLASH 64M {
    SI_ALL@0x0 0x03000000 { ... }
    SI_BIOS@0x3000000 0x1000000 {
        SMMSTORE(PRESERVE) 256K
        BOOTSPLASH(CBFS) 1M
        FMAP 0x800
        COREBOOT(CBFS)
    }
}
```

The build converts that text FMD into the binary FMAP with
[`fmaptool.c`](../../util/cbfstool/fmaptool.c). The generated files are:

| File | Meaning |
| --- | --- |
| `build/fmap.fmd` | FMD text copied/generated for the build; human-readable input description. |
| `build/fmap.fmap` | Serialized binary FMAP containing the `__FMAP__` header and area records. |
| `build/fmap_config.h` | C constants such as `FMAP_OFFSET`, `FMAP_SIZE`, and region offsets used by coreboot. |
| `build/fmap.desc` | Build-side FMAP/region description used by image assembly. |

The exact packed C definitions are in
[`fmap_serialized.h`](../../src/commonlib/bsd/include/commonlib/bsd/fmap_serialized.h):

```c
#define FMAP_SIGNATURE "__FMAP__"
struct fmap_area {
    uint32_t offset;    /* absolute flash offset */
    uint32_t size;
    uint8_t  name[32];
    uint16_t flags;     /* e.g. FMAP_AREA_PRESERVE */
};
struct fmap {
    uint8_t  signature[8];
    uint8_t  ver_major;
    uint8_t  ver_minor;
    uint64_t base;
    uint32_t size;
    uint8_t  name[32];
    uint16_t nareas;
    struct fmap_area areas[];
};
```

Inspect the generated map and the map embedded in a ROM with read-only
commands:

```sh
CBFS=build/util/cbfstool/cbfstool
ROM=build/coreboot.rom

# List every FMAP region, including read-only regions.
"$CBFS" "$ROM" layout -w

# Read the serialized FMAP slot for a hex/editor inspection.
"$CBFS" "$ROM" read -r FMAP -f /tmp/g4del-fmap.bin

# Print the files inside the COREBOOT CBFS region.
"$CBFS" "$ROM" print -r COREBOOT
```

For G4DEL, the important absolute regions are:

```text
SI_DESC       0x00000000  0x00001000
SI_GBE        0x00001000  0x00002000
SI_ME         0x00003000  0x02fed000
SI_DEVICEEXT  0x02ff0000  0x00010000
SI_BIOS       0x03000000  0x01000000
FMAP          0x03140000  0x00000800
```

`layout -w` shows the outer FMAP areas; `print -r COREBOOT` shows the inner
CBFS files. The `CBFS` marker in an FMD declaration identifies a region that
will contain a CBFS directory, but it is not itself an FMAP flag. Likewise,
`PRESERVE` becomes the `FMAP_AREA_PRESERVE` flag and tells image tooling to
retain that region during selected update operations. The full G4DEL offsets,
flags, and structure layout are documented in
[`board_fmd_and_flash_layout.md`](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md#fmap-format-and-c-structures).

### `fmaptool` and SMMSTORE

`fmaptool` ([`util/cbfstool/fmaptool.c`](../../util/cbfstool/fmaptool.c))
compiles a text FMD into the binary FMAP; it is not an inspector. Use
`cbfstool layout -w` or the generated `build/fmap.fmap` and `fmap_config.h` to
inspect the result. The read-only `cbfstool` commands print the layout and
CBFS contents.

```sh
build/util/smmstoretool/smmstoretool --help
build/util/smmstoretool/smmstoretool rom list build/coreboot.rom
```

`smmstoretool` supports `get`, `guids`, `help`, `list`, `remove`, and `set`
operations; `set` accepts `-g GUID -n NAME -t TYPE -v VALUE`. The `list` and
`guids` operations are read-only. `smmstore_debug` is a live SMM diagnostic
tool with read/write/clear commands and requires root; do not use it without
a board recovery plan. See [SMMSTORE](../01_uefi_concepts/smmstore/smmstore.md) for the layout and command
implementation.

### `bucts` and `nvramtool`

```sh
build/util/bucts/bucts --help
build/util/nvramtool/nvramtool -h
```

`bucts` changes the boot-block toggle stored in flash on supported chips.
`nvramtool` reads/writes legacy coreboot CMOS/NVRAM options. Neither is a
substitute for inspecting the G4DEL 64 MiB IFD/FMAP image, and both can alter
boot state; use them only on an appropriate target with a recovery plan.

## `UEFIExtract`, `binwalk`, and strings

UEFITool/UEFIExtract are useful for a vendor AMI BIOS and for understanding
EDK2 firmware volumes. They have no knowledge of coreboot FMAP regions. Run
them on a copy in an empty directory:

```sh
mkdir -p /tmp/g4del-uefi && cp /path/to/server.bin /tmp/g4del-uefi/
cd /tmp/g4del-uefi
UEFIExtract server.bin
# creates a server.bin.dump/ directory with per-GUID metadata and files
UEFIExtract server.bin report > uefi-report.txt
```

The repository's `doc/inspection/inspect_server_bin.py` can inspect the raw
IFD/FMAP structure; after a UEFIExtract run, feed the metadata report through
`g4del_bios_inventory.py` if you need CSV output. Do not commit extracted
vendor modules.

`binwalk` is optional for recursive signatures and filesystem extraction:

```sh
mkdir -p /tmp/g4del-binwalk && cd /tmp/g4del-binwalk
binwalk /path/to/server.bin
```

### How to read binwalk output

The normal scan is read-only. It prints a table similar to:

```text
DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
0             0x0             Intel firmware descriptor / flash metadata ...
12288         0x3000          Intel ME/CSE firmware data ...
...           ...             `$CPD` Code Partition Directory ...
...           ...             `$MN2` Intel manifest ...
...           ...             UEFI firmware volume ...
50331648      0x3000000      coreboot or FMAP-related data ...
```

The first column is the byte offset from the beginning of the file, and the
second is the same offset in hexadecimal. For an extracted region rather than
the complete `server.bin`, offsets are relative to that region file. Add the
region's IFD start offset before comparing a binwalk hit with `ifdtool`,
`board.fmd`, or a full-image report. A signature line is a triage result, not
proof that a complete valid structure starts there; validate important hits
with the format-aware tool.

Useful modes are:

```sh
# Signature scan only; safest first pass.
binwalk /path/to/server.bin | tee /tmp/g4del-binwalk/server.scan.txt

# Show only known signatures without extraction.
binwalk -B /path/to/server.bin

# Recursive scan and extraction. Use a disposable directory and a copy.
cp /path/to/server.bin /tmp/g4del-binwalk/server.bin
cd /tmp/g4del-binwalk
binwalk -eM server.bin
```

`-e` enables extraction and `-M` enables recursive scanning of extracted
results. Extraction may create many files, consume significant disk space, and
attempt to process untrusted data; it does not modify the original image, but
it must be run in a disposable directory. If a local binwalk version requires
privileged extraction, use its documented `--run-as=root` behavior only in an
isolated work directory and never as a substitute for validating the image.

For a factory `server.bin`, binwalk is useful for finding candidate Intel ME
markers such as FPT/CPD/manifests and UEFI firmware-volume signatures. For a
coreboot-built ROM, it may find generic data but it is not the authoritative
way to list FMAP or CBFS contents. Use:

| Question | Authoritative tool |
| --- | --- |
| Intel descriptor and FLREG boundaries | `ifdtool -p lbg -d IMAGE` |
| FMAP region names and offsets | `cbfstool IMAGE layout -w` |
| CBFS files and compression | `cbfstool IMAGE print -r COREBOOT` |
| UEFI FV/FFS/GUID hierarchy | `UEFIExtract IMAGE report` |
| Candidate signatures or unknown embedded data | `binwalk IMAGE` |

Binwalk can miss signed, compressed, encrypted, or vendor-specific structures,
and it can report false positives inside random or compressed bytes. The
repository's more detailed [server-image inspection guide](../inspection/server_bin_memory_layout.md)
records those evidence limits and the absolute-offset handling.

`strings` is the quickest first check for board identity:

```sh
strings -a /path/to/server.bin | grep -iE 'gooxi|g4del|archercity' | sort -u
```

The archived
[`logs/1405-03-22/vendor_inspection.md`](../../logs/1405-03-22/vendor_inspection.md)
records an example G4DEL vendor identification (`GooxiPei`, `ArcherCity`,
`bios_release_g4del`). The strings identify the image; they are not by
themselves proof of the currently flashed chip.

## PCI and USB inspection commands

```sh
# Linux host (human and machine-readable)
lspci -nn
lspci -nn -s 0:14.0
lspci -vvv -s 0:14.0               # requires root for full capabilities
lsusb
lsusb -t
dmesg | grep -iE 'pci|usb|xhci'
```

In the UEFI Shell (see [Shell](../g4del_boot_menu/shell.md)) useful commands include `pci`,
`devices`, `drivers`, `dh`, `map -r`, and `usb` if the Shell build contains
the USB command. Coreboot source has its own PCI enumeration and xHCI paths;
see [PCI](../g4del_boot_menu/pci.md) and [USB](../g4del_boot_menu/usb.md) for source links and interpretation,
and [PCH](../01_uefi_concepts/pch/pch.md) for the SoC/PCH blocks.

## Safe inspection workflow

1. Make a read-only copy or inspect the original with a tool that does not
   write. Record `stat`, `sha256sum`, and the git commit of the firmware
   sources used to build it.
2. Run `ifdtool -p lbg -d` and compare the region table with the 64 MiB
   `board.fmd` model in [board.fmd](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md). Do not use
   an old layout snapshot as a current layout source.
3. Run `cbfstool layout -w` and `cbfstool print -r COREBOOT` on a built image;
   verify SMMSTORE/BOOTSPLASH/FMAP/COREBOOT and the payload/FSP files.
4. For UEFI volume structure use UEFIExtract in a clean temporary directory;
   keep the report, discard/never commit extracted proprietary payloads.
5. Label every result with the image hash and the tool/version. A static
   check is not a hardware boot test.

## Related pages

- [Flash Descriptor](../01_uefi_concepts/flash_descriptor/flash_descriptor.md)
- [board.fmd and flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md)
- [ME/CSE](../01_uefi_concepts/me_cse/me_cse.md)
- [CBMEM](../01_uefi_concepts/cbmem.md)
- [SMMSTORE](../01_uefi_concepts/smmstore/smmstore.md)
- [Boot splash](../21_boot_splash/boot_splash.md)
- [Build and inspection guide](../build.md)
- [Server image inspection report](../inspection/server_bin_memory_layout.md)
- [Factory image inventory](../g4del/factory_image_inventory.md)
