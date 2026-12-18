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
| Historical capture records | [Old G4DEL overview](g4del/README.md) | Dated captures, problem ledger, engineering history, OS/Kali traces, capture register. |
| Reference and conventions | [G4DEL glossary](g4del/glossary.md), [annotated references](g4del/references.md), [development conventions](development_conventions.md) | Terminology, upstream standards links, branch/commit conventions. |
| Tooling and inspection | [Server image inspection](inspection/server_bin_memory_layout.md), [factory image inventory](g4del/factory_image_inventory.md) | Read-only image layout checks, factory-region inventory, tooling boundaries. |
| Planning and reports | [Original bring-up plan](plan.md), [DXE investigation](dxe.md), [OS boot report](report.md) | Historical planning and investigation records; not current board acceptance. |
| Repository entry point | [Root README](../README.md) | Project overview, G4DEL documentation links, and documentation change log. |

## Revision scope

- Current documentation: [G4DEL boot-menu and firmware bring-up](g4del_boot_menu/README.md),
  branch `docs/g4del-boot-menu`, coreboot cutoff
  `aa5a13cfebf51b124cb66c553e3ffbc0c3429bef`.
- Coreboot firmware range: merge base of `dasharo` and `aa5a13cfeb`. The range
  contains 127 firmware commits including 9 merges, starting at
  `7c16974602ba86b18ba4bf767b2b37b64b5d95bf`. Documentation-only commits
  after the cutoff are excluded; `67c29af5c1` created the current guide, at
  which point `dasharo..HEAD` counted 128 including that documentation commit.
  The aged `doc/g4del/` tree began as a 105-commit snapshot through
  `8abea92b9663bffe84bd962344d9acf13f92a146`; some dated reports and the
  problem ledger include later findings, but they are not a complete
  127-commit index or a boot-menu integration guide.
- Paired EDK2 source: external branch `feature/boot-menu`, recorded at
  `af8f0175a95783f64322ad3787ad45e3558b47e2` (30 commits after
  `609f681c4d4897d018502eca19fdcaca77265f78`). This is separate from the
  coreboot count and is listed in the commit-audit appendix.

These are documentation cutoffs, not claims about which ROM is currently
flashed. See the current G4DEL guide for build hashes and the board-test
boundary.

## Start here

1. [G4DEL boot-menu and firmware bring-up](g4del_boot_menu/README.md)
2. [Boot enablement: serial/SOL, graphics, and boot menu](g4del_boot_menu/boot_enablement.md)
3. [Problems, source fixes, and remaining verification](g4del_boot_menu/bugs_and_fixes.md)
4. [Flash descriptor layout and preservation rules](g4del_boot_menu/board_fmd_and_flash_layout.md)
5. [Complete 127-commit audit and EDK2 appendix](g4del_boot_menu/commit_audit.md)
6. [Entities, glossary, and keyword map](g4del_boot_menu/glossary.md)
7. [Diagrams, images, and capture evidence](g4del_boot_menu/evidence_and_images.md)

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

## Evidence vocabulary

Use these labels consistently:

- **Reported:** an operator's description, not reproduced in a retained trace.
- **Observed:** visible in a named board log, screenshot, or video. Record its
  file, date, and the image identity if known.
- **Verified statically:** established by source inspection, a build, image
  inspection, or a hash comparison; not a physical runtime result.
- **Inferred:** a plausible interpretation that follows from evidence but is
  not directly established by it.
- **Unresolved:** evidence is missing, contradictory, or insufficient to name
  a cause.

## Documentation change log

| Date | Change | Links |
| --- | --- | --- |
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
