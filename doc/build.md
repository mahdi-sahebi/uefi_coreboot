# Gooxi G4DEL: how to build and inspect the firmware

![Visual table of contents for Gooxi G4DEL: how to build and inspect the firmware](images/cards/build.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This guide describes how to prepare a host, configure the G4DEL coreboot
target, assemble the paired EDK2 payload, verify the factory flash regions,
and interpret the Debug serial/SOL and HOB handoff paths. It covers the
source and build procedure only. A successful build or image comparison is
not evidence that the board boots, displays the menu, accepts input, or
launches the UEFI Shell. Use the [current G4DEL guide](g4del_boot_menu/README.md)
and its [evidence boundary](g4del_boot_menu/README.md#current-status) for
what has actually been observed on hardware.

[Documentation index](README.md) · [Current G4DEL guide](g4del_boot_menu/README.md) · [Flash layout](01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md) · [Factory inventory](g4del/factory_image_inventory.md) · [Image inspection](inspection/server_bin_memory_layout.md)

## 1. Host packages and toolchain

The build runs on Linux from the coreboot checkout. The host packages listed
in the coreboot tutorial are sufficient for the Python/FSP helpers and the
usual build dependencies. On Debian or Ubuntu:

```sh
sudo apt-get update
sudo apt-get install bison build-essential curl flex git gnat \
  libncurses-dev libssl-dev zlib1g-dev pkgconf python3 python3-pil
```

The G4DEL FSP split step uses `python3`, not `python`, and the EDK2 logo
conversion step accepts Pillow. `file`, `stat`, `sha256sum`, and the built
`cbfstool`/`ifdtool` are used for image checks. UEFIExtract and `binwalk` are
optional inspection extras; neither is required for a coreboot build.

Coreboot can build its own cross toolchain. The relevant targets are:

```sh
make help_toolchain
make crossgcc-i386 CPUS="$(nproc)"
make crossgcc CPUS="$(nproc)"
```

`crossgcc-<arch>`, `crossgcc-clean`, `test-toolchain`, `iasl`, `nasm`, and
`clang` are also listed by `make help_toolchain`. A system toolchain can be
used for a local experiment, but record which compiler and toolchain were
used for any image hash that will be cited later.

The G4DEL build expects the Eagle Stream FSP repository content at
`3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd`. Coreboot runs
`3rdparty/fsp/Tools/SplitFspBin.py` to split that full FSP image into the
`Fsp_T.fd`, `Fsp_M.fd`, and `Fsp_S.fd` components. The current configuration
also enables `FSP_T_XIP`, `FSP_M_XIP`, and `FSP_CAR`; do not assume that a
different FSP binary has the same header or component layout.

## 2. Source, branch, and configuration

The local workspace is `/home/uefi/workspace/uefi_coreboot`. The checked-in
G4DEL defconfig is `configs/config.gooxi_g4del`. The firmware baseline in
this documentation is the merge base of the `dasharo` branch and the current
source, `f1306aef2b17fd2d2e9fec0024b0b4812309767a`; the current paired
payload source is the external EDK2 branch `feature/boot-menu` at
`88fb535c9b771ddcd826fba5d788a4d14b1be707` (31 commits after
`609f681c4d`). The paired EDK2 tree is an external checkout; it is not part
of the 127-commit coreboot count.

The G4DEL configuration selects:

| Setting | Value / effect |
| --- | --- |
| `CONFIG_VENDOR_GOOXI`, `CONFIG_MAINBOARD_DIR` | `gooxi/g4del`, part number `G4DEL` |
| `CONFIG_BOARD_ROMSIZE_KB_65536` | 64 MiB (`0x04000000`) SPI image |
| `CONFIG_MAX_SOCKET`, `CONFIG_DIMM_MAX` | Up to two sockets and a 32-DIMM configuration ceiling; these are not populated-hardware counts |
| `CONFIG_CONSOLE_SERIAL`, `CONFIG_TTYS0_BASE` | Serial console using the captured AST SOL UART at `0x2f8` |
| `CONFIG_EDK2_DEBUG`, `CONFIG_EDK2_HAVE_EFI_SHELL`, `CONFIG_EDK2_SERIAL_SUPPORT` | Debug EDK2 payload with Shell and serial support |
| `CONFIG_EDK2_REPO_CUSTOM`, `CONFIG_EDK2_REPOSITORY` | `https://github.com/mahdi-sahebi/uefi_edk2.git` |
| `CONFIG_EDK2_TAG_OR_REV` | `origin/feature/boot-menu` (a moving branch reference) |
| `CONFIG_EDK2_USE_EDK2_PLATFORMS`, `CONFIG_EDK2_PLATFORMS_TAG_OR_REV` | Tianocore edk2-platforms at `9ef9bcef5090effeb569f61c8585795fdb41d41d` |
| `CONFIG_EDK2_BOOT_TIMEOUT` | 10 seconds |
| `CONFIG_GENERIC_LINEAR_FRAMEBUFFER`, `CONFIG_LINEAR_FRAMEBUFFER` | Export a linear framebuffer for EDK2 graphics |
| `CONFIG_EDK2_BOOTSPLASH_FILE` | `Documentation/coreboot_logo.bmp` |
| `CONFIG_SMMSTORE`, `CONFIG_SMMSTORE_V2`, `CONFIG_SMMSTORE_SIZE` | SMMSTORE v2, 256 KiB (`0x40000`) |
| `CONFIG_EDK2_DISABLE_TPM` | TPM support disabled for this local bring-up build |
| `CONFIG_DO_NOT_TOUCH_DESCRIPTOR_REGION` | Preserve the supplied descriptor region |
| `CONFIG_FSP_PUBLISH_MBP_HOB` | Publish the FSP MBP/HOB information for the payload path |
| `CONFIG_MAINBOARD_DO_NATIVE_VGA_INIT`, `CONFIG_DRIVERS_ASPEED_AST2050` | ASPEED VGA driver selection; linear graphics is the current EDK2 display path |

The optional flags that turn on extra USB or menu diagnostics must be read
from the resulting `.config`; do not infer them from the board name alone.
The current defconfig disables the default G4DEL USB diagnostic overlay
(`aa5a13cfeb`) while retaining linear graphics. The paired EDK2 revision is
a branch, so a new build can resolve to a different commit than the recorded
source snapshot. Record the resolved EDK2 HEAD with every new image.

To configure the target from the checked-in defconfig:

```sh
make defconfig KBUILD_DEFCONFIG=configs/config.gooxi_g4del
```

Then confirm the effective settings, especially the UART base, payload
repository/revision, SMMSTORE size, and graphics options:

```sh
grep -E 'CONFIG_(BOARD_GOOXI|MAINBOARD_DIR|ROM_SIZE|TTYS0|SERIAL|EDK2|SMMSTORE|LINEAR_FRAMEBUFFER|GENERIC_LINEAR|FSP_PUBLISH|DRIVERS_ASPEED)' .config
```

## 3. Local factory-image inputs

The factory image is a local build input and must not be committed. The
known G4DEL factory image used for the documented inventory is
`/home/uefi/workspace/gooxie_bios/server.bin`:

| Property | Value |
| --- | --- |
| Size | 67,108,864 bytes (64 MiB) |
| SHA-256 | `db303ef4cefe79372f508f061d4dafe79cb5d98cfcb84127a7297b4c88100465` |

Inspect it non-destructively first:

```sh
util/ifdtool/ifdtool -p lbg -d /home/uefi/workspace/gooxie_bios/server.bin
python3 util/g4del_stock.py /home/uefi/workspace/gooxie_bios/server.bin
python3 util/g4del_stock.py /home/uefi/workspace/gooxie_bios/server.bin \
  --extract deps/blobs/mainboard/gooxi/g4del
```

The extractor writes `descriptor.bin`, `gbe.bin`, `me.bin`, and
`device_exp1.bin` only when `--extract` is supplied. The current G4DEL
defconfig points at the tracked-layout ASRock SPC741D8 paths
`deps/blobs/mainboard/asrock/spc741d8/{descriptor,gbe,me}.bin` and leaves
`CONFIG_HAVE_DEVICE_EXP1_BIN` unset. If the locally extracted G4DEL blobs or
the Device Exp1 region are intentionally used, update `CONFIG_IFD_BIN_PATH`,
`CONFIG_ME_BIN_PATH`, `CONFIG_GBE_BIN_PATH`, and the optional
`CONFIG_DEVICE_EXP1_BIN_PATH` in menuconfig, then verify the resulting image.
Do not assume the ASRock-layout blobs are byte-identical to this board's
factory data without a hash/region comparison.

The factory BIOS region is deliberately not carried into the new image:
coreboot's `COREBOOT` CBFS and the paired EDK2 payload replace the vendor
BIOS. The 256 KiB `SMMSTORE(PRESERVE)` region is a preserved coreboot
subregion inside `SI_BIOS`, not a sixth Intel descriptor region.

## 4. Build and inspect the ROM

From the configured tree, the build is:

```sh
make clean
make -j"$(nproc)"
```

`make -j6` is equivalent on a six-job host; choose a job count appropriate
for the available CPU and memory. `make clean` removes build outputs and
payload build trees but keeps `.config`; it does not turn the host into a
verified board test.

The expected local artifacts are:

```sh
stat -c '%n %s bytes' build/coreboot.rom build/UEFIPAYLOAD.fd
sha256sum build/coreboot.rom build/UEFIPAYLOAD.fd
```

`build/coreboot.rom` is 67,108,864 bytes (64 MiB). The current local rebuild
on 2026-12-26 has SHA-256
`687e6f87b666f5e5e94af8d84982cd29f2c6003d145191269e9531be4367d477`;
`build/UEFIPAYLOAD.fd` is 14,876,672 bytes with SHA-256
`a9c5ffe8137a34d62734488e7d96b34ece564ccb090dda41d5dcb4b16b58362b`.
The EDK2 payload is packaged into the CBFS payload region as
`UEFIPAYLOAD.fd`; the exact payload hash changes when the moving
`origin/feature/boot-menu` reference or the build host state changes.
For the Dasharo-repository variant (native crossgcc and Docker routes), see
[Building from Dasharo repositories](02_dasharo_project/dasharo_build_guide.md).

Inspect the assembled image without flashing it:

```sh
util/ifdtool/ifdtool -p lbg -d build/coreboot.rom
build/cbfstool build/coreboot.rom layout
build/cbfstool build/coreboot.rom print
python3 util/g4del_stock.py /home/uefi/workspace/gooxie_bios/server.bin \
  --compare build/coreboot.rom
python3 util/g4del_stock.py build/coreboot.rom --verify-layout
```

`--compare` checks the descriptor, GbE, ME, and Device Exp1 regions against
the built image; with `HAVE_DEVICE_EXP1_BIN` disabled, a Device Exp1
difference is expected until that input is enabled or intentionally
handled. `--verify-layout` checks the built image's FMAP boundaries and
BIOS subregions.
The expected layout is:

| Region | Offset | Size | Role |
| --- | ---: | ---: | --- |
| `SI_DESC` | `0x00000000` | `0x00001000` | Intel flash descriptor input |
| `SI_GBE` | `0x00001000` | `0x00002000` | GbE NVM input |
| `SI_ME` | `0x00003000` | `0x02fed000` | ME/CSE input |
| `SI_DEVICEEXT` | `0x02ff0000` | `0x00010000` | Device Exp1 region (not enabled by the current defconfig) |
| `SI_BIOS` | `0x03000000` | `0x01000000` | New coreboot/EDK2 BIOS area |
| `SMMSTORE` | `0x03000000` | `0x00040000` | Preserved SMMSTORE v2 |
| `BOOTSPLASH` | `0x03040000` | `0x00100000` | CBFS boot-logo asset |
| `FMAP` | `0x03140000` | `0x00000800` | Generated flash map |
| `COREBOOT` | `0x03140800` | `0x00ebf800` | Coreboot CBFS, FSP, and payload |

To verify the splash and payload entries specifically:

```sh
build/cbfstool build/coreboot.rom print -r BOOTSPLASH
build/cbfstool build/coreboot.rom print -r COREBOOT
```

A `layout` or hash check verifies image assembly, not the contents of the
physical SPI chip. Keep the factory image and extracted blobs outside Git.

## 5. Debug serial and SOL

The captured SOL route is COM2 at `0x2f8`, 115200 baud, with the AST2600
Super I/O configuration ports at `0x2e/0x2f` and ASPEED SUART1 selected.

| Layer | Source behavior | What to check in a new capture |
| --- | --- | --- |
| Bootblock | `src/mainboard/gooxi/g4del/bootblock.c` opens the PCH LPC decode windows for COM1/COM2, enables the AST2600 Super I/O at `0x2e/0x2f`, and configures SUART1 at `CONFIG_TTYS0_BASE`. | Early coreboot output appears at 115200 8N1 on the intended BMC SOL channel. |
| Romstage / FSP-M | `src/mainboard/gooxi/g4del/romstage.c` enables FSP-M serial diagnostics and points them at the same UART. | FSP-M messages and the memory-training/romstage handoff are readable; do not interpret a boot-menu result from them. |
| Coreboot ramstage | `src/mainboard/gooxi/g4del/ramstage.c` logs `[GX-CONFIG]`, `[GX-FMAP]`, and `[GX-GFX]` diagnostics before payload load. | The effective board configuration and FMAP bounds match the ROM being tested. |
| EDK2 payload | The payload wrapper passes `SOL_UART_BASE=0x2f8` and `PcdSerialRegisterBase=0x2f8`; SEC opens its serial backend before its first marker, and DXE/BDS/menu/Shell emit their own checkpoints. | Pair `begin`/`entry` markers with `complete`/`returned`/status markers. A printed marker proves entry, not completion. |

The payload makefile forwards the board serial settings from
`payloads/external/edk2/Makefile`. The default EDK2 DSC UART base is `0x3f8`
and is overridden by that wrapper for the G4DEL target. The current build
has `CONFIG_EDK2_DEBUG=y`, `CONFIG_EDK2_SERIAL_SUPPORT=y`,
`CONFIG_EDK2_DUAL_SERIAL_DEBUG=y`, `CONFIG_EDK2_CBMEM_LOGGING=y`,
`CONFIG_EDK2_PRINT_SOL_STRINGS=y`, and serial-redirection defaults enabled.
CBMEM logging is selected, but the debug target uses the direct 16550/serial
path; do not assume that selecting CBMEM logging changes the early SEC/DXE
serial backend.

Before a hardware capture, start the BMC SOL logger before reset and record:

- the exact flashed ROM hash and the resolved EDK2 commit;
- 115200 8N1 BMC SOL from reset through menu/Shell interaction;
- local VGA or BMC remote-console output separately where available;
- the first missing return or status marker, if the trace stops.

Useful marker groups include `[CB-DIAG]`, `[GX]`, `[EDK2-DIAG]`,
`[GX-VGA]`, `[GX-DXE]`, `[GX-BDS]`, `[GX-MENU]`, and `[GX-SHELL]`. The
literal identifier `VGA0` is not present in the documented source; refer to
the VGA/GOP/framebuffer path rather than inventing a `VGA0` object. The
historical serial/VGA evidence and its limits are recorded in
[the capture register](g4del_serial_vga_capture_register.md) and
[the current guide's boot enablement page](g4del_boot_menu/boot_enablement.md).

## 6. HOB handoff between coreboot and EDK2

HOBs are the handoff records used by the coreboot/FSP payload path. There
are two related header views in the trees, and they must not be confused:

- Coreboot's minimal `<fsp/util.h>` model defines `struct hob_header` as
  `{ uint16_t type; uint16_t length; } __packed;` (4 bytes). Its
  `struct hob_resource` adds a 16-byte `owner_guid`, `type`,
  `attribute_type`, and 64-bit `addr`/`length`.
- EDK2's PI definition in `MdePkg/Include/Pi/PiHob.h` defines
  `EFI_HOB_GENERIC_HEADER` as `{ UINT16 HobType; UINT16 HobLength;
  UINT32 Reserved; }` (8 bytes). The PI handoff table
  (`EFI_HOB_HANDOFF_INFO_TABLE`) is 0x38 bytes and must be the first HOB;
  the end marker is `EFI_HOB_TYPE_END_OF_HOB_LIST` (`0xFFFF`).

### Coreboot producer side

Coreboot's Intel FSP2 driver stores the HOB list pointer in CBMEM under
`CBMEM_ID_FSP_RUNTIME` (`0x52505346`) and exposes it through
`fsp_get_hob_list()`, `fsp_hob_iterator_init()`, and the resource/GUID
iterator helpers in `src/drivers/intel/fsp2_0/hand_off_block.c`. During
RAM init `fsp_get_hob_list()` returns the stage-local pointer; later stages
read the CBMEM entry. The old `CBMEM_FSP_HOB_PTR` definition (`0x614`) and
`CBMEM_ID_HOB_POINTER` lookup in `prog_loaders.c` are not the primary FSP2
storage path. The active G4DEL configuration has
`CONFIG_FSP_PUBLISH_MBP_HOB=y`; this controls publication of the FSP MBP
HOB and is separate from the SMMSTORE Kconfig. `fsp/util.h` also defines the
HOB type constants `HOB_TYPE_HANDOFF` (`0x0001`),
`HOB_TYPE_RESOURCE_DESCRIPTOR` (`0x0003`),
`HOB_TYPE_GUID_EXTENSION` (`0x0004`), `HOB_TYPE_FV`/`FV2`
(`0x0005`/`0x0009`), and `HOB_TYPE_END_OF_HOB_LIST` (`0xFFFF`).

At payload loading, `src/lib/prog_loaders.c` obtains the HOB list pointer
from `fsp_get_hob_list()` (falling back to the CBMEM pointer), logs that the
handoff is ready, and passes the pointer as the payload entry argument. The
active code also has a HOB verification path that walks headers using the
8-byte PI generic-header length; the earlier 4-byte-only comments are not a
license to parse an EDK2 PI header as four bytes. Remember that a HOB list
can contain an `END_OF_HOB_LIST` after all real entries and that a payload
entry marker alone does not prove later PEI/DXE progress.

### EDK2 consumer side

The G4DEL payload receives the coreboot HOB/list argument at SEC entry. In
this tree the payload package describes its consumed and produced GUIDs in
`DasharoPayloadPkg/DasharoPayloadPkg.dec` and its build graph in
`DasharoPayloadPkg/DasharoPayloadPkg.dsc`.

The main G4DEL HOB flow is:

1. `DasharoPayloadPkg/SecCore/SecMain.c` receives the bootloader parameter
   and configures the serial and early VGA diagnostics before establishing
   the PEI handoff.
2. `DasharoPayloadPkg/BlSupportPei/BlSupportPei.c` validates/parses memory
   and platform records, installs PEI memory, and publishes GUID extension
   HOBs. It creates graphics information and graphics-device HOBs
   (`gEfiGraphicsInfoHobGuid`, `gEfiGraphicsDeviceInfoHobGuid`), validates
   SMMSTORE geometry before publishing `gEfiSmmStoreInfoHobGuid`, and
   publishes `gUefiSystemTableInfoGuid` and `gUefiAcpiBoardInfoGuid` for
   later consumers. Its `[EDK2-DIAG] BlSupportPei complete ...` line reports
   the resulting ACPI and SMMSTORE HOB pointers.
3. `DasharoPayloadPkg/BlSupportDxe/BlSupportDxe.c` looks up the system-table
   HOB (`gUefiSystemTableInfoGuid`) and graphics HOB
   (`gEfiGraphicsInfoHobGuid`) with `GetFirstGuidHob()`; the ACPI platform
   path also consumes `gUefiSystemTableInfoGuid`. The PEI-side SMMSTORE
   HOB and graphics HOBs are therefore producer/consumer contracts, not
   free-standing diagnostic prints.

When reviewing a new SOL trace, require the producer's status and completion
markers to precede the consumer side: SMMSTORE `flash-info HOB ready` and a
successful validated publish, `BlSupportPei complete`, the DXE IPL handoff,
`[GX-DXE] serial entry`, and then BDS/menu markers. If one side is missing,
inspect the producer and its bounds checks before attributing the failure to
the next stage. The complete source-level sequence is documented in the
[EDK2 bring-up guide](../payloads/external/edk2/workspace/mahdi-sahebi/doc/g4del_porting_and_debugging.md);
the paired EDK2 guide explains the platform source layout and common
bring-up/debugging steps for adding new payload helpers without editing
unrelated modules at
[g4del_porting_and_debugging.md](../payloads/external/edk2/workspace/mahdi-sahebi/doc/g4del_porting_and_debugging.md).

## 7. Acceptance boundary and documentation ownership

A build, an image hash, a successful `cbfstool layout`, and a factory-region
comparison are **static/build evidence**. They do not prove:

- that the physical BMC SOL UART is routed end to end on the board;
- that an attached display shows the splash, menu, or Shell;
- that keyboard or redirected serial input is connected and processed;
- that the currently flashed SPI chip contains the tested image; or
- that an operating system boots after `ExitBootServices`.

The board acceptance sequence remains reset-to-menu SOL plus working input
and an interactive Shell prompt. Record any future capture with its date,
image hash, EDK2 revision, persistence method, and observed output.

Coreboot documentation belongs in this repository under `doc/`; EDK2
documentation belongs in the external EDK2 repository under `doc/`. The
nested checkout is at
`payloads/external/edk2/workspace/mahdi-sahebi`; its G4DEL bring-up and
debugging guide is [g4del_porting_and_debugging.md](../payloads/external/edk2/workspace/mahdi-sahebi/doc/g4del_porting_and_debugging.md).
Do not move EDK2 instructions into this coreboot tree or vice versa.

---

## Documentation navigation

[Documentation index](README.md) · [Current G4DEL guide](g4del_boot_menu/README.md) · [Flash layout](01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md) · [Factory inventory](g4del/factory_image_inventory.md) · [Image inspection](inspection/server_bin_memory_layout.md)
