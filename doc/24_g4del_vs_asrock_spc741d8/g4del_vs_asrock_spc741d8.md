# G4DEL versus ASRock SPC741D8

![Visual table of contents for G4DEL versus ASRock SPC741D8](g4del_boot_menu-g4del_vs_asrock_spc741d8.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The Gooxi G4DEL port was created alongside the earlier ASRock SPC741D8
bring-up in the same repository. They share the Intel Sapphire Rapids-SP SoC
family, AST2600 Super I/O, ASpeed graphics, FSP package, and many legacy
payload settings, but the board directories are not identical. This page
records the actual source differences between
`src/mainboard/gooxi/g4del` and `src/mainboard/asrock/spc741d8`, and which
parts are inherited, provisional, or unverified.

It is a source comparison only. Physical socket/DIMM population, PCIe
routing, GPIO wiring, and vendor-specific flash contents require their own
board evidence.

## Side-by-side board configuration

| Area | ASRock SPC741D8-2L2T/BCM | Gooxi G4DEL | Evidence / consequence |
| --- | --- | --- | --- |
| Mainboard directory | `src/mainboard/asrock/spc741d8` | `src/mainboard/gooxi/g4del` | Separate targets; G4DEL was added by `ea54e520f5`. |
| Board symbol / part | `BOARD_ASROCK_SPC741D8` / `SPC741D8-2L2T/BCM` | `BOARD_GOOXI_G4DEL` / `G4DEL` | `Kconfig.name`, `Kconfig`. |
| ROM / layout | 64 MiB, `board.fmd` | 64 MiB, `board.fmd` | Both `BOARD_ROMSIZE_KB_65536`; different region names and child set. |
| CPU socket selection | No explicit `CPU_INTEL_SOCKET_LGA4677` select | `select CPU_INTEL_SOCKET_LGA4677` | G4DEL Kconfig adds the LGA4677 socket selection. |
| Socket ceiling | `MAX_SOCKET=1` | `MAX_SOCKET=2` | Maximum configured sockets, not populated sockets. |
| DIMM ceiling | No `DIMM_MAX` override in board Kconfig; SPC741D8 code comments describe 8 channels × 1 DIMM | `DIMM_MAX=32` | G4DEL adds a 32-DIMM ceiling; actual population is not measured. |
| Serial console | `CONSOLE_SERIAL`, `UART_FOR_CONSOLE=1`, AST2400 SUART1 at `0x2f8` | Same selection and UART base | Both configure AST2600 Super I/O at `0x2e`. |
| IPMI KCS | `IPMI_KCS`, `IPMI_KCS_ROMSTAGE` | Same | Both declare BMC KCS at I²C address `0x20`, boot timeout 60 s. |
| OCP / EWL | Selects `IPMI_OCP`, `OCP_EWL`; `romstage.c` calls `mainboard_ewl_check()` and includes OCP EWL header | Not selected / not called | Removed from G4DEL configuration and source. |
| TPM | Selects `MEMORY_MAPPED_TPM`, `MAINBOARD_HAS_TPM2`; devicetree includes `drivers/pc80/tpm` | No TPM selects; no TPM device in devicetree | Current G4DEL does not describe a TPM in this tree. `EDK2_DISABLE_TPM=y` is also set in the EDK2 build. |
| Super I/O | Selects `SUPERIO_ASPEED_AST2400` and `SUPERIO_NUVOTON_NCT6791D` | Selects `SUPERIO_ASPEED_AST2400` only | G4DEL removes the Nuvoton NCT6791D selection. |
| GbE / IFD | No `MAINBOARD_USES_IFD_GBE_REGION` select | Selects `MAINBOARD_USES_IFD_GBE_REGION` | G4DEL board Kconfig explicitly marks the IFD GbE region; flash layout has an explicit `SI_GBE` child. |
| Graphics | Selects `DRIVERS_ASPEED_AST2050`; `platform_i2c_transfer()` stub | Same selection and stub | Both use linear-framebuffer/ASPEED path; G4DEL ramstage adds `[GX-GFX]`/`[GX-CONFIG]` diagnostics. |
| Boot splash region | No `BOOTSPLASH_REGION_LOGO_FILE` in board Kconfig | `BOOTSPLASH_REGION_LOGO_FILE="Documentation/coreboot_logo.bmp"` | G4DEL adds the generic coreboot logo input; see [boot splash](../21_boot_splash/boot_splash.md). |
| Version banner | No `version.h` usage in `bootblock.c` | `version.h` banner in bootblock | G4DEL logs `[COREBOOT] UEFI_COREBOOT_VERSION=...`. |
| Board serial checkpoints | `serial_checkpoint()` table in `ramstage.c` | Removed; `g4del_payload_diagnostics()` at `BS_PAYLOAD_LOAD` instead | G4DEL logs config/FMAP/ASPEED data before payload load. |
| SMBIOS DIMM locator | Custom `smbios_fill_dimm_locator()` producing `CPU1_DIMM_A1` / `NODE 0` style strings | Not present | G4DEL leaves SMBIOS locator strings to generic handling; no equivalent custom locator. |
| IIO table | `soc_config_iio(mupd, iio_pci_port, iio_bifur)` plus `mainboard_config_iio()` CXL mode on socket 0 | `soc_config_iio(mupd, ac_iio_pci_port, ac_iio_bifur)` using `include/sprsp_ac_iio.h` | G4DEL uses a separate Archer City two-socket port/bifurcation table and does not apply SPC741D8's CXL setup; source calls it provisional. |

All rows are from the two board directories at the firmware cutoff
`aa5a13cfeb` as carried in the current tree. See the exact files under
[`src/mainboard/gooxi/g4del/`](../../src/mainboard/gooxi/g4del/) and
[`src/mainboard/asrock/spc741d8/`](../../src/mainboard/asrock/spc741d8/).

## Flash layout differences

Both boards use a 64 MiB SPI image with `SI_ALL` at `0x0..0x3000000` and
`SI_BIOS` at `0x3000000..0x4000000`. The child regions differ:

| Region / line | SPC741D8 `board.fmd` | G4DEL `board.fmd` |
| --- | --- | --- |
| `SI_DESC` | `SI_DESC@0x0 0x1000` | `SI_DESC@0x0 0x1000` |
| GbE | No explicit `SI_GBE` child | `SI_GBE@0x1000 0x2000` |
| ME | `SI_ME@0x3000 0x2fed000` | `SI_ME@0x3000 0x2fed000` |
| Device expansion / `SI_PT` | `SI_PT@0x2ff0000 0x10000` | `SI_DEVICEEXT@0x2ff0000 0x10000` |
| BIOS children | Commented `#RW_MRC_CACHE`, `SMMSTORE(PRESERVE) 256K`, `BOOTSPLASH(CBFS) 1M`, `FMAP 0x800`, `COREBOOT(CBFS)` | No MRC-cache line; same SMMSTORE, BOOTSPLASH, FMAP, and COREBOOT lines |

The G4DEL build config currently uses the tracked ASRock SPC741D8
descriptor/ME/GbE binary inputs (`deps/blobs/mainboard/asrock/spc741d8/`) and
does not enable `HAVE_DEVICEEXP1`/`HAVE_DEVICE_EXP1_BIN`. That is a build-input
choice inherited from the earlier tree; it is not proof that those blobs match
a specific Gooxi factory image. `CONFIG_DO_NOT_TOUCH_DESCRIPTOR_REGION=y`
preserves the supplied descriptor during image assembly. The exact resolved
offsets are on [board.fmd and flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md).

## What is shared versus board-specific

### Shared code and configuration choices

- Both targets select `SOC_INTEL_SAPPHIRERAPIDS_SP`, `PLATFORM_USES_FSP2_X86_32`,
  `HAVE_INTEL_FSP_REPO`, `HAVE_ACPI_TABLES`, `HAVE_X86_64_SUPPORT`,
  `PAGE_TABLES_IN_CBFS`, `SOC_INTEL_COMMON_BLOCK_SPI`, `CONSOLE_OVERRIDE_LOGLEVEL`,
  and EDK2 debug/Shell/serial support.
- Both use the AST2600 Super I/O path at `0x2e/0x2f`, SUART1 at `0x2f8`
  with IRQ 3, and the ASPEED AST2050 graphics driver in the linear-framebuffer
  flow. Both implement `platform_i2c_transfer()` as an unsupported stub.
- Both use the FSP package path
  `3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd` and the same FSP wrapper/SoC
  infrastructure. FSP details are on [FSP](../05_fsp/fsp.md).
- Both use the inherited `IPMI_KCS` BMC path (`drivers/ipmi` at `ca2.0`,
  I²C address `0x20`, 60-second timeout) and AST2400 SUART1 device node.

### G4DEL-specific source

- `include/sprsp_ac_iio.h` provides the two-socket Archer City IIO
  port/bifurcation table used only by G4DEL.
- `romstage.c` removes SPC741D8's OCP EWL include/check and CXL configuration,
  and keeps FSP-M serial debug on `CONFIG_TTYS0_BASE`.
- `ramstage.c` removes the serial checkpoint array and custom SMBIOS DIMM
  locator, retains the I2C stub, and adds the `GX-CONFIG` / `GX-FMAP` /
  `GX-GFX` payload diagnostics at `BS_PAYLOAD_LOAD`.
- `bootblock.c` adds the version/build-date banner but preserves the same LPC
  I/O decode setup and Super I/O port.
- `devicetree.cb` drops the `pc80/tpm` device node while keeping the
  Super I/O and IPMI KCS nodes.
- `Kconfig` drops the Nuvoton, TPM, OCP/EWL, and CXL-support selects and adds
  LGA4677, IFD GbE, two-socket, 32-DIMM, and logo-region settings.

## Unverified board-specific items

The following cannot be concluded from the diff and must be checked with
suitable hardware evidence:

- Whether populated sockets, DIMM channels, PCIe lanes, and bifurcation match
  the provisional Archer City table. The G4DEL source comment explicitly
  says the table still requires hardware validation.
- Whether G4DEL hardware actually has no TPM, no NCT6791D, and no OCP/EWL
  devices, or whether those functions are merely absent from the current
  configuration. Absence in source is not a hardware inventory.
- Whether the ASRock SPC741D8 descriptor, ME, and GbE blobs are compatible
  with a particular Gooxi factory image or flash chip. Verify with a
  full-chip readback and compare layout/regions; do not assume identity from
  the shared binary path.
- Whether the G4DEL vendor GPIO table (removed with `gpio.h`) is needed for
  board-specific resets, power sequencing, or flash write protection.
- Whether serial/SOL, GOP/display, SMMSTORE persistence, boot menu, USB
  enumeration, and an OS boot work end-to-end on G4DEL hardware.

## Verification commands

```sh
# Compare the two source trees read-only.
diff -ru src/mainboard/asrock/spc741d8 src/mainboard/gooxi/g4del

# Inspect the effective board configuration.
grep -E 'CONFIG_(BOARD_|MAINBOARD_|MAX_SOCKET|DIMM_MAX|UART_|TTYS0|BOOTSPLASH|SMMSTORE|FSP_|LINEAR_FRAMEBUFFER|GENERIC_LINEAR|DRIVERS_ASPEED)' .config

# Show the two flash-map definitions.
diff -u src/mainboard/asrock/spc741d8/board.fmd src/mainboard/gooxi/g4del/board.fmd

# Compare source revision history for both board directories.
git log --oneline -- src/mainboard/asrock/spc741d8 src/mainboard/gooxi/g4del
```

## Related pages

- [menuconfig and G4DEL parameters](../06_menuconfig/menuconfig.md) — shared and G4DEL Kconfig
  options.
- [board.fmd and flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md) — resolved
  region offsets and build inputs.
- [FSP](../05_fsp/fsp.md) — shared FSP package and G4DEL UPD path.
- [Boot enablement](../g4del_boot_menu/boot_enablement.md) — serial/SOL, graphics, and payload
  behavior.
- [Complete commit audit](../g4del_boot_menu/commit_audit.md) — history that added G4DEL and
  inherited SPC741D8 pieces.
- [Evidence and images](../g4del_boot_menu/evidence_and_images.md) — provenance and generated
  diagrams.
