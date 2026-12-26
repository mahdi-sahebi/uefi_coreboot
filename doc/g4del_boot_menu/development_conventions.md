# Development conventions: Git and source code

![Visual table of contents for Development conventions: Git and source code](../images/cards/g4del_boot_menu-development_conventions.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This page is the G4DEL quick reference for changing firmware and documentation.
The longer generic engineering standard is
[the repository development conventions](../development_conventions.md); the
Git commands are taught in the [Git workshop](git_workshop.md).

## Repositories and ownership

- Coreboot owns board initialization, the flash layout, payload selection,
  ACPI/SMBIOS generation, and the handoff records. G4DEL board changes live in
  `src/mainboard/gooxi/g4del/` and `configs/config.gooxi_g4del`.
- The paired EDK2 checkout owns the UEFI/PI payload, BDS policy, setup
  applications, Shell integration, and UEFI drivers. It is a separate Git
  checkout at `payloads/external/edk2/workspace/mahdi-sahebi`.
- The coreboot defconfig currently points at `origin/feature/boot-menu` for
  the payload. Record both the coreboot commit and the resolved EDK2 commit
  (`git rev-parse HEAD`) with every build and board capture.
- Do not copy an EDK2 change into a coreboot commit or a coreboot change into
  an EDK2 commit. Cross-repository behavior is described with links to both
  sides.

## Branch and commit conventions

Use a topic branch such as `feature/<topic>`, `fix/<topic>`, or `docs/<topic>`.
Never commit directly to a shared branch once history has been published.
Keep one logical change per commit; documentation sections are separate
commits so a reviewer can accept or revert one section without losing the
rest.

Commit subjects should be short, imperative, and scoped. Existing examples on
the current branches include:

```text
docs: add G4DEL flash descriptor guide and region map
[FIX] Avoid ...
[UPDATE] Point EDK2 payload to feature/boot-menu
```

For a source change, the body records the failure, the root cause, the exact
files changed, the build or inspection performed, and the hardware test still
needed. For a documentation change, name the source files and evidence files
used. Do not present a build hash as proof that the board booted that image.

## Source-code rules

1. Put board-specific policy in the G4DEL mainboard files or a clearly scoped
   Dasharo/G4DEL library. Avoid changing generic EDK2 core code when a
   platform library or PCD can express the behavior.
2. Keep early-boot code small and allocation-free where the stage requires it.
   Bootblock, romstage, SEC, and PEI run before normal services are available.
3. Check the boundary between coreboot table tags and EDK2 `CbParseLib`.
   A field or tag change must update both sides and the documented version.
4. Keep the flash layout in `src/mainboard/gooxi/g4del/board.fmd` as the
   single source of truth. Update `configs/config.gooxi_g4del` and the
   documentation when a region changes; validate the generated FMAP and CBFS
   layout.
5. Treat SMM code, SMMSTORE handlers, and flash write paths as security
   sensitive. Validate lengths and addresses before touching SMI buffers.
6. Preserve factory/descriptor/ME/GbE/Device Exp1 inputs unless the task is
   explicitly a full reflash workflow. Build outputs and full SPI dumps are
   never committed.
7. Use `printf`/standard EDK2 debug macros consistently and include a short
   prefix (`[GX-...]` in this tree) so a serial trace can be matched to the
   source path. Avoid logging at bootblock/PEI levels unless the buffer is
   proven safe.
8. Delete unused helpers and dead PCD paths in the same change that removes
   a feature; do not leave an automatic boot path pointing at a disabled
   front page.

## Documentation and evidence rules

The G4DEL docs use explicit evidence labels:

- **Reported** — supplied by a board report or user observation.
- **Observed** — visible in a named capture or log.
- **Verified statically** — confirmed by source or configuration.
- **Verified by build** — produced by a local build/inspection command.
- **Inferred** — likely explanation not yet proven.
- **Unresolved** — requires hardware, readback, or further evidence.

Use relative links for files in this repository and GitHub permalinks for
external source references. Link the exact source file or symbol, not a
generic project home. Every command example should state whether it is
read-only or modifies an image. External reference URLs are checked before
they are added; use official specifications, vendor documentation, or
upstream source repositories.

## Naming and formatting

- Documentation files use lowercase `snake_case.md`; index files are
  `README.md`.
- Markdown headings are descriptive; use tables for offsets, symbols, source
  maps, and status boundaries.
- Images live in `doc/images/` or `doc/g4del/images/` and are referenced by
  relative path. Mermaid diagrams are useful for flows; PNG diagrams are used
  where the picture itself is part of the presentation.
- Do not rewrite a dated report to make it look current. Add a new section or
  a new page and link the historical evidence.

## Pre-commit checklist

| Change type | What the commit or document must record | Verification before committing |
| --- | --- | --- |
| Documentation-only | Correct page/index links and the evidence boundary; do not present a dated snapshot as current hardware proof | Check relative links, image paths, anchors, and tables |
| Firmware behavior or fix | Symptom, root cause or hypothesis, changed source, and reason for the change | Build the exact revision or explicitly state that only source inspection was performed |
| Board capture or evidence | Date, firmware revision, build/image hash, and full-chip readback identity where relevant | Keep old reports intact; link new evidence instead of rewriting history |
| Repository-boundary work | Whether the change belongs to coreboot or the nested EDK2 checkout | Commit in the owning repository and keep cross-repository links resolvable |

```bash
git diff --check
git status --short
# For docs: verify relative links and image paths.
# For firmware: build the exact revision and record the command.
```

- [ ] Branch is the intended topic branch.
- [ ] Only intended files are staged.
- [ ] No build artifacts, secrets, ROM dumps, or generated factory blobs.
- [ ] Commit message states what/why and evidence boundary.
- [ ] Documentation index and source links still resolve.
- [ ] Build/test result is recorded without overstating hardware validation.

## Related pages

- [Git workshop](git_workshop.md)
- [UEFI concepts](../01_uefi_concepts/uefi_concepts.md)
- [BIOS inspection and tools](../04_bios_inspection/bios_inspection.md)
- [Repository conventions](../development_conventions.md)
- [Coreboot contribution guide](https://doc.coreboot.org/contributing/index.html)
- [EDK2 contribution guide](https://github.com/tianocore/edk2#contributing)
