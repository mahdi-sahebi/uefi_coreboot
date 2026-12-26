coreboot README
===============

coreboot is a Free Software project aimed at replacing the proprietary
firmware (BIOS/UEFI) found in most computers. coreboot performs the
required hardware initialization to configure the system, then passes
control to a different executable, referred to in coreboot as the
payload. Most often, the primary function of the payload is to boot the
operating system (OS).

With the separation of hardware initialization and later boot logic,
coreboot is perfect for a wide variety of situations. It can be used
for specialized applications that run directly in the firmware, running
operating systems from flash, loading custom bootloaders, or
implementing firmware standards, like PC BIOS services or UEFI. This
flexibility allows coreboot systems to include only the features
necessary in the target application, reducing the amount of code and
flash space required.


Gooxi G4DEL documentation
--------------------------

This repository contains the Gooxi G4DEL coreboot/EDK2 bring-up record,
source-level findings, dated capture evidence, and the 127-commit firmware
audit. Start with the [documentation index](doc/README.md) and the
[current G4DEL guide](doc/g4del_boot_menu/README.md).

![G4DEL documentation map](doc/images/g4del-doc-map.png)

*PNG documentation map; use the ordered lists below for navigation.*

### Firmware concept sections

Read these twenty-four pages in order. The sequence starts with the UEFI
mental model, then explains the coreboot stages that prepare the handoff,
followed by FSP, memory/table handoff, PI phases, platform services, flash and
storage, display, and finally OS boot structures. Each later section assumes
the concepts introduced before it.

1. **UEFI concepts (start here)** — Coreboot-to-EDK2 handoff, PI phases, HOBs, protocols, firmware volumes, GOP, and BDS; open [uefi_concepts.md](doc/g4del_boot_menu/uefi_concepts.md).
2. **Coreboot initialization** — Reset vector, bootblock, temporary RAM, romstage/FSP-M DRAM, ramstage/FSP-S, and payload handoff in beginner-level stages; open [coreboot_initialization.md](doc/g4del_boot_menu/coreboot_initialization.md).
3. **BIOS inspection and tools** — `ifdtool`, `cbfstool`, and the read-only G4DEL inspectors used to inspect the firmware structures introduced above; open [bios_inspection.md](doc/g4del_boot_menu/bios_inspection.md).
4. **FSP-T, FSP-M, and FSP-S** — Intel FSP package split, temporary and permanent memory, silicon init, UPDs, call paths, and the current G4DEL blobs; open [fsp.md](doc/g4del_boot_menu/fsp.md).
5. **menuconfig and updated Dasharo→G4DEL parameters** — Kconfig navigation, G4DEL settings, and configuration changes from the Dasharo baseline; open [menuconfig.md](doc/g4del_boot_menu/menuconfig.md).
6. **CBMEM** — Dynamic CBMEM allocation, console, coreboot-table records, and EDK2 `CbParseLib` translation; open [cbmem.md](doc/g4del_boot_menu/cbmem.md).
7. **HOB structures** — Hand-off-block types, producers in coreboot, consumers in EDK2 PEI/DXE, and the low-memory HOB fix; open [hob.md](doc/g4del_boot_menu/hob.md).
8. **PI firmware volume** — FV header/block layout, file storage, and how SEC/PEI/DXE locate their code; open [pi_firmware_volume.md](doc/g4del_boot_menu/pi_firmware_volume.md).
9. **PI platform initialization** — SEC→PEI→DXE→BDS flow, coreboot-to-HOB conversion, phase entries, and evidence limits; open [pi_platform_initialization.md](doc/g4del_boot_menu/pi_platform_initialization.md).
10. **SEC core** — Reset vector, the first PI phase, temporality, payload passing to PEI, and the G4DEL source path; open [sec_core.md](doc/g4del_boot_menu/sec_core.md).
11. **PEI core** — Memory init dispatch, HOB production, the G4DEL PEIM diagnostics, and handoff to DXE; open [pei_core.md](doc/g4del_boot_menu/pei_core.md).
12. **DXE core** — Driver execution, protocol services, GCD, BDS boot flow, and the G4DEL driver list with source links; open [dxe_core.md](doc/g4del_boot_menu/dxe_core.md).
13. **EDK2 packages** — `DasharoPayloadPkg`, `MdeModulePkg`, `MdePkg`, and the role each package plays in the G4DEL payload; open [edk2_packages.md](doc/g4del_boot_menu/edk2_packages.md).
14. **ACPI** — Table structures, coreboot generation, EDK2 installation, and the VT-d/reset fixes; open [acpi.md](doc/g4del_boot_menu/acpi.md).
15. **PCH** — Platform Controller Hub LPC/eSPI structure, decoding, and use in coreboot and EDK2; open [pch.md](doc/g4del_boot_menu/pch.md).
16. **PCH, ACPI, HOB, and ASPEED communication** — LPC/eSPI decoding, Super I/O UART/SOL, ACPI tables, HOB translation, and what remains unverified; open [pch_acpi_hob_aspeed.md](doc/g4del_boot_menu/pch_acpi_hob_aspeed.md).
17. **Flash Descriptor** — Intel IFD region windows, `ifdtool` decoding, preservation, and the G4DEL flash map; open [flash_descriptor.md](doc/g4del_boot_menu/flash_descriptor.md).
18. **board.fmd** — FMD syntax, exact 64 MiB region offsets and sizes, FMAP metadata, and layout validation; open [board_fmd_and_flash_layout.md](doc/g4del_boot_menu/board_fmd_and_flash_layout.md).
19. **ME/CSE** — The `SI_ME` region, FPT/BPDT/CPD metadata, integration, local input limits, and CSE tooling; open [me_cse.md](doc/g4del_boot_menu/me_cse.md).
20. **SMMSTORE** — SMM-mediated persistent storage, v1/v2 commands, EDK2 FV/variable-store wrapper, and UEFI variable persistence; open [smmstore.md](doc/g4del_boot_menu/smmstore.md).
21. **Boot splash** — The `BOOTSPLASH` CBFS region, coreboot logo packaging, `LB_TAG_LOGO` handoff, EDK2 logo path, and display evidence limits; open [boot_splash.md](doc/g4del_boot_menu/boot_splash.md).
22. **GPT, MBR, and partition tables** — Protective MBR, primary/backup GPT, entry arrays, CRC validation, and boot-partition type GUIDs; open [gpt_mbr.md](doc/g4del_boot_menu/gpt_mbr.md).
23. **EFI System Partition** — FAT ESP structure, `BOOTX64.EFI`, and how `BmBoot` discovers preinstalled and removable boot loaders; open [esp.md](doc/g4del_boot_menu/esp.md).
24. **G4DEL versus ASRock SPC741D8** — Source-level comparison of the two Sapphire Rapids boards and what was inherited versus changed; open [g4del_vs_asrock_spc741d8.md](doc/g4del_boot_menu/g4del_vs_asrock_spc741d8.md).

### Change hierarchy: `dasharo` to current code

1. **Baseline from `dasharo`** — The documented firmware range starts at merge base `f1306aef2b17fd2d2e9fec0024b0b4812309767a`, with `7c16974602` as the first range entry. [Commit audit](doc/g4del_boot_menu/commit_audit.md#all-127-commits)
2. **Payload and build foundation** — Early commits establish EDK2 payload integration, debug configuration, build prerequisites, and portable source inputs. [Commit summary](doc/g4del_boot_menu/commit_audit.md#category-summary) · [Revision scope](doc/g4del_boot_menu/README.md#revision-scope)
3. **Serial and SOL routing** — Coreboot and EDK2 diagnostics are aligned on AST2600 Super I/O at `0x2e/0x2f` with SUART1/COM2 at `0x2f8` and 115200 baud. [Serial and SOL](doc/g4del_boot_menu/boot_enablement.md#serial-and-sol)
4. **G4DEL board target and flash layout** — `ea54e520f5` registers the G4DEL target and 64 MiB `board.fmd`, then preservation and tracked build-input handling are added. [Flash layout](doc/g4del_boot_menu/board_fmd_and_flash_layout.md) · [Factory inventory](doc/g4del/factory_image_inventory.md)
5. **Diagnostics and source fixes** — FSP, ACPI, VT-d, OS-handoff, SPI, and power-isolation diagnostics are added while runtime results remain separate. [Problems and fixes](doc/g4del_boot_menu/bugs_and_fixes.md) · [Power-isolation generator](doc/g4del_boot_menu/board_fmd_and_flash_layout.md#power-isolation-rom-generator) · [Capture register](doc/g4del_serial_vga_capture_register.md)
6. **Graphics, splash, and USB** — Linear-framebuffer export, splash packaging, and USB diagnostic fixes are integrated into the payload image. [Graphics and framebuffer](doc/g4del_boot_menu/boot_enablement.md#graphics-and-framebuffer) · [USB diagnostics](doc/g4del_boot_menu/boot_enablement.md#usb-diagnostics-and-enumeration) · [Capture update](doc/g4del_latest_capture_2026-11-22.md)
7. **Paired EDK2 integration** — Coreboot pins and merges the external `feature/boot-menu` payload, recorded at `88fb535c9b771ddcd826fba5d788a4d14b1be707`. [Paired EDK2 changes](doc/g4del_boot_menu/commit_audit.md#paired-edk2-changes) · [Glossary](doc/g4del_boot_menu/glossary.md)
8. **Menu, front page, and Shell** — `d152dd9bbf` selects `origin/feature/boot-menu`, and paired EDK2 commits add the timed boot-device list, shortcuts, Shell path, and FV-application display; `88fb535c9b` removes the F11 front-page fallback. [Boot menu and front page](doc/g4del_boot_menu/boot_enablement.md#boot-menu-and-front-page)
9. **Current cutoff and evidence boundary** — `aa5a13cfeb` closes the 127-commit firmware range by disabling the default USB diagnostic overlay while retaining linear graphics; later changes are documentation-only. [Current status](doc/g4del_boot_menu/README.md#current-status) · [Unresolved items](doc/g4del_boot_menu/bugs_and_fixes.md#remaining-unresolved-items) · [Evidence and images](doc/g4del_boot_menu/evidence_and_images.md)

### Documentation sections

1. **Documentation index** — Navigation across current guidance, historical reports, tooling, planning, and the change log; open [doc/README.md](doc/README.md).
2. **Current G4DEL guide** — The scoped reference for source/build status, local artifacts, coverage, boundaries, and source map; open [the guide](doc/g4del_boot_menu/README.md).
3. **Build and inspection** — Host packages, configuration, factory-image inputs, ROM build/inspection, serial/SOL, and HOB handoff; open [build.md](doc/build.md).
4. **Boot enablement** — Serial/SOL, graphics, USB diagnostics, and the boot path; open [boot_enablement.md](doc/g4del_boot_menu/boot_enablement.md).
5. **Boot menu and keys** — Timed boot-device list, filtering, countdown, shortcuts, setup path, and removal of F11/front-page launch; open [boot_menu.md](doc/g4del_boot_menu/boot_menu.md).
6. **UEFI Shell** — Build wiring, F3 launch path, startup files, device inspection, and firmware commands; open [shell.md](doc/g4del_boot_menu/shell.md).
7. **PCI and USB** — Coreboot resource assignment versus EDK2 consumption, option-ROM policy, xHCI and class drivers, and Shell inspection; open [pci.md](doc/g4del_boot_menu/pci.md) and [usb.md](doc/g4del_boot_menu/usb.md).
8. **Problems and fixes** — P01–P16 status, source fixes, commit rationale, and remaining verification; open [bugs_and_fixes.md](doc/g4del_boot_menu/bugs_and_fixes.md).
9. **OS startup and trampoline findings** — One-boot Linux parameters, the Kali low-memory trampoline root cause, and the EDK2 HOB fix; open [g4del_os_startup.md](doc/g4del_os_startup.md) and the [Kali trace](doc/g4del_kali_boot_trace.md).
10. **Flash layout and tooling** — `board.fmd`, preservation rules, factory inspection, and power-isolation generation; open [board_fmd_and_flash_layout.md](doc/g4del_boot_menu/board_fmd_and_flash_layout.md).
11. **Complete commit audit (change log)** — All 127 firmware commits through `aa5a13cfeb`, the paired EDK2 appendix, and a categorized change-title summary; open [commit_audit.md](doc/g4del_boot_menu/commit_audit.md) or jump to the [change-title summary](doc/g4del_boot_menu/commit_audit.md#change-title-summary).
12. **Development conventions** — Git workflow, branch/commit rules, source style, and evidence boundaries for G4DEL contributors; open [development_conventions.md](doc/g4del_boot_menu/development_conventions.md).
13. **Git workshop** — Hands-on Git training for firmware contributors; open [git_workshop.md](doc/g4del_boot_menu/git_workshop.md).
14. **Glossary and entities** — Board entities, firmware terms, and keyword search map; open [glossary.md](doc/g4del_boot_menu/glossary.md).
15. **Diagrams and evidence** — PNG diagrams, visual cards, asset provenance, and screenshot limits; open [evidence_and_images.md](doc/g4del_boot_menu/evidence_and_images.md).
16. **Historical records** — Dated G4DEL captures, engineering timeline, problem ledger, OS/Kali traces, and old reports; open [doc/g4del/README.md](doc/g4del/README.md).
17. **Plan and progress** — Historical bring-up plan with an evidence-based checklist distinguishing source/build work from hardware verification; open [plan.md](doc/plan.md#progress-tracker).
18. **Dasharo repository build guide** — Ubuntu 22.04 dependencies, crossgcc, Dasharo coreboot/EDK2 checkout, and reaching `build/coreboot.rom`; open [dasharo_build_guide.md](doc/g4del_boot_menu/dasharo_build_guide.md).
19. **Coreboot stage source map** — Reset vector through OS-loader boundary, with separate short pages for each stage and related framebuffer/SMMSTORE/logo/DRAM concepts; open [doc/coreboot/README.md](doc/coreboot/README.md).

### Documentation delivery checklist

- [x] Generate PNG diagrams, the documentation map, and one visual summary card for every `doc/**/*.md` page — [evidence sections](doc/g4del_boot_menu/evidence_and_images.md#generated-documentation-pngs).
- [x] Update every documentation page and README index with PNGs, tables, source links, navigation, and change logs — [documentation index](doc/README.md).
- [x] Present the ordered `dasharo`-to-current change hierarchy and one-sentence section descriptions in this root README — [change hierarchy](#change-hierarchy-dasharo-to-current-code).
- [x] Validate Markdown links and anchors, table structure, PNG coverage, and `git diff --check` — [plan tracker](doc/plan.md#progress-tracker).
- [x] Keep the 127 coreboot count separate from the 31-commit paired EDK2 range and document the exact payload handoff boundary — [coreboot stage map](doc/coreboot/README.md).

### Documentation change log

| Date | Change | Links |
| --- | --- | --- |
| 2026-12-26 | Added the source-linked coreboot stage map under `doc/coreboot/`, including reset vector, bootblock, FSP-M/S, CBMEM/table, payload handoff, DXE, BDS, OS-loader boundary, framebuffer, SMMSTORE, logo, and DRAM terminology pages; synchronized the 127/31 revision-count wording and generated flow PNGs/cards. | [Coreboot stage map](doc/coreboot/README.md) |
| 2026-12-26 | Added FSP, GPT/MBR, ESP, G4DEL-vs-SPC741D8, and Dasharo-repository build pages with Ubuntu 22.04 dependencies and build snapshots, plus rendered coreboot/EDK2 pipeline flowcharts; refreshed EDK2 to `88fb535c9b`. | [FSP](doc/g4del_boot_menu/fsp.md), [GPT/MBR](doc/g4del_boot_menu/gpt_mbr.md), [ESP](doc/g4del_boot_menu/esp.md), [comparison](doc/g4del_boot_menu/g4del_vs_asrock_spc741d8.md), [Dasharo build](doc/g4del_boot_menu/dasharo_build_guide.md) |
| 2026-12-22 | Indexed every guide and concept page in the root README — BIOS inspection first, then the PI phases (SEC/PEI/DXE), HOB, firmware volume, EDK2 packages, ACPI, PCH, development conventions, Git workshop, and OS startup — and replaced dead contributing/upstream links with valid URLs. | [Firmware concept sections](#firmware-concept-sections), [Development conventions](doc/g4del_boot_menu/development_conventions.md) |
| 2026-12-20 | Added FMAP and Intel Flash Descriptor C structures, field offsets, observed map/master/strap values, and valid reference links. | [Flash layout](doc/g4del_boot_menu/board_fmd_and_flash_layout.md), [Flash Descriptor](doc/g4del_boot_menu/flash_descriptor.md) |
| 2026-12-20 | Merged the duplicate `board.fmd` guide into the existing flash-layout reference, preserving FMD syntax, exact offsets, the BIOS-region diagram, validation commands, and preservation/tooling policy. | [Flash layout](doc/g4del_boot_menu/board_fmd_and_flash_layout.md) |
| 2026-12-20 | Added eight separate firmware concept pages for UEFI concepts, menuconfig/parameter changes, CBMEM, Flash Descriptor, board.fmd, ME/CSE, SMMSTORE, and boot splash, with layout PNGs, source links, visual cards, and ordered navigation. | [UEFI concepts](doc/g4del_boot_menu/uefi_concepts.md), [menuconfig](doc/g4del_boot_menu/menuconfig.md), [CBMEM](doc/g4del_boot_menu/cbmem.md), [Flash Descriptor](doc/g4del_boot_menu/flash_descriptor.md), [board.fmd](doc/g4del_boot_menu/board_fmd_and_flash_layout.md), [ME/CSE](doc/g4del_boot_menu/me_cse.md), [SMMSTORE](doc/g4del_boot_menu/smmstore.md), [boot splash](doc/g4del_boot_menu/boot_splash.md) |
| 2026-12-19 | Added a categorized change-title summary for the coreboot and paired EDK2 ranges. | [Change-title summary](doc/g4del_boot_menu/commit_audit.md#change-title-summary) |
| 2026-12-19 | Added a build and inspection guide, linked the EDK2 custom-library/VGA example, and regenerated the build summary card. | [Build guide](doc/build.md), [visual card](doc/images/cards/build.png) |
| 2026-12-18 | Added the ordered `dasharo`-to-current change hierarchy, one-sentence documentation sections, and a checked documentation-delivery checklist to the root README. | [Change hierarchy](#change-hierarchy-dasharo-to-current-code) |
| 2026-12-18 | Added an evidence-based tick/progress tracker to the bring-up plan; source/build items are checked and hardware/readback items remain open. | [Plan](doc/plan.md#progress-tracker) |
| 2026-12-18 | Added PNG documentation map and visual summary cards for all `doc/**/*.md` pages, tables and navigation links across the documentation, and README change logs. | [Documentation map](doc/images/g4del-doc-map.png), [doc index](doc/README.md) |
| 2026-12-18 | `c6b6e7a198` expanded glossary, evidence/images, P01-P16 status, commit-body rationale, and power-isolation/tooling coverage. | [Commit](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c6b6e7a198b4ea25259cf6f229338af5bd4867fc) |
| 2026-12-17 | `67c29af5c1` created the current G4DEL boot-menu guide and complete 127-commit firmware audit. | [Commit](https://github.com/mahdi-sahebi/uefi_coreboot/commit/67c29af5c11912dbc5246a033c871f5b60a55bd9) |

Source code
-----------

All source code for coreboot is stored in git. It is downloaded with
the command:

`git clone https://review.coreboot.org/coreboot.git`.

Code reviews are done in [the project's Gerrit
instance](https://review.coreboot.org/).

The coreboot project also maintains a
[mirror](https://github.com/coreboot/coreboot) of the project on github.
This is read-only, as coreboot does not accept github pull requests,
but allows browsing and downloading the coreboot source, for example at
[the master branch](https://github.com/coreboot/coreboot/tree/master).

Payloads
--------

After the basic initialization of the hardware has been performed, any
desired "payload" can be started by coreboot.

See <https://doc.coreboot.org/payloads.html> for a list of some of
coreboot's supported payloads.


Supported Hardware
------------------

The coreboot project supports a wide range of architectures, chipsets,
devices, and mainboards. While not all of these are documented, you can
find some information in the [Architecture-specific
documentation](https://doc.coreboot.org/arch/index.html) or the
[SOC-specific documentation](https://doc.coreboot.org/soc/index.html).

For details about the specific mainboard devices that coreboot supports,
please consult the [Mainboard-specific
documentation](https://doc.coreboot.org/mainboard/index.html).


Releases
--------

Releases are currently done by coreboot every quarter. The
release archives contain the entire coreboot codebase from the time of
the release, along with any external submodules. The submodules
containing binaries are separated from the general release archives. All
of the packages required to build the coreboot toolchains are also kept
at coreboot.org in case the websites change, or those specific packages
become unavailable in the future.

All releases are available on the [coreboot
download](https://coreboot.org/downloads.html) page.

Please note that the coreboot releases are best considered as snapshots
of the codebase, and do not currently guarantee any sort of extra
stability.

Build Requirements and building coreboot
----------------------------------------

The coreboot build, associated utilities and payloads require many
additional tools and packages to build. The actual coreboot binary is
typically built using a coreboot-controlled toolchain to provide
reproducibility across various platforms. It is also possible, though
not recommended, to make it directly with your system toolchain.
Operating systems and distributions come with an unknown variety of
system tools and utilities installed. Because of this, it isn't
reasonable to list all the required packages to do a build, but the
documentation lists the requirements for a few different Linux
distributions.

To see the list of tools and libraries, along with a list of
instructions to get started building coreboot, go to the [Starting from
scratch](https://doc.coreboot.org/tutorial/part1.html) tutorial page.

That same page goes through how to use QEMU to boot the build and see
the output.


Website and Mailing List
------------------------

Further details on the project, as well as links to documentation and
more can be found on the coreboot website:

  <https://www.coreboot.org>

You can contact us directly on the coreboot mailing list:

  <https://doc.coreboot.org/community/forums.html>



Copyrights and Licenses
---------------------


### Uncopyrightable files

There are many files in the coreboot tree that we feel are not
copyrightable due to a lack of creative content.

"In order to qualify for copyright protection in the United States, a
work must satisfy the originality requirement, which has two parts. The
work must have “at least a modicum” of creativity, and it must be the
independent creation of its author."

  <https://guides.lib.umich.edu/copyrightbasics/copyrightability>

Similar terms apply to other locations.

These uncopyrightable files include:

- Empty files or files with only a comment explaining their existence.
  These may be required to exist as part of the build process but are
  not needed for the particular project.
- Configuration files either in binary or text form. Examples would be
  files such as .vbt files describing graphics configuration, .apcb
  files containing configuration parameters for AMD firmware binaries,
  and spd files as binary .spd or text \*spd\*.hex representing memory
  chip configuration.
- Machine-generated files containing version numbers, dates, hash
  values or other "non-creative" content.

As non-creative content, these files are in the public domain by
default.  As such, the coreboot project excludes them from the project's
general license even though they may be included in a final binary.

If there are questions or concerns about this policy, please get in
touch with the coreboot project via the mailing list.


### Copyrights

The copyright on coreboot is owned by quite a large number of individual
developers and companies. A list of companies and individuals with known
copyright claims is present at the top level of the coreboot source tree
in the 'AUTHORS' file. Please check the git history of each of the
source files for details.


### Licenses

Because of the way coreboot began, using a significant amount of source
code from the Linux kernel, it's licensed the same way as the Linux
Kernel, with GNU General Public License (GPL) Version 2. Individual
files are licensed under various licenses, though all are compatible
with GPLv2. The resulting coreboot image is licensed under the GPL,
version 2. All source files should have an SPDX license identifier at
the top for clarification.

Files under coreboot/Documentation/ are licensed under CC-BY 4.0 terms.
As an exception, files under Documentation/ with a history older than
2017-05-24 might be under different licenses.

Files in the coreboot/src/commonlib/bsd directory are all licensed with
the BSD-3-clause license.  Many are also dual-licensed GPL-2.0-only or
GPL-2.0-or-later.  These files are intended to be shared with libpayload
or other BSD licensed projects.

The libpayload project contained in coreboot/payloads/libpayload may be
licensed as BSD or GPL, depending on the code pulled in during the build
process. All GPL source code should be excluded unless the Kconfig
option to include it is set.


The Software Freedom Conservancy
--------------------------------

Since 2017, coreboot has been a member of [The Software Freedom
Conservancy](https://sfconservancy.org/), a nonprofit organization
devoted to ethical technology and driving initiatives to make technology
more inclusive. The conservancy acts as coreboot's fiscal sponsor and
legal advisor.
