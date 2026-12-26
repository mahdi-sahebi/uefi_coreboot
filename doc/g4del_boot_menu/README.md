# Gooxi G4DEL boot-menu and firmware bring-up

![Visual table of contents for Gooxi G4DEL boot-menu and firmware bring-up](../images/cards/g4del_boot_menu-README.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This directory is the current reference for the Gooxi G4DEL coreboot/EDK2
port. It covers the complete coreboot commit range through the `feature/boot-menu`
payload integration and separates source/build evidence from physical-board
results. A build or source inspection is not proof of a successful boot, a
visible menu, a working keyboard, or a booted operating system.

## Revision scope

- Coreboot repository: `/home/uefi/workspace/uefi_coreboot`.
- Merge base of `dasharo` and `HEAD`:
  `f1306aef2b17fd2d2e9fec0024b0b4812309767a`.
- First firmware commit:
  `7c16974602ba86b18ba4bf767b2b37b64b5d95bf`.
- Firmware audit cutoff: `aa5a13cfebf51b124cb66c553e3ffbc0c3429bef`.
- Firmware range size: **127 commits**, including **9 merge commits**.
  - `1` commit at the start (`7c16974602`),
  - `105` commits in `7c16974602..8abea92b96`,
  - `21` commits in `8abea92b96..aa5a13cfeb`.
- Documentation-only commits after the firmware cutoff are excluded from the
  127-commit count. `67c29af5c1` is the first such commit; it created this
  directory. At the time of that commit, `dasharo..67c29af5c1` contained 128
  commits: 127 firmware commits plus that documentation commit. Later edits
  to this directory are likewise documentation-only.
- The earlier [G4DEL notes](../g4del/README.md) preserve dated investigation
  reports and a 105-commit history snapshot through
  `8abea92b9663bffe84bd962344d9acf13f92a146`. Some later dated reports and the
  problem ledger include evidence discovered after that snapshot, but those
  files do not provide a complete 127-commit index or document the new
  boot-menu integration.
- Paired EDK2 checkout:
  `payloads/external/edk2/workspace/mahdi-sahebi`, branch `feature/boot-menu`,
  current source `88fb535c9b771ddcd826fba5d788a4d14b1be707` (31 commits after
  `609f681c4d`). This external repository is **not** part of the 127-commit
  coreboot count; its relevant changes are indexed separately in
  [commit_audit.md](commit_audit.md#paired-edk2-changes).

The coreboot defconfig currently points `CONFIG_EDK2_TAG_OR_REV` at
`origin/feature/boot-menu`, and `d152dd9bbf` changed that from
`origin/fix/os-startup`. Because this is a branch reference rather than an
immutable commit hash, a rebuild can select a newer EDK2 commit than the one
recorded here. Record the resolved EDK2 HEAD with every future build and
board capture.

## Source ownership and links

Every technical concept page should identify where the behavior is implemented
and which firmware layer owns it. Use repository-local links for coreboot
sources, and use a pinned external GitHub link for EDK2 sources when the
optional nested EDK2 checkout is not present locally. The current paired EDK2
source revision is
[`88fb535c9b771ddcd826fba5d788a4d14b1be707`](https://github.com/mahdi-sahebi/uefi_edk2/commit/88fb535c9b771ddcd826fba5d788a4d14b1be707).

When a topic crosses the handoff, explain both sides explicitly:

| Topic | Coreboot responsibility | EDK2 responsibility |
| --- | --- | --- |
| FSP | Selects, configures, calls, and packages FSP binaries. | Consumes the resulting handoff; it does not call FSP in this flow. |
| Coreboot table/CBMEM | Writes the records and reserves shared data. | Parses the records and converts relevant data into HOBs/protocols. |
| Framebuffer/logo | Initializes or publishes display metadata and packages assets. | Consumes the framebuffer/GOP path for UEFI graphics. |
| SMMSTORE | Reserves and services the protected flash region. | Exposes UEFI variable persistence through the variable-store wrapper. |
| Payload/OS loader | Loads the payload and stops at `payload_run()`. | Runs SEC/PEI/DXE/BDS and starts the selected EFI OS loader. |

## Current status

### Verified statically or by local build

- Coreboot and the paired EDK2 payload build, including the latest local
  artifacts recorded below.
- Serial setup is configured for 115200 baud on `0x2f8`, with AST2600 SuperIO
  configuration at `0x2e/0x2f`, dual-UART EDK2 diagnostics, default serial
  redirection, and SOL strings enabled.
- The G4DEL target selects a generic linear framebuffer, exports framebuffer
  metadata to EDK2, packages a splash image, and has a flash map that reserves
  SMMSTORE, BOOTSPLASH, FMAP, and COREBOOT regions.
- The paired EDK2 `feature/boot-menu` tree contains the timed boot-device list,
  first-device highlighting, device filtering, and shortcut key handlers in
  [boot_menu.md](boot_menu.md). The front page is still built but launch/F11
  was removed by `88fb535c9b`; see [boot_enablement.md](boot_enablement.md).
- The VT-d missing-device assertions are removed in coreboot `5e52d84265`; the
  low-memory HOB `TESTED` correction is present in EDK2 `3164a9ddbb`; the
  readable OS image path/options and final EBS checkpoints are in EDK2.
- The default G4DEL USB diagnostic inventory overlay is disabled by
  `aa5a13cfeb`; linear-graphics enablement is retained.

### Not verified on hardware or QEMU

- Reset-to-OS serial/SOL continuity and the actual UART route on this board.
- Framebuffer/GOP initialization, splash rendering, framebuffer save/restore
  across ExitBootServices, and visible VGA output.
- Boot-menu rendering, keyboard/console input, hotkeys, timeout expiry,
  first-device selection, Shell launch, and USB device enumeration.
- Runtime VT-d/DMAR table contents, post-fix low-memory EFI memory map,
  ACPICA namespace results, and any operating-system boot.
- The contents of the currently flashed SPI chip; a build hash is not a
  readback hash.

### Still unresolved

- The reported preboot power/descriptor-permission failure and the effect of
  controlled descriptor variants.
- ACPICA unresolved namespace references observed under Fedora.
- Whether the external EDK2 low-memory fix and other diagnostics resolve the
  Kali kernel trampoline failure on hardware; the exact flashed image must be
  identified first.
- Capture/image provenance for older logs and the lack of a matching Windows
  capture in the evidence set.

## Local build snapshot

These are local build artifacts, not a claim about the server's flash chip.
They were recorded on 2026-12-26 +0400 after the EDK2 tree reached
`88fb535c9b771ddcd826fba5d788a4d14b1be707`:

| Artifact | Size | Modification time | SHA-256 |
| --- | ---: | --- | --- |
| `build/UEFIPAYLOAD.fd` | 14,876,672 bytes | `2026-12-26 04:59:35 +0400` | `a9c5ffe8137a34d62734488e7d96b34ece564ccb090dda41d5dcb4b16b58362b` |
| `build/coreboot.rom` | 67,108,864 bytes (64 MiB) | `2026-12-26 04:59:41 +0400` | `687e6f87b666f5e5e94af8d84982cd29f2c6003d145191269e9531be4367d477` |
| `build/Fsp_T.fd` | 32,768 bytes | `2026-12-26 04:58:32 +0400` | `65ea3ea31750d3840d6534024cce2e0cabb83ae48f724e9ded2adac5f381bd84` |
| `build/Fsp_M.fd` | 3,375,104 bytes | `2026-12-26 04:58:32 +0400` | `0853e533c8e055dd4582261c446ffe90ba6d31cb54d22635065d4b0212f58bc6` |
| `build/Fsp_S.fd` | 393,216 bytes | `2026-12-26 04:58:32 +0400` | `2f31b08e7cebaedb0fae6ca569ef0b51b53e3c583ab01f7e21c7edf1e63881cd` |

The ROM layout was also checked with the built `cbfstool`; see
[board_fmd_and_flash_layout.md](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md) and the
[boot-splash evidence](../21_boot_splash/boot_splash.md). These hashes must not be used as
proof that the board is running this firmware.

## Coverage map

| Area | What is covered here | What remains unproven |
| --- | --- | --- |
| Board identity and inherited support | Target, socket/DIMM/IIO maxima, ASPEED VGA match, and the distinction between configured and populated hardware. | Actual board revision, socket population, DIMM map, PCIe topology, and vendor-specific GPIOs. |
| Boot chain | Reset/early stages, FSP-M/S handoff, coreboot tables, payload load, SEC/PEI/DXE/BDS, and OS handoff. | End-to-end runtime continuity on this board. |
| Serial and SOL | AST2600 Super I/O setup, COM1/COM2 decode, SUART1 at `0x2f8`, 115200 8N1, and dual-UART EDK2 diagnostics. | Physical UART route and SOL continuity from reset to OS. |
| Flash and preservation | 64 MiB IFD/FMAP map, ME/GbE/Device Exp1 preservation, SMMSTORE, BOOTSPLASH, and factory inspection tooling. | Contents of the currently flashed SPI and behavior of every preserved blob. |
| Graphics | Linear framebuffer selection, coreboot table export, splash packaging, and the historical EDID fallback. | GOP modes, logo visibility, and save/restore across ExitBootServices. |
| Boot menu and Shell | Timed boot list, first-device highlight, filtering, shortcuts, power actions, F3 Shell path, and the inactive historical front page. | Rendering, keyboard input, timeout expiry, and selection behavior. |
| USB and OS startup | xHCI/USB inventory checkpoints, the pool-ownership fix, and the Kali/Ubuntu capture boundaries. | USB enumeration on the current image and a repeatable OS boot. |
| Diagnostics and tooling | Source checkpoints, SPI tracing, image inspectors, power-isolation ROM generator, and evidence labels. | That a diagnostic ROM changes the reported preboot behavior. |

## Feature inventory

| Feature | Current implementation | Evidence status |
| --- | --- | --- |
| EDK2 timed boot-device list | `BootManagerMenuApp` filters entries, highlights the first device, counts down, and handles selection/Shell/power shortcuts. | Static source and build; no hardware menu capture for this revision. |
| Dasharo front page | `FrontPage` provides Boot Menu, UEFI Settings, UEFI Shell, and Continue. | Static source; rendering/input not verified. |
| Serial/SOL diagnostics | Coreboot and EDK2 checkpoints use the configured `0x2f8` path; dual-UART and serial redirection are enabled. | Build/source verified; physical continuity unverified. |
| Linear framebuffer and splash | Generic linear framebuffer, coreboot table geometry, CBFS `logo.bmp`, and EDK2 graphical path. | Packaged/configured; display output unverified. |
| SMMSTORE variables | 256 KiB preserve region with SMMSTORE v2. | Layout/source verified; runtime persistence unverified. |
| USB inventory diagnostics | BSP-only overlay is disabled by default after `aa5a13cfeb`; the source retains connect/settle and pool-ownership fixes. | Source/build verified; no new hardware capture. |
| Factory and power-isolation tooling | Read-only image inspectors, region comparison, and byte-controlled ROM variant generation. | Tooling and pinned hashes verified; board effect unverified. |

## Documents

The short source-level stage pages are collected in the [coreboot stage map](../03_coreboot_initialization/coreboot/README.md). Use it when a log needs to be classified as coreboot-before-handoff or EDK2-after-handoff.

Firmware concept sections in dependency order (inspection tools and coreboot
prerequisites first, so FSP and early initialization are explained before
UEFI concepts use them):

1. [BIOS inspection and tools (primary)](../04_bios_inspection/bios_inspection.md)
2. [Coreboot initialization: CPU reset, RAM, and payload](../03_coreboot_initialization/coreboot_initialization.md)
3. [FSP-T, FSP-M, and FSP-S](../05_fsp/fsp.md)
4. [UEFI concepts](../01_uefi_concepts/uefi_concepts.md)
5. [PI platform initialization: SEC, PEI, DXE, and BDS](../01_uefi_concepts/pi/platform_initialization/pi_platform_initialization.md)
6. [menuconfig and updated Dasharo→G4DEL parameters](../06_menuconfig/menuconfig.md)
7. [CBMEM](../01_uefi_concepts/cbmem.md)
8. [HOB structures](../01_uefi_concepts/hob/hob.md)
9. [PI firmware volume](../01_uefi_concepts/pi/firmware_volume/pi_firmware_volume.md)
10. [SEC core](../10_sec_core/sec_core.md)
11. [PEI core](../11_pei_core/pei_core.md)
12. [DXE core](../12_dxe_core/dxe_core.md)
13. [EDK2 packages](../13_edk2_packages/edk2_packages.md)
14. [ACPI](../01_uefi_concepts/acpi/acpi.md)
15. [PCH](../01_uefi_concepts/pch/pch.md)
16. [PCH, ACPI, HOB, and ASPEED communication](../01_uefi_concepts/pch_acpi_hob_aspeed/pch_acpi_hob_aspeed.md)
17. [Flash Descriptor](../01_uefi_concepts/flash_descriptor/flash_descriptor.md)
18. [board.fmd and flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md)
19. [ME/CSE](../01_uefi_concepts/me_cse/me_cse.md)
20. [SMMSTORE](../01_uefi_concepts/smmstore/smmstore.md)
21. [Boot splash](../21_boot_splash/boot_splash.md)
22. [GPT, MBR, and partition tables](../01_uefi_concepts/gpt_mbr/gpt_mbr.md)
23. [EFI System Partition and boot discovery](../01_uefi_concepts/esp/esp.md)
24. [G4DEL compared with ASRock SPC741D8](../24_g4del_vs_asrock_spc741d8/g4del_vs_asrock_spc741d8.md)

Contributor workflow pages:

1. [Development conventions](development_conventions.md)
2. [Git workshop](git_workshop.md)
3. [Building from Dasharo repositories](../02_dasharo_project/dasharo_build_guide.md)

Current guide pages:

1. [Boot enablement, serial/SOL, graphics, and boot menu](boot_enablement.md)
2. [Boot menu and key handling](boot_menu.md)
3. [UEFI Shell](shell.md)
4. [PCI and PCIe](pci.md)
5. [USB stack and diagnostics](usb.md)
6. [Problems, source fixes, and remaining verification](bugs_and_fixes.md)
7. [Board flash descriptor layout and preservation rules](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md)
8. [Complete 127-commit audit, change-title summary, and EDK2 appendix](commit_audit.md)
9. [How to build and inspect the firmware](../build.md)
10. [Entities, glossary, and keyword map](glossary.md)
11. [Diagrams, images, and capture evidence](evidence_and_images.md)
12. [EDK2 G4DEL bring-up and debugging guide](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/doc/g4del_porting_and_debugging.md)

Related historical material:

- [G4DEL overview and dated captures](../g4del/README.md)
- [Boot flow and memory map](../g4del/boot_flow_memory_map.md)
- [Old 105-commit engineering timeline](../g4del/project_history.md)
- [Problem and evidence ledger](../g4del/problem_ledger.md)
- [Factory image inventory](../g4del/factory_image_inventory.md)
- [Serial/VGA capture register](../g4del_serial_vga_capture_register.md)
- [Current OS startup notes](../g4del_os_startup.md)
- [Kali trace and next-capture checklist](../g4del_kali_boot_trace.md)

## Source map

| Path | Role |
| --- | --- |
| `src/mainboard/gooxi/g4del/Kconfig` | Board selections, 64 MiB ROM, two-socket/32-DIMM maxima, console UART index, logo input. |
| `src/mainboard/gooxi/g4del/board.fmd` | 64 MiB flash layout. |
| `src/mainboard/gooxi/g4del/bootblock.c` | LPC decode for COM1/COM2, AST2600 SuperIO at `0x2e`, SOL SUART setup, version banner. |
| `src/mainboard/gooxi/g4del/romstage.c` | FSP-M UART diagnostics at `CONFIG_TTYS0_BASE`, provisional dual-socket Archer City IIO table. |
| `src/mainboard/gooxi/g4del/console.c` | Coreboot console log-level override (`BIOS_ERR`). |
| `src/mainboard/gooxi/g4del/ramstage.c` | `[GX-CONFIG]`, `[GX-FMAP]`, `[GX-GFX]` diagnostics before payload load. |
| `configs/config.gooxi_g4del` | G4DEL defconfig, EDK2 repository/branch, serial/graphics/flash inputs. |
| `payloads/external/edk2/Makefile` | Payload build flags: SOL UART base, dual-UART debug, serial redirection, linear graphics, boot timeout, Shell. |
| `payloads/external/edk2/Kconfig.dasharo` | `EDK2_HAVE_2ND_UART`, `EDK2_DUAL_SERIAL_DEBUG`, redirection, SOL strings, graphical capsule progress. |
| `src/soc/intel/xeon_sp/uncore_acpi.c` | Missing-domain-safe VT-d DMAR/ATSR/RHSA generation. |
| `src/soc/intel/xeon_sp/acpi.c` | `ACPI DOMAIN MAP` diagnostic output. |
| `src/drivers/spi/spi_flash.c` | Diagnostic SPI read/write/erase operation tracing. |
| `util/g4del_power_isolation.py` | Host-side power-isolation diagnostic ROM generator; pinned reference hashes. |
| `util/g4del_stock.py`, `util/g4del_bios_inventory.py` | Factory-image layout inspection and metadata-only BIOS inventory extraction. |
| `doc/inspection/inspect_server_bin.py` | Read-only server image IFD/FMAP/region inspector. |
| `Documentation/coreboot_logo.bmp` | Configured G4DEL CBFS `logo.bmp` source; generic coreboot artwork. |
| `payloads/external/edk2/workspace/mahdi-sahebi/` | Paired EDK2 source (external checkout; read-only reference from coreboot history perspective). |

## Boundary for maintainers

Use the older `doc/g4del/` reports for dated capture details and source
lineage. Use this directory for the 127-commit inventory, current
boot-enablement configuration, boot-menu behavior, flash layout, and the list
of fixes that still require hardware verification. Do not rewrite dated
captures to match later source, and do not commit proprietary factory blobs
or full flash dumps.

## Change log

| Date | Change | Links |
| --- | --- | --- |
| 2026-12-26 | Added FSP, GPT/MBR, ESP, and G4DEL-vs-SPC741D8 pages; refreshed EDK2 to `88fb535c9b` and local build hashes; documented building from Dasharo repositories on Ubuntu 22.04; added rendered coreboot/EDK2 flowcharts. | [FSP](../05_fsp/fsp.md), [GPT/MBR](../01_uefi_concepts/gpt_mbr/gpt_mbr.md), [ESP](../01_uefi_concepts/esp/esp.md), [comparison](../24_g4del_vs_asrock_spc741d8/g4del_vs_asrock_spc741d8.md), [Dasharo build](../02_dasharo_project/dasharo_build_guide.md) |
| 2026-12-22 | Expanded the concept index to all seventeen pages in dependency order with BIOS inspection first, added boot menu/Shell/PCI/USB and contributor workflow pages to the guide list, and replaced dead contributing links. | [Documents](#documents), [Development conventions](development_conventions.md) |
| 2026-12-20 | Added FMAP binary/C-structure details and Intel Flash Descriptor byte-layout, map-register, master, strap, and VSCC C-structure details. | [Flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md), [Flash Descriptor](../01_uefi_concepts/flash_descriptor/flash_descriptor.md) |
| 2026-12-20 | Added decoded IFD partition count/size metadata and documented `ifdtool` and optional `binwalk` usage, offsets, and evidence boundaries. | [Flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md#factory-inspection-tools), [Flash Descriptor](../01_uefi_concepts/flash_descriptor/flash_descriptor.md#partition-count-and-size-metadata) |
| 2026-12-20 | Documented how `ifdtool` scans the raw image buffer, decodes `FLMAP` section pointers/counts, and derives region count and sizes. | [Flash Descriptor](../01_uefi_concepts/flash_descriptor/flash_descriptor.md#raw-image-reads-used-by-ifdtool) |
| 2026-12-20 | Added a castable 4 KiB IFD raw overlay with decode helper and documented safe/useful `ifdtool` inspection flags and commands. | [Flash Descriptor](../01_uefi_concepts/flash_descriptor/flash_descriptor.md#ifdtool-inspection-options-and-commands), [Flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md#factory-inspection-tools) |
| 2026-12-19 | Added a categorized change-title summary for the coreboot and paired EDK2 ranges. | [Change titles](commit_audit.md#change-title-summary) |
| 2026-12-19 | Linked the host build/inspection guide and the EDK2 bring-up/debugging guide. | [How to build](../build.md), [EDK2 bring-up guide](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/doc/g4del_porting_and_debugging.md) |
| 2026-12-18 | Added PNG visual summary card and documentation-map links; expanded tables and cross-page navigation across the guide pages. | [Documentation map](../images/g4del-doc-map.png), [doc index](../README.md) |
| 2026-12-18 | `c6b6e7a198` expanded glossary/evidence coverage, P01-P16 status, commit-body rationale, power-isolation/tooling detail, and 127-firmware scope wording. | [Commit](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c6b6e7a198b4ea25259cf6f229338af5bd4867fc) |
| 2026-12-17 | `67c29af5c1` created this guide and the 127-commit firmware audit. | [Commit](https://github.com/mahdi-sahebi/uefi_coreboot/commit/67c29af5c11912dbc5246a033c871f5b60a55bd9) |

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](README.md) · [Glossary](glossary.md) · [Evidence and images](evidence_and_images.md) · [Commit audit](commit_audit.md)
