# Diagrams, images, and capture evidence

![Visual table of contents for Diagrams, images, and capture evidence](../images/cards/g4del_boot_menu-evidence_and_images.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This page is the visual index for the current G4DEL documentation. It records
which diagrams are embedded, which image assets are tracked, and which
screenshot names exist only in historical reports. An image is evidence only
for the capture set and firmware identity recorded with it; it is never proof
that the current build boots.

## Diagrams

The current flow is also described as Mermaid diagrams in
[boot enablement](boot_enablement.md) and
[flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md), with current source-level PNG
flowcharts for the coreboot and EDK2 paths. The older capture-oriented
renderings and SVG sources remain below; use the current text, flowcharts, and
source map for current behavior.

| Diagram | PNG | Vector source | Scope |
| --- | --- | --- | --- |
| Coreboot through EDK2 menu and Shell | [`boot-flow.png`](../g4del/images/boot-flow.png) | [`boot-flow.svg`](../g4del/images/boot-flow.svg) | Historical boot-flow diagram from the older G4DEL notes. |
| 64 MiB flash map | [`flash-map.png`](../g4del/images/flash-map.png) | [`flash-map.svg`](../g4del/images/flash-map.svg) | Factory/rebuilt flash-region map. |
| Boot-chain Mermaid | [boot_enablement.md](boot_enablement.md#boot-chain-and-output-path) | Markdown/Mermaid | Current source-level reset-to-OS path. |
| Flash-map Mermaid | [board_fmd_and_flash_layout.md](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md#flash-map-diagram) | Markdown/Mermaid | Current resolved offsets and sizes. |
| Flash Descriptor regions | [`g4del_flash_descriptor_regions.png`](../01_uefi_concepts/flash_descriptor/g4del_flash_descriptor_regions.png) | PNG | 64 MiB IFD window map, region order, offsets, and total. |
| `board.fmd` BIOS layout | [`g4del_bios_region_layout.png`](../01_uefi_concepts/board_fmd/g4del_bios_region_layout.png) | PNG | 16 MiB `SI_BIOS` child-region map and total. |
| Coreboot execution path | [`g4del_coreboot_flow.png`](../03_coreboot_initialization/g4del_coreboot_flow.png) | PNG | Current source-level stages from reset through payload handoff to EDK2 entry. |
| EDK2 payload path | [`g4del_edk2_flow.png`](../01_uefi_concepts/pi/platform_initialization/g4del_edk2_flow.png) | PNG | Current source-level stages from SEC through BDS/menu to OS handoff. |
| Build host check | [`dasharo_build_host.png`](../02_dasharo_project/dasharo_build_host.png) | PNG | Actual Ubuntu 22.04 host and cross-toolchain version checks. |
| Local build result | [`dasharo_build_result.png`](../02_dasharo_project/dasharo_build_result.png) | PNG | Actual local G4DEL build output and hashes; not a Dasharo board run. |

![Coreboot through EDK2 menu and Shell](../g4del/images/boot-flow.png)

![G4DEL 64 MiB flash map](../g4del/images/flash-map.png)

## Logo and firmware assets

| Asset | Role | Evidence boundary |
| --- | --- | --- |
| [`../../Documentation/coreboot_logo.bmp`](../../Documentation/coreboot_logo.bmp) | Actual G4DEL `BOOTSPLASH_REGION_LOGO_FILE` input; packaged as CBFS `logo.bmp`. | A packaged logo proves the build included it, not that GOP rendered it. |
| [`../../Documentation/coreboot_logo.png`](../../Documentation/coreboot_logo.png) | Source-format copy of the generic coreboot logo. | Not the selected G4DEL build input. |
| [`../../Documentation/coreboot_logo.svg`](../../Documentation/coreboot_logo.svg) | Vector source for the generic logo. | Not a board screenshot or vendor artwork. |

The logo is generic coreboot artwork, not Gooxi factory branding.

## Tracked capture images

The following visual artifacts are tracked under `logs/` in this checkout.
They are early bring-up evidence and are not all tied to a recorded ROM
readback. File extensions containing `.png` are still JPEG files when the
name ends in `.png.jpeg`.

- `logs/1405-02-30/`: [1405-02-03_2.jpg](<../../logs/1405-02-30/1405-02-03_2.jpg>),
  [1405-02-30.jpeg](<../../logs/1405-02-30/1405-02-30.jpeg>).
- `logs/1405-03-03/`: [1405-03-03.jpeg](<../../logs/1405-03-03/1405-03-03.jpeg>).
- `logs/1405-03-07/`: [1405-03-07.jpg](<../../logs/1405-03-07/1405-03-07.jpg>).
- `logs/1405-03-13/`: [1405-03-13.jpg](<../../logs/1405-03-13/1405-03-13.jpg>).
- `logs/1405-03-22/`: [1.jpeg](<../../logs/1405-03-22/1.jpeg>),
  [2.jpeg](<../../logs/1405-03-22/2.jpeg>),
  [3.jpeg](<../../logs/1405-03-22/3.jpeg>),
  [4.jpeg](<../../logs/1405-03-22/4.jpeg>),
  [5.jpeg](<../../logs/1405-03-22/5.jpeg>),
  [6.jpeg](<../../logs/1405-03-22/6.jpeg>),
  [9.jpeg](<../../logs/1405-03-22/9.jpeg>).
- `logs/1405-04-09/`: [1.jpeg](<../../logs/1405-04-09/1.jpeg>),
  [2.jpeg](<../../logs/1405-04-09/2.jpeg>).
- `logs/1405-04-10/`: [Untitled.jpeg](<../../logs/1405-04-10/Untitled.jpeg>).
- `logs/1405-04-19/`: [64kb_stack_026-07-11 10-27-25.png.jpeg](<../../logs/1405-04-19/64kb_stack_026-07-11 10-27-25.png.jpeg>).
- `logs/1405-04-20/`: [Screenshot from 2026-07-11 14-12-11.png.jpeg](<../../logs/1405-04-20/Screenshot from 2026-07-11 14-12-11.png.jpeg>).
- `logs/1405-04-21/`: [ignore_3th_peim.jpeg](<../../logs/1405-04-21/ignore_3th_peim.jpeg>),
  [Screenshot from 2026-07-12 11-48-39.png.jpeg](<../../logs/1405-04-21/Screenshot from 2026-07-12 11-48-39.png.jpeg>).
- `logs/1405-05-04/`: [dispatcher.jpeg](<../../logs/1405-05-04/dispatcher.jpeg>),
  [ftwp.jpeg](<../../logs/1405-05-04/ftwp.jpeg>).
- `logs/1405-05-10/`: [ftw_hob.jpeg](<../../logs/1405-05-10/ftw_hob.jpeg>),
  [Untitled.jpeg](<../../logs/1405-05-10/Untitled.jpeg>).
- `logs/1405-05-11/1/`: [ftw_hob.jpeg](<../../logs/1405-05-11/1/ftw_hob.jpeg>).
- `logs/1405-05-11/2/`: [ftw_hob_no_get.jpeg](<../../logs/1405-05-11/2/ftw_hob_no_get.jpeg>).
- `logs/1405-05-11/4_pei_page2/`: [1.jpeg](<../../logs/1405-05-11/4_pei_page2/1.jpeg>),
  [2.jpeg](<../../logs/1405-05-11/4_pei_page2/2.jpeg>),
  [Untitled.jpeg](<../../logs/1405-05-11/4_pei_page2/Untitled.jpeg>).
- `logs/1405-05-11.jpeg`: [1405-05-11.jpeg](<../../logs/1405-05-11.jpeg>).

Historical reports describe these images in
[`../g4del_serial_vga_capture_register.md`](../g4del_serial_vga_capture_register.md),
[`../g4del/README.md`](../g4del/README.md), and
[`../../logs/1405-08-04/analysis_report.md`](../../logs/1405-08-04/analysis_report.md).
Some reports also refer to screenshots that were not committed; see the next
table.

## Screenshot names referenced but not tracked

These names appear in historical notes but are not present as tracked files in
this checkout. They must not be treated as embedded evidence until the original
files are supplied and hashed.

| Named image | Referenced by | Status |
| --- | --- | --- |
| `Screenshot from 2026-10-26 11-38-28.png.jpeg` | `logs/1405-08-04/analysis_report.md` | External/untracked; the report's hash is `a2503131a9bad514240a5d20cd746f286360d75913caa5b06578d601dea87544`. |
| `Screenshot from 2026-11-21 19-32-05.png` | `doc/g4del_kali_boot_trace.md` | External/untracked. |
| `Screenshot from 2026-11-21 19-32-13.png` | `doc/g4del_kali_boot_trace.md` | External/untracked. |
| `Screenshot from 2026-11-21 19-32-23.png` | `doc/g4del_kali_boot_trace.md` | External/untracked. |
| `Screenshot from 2026-11-22 16-07-34.png.jpeg` | `doc/g4del_serial_vga_capture_register.md` | External/untracked; the register describes the preboot dashboard. |
| `Screenshot from 2026-11-23 22-15-54.png` | `doc/g4del_serial_vga_capture_register.md` | External/untracked; described as the BDS USB inventory. |
| `Screenshot from 2026-11-23 22-16-19.png` | `doc/g4del_serial_vga_capture_register.md` | External/untracked; described as preboot checks with HOB-list failure. |
| `Screenshot from 2026-11-23 22-16-49.png` | `doc/g4del_serial_vga_capture_register.md` | External/untracked; described as the interactive Shell. |
| `Screenshot from 2026-11-23 22-17-32.png` | `doc/g4del_serial_vga_capture_register.md` | External/untracked; described as a clipped `BOOTX64.EFI` image-load attempt. |
| `Screenshot from 2026-11-25 13-55-50.png.jpeg` | `doc/g4del_serial_vga_capture_register.md` | External/untracked; the register records its hash `5ceb3f6b380877690ec4f6d932ec32d60d5b0dfd46654b2e8c859c5dff2dbf2d`. |
| `Screenshot_20261115_171350_Bale.jpg` | `doc/g4del_kali_boot_trace.md`, `doc/g4del_os_startup.md` | External/untracked Kali image. |
| `Screenshot_۲۰۲۶۱۱۱۵-۱۹۲۶۱۹_Bale.jpg` | `doc/g4del_kali_boot_trace.md`, `doc/g4del_os_startup.md` | External/untracked Kali image. |

No G4DEL-specific `.png` **capture screenshot** is tracked under
`doc/g4del_boot_menu/`. The tracked `.png` files there and under `doc/images/`
are generated diagrams and visual summary cards, not board screenshots. Do not
convert a missing screenshot into a visual claim.

## Generated documentation PNGs

| Asset group | Files | Purpose |
| --- | --- | --- |
| Documentation map | [`doc/images/g4del-doc-map.png`](../images/g4del-doc-map.png) | Visual navigation aid used by the root and documentation indexes. |
| Page summary cards | [`doc/images/cards/`](../images/cards/) (57 PNGs) | One table-of-contents card per Markdown page under `doc/`; navigation aid only. |
| Diagram renderings | [`boot-flow.png`](../g4del/images/boot-flow.png), [`flash-map.png`](../g4del/images/flash-map.png), [`g4del_coreboot_flow.png`](../03_coreboot_initialization/g4del_coreboot_flow.png), [`g4del_edk2_flow.png`](../01_uefi_concepts/pi/platform_initialization/g4del_edk2_flow.png) | Historical flow/flash renderings plus current source-level coreboot and EDK2 flowcharts. |
| Build snapshots | [`dasharo_build_host.png`](../02_dasharo_project/dasharo_build_host.png), [`dasharo_build_result.png`](../02_dasharo_project/dasharo_build_result.png) | Actual host/toolchain and local G4DEL build output captured on 2026-12-26; not board proof. |

## Image provenance checklist

For every future visual capture, record:

1. The file name, byte size, and SHA-256.
2. The capture date/time and the BMC/KVM or local screen source.
3. The matching SOL log and its hash, if one exists.
4. The coreboot and EDK2 revisions, build hash, and full-chip readback hash.
5. Whether the image is embedded in a Markdown file, linked externally, or
   only named in a report.

A screenshot of a menu or Shell is **observed** only for that capture set. It
does not prove the current image's countdown, key handling, USB enumeration, or
OS boot.

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](README.md) · [Glossary](glossary.md) · [Evidence and images](evidence_and_images.md) · [Commit audit](commit_audit.md)
