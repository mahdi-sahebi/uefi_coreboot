# Firmware engineering notes

This directory documents the Gooxi G4DEL coreboot/EDK2 bring-up, its
engineering history, observed failures, and remaining hardware verification.
The notes are written for firmware maintainers. They distinguish source and
build evidence from board observations; a successful build is never presented
as proof of a successful boot.

![G4DEL documentation map](images/g4del-doc-map.png)

*Documentation map (PNG). Use the linked tables and lists below for navigation; the image is an index aid, not board evidence.*

## Documentation map

| Group | Entry point | What it covers |
| --- | --- | --- |
| Current technical guide | [G4DEL boot-menu and firmware bring-up](g4del_boot_menu/README.md) | Serial/SOL, graphics, menu/front page, flash layout, fixes, 127-commit audit, evidence, glossary. |
| Coreboot source map | [Coreboot stages and handoff map](03_coreboot_initialization/coreboot/README.md) | Separate source-linked pages for every coreboot/EDK2 handoff stage and short hardware concepts. |
| Firmware concept sections | [UEFI concepts](01_uefi_concepts/uefi_concepts.md), [menuconfig](06_menuconfig/menuconfig.md), [CBMEM](01_uefi_concepts/cbmem.md), [Flash Descriptor](01_uefi_concepts/flash_descriptor/flash_descriptor.md), [board.fmd](01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md), [ME/CSE](01_uefi_concepts/me_cse/me_cse.md), [SMMSTORE](01_uefi_concepts/smmstore/smmstore.md), [Boot splash](21_boot_splash/boot_splash.md), [FSP](05_fsp/fsp.md), [GPT/MBR](01_uefi_concepts/gpt_mbr/gpt_mbr.md), [ESP](01_uefi_concepts/esp/esp.md), [G4DEL vs SPC741D8](24_g4del_vs_asrock_spc741d8/g4del_vs_asrock_spc741d8.md) | Ordered sources-first explanations of handoff, configuration, memory, flash, ME metadata, persistent variables, display, FSP, disk partitions, and board inheritance. |
| Build and inspection | [How to build and inspect the firmware](build.md), [Dasharo repository build guide](02_dasharo_project/dasharo_build_guide.md) | Host packages, configuration, factory inputs, ROM build/inspection, serial/SOL, HOB handoff, Dasharo checkout, and crossgcc. |
| Historical capture records | [Old G4DEL overview](g4del/README.md) | Dated captures, problem ledger, engineering history, OS/Kali traces, capture register. |
| Reference and conventions | [G4DEL glossary](g4del/glossary.md), [annotated references](g4del/references.md), [development conventions](development_conventions.md) | Terminology, upstream standards links, branch/commit conventions. |
| Tooling and inspection | [Server image inspection](inspection/server_bin_memory_layout.md), [factory image inventory](g4del/factory_image_inventory.md) | Read-only image layout checks, factory-region inventory, tooling boundaries. |
| Planning and reports | [Original bring-up plan](plan.md), [DXE investigation](dxe.md), [OS boot report](report.md) | Historical planning and investigation records; not current board acceptance. |
| Repository entry point | [Root README](../README.md) | Project overview, G4DEL documentation links, and documentation change log. |

## Revision scope

Revision counts, branch cutoffs, and paired EDK2 source identity are
maintained in the [current G4DEL guide](g4del_boot_menu/README.md#revision-scope).
For host setup, ROM assembly, serial/SOL, and HOB handoff, use
[How to build and inspect the firmware](build.md).

## Firmware concept sections

Read these sections in order: begin with the UEFI mental model, then learn
how coreboot prepares the handoff, followed by FSP, memory/table structures,
PI phases, platform services, flash/storage/display, and finally OS boot
structures.

1. [UEFI Concepts (start here)](01_uefi_concepts/uefi_concepts.md)
   - [CBMEM](01_uefi_concepts/cbmem.md) and [Coreboot table + CBMEM](01_uefi_concepts/coreboot-table-cbmem.md)
   - [HOB Structures](01_uefi_concepts/hob/hob.md)
   - [PI Firmware Volume](01_uefi_concepts/pi/firmware_volume/pi_firmware_volume.md)
   - [PI Platform Initialization](01_uefi_concepts/pi/platform_initialization/pi_platform_initialization.md)
   - [ACPI](01_uefi_concepts/acpi/acpi.md), [PCH](01_uefi_concepts/pch/pch.md), [PCH/ACPI/ME comparison](01_uefi_concepts/pch_acpi_me_comparison.md), [ASPEED AST2600 / G4DEL integration](01_uefi_concepts/aspeed/aspeed.md), and [PCH/ACPI/HOB/ASPEED Communication](01_uefi_concepts/pch_acpi_hob_aspeed/pch_acpi_hob_aspeed.md)
   - [Flash Descriptor](01_uefi_concepts/flash_descriptor/flash_descriptor.md) and [board.fmd](01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md)
   - [ME/CSE](01_uefi_concepts/me_cse/me_cse.md), [SMMSTORE](01_uefi_concepts/smmstore/smmstore.md), [GPT/MBR](01_uefi_concepts/gpt_mbr/gpt_mbr.md), and [EFI System Partition](01_uefi_concepts/esp/esp.md)
2. [Dasharo Project](02_dasharo_project/dasharo_project.md)
3. [Coreboot Initialization: CPU Reset, RAM, and Payload](03_coreboot_initialization/coreboot_initialization.md)
4. [BIOS Inspection and Tools](04_bios_inspection/bios_inspection.md)
5. [FSP-T, FSP-M, and FSP-S](05_fsp/fsp.md)
6. [Menuconfig and Updated Dasharo→G4DEL Parameters](06_menuconfig/menuconfig.md)
7. [SEC Core](10_sec_core/sec_core.md) and [SEC versus PEI entry path](10_sec_core/sec_pei_entry.md)
8. [PEI Core](11_pei_core/pei_core.md)
9. [DXE Core](12_dxe_core/dxe_core.md)
10. [EDK2 Packages](13_edk2_packages/edk2_packages.md)
11. [Boot Splash](21_boot_splash/boot_splash.md)
12. [G4DEL Compared with ASRock SPC741D8](24_g4del_vs_asrock_spc741d8/g4del_vs_asrock_spc741d8.md)

## Coreboot stage source map

Use the [coreboot stage map](03_coreboot_initialization/coreboot/README.md) for the short, source-level
responsibility and inspection notes for reset vector, bootblock, romstage/FSP-M,
ramstage/FSP-S, coreboot table/CBMEM, payload loading, HOB production, DXE,
BDS, and the OS-loader boundary.

## Start here: practical guides

1. [G4DEL boot-menu and firmware bring-up](g4del_boot_menu/README.md)
2. [Boot enablement: serial/SOL, graphics, USB, and boot path](g4del_boot_menu/boot_enablement.md)
3. [Boot menu and key handling](g4del_boot_menu/boot_menu.md)
4. [UEFI Shell](g4del_boot_menu/shell.md)
5. [PCI and PCIe](g4del_boot_menu/pci.md)
6. [USB](g4del_boot_menu/usb.md)
7. [Problems, source fixes, and remaining verification](g4del_boot_menu/bugs_and_fixes.md)
8. [How to build and inspect the firmware](build.md)
9. [Flash descriptor layout and preservation rules](01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md)
10. [Complete 127-commit audit, change-title summary, and EDK2 appendix](g4del_boot_menu/commit_audit.md)
11. [Entities, glossary, and keyword map](g4del_boot_menu/glossary.md)
12. [Diagrams, images, and capture evidence](g4del_boot_menu/evidence_and_images.md)

Contributor workflow pages:

1. [Development conventions](g4del_boot_menu/development_conventions.md)
2. [Git workshop](g4del_boot_menu/git_workshop.md)
3. [Building from Dasharo repositories](02_dasharo_project/dasharo_build_guide.md)

Historical/wiki material retained with its dated scope:

1. [Old G4DEL overview and dated captures](g4del/README.md)
2. [Architecture, memory map, and boot flow](g4del/boot_flow_memory_map.md)
3. [Old engineering timeline and 105-commit index](g4del/project_history.md)
4. [Problem and evidence ledger](g4del/problem_ledger.md)
5. [Glossary and keyword index](g4del/glossary.md)
6. [Annotated specifications, upstream docs, and community channels](g4del/references.md)
7. [Serial and VGA capture register with OS boot conclusion](g4del_serial_vga_capture_register.md)

## Existing technical reports

- [Factory image and BIOS inventory](g4del/factory_image_inventory.md)
- [Offline SPI/UEFI image inspection](inspection/server_bin_memory_layout.md)
- [DXE/menu/Shell investigation](dxe.md)
- [Preboot ROM comparison](g4del_preboot_failure_isolation.md)
- [OS startup findings and one-boot Linux parameters](g4del_os_startup.md)
- [Kali handoff trace and next capture checklist](g4del_kali_boot_trace.md)
- [Serial/VGA evidence register across reviewed capture sets](g4del_serial_vga_capture_register.md)
- [Historical bring-up plan](plan.md)
- [Development conventions](development_conventions.md)

Reports with dates in their titles or status headings preserve evidence from
that point in the investigation. For current truth, start with the
`g4del_boot_menu/` guide and commit audit; historical reports are not silently
rewritten to look like current board captures.

## Documentation change log

| Date | Change | Links |
| --- | --- | --- |
| 2026-12-26 | Added the `doc/03_coreboot_initialization/coreboot/` stage source map and generated navigation/flow PNGs; clarified that 127 commits belong to the coreboot audit and 31 commits belong to the external EDK2 range. | [Coreboot stages](03_coreboot_initialization/coreboot/README.md) |
| 2026-12-26 | Added FSP, GPT/MBR, ESP, G4DEL-vs-SPC741D8, and Dasharo-repository build pages with Ubuntu 22.04 dependencies, build snapshots, and rendered coreboot/EDK2 flowcharts. | [FSP](05_fsp/fsp.md), [GPT/MBR](01_uefi_concepts/gpt_mbr/gpt_mbr.md), [ESP](01_uefi_concepts/esp/esp.md), [comparison](24_g4del_vs_asrock_spc741d8/g4del_vs_asrock_spc741d8.md), [Dasharo build](02_dasharo_project/dasharo_build_guide.md) |
| 2026-12-22 | Expanded the firmware concept index to all seventeen pages in dependency order (inspection tools first, then handoff, PI phases, packages, platform standards, flash, storage, and display), added contributor workflow pages, and replaced dead contributing links. | [Firmware concept sections](#start-here), [Development conventions](g4del_boot_menu/development_conventions.md) |
| 2026-12-20 | Added FMAP and Intel Flash Descriptor C structures, field offsets, observed map/master/strap values, and valid reference links. | [Flash layout](01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md), [Flash Descriptor](01_uefi_concepts/flash_descriptor/flash_descriptor.md) |
| 2026-12-20 | Merged the duplicate `board.fmd` guide into the existing flash-layout reference, preserving FMD syntax, exact offsets, the BIOS-region diagram, validation commands, and preservation/tooling policy. | [Flash layout](01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md) |
| 2026-12-20 | Added eight separate firmware concept pages with layout PNGs, generated cards, and dependency-ordered navigation. | [UEFI concepts](01_uefi_concepts/uefi_concepts.md), [menuconfig](06_menuconfig/menuconfig.md), [CBMEM](01_uefi_concepts/cbmem.md), [Flash Descriptor](01_uefi_concepts/flash_descriptor/flash_descriptor.md), [board.fmd](01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md), [ME/CSE](01_uefi_concepts/me_cse/me_cse.md), [SMMSTORE](01_uefi_concepts/smmstore/smmstore.md), [boot splash](21_boot_splash/boot_splash.md) |
| 2026-12-19 | Added a categorized change-title summary for the coreboot and paired EDK2 ranges. | [Change titles](g4del_boot_menu/commit_audit.md#change-title-summary) |
| 2026-12-19 | Added a host build, factory-input, serial/SOL, and HOB-handoff guide; linked the EDK2 custom-library/VGA example; regenerated the build card. | [How to build](build.md), [visual card](images/cards/build.png) |
| 2026-12-18 | Added an evidence-based tick/progress tracker to the bring-up plan; source/build items are checked and hardware/readback items remain open. | [Plan](plan.md#progress-tracker) |
| 2026-12-18 | Added the ordered `dasharo`-to-current change hierarchy, one-sentence documentation sections, and checked delivery checklist to the root README; recorded documentation-delivery progress in the plan tracker. | [Root hierarchy](../README.md), [plan tracker](plan.md#progress-tracker) |
| 2026-12-18 | Added PNG documentation map and one visual summary card per `doc/**/*.md` page; added tables, PNG renderings of the retained SVGs, cross-page navigation links, and README change logs. | [Documentation map](images/g4del-doc-map.png), [visual summaries](images/cards/) |
| 2026-12-18 | `c6b6e7a198` expanded the current guide with glossary/evidence pages, P01-P16 status, commit-body rationale, power-isolation/tooling details, and 127-firmware versus 128-branch wording. | [Commit](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c6b6e7a198b4ea25259cf6f229338af5bd4867fc), [guide](g4del_boot_menu/README.md) |
| 2026-12-17 | `67c29af5c1` created the `doc/g4del_boot_menu/` guide, canonical pages, diagrams, and the complete 127-commit firmware audit. | [Commit](https://github.com/mahdi-sahebi/uefi_coreboot/commit/67c29af5c11912dbc5246a033c871f5b60a55bd9), [audit](g4del_boot_menu/commit_audit.md) |

Historical reports under `doc/g4del/` remain dated to their capture sets and
are not rewritten as current board results.

## External link policy

Specifications and upstream project documentation support general technical
claims. Source commits, build artifacts, and named captures support G4DEL-
specific claims. Forum and mailing-list posts are linked only when directly
relevant and are identified as discussion rather than proof. Do not infer
G4DEL support from a different board's success report.
