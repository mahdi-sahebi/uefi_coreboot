# FSP-T, FSP-M, and FSP-S on G4DEL

![Visual table of contents for FSP-T, FSP-M, and FSP-S on G4DEL](../images/cards/g4del_boot_menu-fsp.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

Intel's Firmware Support Package (FSP) supplies binary silicon initialization,
memory training, and temporary-RAM setup for the Sapphire Rapids-SP platform.
Coreboot does not reimplement those algorithms. It embeds three FSP
components, prepares their configuration (the Updatable Product Data, UPD),
calls their documented entry points, and consumes their returned status and
HOBs. On G4DEL the three blobs come from one `Fsp.fd` and are split at build
time into `Fsp_T.fd`, `Fsp_M.fd`, and `Fsp_S.fd`.

This page separates the FSP package layout, the in-memory image and header
fields, and each API invocation. Source, configuration, and local build
artifacts do not by themselves prove that a particular board reached an
operating system.

## FSP package and build-time split

The G4DEL SoC Kconfig sets:

| Item | Checked-out value |
| --- | --- |
| FSP binary | `3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd` (3,801,088 bytes, `0x3a0000`) |
| Header include path | `3rdparty/fsp/EagleStreamFspBinPkg/Include` |
| FSP specification level | `CONFIG_PLATFORM_USES_FSP2_3=y` |
| FSP binary mode | `CONFIG_PLATFORM_USES_FSP2_X86_32=y` |
| Combined-image handling | `CONFIG_FSP_FULL_FD=y`, `CONFIG_ADD_FSP_BINARIES=y` |
| Component CBFS names | `fspt.bin`, `fspm.bin`, `fsps.bin` |
| FSP-T XIP | `CONFIG_FSP_T_XIP=y`, `CONFIG_FSP_T_LOCATION=0xfffe0000` |
| FSP-M XIP | `CONFIG_FSP_M_XIP=y` |
| FSP-S compression | `CONFIG_FSP_COMPRESS_FSP_S_LZ4=y` |

The split rule is in
[`src/drivers/intel/fsp2_0/Makefile.mk`](../../src/drivers/intel/fsp2_0/Makefile.mk):

```text
python3 3rdparty/fsp/Tools/SplitFspBin.py split -f $(CONFIG_FSP_FD_PATH) \
  -o "$(obj)" -n "Fsp.fd"
```

The tool extracts the three firmware-volume ranges from the combined Intel
image. The resulting local files and their mapping are:

| Component | Role | Range in `3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd` | Size | Split file |
| --- | --- | --- | ---: | --- |
| FSP-S | Silicon init, UPD | `0x000000..0x060000` (FV0) | `0x60000` (393,216 bytes) | `Fsp_S.fd` |
| FSP-M | Memory init, UPD | `0x060000..0x398000` (FV1) | `0x338000` (3,375,104 bytes) | `Fsp_M.fd` |
| FSP-T | Temporary RAM init, UPD | `0x398000..0x3a0000` (FV2) | `0x8000` (32,768 bytes) | `Fsp_T.fd` |

The local split files from 2026-12-26 are recorded in the
[build artifact section](#dated-artifacts-and-checkpoints) and carry the
SHA-256 values needed to distinguish a rebuilt blob from a previous one.
The packaging rule marks each split file as CBFS type `fsp`. FSP-S is
LZ4-compressed at the CBFS layer, while FSP-M and FSP-T are execute-in-place
images whose placement and `ImageBase` fields must agree.

## FSP header layout

Coreboot's 2.x FSP wrapper describes the common FSP header in
[`src/drivers/intel/fsp2_0/include/fsp/info_header.h`](../../src/drivers/intel/fsp2_0/include/fsp/info_header.h).
The header starts at offset `0x94` in the image (`FSP_HDR_OFFSET`), begins
with the signature `"FSPH"`, and is packed. The relevant offsets are:

| Offset | Field | Use in coreboot |
| ---: | --- | --- |
| `0x00` | `Signature` | Must identify an FSP header (`FSPH`). |
| `0x04` | `HeaderLength` | Length of the FSP information header. |
| `0x0a` | `SpecVersion` | FSP specification revision; the G4DEL blob reports `0x23`. |
| `0x0b` | `HeaderRevision` | Header revision; observed `0x06`. |
| `0x0c` | `ImageRevision` | Silicon release revision; observed `0x01010195`. |
| `0x10` | `ImageId` | Eight bytes; observed `$SPR-SP$`. |
| `0x18` | `ImageSize` | Size of the represented FSP image. |
| `0x1c` | `ImageBase` | Relocated base address used with every entry offset. |
| `0x20` | `ImageAttribute` | Component attributes. |
| `0x22` | `ComponentAttribute` | Component selection flags. |
| `0x24` | `CfgRegionOffset` | Offset of the UPD area relative to `ImageBase`. |
| `0x28` | `CfgRegionSize` | Size of the available UPD area. |
| `0x2c` | reserved | Not consumed by coreboot. |
| `0x30` | `TempRamInitEntryOffset` | FSP-T entry point relative to `ImageBase`. |
| `0x34` | reserved | Not consumed by coreboot. |
| `0x38` | `NotifyPhaseEntryOffset` | Notify-phase entry. |
| `0x3c` | `FspMemoryInitEntryOffset` | FSP-M entry. |
| `0x40` | `TempRamExitEntryOffset` | Temporary-RAM teardown entry. |
| `0x44` | `FspSiliconInitEntryOffset` | FSP-S entry. |
| `0x48` | `FspMultiPhaseSiInitEntryOffset` | Multi-phase silicon init entry, if supported. |
| `0x4c` | `ExtendedImageRevision` | Added by FSP 2.3. |
| `0x50` | `FspMultiPhaseMemInitEntryOffset` | Added for later specification support. |

With `ImageBase` relocated by `--xip`, every callable entry is
`ImageBase + entry_offset`; this is why the FSP-T assembly adds both the
value from `ImageBase` and `TempRamInitEntryOffset` before jumping. It also
explains why the FSP coreboot checks compare the loaded program address with
`hdr->image_base` when `FSP_M_XIP=y`.

## FSP-T: temporary RAM in the bootblock

The bootblock path is selected by `CONFIG_FSP_CAR=y` and implemented in
[`src/soc/intel/common/block/cpu/car/cache_as_ram_fsp.S`](../../src/soc/intel/common/block/cpu/car/cache_as_ram_fsp.S).
The SoC's bootblock defines `temp_ram_init_params` in
[`src/soc/intel/xeon_sp/bootblock.c`](../../src/soc/intel/xeon_sp/bootblock.c);
for this tree the FSP 2.3 branch supplies the FSP-T UPD header, microcode
region, code-region base/length, and terminator.

The call has two stages:

1. `cache_as_ram` sets `EBX` to `CONFIG_FSP_T_LOCATION + 0x94`, the
   in-memory location of the FSP information header. It loads the entry
   offset from `0x30(%ebx)`, adds `ImageBase` from `0x1c(%ebx)`, sets a
   small early stack, and jumps to that entry.
2. On success FSP returns the temporary RAM range in `ECX` (start) and
   `EDX` (end). The assembly stores those limits, clears `.bss`, switches to
   the cache-as-RAM stack, and calls `bootblock_c_entry`. `bootblock_c_entry`
   also records a timestamp fallback because FSP-T does not preserve the
   coreboot timestamp registers as expected.

The G4DEL memory map reserves the top `0x100` bytes for FSP-T
(`CONFIG_FSP_T_RESERVED_SIZE=0x100`) in
[`src/arch/x86/car.ld`](../../src/arch/x86/car.ld). The SoC sets
`DCACHE_RAM_BASE=0xfe800000`, `DCACHE_RAM_SIZE=0x1fff00`, and
`DCACHE_BSP_STACK_SIZE=0x40000`; these values, not a generic Ivy Bridge
layout, are the ones that apply here.

The local build sets `CONFIG_FSP_T_LOCATION=0xfffe0000`, and `cbfstool`
passes `--xip` for `fspt.bin`. The relocation is visible in the extracted
FSP-T image: the image base is `0xfffe0000` and the TempRamInit entry offset
from the header is `0x55d`, so the relocated entry is `0xfffe055d`. This is
an address calculation from the build inputs, not evidence that the
bootblock executed that instruction on hardware.

## FSP-M: memory training and board UPDs

Coreboot invokes FSP-M from
[`src/soc/intel/xeon_sp/romstage.c`](../../src/soc/intel/xeon_sp/romstage.c)
through `fsp_memory_init(false)`. The FSP-M wrapper is in
[`src/drivers/intel/fsp2_0/memory_init.c`](../../src/drivers/intel/fsp2_0/memory_init.c);
the board's UPD callback chain is:

1. `platform_fsp_memory_init_params_cb()` in
   [`src/soc/intel/xeon_sp/spr/romstage.c`](../../src/soc/intel/xeon_sp/spr/romstage.c)
   fills the generic SPR debug, directory, KTI, MMCFG, IIO, patrol-scrub,
   and locking UPDs.
2. It calls the weak `mainboard_memory_init_params()` implementation in
   [`src/mainboard/gooxi/g4del/romstage.c`](../../src/mainboard/gooxi/g4del/romstage.c).
3. The G4DEL callback copies the SOL UART base into the FSP-M serial debug
   UPD, disables RMT, keeps the fast-boot and warning settings, and installs
   the provisional two-socket Archer City IIO table with `soc_config_iio()`.

The generic callback also routes FSP-M debug output to
`CONFIG_TTYS0_BASE`, sets `DebugPrintLevel=0xF` and
`serialDebugMsgLvl=0x3`, and forces `X2apic=0` so coreboot controls the
APIC transition. Those are UPD values, not proof that every UPD was accepted
by the silicon.

Because `CONFIG_FSP_USES_CB_STACK=y`, the FSP wrapper uses coreboot's shared
CAR stack rather than switching to a separate stack. The Xeon-SP workaround
`CONFIG_FSP_SPEC_VIOLATION_XEON_SP_HEAP_WORKAROUND=y` places an explicit
`fspm_heap` region in CAR above the `0x150000`-byte FSP-M RC heap and uses
`CONFIG_FSP_TEMP_RAM_SIZE=0x60000` for that region. Those sizes are defined
in [`src/soc/intel/xeon_sp/spr/Kconfig`](../../src/soc/intel/xeon_sp/spr/Kconfig)
and reflected in [`src/arch/x86/car.ld`](../../src/arch/x86/car.ld); an
incorrect heap or stack size can appear as an FSP-M or CAR overflow rather
than as a DRAM-training error.

The G4DEL ROM layout keeps FSP-M in `COREBOOT` and marks it execute-in-place.
`fsp_memory_init()` checks that the loaded FSP-M program base equals the
header's `ImageBase`, then calls `FspMemoryInit` through the 32-bit protected
mode trampoline if required. The post-call handoff:

- records the FSP-M return status and error-info HOB when enabled;
- initializes CBMEM with the FSP reserved-memory range;
- builds the romstage handoff;
- handles MRC cache if `CONFIG_CACHE_MRC_SETTINGS=y` and the platform uses
  the normal post-silicon NVS path.

The SoC selects `FSP_NVS_DATA_POST_SILICON_INIT`, so on this platform the
memory-training NVS data is saved after `FspSiliconInit`, not immediately
after `FspMemoryInit`. The source comments in
[`src/drivers/intel/fsp2_0/Kconfig`](../../src/drivers/intel/fsp2_0/Kconfig)
explain that some Xeon-SP FSPs produce the NVS HOB only at silicon init.

## FSP-S: silicon init and later phases

The ramstage callback chain for silicon initialization is in
[`src/soc/intel/xeon_sp/spr/chip.c`](../../src/soc/intel/xeon_sp/spr/chip.c)
and [`src/drivers/intel/fsp2_0/silicon_init.c`](../../src/drivers/intel/fsp2_0/silicon_init.c).
`chip_init()` prints the G4DEL `[GX-FSP] FspSiliconInit begin` marker, then
calls `fsp_silicon_init()`. The wrapper loads `fsps.bin` from CBFS, copies
the UPD region to RAM, verifies the UPD signature, calls
`platform_fsp_silicon_init_params_cb()`, and invokes the FSP-S entry.
`platform_fsp_silicon_init_params_cb()` delegates to the board callback
`mainboard_silicon_init_params()`, which is currently the weak no-op for
G4DEL; the platform defaults and any generic SoC UPDs therefore matter.

The wrapper supports FSP's optional `FspMultiPhaseSiInit` only when
`FSPS_USE_MULTI_PHASE_INIT` is enabled and the header's multiphase entry
offset is non-zero. Do not infer that the G4DEL image uses multiphase
silicon init merely because the header defines the field. After FSP-S returns,
`fsp_silicon_init()` saves memory-training data when
`FSP_NVS_DATA_POST_SILICON_INIT` and `CACHE_MRC_SETTINGS` are both selected.

The FSP-S return path checks both the status and any reset request, records
timestamps, and then continues with coreboot's chipset finalization. A
nonzero status can be reported through the `[GX-FSP] FspSiliconInit raw
return` diagnostic; that diagnostic is a source-defined checkpoint, not proof
of a completed DXE handoff.

## FSP-T/M/S call graph

```mermaid
flowchart TB
  BB["Bootblock"] --> ASM["cache_as_ram_fsp.S"]
  ASM -->|"EBX = FSP_T_LOCATION + 0x94\njump ImageBase + TempRamInitEntryOffset"| FT["FSP-T\nfspt.bin"]
  FT -->|"ECX/EDX temporary RAM"| CAR["Cache-as-RAM setup"]
  CAR --> UPDT["temp_ram_init_params\nFSP_T_RESERVED_SIZE"]
  UPDT --> ROMP["Romstage"]
  ROMP --> FMI["fsp_memory_init()"]
  FMI --> UPDM["platform_fsp_memory_init_params_cb()"]
  UPDM --> MB["mainboard_memory_init_params()\nUART + IIO + memory UPDs"]
  MB --> FM["FSP-M\nfspm.bin"]
  FM -->|"memory HOBs + NVS HOB"| RES["Resource/CBMEM handoff"]
  RES --> RAM["Ramstage"]
  RAM --> FSI["fsp_silicon_init()"]
  FSI --> UPDS["FSPS UPD\nplatform/mainboard callbacks"]
  UPDS --> FS["FSP-S\nfsps.bin"]
  FS -->|"status + possible NVS HOB"| NVS["save_memory_training_data()"]
  NVS --> DXE["Coreboot tables / EDK2 payload"]
```

The arrows show the source-level handoff order. The FSP blobs are black
boxes with documented entry points and UPD structures; the diagram does not
claim that a particular board completed every step.

## Configuration and verification checklist

For a reproducible G4DEL build, capture the `.config` values that affect the
FSP package, not just the top-level `FSP_FULL_FD` setting:

```sh
grep -E 'CONFIG_(FSP|PLATFORM_USES_FSP|CACHE_MRC|TTYS0|ECAM_MMCONF)' .config
```

The checked-out effective values include `FSP_CAR=y`, `FSP_T_XIP=y`,
`FSP_M_XIP=y`, `FSP_FULL_FD=y`, `ADD_FSP_BINARIES=y`,
`PLATFORM_USES_FSP2_3=y`, `PLATFORM_USES_FSP2_X86_32=y`,
`FSP_NVS_DATA_POST_SILICON_INIT=y`, `FSP_USES_CB_STACK=y`,
`FSP_SPEC_VIOLATION_XEON_SP_HEAP_WORKAROUND=y`, `FSP_TEMP_RAM_SIZE=0x60000`,
`FSP_M_RC_HEAP_SIZE=0x150000`, `FSP_T_RESERVED_SIZE=0x100`, and
`FSP_T_LOCATION=0xfffe0000`.

Useful read-only checks are:

```sh
# Confirm the split files and inspect their sizes/hashes.
sha256sum build/Fsp_T.fd build/Fsp_M.fd build/Fsp_S.fd
stat -c '%n %s' build/Fsp_T.fd build/Fsp_M.fd build/Fsp_S.fd

# Confirm the CBFS placement and type.
build/util/cbfstool/cbfstool build/coreboot.rom print -r COREBOOT

# Run the vendor's split tool from the configured source package when
# reproducing the build inputs.
python3 3rdparty/fsp/Tools/SplitFspBin.py split \
  -f 3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd -o /tmp/g4del-fsp -n Fsp.fd
```

The exact FSP binary hashes and header values are recorded below as dated
local artifacts. They verify the files in this checkout at that date; they
do not identify what is flashed on a server.

## Dated artifacts and checkpoints

The following files were present in the local workspace on 2026-12-26. They
are build outputs, not a new readback from a board:

| Artifact | Size | SHA-256 |
| --- | ---: | --- |
| `build/Fsp_T.fd` | 32,768 bytes | `65ea3ea31750d3840d6534024cce2e0cabb83ae48f724e9ded2adac5f381bd84` |
| `build/Fsp_M.fd` | 3,375,104 bytes | `0853e533c8e055dd4582261c446ffe90ba6d31cb54d22635065d4b0212f58bc6` |
| `build/Fsp_S.fd` | 393,216 bytes | `2f31b08e7cebaedb0fae6ca569ef0b51b53e3c583ab01f7e21c7edf1e63881cd` |
| `build/coreboot.rom` | 67,108,864 bytes | `687e6f87b666f5e5e94af8d84982cd29f2c6003d145191269e9531be4367d477` |
| `build/UEFIPAYLOAD.fd` | 14,876,672 bytes | `a9c5ffe8137a34d62734488e7d96b34ece564ccb090dda41d5dcb4b16b58362b` |

A direct read of `3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd` showed the three
FV signatures at `0x0`, `0x60000`, and `0x398000` with lengths `0x60000`,
`0x338000`, and `0x8000`. Extracting the FSP-T header from `build/Fsp_T.fd`
gave the signature at `0x94`, `ImageBase = 0xfffe0000`, and an entry offset
that resolves to `0xfffe055d`. Earlier board notes report an FSP-M/S return
status of zero for a 2026-08-02 run; no retained capture in this
documentation set proves an FSP-T runtime call or a complete OS boot.

## Failure diagnosis boundaries

| Observation | What it suggests | What it does not prove |
| --- | --- | --- |
| FSP-T assembly reached but no postcode after jump | Check the FSP-T location, `ImageBase`, entry offset, and CAR reservation | It does not by itself identify a bad microcode file or a board fault. |
| FSP-M returns an error | Inspect the exact FSP-M status, UPD debug level, memory population, and IIO table | A nonzero status does not distinguish DRAM training from an invalid board UPD. |
| FSP-M returns success but no usable memory | Compare the memory HOBs with the coreboot resource map and CBMEM reservation | It does not establish that the payload parsed those HOBs correctly. |
| FSP-S returns an error or reset request | Check the FSP-S UPD, reset type, and the FSP-S status/postcode | A source-level callback success is not proof that silicon init completed. |
| Payload starts but variable store fails | Check `FSP_NVS_DATA_POST_SILICON_INIT`, MRC cache policy, and the SMMSTORE/FTW path | The FSP itself may have returned success while the later storage handoff failed. |

The public FSP integration contract is documented in the Intel FSP
specification and the code's `fsp_api.h`; this page records the coreboot and
G4DEL implementation rather than redefining that binary ABI.

## Source links

- [`src/soc/intel/xeon_sp/spr/Kconfig`](../../src/soc/intel/xeon_sp/spr/Kconfig)
- [`src/soc/intel/xeon_sp/Kconfig`](../../src/soc/intel/xeon_sp/Kconfig)
- [`src/soc/intel/xeon_sp/bootblock.c`](../../src/soc/intel/xeon_sp/bootblock.c)
- [`src/soc/intel/common/block/cpu/car/cache_as_ram_fsp.S`](../../src/soc/intel/common/block/cpu/car/cache_as_ram_fsp.S)
- [`src/soc/intel/xeon_sp/romstage.c`](../../src/soc/intel/xeon_sp/romstage.c)
- [`src/soc/intel/xeon_sp/spr/romstage.c`](../../src/soc/intel/xeon_sp/spr/romstage.c)
- [`src/soc/intel/xeon_sp/spr/chip.c`](../../src/soc/intel/xeon_sp/spr/chip.c)
- [`src/mainboard/gooxi/g4del/romstage.c`](../../src/mainboard/gooxi/g4del/romstage.c)
- [`src/drivers/intel/fsp2_0/Kconfig`](../../src/drivers/intel/fsp2_0/Kconfig)
- [`src/drivers/intel/fsp2_0/Makefile.mk`](../../src/drivers/intel/fsp2_0/Makefile.mk)
- [`src/drivers/intel/fsp2_0/memory_init.c`](../../src/drivers/intel/fsp2_0/memory_init.c)
- [`src/drivers/intel/fsp2_0/silicon_init.c`](../../src/drivers/intel/fsp2_0/silicon_init.c)
- [`src/drivers/intel/fsp2_0/include/fsp/info_header.h`](../../src/drivers/intel/fsp2_0/include/fsp/info_header.h)
- [`src/arch/x86/car.ld`](../../src/arch/x86/car.ld)
- [`3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd`](../../3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd)
- [`payloads/external/edk2/workspace/mahdi-sahebi/doc/g4del_porting_and_debugging.md`](../../payloads/external/edk2/workspace/mahdi-sahebi/doc/g4del_porting_and_debugging.md)

## Related pages

- [UEFI concepts](uefi_concepts.md)
- [Memory HOBs and PEI/DXE handoff](hob.md)
- [Coreboot-table and CBMEM records](cbmem.md)
- [Boot enablement](boot_enablement.md)
- [menuconfig and G4DEL parameters](menuconfig.md)
- [board.fmd and flash layout](board_fmd_and_flash_layout.md)
- [Problems and fixes](bugs_and_fixes.md)

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](README.md) · [FSP](fsp.md) · [HOBs](hob.md) · [Boot enablement](boot_enablement.md)
