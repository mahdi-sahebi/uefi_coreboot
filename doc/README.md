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
| Firmware concept sections | [UEFI concepts](g4del_boot_menu/uefi_concepts.md), [menuconfig](g4del_boot_menu/menuconfig.md), [CBMEM](g4del_boot_menu/cbmem.md), [Flash Descriptor](g4del_boot_menu/flash_descriptor.md), [board.fmd](g4del_boot_menu/board_fmd_and_flash_layout.md), [ME/CSE](g4del_boot_menu/me_cse.md), [SMMSTORE](g4del_boot_menu/smmstore.md), [Boot splash](g4del_boot_menu/boot_splash.md) | Ordered sources-first explanations of handoff, configuration, memory, flash, ME metadata, persistent variables, and display. |
| Build and inspection | [How to build and inspect the firmware](build.md) | Host packages, configuration, factory inputs, ROM build/inspection, serial/SOL, HOB handoff. |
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

## Start here

1. [G4DEL boot-menu and firmware bring-up](g4del_boot_menu/README.md)
2. [Boot enablement: serial/SOL, graphics, USB, and boot path](g4del_boot_menu/boot_enablement.md)
3. [Boot menu and key handling](g4del_boot_menu/boot_menu.md)
4. [UEFI Shell](g4del_boot_menu/shell.md)
5. [PCI and PCIe](g4del_boot_menu/pci.md)
6. [USB](g4del_boot_menu/usb.md)
7. [Problems, source fixes, and remaining verification](g4del_boot_menu/bugs_and_fixes.md)
8. [How to build and inspect the firmware](build.md)
9. [Flash descriptor layout and preservation rules](g4del_boot_menu/board_fmd_and_flash_layout.md)
10. [Complete 127-commit audit, change-title summary, and EDK2 appendix](g4del_boot_menu/commit_audit.md)
11. [Entities, glossary, and keyword map](g4del_boot_menu/glossary.md)
12. [Diagrams, images, and capture evidence](g4del_boot_menu/evidence_and_images.md)

Firmware concept sections in dependency order:

1. [UEFI concepts](g4del_boot_menu/uefi_concepts.md)
2. [menuconfig and updated Dasharo→G4DEL parameters](g4del_boot_menu/menuconfig.md)
3. [CBMEM](g4del_boot_menu/cbmem.md)
4. [Flash Descriptor](g4del_boot_menu/flash_descriptor.md)
5. [board.fmd](g4del_boot_menu/board_fmd_and_flash_layout.md)
6. [ME/CSE](g4del_boot_menu/me_cse.md)
7. [SMMSTORE](g4del_boot_menu/smmstore.md)
8. [Boot splash](g4del_boot_menu/boot_splash.md)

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
| 2026-12-20 | Added FMAP and Intel Flash Descriptor C structures, field offsets, observed map/master/strap values, and valid reference links. | [Flash layout](g4del_boot_menu/board_fmd_and_flash_layout.md), [Flash Descriptor](g4del_boot_menu/flash_descriptor.md) |
| 2026-12-20 | Merged the duplicate `board.fmd` guide into the existing flash-layout reference, preserving FMD syntax, exact offsets, the BIOS-region diagram, validation commands, and preservation/tooling policy. | [Flash layout](g4del_boot_menu/board_fmd_and_flash_layout.md) |
| 2026-12-20 | Added eight separate firmware concept pages with layout PNGs, generated cards, and dependency-ordered navigation. | [UEFI concepts](g4del_boot_menu/uefi_concepts.md), [menuconfig](g4del_boot_menu/menuconfig.md), [CBMEM](g4del_boot_menu/cbmem.md), [Flash Descriptor](g4del_boot_menu/flash_descriptor.md), [board.fmd](g4del_boot_menu/board_fmd_and_flash_layout.md), [ME/CSE](g4del_boot_menu/me_cse.md), [SMMSTORE](g4del_boot_menu/smmstore.md), [boot splash](g4del_boot_menu/boot_splash.md) |
| 2026-12-19 | Added a categorized change-title summary for the coreboot and paired EDK2 ranges. | [Change titles](g4del_boot_menu/commit_audit.md#change-title-summary) |
| 2026-12-19 | Added a host build, factory-input, serial/SOL, and HOB-handoff guide; linked the EDK2 custom-library/VGA example; regenerated the build card. | [How to build](build.md), [visual card](images/cards/build.png) |
| 2026-12-18 | Added an evidence-based tick/progress tracker to the bring-up plan; source/build items are checked and hardware/readback items remain open. | [Plan](plan.md#progress-tracker) |
| 2026-12-18 | Added the ordered `dasharo`-to-current change hierarchy, one-sentence documentation sections, and checked delivery checklist to the root README; recorded documentation-delivery progress in the plan tracker. | [Root hierarchy](../README.md#change-hierarchy-dasharo-to-current-code), [plan tracker](plan.md#progress-tracker) |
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
