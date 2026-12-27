# HOBs: data passed from PEI to DXE

![Visual table of contents for HOBs: data passed from PEI to DXE](g4del_boot_menu-hob.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

A Hand-Off Block (HOB) is a read-only entry in a linked list that carries facts
from an earlier firmware phase to a later one. On the Gooxi G4DEL, coreboot
initializes DRAM and hardware, parses the coreboot tables in the EDK2 payload,
and then `BlSupportPei` turns those records into HOBs before DXE starts. This
page explains that producer/consumer contract, the G4DEL HOB inventory, and
the low-memory, variable-storage, graphics, and diagnostic bugs that have
appeared around it. It separates **source/build fixes** from **board
verification** throughout.

Specification: [UEFI PI 1.8, Volume 2 — HOBs](https://uefi.org/specs/PI/1.8A/V2_Platform_Initialization.html).
Header and helper library:
[`PiHob.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Pi/PiHob.h)
and [`HobLib`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Library/DxeHobLib/HobLib.c).

## What HOBs are and why they matter

SEC/PEI allocate HOBs in PEI memory. The PEI list starts with the PHIT
(`EFI_HOB_HANDOFF_INFO_TABLE`), continues through typed HOBs, and ends with an
`EFI_HOB_TYPE_END_OF_HOB_LIST` marker. `DxeIpl` passes the list to `DxeMain`,
where DXE core builds the GCD memory map, consumes platform GUID HOBs, and
publishes protocols/configuration tables. HOBs are not UEFI variables and are
not persistent across resets.

The G4DEL split makes this handoff critical:

| Phase | Where it runs on G4DEL | HOB responsibility |
| --- | --- | --- |
| Hardware and DRAM setup | Coreboot (SPR romstage/ramstage) | Produce coreboot tables: memory map, ACPI, framebuffer, SMMSTORE, timestamps, SMI/CPU data |
| SEC/PEI | `DasharoPayloadPkg` launched from coreboot | Validate the coreboot table, parse the records, install PEI memory, build resource/GUID/platform HOBs |
| DXE | `DxeMain` and dispatched drivers | Consume the handoff, build GCD, install ACPI/GOP/variable/SMM protocols |

A missing, short, or incorrectly attributed HOB can therefore look like a
later DXE or OS failure. Check the producer's HOB attributes and ranges before
changing a DXE consumer.

## What data a HOB carries and where it is used

A HOB carries **handoff metadata**, not a general-purpose message stream. Its
generic header identifies the HOB type and byte length; the body then carries
one of the PI-defined payloads below. A GUID-extension HOB adds a GUID so a
platform-specific structure can be found without hard-coding its position in
the list.

| HOB data | Example contents | First consumer on G4DEL | Later use |
| --- | --- | --- | --- |
| Handoff/PHIT | Boot mode, bottom/top of usable memory, free memory range, end of HOB list | `DxeIpl` and `DxeMain` | DXE establishes its memory services and validates the list bounds |
| Resource descriptor | System RAM, reserved RAM, MMIO, firmware-device ranges, resource attributes such as `PRESENT`, `INITIALIZED`, and `TESTED` | DXE core GCD builder | DXE allocations and the EFI memory map presented to the OS |
| Memory allocation | Address, length, memory type, and owner GUID for payload or firmware allocations | DXE core | Prevents allocations from overlapping the payload FD, PEI memory, or other reserved ranges |
| Firmware-volume HOB | Firmware-volume base and length | PEI/DXE firmware-volume discovery | Dispatches PEIM/DXE modules from the payload firmware volumes |
| Graphics GUID HOB | Framebuffer base/size, resolution, stride, and pixel format | `GraphicsOutputDxe`/GOP | Console output, splash rendering, and the UEFI display protocol |
| ACPI/system-table GUID HOB | ACPI and SMBIOS table addresses plus board PM/reset/ECAM data | ACPI, timer, reset, and PCI platform drivers | Installs ACPI tables and supplies OS-visible platform descriptions |
| Variable/SMMSTORE GUID HOB | Flash base, block geometry, variable/FTW ranges, communication buffer, and command port | SMMSTORE, variable, and FTW PEI/DXE drivers | UEFI variable reads/writes and recovery across reboot |
| Performance/timestamp GUID HOB | Coreboot/SEC timestamp records | Firmware performance consumers | Boot-time diagnostics and performance reporting |

HOBs are normally consumed during the same boot. DXE may turn their contents
into protocols, configuration tables, GCD descriptors, or installed ACPI
tables; the original HOB list is not a persistent store and is not an OS
interface by itself. In this flow, `BlSupportPei` is the producer of the
G4DEL platform GUID HOBs, `DxeMain` and platform DXE drivers are the consumers,
and `ExitBootServices` ends the firmware phase that owns those transient
structures.

## Coreboot table members versus HOB members

The two terms refer to different binary formats and different owners. A
**coreboot table member** is a tagged record written by coreboot. Every record
starts with the common member pair shown by
[`struct lb_record`](../../../src/commonlib/include/commonlib/coreboot_tables.h):

```c
struct lb_record {
        uint32_t tag;  /* LB_TAG_MEMORY, LB_TAG_FRAMEBUFFER, ... */
        uint32_t size; /* bytes in this record, including the common header */
};
```

The `tag` tells `CbParseLib` which record structure follows, and `size` lets a
newer producer be skipped safely by an older parser. For example,
`struct lb_memory` contains an array of `lb_memory_range` entries, while
`struct lb_cbmem_entry` contains a CBMEM address, entry size, and CBMEM ID.
Other members carry framebuffer geometry, ACPI RSDP pointers, serial settings,
timestamps, SMMSTORE geometry, or references to CBMEM objects. These records
are coreboot's producer-side ABI; they are not HOBs and they are not UEFI
protocols.

A **HOB member** is an entry in the PI HOB list. Its common member is the
`EFI_HOB_GENERIC_HEADER` (`HobType`, `HobLength`, and `Reserved`), followed by
the body for a handoff, resource descriptor, memory allocation, firmware
volume, CPU, or GUID-extension HOB. A GUID HOB's body contains the GUID and the
platform structure identified by that GUID. HOBs are owned by PEI/DXE and are
consumed through PI helpers such as `GetFirstGuidHob()` and the DXE GCD and
firmware-volume services.

The conversion is selective rather than a byte-for-byte copy:

```text
coreboot table member + CBMEM object
        │  CbParseLib validates tag/size and finds the record
        ▼
BlSupportPei policy converts fields and chooses PI attributes
        ▼
HOB member in the PEI HOB list
        │
        ├─ resource/allocation HOB → DXE GCD and EFI memory map
        ├─ graphics GUID HOB → GOP/console
        ├─ ACPI/system GUID HOB → ACPI and platform drivers
        └─ SMMSTORE/variable GUID HOB → variable and FTW drivers
```

For that reason, a valid coreboot-table member does not prove that its
corresponding HOB exists or has the right attributes. Debug both sides: first
check the coreboot record's tag, size, pointer, and source values; then check
the produced HOB type, GUID, length, address range, and resource attributes.

## From coreboot tables to EDK2 HOBs

The bridge is the coreboot table parser plus the payload's PEI support:

| Coreboot record / trigger | PEI parser and producer | Resulting HOB or effect |
| --- | --- | --- |
| `CB_TAG_MEMORY` entries | `CbParseLib` → `BlSupportPei` `ParseMemoryInfo()` | Memory-allocation and resource-descriptor HOBs for usable RAM, reserved ranges, MMIO, and firmware devices |
| `CB_TAG_FRAMEBUFFER` | `BlSupportPei` `ParseGfxInfo()` and `ParseGfxDeviceInfo()` | `gEfiGraphicsInfoHobGuid` and, when available, `gEfiGraphicsDeviceInfoHobGuid` |
| ACPI table record in the coreboot table | `BlSupportPei` `ParseSystemTable()` | `gUefiSystemTableInfoGuid` with ACPI and SMBIOS base/size |
| FADT fields | `BlSupportPei` `ParseAcpiInfo()` | `gUefiAcpiBoardInfoGuid` with PM bases, reset register/value, PM timer, and MCFG ECAM |
| `CB_TAG_SMMSTOREV2` | `BlSupportPei` parses SMMSTORE geometry | `gEfiSmmStoreInfoHobGuid`; SMMSTORE/FTW drivers validate and consume it |
| NVRAM/FTW ranges | `BlSupportPei` | `gVariableFlashInfoHobGuid`; FTW records recovery state |
| `CB_TAG_TIMESTAMPS` | `BlSupportPei` | `gEfiFirmwarePerformanceGuid` SEC performance data |
| Serial/console data | `CbParseLib` / `BlSupportPei` | Serial port and console configuration used to install debug output |

`CbParseLib` validates the coreboot table checksum and locates records;
`BlSupportPei` owns the policy that converts them into PI structures. The
source of the record definitions is
[`Coreboot.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Coreboot.h).

## G4DEL HOB inventory

### Basic HOB anatomy

Every HOB starts with `EFI_HOB_GENERIC_HEADER`:

```c
typedef struct {
  UINT16  HobType;
  UINT16  HobLength;
  UINT32  Reserved;
} EFI_HOB_GENERIC_HEADER;
```

Common types used on G4DEL:

| Type / GUID | Produced by | Purpose |
| --- | --- | --- |
| `EFI_HOB_TYPE_HANDOFF` | `PeiMain`/`DxeIpl` | PEI-to-DXE handoff/PHIT: boot mode, memory bottom/top, free range, end pointer |
| `EFI_HOB_TYPE_MEMORY_ALLOCATION` | `BlSupportPei`, DXE core | Reserved/allocated memory ranges (e.g. the payload FD) |
| `EFI_HOB_TYPE_RESOURCE_DESCRIPTOR` | `BlSupportPei` | Conventional RAM, reserved memory, MMIO ranges, and resource attributes |
| `EFI_HOB_TYPE_FV` / `FV2` / `FV3` | `BlSupportPei` `PeiReportRemainedFvs()` | Firmware volumes discovered in the payload FD |
| `EFI_HOB_TYPE_CPU` | `BlSupportPei` | Physical address bits and `SizeOfMemorySpace` |
| `EFI_HOB_TYPE_GUID_EXTENSION` | many modules | Typed data identified by a GUID (G4DEL platform HOBs) |
| `EFI_HOB_TYPE_UEFI_CAPSULE` | capsule processing | In-memory capsule image for update boot |

### G4DEL platform GUID HOBs

`BlSupportPei` parses the coreboot table and creates the platform records.
Consult the actual structures in
[`DasharoPayloadPkg/Include/Guid`](https://github.com/mahdi-sahebi/uefi_edk2/tree/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Guid):

| GUID HOB | Structure / source | What it carries | Main consumer |
| --- | --- | --- | --- |
| `gUefiSystemTableInfoGuid` | `SYSTEM_TABLE_INFO` | Coreboot's ACPI and SMBIOS table base/size | `AcpiPlatformDxe`, table installation |
| `gUefiAcpiBoardInfoGuid` | [`AcpiBoardInfoGuid.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Guid/AcpiBoardInfoGuid.h) | PM event/GPE/control bases, PM timer, reset register/value, PCIe ECAM base/size | `AcpiTimerLib`, `ResetSystemLib`, PCIe configuration code |
| `gEfiGraphicsInfoHobGuid` | `EFI_PEI_GRAPHICS_INFO_HOB` | Framebuffer base/size, resolution, stride, pixel format from coreboot | `GraphicsOutputDxe`/GOP setup |
| `gEfiGraphicsDeviceInfoHobGuid` | `EFI_PEI_GRAPHICS_DEVICE_INFO_HOB` | PCI graphics vendor/device and BAR index | GOP graphics-device selection |
| `gEfiSmmStoreInfoHobGuid` | [`SmmStoreInfoGuid.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Guid/SmmStoreInfoGuid.h) | SMMSTORE MMIO base, block size/count, communication buffer, APM command | SMMSTORE PEI/SMM and variable drivers |
| `gVariableFlashInfoHobGuid` | `VARIABLE_FLASH_INFO` | NVRAM variable, FTW working, and FTW spare ranges | FTW and variable services |
| `gEdkiiFaultTolerantWriteGuid` | FTW last-write record | Evidence that FTW recovery completed | Fault-tolerant write variable path |
| `gEfiTcgPhysicalPresenceInfoHobGuid` | [`TcgPhysicalPresenceGuid.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Guid/TcgPhysicalPresenceGuid.h) | TPM physical-presence PPI address/version and TPM version | TCG physical-presence handling |
| `gEfiFirmwarePerformanceGuid` | `FIRMWARE_SEC_PERFORMANCE` | SEC performance timestamps from coreboot | Firmware performance records |
| `gEfiMemoryTypeInformationGuid` | memory type array | Default object counts for DXE memory-type binning | DXE memory-type accounting |

The source values are coreboot table records defined in `Coreboot.h`:
`CB_TAG_MEMORY`, `CB_TAG_SERIAL`, `CB_TAG_FRAMEBUFFER`, `CB_TAG_TIMESTAMPS`,
`CB_TAG_SMMSTOREV2`, and related records.

## Memory HOBs and the resource map

`BlSupportPei` first records the low-memory layout explicitly:

| Range | Coreboot/PI intent | EDK2 HOB representation | GCD result in DXE |
| --- | --- | --- | --- |
| `0x00000000–0x00000FFF` | Reserved coreboot-table/header page | Reserved allocation/resource | Not usable system memory |
| `0x00001000–0x0009FFFF` | Usable low RAM below 1 MiB | System Memory resource HOB; must include `EFI_RESOURCE_ATTRIBUTE_TESTED` | Conventional memory after `3164a9ddbb`; before it, Present+Initialized without Tested mapped to Reserved |
| `0x000A0000–0x000FFFFF` | Reserved VGA/legacy region | Reserved resource | Not usable system memory |

`ParseMemoryInfo()` then walks the coreboot memory map and creates additional
resource and allocation HOBs. Resource attributes matter as much as the
address range:

- `EFI_RESOURCE_ATTRIBUTE_PRESENT | INITIALIZED` describes populated, initialized
  memory.
- `EFI_RESOURCE_ATTRIBUTE_TESTED` tells DXE GCD that the range was tested and
  may become usable.
- Memory above 4 GiB clears `TESTED` in the current callback path, while
  System Memory below 4 GiB is tracked for the PEI-memory selection.
- Non-present entries become resource HOBs without the present attribute;
  reserved entries become `EfiACPIReclaimMemory`; firmware devices are
  represented separately.

`PeiServicesInstallPeiMemory()` establishes the 64 MiB `PEI_MEM_SIZE` region at
the top of usable low memory (aligned down to 64 KiB), and the payload FD
itself is marked `EfiBootServicesData`. The selection must verify that the
computed `UsableLowMemTop` is at least `BASE_1MB + PEI_MEM_SIZE`; otherwise the
subtraction can underflow.

When debugging memory problems, compare the PI resource HOBs with the
coreboot memory table and the OS's final E820/EFI memory map. A mismatch may
come from a missing table update, a dropped resource attribute, or a later DXE
allocation rather than from PEI itself.

## Challenges, bugs, and how they were solved

### Low-memory HOB omitted `TESTED` — Kali real-mode trampoline

- **Observed:** Kali Live `6.16.8+kali-amd64` and installed Kali
  `7.0.12+kali-amd64` both logged `No sub-1M memory is available for the
  trampoline`, then panicked with `Real mode trampoline was not allocated`.
  The EFI descriptor list began at 1 MiB. A later UEFI Shell `memmap -b`
  capture had no descriptor for `0x1000–0x9ffff`, while Fedora 45 reported
  that range as Conventional memory.
- **Cause and reason:** Coreboot declared `0x0–0xa0000` as conventional RAM,
  but EDK2 reserved the first page for the coreboot header and described
  `0x1000–0x9ffff` as System Memory without `EFI_RESOURCE_ATTRIBUTE_TESTED`.
  Per the PI HOB/GCD mapping, Present+Initialized but untested system memory
  is treated as Reserved, so Linux received no usable memory below 1 MiB.
- **How solved:** Paired EDK2 commit
  [`3164a9ddbb`](https://github.com/mahdi-sahebi/uefi_edk2/commit/3164a9ddbbd324b4e36f1b5976d2b343b3d29ae2)
  adds `EFI_RESOURCE_ATTRIBUTE_TESTED` to the low System Memory HOB. A clean
  build checked out the corrected EDK2 revision and succeeded; the
  replacement ROM/ZIP hashes are recorded in the
  [problem ledger](../../g4del/problem_ledger.md#p16--kali-real-mode-trampoline-has-no-low-memory).
- **Verification boundary:** Source/build fix verified. The flashed chip must
  be read back and `memmap -b` plus both Kali entries re-tested to prove the
  range is Available and the OS boots. Earlier builds made before the fix,
  such as the Dec 8 15:03 ROM, do not validate it.

### Fragmented low-RAM selection and HOB bounds — P06 risk

- **Risk:** Earlier source analysis found a possible `UsableLowMemTop` underflow
  when no qualifying contiguous low-memory fragment was recorded, plus unsafe
  assumptions around HOB addresses/lengths. Selecting a 64 MiB PEI range
  across fragmented low RAM could compute an invalid `PeiMemBase` and crash
  PEI core.
- **Reason:** The callback originally skipped regions smaller than
  `PEI_MEM_SIZE` while tracking the top of low RAM, so fragmented memory could
  leave the top at zero; subtraction then wrapped below zero.
- **How hardened:**
  - Paired EDK2 `6c77766915` tracks the highest low-RAM top regardless of each
    fragment's size, preventing the underflow on fragmented low RAM.
  - [`93031d0505`](https://github.com/mahdi-sahebi/uefi_edk2/commit/93031d050506c7359cc719733b27c246429605c9)
    checks `ParseMemoryInfo()` status, rejects insufficient low RAM before
    calling `PeiServicesInstallPeiMemory()`, logs the selected base/size and
    return status, and hardens SMMSTORE/FTW geometry checks.
  - The portable diagnostic helpers validate HOB length/remaining bounds,
    end-marker length, range overflow, and framebuffer ranges.
- **Verification boundary:** Static hardening documented; current-runtime
  memory map unresolved. Capture PEI memory base/size plus HOB/memory results
  on the physical board; the older captures that reached later PEI stages do
  not isolate which hardening path they used.

### SMMSTORE and FTW HOB geometry — P07

- **Observed/history:** Older PEI captures showed invalid FTW workspace
  observations and timer assertions. A Nov 21 post-flash serial capture again
  reported invalid working and spare FTW workspaces but still installed the
  completion PPI and continued.
- **Reason/risk:** The variable-store/FTW split is computed from the SMMSTORE
  HOB's base, block size, and block count. Wrong geometry or unchecked
  multiplication/pointer arithmetic could mis-size the FV, working, spare, and
  variable ranges.
- **How addressed:**
  - [`e202ffc01d`](https://github.com/mahdi-sahebi/uefi_edk2/commit/e202ffc01d)
    validates the SMMSTORE flash HOB before use.
  - `93031d0505` validates non-null MMIO address, nonzero block size, minimum
    block count, multiplication overflow, MMIO address overflow, and minimum
    FV/variable-store size in `ValidateFvHeader()`.
  - The flash map reserves 256 KiB for SMMSTORE v2; completion status is
    logged.
- **Verification boundary:** Source changes present; variable persistence and
  current board behavior unverified. Confirm HOB geometry and FTW PPI
  status, then test writes/reboot persistence from an interactive
  environment.

### HOB-list validation failure and diagnostic coverage

- **Observed:** A 2026-11-21 SOL capture reported a HOB-list failure
  (`end pointer before HOB list`), yet continued through Shell and Kali
  launch. The failure therefore did not gate that boot attempt.
- **Reason in the check:** The preboot diagnostic reads the HOB configuration
  table, expects a PHIT as the first entry, and compares
  `EfiEndOfHobList` with the HOB-list start. If the logged end pointer is
  below the list start, it records `end pointer before HOB list` and stops its
  bounded walk. The diagnostic does not repair the list; it can flag a
  malformed/truncated PHIT range or inconsistent metadata. The specific PHIT
  values from the old capture need to be rechecked before assigning a cause,
  so this remains **unresolved**.
- **How diagnostics improved:**
  - Paired EDK2 `02abfe2d0e` adds detailed preboot HOB diagnostics: PHIT
    address/type/length, memory bottom/top, free bounds, end pointer, each
    HOB entry, end-marker checks, and a bounded 4096-entry walk.
  - [`a08bf2bd30`](https://github.com/mahdi-sahebi/uefi_edk2/commit/a08bf2bd30)
    routes G4DEL HOB diagnostics directly to UART so they appear in SOL logs
    without depending on the graphical console.
  - `G4delDiagHobHeaderReason()` in
    [`G4delDiagnosticChecks.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/G4delDiagnosticChecks/G4delDiagnosticChecks.c)
    distinguishes short headers, lengths exceeding the remaining span, and a
    wrong end-marker length.
- **Verification boundary:** Diagnostic source/build present; the old
  `end pointer before HOB list` event is not shown fixed by these logging
  changes. A new capture with the detailed PHIT/HOB entries is required to
  determine whether the list metadata or the check interpretation was wrong.

### FSP HOB diagnostics and graphics HOB fallback

- **FSP HOB diagnostics:** Coreboot commits
  [`43e87f22ce`](https://github.com/mahdi-sahebi/uefi_coreboot/commit/43e87f22ce1f3cb901507fab60ed6f883163a8f6)
  and `bb958f8d7c` enabled G4DEL FSP HOB diagnostics, and coreboot
  `1fa0eebd7f` added detailed HOB diagnostic tests. These make HOB-related
  output visible during bring-up; they do not by themselves prove a runtime
  HOB defect is fixed.
- **Graphics HOBs:** On the 2026-11-04 capture, coreboot registered a linear
  framebuffer at `0x94000000` (3 MiB, 1024×768, pitch 4096 bytes, 32 bpp).
  EDK2 reported successful **Graphics Info HOB** installation with matching
  geometry, but a **GraphicsDeviceInfo HOB** was unavailable, so GOP logged
  that it would probe PCI display BARs instead. The fallback is a supported
  path, and static/source compilation succeeds; visible splash/GOP output on
  the board remains unverified.
- **Related EBS memory-type bounds:** Paired EDK2 `a7c45bf5ee` changed EBS
  memory-type handling to an unsigned bounds check. That is adjacent memory-map
  hardening, not a HOB producer fix; see
  [problems and fixes](../../g4del_boot_menu/bugs_and_fixes.md#paired-edk2-fixes-and-diagnostics).

### HOB challenge summary

| Challenge / bug | Symptom or risk | Cause or reason | Resolution / how solved | Current verification |
| --- | --- | --- | --- | --- |
| Low memory below 1 MiB unavailable | Kali/Ubuntu real-mode trampoline panic | System Memory HOB lacked `TESTED`, so GCD marked it Reserved | `3164a9ddbb` adds `TESTED` | Source/build verified; board + readback pending |
| Fragmented low RAM/PEI memory selection | Underflow/invalid `PeiMemBase`, PEI crash risk | `UsableLowMemTop` stayed zero when fragments were <64 MiB | `6c77766915`, `93031d0505` track top and validate before install | Static hardening; runtime map pending |
| SMMSTORE/FTW geometry | Invalid workspaces, assertion risk, unverified persistence | Unchecked HOB base/block arithmetic and FV header sizes | `e202ffc01d`, `93031d0505` range/header validation | Source present; persistence test pending |
| HOB-list check failure | SOL prints `end pointer before HOB list`, boot continues | PHIT end pointer below list start, or inconsistent metadata; exact cause unresolved | Detailed diagnostics `02abfe2d0e`, `a08bf2bd30`; no repair claim | Unresolved; new PHIT/HOB capture needed |
| GraphicsDeviceInfo HOB unavailable | GOP falls back to probing PCI display BARs | Coreboot/PEI did not provide the graphics-device HOB in that capture | Fallback works in source; no speculative change | Visible output unverified |
| FSP HOB diagnostics absent from bring-up | Harder to see HOB creation/failures on SOL | Diagnostics not enabled/routed | `43e87f22ce`, `bb958f8d7c`, `1fa0eebd7f` enable/test diagnostics | Diagnostic coverage only; not a hardware fix |

## Observing and validating HOBs

The UEFI Shell dynamic command `g4diag` exposes the G4DEL diagnostic library:

```text
FS0:\> g4diag run hob
FS0:\> g4diag run memory
FS0:\> g4diag run acpi
FS0:\> g4diag run all
```

The command is implemented in
[`G4delDiagCommand.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/G4delDiagCommand/G4delDiagCommand.c)
and its checks in
[`G4delDiagnosticChecks.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/G4delDiagnosticChecks/G4delDiagnosticChecks.c).
For a static view of the code path, search the EDK2 build log for
`BuildGuidHob` / `BuildGuidDataHob` and cross-reference with the destination
library.

Useful checkpoints in a capture:

1. **Coreboot side:** coreboot-table records and `CBMEM`/flash layout output
   identify the input memory map, framebuffer, ACPI, and SMMSTORE data.
2. **PEI side:** `[GX-MEM]` range logs, `[EDK2-DIAG]` parse/install statuses,
   `BlSupportPei complete acpi_hob=... smmstore_hob=...`, and graphics HOB
   messages show whether the producer ran.
3. **DXE side:** `[GX-DXE] incoming HOB list=...`, `PREBOOT HOB table present=...`,
   PHIT/HOB detail lines, and HOB-list/PEI-memory check verdicts show whether
   the consumer accepted the list.
4. **OS side:** the UEFI Shell `memmap -b` or Linux EFI/E820 output is the
   runtime proof that the intended memory attributes reached the OS.

A serial line saying a HOB was created does not prove the consuming DXE
driver accepted it, and an absence of a line may only mean that the build used
a different UART route. Correlate against the exact EDK2 revision and image
hash.

## Verification boundary and next tests

- **Verified statically/source/build:** HOB construction paths, GUID
  structures, low-memory `TESTED` correction, PEI low-RAM validation, SMMSTORE
  geometry checks, detailed HOB diagnostic code, and the replacement build
  artifacts.
- **Not verified on the current physical board:** actual HOB list contents,
  complete PEI-to-DXE memory map, SMMSTORE/FTW persistence, graphics HOB/GOP
  output, and Kali/Ubuntu post-fix boot.
- **Required next capture:**
  1. Record flash-chip full readback and the exact ROM/ZIP hash.
  2. Capture the complete SOL log from reset, including detailed `PREBOOT HOB`
     and `[EDK2-DIAG]` lines, on the replacement image.
  3. In the UEFI Shell run `g4diag run all`, `memmap -b`, and verify
     `0x1000–0x9ffff` is Available/Conventional.
  4. Boot both Kali entries and Ubuntu/Fedora with `efi=debug memblock=debug`
     (or equivalent), and capture the first post-EBS Linux output.
  5. Re-test variable writes and reboot persistence after confirming the
     SMMSTORE/FTW HOB geometry.
  6. For any HOB-list failure, save the full PHIT and entry-dump lines rather
     than only the summary verdict.

## Source links

- [PI 1.8 Volume 2](https://uefi.org/specs/PI/1.8A/V2_Platform_Initialization.html)
- [`PiHob.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdePkg/Include/Pi/PiHob.h)
- [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c)
- [`CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c)
- [`Coreboot.h`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Include/Coreboot.h)
- [`DasharoPayloadPkg.dec`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dec)
- [`G4delDiagnosticChecks.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/G4delDiagnosticChecks/G4delDiagnosticChecks.c)
- [`DxeMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Dxe/DxeMain/DxeMain.c)
- [`SmmStorePei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SmmStorePei/SmmStorePei.c)
- [PI HOB-to-GCD mapping](https://uefi.org/specs/PI/1.8A/V2_DXE_Foundation.html)

## Related pages

- [PI firmware volume](../pi/firmware_volume/pi_firmware_volume.md)
- [PEI core](../../11_pei_core/pei_core.md)
- [DXE core](../../12_dxe_core/dxe_core.md)
- [ACPI](../acpi/acpi.md)
- [Boot splash](../../21_boot_splash/boot_splash.md)
- [SMMSTORE](../smmstore/smmstore.md)
- [Problems, source fixes, and remaining verification](../../g4del_boot_menu/bugs_and_fixes.md)
- [OS startup diagnosis](../../g4del_os_startup.md)
- [Kali boot trace](../../g4del_kali_boot_trace.md)
- [Problem ledger](../../g4del/problem_ledger.md)
- [BIOS inspection](../../04_bios_inspection/bios_inspection.md)

---

## Documentation navigation

[Documentation index](../../README.md) · [Current G4DEL guide](../../g4del_boot_menu/README.md) · [Glossary](../../g4del_boot_menu/glossary.md) · [Evidence and images](../../g4del_boot_menu/evidence_and_images.md) · [Commit audit](../../g4del_boot_menu/commit_audit.md)
