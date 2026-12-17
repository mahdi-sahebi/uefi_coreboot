# Problems, source fixes, and remaining verification

This page records the issues addressed by the 127-commit coreboot range and
the paired EDK2 work, and distinguishes **source/build fixes** from board
results. It is not a claim that any previously reported failure is resolved
on hardware. The full chronological commit index is in
[commit_audit.md](commit_audit.md).

## Coreboot and payload bring-up fixes

| Issue or risk | Change in the range | What is verified | What remains |
| --- | --- | --- | --- |
| Host `SplitFspBin.py` invoked with `python` failed on hosts that only provide Python 3. | `0617cfac40` uses `python3`; `acf87303ec` restored the corrected invocation after integration. Current `src/drivers/intel/fsp2_0/Makefile.mk` calls `python3`. | Source inspection and the local build artifacts. | Build hosts still need the FSP split script and its dependencies. |
| EDK2 logo conversion required the legacy ImageMagick `convert` path. | `2efa43b42b` added a Pillow-based BMP conversion fallback accepted by the EDK2 build. | Source path in the build script and successful build-time packaging are recorded as static/build evidence. | Visual splash output on the G4DEL display is unverified. |
| Local checkout path leaked into a submodule URL. | `7e0ea4b876` uses a portable upstream submodule URL. | Tracked tree/build configuration. | Normal network/submodule availability is still required for a clean clone. |
| Firmware banner date changed whenever the binary was rebuilt. | `559342bf24` uses the coreboot build timestamp; `672c88d7a1` / `6218830f6a` provide the version/banner source. | Source-level reproducibility change. | Whether the banner displays on VGA/GOP is unverified. |
| Board configuration drifted or became unbuildable after payload/EDK2 integration. | `acf87303ec` restored the buildable G4DEL configuration; `4c4530fc9e` synchronized build configuration. The defconfig now records the EDK2 repository and `origin/feature/boot-menu`. | Current defconfig and latest local build snapshot. | A branch name in `EDK2_TAG_OR_REV` is not an immutable revision; resolve and record EDK2 HEAD for each build. |
| Flash handling lacked a G4DEL board layout and optional device-expansion preservation. | `ea54e520f5` registers the G4DEL target and `board.fmd`; `5336bacb05` adds INTEL `HAVE_DEVICE_EXP1_BIN` preservation; `45a926bece` builds from tracked ASRock SPC741D8 descriptor/ME/GbE inputs. | `board.fmd`, generated FMAP, and the built image's `cbfstool layout` check. | The current defconfig leaves Device Exp1 disabled and the factory/G4DEL provenance of the tracked blobs is unverified; see [flash-layout rules](board_fmd_and_flash_layout.md). |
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
`609f681c4d` and ends at `af8f0175a9` for the recorded snapshot. The complete
30-commit list is in [commit_audit.md](commit_audit.md#paired-edk2-changes).

| Issue/capability | Key paired EDK2 commits | Verified status / boundary |
| --- | --- | --- |
| Framebuffer diagnostic mirroring disturbed or outlived the stage where a framebuffer backup was valid. | `9358611ca7` skips framebuffer logs until the backup is saved; `ca2b1c87f4` restores diagnostics after OS handoff; `c1b8d43ad6` guards DXE VGA diagnostics across handoff; `a80b1ae6d2` stops mirroring VGA redraws to serial. | Source-level fix. The issue and evidence are documented by coreboot `c84a52b957`; board framebuffer/EBS handoff remains unverified. |
| OS handoff tracing did not reliably identify the image or where Linux stopped. | `f285869ec0` logs a readable EFI image path; `e606437817` clarifies the EBS success checkpoint; `5aa16e0dfc` improves Shell-launched trace; `a92332cca2` adds boot trace/notes; `06ce8c2a1c` traces EBS cleanup to Linux handoff; `51bd8479f3` shows OS image entry diagnostics; `78829e6c6a` adds EBS handoff diagnostics. | Source/build evidence; captures remain external board evidence. |
| EBS memory-type bounds handling and low-memory availability. | `a7c45bf5ee` uses an unsigned bounds check for EBS memory types; `3164a9ddbb` exposes tested low memory to DXE. | Source fix and build inclusion. The Kali low-memory trampoline failure is documented by coreboot `e3de8cd0be`; the board result after this fix is **not** asserted here. |
| Boot-device/menu enablement and key behavior. | `f610b27de5` adds the timed selection menu; `c201d1191e` adds the Dasharo front page/key bindings; `9cf0cdd67a`, `58cb42693b`, `208f329acb`, `9bdc3d3fd0`, `b829ee7ded`, `45ac21f935`, `0a2805f51b`, and `af8f0175a9` refine the default flow, device filtering, first-device highlight/countdown, setup alias, Shell/power shortcuts, and F3 front-page shortcut. | Source-level behavior described in [boot_enablement.md](boot_enablement.md); no physical menu/input verification. |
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
