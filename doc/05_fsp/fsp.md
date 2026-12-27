# FSP-T, FSP-M, and FSP-S on G4DEL

![Visual table of contents for FSP-T, FSP-M, and FSP-S on G4DEL](g4del_boot_menu-fsp.png)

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

**Ownership:** Intel provides the closed FSP-T/FSP-M/FSP-S binaries. Coreboot
selects, splits, configures, packages, and calls them. EDK2 does not call FSP
directly in this flow; it consumes the memory, resource, ACPI, framebuffer, and
CBMEM/table handoff that coreboot prepares after FSP has run.

## Is Intel FSP open source?

**The FSP implementation is not open source.** Intel publishes the FSP package
for download, but the silicon-initialization and memory-training implementation
inside `Fsp.fd` is distributed as Intel-controlled binary firmware. You cannot
read, modify, or rebuild the FSP-T, FSP-M, or FSP-S implementation from the
coreboot tree. Intel's [FSP repository](https://github.com/intel/FSP/) contains
the public binary packages, headers, configuration descriptions, tools, and
license files; the repository README also separates Intel software terms from
third-party open-source notices.

The surrounding code is open source and has different ownership:

| Part | Status | Where to read it |
| --- | --- | --- |
| Intel FSP-T/M/S implementation | Closed Intel binary; use is governed by the FSP license | [`3rdparty/fsp`](../../3rdparty/fsp) and [Intel FSP repository](https://github.com/intel/FSP/) |
| FSP headers and UPD definitions | Public interface files; check the license shipped with the selected package | [`FSP_HEADER_PATH`](../../src/drivers/intel/fsp2_0/Kconfig) and the selected `3rdparty/fsp/.../Include/` directory |
| Coreboot FSP wrapper and board callbacks | Open source, GPL-2.0-or-later | [`src/drivers/intel/fsp2_0`](../../src/drivers/intel/fsp2_0), [`src/soc/intel/xeon_sp`](../../src/soc/intel/xeon_sp), and [`src/mainboard/gooxi/g4del`](../../src/mainboard/gooxi/g4del) |
| EDK2 payload and its FSP support libraries | Open-source EDK2 code, separately licensed; not the FSP implementation used by this coreboot call path | [`vendorcode/intel/edk2`](../../src/vendorcode/intel/edk2) |

“Publicly downloadable” therefore does not mean “open source.” Follow the
license included with the exact FSP package when redistributing a firmware
image or the binary components.

## FSP interface APIs used by coreboot

The FSP binary exposes an ABI through its information header. Coreboot reads
the header's `ImageBase` and entry offsets, prepares an UPD structure, and
calls the binary through a function pointer. The open-source wrapper APIs are
documented in [`src/drivers/intel/fsp2_0/include/fsp/api.h`](../../src/drivers/intel/fsp2_0/include/fsp/api.h);
the low-level function-pointer types are in
[`src/drivers/intel/fsp2_0/include/fsp/util.h`](../../src/drivers/intel/fsp2_0/include/fsp/util.h).

| FSP API / wrapper | Stage | Input and result | Short purpose |
| --- | --- | --- | --- |
| `TempRamInit` → `cache_as_ram` | Bootblock / FSP-T | `FSPT_UPD` is placed on the early stack; `EAX` returns status and `ECX`/`EDX` return the temporary-RAM range | Creates writable temporary RAM before DRAM exists. The call is made directly by [`cache_as_ram_fsp.S`](../../src/soc/intel/common/block/cpu/car/cache_as_ram_fsp.S). |
| `fsp_memory_init(bool s3wake)` → `FspMemoryInit` | Romstage / FSP-M | `FSPM_UPD *` plus a HOB-list pointer; returns an EFI/FSP status and produces memory/resource HOBs | Initializes and trains DRAM. Coreboot fills defaults and calls [`platform_fsp_memory_init_params_cb()`](../../src/soc/intel/xeon_sp/spr/romstage.c) first. |
| `fsp_silicon_init()` → `FspSiliconInit` | Ramstage / FSP-S | `FSPS_UPD *`; returns an EFI/FSP status and may produce NVS/HOB data | Performs later silicon, chipset, I/O, and platform initialization. Coreboot fills the UPD through [`platform_fsp_silicon_init_params_cb()`](../../src/soc/intel/xeon_sp/spr/chip.c). |
| `TempRamExit` → `late_car_teardown()` | End of CAR use | No meaningful configuration argument in this path; returns status | Tears down FSP temporary RAM after permanent memory is available. See [`temp_ram_exit.c`](../../src/drivers/intel/fsp2_0/temp_ram_exit.c). |
| `FspNotify` → internal `fsp_notify()` | Coreboot boot states | `FSP_NOTIFY_PARAMS` containing `AFTER_PCI_ENUM`, `READY_TO_BOOT`, or `END_OF_FIRMWARE`; returns status | Notifies FSP-S about later boot milestones. The wrapper is intentionally internal in [`notify.c`](../../src/drivers/intel/fsp2_0/notify.c). |
| `FspMultiPhaseMemInit` / `FspMultiPhaseSiInit` | Optional later FSP revisions | `FSP_MULTI_PHASE_PARAMS`; each call returns status | Runs optional additional memory or silicon phases only when the FSP header and Kconfig enable them. |

### What is the target of FSP-S?

FSP-S targets the **Sapphire Rapids-SP platform silicon**, not the operating
system and not the EDK2 payload. Its input is the `FSPS_UPD` structure: a set
of board and SoC policy values such as GPIO, PCIe, IIO, PCH, power-management,
debug, and graphics settings. Its output is initialized platform hardware
that coreboot can enumerate and describe to the payload.

In other words, FSP-S is the silicon/chipset initialization service for the
G4DEL board. It does not load Windows or Linux, draw the UEFI menu, or execute
EDK2 BDS. Those activities happen later, after coreboot jumps to the EDK2
payload. FSP-S also does not replace every coreboot ramstage operation:
coreboot performs board-specific work before and after the call, including
PCI/device enumeration, ACPI/CBMEM/table creation, and the payload handoff.

The G4DEL call sequence is:

1. Coreboot's SPR ramstage `chip_init()` calls
   [`fsp_silicon_init()`](../../src/soc/intel/xeon_sp/spr/chip.c:80).
2. The generic wrapper loads `fsps.bin` from CBFS, copies the vendor default
   `FSPS_UPD`, and invokes the board/SoC callback at
   [`platform_fsp_silicon_init_params_cb()`](../../src/soc/intel/xeon_sp/spr/chip.c:33).
3. The wrapper calculates `ImageBase + fsp_silicon_init_entry_offset` and calls
   the closed FSP-S binary in
   [`do_silicon_init()`](../../src/drivers/intel/fsp2_0/silicon_init.c:87).
4. After FSP-S returns, coreboot continues its own SPR setup in
   [`chip_init()`](../../src/soc/intel/xeon_sp/spr/chip.c:89), then later
   enumerates devices and builds the handoff consumed by EDK2.

The phrase **“later phases”** in this page has two meanings that should not be
confused:

- **Coreboot after `FspSiliconInit`:** coreboot's remaining ramstage work,
  including device enumeration, ACPI generation, CBMEM/coreboot-table creation,
  and the payload jump.
- **FSP-S multi-phase initialization:** optional vendor-defined calls to
  `FspMultiPhaseSiInit`, made by the same wrapper after `FspSiliconInit` when
  the FSP header and Kconfig enable them. Coreboot asks for the phase count and
  executes each phase in [`silicon_init.c`](../../src/drivers/intel/fsp2_0/silicon_init.c:162).

FSP-S notifications are a separate mechanism. After successful silicon
initialization, coreboot may notify FSP-S at `AFTER_PCI_ENUM`, `READY_TO_BOOT`,
and `END_OF_FIRMWARE`; these calls tell FSP that a boot milestone has occurred
and do not start EDK2 themselves. See [`notify.c`](../../src/drivers/intel/fsp2_0/notify.c)
and the declarations in [`api.h`](../../src/drivers/intel/fsp2_0/include/fsp/api.h:35).

### Complete `api.h` declaration map

The following map covers every function declared in
[`src/drivers/intel/fsp2_0/include/fsp/api.h`](../../src/drivers/intel/fsp2_0/include/fsp/api.h).
Some are generic hooks with weak defaults; a platform overrides them only when
it needs that feature.

| Declaration | Implementation or caller | Description |
| --- | --- | --- |
| `preload_fspm()` | [`memory_init.c:470`](../../src/drivers/intel/fsp2_0/memory_init.c:470) | Preloads the FSP-M CBFS component when `CONFIG_CBFS_PRELOAD` is enabled. G4DEL does not call it directly. |
| `fsp_memory_init(bool s3wake)` | [`memory_init.c:480`](../../src/drivers/intel/fsp2_0/memory_init.c:480), called by [`xeon_sp/romstage.c:28`](../../src/soc/intel/xeon_sp/romstage.c:28) | Loads FSP-M, prepares `FSPM_UPD`, calls `FspMemoryInit`, and processes the memory HOB list. |
| `preload_fsps()` | [`silicon_init.c:248`](../../src/drivers/intel/fsp2_0/silicon_init.c:248) | Preloads FSP-S from CBFS when CBFS preloading is configured. |
| `fsp_silicon_init()` | [`silicon_init.c:258`](../../src/drivers/intel/fsp2_0/silicon_init.c:258), called by [`xeon_sp/spr/chip.c:87`](../../src/soc/intel/xeon_sp/spr/chip.c:87) | Loads FSP-S, prepares `FSPS_UPD`, calls `FspSiliconInit`, handles status, and saves training data when configured. |
| `fsps_load()` | [`silicon_init.c:216`](../../src/drivers/intel/fsp2_0/silicon_init.c:216) and called internally by `fsp_silicon_init()` | Loads and validates `fsps.bin` from CBFS or stage cache. |
| `platform_fsp_memory_init_params_cb(FSPM_UPD *, uint32_t)` | Called by [`memory_init.c:393`](../../src/drivers/intel/fsp2_0/memory_init.c:393); SPR implementation at [`xeon_sp/spr/romstage.c:133`](../../src/soc/intel/xeon_sp/spr/romstage.c:133) | Platform callback for SoC and board memory settings. G4DEL's callback configures SPR defaults and calls the board memory callback. |
| `platform_fsp_silicon_init_params_cb(FSPS_UPD *)` | Called by [`silicon_init.c:120`](../../src/drivers/intel/fsp2_0/silicon_init.c:120); SPR implementation at [`xeon_sp/spr/chip.c:34`](../../src/soc/intel/xeon_sp/spr/chip.c:34) | Platform callback for FSP-S silicon settings. |
| `platform_fsp_memory_multi_phase_init_cb(uint32_t)` | Weak default at [`memory_init.c:33`](../../src/drivers/intel/fsp2_0/memory_init.c:33), called at [`memory_init.c:321`](../../src/drivers/intel/fsp2_0/memory_init.c:321) | Lets a platform modify each optional FSP-M multi-phase operation. |
| `platform_fsp_silicon_multi_phase_init_cb(uint32_t)` | Weak default at [`silicon_init.c:27`](../../src/drivers/intel/fsp2_0/silicon_init.c:27), called at [`silicon_init.c:193`](../../src/drivers/intel/fsp2_0/silicon_init.c:193) | Lets a platform modify each optional FSP-S multi-phase operation. |
| `fsp_is_multi_phase_init_enabled()` | [`silicon_init.c:73`](../../src/drivers/intel/fsp2_0/silicon_init.c:73) | Checks the relevant Kconfig settings and FSP header entry offset before enabling multi-phase silicon initialization. |
| `fsp_memory_mainboard_version()` | Weak default at [`memory_init.c:216`](../../src/drivers/intel/fsp2_0/memory_init.c:216), consumed at [`memory_init.c:244`](../../src/drivers/intel/fsp2_0/memory_init.c:244) | Supplies the board-specific 4-bit version used to invalidate/retrain cached memory settings after UPD changes. |
| `fsp_memory_soc_version()` | Weak default at [`memory_init.c:222`](../../src/drivers/intel/fsp2_0/memory_init.c:222), consumed at [`memory_init.c:245`](../../src/drivers/intel/fsp2_0/memory_init.c:245) | Supplies the SoC-specific 4-bit memory-settings version. |
| `platform_fsp_notify_status(enum fsp_notify_phase)` | Called at [`notify.c:101`](../../src/drivers/intel/fsp2_0/notify.c:101), weak default at [`notify.c:119`](../../src/drivers/intel/fsp2_0/notify.c:119) | Platform hook executed after a successful FSP notify phase. |
| `setup_mma(FSP_M_CONFIG *)` | [`mma_core.c:22`](../../src/drivers/intel/fsp2_0/mma_core.c:22), called at [`memory_init.c:406`](../../src/drivers/intel/fsp2_0/memory_init.c:406) | Populates Memory Margin Analysis settings when `CONFIG_MMA` is enabled. |
| `soc_load_logo(FSPS_UPD *)` | Called at [`silicon_init.c:124`](../../src/drivers/intel/fsp2_0/silicon_init.c:124), weak default at [`silicon_init.c:270`](../../src/drivers/intel/fsp2_0/silicon_init.c:270) | Allows a SoC to place logo/framebuffer configuration into FSP-S UPD. |
| `soc_update_memory_params_for_mma(FSP_M_CONFIG *, struct mma_config_param *)` | Called at [`mma_core.c:33`](../../src/drivers/intel/fsp2_0/mma_core.c:33); example implementation at [`skylake/fsp_params.c:167`](../../src/soc/intel/skylake/romstage/fsp_params.c:167) | Supplies SoC-specific memory parameters for MMA. |
| `do_mpinit_after_fsp()` | Implementation at [`fsp_mpinit.c:12`](../../src/drivers/intel/fsp2_0/fsp_mpinit.c:12), called from [`silicon_init.c:160`](../../src/drivers/intel/fsp2_0/silicon_init.c:160) or [`silicon_init.c:208`](../../src/drivers/intel/fsp2_0/silicon_init.c:208) | Reinitializes application processors when FSP-S performed MP initialization and coreboot must regain control. |

The names in the first column are related but not identical: `FspMemoryInit`,
`FspSiliconInit`, `FspNotify`, and `TempRamExit` are vendor ABI entry points;
`fsp_memory_init()` and `fsp_silicon_init()` are coreboot wrapper functions.
The wrapper loads the component from CBFS, validates the FSP header and UPD
signature, calculates `ImageBase + entry_offset`, switches to 32-bit protected
mode when required, calls the binary, checks the status, and then processes the
returned HOBs or reset request.

## Header files required to communicate with FSP

Yes. Coreboot needs the matching FSP headers at **build time**. The headers do
not contain the FSP implementation; they define the binary contract: UPD
structures, signatures, common FSP types, and the entry-point calling
conventions. The FSP binary itself is still loaded from CBFS at runtime.

For G4DEL, `CONFIG_FSP_HEADER_PATH` points to
`3rdparty/fsp/EagleStreamFspBinPkg/Include`. That directory is supplied by the
`3rdparty/fsp` submodule and must be initialized before compiling. The checked-
out submodule can be inspected with:

```sh
git submodule update --init --checkout 3rdparty/fsp
git -C 3rdparty/fsp rev-parse HEAD
find 3rdparty/fsp/EagleStreamFspBinPkg/Include -maxdepth 1 -type f \
  \( -name 'Fsp*Upd.h' -o -name 'FspEas.h' \) -print
```

The same public Eagle Stream headers can be viewed in Intel's repository:
[`FspmUpd.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FspmUpd.h),
[`FspsUpd.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FspsUpd.h),
[`FsptUpd.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FsptUpd.h),
and [`FspEas.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FspEas.h).
Use the headers from the **same package revision as `Fsp.fd`**; mixing headers
from another Intel platform or release can change structure sizes and field
offsets while still allowing compilation.

### Header/API layers

| Header | Defines | How coreboot uses it |
| --- | --- | --- |
| [`FspmUpd.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FspmUpd.h) | `FSPM_UPD`, `FSPM_ARCH_UPD`, `FSPM_CONFIG`, `FSPM_UPD_SIGNATURE`, and memory-init fields | [`memory_init.c`](../../src/drivers/intel/fsp2_0/memory_init.c) copies the FSP-M defaults, then SoC and board callbacks modify the structure before calling `FspMemoryInit`. |
| [`FspsUpd.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FspsUpd.h) | `FSPS_UPD`, silicon configuration fields, and `FSPS_UPD_SIGNATURE` | [`silicon_init.c`](../../src/drivers/intel/fsp2_0/silicon_init.c) copies the defaults, applies platform/mainboard settings, and passes the result to `FspSiliconInit`. |
| [`FsptUpd.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FsptUpd.h) | `FSPT_UPD`, temporary-RAM settings, and `FSPT_UPD_SIGNATURE` | [`bootblock.c`](../../src/soc/intel/xeon_sp/bootblock.c) creates `temp_ram_init_params`; [`cache_as_ram_fsp.S`](../../src/soc/intel/common/block/cpu/car/cache_as_ram_fsp.S) places its address on the early call stack for FSP-T. |
| [`FspEas.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FspEas.h) | FSP ABI types, status codes, HOB and notify definitions shared by the package | Supplies the common types consumed by the UPD headers and the wrapper's function-pointer calls. |
| [`api.h`](../../src/drivers/intel/fsp2_0/include/fsp/api.h) | Coreboot-facing declarations such as `fsp_memory_init()`, `fsp_silicon_init()`, `fsps_load()`, callbacks, and notify phases | This is the stable integration surface for SoC and mainboard code; it is not the closed FSP implementation. |
| [`util.h`](../../src/drivers/intel/fsp2_0/include/fsp/util.h) | `fsp_memory_init_fn`, `fsp_silicon_init_fn`, `fsp_notify_fn`, header/HOB helpers, status formatting, and UPD utilities | Converts the header offsets into callable function pointers, validates data, and handles returned HOBs/status. |
| [`info_header.h`](../../src/drivers/intel/fsp2_0/include/fsp/info_header.h) | `struct fsp_header` and fields such as `ImageBase`, `CfgRegionOffset`, and entry offsets | Lets coreboot locate `TempRamInit`, `FspMemoryInit`, `FspSiliconInit`, `TempRamExit`, and notify inside each binary. |
| [`soc_binding.h`](../../src/drivers/intel/fsp2_0/include/fsp/soc_binding.h) | The binding between the generic wrapper and package-specific `FspmUpd.h`/`FspsUpd.h` types | Selects the correct platform header set through `FSP_HEADER_PATH`; this is why the source can use `FSPM_UPD` and `FSPS_UPD` directly. |

The practical communication sequence is therefore:

1. The vendor headers describe `FSPT_UPD`, `FSPM_UPD`, and `FSPS_UPD`.
2. Coreboot fills those structures through
   [`mainboard_memory_init_params()`](../../src/mainboard/gooxi/g4del/romstage.c),
   [`platform_fsp_memory_init_params_cb()`](../../src/soc/intel/xeon_sp/spr/romstage.c),
   and [`platform_fsp_silicon_init_params_cb()`](../../src/soc/intel/xeon_sp/spr/chip.c).
3. The generic wrappers read `FSP_INFO_HEADER`, calculate each entry address,
   and call the binary using the function-pointer types from `util.h`.
4. The binary returns an EFI/FSP status and, for FSP-M/S, HOB data. Coreboot
   validates and consumes those results before continuing to the next stage.

Do not edit the vendor header layout to “fix” a board setting. Override the
UPD fields in the SoC or mainboard callback, and keep the header package,
`Fsp.fd`, and `CONFIG_PLATFORM_USES_FSP2_*` selection synchronized.

## Where the FSP comes from

The original Eagle Stream FSP package is published by Intel in the official
[Intel FSP repository on GitHub](https://github.com/IntelFsp/FSP/). Intel's
repository README identifies `EagleStreamFspBinPkg` as the FSP package for
4th-generation Intel Xeon Scalable processors (Sapphire Rapids) and labels it
FSP specification 2.3. The package contains Intel-provided binary firmware;
coreboot supplies the open-source wrapper, UPD preparation, entry-point calls,
and CBFS packaging around it.

This checkout does not fetch `Fsp.fd` from GitHub on every build. Coreboot
tracks the package through its `3rdparty/fsp` submodule, whose configured
upstream is [`https://review.coreboot.org/fsp.git`](https://review.coreboot.org/fsp/).
That repository mirrors the public FSP packages used by coreboot. The parent
checkout pins the submodule to a commit, so the reproducible input is the
submodule commit plus the `Fsp.fd` hash, not the current tip of Intel's GitHub
branch.

Check the provenance before building:

```sh
git submodule update --init --checkout 3rdparty/fsp
git -C 3rdparty/fsp rev-parse HEAD
git -C 3rdparty/fsp remote -v
sha256sum 3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd
```

For this board, the selected input is:

```text
3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd
3rdparty/fsp/EagleStreamFspBinPkg/Include/
```

The paths are supplied by the Sapphire Rapids SoC Kconfig and repeated by the
G4DEL board Kconfig in [`src/soc/intel/xeon_sp/spr/Kconfig`](../../src/soc/intel/xeon_sp/spr/Kconfig)
and [`src/mainboard/gooxi/g4del/Kconfig`](../../src/mainboard/gooxi/g4del/Kconfig).

## Where are FSP-T, FSP-M, and FSP-S defined exactly?

There are two different meanings of “defined” here:

1. **The FSP implementation** is the Intel binary. It is not implemented as
   C source in coreboot. For G4DEL, the original combined binary is
   [`3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd`](../../3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd)
   after the FSP submodule is initialized. Intel's package repository contains
   the corresponding Eagle Stream package and public headers.
2. **The interface and configuration layout** are defined by the vendor
   headers. The exact `FSPT_UPD`, `FSPM_UPD`, and `FSPS_UPD` structures are in
   `3rdparty/fsp/EagleStreamFspBinPkg/Include/FsptUpd.h`, `FspmUpd.h`, and
   `FspsUpd.h`. Coreboot selects that directory through
   [`FSP_HEADER_PATH`](../../src/soc/intel/xeon_sp/spr/Kconfig:29), and adds it
   to the compiler include path in
   [`Makefile.mk`](../../src/drivers/intel/fsp2_0/Makefile.mk:141).

The public definitions can also be read directly in Intel's repository:

| FSP component | Exact vendor definition | Binary entry point represented by the definition |
| --- | --- | --- |
| FSP-T | [`FsptUpd.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FsptUpd.h) | `TempRamInit`; creates temporary RAM before DRAM exists |
| FSP-M | [`FspmUpd.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FspmUpd.h) | `FspMemoryInit`; initializes and trains DRAM |
| FSP-S | [`FspsUpd.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FspsUpd.h) | `FspSiliconInit`, optional `FspMultiPhaseSiInit`, and `FspNotify`; initializes platform silicon and handles later notifications |
| Shared ABI | [`FspEas.h`](https://github.com/intel/FSP/blob/master/EagleStreamFspBinPkg/Include/FspEas.h) | Common FSP types, status codes, HOB definitions, and API declarations |

The binary's own identity and entry offsets are described by the `FSPH`
information header embedded in each component. Coreboot's C representation of
that header is [`struct fsp_header`](../../src/drivers/intel/fsp2_0/include/fsp/info_header.h:13).
It includes `image_attribute` (T, M, or S), `image_base`, configuration-region
offset/size, and the entry offsets for `TempRamInit`, `FspMemoryInit`,
`FspSiliconInit`, `FspNotify`, and the optional multi-phase APIs. Coreboot
locates those functions at `image_base + entry_offset`; the implementation at
that address remains inside Intel's binary.

The three component files used by the build are generated as follows:

```text
3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd       (one combined Intel input)
                    |
                    +-- SplitFspBin.py split
                    |
                    +-- build/Fsp_T.fd  -> fspt.bin -> CBFS FSP-T
                    +-- build/Fsp_M.fd  -> fspm.bin -> CBFS FSP-M
                    +-- build/Fsp_S.fd  -> fsps.bin -> CBFS FSP-S
```

This split is implemented in
[`src/drivers/intel/fsp2_0/Makefile.mk`](../../src/drivers/intel/fsp2_0/Makefile.mk:111),
using [`SplitFspBin.py`](../../3rdparty/fsp/Tools/SplitFspBin.py). The resulting
`fspt.bin`, `fspm.bin`, and `fsps.bin` are packaging names; they are not new
open-source implementations of the FSPs. At runtime, the wrappers load these
CBFS components through [`memory_init.c`](../../src/drivers/intel/fsp2_0/memory_init.c)
and [`silicon_init.c`](../../src/drivers/intel/fsp2_0/silicon_init.c).

## How it is enabled in Dasharo/coreboot

There are two ways to select it. The tracked G4DEL defconfig already selects
the board and payload; the board/SoC Kconfig then supplies the FSP paths and
defaults. To inspect or change those selections interactively:

```sh
make defconfig KBUILD_DEFCONFIG=configs/config.gooxi_g4del
make menuconfig
```

In `menuconfig`:

1. Select `Mainboard` → `Mainboard vendor` = `Gooxi` and
   `Mainboard model` = `G4DEL`.
2. In the `Chipset` area, search with `/` for `FSP_USE_REPO` and keep
   **Use binaries of the Intel FSP repository on GitHub** enabled.
3. Verify that `FSP_FULL_FD` is enabled so one combined `Fsp.fd` is split at
   build time, and that `ADD_FSP_BINARIES` is enabled so the components are
   added to CBFS.
4. Save `.config`, then run `make olddefconfig` to resolve all defaults.

The exact symbols are defined in
[`src/drivers/intel/fsp2_0/Kconfig`](../../src/drivers/intel/fsp2_0/Kconfig).
For G4DEL, the effective configuration is:

| Symbol | G4DEL value | Meaning |
| --- | --- | --- |
| `CONFIG_HAVE_INTEL_FSP_REPO` | `y` | The platform has a public FSP package under `3rdparty/fsp`. |
| `CONFIG_FSP_USE_REPO` | `y` | Use the repository-provided FSP headers and binary defaults. |
| `CONFIG_FSP_FULL_FD` | `y` | Treat `Fsp.fd` as one combined image and split it during the build. |
| `CONFIG_ADD_FSP_BINARIES` | `y` | Add FSP components to the coreboot CBFS. |
| `CONFIG_FSP_HEADER_PATH` | `3rdparty/fsp/EagleStreamFspBinPkg/Include` | UPD/API headers used when compiling coreboot. |
| `CONFIG_FSP_FD_PATH` | `3rdparty/fsp/EagleStreamFspBinPkg/Fsp.fd` | Combined Intel FSP input image. |
| `CONFIG_FSP_T_CBFS` | `fspt.bin` | FSP-T CBFS name. |
| `CONFIG_FSP_M_CBFS` | `fspm.bin` | FSP-M CBFS name. |
| `CONFIG_FSP_S_CBFS` | `fsps.bin` | FSP-S CBFS name. |

`FSP_USE_REPO` is a Kconfig choice, not a network download command. It selects
the standard repository paths and enables the combined-image/split behavior.
If the submodule is missing, initialize it before running the build. If a
different package is required, disable the repository default and set
`FSP_HEADER_PATH`, `FSP_FD_PATH`, or the individual `FSP_*_FILE` symbols to
explicit local inputs; do not silently substitute an FSP from another Intel
platform.

## What happens during `make`

After `.config` is saved, the FSP driver Makefile performs the following work:

1. `src/drivers/intel/fsp2_0/Makefile.mk` reads `CONFIG_FSP_FD_PATH`.
2. `3rdparty/fsp/Tools/SplitFspBin.py` splits the combined image into
   `build/Fsp_T.fd`, `build/Fsp_M.fd`, and `build/Fsp_S.fd`.
3. The Makefile maps those outputs to `fspt.bin`, `fspm.bin`, and `fsps.bin`
   with CBFS type `fsp`.
4. The SoC options apply XIP placement to FSP-T/FSP-M and LZ4 compression to
   FSP-S, then `cbfstool` embeds them in the `COREBOOT` CBFS region.

The implementation is visible in
[`src/drivers/intel/fsp2_0/Makefile.mk`](../../src/drivers/intel/fsp2_0/Makefile.mk).
The build therefore needs the `3rdparty/fsp` submodule, Python 3, and the
crossgcc/toolchain prerequisites; it does not need a separate manual copy of
the three split files.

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

## Execution order: FSP-T → FSP-M → FSP-S

Coreboot calls the three FSP components in this order. They are not parallel
features, and EDK2 does not call them directly in this G4DEL flow:

1. **FSP-T runs first in the bootblock.** Coreboot's
   [`cache_as_ram_fsp.S`](../../src/soc/intel/common/block/cpu/car/cache_as_ram_fsp.S)
   locates `fspt.bin`, jumps to `TempRamInit`, and receives the temporary RAM
   range in `ECX`/`EDX`.
2. **FSP-M runs second in romstage.** Coreboot prepares the platform and
   G4DEL memory UPDs, then
   [`fsp_memory_init()`](../../src/drivers/intel/fsp2_0/memory_init.c) calls
   `FspMemoryInit` from `fspm.bin` for DRAM initialization and training.
3. **Coreboot consumes the FSP-M result.** It establishes permanent RAM,
   CBMEM, and the romstage handoff before entering ramstage. FSP-M's HOBs and
   status are inputs to this handoff; they do not start EDK2.
4. **FSP-S runs third in ramstage.** The Xeon-SP
   [`chip_init()`](../../src/soc/intel/xeon_sp/spr/chip.c) path prepares the
   silicon UPDs and
   [`fsp_silicon_init()`](../../src/drivers/intel/fsp2_0/silicon_init.c)
   calls `FspSiliconInit` from `fsps.bin`.
5. **Coreboot finishes the handoff.** It processes the FSP-S status and any
   NVS data, creates the coreboot table/CBMEM state, and reaches
   [`payload_run()`](../../src/lib/prog_loaders.c). Only after that jump does
   EDK2 BDS start the selected UEFI application and OS loader.

![G4DEL FSP-T, FSP-M, and FSP-S execution order](g4del-fsp-tms-flow.png)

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

### What FSP-S does that FSP-T and FSP-M do not

FSP-S is the **post-memory silicon initialization** service. It runs after
temporary RAM and DRAM are available and programs the platform devices that
depend on that memory-backed execution environment. Its `FSPS_UPD` describes
policy for the already-selected board, including PCIe/IIO and PCH resources,
GPIO and interrupt routing, power-management settings, debug/serial options,
and other Sapphire Rapids silicon features. The exact fields vary by the FSP
package revision; the matching `FspsUpd.h` is the authority for this image.

| Component | What it owns | What it does **not** do |
| --- | --- | --- |
| **FSP-T / `TempRamInit`** | Brings up temporary cache-as-RAM and returns its usable range to bootblock | Does not train permanent DRAM, enumerate the chipset, or configure the final PCIe/IIO policy |
| **FSP-M / `FspMemoryInit`** | Detects, trains, and initializes DRAM; returns memory/resource HOBs and related memory-init status | Does not perform the complete post-memory chipset/device setup or create the coreboot-to-EDK2 payload handoff |
| **FSP-S / `FspSiliconInit`** | Initializes post-memory SoC/chipset silicon: PCH, PCIe/IIO, GPIO, interrupts, power management, and related platform hardware; may return NVS/HOB data | Does not create UEFI protocols, run DXE/BDS, load an OS, or replace coreboot's device enumeration, ACPI generation, CBMEM/coreboot-table construction, or payload jump |

The distinction is therefore based on **resource lifetime and ownership**:
FSP-T makes a stack possible, FSP-M makes permanent memory possible, and
FSP-S makes the memory-backed platform devices usable. FSP-S is not a second
memory-training call, and it is not an EDK2 phase. After it returns, coreboot
still performs its own ramstage work and publishes the records that EDK2 PEI
will later translate into HOBs.

FSP-S may also expose `FspMultiPhaseSiInit`. That optional entry point is
additional silicon work requested after the main `FspSiliconInit` call; it is
not the same as FSP-M and it is used only when both the FSP header and the
coreboot configuration enable it. A header field or a source-level call path
alone does not prove that the G4DEL image executed a multiphase call.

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
- [`3rdparty/fsp` submodule declaration](../../.gitmodules) — source remote and pinned-submodule policy. The binary itself is intentionally supplied by the submodule and is not duplicated in this repository.
- [EDK2 packages and payload integration](../13_edk2_packages/edk2_packages.md) — local documentation for the paired payload.

## Related pages

- [UEFI concepts](../01_uefi_concepts/uefi_concepts.md)
- [Memory HOBs and PEI/DXE handoff](../01_uefi_concepts/hob/hob.md)
- [Coreboot-table and CBMEM records](../01_uefi_concepts/cbmem.md)
- [Boot enablement](../g4del_boot_menu/boot_enablement.md)
- [menuconfig and G4DEL parameters](../06_menuconfig/menuconfig.md)
- [board.fmd and flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md)
- [Problems and fixes](../g4del_boot_menu/bugs_and_fixes.md)

## Documentation navigation

[Documentation index](../README.md) · [Current G4DEL guide](../g4del_boot_menu/README.md) · [FSP](../05_fsp/fsp.md) · [HOBs](../01_uefi_concepts/hob/hob.md) · [Boot enablement](../g4del_boot_menu/boot_enablement.md)
