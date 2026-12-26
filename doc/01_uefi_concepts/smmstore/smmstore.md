# SMMSTORE and the UEFI variable store

![Visual table of contents for SMMSTORE and the UEFI variable store](g4del_boot_menu-smmstore.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

SMMSTORE is coreboot's SMM-mediated persistent data store. On G4DEL it is a
256 KiB preserved flash region used by the EDK2 payload as the backing store
for UEFI variables. This page explains the v1/v2 protocols, the coreboot SMM
handler, the coreboot-table handoff, and the EDK2 firmware-volume wrapper. It
also separates what the source guarantees from what must be checked on a
board.

The flash region's location and preservation are described on the
[board.fmd page](../board_fmd/board_fmd_and_flash_layout.md); the coreboot-table mechanism is on
[CBMEM](../cbmem.md).

## What SMMSTORE is and why SMM is involved

UEFI variable services let the OS read and update persistent boot variables.
Those writes must reach the SPI flash even after the OS owns normal memory and
devices. A normal ring-0 write path could be manipulated by the OS, so
coreboot exposes the store through System Management Mode (SMM): the payload
or OS places a request in a shared communication buffer, triggers an SMI,
and the SMM handler performs the flash read/write/erase.

The pieces are:

1. **SMMSTORE flash region**: a region named `SMMSTORE` in the FMAP, with
   `PRESERVE` in `board.fmd`.
2. **Communication buffer**: a CBMEM-backed buffer shared by the caller and
   the SMM handler, identified by `CBMEM_ID_SMM_COMBUFFER`.
3. **Trigger**: the APM SMI command (`APM_CNT_SMMSTORE`) delivered to the
   chipset SMM handler.
4. **SMM handler**: dispatches commands to the coreboot SMMSTORE
   implementation.
5. **Handoff record**: `LB_TAG_SMMSTOREV2` in the coreboot table tells the
   payload the communication buffer, mapped store address, block size, block
   count, and SMI command.
6. **Payload consumer**: EDK2 `SmmStoreLib` issues SMI commands, and
   `SmmStoreFvb`/`EfiVarsLib` expose the raw blocks as a UEFI firmware volume
   and variable store.

## Configuration

The relevant Kconfig is
[`src/drivers/smmstore/Kconfig`](../../../src/drivers/smmstore/Kconfig). It
defines:

- `SMMSTORE`: `"Support for flash based, SMM mediated data store"`, depending
  on `BOOT_DEVICE_SUPPORTS_WRITES` and `HAVE_SMI_HANDLER`; defaults to `y` if
  `PAYLOAD_EDK2`.
- `SMMSTORE_V2`: `"Use version 2 of SMMSTORE API"`, depending on `SMMSTORE`;
  defaults to `y` for `PAYLOAD_EDK2`. Its help notes that v2 makes no
  assumption about the data stored and splits the store into chunks for
  fault-tolerant writes.
- `SMMSTORE_SIZE`: `"size of the SMMSTORE FMAP region"`, default `0x40000`.
  The help notes the append-only v1 implementation and recommends a larger
  region; UEFI requires at least 64 KiB.

The current G4DEL configuration has `CONFIG_SMMSTORE=y`,
`CONFIG_SMMSTORE_V2=y`, and `CONFIG_SMMSTORE_SIZE=0x40000`, giving 256 KiB.
The matching `board.fmd` line is:

```text
SMMSTORE(PRESERVE) 256K
```

The compile-time assertions in
[`src/drivers/smmstore/store.c`](../../../src/drivers/smmstore/store.c) require
the `SMMSTORE` FMAP start to be aligned to the 64 KiB block size and the
region to be at least one block. On G4DEL, `SMMSTORE` begins at
`0x03000000`, which is 64 KiB-aligned, and is exactly four 64 KiB blocks.

## Version 1 versus version 2

The protocol constants and parameter structures are in
[`src/include/smmstore.h`](../../../src/include/smmstore.h). The version is a
coreboot build choice; a v2 handler cannot serve a v1 payload and vice versa.

| Aspect | Version 1 | Version 2 (G4DEL) |
| --- | --- | --- |
| Commands | `READ` (`2`), `APPEND` (`3`), `CLEAR` (`1`) | `RAW_READ` (`5`), `RAW_WRITE` (`6`), `RAW_CLEAR` (`7`); `INIT_DEPRECATED` (`4`) is historical |
| Data format | Coreboot-owned append log with key/value records; entries have key/value sizes, an active byte, 4-byte alignment, and an end marker `0xffffffff` | Unformatted raw blocks; coreboot does not interpret the bytes |
| Access | Whole-store read, append a record, clear the store | Read/write/erase a chunk inside a selected 64 KiB block |
| Fault tolerance | Append-only; no garbage collection in the v1 implementation | Independent blocks allow an A/B or FV-style layout above the raw store |
| Current G4DEL use | Not selected | Selected (`SMMSTORE_V2=y`) |

The v1 record layout visible in `store.c` is documented as:

```text
(
  uint32le_t key_sz
  uint32le_t value_sz
  uint8_t    key[key_sz]
  uint8_t    value[value_sz]
  uint8_t    active       // 0x00 means valid
  align to 4 bytes
)*
uint32le_t endmarker = 0xffffffff
```

That is the **v1** format. With v2, the coreboot side gives the payload raw
64 KiB blocks; the EDK2 `EfiVarsLib` builds the firmware-volume and variable
store headers inside those blocks. Do not describe the v1 key/value layout as
the v2 wire format.

V2's parameter structures are packed little-endian values:

```c
struct smmstore_params_raw_read {  uint32_t bufsize, bufoffset, block_id; };
struct smmstore_params_raw_write { uint32_t bufsize, bufoffset, block_id; };
struct smmstore_params_raw_clear { uint32_t block_id; };
```

The operation copies between the selected block at `block_id` and the shared
communication buffer at `bufoffset`, for `bufsize` bytes. The block ID must
be in range and `bufoffset + bufsize` must stay inside the block
(`SMM_BLOCK_SIZE`, 64 KiB). The result code is `SMMSTORE_RET_SUCCESS` (0),
`SMMSTORE_RET_FAILURE` (1), or `SMMSTORE_RET_UNSUPPORTED` (2); the status is
returned through the SMI save-state register convention.

There is also `SMMSTORE_CMD_USE_FULL_FLASH` (`0x80`). It is used by capsule
updates as a standalone command or a modifier to v2 commands so the
implementation can address the whole flash device instead of only the
`SMMSTORE` region. It is gated by `CONFIG(DRIVERS_EFI_UPDATE_CAPSULES)` and
is not part of the normal variable-store path. Do not assume capsule updates
are enabled merely because v2 is enabled.

## Coreboot SMM handler path

Coreboot's SMM handler is
[`src/drivers/smmstore/smi.c`](../../../src/drivers/smmstore/smi.c), reached from
the chipset SMM dispatcher in
[`src/soc/intel/common/block/smm/smihandler.c`](../../../src/soc/intel/common/block/smm/smihandler.c)
case `APM_CNT_SMMSTORE`.

`smstore_exec()` first calls `smmstore_preprocess_cmd()` (capsule
handling), rejects a missing parameter except for `CLEAR`, then dispatches to
`smmstorev1_exec()` or `smmstorev2_exec()` according to
`CONFIG(SMMSTORE_V2)`. Both validate that parameters and buffers do not point
into SMRAM before touching them (`range_check()`). V2 lazily initializes once
by obtaining the communication buffer base/size and calling
`smmstore_init()`; subsequent v2 commands use the raw read/write/clear
routines.

The flash-region routines in
[`src/drivers/smmstore/store.c`](../../../src/drivers/smmstore/store.c) locate
the `SMMSTORE` FMAP area and create read/write subregions. A write or erase
must address the correct 64 KiB-aligned block. The v2 clear operation erases
a full 64 KiB block; the communication buffer is not cleared by that
operation. This is why the payload's block-level layout and update logic must
be robust against power interruption and must not write across block
boundaries incorrectly.

## Handoff to the payload

The ramstage record is emitted from
[`src/drivers/smmstore/ramstage.c`](../../../src/drivers/smmstore/ramstage.c)
and placed in the coreboot table when `CONFIG(SMMSTORE_V2)` is enabled. The
record fields are defined by `struct lb_smmstorev2` in
[`src/commonlib/include/commonlib/coreboot_tables.h`](../../../src/commonlib/include/commonlib/coreboot_tables.h):

| Field | Meaning |
| --- | --- |
| `com_buffer`, `com_buffer_size` | Shared SMMSTORE communication buffer from CBMEM ID `CBMEM_ID_SMM_COMBUFFER`. |
| `mmap_addr` | Physical memory-mapped address of the SMMSTORE flash region, from `smmstore_get_info()`. |
| `num_blocks`, `block_size` | Geometry; with 256 KiB and 64 KiB blocks, four blocks. |
| `apm_cmd` | APM command used to trigger the SMMSTORE SMI. |

The record is added in
[`src/lib/coreboot_table.c`](../../../src/lib/coreboot_table.c): after
`add_cbmem_pointers()`, the table constructor calls `lb_smmstorev2()` when
`CONFIG(SMMSTORE_V2)` is enabled. The EDK2 parser has a matching tag in
[`DasharoPayloadPkg/Include/Coreboot.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Coreboot.h)
and consumes it in
[`DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c).
`ParseSMMSTOREInfo()` fills `SMMSTORE_INFO`, and the payload stores that
description for the SMMSTORE libraries.

Because the record is generated from runtime geometry, the payload should
not hard-code `0x40000` or four blocks. If the board's `SMMSTORE_SIZE` changes
and the payload does not use the parsed geometry, variable writes can target
the wrong block or fail alignment checks.

## EDK2 firmware-volume and variable-store wrapper

The EDK2 side is more than a thin SMI wrapper. The relevant files are:

- [`DasharoPayloadPkg/Library/SmmStoreLib/SmmStore.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/SmmStoreLib/SmmStore.c),
  `SmmStore.h`, `SmmStoreLib.inf`, and `X64/SmmStore.nasm`: the SMI trigger
  and public block/read/write APIs.
- [`DasharoPayloadPkg/Include/Library/SmmStoreLib.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Library/SmmStoreLib.h):
  `SmmStoreLibGetBlockSize`, `GetNumBlocks`, `GetMmioAddress`, `Read`,
  `Write`, `EraseBlock`, and the `ReadAnyBlock`/`WriteAnyBlock`/`EraseAnyBlock`
  variants used by capsule/update code.
- [`DasharoPayloadPkg/SmmStoreFvb/SmmStoreFvbRuntime.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SmmStoreFvb/SmmStoreFvbRuntime.c),
  `SmmStoreFvbRuntime.h`, and `SmmStoreFvbRuntimeDxe.c`: expose the store as
  a Firmware Volume Block protocol so EDK2's variable driver can use it.
- [`DasharoPayloadPkg/SmmStorePei/SmmStorePei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SmmStorePei/SmmStorePei.c):
  PEI-side initialization that produces the variable-flash info HOB used to
  describe the store.
- [`DasharoPayloadPkg/Library/EfiVarsLib/EfiVarsLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/EfiVarsLib/EfiVarsLib.c):
  constructs the `EFI_FIRMWARE_VOLUME_HEADER` and authenticated
  `VARIABLE_STORE_HEADER` inside the raw SMMSTORE blocks.

`EfiVarsLib.c` shows the wrapper concretely. It gets the block size from
`SmmStoreLibGetBlockSize()`, requires `Fv.Length` to be a multiple of that
block size, fills the volume with `0xff`, writes a
`gEfiSystemNvDataFvGuid` firmware volume header with a block map
(`NumBlocks = Fv.Length / BlockSize`, `Length = BlockSize`), computes the FV
checksum, and then writes the variable store header with:

```text
VarStoreHdr->Size = BlockSize * (Fv.Length / BlockSize / 2 - 1) - VolHdrLen
```

`BlSupportPei.c` validates and sizes the split before that wrapper runs. It
requires `NumBlocks >= 4`, then computes:

```text
NvStorageSize  = NumBlocks * BlockSize
FtwSpareSize   = (NumBlocks / 2) * BlockSize
FtwWorkingSize = BlockSize
NvVariableSize = NvStorageSize - FtwSpareSize - FtwWorkingSize
```

For the G4DEL four-block store (`4 x 64 KiB`), `NvStorageSize = 0x40000`,
`FtwSpareSize = 0x20000`, `FtwWorkingSize = 0x10000`, and
`NvVariableSize = 0x10000`. The host
[`util/smmstoretool/fv.c`](../../../util/smmstoretool/fv.c) uses the same
64 KiB block size and a single-FV layout when it builds or inspects a store.
These formulas matter because the raw region is not simply "half variable
store": one full block is also reserved for FTW working space.

The platform description and flash definition include these components in
[`DasharoPayloadPkg.dsc`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dsc)
and [`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf);
`SmmStoreLib` is mapped to the Dasharo implementation there.

## Data-layout diagram

```mermaid
flowchart TB
  subgraph FLASH["G4DEL flash: SI_BIOS"]
    S["SMMSTORE (PRESERVE)\n0x03000000, 256 KiB\n4 x 64 KiB raw blocks"]
  end
  subgraph CB["coreboot"]
    FMAP["FMAP region lookup"]
    SMM["SMM handler\nsmmstore_exec()"]
    CT["coreboot table\nLB_TAG_SMMSTOREV2"]
  end
  subgraph EDK["EDK2 payload"]
    LIB["SmmStoreLib\nSMI trigger + block ops"]
    FVB["SmmStoreFvb\nEFI_FIRMWARE_VOLUME_BLOCK_PROTOCOL"]
    VARS["EfiVarsLib\nFV + variable store headers"]
    UEFI["UEFI variable services"]
  end
  FMAP --> S
  CT --> LIB
  LIB -->|"APM SMI + comm buffer"| SMM
  SMM -->|"read/write/erase block"| S
  LIB --> FVB --> VARS --> UEFI
```

The diagram shows the two directions: the payload issues SMI requests through
`SmmStoreLib`, and the SMM handler performs the actual flash operations. The
mapped store address in the coreboot table is used for reading geometry or
direct access paths; writes must still follow the SMI protocol and SMM's
access checks.

## Verification and failure boundaries

The following checks distinguish configuration, packaging, and runtime
evidence:

- **Source/configuration**: `CONFIG_SMMSTORE_V2=y`,
  `CONFIG_SMMSTORE_SIZE=0x40000`, `SMMSTORE(PRESERVE)` in `board.fmd`, and
  `LB_TAG_SMMSTOREV2` emitted by `coreboot_table.c`.
- **Build layout**: `cbfstool layout` should show `SMMSTORE` at
  `0x03000000` with size `0x40000` and preservation marking. The
  [board.fmd page](../board_fmd/board_fmd_and_flash_layout.md) records the artifact observation.
- **Payload**: `CbParseLib` must find `CB_TAG_SMMSTOREV2`; the resulting
  `SMMSTORE_INFO` should report four 64 KiB blocks for the current layout.
  `EfiVarsLib` then creates the FV/variable headers during first
  initialization.
- **Runtime**: only a booted payload and a variable write/readback test can
  establish that the SMM handler, flash write protection, and firmware-volume
  layout work together. A build that includes the driver does not prove
  variable persistence.

Common failure signatures are: variable updates failing with write errors
(SMI trigger or flash-protection problem), a corrupted/empty variable store
(wrong block geometry or interrupted erase/write), missing `SMMSTORE` FMAP
region (layout mismatch), or a payload seeing wrong block count (stale
coreboot-table handoff). Check the corresponding evidence layer before
changing the flash map.

## Related pages and links

- [CBMEM](../cbmem.md) — `LB_TAG_SMMSTOREV2`, communication buffer, coreboot table.
- [board.fmd](../board_fmd/board_fmd_and_flash_layout.md) — exact `SMMSTORE` offset/size and preservation.
- [UEFI concepts](../uefi_concepts.md) — FV, FFS, boot/runtime services.
- [Boot enablement](../../g4del_boot_menu/boot_enablement.md) — payload boot and diagnostics.
- [coreboot SMMSTORE v2 documentation](https://doc.coreboot.org/drivers/smmstorev2.html)
- [coreboot SMMSTORE documentation](https://doc.coreboot.org/drivers/smmstore.html)
- [coreboot flashmap documentation](https://doc.coreboot.org/lib/flashmap.html)
- [`src/include/smmstore.h`](../../../src/include/smmstore.h)
- [`src/drivers/smmstore/store.c`](../../../src/drivers/smmstore/store.c)
- [`src/drivers/smmstore/smi.c`](../../../src/drivers/smmstore/smi.c)
- [`Documentation/drivers/smmstorev2.md`](../../../Documentation/drivers/smmstorev2.md)
