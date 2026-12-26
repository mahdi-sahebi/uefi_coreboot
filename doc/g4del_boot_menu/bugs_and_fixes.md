# Problems, source fixes, and remaining verification

![Visual table of contents for Problems, source fixes, and remaining verification](../images/cards/g4del_boot_menu-bugs_and_fixes.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This page records the issues addressed by the 127-commit coreboot range and
the paired EDK2 work, and distinguishes **source/build fixes** from board
results. It is not a claim that any previously reported failure is resolved
on hardware. The full chronological commit index is in
[commit_audit.md](commit_audit.md); terms are defined in
[glossary.md](glossary.md), and image provenance is indexed in
[evidence_and_images.md](evidence_and_images.md).

## Historical problem ledger status

The older [problem ledger](../g4del/problem_ledger.md) covers a 105-commit
snapshot. This table carries its P01-P16 items forward with the current
127-commit disposition; it does not replace the detailed evidence records.

| ID | Problem | Current disposition |
| --- | --- | --- |
| P01 | Board identity and inherited support | Dedicated G4DEL target exists; populated sockets/DIMMs/PCIe/UART wiring still need board capture. |
| P02 | Reported preboot failure and descriptor hypotheses | Unresolved; power-isolation variants exist, but no controlled board result is recorded here. |
| P03 | Factory-region preservation and image identity | Tools and layout are verified; the flashed chip still needs a full readback. |
| P04 | Serial/SOL routing and missing checkpoints | COM2/SUART1 at `0x2f8` is configured; physical continuity is unverified. |
| P05 | VGA text memory, framebuffer, and GOP | Framebuffer/splash path is configured; visible output and handoff remain unverified. |
| P06 | PEI memory and HOB validity | Paired EDK2 low-memory correction exists; current PEI/HOB runtime result is unverified. |
| P07 | SMMSTORE and FTW | Geometry/checks and trace points exist; variable persistence and FTW behavior need a board test. |
| P08 | DXE dispatch and CPU initialization | Checkpoints were added; completion on the current image is not established. |
| P09 | USB inventory and diagnostics | Pool-ownership/format fixes and diagnostics are in source; enumeration/keyboard/storage remain unverified. |
| P10 | Menu, console input, and Shell | Menu/Shell are packaged; visible selection and usable input remain unverified. |
| P11 | Fedora, Kali, Ubuntu, and Windows boot reports | Kali low-memory failure is located and corrected in source; post-fix boot and Windows evidence are missing. |
| P12 | EBS trace hid image identity | Readable path/options and cleanup checkpoints were added; physical trace remains unverified. |
| P13 | Capture, revision, and flashed-image provenance | Still unresolved for older captures; every new capture needs revisions, build hash, and readback hash. |
| P14 | ACPICA unresolved namespace references | Observed under Fedora; domain-map diagnostics exist, but cause and impact are unresolved. |
| P15 | Missing VT-d devices during Xeon-SP ACPI generation | Assertions are replaced with warning-and-skip; generated tables and OS IOMMU behavior remain unverified. |
| P16 | Kali real-mode trampoline has no low memory | Paired EDK2 `3164a9ddbb` adds `TESTED`; the flashed image's EFI map and Kali boot remain unverified. |

## Coreboot and payload bring-up fixes

| Issue or risk | Change in the range | What is verified | What remains |
| --- | --- | --- | --- |
| Host `SplitFspBin.py` invoked with `python` failed on hosts that only provide Python 3. | `0617cfac40` uses `python3`; `acf87303ec` restored the corrected invocation after integration. Current `src/drivers/intel/fsp2_0/Makefile.mk` calls `python3`. | Source inspection and the local build artifacts. | Build hosts still need the FSP split script and its dependencies. |
| EDK2 logo conversion required the legacy ImageMagick `convert` path. | `2efa43b42b` added a Pillow-based BMP conversion fallback accepted by the EDK2 build. | Source path in the build script and successful build-time packaging are recorded as static/build evidence. | Visual splash output on the G4DEL display is unverified. |
| Local checkout path leaked into a submodule URL. | `7e0ea4b876` uses a portable upstream submodule URL. | Tracked tree/build configuration. | Normal network/submodule availability is still required for a clean clone. |
| Firmware banner date changed whenever the binary was rebuilt. | `559342bf24` uses the coreboot build timestamp; `672c88d7a1` / `6218830f6a` provide the version/banner source. | Source-level reproducibility change. | Whether the banner displays on VGA/GOP is unverified. |
| Board configuration drifted or became unbuildable after payload/EDK2 integration. | `acf87303ec` restored the buildable G4DEL configuration; `4c4530fc9e` synchronized build configuration. The defconfig now records the EDK2 repository and `origin/feature/boot-menu`. | Current defconfig and latest local build snapshot. | A branch name in `EDK2_TAG_OR_REV` is not an immutable revision; resolve and record EDK2 HEAD for each build. |
| Flash handling lacked a G4DEL board layout and optional device-expansion preservation. | `ea54e520f5` registers the G4DEL target and `board.fmd`; `5336bacb05` adds INTEL `HAVE_DEVICE_EXP1_BIN` preservation; `45a926bece` builds from tracked ASRock SPC741D8 descriptor/ME/GbE inputs. | `board.fmd`, generated FMAP, and the built image's `cbfstool layout` check. | The current defconfig leaves Device Exp1 disabled and the factory/G4DEL provenance of the tracked blobs is unverified; see [flash-layout rules](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md). |
| Early serial/SOL diagnostics were missing or used the wrong AST2600 SuperIO path. | `112ed6ccd0` changed the configuration port from `0x4e` to `0x2e`; later commits aligned SPC741D8/G4DEL serial routing (`93faf3970e`, `217e425241`, `d32d63c4a2`, `fc85dbc938`, `ea4d356f2c`). Current `bootblock.c` uses `ASPEED_SIO_PORT 0x2e`, COM1/COM2 decode, and SUART1 at `0x2f8` (`CONFIG_TTYS0_BASE`). | Current source and build configuration. | Actual reset-to-OS UART/SOL output for this image and board is unverified. |
| EDK2 dual-UART diagnostics were not consistently enabled/propagated. | `c7bd97c451`, `b91c5a6869`, `f9244fab1d`, and `b765f82423` configured and propagated the flag; current defconfig has `EDK2_HAVE_2ND_UART=y` and `EDK2_DUAL_SERIAL_DEBUG=y`, and the Makefile passes `GX_DUAL_SERIAL_DEBUG=TRUE`. | Defconfig, Kconfig, and Makefile source. | Two physical UART outputs and serial-console behavior remain board verification items. |
| FSP-M diagnostics were not directed to the selected SOL UART. | `romstage.c` sets `SerialIoUartDebugEnable=1` and `SerialIoUartDebugIoBase=CONFIG_TTYS0_BASE`; `8883575ce8` routed early boot through SOL. | Source path. | No retained G4DEL FSP-M/romstage serial trace is asserted here. |
| No usable linear framebuffer/splash path for the port. | `1924a990cf` initializes the linear framebuffer; `0ce10710fb` exports it to EDK2; `d7f2559bd3` and `1e82c16b14` package/configure the splash; `b72855dde2` passes framebuffer settings. EDK2 build defines `GOOXI_G4DEL_LINEAR_GRAPHICS=TRUE` when `GENERIC_LINEAR_FRAMEBUFFER=y`. | Current Kconfig/defconfig, Makefile, and build snapshot. | Display initialization, GOP mode setting, logo/menu visibility, and framebuffer handoff on hardware are unverified. |
| Experimental USB diagnostic screens were built by default and could obscure the normal boot path. | `aa5a13cfeb` removes the `GOOXI_G4DEL_USB_DIAGNOSTICS` default build flag. Linear-graphics enablement is retained. | Current payload source/Makefile and build configuration. | USB enumeration, keyboard input, and normal boot path still need a board test. |
| Missing VT-d devices inside Xeon-SP ACPI generation triggered `assert(dev)`/`assert(iommu0)` and could stop firmware generation. | `5e52d84265` replaces per-domain assertions with warning-and-skip handling for ATSR, RHSA, and DRHD, and omits the primary DRHD when no primary VT-d device is found. | Source diff in `src/soc/intel/xeon_sp/uncore_acpi.c`; build-level source consistency. | Actual runtime DMAR/ATSR/RHSA table contents and OS behavior are unverified. This removes an assertion, not evidence that the missing hardware is present. |
| OS startup diagnostics needed an accurate way to identify image/path and ExitBootServices (EBS) handoff. | `a563369428` adds G4DEL OS startup diagnostics; `11ab134819` adds an `ACPI DOMAIN MAP` log; `5e52d84265` is documented in the problem ledger and OS/Kali notes. | Source and documentation diffs. | These are diagnostic improvements, not proof of a particular OS failure's cause. |

## Paired EDK2 fixes and diagnostics

The following changes live in the paired EDK2 checkout, not in the coreboot
127-commit count. The external range starts after
`609f681c4d` and ends at `88fb535c9b` for the recorded snapshot. The complete
31-commit list is in [commit_audit.md](commit_audit.md#paired-edk2-changes).

| Issue/capability | Key paired EDK2 commits | Verified status / boundary |
| --- | --- | --- |
| Framebuffer diagnostic mirroring disturbed or outlived the stage where a framebuffer backup was valid. | `9358611ca7` skips framebuffer logs until the backup is saved; `ca2b1c87f4` restores diagnostics after OS handoff; `c1b8d43ad6` guards DXE VGA diagnostics across handoff; `a80b1ae6d2` stops mirroring VGA redraws to serial. | Source-level fix. The issue and evidence are documented by coreboot `c84a52b957`; board framebuffer/EBS handoff remains unverified. |
| OS handoff tracing did not reliably identify the image or where Linux stopped. | `f285869ec0` logs a readable EFI image path; `e606437817` clarifies the EBS success checkpoint; `5aa16e0dfc` improves Shell-launched trace; `a92332cca2` adds boot trace/notes; `06ce8c2a1c` traces EBS cleanup to Linux handoff; `51bd8479f3` shows OS image entry diagnostics; `78829e6c6a` adds EBS handoff diagnostics. | Source/build evidence; captures remain external board evidence. |
| EBS memory-type bounds handling and low-memory availability. | `a7c45bf5ee` uses an unsigned bounds check for EBS memory types; `3164a9ddbb` exposes tested low memory to DXE. | Source fix and build inclusion. The Kali low-memory trampoline failure is documented by coreboot `e3de8cd0be`; the board result after this fix is **not** asserted here. |
| Boot-device/menu enablement and key behavior. | `f610b27de5` adds the timed selection menu; `c201d1191e` adds the Dasharo front page/key bindings; `9cf0cdd67a`, `58cb42693b`, `208f329acb`, `9bdc3d3fd0`, `b829ee7ded`, `45ac21f935`, `0a2805f51b`, and `af8f0175a9` refine the default flow, device filtering, first-device highlight/countdown, setup alias, Shell/power shortcuts, and F3 front-page shortcut. | Source-level behavior described in [boot_enablement.md](boot_enablement.md); no physical menu/input verification. |
| F11/front-page fallback and FV-application display. | `88fb535c9b` removes the F11 front-page launch path and fallback from `PlatformBootManager.c`, and fixes `Image.c` so firmware-volume applications (including Shell) are recognized by `GxDxeIsFirmwareVolumeImage()` and remain visible instead of being treated as an OS image and passed to `GxDxePrepareOsImageHandoff()`. | Source-level fix and current build inclusion. The front-page source still builds but is unreachable from current BDS; no hardware menu, Shell-launch, or display verification. |
| Integrated diagnostics and fixes were merged into the payload branch. | Paired merge `63652f5728` (pull request #10). | Merged into the external branch; still external to the coreboot commit count. |

## Other diagnostic work documented in the range

- Coreboot entries `4c4530fc9e`, `72cf2361f9`, `b765f82423`,
  `405b346859`, and `acf87303ec` align or restore build and payload
  configuration; `ab374a625e`, `aedceea14f`, and `441ff211d8` pin or merge
  external EDK2 revisions. They are integration steps, not standalone hardware
  fixes.
- `0e5e7c10ca` and other documentation commits record evidence and
  conventions. They do not change firmware runtime behavior.
- `a563369428` and `11ab134819` add diagnostics while documenting observed
  findings; the diagnostics can make future captures more decisive, but do
  not by themselves establish a root cause.

## Commit-body rationale and investigation notes

Commit bodies add intent that is not visible in a subject-only audit. They are
still source/build evidence unless a board capture is named.

| Change or group | Why it was made | Evidence boundary |
| --- | --- | --- |
| `217e425241` handoff checkpoints | Add device-init, table-generation, payload-load, and EDK2-jump checkpoints so a stopped boot can be localized; preserve local EDK2 edits and validate with the paired serial diagnostics in `912f818124`. | Source/build and a recorded EDK2 diagnostic revision; not a new G4DEL boot result. |
| `ea54e520f5`, `5336bacb05`, `45a926bece` board/flash work | Register a dedicated G4DEL target and `board.fmd`, preserve the optional device-expansion region, and build from tracked descriptor/ME/GbE inputs instead of relying on an untracked factory layout. | Layout/build verified; provenance of inherited blobs and the currently flashed image remain unverified. |
| `112ed6ccd0`, `93faf3970e`, `d32d63c4a2`, `fc85dbc938`, `ea4d356f2c` serial route | Correct the inherited SPC741D8 AST2600 Super I/O/SUART routing and align COM2/SOL with the G4DEL wiring. | Source/build configured; physical route and reset-to-OS continuity unverified. |
| `8883575ce8` FSP-M SOL routing | Send early FSP-M diagnostics to the selected UART so pre-payload failures are visible on SOL. | Source path; no retained FSP-M trace for the current image. |
| `1924a990cf`, `0ce10710fb`, `d7f2559bd3`, `1e82c16b14`, `b72855dde2` graphics | Initialize/export a linear framebuffer, pass geometry to EDK2, and package/configure the splash for the pre-GOP and GOP paths. | Build/configuration; display, logo, and ExitBootServices restore are unverified. |
| `aa5a13cfeb` USB diagnostic default | Stop building the experimental USB inventory overlay by default after the investigation, while retaining linear graphics. | Payload source/build; the normal USB path and keyboard still need a board test. |
| `a563369428`, `11ab134819` OS/ACPI diagnostics | Make the launched EFI path and ACPI domain names visible so a Linux stop can be tied to a specific image and namespace object. | Diagnostic source; not a root-cause or OS-fix claim. |
| `5e52d84265` VT-d assertions | Missing per-domain VT-d devices in inherited Xeon-SP ACPI generation aborted firmware; warn and skip absent ATSR/RHSA/DRHD entries instead. | Source diff; generated tables and OS IOMMU behavior unverified. |
| SPI flash-operation tracing | Trace the actual SPI operations during preboot-failure isolation instead of inferring them from the final image. | Diagnostic source; no controlled board result is recorded here. |
| `559342bf24`, `672c88d7a1`, `6218830f6a` reproducible banner | The `__DATE__`/`__TIME__` path broke `-Werror=date-time` and changed the banner on every rebuild; use the coreboot build timestamp and version/banner source. | Build reproducibility; visible banner output unverified. |
| `0617cfac40`, `acf87303ec` FSP split | Hosts that provide only `python3` failed the `SplitFspBin.py` invocation; use `python3` and keep the corrected call after integration. | Build/source; host still needs the script and its dependencies. |
| `2efa43b42b` logo conversion | Avoid the legacy ImageMagick `convert` dependency by adding a Pillow-based BMP fallback accepted by the EDK2 build. | Build-time packaging; visual splash unverified. |
| `7e0ea4b876` portable submodule URL | Remove a local checkout path from the submodule URL so a clean clone does not depend on the developer's filesystem. | Tracked configuration; normal network/submodule availability still required. |
| `d152dd9bbf` EDK2 branch switch | Point the build at `origin/feature/boot-menu` so the timed menu/front-page work is selected instead of the older OS-startup branch. | Defconfig; a branch reference is not an immutable revision, so record the resolved EDK2 HEAD per build. |
| Paired EDK2 USB inventory fix | `UsbGetSupportedLanguages()` returned a bus-driver-owned table that the G4DEL inventory freed; retain that table and free only the string from `UsbGetStringDescriptor()`. Also fix the row formatter's missing descriptor-status conversion. | Source fix; the 2026-11-02 SOL capture showed pool assertions, but a post-fix board capture is still required. |

## Remaining unresolved items

1. **Preboot power/descriptor hypotheses.** The relation between descriptor
   permission/isolation changes and the reported preboot failure remains a
   hypothesis until tested with a controlled image and board capture.
2. **ACPICA unresolved namespace references.** The Fedora report's unresolved
   names need per-object resolution in a future capture/build; `11ab134819`
   adds domain-map output to correlate names, not a blanket fix.
3. **Missing VT-d devices.** `5e52d84265` avoids assertion failures, but the
   resulting DMAR/ATSR/RHSA tables and OS IOMMU behavior still need to be
   checked.
4. **Kali low-memory trampoline.** The external EDK2 low-memory HOB change is
   present in source/build; an actual post-fix Kali boot is still needed.
5. **Boot-menu UX and input.** The source implements the timeout, first
   highlight, filtering, shortcuts, and fallback. No board/QEMU trace here
   proves them.
6. **Flashed-image identity.** A local 64 MiB image hash is not the hash of
   the server's SPI readback. Record the full-chip readback with every result.
7. **Windows and other OS evidence.** The existing evidence set does not
   contain a matching Windows capture, and old reports retain their dated
   scope rather than being generalized.

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](README.md) · [Glossary](glossary.md) · [Evidence and images](evidence_and_images.md) · [Commit audit](commit_audit.md)
