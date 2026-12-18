# G4DEL `board.fmd` and flash layout

![Visual table of contents for G4DEL `board.fmd` and flash layout](../images/cards/g4del_boot_menu-board_fmd_and_flash_layout.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The Gooxi G4DEL target uses a 64 MiB SPI flash image (`0x04000000` bytes).
`src/mainboard/gooxi/g4del/board.fmd` is the source layout; the build generates
the binary FMAP and the local image was checked with `cbfstool layout`.

This page documents the **layout and build-input policy**, not the current
chip contents. An image is identified by its own hash and, for a board test,
by a full-chip readback hash.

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

The G4DEL Kconfig selects `BOARD_ROMSIZE_KB_65536`, `FMDFILE =
"src/mainboard/$(CONFIG_MAINBOARD_DIR)/board.fmd"`, and `SMMSTORE_V2` with
`CONFIG_SMMSTORE_SIZE=0x40000`. The defconfig uses the tracked ASRock SPC741D8
descriptor/ME/GbE inputs and does not select `HAVE_DEVICE_EXP1_BIN`.

## Resolved offsets and sizes

The child regions are laid out sequentially inside their parents. These are
the offsets/sizes in the local 64 MiB build and the generated FMAP:

| Region | Parent | Offset | Size (hex) | Size | Notes |
| --- | --- | ---: | ---: | ---: | --- |
| `FLASH` | — | `0x00000000` | `0x04000000` | 64 MiB | Whole SPI device. |
| `SI_ALL` | `FLASH` | `0x00000000` | `0x03000000` | 48 MiB | Intel descriptor/ME/GbE area. |
| `SI_DESC` | `SI_ALL` | `0x00000000` | `0x00001000` | 4 KiB | Flash descriptor. |
| `SI_GBE` | `SI_ALL` | `0x00001000` | `0x00002000` | 8 KiB | GbE configuration region. |
| `SI_ME` | `SI_ALL` | `0x00003000` | `0x02fed000` | 50,253,824 bytes (47.93 MiB) | ME region; fills the gap to `SI_DEVICEEXT`. |
| `SI_DEVICEEXT` | `SI_ALL` | `0x02ff0000` | `0x00010000` | 64 KiB | Device Exp1 region; not enabled in the current G4DEL defconfig. |
| `SI_BIOS` | `FLASH` | `0x03000000` | `0x01000000` | 16 MiB | Coreboot-controlled BIOS region. |
| `SMMSTORE` | `SI_BIOS` | `0x03000000` | `0x00040000` | 256 KiB | `SMMSTORE(PRESERVE)`, SMMSTORE v2. |
| `BOOTSPLASH` | `SI_BIOS` | `0x03040000` | `0x00100000` | 1 MiB | `CBFS`, boot-logo asset region. |
| `FMAP` | `SI_BIOS` | `0x03140000` | `0x00000800` | 2 KiB | Flash-map metadata region. |
| `COREBOOT` | `SI_BIOS` | `0x03140800` | `0x00ebf800` | 15,464,448 bytes (14.75 MiB) | `CBFS`, coreboot stages, FSP, payload, etc. Ends at `0x04000000`. |

A `cbfstool build/coreboot.rom layout` check matched these boundaries:
`SI_DESC` at 0, `SI_GBE` at 4096, `SI_ME` at 12288, `SI_DEVICEEXT` at
50266112, `SMMSTORE` at 50331648 (preserve), `BOOTSPLASH` at 50593792, and
`COREBOOT` at 51644416. The `FMAP` offset/size comes from the generated map
layout (the boundary before `COREBOOT`).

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
      smm["SMMSTORE 0x03000000, 256 KiB"]
      splash["BOOTSPLASH 0x03040000, 1 MiB"]
      fmap["FMAP 0x03140000, 2 KiB"]
      coreboot["COREBOOT 0x03140800, 14.75 MiB"]
      smm --> splash --> fmap --> coreboot
    end
    SIALL --> SIBIOS
  end
```

The retained historical flash-map SVG is the older static view of the same
64 MiB layout:

![G4DEL 64 MiB flash map](../g4del/images/flash-map.png)

*PNG rendering of the historical flash-map diagram; [SVG source](../g4del/images/flash-map.svg).*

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
  alone.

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

- `SMMSTORE` is 256 KiB with `PRESERVE`. The flash-map flag tells update tools
  to retain this region; the board test must still verify the variable store
  geometry and persistence.
- `BOOTSPLASH` is a 1 MiB CBFS region used for the boot/logo asset. The G4DEL
  Kconfig provides `Documentation/coreboot_logo.bmp` as
  `BOOTSPLASH_REGION_LOGO_FILE`; the EDK2 boot splash input is a separate
  build setting. A packaged logo only proves the build included it, not that
  GOP rendered it.
- `FMAP` and `COREBOOT` complete the BIOS region. Coreboot places its CBFS in
  the remaining `COREBOOT` area; the payload and FSP images are inside that
  CBFS rather than in the factory `SI_ALL` area.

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
| `ifdtool` / `cbfstool` | Descriptor/FMAP and CBFS/layout checks on a built or extracted image. | A successful layout check is not a full-chip readback. |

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
[factory image inventory](../g4del/factory_image_inventory.md),
[offline image inspection](../inspection/server_bin_memory_layout.md),
[preboot isolation](../g4del_preboot_failure_isolation.md), and the
[flash-layout commits](commit_audit.md#key-review-notes).

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](README.md) · [Glossary](glossary.md) · [Evidence and images](evidence_and_images.md) · [Commit audit](commit_audit.md)
