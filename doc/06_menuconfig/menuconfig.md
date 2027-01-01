# Menuconfig and G4DEL Parameter Changes

![Visual table of contents for menuconfig and G4DEL parameter changes](g4del_boot_menu-menuconfig.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This page explains how to find the Gooxi G4DEL settings in coreboot's
`menuconfig`, which options the board configuration changes, and which
settings were updated as the tree moved from the earlier ASRock/Dasharo
configuration to the current G4DEL target. It is a source/Kconfig reference;
values are from the checked-out files, not read back from a running board.

## Kconfig, defconfig, and `.config`

Coreboot builds its configuration with Kconfig. Three files matter:

| File | Role |
| --- | --- |
| `src/**/Kconfig` and `src/**/Kconfig.*` | Declare symbols, prompt text, dependencies, defaults, and `select` statements. |
| [`configs/config.gooxi_g4del`](../../configs/config.gooxi_g4del) | The tracked G4DEL defconfig, used as a baseline by the build. |
| [`.config`](../../.config) | The generated active configuration in this working tree; it is what `make` uses. |

The usual flow is `make menuconfig` to edit the active `.config`, or
`make defconfig KBUILD_DEFCONFIG=configs/config.gooxi_g4del` followed by
`make olddefconfig` to regenerate from the tracked baseline. `menuconfig` is
searchable with `/`; searching for a symbol such as `SMMSTORE_SIZE` is faster
than guessing its submenu when a menu is expanded by dependencies. See the
[coreboot Kconfig guide](https://doc.coreboot.org/getting_started/kconfig.html)
and the [build guide](../build.md).

## Where the G4DEL options live

Coreboot's Kconfig files define the top-level menu structure. The table below
lists the pages and submenus that contain the settings relevant to G4DEL. The
first column is the menu path shown by `menuconfig`; because some entries are
gated by `if`, `depends on`, or `menuconfig`, a configuration may hide a
submenu until its parent option is enabled.

| menuconfig path | Relevant options and prompts | G4DEL source |
| --- | --- | --- |
| `Mainboard` → `Mainboard vendor` / `Mainboard model` | Selects `Board model` = `Gooxi` / `G4DEL`; provides `BOARD_GOOXI_G4DEL`. | [`src/mainboard/gooxi/g4del/Kconfig.name`](../../src/mainboard/gooxi/g4del/Kconfig.name), [`Kconfig`](../../src/mainboard/gooxi/g4del/Kconfig) |
| `Mainboard` → `ROM chip size` | `BOARD_ROMSIZE_KB_65536` selects a 64 MiB ROM (`CONFIG_ROM_SIZE=0x04000000`). | [`src/mainboard/Kconfig`](../../src/mainboard/Kconfig), [`src/mainboard/gooxi/g4del/Kconfig`](../../src/mainboard/gooxi/g4del/Kconfig) |
| `Mainboard` → `fmap description file in fmd format` | `FMDFILE="src/mainboard/$(CONFIG_MAINBOARD_DIR)/board.fmd"`. With a custom FMD, the fallback `CBFS_SIZE` is not the layout source. | [`src/Kconfig`](../../src/Kconfig), [`board.fmd`](../../src/mainboard/gooxi/g4del/board.fmd) |
| `General setup` | `BOOTSPLASH_REGION_LOGO_FILE="Documentation/coreboot_logo.bmp"`, console/debug defaults, and other global options. | [`src/Kconfig`](../../src/Kconfig), [`src/console/Kconfig`](../../src/console/Kconfig) |
| `Chipset` → `Intel Firmware` | `HAVE_IFD_BIN`, `IFD_BIN_PATH`, `HAVE_ME_BIN`, `ME_BIN_PATH`, `HAVE_GBE_BIN`, `GBE_BIN_PATH`, `HAVE_DEVICE_EXP1_BIN`/`DEVICE_EXP1_BIN_PATH`, and `DO_NOT_TOUCH_DESCRIPTOR_REGION`. | [`src/southbridge/intel/common/firmware/Kconfig`](../../src/southbridge/intel/common/firmware/Kconfig) |
| `Chipset` → Intel SoC/SPI options | Selects the Intel Sapphire Rapids SoC support and SPI block for G4DEL. | [`src/mainboard/gooxi/g4del/Kconfig`](../../src/mainboard/gooxi/g4del/Kconfig), [`src/soc/intel/common/block/Kconfig`](../../src/soc/intel/common/block/Kconfig) |
| `Devices` → `Display` | `GENERIC_LINEAR_FRAMEBUFFER`, and the native `BOOTSPLASH` / `BOOTSPLASH_IMAGE` options. | [`src/device/Kconfig`](../../src/device/Kconfig) |
| `Generic Drivers` → `SMMSTORE` | `SMMSTORE`, `SMMSTORE_V2`, and `SMMSTORE_SIZE`; G4DEL sets `SMMSTORE=y`, `SMMSTORE_V2=y`, and `0x40000`. | [`src/drivers/smmstore/Kconfig`](../../src/drivers/smmstore/Kconfig) |
| `Generic Drivers` → `Include EFI variable store driver` | `DRIVERS_EFI_VARIABLE_STORE`; depends on `UDK_BASE`. | [`src/drivers/efi/Kconfig`](../../src/drivers/efi/Kconfig) |
| `Generic Drivers` → `Serial number in CBFS` | `DRIVERS_GENERIC_CBFS_SERIAL`; reads the serial number from a CBFS text file. | [`src/drivers/generic/cbfs-serial/Kconfig`](../../src/drivers/generic/cbfs-serial/Kconfig) |
| `Generic Drivers` → `PS/2 keyboard` | `DRIVERS_PS2_KEYBOARD`; enables PS/2 keyboard support. | [`src/drivers/pc80/pc/Kconfig`](../../src/drivers/pc80/pc/Kconfig) |
| `Payload` → `EDK2` | Selects the EDK2 payload, repository, revision, debug build, and payload features. | [`payloads/external/edk2/Kconfig`](../../payloads/external/edk2/Kconfig), [`Kconfig.dasharo`](../../payloads/external/edk2/Kconfig.dasharo) |
| `Payload` → `Dasharo` | Dasharo-specific payload options. | [`payloads/Kconfig`](../../payloads/Kconfig), [`src/vendorcode/dasharo/Kconfig`](../../src/vendorcode/dasharo/Kconfig) |

The spelling and visibility of prompts are defined by the linked Kconfig
files. In particular, `Generic Drivers` contains options sourced from
subdirectories, so pressing `/` and searching for an exact symbol is more
reliable than navigating by memory. The `Chipset` → `Intel Firmware` grouping
is where the IFD/ME/GbE preservation controls are defined in this tree; the
descriptor and region mechanics are described on the
[Flash Descriptor page](../01_uefi_concepts/flash_descriptor/flash_descriptor.md).

## Menuconfig Page Snapshots

The following PNGs are documentation snapshots of the relevant `make
menuconfig` pages. They summarize the current G4DEL Kconfig state and menu
paths; they are not screenshots from a running board and do not prove that an
image was built or flashed.

### Mainboard and ROM

![Menuconfig Mainboard and ROM page](menuconfig/mainboard_rom.png)

This page selects the Gooxi G4DEL board, the 64 MiB ROM size, and the board FMD
file. The source of these values is the linked mainboard Kconfig and
`configs/config.gooxi_g4del`.

### Intel Firmware

![Menuconfig Intel Firmware page](menuconfig/intel_firmware.png)

This page contains the IFD, ME, and GbE input paths and the descriptor-preserve
option. Search for `IFD_BIN_PATH`, `ME_BIN_PATH`, or `GBE_BIN_PATH` with `/` if
the submenu is hidden by dependencies.

### EDK2 Payload and SMMSTORE

![Menuconfig EDK2 Payload and SMMSTORE page](menuconfig/payload_storage.png)

This page summarizes the EDK2 payload selection, Dasharo integration, EDK2
repository/revision, SMMSTORE v2, and EFI variable-store driver settings.

## Current G4DEL values

The table records the active `.config` values relevant to the bring-up. A
value here is the configuration that the build reads; it is not proof that a
binary was built or booted from it.

| Symbol | Current value | Effect |
| --- | --- | --- |
| `CONFIG_BOARD_GOOXI_G4DEL` | `y` | Selects the Gooxi G4DEL mainboard. |
| `CONFIG_ROM_SIZE` / `CONFIG_BOARD_ROMSIZE_KB_65536` | `0x04000000` / `y` | Whole SPI image is 64 MiB. |
| `CONFIG_FMDFILE` | `"src/mainboard/$(CONFIG_MAINBOARD_DIR)/board.fmd"` | Custom flash layout. |
| `CONFIG_PAYLOAD_EDK2` | `y` | EDK II is the selected payload. |
| `CONFIG_EDK2_REPO_CUSTOM` | `y` | Use a custom EDK2 repository rather than the upstream default. |
| `CONFIG_EDK2_REPOSITORY` | `https://github.com/mahdi-sahebi/uefi_edk2.git` | EDK2 source repository. |
| `CONFIG_EDK2_TAG_OR_REV` | `origin/feature/boot-menu` | EDK2 branch selected by the current tree. |
| `CONFIG_EDK2_USE_EDK2_PLATFORMS` | `y` | Build with the external edk2-platforms tree. |
| `CONFIG_EDK2_PLATFORMS_REPOSITORY` | `https://github.com/tianocore/edk2-platforms` | Platforms repository. |
| `CONFIG_EDK2_PLATFORMS_TAG_OR_REV` | `9ef9bcef5090effeb569f61c8585795fdb41d41d` | Pinned platforms revision. |
| `CONFIG_EDK2_DEBUG` | `y` | Debug EDK2 build; serial diagnostics enabled. |
| `CONFIG_EDK2_CBMEM_LOGGING` | `y` | Send coreboot CBMEM logging to the payload. |
| `CONFIG_EDK2_DISABLE_TPM` | `y` | Disable TPM support in the EDK2 build. |
| `CONFIG_EDK2_CUSTOM_BUILD_PARAMS` | set | Additional EDK2 PCD/debug parameters for the build. |
| `CONFIG_DASHARO` | `y` | Enable Dasharo payload integration. |
| `CONFIG_DASHARO_FIRMWARE_UPDATE_MODE` | not set | Do not enable the Dasharo firmware-update-mode path in this tree. |
| `CONFIG_GENERIC_LINEAR_FRAMEBUFFER` | `y` | Expose a linear framebuffer for the payload. |
| `CONFIG_SMMSTORE` | `y` | Include the SMM-backed store. |
| `CONFIG_SMMSTORE_V2` | `y` | Use the raw block/key-value v2 store. |
| `CONFIG_SMMSTORE_SIZE` | `0x40000` | 256 KiB preserved SMMSTORE region. |
| `CONFIG_DRIVERS_EFI_VARIABLE_STORE` | `y` | Include the EDK2-facing EFI variable-store driver. |
| `CONFIG_DRIVERS_GENERIC_CBFS_SERIAL` | `y` | Serial number can be supplied from CBFS. |
| `CONFIG_DRIVERS_PS2_KEYBOARD` | `y` | Include PS/2 keyboard support. |
| `CONFIG_HAVE_IFD_BIN` / `CONFIG_IFD_BIN_PATH` | `y` / `deps/blobs/mainboard/asrock/spc741d8/descriptor.bin` | Descriptor input path. |
| `CONFIG_HAVE_ME_BIN` / `CONFIG_ME_BIN_PATH` | `y` / `deps/blobs/mainboard/asrock/spc741d8/me.bin` | ME input path. |
| `CONFIG_HAVE_GBE_BIN` / `CONFIG_GBE_BIN_PATH` | `y` / `deps/blobs/mainboard/asrock/spc741d8/gbe.bin` | GbE input path. |
| `CONFIG_HAVE_DEVICE_EXP1_BIN` | not set | Device Exp1 region has no blob input. |
| `CONFIG_DO_NOT_TOUCH_DESCRIPTOR_REGION` | `y` | Preserve the descriptor during image assembly. |
| `CONFIG_BOOTSPLASH` / `CONFIG_BOOTSPLASH_IMAGE` | not set / not set | Native coreboot splash is not enabled. |
| `CONFIG_BOOTSPLASH_REGION_LOGO_FILE` | `Documentation/coreboot_logo.bmp` | Logo input packaged into the `BOOTSPLASH` region. |
| `CONFIG_CONSOLE_SPI_FLASH` | `y` | Enable SPI-flash console support. |
| `CONFIG_CONSOLE_SPI_FLASH_BUFFER_SIZE` | `0x20000` | SPI-flash console buffer size. |
| `CONFIG_UART_FOR_CONSOLE` | `1` | Serial console routes through the selected UART. |
| `CONFIG_TTYS0_BAUD` | `115200` | Primary console baud rate. |
| `CONFIG_MAINBOARD_SERIAL_NUMBER` | `"Unknown"` | Serial-number string when not overridden from CBFS. |

The exact repository/URL fields are also visible in the
[build guide](../build.md). For the layout consequences of the flash symbols,
use [board.fmd and flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md).

## What changed from `dasharo` to the current G4DEL tree

The repository's change hierarchy starts at the merge base
`f1306aef2b17fd2d2e9fec0024b0b4812309767a`. The G4DEL board and its flash
layout were added in `ea54e520f5`; later commits adjusted the payload revision,
physical configuration, and board behavior. The most useful settings history
for a reviewer is:

| Commit | Change relevant to configuration |
| --- | --- |
| `ea54e520f5` | Registers the G4DEL board target and the initial 64 MiB flash layout. |
| `22b99b6b20` | Configures the DXE serial payload for G4DEL. |
| `573c1dedfd` | Selects the EDK2 USB board configuration. |
| `b0ddc85f45`, `f37d2e1022`, `0fcf74a34d` | Move the EDK2 payload selection across integration branches. |
| `aedceea14f` | Pins the merged EDK2 integration revision. |
| `0785975a61`, `2dfd7da899` | Select the renamed/fixed EDK2 USB diagnostics revision. |
| `716e6a9561` | Selects the G4DEL EDK2 payload branch. |
| `45a926bece` | Builds the G4DEL image from tracked ASRock firmware regions. |
| `e64f75b92a` | Matches the backup USB-origin tree. |
| `acf87303ec` | Restores the buildable G4DEL firmware configuration. |
| `672c88d7a1` | Adds the G4DEL firmware version banner. |
| `a563369428` | Adds G4DEL OS startup diagnostics. |
| `d152dd9bbf` | Points the EDK2 payload at the `feature/boot-menu` revision. |

This table is a navigation aid, not a replacement for the full history. The
complete commit list and categorized change titles are in the
[commit audit](../g4del_boot_menu/commit_audit.md) and its
[change-title summary](../g4del_boot_menu/commit_audit.md#change-title-summary). The source
diffs for the G4DEL board are in
[`src/mainboard/gooxi/g4del/`](../../src/mainboard/gooxi/g4del/) and
[`configs/config.gooxi_g4del`](../../configs/config.gooxi_g4del).

In the Kconfig layer, the G4DEL mainboard selects the Sapphire Rapids SoC,
FSP, console, network/IPMI, AST2400/AST2050 graphics/super-I/O, ACPI, and
EDK2 features listed in
[`src/mainboard/gooxi/g4del/Kconfig`](../../src/mainboard/gooxi/g4del/Kconfig).
The `payloads/external/edk2/Kconfig` changes in the current tree also add
board-specific defaults for debug build, boot-manager escape, serial support,
and the G4DEL custom build parameters. When reviewing a configuration change,
compare the defconfig, the board `Kconfig` selects, and the active `.config`
together; a value visible in `.config` may be a default from a condition
rather than an explicit board setting.

## Changing a parameter safely

1. Change the board `Kconfig`/defconfig if the setting is part of permanent
   G4DEL support; use `menuconfig` only for an experiment.
2. Run `make olddefconfig` after editing Kconfig-related files.
3. Rebuild the image and inspect the resulting FMAP and CBFS layout using
   [board.fmd verification](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md) rather than
   assuming a configuration change altered the binary.
4. Update this page and the [configuration table](../g4del_boot_menu/README.md) if a tracked
   default changes.
5. For flash/ME/splash changes, apply the corresponding evidence boundary:
   configuration or packaging is not hardware validation. See
   [Flash Descriptor](../01_uefi_concepts/flash_descriptor/flash_descriptor.md), [ME/CSE](../01_uefi_concepts/me_cse/me_cse.md), and
   [boot splash](../21_boot_splash/boot_splash.md).

## Related pages

- [UEFI concepts](../01_uefi_concepts/uefi_concepts.md)
- [CBMEM](../01_uefi_concepts/cbmem.md)
- [Flash Descriptor](../01_uefi_concepts/flash_descriptor/flash_descriptor.md)
- [board.fmd and flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md)
- [SMMSTORE](../01_uefi_concepts/smmstore/smmstore.md)
- [Boot splash](../21_boot_splash/boot_splash.md)
- [Build and inspection guide](../build.md)
