# Complete commit audit

![Visual table of contents for Complete commit audit](../images/cards/g4del_boot_menu-commit_audit.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This audit covers every firmware commit in the coreboot range through
`aa5a13cfeb`:

- Repository: `/home/uefi/workspace/uefi_coreboot`
- Merge base of `dasharo` and the documentation branch:
  `f1306aef2b17fd2d2e9fec0024b0b4812309767a`
- First firmware commit:
  `7c16974602ba86b18ba4bf767b2b37b64b5d95bf`
- Firmware cutoff:
  `aa5a13cfebf51b124cb66c553e3ffbc0c3429bef`
- **127 firmware commits** total, **9 merges**, sorted by author date. The 105
  commits of `7c16974602..8abea92b96` are entries 2–106;
  `8abea92b96..aa5a13cfeb` adds entries 107–127.

Documentation-only commits are excluded. `67c29af5c1` created this
`doc/g4del_boot_menu/` directory after the firmware cutoff; at that commit,
`git rev-list --count dasharo..HEAD` was 128 because it counted 127 firmware
commits plus `67c29af5c1`. Later documentation commits likewise do not change
the firmware index. Each firmware commit appears exactly once below. Merge
commits are counted once and marked *(merge)*. A linked short hash opens the
full GitHub commit URL; the full hash appears in that URL. Category
dispositions describe the evidence level, not an on-board result.

## Category summary

| Category | Count | Typical scope | Default disposition |
| --- | ---: | --- | --- |
| Build/config foundation | 18 | Board/EDK2 config, host build fixes, cleanup | Build/config change; no runtime result. |
| Docs & tests | 35 | Reports, history, conventions, validator tests | Records evidence or static checks; no runtime change. |
| Serial/SOL | 15 | UART routing, dual-UART debug, SOL strings | Serial/SOL source/config; board capture still required. |
| Graphics/USB/UI | 10 | Linear framebuffer, splash, VGA/USB config | Graphics/USB/UI change; visible behavior/input unverified. |
| Flash/provenance | 11 | FMAP, descriptor/blob preservation, image tools | Flash/provenance tooling or layout; validate exact image. |
| Platform/OS diagnostics & fixes | 10 | Version/logging, VT-d, OS-handoff diagnostics, default overlay | Diagnostic or source fix; hardware confirmation pending. |
| Payload integration | 28 | EDK2 repository/branch/revision pins and merges | Payload pin/wiring/merge; does not prove runtime behavior. |
| **Total** | **127** | | |

## Key review notes

- **Project baseline/config (entry 1):** `7c16974602` is a baseline entry
  disabling capsule updates in an ASRock configuration; it is not a G4DEL
  feature. The board-specific implementation starts later in the range.
- **First board/flash registration:** `ea54e520f5` registers the G4DEL target
  and 64 MiB layout. `5336bacb05` adds factory-region preservation support;
  `45a926bece` supplies the tracked ASRock SPC741D8 descriptor/ME/GbE blobs;
  the exact region policy is documented in
  [board_fmd_and_flash_layout.md](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md).
- **Serial/SOL corrections:** `112ed6ccd0` changes the AST2600 SuperIO path
  from `0x4e` to `0x2e`; later entries `93faf3970e` through `ea54e520f5`
  align SPC741D8/G4DEL SOL routing. The final bootblock (`aa5a13cfeb`) keeps
  the `0x2e` SuperIO port, enables COM1/COM2, and uses SUART1 at `0x2f8`.
- **Build prerequisite fixes:** `0617cfac40` selects `python3` for the FSP
  split tool; `2efa43b42b` accepts Pillow for logo conversion;
  `7e0ea4b876` replaces a machine-local EDK2 submodule URL. `acf87303ec`
  restores a buildable G4DEL configuration after integration.
- **Large cleanup:** `ee72965d78` removes large tracked build artifacts and
  restores a reproducible build tree; it is not a runtime feature.
- **Framebuffer and splash:** `1924a990cf`, `0ce10710fb`, `d7f2559bd3`,
  `b72855dde2`, and `1e82c16b14` establish the linear-framebuffer export and
  splash build path. The default USB diagnostic overlay added around
  `5aae221609` is disabled by `aa5a13cfeb`; linear graphics remains enabled.
- **Version banner:** `6218830f6a` / `672c88d7a1` add the G4DEL version
  banner; `559342bf24` makes its date reproducible.
- **OS diagnostics and VT-d:** `a563369428` adds the OS startup diagnostic
  configuration; `11ab134819` adds the ACPI domain-map log;
  `5e52d84265` removes missing-device VT-d assertions in ACPI generation.
  The paired EDK2 low-memory/EBS changes are in the appendix and remain
  subject to hardware confirmation.
- **Merges:** entries 85–91, 94, and 125 are the nine merge commits. They are
  counted once under Payload integration.
- **Final integration:** `d152dd9bbf` changes the payload branch to
  `origin/feature/boot-menu`; `aa5a13cfeb` removes the G4DEL default USB
  diagnostic build flag while retaining linear graphics.

## Commit-body rationale appendix

Commit messages with more than a subject add investigation intent or capture
boundaries. They remain source/build/documentation evidence unless paired with
a named board capture.

| Commit(s) | Body note and disposition |
| --- | --- |
| `217e425241` | Adds device-init, table-generation, payload-loading, and EDK2-jump checkpoints; reports payload validation/load failures; preserves local EDK2 edits. Recorded validation used a complete coreboot build with EDK2 serial diagnostics from `912f818124` and marker-string checks; not a board result. |
| `9a5a6de814` | Adds G4DEL ACPI/FSP tracing so the board description and FSP handoff are recorded during bring-up. |
| `8883575ce8` | Routes early boot stages through SOL to observe the DXE handoff. |
| `ea54e520f5` | Exposes the two-socket G4DEL target and factory flash map so the payload builds for the correct board. |
| `5336bacb05` | Keeps board-specific flash regions available while constructing a G4DEL image. |
| `22b99b6b20` | Selects the paired DXE branch and passes G4DEL serial settings to the payload build. |
| `5aae221609` | Passes the G4DEL USB diagnostic option to the paired USB branch. |
| `3dec2d9337` | Sets the processor-count PCD for the single-core USB Shell investigation; the commit body does not identify the exact PCD symbol or establish the production CPU count. |
| `0785975a61` | Pairs the coreboot test branch with the EDK2 USB pool fix; the recorded boot showed repeated assertions while USB inventory ran, and Kali/Ubuntu observations need a controlled retest. |
| `559342bf24` | Replaces `__DATE__`, which failed `-Werror=date-time`, with the generated coreboot build timestamp; the banner date follows ROM metadata. |
| `2dfd7da899` | The paired USB fix branch was renamed to `fix/usb`; update board configuration and guidance to match. |
| `0e5e7c10ca` | Replaces the local summary with shared development conventions; documentation-only. |
| `30fddd3425`, `dd53c160db`, `c7cd7ce13a` | Preserve the observed boot sequence, factory layout, DXE/preboot findings, and historical branch mapping; documentation-only. |
| `2570e212c6` | Adds repeatable factory-BIOS and stock-image inspection tooling. |
| `7031643a12` | Records SPI activity needed to diagnose the integrated firmware path. |
| `6218830f6a`, `e6f9f3bf8f` | Add startup version diagnostics and controlled power-isolation image variants. |
| `d152dd9bbf` | Points the EDK2 payload at `origin/feature/boot-menu` so the timed boot-device list is included. |
| `aa5a13cfeb` | Disables the G4DEL USB diagnostic overlay by default while retaining linear graphics. |

Merges carry branch names (`Feature/payload`, `Feature/dxe`,
`Feature/usb`, `Feature/graphics`, `Feature/inspection`,
`Feature/integration`, `Fix/usb`, `Fix/os startup`). They record integration
history, not standalone runtime validation.

## Change-title summary

This grouped index lists the non-merge subjects in the 127-commit coreboot firmware range and the 30 non-merge titles in the paired EDK2 range. Grouping follows the subject wording and is a navigation aid only; the commit-body notes and [all-commit table](#all-127-commits) remain the evidence reference. Documentation-only commits after `aa5a13cfeb` are excluded from the firmware count.

### Fixes and corrections

**coreboot (27)**

- 2026-08-29 [`112ed6ccd0`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/112ed6ccd0f79a2d7fca9e31970261604daf8669) — [FIX] SOL and serial are enabled in the coreboot
- 2026-09-19 [`f6dacffd6a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/f6dacffd6a3178062262502841264c49e354f089) — [FIX] Branch name of edk2-platoforms is modfied
- 2026-09-28 [`fb152bc0aa`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/fb152bc0aac3d966e1f0dae92521004e2232a78c) — [FIX] Payload's branch is updated
- 2026-10-02 [`f9244fab1d`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/f9244fab1d9b52297d5ed8d216312c6153770551) — [FIX] EDK2_DUAL_SERIAL_DEBUG is set on
- 2026-10-02 [`b91c5a6869`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b91c5a6869192c582b5bbe226fa2795901385e81) — [FIX] Propagate dual UART diagnostics to test coreboot
- 2026-10-04 [`43e87f22ce`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/43e87f22ce1f3cb901507fab60ed6f883163a8f6) — [FIX] Enable G4DEL FSP HOB diagnostics
- 2026-10-04 [`b765f82423`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b765f82423f2d18d9c91d55ba7f71fd52d98d93e) — [FIX] Align G4DEL EDK2 payload configuration
- 2026-10-05 [`638c80b002`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/638c80b002dc8d15481fd8e226903c22fc857faa) — [FIX] EDK2 VGA initialized
- 2026-10-05 [`72cf2361f9`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/72cf2361f999c1201174c814967c7513949e9ae5) — [FIX] Update coreboot configuration
- 2026-10-13 [`dbd04c95f8`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/dbd04c95f8955a730361970743adac61b338a682) — [FIX] Path of blobs is modified
- 2026-10-14 [`1bae645341`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/1bae645341ab328f93375a6a362f6be6796a2186) — Restore reference VGA payload build
- 2026-10-14 [`1fd7233174`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/1fd7233174289cccf73735d0fc2411193ab77031) — Restore SPC741D8 VGA and SUART1 diagnostics
- 2026-10-18 [`93faf3970e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/93faf3970e1a5caed47f17baf0d5762940e3708c) — Align SPC741D8 SOL routing and select serial EDK2 payload
- 2026-10-19 [`aa70e0be0e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/aa70e0be0e43ce8b7010d83521e48627d35fe995) — asrock/spc741d8: clean up bootblock UART initialization
- 2026-10-20 [`ea4d356f2c`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ea4d356f2cb6cdec51d1434b3374643c2c59f405) — asrock/spc741d8: restore captured SUART1 SOL route
- 2026-10-20 [`d32d63c4a2`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/d32d63c4a20171ff647d39a8c9888f19958ec1de) — Restore SUART2 SOL setup and pin VGA mirroring EDK2 payload
- 2026-11-02 [`559342bf24`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/559342bf2478ae4190a9bc5dc6c216fa67ffb445) — [FIX] Use reproducible date in G4DEL banner
- 2026-11-03 [`2dfd7da899`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/2dfd7da89975afba7bdf4aa57024c21a0690becb) — [UPDATE] Select renamed EDK2 USB fix branch
- 2026-11-10 [`0617cfac40`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0617cfac406bfaf2f363d94927010219f8526cc4) — [FIX] Run FSP split tool with Python 3
- 2026-11-11 [`2efa43b42b`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/2efa43b42be19abaaae702f3f259ed7895063c1d) — [FIX] Accept Pillow for EDK2 logo conversion
- 2026-11-14 [`acf87303ec`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/acf87303ec60f928076637cd07d1fb58120f50cb) — Restore buildable G4DEL firmware configuration
- 2026-11-14 [`405b346859`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/405b3468594ce8a45ddd956eb7a2888f5a7ba8ef) — [UPDATE] EDK2 branch name is set on gooxie-g4del
- 2026-11-14 [`e64f75b92a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e64f75b92aaab48c347becc5f35ea4b9736db65b) — Match backup origin-fix-usb tree
- 2026-11-16 [`253bdcd0bf`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/253bdcd0bf46250237f56930d6f05bfd20d9bbfc) — Keep G4DEL report branch status current
- 2026-11-16 [`e62de5e044`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e62de5e044a1464afa503e3b72b4cf6a064fad79) — Clarify G4DEL trace evidence and publication status
- 2026-11-17 [`5e52d84265`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/5e52d8426503d17fb30e55bae27c3f6bb238d90c) — Fix missing Xeon-SP VT-d ACPI devices
- 2026-12-15 [`aa5a13cfeb`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/aa5a13cfebf51b124cb66c553e3ffbc0c3429bef) — payloads/edk2: Disable G4DEL USB diagnostics by default

**Paired EDK2 (9)**

- 2026-11-17 [`e606437817`](https://github.com/mahdi-sahebi/uefi_edk2/commit/e606437817b263d7e2a64374f6f7e63ef83f14cd) — Clarify ExitBootServices success checkpoint
- 2026-11-21 [`9358611ca7`](https://github.com/mahdi-sahebi/uefi_edk2/commit/9358611ca707cd2400fcba736892ea5a202b1e93) — Skip framebuffer logs until backup is saved
- 2026-11-21 [`ca2b1c87f4`](https://github.com/mahdi-sahebi/uefi_edk2/commit/ca2b1c87f4f31b08938c05c6d2b39762e0161a1b) — Restore framebuffer diagnostics after OS handoff
- 2026-11-23 [`a80b1ae6d2`](https://github.com/mahdi-sahebi/uefi_edk2/commit/a80b1ae6d20580a87bace36ee3059201cfb4b40b) — Stop mirroring VGA redraws to serial
- 2026-11-26 [`a7c45bf5ee`](https://github.com/mahdi-sahebi/uefi_edk2/commit/a7c45bf5ee10187b55f1947779fe91adfdbd1a4c) — Use unsigned bounds check for EBS memory types
- 2026-12-15 [`58cb42693b`](https://github.com/mahdi-sahebi/uefi_edk2/commit/58cb42693b16153e92f3576b32589ac2c497e62b) — FrontPage: Skip FV applications when booting first device
- 2026-12-16 [`9bdc3d3fd0`](https://github.com/mahdi-sahebi/uefi_edk2/commit/9bdc3d3fd09cb8842249185761ad7d1474aa6b8a) — Boot front page by default; make menu keys robust
- 2026-12-17 [`0a2805f51b`](https://github.com/mahdi-sahebi/uefi_edk2/commit/0a2805f51bead99781a86133c398061cf9c12413) — BootManagerMenu: Remove obsolete boot-list helpers
- 2026-12-22 [`88fb535c9b`](https://github.com/mahdi-sahebi/uefi_edk2/commit/88fb535c9b771ddcd826fba5d788a4d14b1be707) — Boot menu: Remove F11 front page and fix FV app display

### Features and diagnostics

**coreboot (16)**

- 2026-08-30 [`b7a99799c8`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b7a99799c864fbcb890608ff9f6e52bc2eef77de) — [FEAT] SMMTORE, SI_BIOS regions are added into the flahs layout
- 2026-08-30 [`b34c4cd095`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b34c4cd0957209460cec05bbae08a5d739b40c68) — [FEATURE] SPI flash is enabled
- 2026-09-29 [`6e0f90e951`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/6e0f90e9513fcf64563585668dd379600ef18aab) — Add GX payload handoff serial and VGA markers
- 2026-10-17 [`a1a2d2c802`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a1a2d2c802c59026b6dd0e62e9b7b583ef443bef) — Use local SPC741D8 firmware blobs
- 2026-11-02 [`1e82c16b14`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/1e82c16b1497cd6cda5f09498be7a015f8fb1e0f) — [UPDATE] Enable G4DEL splash and framebuffer
- 2026-11-02 [`d7f2559bd3`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/d7f2559bd3037f17487040eac658ec0a6cdfd675) — [ADD] Package G4DEL splash image
- 2026-11-02 [`0ce10710fb`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0ce10710fbda23afbf5cfad4de2b18452de8b066) — [FEAT] Export G4DEL framebuffer to EDK2
- 2026-11-02 [`1924a990cf`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/1924a990cfad5e44046656ef7d0f9a13a127dc52) — [FEAT] Initialize G4DEL linear framebuffer
- 2026-11-02 [`5aae221609`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/5aae221609e532f8da8223e10a415c1206c58a24) — [FEAT] Enable G4DEL USB diagnostics
- 2026-11-02 [`22b99b6b20`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/22b99b6b20bb495a9315ba01b6d28b99a464ec9d) — [FEAT] Configure G4DEL DXE serial payload
- 2026-11-02 [`5336bacb05`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/5336bacb05c134e655e0c7d416aa44f96ce9b496) — [UPDATE] Preserve G4DEL factory flash regions
- 2026-11-02 [`9a5a6de814`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/9a5a6de814a02d046350ce4a6a711bcb05141e7d) — [FEAT] Add G4DEL ACPI and FSP tracing
- 2026-11-02 [`8883575ce8`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/8883575ce8df667e4aabd461b5a08f0052cb58af) — [FEAT] Route early boot through SOL console
- 2026-11-11 [`45a926bece`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/45a926bece48a4a6398c81a057c81a6746a1da92) — Build G4DEL image from tracked ASRock firmware regions
- 2026-11-14 [`a563369428`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a56336942815b90cdddc055c235f71ad44f411a1) — Add G4DEL OS startup diagnostics
- 2026-11-14 [`672c88d7a1`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/672c88d7a17f5967e964fa509de09a9b891e454a) — Add G4DEL firmware version banner

**Paired EDK2 (15)**

- 2026-11-14 [`2ebcc016ac`](https://github.com/mahdi-sahebi/uefi_edk2/commit/2ebcc016acbcb016a590c66782e73726d054d826) — Add OS startup handoff diagnostics
- 2026-11-14 [`58fd58e38d`](https://github.com/mahdi-sahebi/uefi_edk2/commit/58fd58e38df4380ed6aa242e1f3a51d8b87f9e56) — Add G4DEL version banner
- 2026-11-22 [`02abfe2d0e`](https://github.com/mahdi-sahebi/uefi_edk2/commit/02abfe2d0e9a8ba1da1d2ae28ed89b9cb0e184ed) — Add detailed preboot HOB diagnostics
- 2026-11-22 [`e4e189b4e6`](https://github.com/mahdi-sahebi/uefi_edk2/commit/e4e189b4e6ce9ce177e1535aa69b8077ad2c1c9c) — Add G4DEL preboot diagnostics
- 2026-11-23 [`51bd8479f3`](https://github.com/mahdi-sahebi/uefi_edk2/commit/51bd8479f3fa5cf018dfcead4c9b71ab82146163) — Show OS image entry diagnostics on VGA
- 2026-11-23 [`a92332cca2`](https://github.com/mahdi-sahebi/uefi_edk2/commit/a92332cca223a68e1745fc353fd1bbc957268115) — Add boot trace and document Linux handoff boundary
- 2026-11-26 [`78829e6c6a`](https://github.com/mahdi-sahebi/uefi_edk2/commit/78829e6c6a09846238d3d162df14c50c52684e07) — Add EBS handoff diagnostics
- 2026-12-08 [`3164a9ddbb`](https://github.com/mahdi-sahebi/uefi_edk2/commit/3164a9ddbbd324b4e36f1b5976d2b343b3d29ae2) — Expose tested low memory to DXE
- 2026-12-15 [`208f329acb`](https://github.com/mahdi-sahebi/uefi_edk2/commit/208f329acbcd6904a652e3d32fb6d88b9dbc5bf6) — BootManagerMenu: Highlight first device and show zero countdown
- 2026-12-15 [`9cf0cdd67a`](https://github.com/mahdi-sahebi/uefi_edk2/commit/9cf0cdd67a6531223a1f72f69a27c27393a649a8) — Boot device list by default with 10 second timeout
- 2026-12-15 [`c201d1191e`](https://github.com/mahdi-sahebi/uefi_edk2/commit/c201d1191ec38224ab1c8a33b3c51c19632580f4) — Add Dasharo boot front page and key bindings
- 2026-12-15 [`f610b27de5`](https://github.com/mahdi-sahebi/uefi_edk2/commit/f610b27de5606fa19d848b843eacd7265fb0614e) — Add timed boot device selection menu
- 2026-12-16 [`45ac21f935`](https://github.com/mahdi-sahebi/uefi_edk2/commit/45ac21f935547065f0645c0c38f66d78d77c652b) — Boot device list by default with Shell and power shortcuts
- 2026-12-16 [`b829ee7ded`](https://github.com/mahdi-sahebi/uefi_edk2/commit/b829ee7ded0e991c96bc9e257d28377180adb69c) — FrontPage: Show F2 setup key alias
- 2026-12-17 [`af8f0175a9`](https://github.com/mahdi-sahebi/uefi_edk2/commit/af8f0175a95783f64322ad3787ad45e3558b47e2) — FrontPage: Add F3 Shell shortcut

### Changes, configuration, integration, and documentation

**coreboot (75)**

- 2026-08-11 [`7c16974602`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7c16974602ba86b18ba4bf767b2b37b64b5d95bf) — configs/config.asrock_turind8ud_uefi: disable capsule updates
- 2026-08-18 [`f7d5a4af41`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/f7d5a4af41c0c00775d885e88096ce41a6acaad4) — VGA output is added
- 2026-08-19 [`bc2572b196`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/bc2572b196923d3ca1944ad129fd51039c868f85) — Serial is enabled
- 2026-08-20 [`c07c5d4081`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c07c5d4081b905a0a26e75edbfd49dcae339cffb) — [LOG] Add SOL logs
- 2026-08-22 [`e6bc3e0f17`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e6bc3e0f177e748364a7b87ea44910ba3e886321) — Use DEBUG build of EDKII
- 2026-08-22 [`9b8a841689`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/9b8a841689df86b94c8b7025e0cd515bdab0d8b4) — [ADD] EDK2 Platforms is enabled
- 2026-08-24 [`39222408ac`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/39222408ac87e4bc42d2cf0559f541b8e361d30f) — [UPDATE] EDK II is added as payload
- 2026-08-29 [`a5c9e185eb`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a5c9e185eb4f3379161a698d48657045c2347cfb) — [ADD] Config files updated for asrock
- 2026-08-30 [`7ec684fe47`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7ec684fe47e8a82ed2f38f251dddee51972dbf46) — [ADD] Flash descriptor, me and gbe binary files are added
- 2026-08-30 [`e6632ebab1`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e6632ebab19a668c0bc89fd40eedd577356ddc6a) — [DOC] Log files of tests are added
- 2026-08-30 [`cd6d15d4d3`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/cd6d15d4d3ed8ba0896fd5d7f3ae138da95c86ce) — [UPDATE] Verbose flags are enaled for debugging
- 2026-08-30 [`6b4e448384`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/6b4e448384e7f81c567333393bf95bb29bbe1758) — [UPDATE] Stack size is increased
- 2026-09-02 [`d8a7b52f45`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/d8a7b52f45cef967889c74b3e6e2f3502b9d5607) — [ADD] Doc of crossgcc is added
- 2026-09-15 [`7e96d53c1c`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7e96d53c1cfc78897a4d9bf7313364e548bf9d22) — [UPDATE] EDK2 repository is set to uefi_edk2
- 2026-09-16 [`ba573e8a0e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ba573e8a0ea8124a34e3770f241a4dbc5038f6aa) — [ADD] Crossgcc files are tracked
- 2026-09-21 [`3ab3f320d1`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/3ab3f320d1d688f742745d5d8c1544453f53cf21) — [UPDATE] Logs of dispatcher are updated
- 2026-10-02 [`c7bd97c451`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c7bd97c4512de093b8f48854e708a69362bb8bb5) — Configure G4DEL EDK2 dual-UART diagnostics
- 2026-10-05 [`fe5974941f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/fe5974941f32665441195bbfe7e537a1189de322) — Instrument G4DEL EDK2 bring-up
- 2026-10-05 [`4c4530fc9e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/4c4530fc9ec272273826728ac516ed544e183e4c) — Synchronize coreboot build configuration
- 2026-10-05 [`164769ec48`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/164769ec482f9f6c1b147f391897e68532cee295) — [UPDATE] Payload config is resoted
- 2026-10-06 [`4a14bb28ef`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/4a14bb28ef307a99304d6802bef5f8d06b94fb1b) — Use feature/log ignore rules
- 2026-10-06 [`c5c7b583ae`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c5c7b583aebcc69a3361f4e537f4c6d60a620a2d) — Document VGA failure and enable build ignore
- 2026-10-14 [`fa8784dc92`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/fa8784dc9223f536127d2a1af29e37ef87e77036) — Select EDK2 feature/vga payload branch
- 2026-10-14 [`ab374a625e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ab374a625e853343bfa2be0d82dd39fc64bebd9a) — Pin rebased EDK2 VGA revision
- 2026-10-14 [`0d335f326f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0d335f326f3b00ae072e275446f7bab125c38731) — Align EDK2 graphical VGA payload configuration
- 2026-10-16 [`ee72965d78`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ee72965d78ab1ce838d818b035ce68136641e8ff) — Reproduce VGA firmware without large build artifacts
- 2026-10-19 [`217e425241`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/217e4252416a27a0eaa6e1d28c840f157c5ce159) — asrock/spc741d8: trace boot stages and EDK2 payload handoff
- 2026-10-20 [`fc85dbc938`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/fc85dbc938f7033ffa48bb1fba7ffce0d61ee18d) — Enable AST2600 eSPI SOL and EDK2 serial redirection
- 2026-11-02 [`0785975a61`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0785975a61ac3dd1e8bd3eb59869e3a1d22110bb) — [UPDATE] Select fixed EDK2 USB inventory
- 2026-11-02 [`0fcf74a34d`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0fcf74a34d021b4cb49be2eb307b526d750b4cc3) — [UPDATE] Select EDK2 integration branch
- 2026-11-02 [`e6f9f3bf8f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e6f9f3bf8fd699e8183def111dae8d44b05382dd) — [ADD] Add G4DEL power isolation ROM generator
- 2026-11-02 [`6218830f6a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/6218830f6a59c3840af787fc8be7313fb103ca1d) — [ADD] Add G4DEL firmware version banner
- 2026-11-02 [`7031643a12`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7031643a12485702625b3333ec6eced46861d13c) — [UPDATE] Trace G4DEL SPI flash operations
- 2026-11-02 [`f37d2e1022`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/f37d2e102289e3d7fc3f7d95e144286fcb19b509) — [UPDATE] Select EDK2 inspection branch
- 2026-11-02 [`c7cd7ce13a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c7cd7ce13a1c0983594036076c074bb9f67636d9) — [DOC] Preserve analysis and branch history
- 2026-11-02 [`dd53c160db`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/dd53c160db650636737cd5a2c66b262b2a9a4d8a) — [DOC] Record DXE and preboot findings
- 2026-11-02 [`30fddd3425`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/30fddd3425e836006b1b8afdc3697aed0d418cbc) — [DOC] Record G4DEL boot flow and flash map
- 2026-11-02 [`2570e212c6`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/2570e212c6b0de019f8be9a1e1a69c0e5bb1622d) — [ADD] Add factory image inspection tools
- 2026-11-02 [`b0ddc85f45`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b0ddc85f45d95dbb8a7f81e6bb74704976230c88) — [UPDATE] Select EDK2 graphics branch
- 2026-11-02 [`b72855dde2`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b72855dde2898971105d705698a636ac50d951bf) — [UPDATE] Pass framebuffer settings to EDK2
- 2026-11-02 [`573c1dedfd`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/573c1dedfd06a9d786d25ffc18f357f28bf0b4ac) — [UPDATE] Select EDK2 USB board configuration
- 2026-11-02 [`3e785f80b8`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/3e785f80b8504fc4e52a7c44955ba59fe205df87) — [UPDATE] Select EDK2 USB branch locally
- 2026-11-02 [`3dec2d9337`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/3dec2d93372f97c2dc5125a79e0a3fb199007db9) — [UPDATE] Limit USB Shell diagnostics to BSP
- 2026-11-02 [`ea54e520f5`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ea54e520f575eb7a3b157379be6d5fdc4d20f5ca) — [ADD] Register G4DEL board and flash layout
- 2026-11-02 [`0e5e7c10ca`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0e5e7c10cad7a4863cbe5df95cfbf99fec9eea6d) — [DOC] Add development conventions
- 2026-11-08 [`aedceea14f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/aedceea14fed2701ee81d854fbddeaac2ff12939) — [UPDATE] Pin merged EDK2 integration revision
- 2026-11-10 [`716e6a9561`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/716e6a9561417dc11c05aa830bf9622018661f79) — [UPDATE] Select G4DEL EDK2 payload branch
- 2026-11-11 [`7e0ea4b876`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7e0ea4b876e28809837f94754a32d157c1005f48) — Use portable EDK2 submodule URL
- 2026-11-14 [`441ff211d8`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/441ff211d843ec8331a046709c4f174da86b8e8d) — Apply final payload merge resolution
- 2026-11-15 [`824cb4a4ff`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/824cb4a4ffe4a17f881452f75ff8c1db8e68f0af) — Document Shell boot diagnostics
- 2026-11-16 [`38e6f920b2`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/38e6f920b24a03c2143000efedd692a43e308a51) — Document G4DEL firmware history and diagnostics
- 2026-11-16 [`474bbeb923`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/474bbeb92375472d06fefdf8d07140852213d82d) — Document current G4DEL Kali handoff trace
- 2026-11-17 [`8abea92b96`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/8abea92b9663bffe84bd962344d9acf13f92a146) — Document expanded OS startup trace and upstream findings
- 2026-11-17 [`3adf1ca970`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/3adf1ca97003900d3a3be357d1e052c385b8cb09) — Document latest G4DEL boot captures
- 2026-11-17 [`44a4d28ede`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/44a4d28ede008b2437c510c05e6541c17a93fc32) — Record current G4DEL diagnostic revisions
- 2026-11-17 [`11ab134819`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/11ab134819afe08493570794397992ab68e82652) — Improve G4DEL OS startup diagnostics and findings
- 2026-11-21 [`c84a52b957`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c84a52b95776e5bed5b431b2cc33ab7a5135ca6a) — Document framebuffer backup failure and fix
- 2026-11-21 [`a5416e940a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a5416e940a4e0e802d3358ba96792894e00b60ad) — Document November 21 serial and VGA evidence
- 2026-11-21 [`bca194b58d`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/bca194b58d7ccb8810f16877386ae0536a6bdc4a) — Document complete G4DEL history through current tip
- 2026-11-22 [`5825bcb011`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/5825bcb01108e0eee69dc2a3f92e066fec674565) — Document latest G4DEL preboot capture
- 2026-11-22 [`1fa0eebd7f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/1fa0eebd7ffbcd5e5e41800e84e919ad67fbcf63) — Test detailed HOB diagnostic results
- 2026-11-22 [`a1ccc7a194`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a1ccc7a194edd02b94076e0ecb26ef1de77bbf51) — Document G4DEL boot diagnostics and add validators test
- 2026-11-23 [`7b569e4834`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7b569e48341c029de3db120951f7358b87fb8b63) — Document reviewed G4DEL serial and VGA captures
- 2026-11-23 [`417f37fb47`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/417f37fb47dbf7bac600bdf5844f481a0d9befb5) — Document G4DEL serial-first capture findings
- 2026-11-23 [`04d4682674`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/04d468267456818920c1e72421268df1fa4d6db2) — Document OS image entry diagnostics
- 2026-11-23 [`3f750d5a8a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/3f750d5a8a1f182e130fcdf53b541f6768251487) — Document expanded ExitBootServices trace
- 2026-11-23 [`9ed2e14e1f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/9ed2e14e1ff5baae946ce318698075793a222d80) — Document Linux handoff capture findings
- 2026-11-24 [`e8373ee6ea`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e8373ee6ea7e094ba47f197061e06924083bb10b) — Document G4DEL November 24 boot capture
- 2026-11-26 [`5bd6c25990`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/5bd6c25990d1bcda8f5e518fe6d82557201077ff) — Record EBS memory type fix and build evidence
- 2026-11-26 [`a4b7471345`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a4b7471345e978049d857b9aa718d9a8e68fa08c) — Document Kali boot diagnostics findings
- 2026-11-28 [`8c840ce6dc`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/8c840ce6dca64f11c4daf70de480e6d9af7709bb) — Document duplicate Kali boot capture status
- 2026-12-08 [`e3de8cd0be`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e3de8cd0bee128f98d0529c8f1f4c3206c93cf01) — Document Kali low-memory trampoline failure
- 2026-12-09 [`9a98eea30e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/9a98eea30ed99c3e5725393cd55c38b8bfbf29a7) — [DOC] Docs of boot trace are updated
- 2026-12-13 [`ce6753645a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ce6753645a0e31c3bc989854bd4a416e9b1dd8fa) — [UPDATE] UEFI_EDK2 is updated on gooxie-g4del
- 2026-12-15 [`d152dd9bbf`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/d152dd9bbf5a2a650699a0395adfc53b2afe90d3) — [UPDATE] Point EDK2 payload to feature/boot-menu

**Paired EDK2 (6)**

- 2026-11-15 [`1503285e20`](https://github.com/mahdi-sahebi/uefi_edk2/commit/1503285e20cca53c011c0de0991521f20473fc87) — Trace shell-launched EFI application boots
- 2026-11-16 [`f285869ec0`](https://github.com/mahdi-sahebi/uefi_edk2/commit/f285869ec015115655e1fb6746bebdfa2a6ff85b) — Log readable EFI image path at OS handoff
- 2026-11-17 [`5aa16e0dfc`](https://github.com/mahdi-sahebi/uefi_edk2/commit/5aa16e0dfc7e2c86ca8c575b7ce93ca667d4641a) — Improve Shell-launched OS boot tracing
- 2026-11-22 [`a08bf2bd30`](https://github.com/mahdi-sahebi/uefi_edk2/commit/a08bf2bd30f90f21c7740950cec55341637411b3) — Log G4DEL HOB diagnostics directly to UART
- 2026-11-23 [`06ce8c2a1c`](https://github.com/mahdi-sahebi/uefi_edk2/commit/06ce8c2a1ce7df08676b1d6f3ea6a8f164ae2c57) — Trace ExitBootServices cleanup to Linux handoff
- 2026-11-25 [`c1b8d43ad6`](https://github.com/mahdi-sahebi/uefi_edk2/commit/c1b8d43ad60d03c00ad456e374ffbd10c7a16bf5) — Guard DXE VGA diagnostics across OS handoff

## All 127 commits

| # | Author date | Commit | Category | Subject | Disposition / evidence |
| ---: | --- | --- | --- | --- | --- |
| 1 | 2026-08-11 | [`7c16974602`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7c16974602ba86b18ba4bf767b2b37b64b5d95bf) | Build/config foundation | configs/config.asrock_turind8ud_uefi: disable capsule updates | Disables capsule updates in unrelated ASRock config; baseline entry. |
| 2 | 2026-08-18 | [`f7d5a4af41`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/f7d5a4af41c0c00775d885e88096ce41a6acaad4) | Docs & tests | VGA output is added | Records evidence or static checks; no runtime change. |
| 3 | 2026-08-19 | [`bc2572b196`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/bc2572b196923d3ca1944ad129fd51039c868f85) | Serial/SOL | Serial is enabled | Serial/SOL source/config; board capture still required. |
| 4 | 2026-08-20 | [`c07c5d4081`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c07c5d4081b905a0a26e75edbfd49dcae339cffb) | Docs & tests | [LOG] Add SOL logs | Records evidence or static checks; no runtime change. |
| 5 | 2026-08-22 | [`9b8a841689`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/9b8a841689df86b94c8b7025e0cd515bdab0d8b4) | Build/config foundation | [ADD] EDK2 Platforms is enabled | Build/config change; no runtime result. |
| 6 | 2026-08-22 | [`e6bc3e0f17`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e6bc3e0f177e748364a7b87ea44910ba3e886321) | Build/config foundation | Use DEBUG build of EDKII | Build/config change; no runtime result. |
| 7 | 2026-08-24 | [`39222408ac`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/39222408ac87e4bc42d2cf0559f541b8e361d30f) | Build/config foundation | [UPDATE] EDK II is added as payload | Build/config change; no runtime result. |
| 8 | 2026-08-29 | [`a5c9e185eb`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a5c9e185eb4f3379161a698d48657045c2347cfb) | Build/config foundation | [ADD] Config files updated for asrock | Build/config change; no runtime result. |
| 9 | 2026-08-29 | [`112ed6ccd0`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/112ed6ccd0f79a2d7fca9e31970261604daf8669) | Serial/SOL | [FIX] SOL and serial are enabled in the coreboot | Serial/SOL source/config; board capture still required. |
| 10 | 2026-08-30 | [`b34c4cd095`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b34c4cd0957209460cec05bbae08a5d739b40c68) | Flash/provenance | [FEATURE] SPI flash is enabled | Flash/provenance tooling or layout; validate exact image. |
| 11 | 2026-08-30 | [`6b4e448384`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/6b4e448384e7f81c567333393bf95bb29bbe1758) | Build/config foundation | [UPDATE] Stack size is increased | Build/config change; no runtime result. |
| 12 | 2026-08-30 | [`cd6d15d4d3`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/cd6d15d4d3ed8ba0896fd5d7f3ae138da95c86ce) | Build/config foundation | [UPDATE] Verbose flags are enaled for debugging | Build/config change; no runtime result. |
| 13 | 2026-08-30 | [`b7a99799c8`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b7a99799c864fbcb890608ff9f6e52bc2eef77de) | Flash/provenance | [FEAT] SMMTORE, SI_BIOS regions are added into the flahs layout | Flash/provenance tooling or layout; validate exact image. |
| 14 | 2026-08-30 | [`e6632ebab1`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e6632ebab19a668c0bc89fd40eedd577356ddc6a) | Docs & tests | [DOC] Log files of tests are added | Records evidence or static checks; no runtime change. |
| 15 | 2026-08-30 | [`7ec684fe47`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7ec684fe47e8a82ed2f38f251dddee51972dbf46) | Flash/provenance | [ADD] Flash descriptor, me and gbe binary files are added | Flash/provenance tooling or layout; validate exact image. |
| 16 | 2026-09-02 | [`d8a7b52f45`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/d8a7b52f45cef967889c74b3e6e2f3502b9d5607) | Docs & tests | [ADD] Doc of crossgcc is added | Records evidence or static checks; no runtime change. |
| 17 | 2026-09-15 | [`7e96d53c1c`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7e96d53c1cfc78897a4d9bf7313364e548bf9d22) | Payload integration | [UPDATE] EDK2 repository is set to uefi_edk2 | Payload pin/wiring/merge; does not prove runtime behavior. |
| 18 | 2026-09-16 | [`ba573e8a0e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ba573e8a0ea8124a34e3770f241a4dbc5038f6aa) | Build/config foundation | [ADD] Crossgcc files are tracked | Build/config change; no runtime result. |
| 19 | 2026-09-19 | [`f6dacffd6a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/f6dacffd6a3178062262502841264c49e354f089) | Payload integration | [FIX] Branch name of edk2-platoforms is modfied | Payload pin/wiring/merge; does not prove runtime behavior. |
| 20 | 2026-09-21 | [`3ab3f320d1`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/3ab3f320d1d688f742745d5d8c1544453f53cf21) | Docs & tests | [UPDATE] Logs of dispatcher are updated | Records evidence or static checks; no runtime change. |
| 21 | 2026-09-28 | [`fb152bc0aa`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/fb152bc0aac3d966e1f0dae92521004e2232a78c) | Payload integration | [FIX] Payload's branch is updated | Payload pin/wiring/merge; does not prove runtime behavior. |
| 22 | 2026-09-29 | [`6e0f90e951`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/6e0f90e9513fcf64563585668dd379600ef18aab) | Serial/SOL | Add GX payload handoff serial and VGA markers | Serial/SOL source/config; board capture still required. |
| 23 | 2026-10-02 | [`c7bd97c451`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c7bd97c4512de093b8f48854e708a69362bb8bb5) | Serial/SOL | Configure G4DEL EDK2 dual-UART diagnostics | Serial/SOL source/config; board capture still required. |
| 24 | 2026-10-02 | [`b91c5a6869`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b91c5a6869192c582b5bbe226fa2795901385e81) | Serial/SOL | [FIX] Propagate dual UART diagnostics to test coreboot | Serial/SOL source/config; board capture still required. |
| 25 | 2026-10-02 | [`f9244fab1d`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/f9244fab1d9b52297d5ed8d216312c6153770551) | Serial/SOL | [FIX] EDK2_DUAL_SERIAL_DEBUG is set on | Serial/SOL source/config; board capture still required. |
| 26 | 2026-10-04 | [`b765f82423`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b765f82423f2d18d9c91d55ba7f71fd52d98d93e) | Build/config foundation | [FIX] Align G4DEL EDK2 payload configuration | Build/config change; no runtime result. |
| 27 | 2026-10-04 | [`43e87f22ce`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/43e87f22ce1f3cb901507fab60ed6f883163a8f6) | Platform/OS diagnostics & fixes | [FIX] Enable G4DEL FSP HOB diagnostics | Adds FSP HOB diagnostics; runtime HOB capture pending. |
| 28 | 2026-10-05 | [`fe5974941f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/fe5974941f32665441195bbfe7e537a1189de322) | Platform/OS diagnostics & fixes | Instrument G4DEL EDK2 bring-up | Diagnostic or source fix; hardware confirmation pending. |
| 29 | 2026-10-05 | [`164769ec48`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/164769ec482f9f6c1b147f391897e68532cee295) | Build/config foundation | [UPDATE] Payload config is resoted | Build/config change; no runtime result. |
| 30 | 2026-10-05 | [`72cf2361f9`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/72cf2361f999c1201174c814967c7513949e9ae5) | Build/config foundation | [FIX] Update coreboot configuration | Build/config change; no runtime result. |
| 31 | 2026-10-05 | [`638c80b002`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/638c80b002dc8d15481fd8e226903c22fc857faa) | Graphics/USB/UI | [FIX] EDK2 VGA initialized | Aligns EDK2 VGA-init config; runtime display pending. |
| 32 | 2026-10-05 | [`4c4530fc9e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/4c4530fc9ec272273826728ac516ed544e183e4c) | Build/config foundation | Synchronize coreboot build configuration | Build/config change; no runtime result. |
| 33 | 2026-10-06 | [`c5c7b583ae`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c5c7b583aebcc69a3361f4e537f4c6d60a620a2d) | Docs & tests | Document VGA failure and enable build ignore | Records evidence or static checks; no runtime change. |
| 34 | 2026-10-06 | [`4a14bb28ef`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/4a14bb28ef307a99304d6802bef5f8d06b94fb1b) | Build/config foundation | Use feature/log ignore rules | Build/config change; no runtime result. |
| 35 | 2026-10-13 | [`dbd04c95f8`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/dbd04c95f8955a730361970743adac61b338a682) | Flash/provenance | [FIX] Path of blobs is modified | Flash/provenance tooling or layout; validate exact image. |
| 36 | 2026-10-14 | [`0d335f326f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0d335f326f3b00ae072e275446f7bab125c38731) | Graphics/USB/UI | Align EDK2 graphical VGA payload configuration | Graphics/USB/UI change; visible behavior/input unverified. |
| 37 | 2026-10-14 | [`1fd7233174`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/1fd7233174289cccf73735d0fc2411193ab77031) | Serial/SOL | Restore SPC741D8 VGA and SUART1 diagnostics | Restores SPC741D8 reference VGA/SUART1 diagnostic route. |
| 38 | 2026-10-14 | [`1bae645341`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/1bae645341ab328f93375a6a362f6be6796a2186) | Graphics/USB/UI | Restore reference VGA payload build | Graphics/USB/UI change; visible behavior/input unverified. |
| 39 | 2026-10-14 | [`ab374a625e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ab374a625e853343bfa2be0d82dd39fc64bebd9a) | Payload integration | Pin rebased EDK2 VGA revision | Payload pin/wiring/merge; does not prove runtime behavior. |
| 40 | 2026-10-14 | [`fa8784dc92`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/fa8784dc9223f536127d2a1af29e37ef87e77036) | Payload integration | Select EDK2 feature/vga payload branch | Payload pin/wiring/merge; does not prove runtime behavior. |
| 41 | 2026-10-16 | [`ee72965d78`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ee72965d78ab1ce838d818b035ce68136641e8ff) | Build/config foundation | Reproduce VGA firmware without large build artifacts | Large cleanup removes tracked artifacts and restores buildable tree; not a G4DEL feature. |
| 42 | 2026-10-17 | [`a1a2d2c802`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a1a2d2c802c59026b6dd0e62e9b7b583ef443bef) | Flash/provenance | Use local SPC741D8 firmware blobs | Flash/provenance tooling or layout; validate exact image. |
| 43 | 2026-10-18 | [`93faf3970e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/93faf3970e1a5caed47f17baf0d5762940e3708c) | Serial/SOL | Align SPC741D8 SOL routing and select serial EDK2 payload | Serial/SOL source/config; board capture still required. |
| 44 | 2026-10-19 | [`aa70e0be0e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/aa70e0be0e43ce8b7010d83521e48627d35fe995) | Serial/SOL | asrock/spc741d8: clean up bootblock UART initialization | Serial/SOL source/config; board capture still required. |
| 45 | 2026-10-19 | [`217e425241`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/217e4252416a27a0eaa6e1d28c840f157c5ce159) | Serial/SOL | asrock/spc741d8: trace boot stages and EDK2 payload handoff | Serial/SOL source/config; board capture still required. |
| 46 | 2026-10-20 | [`d32d63c4a2`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/d32d63c4a20171ff647d39a8c9888f19958ec1de) | Serial/SOL | Restore SUART2 SOL setup and pin VGA mirroring EDK2 payload | Serial/SOL source/config; board capture still required. |
| 47 | 2026-10-20 | [`fc85dbc938`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/fc85dbc938f7033ffa48bb1fba7ffce0d61ee18d) | Serial/SOL | Enable AST2600 eSPI SOL and EDK2 serial redirection | Serial/SOL source/config; board capture still required. |
| 48 | 2026-10-20 | [`ea4d356f2c`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ea4d356f2cb6cdec51d1434b3374643c2c59f405) | Serial/SOL | asrock/spc741d8: restore captured SUART1 SOL route | Serial/SOL source/config; board capture still required. |
| 49 | 2026-11-02 | [`ea54e520f5`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ea54e520f575eb7a3b157379be6d5fdc4d20f5ca) | Flash/provenance | [ADD] Register G4DEL board and flash layout | Registers G4DEL target and 64 MiB flash layout. |
| 50 | 2026-11-02 | [`8883575ce8`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/8883575ce8df667e4aabd461b5a08f0052cb58af) | Serial/SOL | [FEAT] Route early boot through SOL console | Serial/SOL source/config; board capture still required. |
| 51 | 2026-11-02 | [`9a5a6de814`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/9a5a6de814a02d046350ce4a6a711bcb05141e7d) | Platform/OS diagnostics & fixes | [FEAT] Add G4DEL ACPI and FSP tracing | Diagnostic or source fix; hardware confirmation pending. |
| 52 | 2026-11-02 | [`5336bacb05`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/5336bacb05c134e655e0c7d416aa44f96ce9b496) | Flash/provenance | [UPDATE] Preserve G4DEL factory flash regions | Flash/provenance tooling or layout; validate exact image. |
| 53 | 2026-11-02 | [`22b99b6b20`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/22b99b6b20bb495a9315ba01b6d28b99a464ec9d) | Serial/SOL | [FEAT] Configure G4DEL DXE serial payload | Serial/SOL source/config; board capture still required. |
| 54 | 2026-11-02 | [`5aae221609`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/5aae221609e532f8da8223e10a415c1206c58a24) | Graphics/USB/UI | [FEAT] Enable G4DEL USB diagnostics | Graphics/USB/UI change; visible behavior/input unverified. |
| 55 | 2026-11-02 | [`3dec2d9337`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/3dec2d93372f97c2dc5125a79e0a3fb199007db9) | Graphics/USB/UI | [UPDATE] Limit USB Shell diagnostics to BSP | Graphics/USB/UI change; visible behavior/input unverified. |
| 56 | 2026-11-02 | [`3e785f80b8`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/3e785f80b8504fc4e52a7c44955ba59fe205df87) | Payload integration | [UPDATE] Select EDK2 USB branch locally | Payload pin/wiring/merge; does not prove runtime behavior. |
| 57 | 2026-11-02 | [`573c1dedfd`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/573c1dedfd06a9d786d25ffc18f357f28bf0b4ac) | Payload integration | [UPDATE] Select EDK2 USB board configuration | Payload pin/wiring/merge; does not prove runtime behavior. |
| 58 | 2026-11-02 | [`1924a990cf`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/1924a990cfad5e44046656ef7d0f9a13a127dc52) | Graphics/USB/UI | [FEAT] Initialize G4DEL linear framebuffer | Graphics/USB/UI change; visible behavior/input unverified. |
| 59 | 2026-11-02 | [`0ce10710fb`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0ce10710fbda23afbf5cfad4de2b18452de8b066) | Graphics/USB/UI | [FEAT] Export G4DEL framebuffer to EDK2 | Graphics/USB/UI change; visible behavior/input unverified. |
| 60 | 2026-11-02 | [`d7f2559bd3`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/d7f2559bd3037f17487040eac658ec0a6cdfd675) | Graphics/USB/UI | [ADD] Package G4DEL splash image | Graphics/USB/UI change; visible behavior/input unverified. |
| 61 | 2026-11-02 | [`b72855dde2`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b72855dde2898971105d705698a636ac50d951bf) | Graphics/USB/UI | [UPDATE] Pass framebuffer settings to EDK2 | Graphics/USB/UI change; visible behavior/input unverified. |
| 62 | 2026-11-02 | [`1e82c16b14`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/1e82c16b1497cd6cda5f09498be7a015f8fb1e0f) | Graphics/USB/UI | [UPDATE] Enable G4DEL splash and framebuffer | Graphics/USB/UI change; visible behavior/input unverified. |
| 63 | 2026-11-02 | [`b0ddc85f45`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/b0ddc85f45d95dbb8a7f81e6bb74704976230c88) | Payload integration | [UPDATE] Select EDK2 graphics branch | Payload pin/wiring/merge; does not prove runtime behavior. |
| 64 | 2026-11-02 | [`2570e212c6`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/2570e212c6b0de019f8be9a1e1a69c0e5bb1622d) | Flash/provenance | [ADD] Add factory image inspection tools | Flash/provenance tooling or layout; validate exact image. |
| 65 | 2026-11-02 | [`30fddd3425`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/30fddd3425e836006b1b8afdc3697aed0d418cbc) | Docs & tests | [DOC] Record G4DEL boot flow and flash map | Records evidence or static checks; no runtime change. |
| 66 | 2026-11-02 | [`dd53c160db`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/dd53c160db650636737cd5a2c66b262b2a9a4d8a) | Docs & tests | [DOC] Record DXE and preboot findings | Records evidence or static checks; no runtime change. |
| 67 | 2026-11-02 | [`c7cd7ce13a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c7cd7ce13a1c0983594036076c074bb9f67636d9) | Docs & tests | [DOC] Preserve analysis and branch history | Records evidence or static checks; no runtime change. |
| 68 | 2026-11-02 | [`f37d2e1022`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/f37d2e102289e3d7fc3f7d95e144286fcb19b509) | Payload integration | [UPDATE] Select EDK2 inspection branch | Payload pin/wiring/merge; does not prove runtime behavior. |
| 69 | 2026-11-02 | [`7031643a12`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7031643a12485702625b3333ec6eced46861d13c) | Flash/provenance | [UPDATE] Trace G4DEL SPI flash operations | Flash/provenance tooling or layout; validate exact image. |
| 70 | 2026-11-02 | [`6218830f6a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/6218830f6a59c3840af787fc8be7313fb103ca1d) | Platform/OS diagnostics & fixes | [ADD] Add G4DEL firmware version banner | Adds G4DEL firmware version banner source; display pending. |
| 71 | 2026-11-02 | [`e6f9f3bf8f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e6f9f3bf8fd699e8183def111dae8d44b05382dd) | Flash/provenance | [ADD] Add G4DEL power isolation ROM generator | Flash/provenance tooling or layout; validate exact image. |
| 72 | 2026-11-02 | [`0fcf74a34d`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0fcf74a34d021b4cb49be2eb307b526d750b4cc3) | Payload integration | [UPDATE] Select EDK2 integration branch | Payload pin/wiring/merge; does not prove runtime behavior. |
| 73 | 2026-11-02 | [`0e5e7c10ca`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0e5e7c10cad7a4863cbe5df95cfbf99fec9eea6d) | Docs & tests | [DOC] Add development conventions | Records evidence or static checks; no runtime change. |
| 74 | 2026-11-02 | [`0785975a61`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0785975a61ac3dd1e8bd3eb59869e3a1d22110bb) | Payload integration | [UPDATE] Select fixed EDK2 USB inventory | Payload pin/wiring/merge; does not prove runtime behavior. |
| 75 | 2026-11-02 | [`559342bf24`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/559342bf2478ae4190a9bc5dc6c216fa67ffb445) | Platform/OS diagnostics & fixes | [FIX] Use reproducible date in G4DEL banner | Uses reproducible coreboot build timestamp in banner. |
| 76 | 2026-11-03 | [`2dfd7da899`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/2dfd7da89975afba7bdf4aa57024c21a0690becb) | Payload integration | [UPDATE] Select renamed EDK2 USB fix branch | Payload pin/wiring/merge; does not prove runtime behavior. |
| 77 | 2026-11-08 | [`aedceea14f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/aedceea14fed2701ee81d854fbddeaac2ff12939) | Payload integration | [UPDATE] Pin merged EDK2 integration revision | Payload pin/wiring/merge; does not prove runtime behavior. |
| 78 | 2026-11-10 | [`0617cfac40`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0617cfac406bfaf2f363d94927010219f8526cc4) | Build/config foundation | [FIX] Run FSP split tool with Python 3 | Runs FSP split tool with Python 3; fixes host build failure. |
| 79 | 2026-11-10 | [`716e6a9561`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/716e6a9561417dc11c05aa830bf9622018661f79) | Payload integration | [UPDATE] Select G4DEL EDK2 payload branch | Payload pin/wiring/merge; does not prove runtime behavior. |
| 80 | 2026-11-11 | [`2efa43b42b`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/2efa43b42be19abaaae702f3f259ed7895063c1d) | Build/config foundation | [FIX] Accept Pillow for EDK2 logo conversion | Adds Pillow BMP fallback for EDK2 logo conversion. |
| 81 | 2026-11-11 | [`45a926bece`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/45a926bece48a4a6398c81a057c81a6746a1da92) | Flash/provenance | Build G4DEL image from tracked ASRock firmware regions | Builds from tracked ASRock blobs; G4DEL factory provenance unverified. |
| 82 | 2026-11-11 | [`7e0ea4b876`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7e0ea4b876e28809837f94754a32d157c1005f48) | Build/config foundation | Use portable EDK2 submodule URL | Replaces machine-local submodule URL with portable upstream URL. |
| 83 | 2026-11-14 | [`441ff211d8`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/441ff211d843ec8331a046709c4f174da86b8e8d) | Payload integration | Apply final payload merge resolution | Payload pin/wiring/merge; does not prove runtime behavior. |
| 84 | 2026-11-14 | [`e64f75b92a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e64f75b92aaab48c347becc5f35ea4b9736db65b) | Payload integration | Match backup origin-fix-usb tree | Payload pin/wiring/merge; does not prove runtime behavior. |
| 85 | 2026-11-14 | [`a81ab169d9`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a81ab169d962320e6dfc6b5ba361d1b551238f6a) | Payload integration | Merge pull request #14 from mahdi-sahebi/feature/payload *(merge)* | Payload pin/wiring/merge; does not prove runtime behavior. |
| 86 | 2026-11-14 | [`44b17606e0`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/44b17606e0101c222ffef9b703fc5facba77ccd2) | Payload integration | Merge pull request #15 from mahdi-sahebi/feature/dxe *(merge)* | Payload pin/wiring/merge; does not prove runtime behavior. |
| 87 | 2026-11-14 | [`1fb7440732`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/1fb74407325febdb042d13f62ebd80f5f345fe97) | Payload integration | Merge pull request #16 from mahdi-sahebi/feature/usb *(merge)* | Payload pin/wiring/merge; does not prove runtime behavior. |
| 88 | 2026-11-14 | [`25352ad13f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/25352ad13fe46ab46ef18f423d4c97e66562589f) | Payload integration | Merge pull request #17 from mahdi-sahebi/feature/graphics *(merge)* | Payload pin/wiring/merge; does not prove runtime behavior. |
| 89 | 2026-11-14 | [`a2c6795c0a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a2c6795c0a3aeb81fa682b6c5df2fdafe8920b97) | Payload integration | Merge pull request #18 from mahdi-sahebi/feature/inspection *(merge)* | Payload pin/wiring/merge; does not prove runtime behavior. |
| 90 | 2026-11-14 | [`0537b8c6a1`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/0537b8c6a1e65026983e5dce6ab809a0071d190c) | Payload integration | Merge pull request #19 from mahdi-sahebi/feature/integration *(merge)* | Payload pin/wiring/merge; does not prove runtime behavior. |
| 91 | 2026-11-14 | [`8e15296855`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/8e152968559a1e878d776b8aff290b578f7a3b6a) | Payload integration | Merge pull request #20 from mahdi-sahebi/fix/usb *(merge)* | Payload pin/wiring/merge; does not prove runtime behavior. |
| 92 | 2026-11-14 | [`405b346859`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/405b3468594ce8a45ddd956eb7a2888f5a7ba8ef) | Payload integration | [UPDATE] EDK2 branch name is set on gooxie-g4del | Payload pin/wiring/merge; does not prove runtime behavior. |
| 93 | 2026-11-14 | [`acf87303ec`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/acf87303ec60f928076637cd07d1fb58120f50cb) | Build/config foundation | Restore buildable G4DEL firmware configuration | Restores buildable G4DEL configuration after integration. |
| 94 | 2026-11-14 | [`6d5c2931d6`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/6d5c2931d62c7bf3374b1b2e94f7d0a20a865427) | Payload integration | Merge pull request #21 from mahdi-sahebi/fix/usb *(merge)* | Payload pin/wiring/merge; does not prove runtime behavior. |
| 95 | 2026-11-14 | [`672c88d7a1`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/672c88d7a17f5967e964fa509de09a9b891e454a) | Platform/OS diagnostics & fixes | Add G4DEL firmware version banner | Integrates G4DEL firmware version banner display/config; display pending. |
| 96 | 2026-11-14 | [`a563369428`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a56336942815b90cdddc055c235f71ad44f411a1) | Platform/OS diagnostics & fixes | Add G4DEL OS startup diagnostics | Adds OS startup diagnostics configuration and dated report. |
| 97 | 2026-11-15 | [`824cb4a4ff`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/824cb4a4ffe4a17f881452f75ff8c1db8e68f0af) | Docs & tests | Document Shell boot diagnostics | Records evidence or static checks; no runtime change. |
| 98 | 2026-11-16 | [`474bbeb923`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/474bbeb92375472d06fefdf8d07140852213d82d) | Docs & tests | Document current G4DEL Kali handoff trace | Records evidence or static checks; no runtime change. |
| 99 | 2026-11-16 | [`e62de5e044`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e62de5e044a1464afa503e3b72b4cf6a064fad79) | Docs & tests | Clarify G4DEL trace evidence and publication status | Records evidence or static checks; no runtime change. |
| 100 | 2026-11-16 | [`253bdcd0bf`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/253bdcd0bf46250237f56930d6f05bfd20d9bbfc) | Docs & tests | Keep G4DEL report branch status current | Records evidence or static checks; no runtime change. |
| 101 | 2026-11-16 | [`38e6f920b2`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/38e6f920b24a03c2143000efedd692a43e308a51) | Docs & tests | Document G4DEL firmware history and diagnostics | Records evidence or static checks; no runtime change. |
| 102 | 2026-11-17 | [`11ab134819`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/11ab134819afe08493570794397992ab68e82652) | Platform/OS diagnostics & fixes | Improve G4DEL OS startup diagnostics and findings | Improves OS startup diagnostics and adds ACPI domain-map log; no runtime fix. |
| 103 | 2026-11-17 | [`44a4d28ede`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/44a4d28ede008b2437c510c05e6541c17a93fc32) | Docs & tests | Record current G4DEL diagnostic revisions | Records evidence or static checks; no runtime change. |
| 104 | 2026-11-17 | [`5e52d84265`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/5e52d8426503d17fb30e55bae27c3f6bb238d90c) | Platform/OS diagnostics & fixes | Fix missing Xeon-SP VT-d ACPI devices | Removes missing-device VT-d assertions; runtime tables pending. |
| 105 | 2026-11-17 | [`3adf1ca970`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/3adf1ca97003900d3a3be357d1e052c385b8cb09) | Docs & tests | Document latest G4DEL boot captures | Records evidence or static checks; no runtime change. |
| 106 | 2026-11-17 | [`8abea92b96`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/8abea92b9663bffe84bd962344d9acf13f92a146) | Docs & tests | Document expanded OS startup trace and upstream findings | Records evidence or static checks; no runtime change. |
| 107 | 2026-11-21 | [`bca194b58d`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/bca194b58d7ccb8810f16877386ae0536a6bdc4a) | Docs & tests | Document complete G4DEL history through current tip | Records evidence or static checks; no runtime change. |
| 108 | 2026-11-21 | [`a5416e940a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a5416e940a4e0e802d3358ba96792894e00b60ad) | Docs & tests | Document November 21 serial and VGA evidence | Records evidence or static checks; no runtime change. |
| 109 | 2026-11-21 | [`c84a52b957`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/c84a52b95776e5bed5b431b2cc33ab7a5135ca6a) | Docs & tests | Document framebuffer backup failure and fix | Records evidence or static checks; no runtime change. |
| 110 | 2026-11-22 | [`a1ccc7a194`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a1ccc7a194edd02b94076e0ecb26ef1de77bbf51) | Docs & tests | Document G4DEL boot diagnostics and add validators test | Documents boot diagnostics and adds validator test; static check only. |
| 111 | 2026-11-22 | [`1fa0eebd7f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/1fa0eebd7ffbcd5e5e41800e84e919ad67fbcf63) | Docs & tests | Test detailed HOB diagnostic results | Extends HOB diagnostic validator test; static check only. |
| 112 | 2026-11-22 | [`5825bcb011`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/5825bcb01108e0eee69dc2a3f92e066fec674565) | Docs & tests | Document latest G4DEL preboot capture | Records evidence or static checks; no runtime change. |
| 113 | 2026-11-23 | [`9ed2e14e1f`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/9ed2e14e1ff5baae946ce318698075793a222d80) | Docs & tests | Document Linux handoff capture findings | Records evidence or static checks; no runtime change. |
| 114 | 2026-11-23 | [`3f750d5a8a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/3f750d5a8a1f182e130fcdf53b541f6768251487) | Docs & tests | Document expanded ExitBootServices trace | Records evidence or static checks; no runtime change. |
| 115 | 2026-11-23 | [`04d4682674`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/04d468267456818920c1e72421268df1fa4d6db2) | Docs & tests | Document OS image entry diagnostics | Records evidence or static checks; no runtime change. |
| 116 | 2026-11-23 | [`417f37fb47`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/417f37fb47dbf7bac600bdf5844f481a0d9befb5) | Docs & tests | Document G4DEL serial-first capture findings | Records evidence or static checks; no runtime change. |
| 117 | 2026-11-23 | [`7b569e4834`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/7b569e48341c029de3db120951f7358b87fb8b63) | Docs & tests | Document reviewed G4DEL serial and VGA captures | Records evidence or static checks; no runtime change. |
| 118 | 2026-11-24 | [`e8373ee6ea`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e8373ee6ea7e094ba47f197061e06924083bb10b) | Docs & tests | Document G4DEL November 24 boot capture | Records evidence or static checks; no runtime change. |
| 119 | 2026-11-26 | [`a4b7471345`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/a4b7471345e978049d857b9aa718d9a8e68fa08c) | Docs & tests | Document Kali boot diagnostics findings | Records Kali diagnostics and design checks; static evidence only. |
| 120 | 2026-11-26 | [`5bd6c25990`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/5bd6c25990d1bcda8f5e518fe6d82557201077ff) | Docs & tests | Record EBS memory type fix and build evidence | Records evidence or static checks; no runtime change. |
| 121 | 2026-11-28 | [`8c840ce6dc`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/8c840ce6dca64f11c4daf70de480e6d9af7709bb) | Docs & tests | Document duplicate Kali boot capture status | Records evidence or static checks; no runtime change. |
| 122 | 2026-12-08 | [`e3de8cd0be`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/e3de8cd0bee128f98d0529c8f1f4c3206c93cf01) | Docs & tests | Document Kali low-memory trampoline failure | Records evidence or static checks; no runtime change. |
| 123 | 2026-12-09 | [`9a98eea30e`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/9a98eea30ed99c3e5725393cd55c38b8bfbf29a7) | Docs & tests | [DOC] Docs of boot trace are updated | Records evidence or static checks; no runtime change. |
| 124 | 2026-12-13 | [`ce6753645a`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/ce6753645a0e31c3bc989854bd4a416e9b1dd8fa) | Payload integration | [UPDATE] UEFI_EDK2 is updated on gooxie-g4del | Payload pin/wiring/merge; does not prove runtime behavior. |
| 125 | 2026-12-13 | [`627d368c42`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/627d368c42937ce307e4bf5c60fd6c2827fa0f63) | Payload integration | Merge pull request #23 from mahdi-sahebi/fix/os-startup *(merge)* | Payload pin/wiring/merge; does not prove runtime behavior. |
| 126 | 2026-12-15 | [`d152dd9bbf`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/d152dd9bbf5a2a650699a0395adfc53b2afe90d3) | Payload integration | [UPDATE] Point EDK2 payload to feature/boot-menu | Payload pin/wiring/merge; does not prove runtime behavior. |
| 127 | 2026-12-15 | [`aa5a13cfeb`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/aa5a13cfebf51b124cb66c553e3ffbc0c3429bef) | Platform/OS diagnostics & fixes | payloads/edk2: Disable G4DEL USB diagnostics by default | Disables default G4DEL USB diagnostic overlay; retains linear graphics. |

## Paired EDK2 changes

These commits are in the external checkout
`payloads/external/edk2/workspace/mahdi-sahebi`, branch `feature/boot-menu`.
They are **not** part of the 127-commit coreboot count. The recorded source
snapshot is `88fb535c9b771ddcd826fba5d788a4d14b1be707`; the 31 commits after
base `609f681c4d4897d018502eca19fdcaca77265f78` are listed below in
chronological order. The paired range includes diagnostics, source fixes,
and boot-menu implementation; source/build presence does not establish
hardware behavior.

| Author date | Commit | Subject |
| --- | --- | --- |
| 2026-11-14 | [`58fd58e38d`](https://github.com/mahdi-sahebi/uefi_edk2/commit/58fd58e38df4380ed6aa242e1f3a51d8b87f9e56) | Add G4DEL version banner |
| 2026-11-14 | [`2ebcc016ac`](https://github.com/mahdi-sahebi/uefi_edk2/commit/2ebcc016acbcb016a590c66782e73726d054d826) | Add OS startup handoff diagnostics |
| 2026-11-15 | [`1503285e20`](https://github.com/mahdi-sahebi/uefi_edk2/commit/1503285e20cca53c011c0de0991521f20473fc87) | Trace shell-launched EFI application boots |
| 2026-11-16 | [`f285869ec0`](https://github.com/mahdi-sahebi/uefi_edk2/commit/f285869ec015115655e1fb6746bebdfa2a6ff85b) | Log readable EFI image path at OS handoff |
| 2026-11-17 | [`e606437817`](https://github.com/mahdi-sahebi/uefi_edk2/commit/e606437817b263d7e2a64374f6f7e63ef83f14cd) | Clarify ExitBootServices success checkpoint |
| 2026-11-17 | [`5aa16e0dfc`](https://github.com/mahdi-sahebi/uefi_edk2/commit/5aa16e0dfc7e2c86ca8c575b7ce93ca667d4641a) | Improve Shell-launched OS boot tracing |
| 2026-11-21 | [`ca2b1c87f4`](https://github.com/mahdi-sahebi/uefi_edk2/commit/ca2b1c87f4f31b08938c05c6d2b39762e0161a1b) | Restore framebuffer diagnostics after OS handoff |
| 2026-11-21 | [`9358611ca7`](https://github.com/mahdi-sahebi/uefi_edk2/commit/9358611ca707cd2400fcba736892ea5a202b1e93) | Skip framebuffer logs until backup is saved |
| 2026-11-22 | [`e4e189b4e6`](https://github.com/mahdi-sahebi/uefi_edk2/commit/e4e189b4e6ce9ce177e1535aa69b8077ad2c1c9c) | Add G4DEL preboot diagnostics |
| 2026-11-22 | [`02abfe2d0e`](https://github.com/mahdi-sahebi/uefi_edk2/commit/02abfe2d0e9a8ba1da1d2ae28ed89b9cb0e184ed) | Add detailed preboot HOB diagnostics |
| 2026-11-22 | [`a08bf2bd30`](https://github.com/mahdi-sahebi/uefi_edk2/commit/a08bf2bd30f90f21c7740950cec55341637411b3) | Log G4DEL HOB diagnostics directly to UART |
| 2026-11-23 | [`a92332cca2`](https://github.com/mahdi-sahebi/uefi_edk2/commit/a92332cca223a68e1745fc353fd1bbc957268115) | Add boot trace and document Linux handoff boundary |
| 2026-11-23 | [`06ce8c2a1c`](https://github.com/mahdi-sahebi/uefi_edk2/commit/06ce8c2a1ce7df08676b1d6f3ea6a8f164ae2c57) | Trace ExitBootServices cleanup to Linux handoff |
| 2026-11-23 | [`51bd8479f3`](https://github.com/mahdi-sahebi/uefi_edk2/commit/51bd8479f3fa5cf018dfcead4c9b71ab82146163) | Show OS image entry diagnostics on VGA |
| 2026-11-23 | [`a80b1ae6d2`](https://github.com/mahdi-sahebi/uefi_edk2/commit/a80b1ae6d20580a87bace36ee3059201cfb4b40b) | Stop mirroring VGA redraws to serial |
| 2026-11-25 | [`c1b8d43ad6`](https://github.com/mahdi-sahebi/uefi_edk2/commit/c1b8d43ad60d03c00ad456e374ffbd10c7a16bf5) | Guard DXE VGA diagnostics across OS handoff |
| 2026-11-26 | [`78829e6c6a`](https://github.com/mahdi-sahebi/uefi_edk2/commit/78829e6c6a09846238d3d162df14c50c52684e07) | Add EBS handoff diagnostics |
| 2026-11-26 | [`a7c45bf5ee`](https://github.com/mahdi-sahebi/uefi_edk2/commit/a7c45bf5ee10187b55f1947779fe91adfdbd1a4c) | Use unsigned bounds check for EBS memory types |
| 2026-12-08 | [`3164a9ddbb`](https://github.com/mahdi-sahebi/uefi_edk2/commit/3164a9ddbbd324b4e36f1b5976d2b343b3d29ae2) | Expose tested low memory to DXE |
| 2026-12-13 | [`63652f5728`](https://github.com/mahdi-sahebi/uefi_edk2/commit/63652f5728e6f969986b8e6b3394e39c642b0bea) | Merge pull request #10 from mahdi-sahebi/fix/os-startup |
| 2026-12-15 | [`f610b27de5`](https://github.com/mahdi-sahebi/uefi_edk2/commit/f610b27de5606fa19d848b843eacd7265fb0614e) | Add timed boot device selection menu |
| 2026-12-15 | [`c201d1191e`](https://github.com/mahdi-sahebi/uefi_edk2/commit/c201d1191ec38224ab1c8a33b3c51c19632580f4) | Add Dasharo boot front page and key bindings |
| 2026-12-15 | [`9cf0cdd67a`](https://github.com/mahdi-sahebi/uefi_edk2/commit/9cf0cdd67a6531223a1f72f69a27c27393a649a8) | Boot device list by default with 10 second timeout |
| 2026-12-15 | [`58cb42693b`](https://github.com/mahdi-sahebi/uefi_edk2/commit/58cb42693b16153e92f3576b32589ac2c497e62b) | FrontPage: Skip FV applications when booting first device |
| 2026-12-15 | [`208f329acb`](https://github.com/mahdi-sahebi/uefi_edk2/commit/208f329acbcd6904a652e3d32fb6d88b9dbc5bf6) | BootManagerMenu: Highlight first device and show zero countdown |
| 2026-12-16 | [`9bdc3d3fd0`](https://github.com/mahdi-sahebi/uefi_edk2/commit/9bdc3d3fd09cb8842249185761ad7d1474aa6b8a) | Boot front page by default; make menu keys robust |
| 2026-12-16 | [`b829ee7ded`](https://github.com/mahdi-sahebi/uefi_edk2/commit/b829ee7ded0e991c96bc9e257d28377180adb69c) | FrontPage: Show F2 setup key alias |
| 2026-12-16 | [`45ac21f935`](https://github.com/mahdi-sahebi/uefi_edk2/commit/45ac21f935547065f0645c0c38f66d78d77c652b) | Boot device list by default with Shell and power shortcuts |
| 2026-12-17 | [`0a2805f51b`](https://github.com/mahdi-sahebi/uefi_edk2/commit/0a2805f51bead99781a86133c398061cf9c12413) | BootManagerMenu: Remove obsolete boot-list helpers |
| 2026-12-17 | [`af8f0175a9`](https://github.com/mahdi-sahebi/uefi_edk2/commit/af8f0175a95783f64322ad3787ad45e3558b47e2) | FrontPage: Add F3 Shell shortcut |
| 2026-12-22 | [`88fb535c9b`](https://github.com/mahdi-sahebi/uefi_edk2/commit/88fb535c9b771ddcd826fba5d788a4d14b1be707) | Boot menu: Remove F11 front page and fix FV app display |

## Documentation-only commits after the firmware cutoff

These commits change the documentation branch, not the 127-commit firmware
inventory. At `67c29af5c1`, the branch contained 128 commits because the
documentation commit was included in `dasharo..HEAD`; later documentation
commits add to that count without changing the firmware cutoff. Any future
re-audit should keep the cutoff at `aa5a13cfeb` and list documentation
commits separately rather than renumbering the firmware index.

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](README.md) · [Glossary](glossary.md) · [Evidence and images](evidence_and_images.md) · [Commit audit](commit_audit.md)
