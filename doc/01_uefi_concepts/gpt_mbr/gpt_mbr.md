# GPT and MBR partition tables on G4DEL

![Visual table of contents for GPT and MBR partition tables on G4DEL](g4del_boot_menu-gpt_mbr.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

G4DEL firmware itself lives in the 64 MiB SPI flash (`COREBOOT` and the other
FMAP regions), not in a GPT or MBR partition table. GPT and MBR describe
attached block devices such as NVMe, SATA, USB, or virtual disks. The EDK2
payload uses them to find an EFI System Partition, load files from FAT, and
hand control to an OS loader. This page records the verified on-disk
structures and the payload parsing path; it does not claim that a particular
disk was probed or booted on this board.

The ESP filesystem side is on the [ESP page](../esp/esp.md); flash layout is separate
and is on [board.fmd](../board_fmd/board_fmd_and_flash_layout.md).

## Structure definitions and byte layout

The UEFI header definitions are in
[`MdePkg/Include/Uefi/UefiGpt.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Uefi/UefiGpt.h)
and
[`MdePkg/Include/IndustryStandard/Mbr.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/IndustryStandard/Mbr.h)
in the paired EDK2 checkout.

### GPT header and entry

`EFI_PARTITION_TABLE_HEADER` is packed and 92 bytes long. Its fields, in
order, are:

| Field | Size | Meaning |
| --- | ---: | --- |
| `Header.Signature` | 8 | `EFI_PTAB_HEADER_ID`, the ASCII bytes `EFI PART` |
| `Header.Revision` | 4 | GPT revision |
| `Header.HeaderSize` | 4 | Header size, normally 92 |
| `Header.CRC32` | 4 | CRC32 of this header with `Header.CRC32` zeroed |
| `Header.Reserved` | 4 | Must be zero |
| `MyLBA` | 8 | LBA holding this header (`1` for primary) |
| `AlternateLBA` | 8 | LBA of the backup (`LastBlock` for primary) |
| `FirstUsableLBA` | 8 | First usable data LBA |
| `LastUsableLBA` | 8 | Last usable data LBA |
| `DiskGUID` | 16 | Disk identifier |
| `PartitionEntryLBA` | 8 | First LBA of the entry array |
| `NumberOfPartitionEntries` | 4 | Entry count |
| `SizeOfPartitionEntry` | 4 | Bytes per entry; at least 128 and a power-of-two multiple |
| `PartitionEntryArrayCRC32` | 4 | CRC32 over `NumberOfPartitionEntries * SizeOfPartitionEntry` bytes |

The minimum entry-array reserve is `EFI_GPT_PART_ENTRY_MIN_SIZE` = 16,384
bytes (`16384`). A standard 128-entry table with 128-byte entries occupies
exactly 16,384 bytes. `EFI_PARTITION_ENTRY` begins with `PartitionTypeGUID`
and `UniquePartitionGUID` (16 bytes each), then `StartingLBA`, `EndingLBA`,
64-bit `Attributes`, and a 36-character `CHAR16 PartitionName`. The type GUID
`00000000-0000-0000-0000-000000000000` marks an unused entry; the UEFI System
Partition type GUID is `C12A7328-F81F-11D2-BA4B-00A0C93EC93B`, declared in
[`MdePkg/MdePkg.dec`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/MdePkg.dec)
as `gEfiPartTypeSystemPartGuid` and exposed by `MdePkg/Include/Guid/Gpt.h`.

The primary header is at `PRIMARY_PART_HEADER_LBA`, LBA `1`; the backup header
is at the device's last LBA. Each header points to its alternate through
`AlternateLBA`, and each has its own entry array. The primary array normally
starts at LBA `2`; the backup array follows `LastUsableLBA`, and the backup
header follows the backup array at the last LBA.

### MBR and protective MBR

`MASTER_BOOT_RECORD` is exactly `MBR_SIZE` = 512 bytes:

| Byte range | Field | Size |
| ---: | --- | ---: |
| `0x000..0x1B7` | `BootStrapCode` | 440 |
| `0x1B8..0x1BB` | `UniqueMbrSignature` | 4 |
| `0x1BC..0x1BD` | `Unknown` | 2 |
| `0x1BE..0x1FD` | `Partition[4]` | 4 × 16 = 64 |
| `0x1FE..0x1FF` | `Signature` | 2, little-endian `0xAA55` |

Each `MBR_PARTITION_RECORD` is 16 bytes: `BootIndicator`, CHS start bytes
(`StartHead`, `StartSector`, `StartTrack`), `OSIndicator`, CHS end bytes
(`EndHead`, `EndSector`, `EndTrack`), `StartingLBA[4]`, and `SizeInLBA[4]`.
The legacy limits are four primary entries and 32-bit LBA fields.

The MBR type values relevant here are:

| `OSIndicator` | Name | Use |
| ---: | --- | --- |
| `0xEE` | `PMBR_GPT_PARTITION` | Protective MBR entry covering a GPT disk |
| `0xEF` | `EFI_PARTITION` | MBR-typed EFI System Partition |

A GPT disk normally contains a protective MBR with one `0xEE` entry so old
tools do not treat the disk as unused; the real partition table is the GPT.
The EDK2 MBR parser also recognizes a classic MBR partition marked `0xEF` and
assigns it the EFI system partition GUID for the boot manager. Do not confuse
the `0xEF` MBR marker with the GPT type GUID above.

## EDK2 parsing path

The payload builds the disk stack from
[`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf),
which includes `DiskIoDxe`, `PartitionDxe`, SATA/AHCI, NVMe, SCSI, USB mass
storage, and `FatPkg/EnhancedFatDxe/Fat.inf` (`FatDxe`).

[`MdeModulePkg/Universal/Disk/PartitionDxe/Partition.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Universal/Disk/PartitionDxe/Partition.c)
provides the driver binding and dispatches to either
[`Gpt.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Universal/Disk/PartitionDxe/Gpt.c)
or
[`Mbr.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Universal/Disk/PartitionDxe/Mbr.c)
for each block device. GPT validation is visible in `Gpt.c`:

- `PartitionValidGptTable()` checks the signature, bounds, `HeaderSize`,
  `SizeOfPartitionEntry`, header CRC, and entry-array CRC via
  `gBS->CalculateCrc32()`.
- `PartitionCheckGptEntryArrayCRC()` reads the entry array and compares its
  computed CRC with `PartitionEntryArrayCRC32`.
- `PartitionInstallGptChildHandles()` tries the primary header at LBA `1`,
  falls back to the backup at `LastBlock` if the primary is invalid, and
  restores the missing side with `PartitionRestoreGptTable()` when needed.
- For each valid nonzero entry it creates child handles with `PartitionInfo`
  type GPT and marks `System = 1` when the type equals
  `gEfiPartTypeSystemPartGuid`. `SmmStore` and other flash regions are not
  involved.

MBR parsing follows the same block-device path. `PartitionInstallMbrChildHandles`
reads the 512-byte record, checks the `0xAA55` signature and non-overlapping
entries, and installs child handles for MBR entries. An `EFI_PARTITION`
(`0xEF`) entry is marked as the system partition; extended partitions are
followed through their EBR chain. The MBR code is for legacy or MBR-formatted
media and is not a CSM, INT 13h emulator, or BIOS-boot implementation.

For the boot manager, `BmBoot.c` in
[`MdeModulePkg/Library/UefiBootManagerLib`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Library/UefiBootManagerLib/BmBoot.c)
calls `IsEfiSysPartition()` on `SimpleFileSystem` handles and only creates
preinstalled options for handles whose `EFI_PARTITION_INFO_PROTOCOL.System`
is `1`. That is the link between GPT/MBR type parsing and the visible boot
options; see [ESP](../esp/esp.md) for the files and paths it checks.

## Verification and failure boundaries

Read-only host checks on a disk image or block device are enough to inspect
the layout:

```sh
sgdisk -p /dev/nvme0n1        # GPT header and entries, read-only
sgdisk -v /dev/nvme0n1        # GPT CRC and backup-table check
gdisk -l /dev/nvme0n1         # show type GUIDs and partition LBAs
fdisk -l /dev/nvme0n1         # MBR or protective-MBR view
xxd -s 510 -l 2 /dev/nvme0n1  # MBR signature bytes: 55 aa
```

Inside the UEFI Shell, `map -r` and the filesystem mappings show which FAT
partitions the payload discovered; `fs0:` style navigation then exposes the
files. None of these commands modifies the layout; do not run formatting or
repair tools on a board under test.

| Symptom | Likely layer | Evidence needed |
| --- | --- | --- |
| No block device at all | Storage controller, PCI enumeration, or USB stack | PCI/USB inventory plus coreboot/EDK2 logs. |
| Device present but no partition handles | MBR signature, GPT CRC, or entry bounds | Hex/read-only partition table dump and PartitionDxe debug log. |
| Partition present but no boot option | Not ESP type, unsupported filesystem, or no recognized loader path | GPT/MBR type GUID and FAT listing. |
| Boot option appears then fails | Loader file missing/corrupt or `LoadImage`/`StartImage` failure | EFI image header, filesystem path, and EDK2 image-load trace. |
| OS boot loader starts but system stops | Kernel/initrd, boot parameters, or OS driver handoff | OS trace; not a partition-table fault. |

The source and validator behavior above are static evidence. No retained G4DEL
capture in this guide proves that a specific GPT disk was enumerated or that
an OS loader reached the kernel.

## Related pages

- [ESP and FAT boot files](../esp/esp.md) — the filesystem and loader paths inside
  the system partition.
- [Boot menu](../../g4del_boot_menu/boot_menu.md) — how enumerated boot options are shown and
  selected.
- [Boot enablement](../../g4del_boot_menu/boot_enablement.md) — payload and boot chain.
- [SMMSTORE](../smmstore/smmstore.md) — persistent variables in SPI, separate from disk
  partitions.
- [UEFI concepts](../uefi_concepts.md) — protocols, BDS, and OS handoff.
- [Evidence and images](../../g4del_boot_menu/evidence_and_images.md) — generated diagrams and
  capture boundaries.
