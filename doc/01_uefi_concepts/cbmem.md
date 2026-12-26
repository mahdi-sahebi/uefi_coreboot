# CBMEM and coreboot-table handoff

![Visual table of contents for CBMEM and coreboot-table handoff](g4del_boot_menu-cbmem.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

CBMEM (coreboot memory) is the allocator coreboot uses to keep data alive
after early boot and to hand it to the payload. On G4DEL it carries the
console ring, tables, framebuffer information, the logo record, and the
SMMSTORE communication buffer. This page explains the allocator and its
record formats, then maps the coreboot side to the EDK2 `CbParseLib` consumer.

CBMEM is memory-resident; it is not the flash layout. The flash regions are
described on the [Flash Descriptor page](flash_descriptor/flash_descriptor.md) and in
[board.fmd and flash layout](board_fmd/board_fmd_and_flash_layout.md). For the UEFI
concepts behind the payload, see [UEFI concepts](./uefi_concepts.md).

## Allocator and initialization

The public header is [`src/include/cbmem.h`](../../src/include/cbmem.h). It
defines the dynamic allocator parameters, including
`DYN_CBMEM_ALIGN_SIZE` (4096), `CBMEM_ROOT_MIN_SIZE`, `CBMEM_SM_ROOT_SIZE`
(1024), and `CBMEM_SM_ALIGN` (32), and declares the main API:

| API | Purpose |
| --- | --- |
| `cbmem_initialize()` | Locate or create the CBMEM area during ramstage initialization and recover the top pointer. |
| `cbmem_initialize_empty()` | Create an empty CBMEM area; used on paths where a fresh area is required. |
| `cbmem_add(id, size)` | Allocate a region with a 32-bit CBMEM ID and return its address. |
| `cbmem_find(id)` | Find an existing region by ID. |
| `cbmem_top()` / `cbmem_top_chipset()` | Report the current top of usable CBMEM memory. |
| `cbmem_add_bootmem()` | Reserve the CBMEM area from the boot-memory allocator. |
| `cbmem_add_records_to_cbtable()` | Publish the coreboot-table view of selected CBMEM records. |
| `cbmem_list()` | Print the CBMEM entries for debugging. |

The implementation is split between the generic CBMEM layer and chipset
hooks. [`src/lib/hardwaremain.c`](../../src/lib/hardwaremain.c) drives the
ramstage initialization sequence; the FSP memory-init path in
[`src/drivers/intel/fsp2_0/memory_init.c`](../../src/drivers/intel/fsp2_0/memory_init.c)
sets up the reserved-memory/CBMEM region used by the Intel FSP flow. The
chipset's `cbmem_top_chipset()` provides the top boundary; CBMEM must not
overlap live firmware data or the payload.

### Dynamic roots and recovery

Modern coreboot uses an indexed memory descriptor rather than a single fixed
global. The private layout is in
[`src/include/imd_private.h`](../../src/include/imd_private.h): an
`imd_root_pointer` points at an `imd_root`, which describes a set of
`imd_entry` records and their allocation ranges, with multiple roots arranged
so an allocation can migrate when it outgrows its current area. The magic
value `0xc0389481` identifies a valid root while scanning. The allocator is
implemented in [`src/lib/imd_cbmem.c`](../../src/lib/imd_cbmem.c).

Two consequences are useful when debugging:

- CBMEM entries are found by ID, not by assuming they stay at the same
  address between stages or builds. A payload address comes from the
  coreboot table or the CBMEM pointer record, never from a hard-coded offset.
- A large allocation can move a smaller/older region during root migration.
  If a buffer address is captured before a later large allocation, refresh it
  after the allocation sequence. This is a property of the dynamic IMD
  design, not a G4DEL-specific defect.

## Console ring

[`src/lib/cbmem_console.c`](../../src/lib/cbmem_console.c) stores the
coreboot console in CBMEM so the payload and later firmware can retrieve
earlier boot messages. The header is:

```c
struct cbmem_console {
	u32 size;
	u32 cursor;
	u8 body[];
};
```

The cursor is masked with `CURSOR_MASK`; an overflow flag is kept in the high
bit. The upper-level console driver knows that the active buffer may be the
static bootblock buffer before relocation and the CBMEM console afterward.
The CBMEM console ID is `CBMEM_ID_CONSOLE`. A full console can wrap and set
the overflow state; an empty or truncated looking log therefore does not
necessarily mean no earlier messages existed. Check the size/cursor and the
build's console configuration before drawing conclusions from a short log.

## Coreboot table records

Coreboot's handoff interface is not CBMEM itself. It is a tagged table built
in memory with an `LBIO` header (magic, table bytes, entry count, checksum)
followed by variable-length records. The table is what the payload parser
walks. The record definitions are in
[`src/commonlib/include/commonlib/coreboot_tables.h`](../../src/commonlib/include/commonlib/coreboot_tables.h).

| Record | Tag value | Role |
| --- | ---: | --- |
| `LB_TAG_CBMEM_ENTRY` | `0x0031` | Describes a named CBMEM region by ID, address, and size; allows the payload to find CBMEM data without enumerating the allocator. |
| `LB_TAG_SMMSTOREV2` | `0x0039` | Describes the SMMSTORE v2 communication buffer, mapped address, block count, and block size. See [SMMSTORE](smmstore/smmstore.md). |
| `LB_TAG_LOGO` | `0x00a0` | Describes the logo CBMEM region (address and size) that the payload's logo module may consume. See [boot splash](../21_boot_splash/boot_splash.md). |

[`src/lib/coreboot_table.c`](../../src/lib/coreboot_table.c) constructs the
table. `add_cbmem_pointers()` walks the CBMEM ID-to-tag mapping and emits
`lb_cbmem_entry` records for selected regions, such as console timestamps,
ACPI GNVS/CNVS, VPD, WiFi calibration, TPM log, FMAP, and vboot work buffer,
and maps `CBMEM_ID_TIANOCORE_LOGO` to `LB_TAG_LOGO`. The function is called
from the table-building path (around line 603 in the checked-out file), and
the SMMSTORE v2 record is appended immediately afterward when
`CONFIG(SMMSTORE_V2)` is enabled. The exact set emitted depends on the
configuration and the presence of each CBMEM entry.

Record structures are deliberately simple:

- `struct lb_cbmem_entry` carries `address`, `entry_size`, and `id`.
- `struct lb_cbmem_ref` carries a `tag`, `size`, and `cbmem_addr`; the
  higher-level parser resolves that reference to the actual CBMEM buffer.
- `struct lb_smmstorev2` carries the command buffer pointer/size, flash mapping
  address, `num_blocks`, `block_size`, and `apm_cmd`.

The coreboot-side code uses the CBMEM IDs to identify allocations. The
payload-side code should use the tags and fields in the table rather than
reconstructing CBMEM internals.

## From coreboot tables to EDK2 HOBs

The EDK2 side lives in the pinned checkout under
`payloads/external/edk2/workspace/mahdi-sahebi/`. The relevant files are:

- [`DasharoPayloadPkg/Include/Coreboot.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Coreboot.h)
  mirrors coreboot table tags for the payload parser. It defines
  `CB_TAG_SMMSTOREV2` (`0x0039`) and `CB_TAG_LOGO` (`0x00a0`).
- [`DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c)
  implements the parser used by the Dasharo payload.
- [`MdePkg/Include/Pi/PiHob.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Pi/PiHob.h)
  defines the HOB types that the payload builds for DXE.

`CbParseLib` performs the translation: it scans the tables by tag and copies
the relevant values into an `EFI_HOB` list or platform data structures.
`ParseSMMSTOREInfo()` reads `CB_TAG_SMMSTOREV2` and fills `SMMSTORE_INFO`
(`num_blocks`, `block_size`, command buffer, and related fields), which
becomes the descriptor used by the SmmStore library and variable-store
code. Logo handling reads `CB_TAG_LOGO` and converts the coreboot record into
a graphics/logo handoff; `ParseGraphicsInfo()` similarly extracts the
linear-framebuffer description. HOBs are then available to DXE drivers
through the standard PI HOB list rather than through coreboot-specific APIs.

The boundary is important: coreboot's `lb_*` records use coreboot's field
names and layout; the payload must use the matching `CbParseLib` parser and
`Coreboot.h` definitions. Changing a coreboot tag or record field without
updating the pinned payload's parser creates a silent handoff mismatch, not a
compile error in the coreboot build. The G4DEL payload revision is part of
the [menuconfig](../06_menuconfig/menuconfig.md) and [build](../build.md) configuration.

## Memory-layout diagram

```mermaid
flowchart TB
  subgraph RAM["System RAM after coreboot ramstage"]
    direction TB
    CT["coreboot table (LBIO)\nheader + tagged records"]
    subgraph CBM["CBMEM area (dynamically allocated)"]
      C1["console ring\nCBMEM_ID_CONSOLE"]
      C2["tables / ACPI / VPD\nselected IDs"]
      C3["Tianocore logo buffer\nCBMEM_ID_TIANOCORE_LOGO\n0x42475254"]
      C4["SMMSTORE command buffer\nCBMEM_ID_SMM_COMBUFFER"]
    end
    FB["framebuffer and device memory\nreported by table records"]
  end
  CT -->|"lb_cbmem_entry / lb_cbmem_ref"| CBM
  CT -->|"LB_TAG_LOGO"| C3
  CT -->|"LB_TAG_SMMSTOREV2"| C4
  CT -->|"framebuffer record"| FB
```

The diagram shows relationships, not fixed addresses. The actual addresses
are assigned at runtime and published in the coreboot table. The CBMEM ID
`CBMEM_ID_TIANOCORE_LOGO` is defined as `0x42475254` in
[`src/commonlib/bsd/include/commonlib/bsd/cbmem_id.h`](../../src/commonlib/bsd/include/commonlib/bsd/cbmem_id.h).

## G4DEL handoff checklist

- Confirm the coreboot build ran `cbmem_initialize()` and that the payload
  receives the table pointer expected by its entry code.
- In a coreboot debug log, use the `cbmem` output to verify the presence and
  bounds of the console, SMMSTORE buffer, and logo entries.
- In the payload, parse the table through `CbParseLib`; do not assume a fixed
  address or a fixed CBMEM root location.
- If the payload has a logo, SMMSTORE, or framebuffer failure, check the
  corresponding table tag and parser path before changing the flash layout.
  The symptoms overlap across the three carriers, so distinguish them with
  the diagnostic procedure on the related pages.

No CBMEM contents or coreboot-table dump from a fresh G4DEL boot is claimed
on this page. The source paths and table formats above define what must be
observed; the [evidence page](../g4del_boot_menu/evidence_and_images.md) records what is
actually available.

## Related pages

- [UEFI concepts](./uefi_concepts.md)
- [SMMSTORE](smmstore/smmstore.md)
- [Boot splash](../21_boot_splash/boot_splash.md)
- [Boot enablement](../g4del_boot_menu/boot_enablement.md)
- [Problems and fixes](../g4del_boot_menu/bugs_and_fixes.md)
- [Build and inspection](../build.md)
