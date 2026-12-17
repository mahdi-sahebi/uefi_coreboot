# Gooxi G4DEL boot-menu and firmware bring-up

This directory is the current reference for the Gooxi G4DEL coreboot/EDK2
port. It covers the complete coreboot commit range through the `feature/boot-menu`
payload integration and separates source/build evidence from physical-board
results. A build or source inspection is not proof of a successful boot, a
visible menu, a working keyboard, or a booted operating system.

## Revision scope

- Coreboot repository: `/home/uefi/workspace/uefi_coreboot`.
- Merge base of `dasharo` and `HEAD`:
  `f1306aef2b17fd2d2e9fec0024b0b4812309767a`.
- First commit in `dasharo..HEAD`:
  `7c16974602ba86b18ba4bf767b2b37b64b5d95bf`.
- Documentation cutoff: `aa5a13cfebf51b124cb66c553e3ffbc0c3429bef`.
- Range size: **127 commits**, including **9 merge commits**.
  - `1` commit at the start (`7c16974602`),
  - `105` commits in `7c16974602..8abea92b96`,
  - `21` commits in `8abea92b96..HEAD`.
- The earlier [G4DEL notes](../g4del/README.md) preserve dated investigation
  reports and a 105-commit history snapshot through
  `8abea92b9663bffe84bd962344d9acf13f92a146`. Some later dated reports and the
  problem ledger include evidence discovered after that snapshot, but those
  files do not provide a complete 127-commit index or document the new
  boot-menu integration.
- Paired EDK2 checkout:
  `payloads/external/edk2/workspace/mahdi-sahebi`, branch `feature/boot-menu`,
  current source `af8f0175a95783f64322ad3787ad45e3558b47e2` (30 commits after
  `609f681c4d`). This external repository is **not** part of the 127-commit
  coreboot count; its relevant changes are indexed separately in
  [commit_audit.md](commit_audit.md#paired-edk2-changes).

The coreboot defconfig currently points `CONFIG_EDK2_TAG_OR_REV` at
`origin/feature/boot-menu`, and `d152dd9bbf` changed that from
`origin/fix/os-startup`. Because this is a branch reference rather than an
immutable commit hash, a rebuild can select a newer EDK2 commit than the one
recorded here. Record the resolved EDK2 HEAD with every future build and
board capture.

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
  first-device highlighting, front-page fallback, device filtering, and
  shortcut key handlers described in
  [boot_enablement.md](boot_enablement.md#boot-menu-and-front-page).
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
They were recorded on 2026-12-17 +0400:

| Artifact | Size | Modification time | SHA-256 |
| --- | ---: | --- | --- |
| `build/UEFIPAYLOAD.fd` | 14,876,672 bytes | `2026-12-17 08:24:38 +0400` | `e4ddd7c3b781a92f31b0bbdc159deb926ced0c05e00cab66b49d7440786b561c` |
| `build/coreboot.rom` | 67,108,864 bytes (64 MiB) | `2026-12-17 08:24:48 +0400` | `8c25405984545415c1ad5f601f4b9fa4e4892c3af337ab5c290a89b4d0b71a8b` |

The ROM layout was also checked with the built `cbfstool`; see
[board_fmd_and_flash_layout.md](board_fmd_and_flash_layout.md). These hashes
must not be used as proof that the board is running this firmware.

## Evidence vocabulary

- **Reported:** an operator's description without a matching retained trace.
- **Observed:** visible in a named board log, screenshot, or video, with its
  date and known image identity.
- **Verified statically:** established by source inspection, a build, image
  inspection, or hash comparison; not a physical runtime result.
- **Inferred:** plausible explanation not isolated by a test.
- **Unresolved:** evidence is missing, contradictory, or insufficient.

## Documents

1. [Boot enablement, serial/SOL, graphics, and boot menu](boot_enablement.md)
2. [Problems, source fixes, and remaining verification](bugs_and_fixes.md)
3. [Board flash descriptor layout and preservation rules](board_fmd_and_flash_layout.md)
4. [Complete 127-commit audit and EDK2 appendix](commit_audit.md)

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
| `payloads/external/edk2/workspace/mahdi-sahebi/` | Paired EDK2 source (external checkout; read-only reference from coreboot history perspective). |

## Boundary for maintainers

Use the older `doc/g4del/` reports for dated capture details and source
lineage. Use this directory for the 127-commit inventory, current
boot-enablement configuration, boot-menu behavior, flash layout, and the list
of fixes that still require hardware verification. Do not rewrite dated
captures to match later source, and do not commit proprietary factory blobs
or full flash dumps.
