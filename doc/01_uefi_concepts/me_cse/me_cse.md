# ME/CSE firmware in the G4DEL flash image

![Visual table of contents for ME/CSE firmware in the G4DEL flash image](g4del_boot_menu-me_cse.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The Intel Management Engine (ME), also described as the Converged Security
and Management Engine (CSME/CSE) on newer platforms, is a separate
firmware subsystem in the SPI flash. On G4DEL it occupies the `SI_ME` region
between the flash descriptor/GbE area and the coreboot-controlled BIOS
region. This page distinguishes the flash region from the ME image inside it,
records what can be parsed from the local input, and explains the FPT, BPDT,
and CPD metadata formats used by the coreboot CSE tools.

The enclosing flash regions are on the [Flash Descriptor page](../flash_descriptor/flash_descriptor.md)
and [board.fmd page](../board_fmd/board_fmd_and_flash_layout.md). The ME image is not the same thing as
the flash descriptor, and neither is the UEFI payload.

## ME, CSE, and CSME terminology

- **ME (Management Engine)** is the traditional Intel name for the embedded
  management processor and its firmware on the PCH/chipset.
- **CSE (Converged Security Engine)** or **CSME (Converged Security and
  Management Engine)** is the newer Intel naming used when management,
  security, and platform services are converged. Coreboot's shared code
  under `src/soc/intel/common/block/cse/` uses the CSE terminology regardless
  of the marketing label.
- **CSE Lite** in coreboot refers to the code path that loads or interacts
  with the CSE firmware in a platform-specific way. The exact runtime
  behavior depends on the SoC integration and the image, not just the
  presence of the `SI_ME` region.

This document uses "ME/CSE" to mean the firmware subsystem and "ME region"
for the flash window in `board.fmd`. On G4DEL the region is 0x02fed000 bytes
and begins at flash offset `0x00003000`.

## Short description: what ME/CSE does

ME/CSE is a separate embedded processor and firmware environment associated
with the Intel platform controller. It starts and runs independently of the
x86 cores. Its exact services depend on the Sapphire Rapids/C741 firmware
package, but its responsibilities can be summarized as:

- **Platform security and boot policy:** verifies or participates in the
  platform's measured, authenticated, and recovery boot decisions.
- **Management communication:** exposes chipset management services through
  interfaces such as HECI when the platform enables them.
- **Power and platform coordination:** supports chipset power-management and
  other services that must continue outside the x86 payload's execution.
- **Firmware storage and recovery:** owns internal partitions, manifests,
  version data, and recovery metadata inside the ME/CSE image.
- **Platform-specific services:** may include provisioning, telemetry,
  protected-media, or other components named in the image's BPDT/CPD
  partitions. A partition name alone does not prove that the service is
  enabled on this board.

ME/CSE is necessary because those management and security functions need an
isolated execution environment and must be available before, during, or
outside the coreboot/EDK2 payload. Coreboot supplies or preserves the matching
firmware image and configures the host-side interface; it does not reimplement
the closed ME/CSE algorithms.

ME/CSE does **not** replace the other firmware layers:

- It is not the PCH hardware; it runs on an embedded engine associated with
  the platform.
- It is not coreboot and does not create the coreboot table, CBMEM, or the
  EDK2 payload handoff.
- It is not FSP-T/M/S. FSP performs the documented CPU/platform initialization
  calls from coreboot; ME/CSE is a separate firmware subsystem.
- It is not ACPI. Coreboot generates ACPI tables for the OS, while ME/CSE
  firmware occupies the `SI_ME` flash region and provides its own services.
- It is not a UEFI application, DXE driver, filesystem, or operating system.

The presence of an `SI_ME` region or a `me.bin` build input proves only that a
region/image was supplied. It does not by itself prove that the image is the
correct G4DEL firmware, that CSE accepted it, or that every optional service
is active. Use the exact blob hash, descriptor map, parser output, and board
runtime logs when making those claims.

## Region versus image

`board.fmd` reserves the whole `SI_ME` window:

```text
SI_ME@0x3000 0x2fed000
```

The build supplies a blob through `CONFIG_ME_BIN_PATH`; the current G4DEL
defconfig uses:

```text
deps/blobs/mainboard/asrock/spc741d8/me.bin
```

That file is 0xfed000 bytes (16,699,392 bytes), which is shorter than the
full `SI_ME` window (50,253,824 bytes). The difference is not evidence that
the rest of the region is empty on a real board. It means the tracked build
input does not cover the entire region; image assembly and hardware behavior
must be evaluated with that limitation in mind. The input is also an ASRock
SPC741D8-region file, not a verified G4DEL factory readback.

The coreboot build places the blob into the region via the Intel firmware
Makefile rules in
[`src/southbridge/intel/common/firmware/Makefile.mk`](../../../src/southbridge/intel/common/firmware/Makefile.mk).
Do not infer the board's active ME version or security state from the build
input alone.

## FPT metadata in the local image

FPT (Flash Partition Table) is the top-level directory inside the ME image.
The coreboot parsers and formats are in
[`util/cbfstool/cse_fpt.c`](../../../util/cbfstool/cse_fpt.c),
[`cse_fpt.h`](../../../util/cbfstool/cse_fpt.h), and the `fpt_formats/`
directory. The ME layout header observed in the local `me.bin` was:

| Field | Observed value |
| --- | --- |
| Header size | `0x40` |
| Redundancy | `0` |
| Checksum | `0x8b83bd86` |
| Data offset | `0x2000` |
| Data size | `0xa2000` |
| `bp1_offset` / `bp1_size` | `0xa4000` / `0x100000` |
| `bp2_offset` / `bp2_size` | `0x1a4000` / `0x229000` |

FPT markers were observed at offsets `0x2000` and `0x3000`. The parsed FPT
reports 11 entries, FPT version `0x21`, entry version `0x10`, header length
`0x20`, checksum `0x8164af87`, and tool version `6.0.4.25`. The entries
observed were:

| Entry name | Offset | Size |
| --- | ---: | ---: |
| `FPTB` | `0x1000` | `0x1000` |
| `MFSB` | `0x2000` | `0x20000` |
| `MFS` | `0x22000` | `0x61000` |
| `IVB1` | `0x83000` | `0x4000` |
| `IVB2` | `0x87000` | `0x4000` |
| `PSVN` | `0x8b000` | `0x1000` |
| `BIS` | `0x8c000` | `0x1000` |
| `FLOG` | `0x8d000` | `0x1000` |
| `UTOK` | `0x8e000` | `0x2000` |
| `EFS` | `0x90000` | `0x10000` |
| `UEP` | `0xa0000` | `0x2000` |

The first four entries are code/data partitions or metadata; `FPTB`/`MFSB`
are directory headers, `MFS` is the ME file system area, and entries such as
`PSVN`, `UTOK`, and `EFS` carry platform-specific data. Do not treat the
names as interchangeable across ME generations; use the format table for the
platform generation and verify offsets from the image.

## BPDT and CPD structures

A Boot Partition Descriptor Table (BPDT) groups manifest entries for boot
partitions. Each entry points to a partition header, often a CSE Partition
Descriptor (CPD), which in turn describes one or more subpartitions. The
parsers and constructors are in
[`util/cbfstool/cse_fpt.c`](../../../util/cbfstool/cse_fpt.c),
[`util/cbfstool/cse_serger.c`](../../../util/cbfstool/cse_serger.c), and
[`util/cbfstool/bpdt_formats/`](../../../util/cbfstool/bpdt_formats/) and
`fpt_formats/` directories. The layout constants and manifest definitions are
also in
[`src/soc/intel/common/block/include/intelblocks/cse_layout.h`](../../../src/soc/intel/common/block/include/intelblocks/cse_layout.h).

BPDT entry types include, among others:

| Mnemonic | Type | Role |
| --- | --- | --- |
| `SMIP` | `0x00000001` | Start of ME/partition metadata? Name appears in the parser table. |
| `CSE_RBE` | `0x00000002` | CSE ROM/bypass-related entry. |
| `CSE_BUP` | `0x00000003` | CSE bring-up/boot partition. |
| `UCODE` | `0x00000004` | CPU microcode partition. |
| `IBB` | `0x00000007` | Initial boot block. |
| `S_BPDT` | `0x00000008` | Secondary BPDT. |
| `OBB` | `0x0000000a` | OEM/other boot block. |
| `CSE_MAIN` | `0x0000000b` | CSE main partition. |
| `ISH` | `0x0000000c` | Integrated Sensor Hub firmware. |
| `CSE_IDLM` | `0x0000000d` | CSE image/loader metadata. |
| `IFP_OVERRIDE` | `0x0000000e` | IFP override data. |
| `UTOK` | `0x0000000f` | Unique token data. |
| `UFS_PHY` | `0x00000010` | UFS PHY firmware. |
| `UFS_GPP` | `0x00000011` | UFS GPP firmware. |
| `PMC` | `0x00000012` | Power-management controller firmware. |
| `IUNIT` | `0x00000013` | Integrated I/O unit firmware. |
| `NVM_CFG` | `0x00000014` | NVM configuration. |
| `UEP` | `0x00000015` | User/extension partition. |
| `OEM_KM` | `0x00000016` | OEM key manifest. |
| `PAVP` | `0x00000017` | Protected Audio Video Path firmware. |
| `IOM_FW` | `0x00000018` | I/O Management firmware. |
| `NPHY_FW` | `0x00000019` | Network PHY firmware. |
| `TBT_FW` | `0x0000001a` | Thunderbolt firmware. |
| `ICC` | `0x0000001b` | Integrated Connectivity/Configuration block. |

The names and numeric values come from the local parser tables; not every
type is present on every image. The observed local image contains BPDT
structures at `0xa4000` and `0x1a4000`:

- At `0xa4000`: version 2, 9 entries; CPD/partition data including `RBEP`
  at `0xa5000`, `PMCP` at `0xbd000`, `FTPR` at `0xd2000`, and `OEMP` at
  `0xd4000`.
- At `0x1a4000`: version 2, 11 entries; additional partition structures and
  a CPD entry at `0x1d2000` (`OPR`, count 75 in the observed parse).

Other CPD names observed in the parser's readable tables include `MFTP`,
`UCOD`, `IBBP`, `SBDT`, `OBBP`, `NFTP`, `ISHP`, `DLMP`, `IFPP`, `UFSP`,
`UFSG`, `IUNP`, `NVMC`, `UEPP`, `PAVP`, `IOMP`, `NPHY`, and `TBTP`.
Treat these as parser vocabulary, not as a claim that every name exists in
this `me.bin`.

The CSE Lite source in
[`src/soc/intel/common/block/cse/cse_lite.c`](../../../src/soc/intel/common/block/cse/cse_lite.c)
reads BPDT headers and entries and consumes CSE subpart manifests. The
constants used there include `BPDT_HEADER_SZ`, `SUBPART_HEADER_SZ`,
`SUBPART_ENTRY_SZ`, and the `cse_get_sub_part_fw_version()` helper. This is
the runtime-facing side of the same structures; it is not proof that this
particular blob's subparts were accepted by a board.

## Integration into the G4DEL ROM

The ME file is a build input, not a separate file in CBFS. The current G4DEL
configuration selects:

```text
CONFIG_HAVE_ME_BIN=y
CONFIG_ME_BIN_PATH="deps/blobs/mainboard/asrock/spc741d8/me.bin"
CONFIG_HAVE_IFD_BIN=y
CONFIG_IFD_BIN_PATH="deps/blobs/mainboard/asrock/spc741d8/descriptor.bin"
```

[`src/southbridge/intel/common/firmware/Makefile.mk`](../../../src/southbridge/intel/common/firmware/Makefile.mk)
runs the Intel firmware step after coreboot builds `coreboot.pre`. It first
copies the descriptor with `dd`, then uses:

```text
ifdtool -i ME:$(OBJ_ME_BIN) -O coreboot.pre coreboot.pre
```

This writes the ME blob into the region named by the descriptor. The
`board.fmd` layout must agree with that descriptor, because it defines where
the build tooling expects `SI_ME` to be.

The current correct G4DEL map in
[`src/mainboard/gooxi/g4del/board.fmd`](../../../src/mainboard/gooxi/g4del/board.fmd)
is:

```text
SI_DESC@0x0      0x1000
SI_GBE@0x1000    0x2000
SI_ME@0x3000     0x2fed000
SI_DEVICEEXT@0x2ff0000  0x10000
```

The tracked `me.bin` is `0xFED000` bytes (16,699,392 bytes), so the current
build writes that shorter image at `0x3000`. The `SI_ME` window is larger; the
remaining bytes are not proven to be empty on a real board.

### Historical ME offset, fan, and power failure

A dead-board incident is recorded in [`logs/chat.3.md`](../../../logs/chat.3.md).
The failing build used a different descriptor and a much larger ME file. Its
`board.fmd` put `SI_ME` at `0x1000` with size `0x2fef000` instead of `0x3000`
with size `0x2fed000`. As a result:

- The ME blob was written over the GbE area and the wrong flash offset.
- The flash descriptor still pointed the PCH to the ME region at `0x3000`.
- The PCH did not find valid ME firmware, so the board stayed off: no fans,
  no POST, and no serial output.

The repair restored `SI_ME@0x3000 0x2fed000`, kept `SI_GBE@0x1000 0x2000`,
and selected the descriptor and ME blob that matched the board's flash
layout. The build then completed. The failure/recovery record in
`logs/chat.3.md` is historical ASRock SPC741D8 evidence; it is not a fresh
G4DEL board test. The current G4DEL source uses the matching `board.fmd` and
descriptor/ME paths above, but fan control and host power-on still require
verification on the actual G4DEL board.

## Tool limitation and safe inspection

The checked-in `build/util/cbfstool/cse_fpt` tool was tried against the local
`me.bin` and returned:

```text
E: Could not locate FPT at known offsets.
```

The `cbfstool` command also has no `cse_fpt` subcommand in this build.
Therefore the FPT/BPDT/CPD values above are manual/parser-assisted
observations from the local bytes, not a successful end-to-end
`cse_fpt print` run. They should not be represented as tool-validated output.
For a repeatable comparison:

1. Record the hash and length of the exact `me.bin` you parse.
2. Use `ifdtool -d` or the descriptor page to confirm the `SI_ME` window.
3. Walk the ME layout header at the ME-region start and check the FPT marker
   offsets before trusting any partition entry.
4. Keep any extracted or parsed values with the exact input hash; never
   generalize from the ASRock SPC741D8 file to a G4DEL factory flash without
   a readback.

## Source and reference links

- [PCH, ACPI, and ME/CSE comparison](../pch_acpi_me_comparison.md)

- [`src/soc/intel/common/block/include/intelblocks/cse_layout.h`](../../../src/soc/intel/common/block/include/intelblocks/cse_layout.h)
- [`src/soc/intel/common/block/cse/cse_lite.c`](../../../src/soc/intel/common/block/cse/cse_lite.c)
- [`util/cbfstool/cse_fpt.c`](../../../util/cbfstool/cse_fpt.c)
- [`util/cbfstool/cse_fpt.h`](../../../util/cbfstool/cse_fpt.h)
- [`util/cbfstool/cse_serger.c`](../../../util/cbfstool/cse_serger.c)
- [`src/southbridge/intel/common/firmware/Makefile.mk`](../../../src/southbridge/intel/common/firmware/Makefile.mk)
- [coreboot Intel SoC documentation](https://doc.coreboot.org/soc/intel/index.html)
- [coreboot mainboard documentation](https://doc.coreboot.org/mainboard/index.html)
- [coreboot ifdtool/layout documentation](https://doc.coreboot.org/util/ifdtool/layout.html)

---

## Documentation navigation

[Documentation index](../../README.md) · [Current G4DEL guide](../../g4del_boot_menu/README.md) · [Glossary](../../g4del_boot_menu/glossary.md) · [Evidence and images](../../g4del_boot_menu/evidence_and_images.md) · [Commit audit](../../g4del_boot_menu/commit_audit.md)
