# UEFI ESP and FAT boot files on G4DEL

![Visual table of contents for UEFI ESP and FAT boot files on G4DEL](g4del_boot_menu-esp.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

An EFI System Partition (ESP) is a FAT-formatted partition on an attached
disk, identified by the GPT type GUID
`C12A7328-F81F-11D2-BA4B-00A0C93EC93B` (or MBR type `0xEF`). It holds UEFI
images the payload can load, including OS loaders and Shell utilities. It is
separate from the G4DEL coreboot/EDK2 firmware: the firmware is assembled into
the 64 MiB SPI image, the EDK2 payload is packed into `COREBOOT` as
`UEFIPAYLOAD.fd`, and persistent UEFI variables are stored in `SMMSTORE`.
An ESP is required for disk-based OS loaders, not for running the onboard
payload itself.

Partition-table parsing is on the [GPT/MBR page](../gpt_mbr/gpt_mbr.md); flash regions
are on [board.fmd](../board_fmd/board_fmd_and_flash_layout.md) and [SMMSTORE](../smmstore/smmstore.md).

## Firmware versus ESP contents

| Object | Where it lives on G4DEL | Role |
| --- | --- | --- |
| Coreboot stages and FSP | SPI flash `COREBOOT` CBFS | Silicon, memory, and platform initialization. |
| EDK2 payload | `UEFIPAYLOAD.fd` in `COREBOOT` CBFS | UEFI firmware services, DXE drivers, BDS, boot menu, Shell. |
| UEFI variables | SPI `SMMSTORE` (256 KiB preserve region) | Boot order, setup variables, persistent UEFI state. |
| ESP | FAT partition on NVMe/SATA/USB disk | OS loaders, boot configuration, and optional UEFI applications. |
| Kernel and initramfs | Usually on a Linux root partition or ESP | Started by the OS loader after ExitBootServices. |

The G4DEL flash layout therefore does not contain an ESP filesystem;
`cbfstool` regions describe SPI, not a partition table. Conversely, an ESP
does not contain the `DasharoPayloadPkg` firmware image on this port.

## Driver stack in the payload

[`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
includes the storage and filesystem drivers needed for ESP discovery:

| Driver | FDF role |
| --- | --- |
| `DiskIoDxe` | Raw block I/O abstraction. |
| `PartitionDxe` | GPT and MBR parsing; produces partition child handles and `PartitionInfo`. |
| `FatPkg/EnhancedFatDxe/Fat.inf` | Mounts FAT12/16/32 filesystems as `SimpleFileSystem`. |
| `SataControllerDxe`, `AtaBusDxe`, `AtaAtapiPassThruDxe` | SATA/AHCI and ATAPI path. |
| `NvmExpressDxe` | NVMe namespaces. |
| `ScsiBusDxe`, `ScsiDiskDxe` | SCSI disks. |
| `UsbBusDxe`, `UsbMassStorageDxe`, `UsbKbDxe` | USB storage and keyboard. |

`smmstore` is not part of this stack: it is the flash-backed variable
storage exposed during UEFI runtime, not a filesystem partition.

## How the boot manager finds an ESP

[`BmBoot.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Library/UefiBootManagerLib/BmBoot.c)
implements the relevant BDS path:

1. `BmEnumeratePreInstalledBootOptions()` locates every
   `gEfiSimpleFileSystemProtocolGuid` handle.
2. `IsEfiSysPartition()` checks the partition's
   `EFI_PARTITION_INFO_PROTOCOL.System` flag. `PartitionDxe` sets that flag
   for GPT type `C12A7328-F81F-11D2-BA4B-00A0C93EC93B` or MBR type `0xEF`.
3. Non-ESP filesystems are skipped with a `Skipping, not an ESP` diagnostic.
4. For an ESP, the manager tests known loader paths with
   `CheckIfFilesExistAndCreateBootOptions()`, accepting only a supported
   machine type and an EFI application subsystem image.
5. Removable media is skipped for the regular preinstalled list, except that
   the Dasharo Tools Suite path is explicitly checked first. The BDS
   removable-media fallback still uses the standard removable path described
   below.

The recognized preinstalled file paths in `BmBoot.c` are:

| Path | Displayed option |
| --- | --- |
| `\EFI\Microsoft\Boot\bootmgfw.efi` | Windows Boot Manager (on `%s`) |
| `\EFI\ubuntu\shimx64.efi` | Ubuntu (on `%s`), with `\EFI\ubuntu\grubx64.efi` fallback |
| `\EFI\redhat\shimx64.efi` | RedHat (on `%s`), with `\EFI\redhat\grubx64.efi` fallback |
| `\EFI\fedora\shimx64.efi` | Fedora (on `%s`), with `\EFI\fedora\grubx64.efi` fallback |
| `\EFI\centos\shimx64.efi` | CentOS (on `%s`), with `\EFI\centos\grubx64.efi` fallback |
| `\EFI\opensuse\shimx64.efi` | OpenSuse (on `%s`), with `\EFI\opensuse\grubx64.efi` fallback |
| `\EFI\debian\shimx64.efi` | Debian (on `%s`), with `\EFI\debian\grubx64.efi` fallback |
| `\EFI\qubes\shimx64.efi` | Qubes OS (on `%s`), with `\EFI\qubes\grubx64.efi` fallback |
| `\EFI\DTS\grubx64.efi` | Dasharo Tools Suite (on `%s`) |
| `\EFI\BOOT\BOOTX64.EFI` | Standard removable-media fallback (`EFI_REMOVABLE_MEDIA_FILE_NAME_X64`) |

Any UEFI application on an ESP can also appear through standard boot
variables or be launched manually from the UEFI Shell; the table is the
preinstalled scan list, not a restriction on all ESP content. The Shell
itself is part of the firmware volume and is reached by the `F3` shortcut or
registered `UEFI Shell` option in the current boot menu, not from an ESP.

## Boot flow using an ESP

```mermaid
flowchart TD
  BDS["BDS after console: enumerate SimpleFileSystem"] --> PART{"PartitionInfo.System == 1?"}
  PART -->|"No"| SKIP["Skip handle"]
  PART -->|"Yes"| FAT["FatDxe mounts ESP"]
  FAT --> PATHS["Probe loader paths\n\\EFI\\... and BOOTX64.EFI fallback"]
  PATHS --> OPT["Create boot option"]
  OPT --> MENU["BootManagerMenuApp\n10 s countdown / user choice"]
  MENU --> LOAD["BdsLib load image from ESP"]
  LOAD --> START["StartImage: shim/grub/bootmgfw"]
  START --> EBS["ExitBootServices"]
  EBS --> KERNEL["OS kernel/initramfs handoff"]
```

The `ExitBootServices` transition and Linux handoff remain runtime behavior:
the presence of a path in the firmware scan list does not prove that the file
exists, that its signature is accepted, or that the kernel starts.

## Verification and failure boundaries

Host checks should be read-only while a board image is in use:

```sh
lsblk -f                                # partitions, filesystems, mount points
lsblk -o NAME,PARTTYPE,FSTYPE,LABEL    # check ESP type GUID / vfat
sgdisk -i 1 /dev/nvme0n1                # inspect one GPT entry
sudo mkdir -p /mnt/esp && sudo mount -o ro /dev/nvme0n1p1 /mnt/esp
find /mnt/esp/EFI -maxdepth 3 -type f -print
```

Inside the UEFI Shell, use `map -r` to refresh mappings, then `fs0:`/`ls` to
inspect an ESP without modifying it. Record which filesystem handle and path
the BDS log reports.

| Observation | Check | Boundary |
| --- | --- | --- |
| No ESP option | Partition type GUID, `PartitionInfo.System`, FAT driver presence | A valid partition without the ESP GUID is intentionally skipped. |
| Option appears but load fails | File path, PE/COFF machine type, image signature, filesystem read | A file listing alone does not prove signature/authentication success. |
| USB device works but no OS loader | Removable-media skip rule, file presence, USB enumeration log | The preinstalled scan skips generic removable media; use manual Shell/fallback path for diagnosis. |
| Loader runs but OS does not | Kernel/initrd location and boot arguments, EBS handoff log | ESP discovery is not an OS-boot result. |
| Variable changes do not persist | SMMSTORE/SMI logs, not ESP contents | Variables live in `SMMSTORE`; see [SMMSTORE](../smmstore/smmstore.md). |

No retained G4DEL hardware capture in this documentation set establishes a
complete ESP-to-OS boot on the current image.

## Related pages

- [GPT and MBR partition tables](../gpt_mbr/gpt_mbr.md) — on-disk headers, GUIDs, and
  validation.
- [Boot menu](../../g4del_boot_menu/boot_menu.md) — display, timeout, shortcuts, and filtering of
  firmware-volume applications.
- [UEFI Shell](../../g4del_boot_menu/shell.md) — `map -r`, filesystem navigation, and diagnostics.
- [USB diagnostics](../../g4del_boot_menu/usb.md) — enumeration and the pool-ownership fix.
- [Boot enablement](../../g4del_boot_menu/boot_enablement.md) — serial/SOL, graphics, and payload
  path.
- [Build guide](../../build.md) — building the payload and inspecting CBFS.
