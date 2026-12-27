# SEC core: first payload stage

![Visual table of contents for SEC core: first payload stage](g4del_boot_menu-sec_core.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

SEC (Security) is the **payload bootstrap target**: its target is to turn the
coreboot jump into a valid PI hand-off for the generic PEI Core. It owns only
the pre-PEI environment—entry arguments, temporary stack, CPU/IDT setup, early
diagnostics, `EFI_SEC_PEI_HAND_OFF`, and the PEI-Core call. It does not target
device discovery, the final memory map, HOB production, or OS boot policy.

In the G4DEL layout, coreboot performs the hardware and DRAM initialization;
it loads `UEFIPAYLOAD.fd`, and control then enters the payload's SEC/PEI path.
The SEC module in this tree is
[`DasharoPayloadPkg/SecCore/SecCore.inf`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecCore.inf).

Official background: [UEFI PI Specification, Volume 1 (SEC)](https://uefi.org/specs/PI/1.8A/V1_Overview.html)
and [EDK2 SEC core documentation](../../payloads/external/edk2/workspace/dasharo/MdeModulePkg/Core/Pei/PeiMain.inf).

## Entry and responsibilities

The PEIFV starts with `SecCore.inf` in
[`DasharoPayloadPkg.fdf`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/DasharoPayloadPkg.fdf).
Unlike a PEIM, this SEC INF does not use a C `ENTRY_POINT` field. The firmware
image entry symbol is `_ModuleEntryPoint` in the IA32 assembly
[`Ia32/SecEntry.nasm`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/Ia32/SecEntry.nasm)
and `Ia32/Stack.nasm`. `_ModuleEntryPoint` disables interrupts, installs the
temporary stack, passes the payload/FV arguments, and calls
`SecStartup()` in
[`SecMain.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecMain.c).

The G4DEL SEC implementation does five things before PEI:

1. Reads the coreboot handoff parameter and configures the serial port using
   [`Library/SecSerialPortLib`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/Library/SecSerialPortLib/SecSerialPortLib.c).
2. Writes the coreboot version/banner and `[EDK2-DIAG] CHECKPOINT SEC ...` to
   serial, and initializes the optional early VGA text path in
   [`edkii_vga.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/edkii_vga.c).
3. Processes library constructors, initializes floating-point state, and sets
   up a temporary IDT in temporary RAM.
4. Fills `EFI_SEC_PEI_HAND_OFF` with the boot firmware volume base/size and
   temporary RAM/stack ranges.
5. Calls `FindAndReportEntryPoints()` in
   [`FindPeiCore.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/FindPeiCore.c)
   to locate the `PEI_CORE` FFS file and transfers control to the `PeiCore()`
   entry declared by [`PeiMain.inf`](../../payloads/external/edk2/workspace/dasharo/MdeModulePkg/Core/Pei/PeiMain.inf).

The source includes verification checks for the temporary stack size and
returns from PEI via `ASSERT`; a PEI return to SEC is fatal.

## What SEC does, and why it runs before PEI Core

SEC is the small bootstrap layer between the coreboot payload jump and the
generic EDK2 PEI Core. It does not enumerate devices, create the final memory
map, or dispatch PEIMs. Its job is to create the minimum execution context
that allows PEI Core to run safely:

1. **Accept the payload entry arguments.** `_ModuleEntryPoint` saves the
   bootloader argument and receives the payload firmware-volume address and
   temporary-stack values in
   [`SecEntry.nasm`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/Ia32/SecEntry.nasm).
2. **Install a usable temporary stack.** The assembly switches from the
   incoming coreboot stack to `PcdPayloadStackTop`; this gives SEC and the
   first PEI instructions a known stack before PEI memory services exist.
3. **Initialize the CPU-side environment.**
   [`SecStartup()`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecMain.c#L77)
   runs constructors, initializes floating-point state, and prepares the
   temporary IDT and early diagnostics.
4. **Describe the hand-off.** `SecStartup()` fills
   `EFI_SEC_PEI_HAND_OFF` with the boot firmware volume, temporary RAM, PEI
   heap, and stack ranges. PEI Core uses this structure to initialize its
   services; it is not the same thing as the later DXE HOB list.
5. **Publish SEC's temporary-RAM PPI.** The temporary-RAM support callback lets
   PEI migrate its heap/stack to permanent memory after memory initialization.
6. **Locate and call PEI Core.**
   [`SecStartupPhase2()`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecMain.c#L219)
   calls `FindAndReportEntryPoints()` in
   [`FindPeiCore.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/FindPeiCore.c),
   finds the `PEI_CORE` file in the boot firmware volume, and invokes the
   `PeiCore()` entry from `PeiMain.inf`.

### Why PEI Core cannot be the first EDK2 code here

PEI Core is generic code. It assumes that SEC has already supplied the
`EFI_SEC_PEI_HAND_OFF` data, a valid temporary stack/heap, the boot firmware
volume containing PEI Core, and the initial PPI list. Without SEC, PEI Core
would not know where its firmware volume is, where it may allocate early
objects, or how to migrate temporary memory. That is why the order is:

```text
coreboot jumps to payload
  → SecEntry.nasm::_ModuleEntryPoint
  → SecMain.c::SecStartup()
  → SecStartupPhase2()/FindPeiCore.c
  → MdeModulePkg/Core/Pei/PeiMain.inf::PeiCore()
```

Coreboot has already initialized DRAM on this platform, so Dasharo SEC does
not perform chipset DRAM training. It still must perform the PI SEC contract:
establish the payload execution context and hand PEI Core the information it
needs to start. After PEI begins, `BlSupportPei` parses coreboot records and
publishes platform HOBs; that work is not SEC's responsibility.

## SEC Core versus PEI Core responsibilities

| Component | Responsibility | Evidence in this source tree |
| --- | --- | --- |
| **Dasharo `SecCore`** | Bootstrap the payload: consume the entry arguments, install the temporary stack, initialize constructors/FPU/IDT and early diagnostics, fill `EFI_SEC_PEI_HAND_OFF`, publish temporary-RAM support, locate `PEI_CORE`, and call it. | [`SecMain.c:77`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecMain.c#L77), [`SecStartupPhase2()`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecMain.c#L219), [`SecTemporaryRamSupport()`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecMain.c#L318), [`SecCore.inf`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecCore.inf) |
| **Generic `PeiCore`** | Run the PEI execution environment: consume SEC's hand-off, initialize PEI services and the HOB list, dispatch PEIMs according to firmware-volume/dependency rules, install permanent PEI memory, process PPIs, and finish the PEI-to-DXE hand-off. | [`PeiCore()`](../../payloads/external/edk2/workspace/dasharo/MdeModulePkg/Core/Pei/PeiMain/PeiMain.c#L349), [`PeiDispatcher()`](../../payloads/external/edk2/workspace/dasharo/MdeModulePkg/Core/Pei/PeiMain/PeiMain.c#L941), [`PeiMain.inf`](../../payloads/external/edk2/workspace/dasharo/MdeModulePkg/Core/Pei/PeiMain.inf) |
| **G4DEL `BlSupportPei`** | A PEIM dispatched by PEI Core; parse coreboot records and convert them into platform resource, graphics, ACPI, SMMSTORE, TPM, and other GUID HOBs. | [`BlPeiEntryPoint()`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c#L835), [`CbParseLib::FindCbTag()`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c#L214) |

In short: **SEC prepares the conditions for PEI Core; PEI Core runs the PEI
framework; PEIMs such as `BlSupportPei` perform board-specific parsing and
publish the data that DXE consumes.** SEC is not a second PEI Core, and PEI
Core is not the board-specific coreboot-table parser.

## SEC problems addressed in DasharoPayloadPkg

These are source-level fixes and diagnostics in the paired EDK2 repository;
they are not claims that every physical board capture passed the same path.

### Linear framebuffer was not available to SEC diagnostics

The original SEC VGA helper assumed the legacy text buffer at `0xB8000`. G4DEL
uses a coreboot-provided linear framebuffer, so SEC could start while its VGA
diagnostics were invisible or written to the wrong device. Commit
[`7f834d62222a`](https://github.com/mahdi-sahebi/uefi_edk2/commit/7f834d62222a08dc506f3c820f93129f7d059032)
solved this by parsing `CB_TAG_FRAMEBUFFER`, validating the geometry and pixel
masks, and configuring SEC output from the coreboot framebuffer record.

The implementation is split between:

- [`CbParseLib.c::ParseGfxInfo()`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c)
- [`edkii_vga.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/edkii_vga.c)
- [`SecMain.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecMain.c)

### Early serial output was difficult to localize

The payload initially had weak or misleading early serial visibility. Commits
[`d8efa42cd0e0`](https://github.com/mahdi-sahebi/uefi_edk2/commit/d8efa42cd0e03de07fd06f00713d3f83d919901b)
and [`6bca6ca99244`](https://github.com/mahdi-sahebi/uefi_edk2/commit/6bca6ca99244e6f56991e99eb6e064f6d930d72e)
routed early SEC output through the board port, mirrored VGA text where
appropriate, and added checkpoints so a UART stall or missing VGA output could
be separated from a failure to enter SEC or PEI. The relevant paths are
[`SecSerialPortLib.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/Library/SecSerialPortLib/SecSerialPortLib.c)
and [`SecMain.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecMain.c).

These changes improve observability; they do not repair a bad coreboot payload
entry pointer or prove that a captured UART is physically connected.

## HOBs, PPIs, and payload passing

SEC publishes the temporary-RAM support PPI
(`gEfiTemporaryRamSupportPpiGuid`) through `mPeiSecPlatformInformationPpi`.
The `SecTemporaryRamSupport()` callback migrates the PEI heap/stack from
temporary RAM to permanent memory and re-bases the IDT. The SEC-to-PEI
handoff is the `EFI_SEC_PEI_HAND_OFF` structure plus the boot FV and the
initial PPI list; this is not the same as the full HOB list that PEI passes
to DXE.

### Two different objects are called “HOB” in the hand-off notes

Coreboot's [`payload_run()`](../../src/lib/prog_loaders.c#L1155) first obtains
an EDK2/FSP HOB-list pointer with `fsp_get_hob_list()` and falls back to
`CBMEM_ID_HOB_POINTER`; it then passes that pointer as the payload argument at
[`prog_entry(payload)(hob_list)`](../../src/lib/prog_loaders.c#L1184). The SEC
assembly receives that value as `BootloaderParameter`, and
[`SecStartup()`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecMain.c#L77)
forwards it only to the early serial and VGA helpers. The Dasharo SEC path does
not walk that EDK2 HOB list.

The **coreboot table** is a separate record format. In the G4DEL PEI path,
[`GetParameterBase()`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c#L135)
reads `GET_BOOTLOADER_PARAMETER()`, validates the `LBIO` header with
`IsValidCbTable()`, and, when the argument is not a coreboot-table pointer,
scans low memory and follows `CB_TAG_FORWARD` to the full table. Then
[`FindCbTag()`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c#L214)
walks the table records by tag.

### Where coreboot data becomes PEI HOBs

[`BlPeiEntryPoint()`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c#L835)
is the PEIM that converts those coreboot records into the EDK2 PEI HOB list:

- `ParseMemoryInfo()` at
  [`BlSupportPei.c:936`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c#L936)
  reads `CB_TAG_MEMORY` through `CbParseLib` and installs the PEI memory map.
- `ParseGfxInfo()` at
  [`BlSupportPei.c:1091`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c#L1091)
  reads the framebuffer record and publishes `gEfiGraphicsInfoHobGuid` with
  `BuildGuidHob()`.
- `ParseSystemTable()` at
  [`BlSupportPei.c:1287`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c#L1287)
  reads ACPI/SMBIOS CBMEM records and publishes
  `gUefiSystemTableInfoGuid` at line 1299.
- `ParseAcpiInfo()` at
  [`BlSupportPei.c:1332`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c#L1332)
  decodes FADT/MCFG values and publishes `gUefiAcpiBoardInfoGuid` at line
  1353.

Therefore, the accurate path is:

```text
coreboot HOB pointer ──passed as payload argument──> SEC (not parsed)
coreboot table (LBIO records) ──CbParseLib──> BlSupportPei
                                           └──BuildGuidHob()──> PEI HOB list
```

The generic `UefiPayloadPkg` entry has a separate HOB walker in
[`UniversalPayloadEntry.c:_ModuleEntryPoint()`](../../payloads/external/edk2/workspace/dasharo/UefiPayloadPkg/UefiPayloadEntry/UniversalPayloadEntry.c#L452): it assigns
`mHobList`, calls `PrintHob()`/`BuildHobs()`, and passes the result to DXE. That
generic entry is not the `DasharoPayloadPkg` SEC/PEI path selected by
[`DasharoPayloadPkg.fdf`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/DasharoPayloadPkg.fdf).

SEC itself does not create the full G4DEL memory map; `BlSupportPei` and the
standard PEI HOB services do.

## Coreboot and EDK2 boundary

| Step | Coreboot | EDK2 payload |
| --- | --- | --- |
| Early CPU/memory | bootblock, romstage, FSP-M | not active yet |
| Payload load | locates and copies `UEFIPAYLOAD.fd` into RAM, jumps to payload entry | SEC entry starts |
| Temporary RAM | coreboot usually leaves CAR/stack conventions documented by the payload glue | SEC uses temporary RAM and then migrates |
| PEI handoff | coreboot table/CBMEM available | `CbParseLib`/`BlSupportPei` produce HOBs |

The exact payload entry mechanism is controlled by the coreboot EDK2 payload
integration in [`payloads/external/Makefile.mk`](../../payloads/external/Makefile.mk)
and [`payloads/external/edk2/Makefile`](../../payloads/external/edk2/Makefile).
Record both source revisions when diagnosing an entry failure.

## Source links

- [`SecCore.inf`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecCore.inf)
- [`SecMain.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/SecMain.c)
- [`FindPeiCore.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/FindPeiCore.c)
- [`edkii_vga.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/SecCore/edkii_vga.c)
- [`SecSerialPortLib.c`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/Library/SecSerialPortLib/SecSerialPortLib.c)
- [`DasharoPayloadPkg.fdf`](../../payloads/external/edk2/workspace/dasharo/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
- [PI 1.8 specification](https://uefi.org/specs/PI/1.8A/)

## Related pages

- [SEC versus PEI entry path](sec_pei_entry.md)
- [PI firmware volume](../01_uefi_concepts/pi/firmware_volume/pi_firmware_volume.md)
- [PEI core](../11_pei_core/pei_core.md)
- [HOB](../01_uefi_concepts/hob/hob.md)
- [BIOS inspection](../04_bios_inspection/bios_inspection.md)
- [Boot menu](../g4del_boot_menu/boot_menu.md)
