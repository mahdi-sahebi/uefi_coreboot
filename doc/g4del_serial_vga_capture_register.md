# G4DEL serial and VGA capture register

![Visual table of contents for G4DEL serial and VGA capture register](images/cards/g4del_serial_vga_capture_register.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

## Scope and reading guide

This register indexes the serial/SOL, VGA still, and screen-recording evidence
reviewed during the G4DEL OS boot investigation. Capture folders use the
operator's Solar Hijri date labels; filenames usually contain Gregorian dates
and local capture times. A filename or nearby filesystem timestamp does not
prove that files came from the same reset. Treat each folder as an evidence
bundle only where its serial and VGA progression actually overlaps.

Detailed findings are maintained in the [Kali boot trace](g4del_kali_boot_trace.md),
[HOB/preboot capture note](g4del_latest_capture_2026-11-22.md),
[Shell and OS trace](g4del_shell_gate_and_boot_trace_2026-11-23.md), and
[serial-first change note](g4del_sol_capture_2026-11-23.md). This register
summarizes their observed results and evidence limits.

## Capture-by-capture observations

| Capture location and retained artifacts | Serial/SOL evidence | VGA/image evidence | Conclusion for that capture |
| --- | --- | --- | --- |
| `1405-08-25/`: `bootfile.txt`, two Kali screenshots, one screencast | No SOL text file. Fedora 45 text reports 128 CPUs, initramfs unpack, ASPEED graphics and GDM service start. | The two stills show Kali 7.0.12 loading Linux/initramfs and firmware text with `OS START ENTRYPOINT BEGIN` and the old EBS map-accepted marker. The screencast was not reviewed frame-by-frame. | Fedora progressed farther than the Kali stills prove. Neither artifact establishes a completed Kali boot or a returned EBS cleanup. |
| `1405-08-26/` and `1405-08-27/`: four SOL archives, stills and recordings | The reviewed SOL runs show successful FSP and framebuffer setup. The nested Kali kernel loads with `quiet splash`; both runs log `OS EBS CORE RETURNING status=EFI_SUCCESS` (about 133 s and 121 s). | Still images show Kali/GRUB and the firmware overlay. The images are not synchronized tightly enough to use as exact timestamps for every SOL line. | These are the strongest traces that EDK2 returned from EBS. They contain no post-EBS Linux output, so Linux progress or a full OS boot is unproven. |
| `1405-08-29/1/`: two SOL archives, three stills and a screencast; separate nested `1405-09-01/2/` bundle | The Nov 21 `Archive_4` trace reaches EBS core return at about 103 s; its earlier archive records FSP/display initialization. The nested Nov 22 bundle has a 239-line SOL file that ends around SEC, before the later HOB dashboard. | Nov 21 VGA shows Kali under a large firmware diagnostic overlay. The Nov 22 nested stills show DXE/BDS then a preboot dashboard with PHIT free-memory PASS and HOB-list FAIL (`invalid/truncated list`); no `B` override or Shell is shown. | The Nov 21 OS result is not tied to the nested Nov 22 HOB screen. The Nov 22 immediate stop is the diagnostic gate waiting for operator input; the HOB failure's validity is unresolved. |
| `1405-08-29/2/`: two SOL archives, two stills and a screencast | The longer SOL archive reaches DXE driver discovery but ends before Shell, OS launch, or EBS. | The recording shows an interactive Shell prompt. | Shell availability is established by VGA, but this set does not prove an OS launch or explain a later OS failure. The SOL text is incomplete relative to the screen recording. |
| `1405-08-29/3/`: two SOL archives, three stills and recording | The SOL traces cover FSP/payload and early EDK2 activity, but do not continue through a visible `OS EBS CORE RETURNING` marker for the displayed late OS-entry state. | The stills/recording show Kali GRUB and then a black diagnostic overlay over the Kali background with OS-entry/EBS map-key text. No Linux kernel output, panic, login, or desktop is visible. | The firmware entered the EBS path, but the artifacts do not locate the stall between final EBS cleanup and early Linux. The ROM flashed for this run is unidentified. |
| `1405-09-02/1/`: two SOL archives and one still | Archive 1 records successful FSP-M/FSP-S and stops during coreboot payload loading. Archive 3 reaches DXE IPL to DXE entry, then emits repeated VGA-row text; it ends around DXE checkpoint 16 before HOB/BDS/OS markers. | `Screenshot from 2026-11-22 16-07-34.png.jpeg` shows the preboot dashboard: PHIT free-memory PASS, HOB-list FAIL, other checks passing, and `Press B once to override or R to rerun`; no keypress is shown. | This image documents the blocking preboot gate, not a demonstrated Shell or OS-loader failure. The row echo obscures the SOL chronology. |
| `1405-09-02/2/`: one SOL archive, eight stills and recording | The 846-line SOL file reaches DXE entry/checkpoint 16 and repeated VGA-row output, but contains no Shell, GRUB, Linux image, or EBS records. | Screens/recording show an interactive Shell, a manual `FS0:\EFI\BOOT\BOOTX64.EFI` launch, Kali/GRUB, and the EBS map-key-accepted display. | VGA proves the Shell and Linux EFI-stub/kernel launch path progressed farther than SOL captures. The last visible firmware checkpoint is map-key acceptance; EBS return and Linux kernel progress are not shown. |
| `1405-09-02/3/`: two SOL archives, 131 stills and recording | `Archive_1_11232026_20_19_47.log` is byte-identical to the earlier `/1/` `Archive_1_11222026_20_34_02.log` (SHA-256 `ef08ad5154b917d490ab519a0a2e4990767becfcf26c060094343bb1c6ead12a`). The `/3/` archive 3 is 537 lines and ends around DXE checkpoint 16 amid repeated `[GX-VGA] row=...` messages. It contains no HOB validation details, BDS/Shell, OS entry, or EBS return. | The images progress through BDS USB inventory, the preboot dashboard (HOB-list FAIL), the interactive UEFI Shell and a clipped `BOOTX64.EFI` image-load attempt. The final still does not show a completed `LoadImage`, GRUB, Linux kernel output, or OS boot. | The SOL files do not cover the later VGA events. Archive 1 is a duplicate, not an independent run. The HOB FAIL did not prevent Shell from appearing in the VGA sequence. No OS failure cause is established. |
| `1405-09-02/4/`: `SOLHostCapture_Archive_11_11242026_13_44_31.log` and `Screencast from 24-11-26 09_09_14.m4v` | SOL records interactive Shell commands, successful filesystem resolution and PE loading of `FS0:\EFI\BOOT\BOOTX64.EFI`, then its nested 14,070,272-byte Kali EFI-stub/kernel image (`machine=34404`, x86-64). Load options identify Kali `7.0.12+kali-amd64`, root UUID `dbc71360-463d-4850-b9d8-b1cce9ebe2b4`, `ro quiet splash`. All logged EBS cleanup steps return and `OS EBS CORE RETURNING status=EFI_SUCCESS` is present. The capture starts with two XHCI USB control-transfer `STALL_ERROR` messages while already at Shell. | The recording shows the remote KVM initially at `No Signal`, then Shell storage mappings and the Shell prompt. It later shows the Kali `Loading Linux 7.0.12+kali-amd64` splash with firmware trace text overlaid. That visible screen does not change through the final roughly two minutes of the 5:14 recording; no login, desktop, panic, or Linux text console is shown. | Strongest matched Shell-to-EBS-return evidence so far: firmware image loading and final EBS cleanup are not the stopping point in this attempt. The apparent stall is after successful EBS return, in Linux EFI-stub/kernel startup or an unobserved display/console transition. `quiet splash` and absent Linux serial-console options hide the decisive Linux progress. Cause remains unresolved. |
| `1405-09-02/3/1405-09-04/2/` (duplicate copied to `1405-09-07/`): `SOLHostCapture_Archive_9_11252026_18_25_44.log`, 5:31 screencast, and one 717x32 still | The 691-line SOL reports HOB validation failure (`end pointer before HOB list`), then continues through Shell, successful `BOOTX64.EFI` and nested 14,512,128-byte Kali image loading (`machine=34404`, x86-64). The kernel options identify Kali `7.0.12+kali-amd64`, the same root UUID, `ro quiet splash`. Two XHCI control-transfer `STALL_ERROR` reports occur at Shell. EBS map key `0x576B` is accepted; all logged cleanup operations return; final marker is `OS EBS core returning status=EFI_SUCCESS`. The ROM readback hash is absent. | The video starts with KVM `No Signal`, shows Shell and Kali startup, and ends on the Kali splash without visible Linux text, panic, login, or desktop. The narrow still is not legible enough to establish a boot state. | The HOB check did not stop this attempt, and the USB errors are not linked to the Kali stall. The trace reaches beyond DXE EBS cleanup, but `quiet splash`, no Linux serial output, and no reachability result leave Linux progress versus a display/console issue unresolved. The flashed ROM revision is unverified. The `1405-09-07/` artifacts are byte-identical copies, not a new test. |

## New serial check for EBS memory types — 2026-11-26

Research found [TianoCore issue #13451](https://github.com/tianocore/edk2/issues/13451)
and its merged [fix PR #13458](https://github.com/tianocore/edk2/pull/13458),
merged as `b71fb7a`. On compilers that treat `EFI_MEMORY_TYPE` as signed, a
high-bit OS-reserved type can pass the EBS bounds check and cause an
out-of-bounds read from the memory-type statistics array. Source inspection
confirmed this exact uncast DXE guard existed in the local G4DEL branch. It is
now explicitly cast to `UINT32`, matching upstream. The local PEI source does
not have the affected memory-statistics lookup. This fixes a confirmed
portability defect; existing captures do not establish it as the Kali cause.

The diagnostic ROM emits `[GX-EBS-MAPCHECK]` before the comparison for each
descriptor whose type is at least `EfiMaxMemoryType`, including its unsigned
type and range. Its EBS map snapshot also logs descriptor type, base, page
count, and attributes; ACPI inventory and a final pre-return marker are
packaged in the same payload. The corrected comparison preserves valid
standard types and skips statistics-array indexing for reserved types. These
markers are absent from prior captures; flash this ROM and capture matched
SOL/VGA before deciding whether a high-bit type occurred.

The clean integrated build ran `make clean && make -j6` on 2026-11-26 after
the DXE correction. Extraction of `fallback/payload` confirms the ROM contains
`[GX-EBS-MAPCHECK]`, `OS EBS MAP SNAPSHOT`, the ACPI inventory, and
`OS EBS LAST PRE-RETURN`.

| Artifact | Value |
| --- | --- |
| Coreboot commit | `a4b7471345` at build time |
| EDK2 source | `fix/os-startup` plus the local unsigned-bound correction |
| ROM size | 67,108,864 bytes |
| ROM SHA-256 | `b84b70a9bbc29196b23704d1f67e3b9ea3191069b18c3c03400c82c63c42b017` |
| ROM filesystem creation time | 2026-11-26 00:15:11 +04 (Asia/Muscat) |

This is a build artifact, not a flash readback, and it has not been
hardware-tested.

The `/4/` log and video above were copied unchanged to
`1405-09-02/3/1405-09-04/1/`. Their SHA-256 values are respectively
`394dbaf5481745f1b73a55b66a36de495f6199a847b679e3dd763022f2c8125d` and
`b5c8e48e57b5732f634fa6c77379ed99b4f1034af5a6421577cf07571d24a58f`; this
folder is not an independent boot attempt. The follow-up review added a
framebuffer safeguard: validate active GOP identity and full bounds against
the PEI HOB before framebuffer writes/restoration, restore before a non-Shell
EFI image starts, then keep DXE logging serial-only. The overlay observation
motivates this diagnostic-safety change but does not establish it as the Linux
boot failure cause. Host identity/range tests pass; `make clean` and `make -j8`
completed, producing a 64 MiB ROM with SHA-256
`62030fcba558ab75bcbf708ed2cc8a9e31201303bedd2fe899ba4b2e723b49ea` at
2026-11-25 12:12:58 +04. Hardware testing is still required, and the Kali boot
failure remains unresolved.

The new `/home/uefi/workspace/logs/1405-09-02/3/1405-09-04/2/` bundle has
SHA-256 values:

| Artifact | SHA-256 |
| --- | --- |
| `SOLHostCapture_Archive_9_11252026_18_25_44.log` | `9f16cbfedc535edb4b59210c4737be1264e8acfcd7652d9bc65190bef11e0402` |
| `Screencast from 25-11-26 13_50_04.m4v` | `64d137639c4bcb5ee40dc3949237cd5bf984560f75397deeec9160882c5b7ed6` |
| `Screenshot from 2026-11-25 13-55-50.png.jpeg` | `5ceb3f6b380877690ec4f6d932ec32d60d5b0dfd46654b2e8c859c5dff2dbf2d` |

The SOL and video are grouped in the supplied folder, but no ROM readback hash
was included to identify the firmware image tested. Treat the EBS success
marker as evidence about the firmware path only; the post-EBS Kali failure
cause remains unknown.

For the 1405-09-02/3 sequence, the key retained frames are
`Screenshot from 2026-11-23 22-15-54.png` (BDS USB inventory),
`Screenshot from 2026-11-23 22-16-19.png` (preboot checks with HOB-list
failure), `Screenshot from 2026-11-23 22-16-49.png` (interactive Shell), and
`Screenshot from 2026-11-23 22-17-32.png` (clipped `BOOTX64.EFI` image-load
diagnostic). The source files are in
`/home/uefi/workspace/logs/1405-09-02/3/`.

### SOL text files reviewed

These are the exact retained serial archive filenames covered by this register:

- `1405-08-26/`: `SOLHostCapture_Archive_1_11172026_14_22_17.log`,
  `SOLHostCapture_Archive_3_11172026_14_30_32.log`.
- `1405-08-27/`: `SOLHostCapture_Archive_1_11172026_19_54_13.log`,
  `SOLHostCapture_Archive_2_11172026_20_01_32.log`.
- `1405-08-29/1/`:
  `SOLHostCapture_Archive_1_11212026_13_56_09.log`,
  `SOLHostCapture_Archive_4_11212026_14_03_07.log`.
- `1405-08-29/1/1405-09-01/2/`:
  `SOLHostCapture_Archive_1_11222026_18_07_59.log`.
- `1405-08-29/2/`:
  `SOLHostCapture_Archive_1_11212026_16_12_06.log`,
  `SOLHostCapture_Archive_3_11212026_16_19_25.log`.
- `1405-08-29/3/`:
  `SOLHostCapture_Archive_1_11212026_20_26_27.log`,
  `SOLHostCapture_Archive_5_11212026_20_32_53.log`.
- `1405-09-02/1/`:
  `SOLHostCapture_Archive_1_11222026_20_34_02.log`,
  `SOLHostCapture_Archive_3_11222026_20_37_46.log`.
- `1405-09-02/2/`:
  `SOLHostCapture_Archive_14_11232026_15_02_51.log`.
- `1405-09-02/3/`:
  `SOLHostCapture_Archive_1_11232026_20_19_47.log`,
  `SOLHostCapture_Archive_3_11232026_20_24_40.log`.
- `1405-09-02/4/`:
  `SOLHostCapture_Archive_11_11242026_13_44_31.log`.
- `1405-09-02/3/1405-09-04/2/`:
  `SOLHostCapture_Archive_9_11252026_18_25_44.log`.

The `1405-08-25/` bundle has `bootfile.txt` rather than an SOL archive. Its
screen recording is present but was not reviewed frame-by-frame. A separate
single still in `1405-08-29/1/1405-09-01/1/` is outside the HOB dashboard
sequence summarized above. The `/1405-09-02/4/` recording was decoded at
five-second intervals and reviewed at the Shell, Linux splash, and end states;
the capture filename starts at 09:09:14 on 2026-11-24. VGA filenames and exact
observed states for the central OS handoff sets are listed in the linked
detailed reports.

## Overall conclusion

The evidence shows that the apparent stop varies across attempts: some traces
stop at the inserted preboot gate, other screens reach an interactive Shell,
and earlier separate SOL runs show successful EBS return. For the earlier
`1405-09-02/3/` screen sequence, the Shell is present and an apparent
`BOOTX64.EFI` attempt is visible, but its SOL artifacts are older/incomplete
and the last still is clipped. The subsequent `/4/` capture shows that a
separate attempt completed image loading and EBS cleanup, then remained at the
Kali splash without visible progress. Neither set yet shows Linux console
output or a complete OS boot.

The custom-firmware OS failure cause therefore remains **unresolved**. The
`1405-09-02/4/` serial/video session shows the Shell-launched Kali image
loading, EBS map-key acceptance, all logged firmware cleanup returning, and
`OS EBS CORE RETURNING status=EFI_SUCCESS`. The video then remains on the Kali
`Loading Linux` splash without visible progress for about two minutes, and
firmware trace text remains visible despite the VGA-restore routine's returned
marker. This moves the control-flow boundary beyond firmware EBS cleanup, but
does not prove the framebuffer contents were clean. The kernel was launched
with `quiet splash` and no Linux serial-console options; a static splash cannot
distinguish a kernel stall from hidden boot progress or a graphics/console
problem. The user's report that the original BIOS boots
the same OS is evidence for a custom-firmware compatibility or handoff
difference, but without matched original/custom ROM hashes it does not
identify the differing handoff data. The serial-first firmware change removes VGA row
redraw spam while retaining VGA output and structured serial markers. Its
successful build and payload-string check establish packaging only; it has
not been validated on the board.

The newer `/1405-09-02/3/1405-09-04/2/` bundle again records successful EBS
cleanup (`map_key=0x576B`, `OS EBS core returning status=EFI_SUCCESS`) and a
Kali splash still visible at the 5:31 video end. Its HOB-list failure is
followed by continued Shell and Kali execution, so it is not shown to cause
this stall. The capture lacks Linux serial output, network reachability
results, and a flashed-ROM readback hash. It therefore does not yet justify a
firmware behavior change or identify a Linux fault. Use the documented
one-time verbose GRUB parameters, capture raw SOL/VGA together, test
reachability if the splash freezes, and record the boot entry and ROM hash
before selecting a targeted fix.

### Duplicate capture copied to 1405-09-07 — reviewed 2026-11-28

The supplied `/home/uefi/workspace/logs/1405-09-07/` folder contains the same
three artifacts as `1405-09-02/3/1405-09-04/2/`. SHA-256 comparison confirms
that the SOL log, video, and still are byte-identical; treat this folder as a
duplicate, not as a new boot attempt.

| Artifact | SHA-256 | Observation |
| --- | --- | --- |
| `SOLHostCapture_Archive_9_11252026_18_25_44.log` (691 lines) | `9f16cbfedc535edb4b59210c4737be1264e8acfcd7652d9bc65190bef11e0402` | Serial trace reaches Shell, launches Kali's x86-64 EFI image, accepts EBS map key `0x576B`, and ends with `OS EBS core returning status=EFI_SUCCESS`. |
| `Screencast from 25-11-26 13_50_04.m4v` (5:31) | `64d137639c4bcb5ee40dc3949237cd5bf984560f75397deeec9160882c5b7ed6` | Shows Shell and Kali startup; the Kali splash remains visible through the recording's end. |
| `Screenshot from 2026-11-25 13-55-50.png.jpeg` (717x32) | `5ceb3f6b380877690ec4f6d932ec32d60d5b0dfd46654b2e8c859c5dff2dbf2d` | Too narrow to read or establish an additional boot state. |

#### Boot status from this capture

| Area | Evidence | Assessment |
| --- | --- | --- |
| USB DXE driver entry | All 8 configured USB drivers report load and entry success; the USB status page times out waiting for input and returns to boot flow. | Driver loading/entry succeeded; timeout is not evidence of a driver failure. |
| DXE dispatch | 77 drivers loaded and executed; 0 load failures, 0 execution failures, 0 pending. | DXE dispatch completed for this run. |
| USB and storage | One host controller is ready; 6 USB paths and 7 interfaces enumerate. Twelve Block I/O handles are found. Eight USB removable handles report no media; internal SCSI disk/partitions report media present, and one internal filesystem opens successfully. | Internal filesystem is available. USB no-media polling is observed but not tied to the Kali stall. |
| HOB and preboot checks | HOB validation fails with `end pointer before HOB list`. Dashboard summary is 11 checks, 1 failure, 0 warnings. The log reports passing memory-map, ACPI RSDP/root, CPU topology, GOP, Block I/O, filesystem, console, and BootOrder checks. | HOB validation is a real reported failure, but the same run proceeds to Shell and Kali; causation is not shown. |
| Shell and EFI image | Shell is reached; `FS0:\EFI\BOOT\BOOTX64.EFI` launches a nested 14,512,128-byte x86-64 Kali image. Options include Kali `7.0.12+kali-amd64`, root UUID `dbc71360-463d-4850-b9d8-b1cce9ebe2b4`, and `ro quiet splash`. | Firmware image discovery/loading and Shell handoff succeeded. |
| EDK2 ExitBootServices | EBS map key `0x576B` is accepted. Logged notifications and cleanup return, followed by `OS EBS core returning status=EFI_SUCCESS`. | EDK2 reaches its final logged EBS return checkpoint. This does not establish Linux boot completion. |
| Linux after handoff | VGA remains on the Kali splash through 5:31. No Linux serial messages, panic, login, desktop, or network reachability result are present. | Linux progress and the failure cause remain unknown. `quiet splash` hides useful output. |
| Tested ROM identity | No full-chip readback hash accompanies the capture. Newer `[GX-EBS-MAPCHECK]`, memory-map snapshot, ACPI inventory, and final pre-return markers are absent from this log. | Cannot verify that the latest diagnostic ROM was flashed or attribute this run to a specific ROM. |

Two XHCI `STALL_ERROR` messages occur at Shell. They are not shown to cause
the later Kali stall. Likewise, the HOB failure does not stop this run before
Shell or image launch. The evidence locates the last confirmed firmware point
at successful EBS cleanup; it does not distinguish a Linux stall from progress
hidden by `quiet splash` or a graphics/console problem.

For a decisive follow-up, boot once with verbose Linux/early-serial options,
capture raw SOL and VGA continuously from the same reset, check ping/SSH if
the display freezes, and record the selected boot entry plus the flashed
full-chip ROM readback hash. Compare the first Linux output with the final EBS
marker before selecting a firmware change.

For the next test, capture unfiltered SOL from reset until the OS progresses
or fails, record VGA continuously during that same reset, and identify the
flashed ROM by full-chip readback SHA-256. Preserve `GX-BDS`, `GX-BOOT`,
`OS START ENTRYPOINT begin`, all `GX-EBS` records, and `OS EBS CORE RETURNING`,
then compare the last marker to the first Linux EFI-stub/kernel output.

## Kali low-memory panic — logs reviewed 2026-12-08

The two text artifacts in
`/home/uefi/workspace/logs/1405-09-17/kernel-log-txt/` are kernel logs, not
firmware serial logs or screenshots:

| Artifact | SHA-256 | Observations |
| --- | --- | --- |
| `kali_live_2025_04-log.txt` | `0483d75d59f7e4f3d6b26f085f2995378c592f71e4c9ff987dcc3dacbff365a4` | Kali Live kernel `6.16.8+kali-amd64`; at 3.412 s reports `No sub-1M memory is available for the trampoline`; at 27.312691 s panics `Real mode trampoline was not allocated`. |
| `ubuntu-26.06-log.txt` | `ecda6a0d5ca5132b684ac138a29108ea0f2125612496c86176150b221740f955` | Despite the filename, its command line boots installed Kali kernel `7.0.12+kali-amd64` and the Kali root UUID. It reports no sub-1M trampoline memory at 3.232 s, then the same panic at 27.961411 s. |

Both failures occur after Linux has started, not during EFI image loading or
EBS. The installed Kali log proceeds through initramfs root setup before the
panic. The Fedora 45 log from
`/home/uefi/workspace/logs/1405-09-09/dmesg_full.txt` is a useful contrast: it
reports EFI `mem00` as Conventional memory `0x1000–0x9ffff` and continues to a
working Live environment. Its hash is
`bc06d017bb740475cd79bb59819873ace92f521b064ab25c552f9777867790c8`.

The Kali captures do not provide equivalent memory-map evidence. The installed
Kali log prints an EFI map whose first descriptor is Conventional memory at
`0x100000`; it has no descriptor below 1 MiB. The Kali Live log does not print
the EFI descriptor inventory. It logs page zero changing from usable to
reserved and removes `0xa0000–0xfffff` as usable, but does not show the initial
E820 entries or the memblock ranges Linux used for the trampoline allocation.
Its panic therefore cannot yet be attributed to a missing low EFI descriptor
from this capture alone.

Source inspection found a matching EDK II handoff defect. Coreboot G4DEL
`src/soc/intel/xeon_sp/uncore.c` registers `0x0–0xa0000` as conventional RAM.
EDK II reserves the first page for the coreboot header, then describes
`0x1000–0x9ffff` as system memory but had omitted
`EFI_RESOURCE_ATTRIBUTE_TESTED`. DXE GCD maps system memory without that bit
to Reserved, not System Memory, so Linux cannot receive it as Conventional.
The PEI HOB now includes `TESTED`, consistent with the confirmed coreboot RAM
range. This is the strongest source-level explanation for the installed Kali
map, but is not yet a complete explanation for the Kali Live panic: that
capture lacks the EFI, full E820, and memblock details needed to prove the
range Linux could allocate from.

The Fedora descriptor proves that at least one successful boot exposed this
range as Conventional; the installed Kali EFI map starts at 1 MiB, while the
Kali Live EFI map is absent from its log. Later review of the configured build
selection found `.config` pinned to `origin/fix/os-startup`; its EDK II source
lacked `TESTED`. The Dec 8 15:03 ROM and ZIP were built from that uncorrected
revision and must not be used to validate the fix. ROM SHA-256:
`f3ca37b31ce0f182fb3a4847629cad2ec5b1a9cfd381ee9cb5ea6b0e5ef51d43`; ZIP
SHA-256: `e27c99a1c2f7f74c3a57e1154ad52bfc894ec5d74a66074b757e2c315db587d9`.
EDK II commit `3164a9ddbb` has now been pushed to `origin/fix/os-startup`, the
revision selected by the configured build. A clean `make -j8` on 2026-12-09
checked out that exact commit and succeeded. The resulting 64 MiB
`build/coreboot.rom` SHA-256 is
`685d22d28a65f29114613c1af6ba61d2b8639154fc9b5c6b65fa6b2d05e1138b`; its
filesystem creation time is 2026-12-09 10:54:10 +04 (Asia/Muscat). The fresh
`build/coreboot-rom-20261209.zip` passed `unzip -t` and has SHA-256
`9b61c051cae76a0ebe5e06f0e2a4d953d31535b4a2f124fb78ad898b235049fa`. This
is a build artifact, not a flash-chip readback. The replacement still needs a
full-chip readback hash and a Shell map showing `0x1000–0x9ffff` as Available
before it can be considered validated.
See the [Kali boot trace](g4del_kali_boot_trace.md) and
[problem ledger](g4del/problem_ledger.md) for the Sep 18 captures.

## Shell memory map and Ubuntu trampoline panic — logs reviewed 2026-12-09

The two videos in `/home/uefi/workspace/logs/1405-09-18/` have SHA-256
`f694ed05f10d64450d97b142ecddeeb6502aabf086402bc3bb22ce92528425d7`
(`Screencast from 09-12-26 08_35_39.m4v`) and
`12244d2bce3885c400b3206b46913850e185f603ef7ebbfe5a848d47185d34e0`
(`Screencast from 09-12-26 08_40_01.m4v`). The first shows the UEFI Shell
`memmap -b`: its Available descriptors begin at `0x100000`; no descriptor
covers `0x1000–0x9ffff`. The second shows Ubuntu kernel
`7.0.0-30-generic` starting under EDK II, reporting `No sub-1M memory is
available for the trampoline` at about 3.2 seconds and panicking at about
27.8 seconds with `Real mode trampoline was not allocated`.

The capture proves the firmware map used in this run still lacked the low
range and that the Linux failure persisted. Build provenance explains the
likely mismatch: the Dec 8 build selected `origin/fix/os-startup` while that
remote revision still lacked `EFI_RESOURCE_ATTRIBUTE_TESTED`; the HOB fix
commit was not in the branch selected by the build. Commit `3164a9ddbb` is now
on that branch and was selected for the successful clean build recorded
above. No chip readback hash is present for these videos, so they cannot
identify the exact ROM bytes. Flash and identify the replacement build on the
board before attributing any new capture to the corrected source.

## Documentation navigation

[Documentation index](README.md) · [Current G4DEL guide](g4del_boot_menu/README.md) · [Glossary](g4del_boot_menu/glossary.md) · [Evidence and images](g4del_boot_menu/evidence_and_images.md) · [Commit audit](g4del_boot_menu/commit_audit.md)
