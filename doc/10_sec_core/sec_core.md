# SEC core: first payload stage

![Visual table of contents for SEC core: first payload stage](g4del_boot_menu-sec_core.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

SEC (Security) is the first PI phase after reset in a standard EDK2 firmware
image. In the G4DEL layout, coreboot performs the hardware and DRAM
initialization; it loads `UEFIPAYLOAD.fd`, and control then enters the
payload's SEC/PEI path. The SEC module in this tree is
[`DasharoPayloadPkg/SecCore/SecCore.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/SecCore.inf).

Official background: [UEFI PI Specification, Volume 1 (SEC)](https://uefi.org/specs/PI/1.8A/V1_Overview.html)
and [EDK2 SEC core documentation](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Core/Pei/PeiMain.inf).

## Entry and responsibilities

The PEIFV starts with `SecCore.inf` in
[`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf).
Unlike a PEIM, this SEC INF does not use a C `ENTRY_POINT` field. The firmware
image entry symbol is `_ModuleEntryPoint` in the IA32 assembly
[`Ia32/SecEntry.nasm`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/Ia32/SecEntry.nasm)
and `Ia32/Stack.nasm`. `_ModuleEntryPoint` disables interrupts, installs the
temporary stack, passes the payload/FV arguments, and calls
`SecStartup()` in
[`SecMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/SecMain.c).

The G4DEL SEC implementation does five things before PEI:

1. Reads the coreboot handoff parameter and configures the serial port using
   [`Library/SecSerialPortLib`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/SecSerialPortLib/SecSerialPortLib.c).
2. Writes the coreboot version/banner and `[EDK2-DIAG] CHECKPOINT SEC ...` to
   serial, and initializes the optional early VGA text path in
   [`edkii_vga.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/edkii_vga.c).
3. Processes library constructors, initializes floating-point state, and sets
   up a temporary IDT in temporary RAM.
4. Fills `EFI_SEC_PEI_HAND_OFF` with the boot firmware volume base/size and
   temporary RAM/stack ranges.
5. Calls `FindAndReportEntryPoints()` in
   [`FindPeiCore.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/FindPeiCore.c)
   to locate the `PEI_CORE` FFS file and transfers control to the `PeiCore()`
   entry declared by [`PeiMain.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Pei/PeiMain.inf).

The source includes verification checks for the temporary stack size and
returns from PEI via `ASSERT`; a PEI return to SEC is fatal.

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

- [`CbParseLib.c::ParseGfxInfo()`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c)
- [`edkii_vga.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/edkii_vga.c)
- [`SecMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/SecMain.c)

### Early serial output was difficult to localize

The payload initially had weak or misleading early serial visibility. Commits
[`d8efa42cd0e0`](https://github.com/mahdi-sahebi/uefi_edk2/commit/d8efa42cd0e03de07fd06f00713d3f83d919901b)
and [`6bca6ca99244`](https://github.com/mahdi-sahebi/uefi_edk2/commit/6bca6ca99244e6f56991e99eb6e064f6d930d72e)
routed early SEC output through the board port, mirrored VGA text where
appropriate, and added checkpoints so a UART stall or missing VGA output could
be separated from a failure to enter SEC or PEI. The relevant paths are
[`SecSerialPortLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/SecSerialPortLib/SecSerialPortLib.c)
and [`SecMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/SecMain.c).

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

The coreboot table pointer arrives as `BootloaderParameter`. Dasharo's SEC
code forwards it into the early serial/VGA setup. The `CbParseLib` parser in
PEI later consumes the coreboot tables and produces the HOBs described in
[HOB](../01_uefi_concepts/hob/hob.md). SEC itself does not create the full G4DEL memory map.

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

- [`SecCore.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/SecCore.inf)
- [`SecMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/SecMain.c)
- [`FindPeiCore.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/FindPeiCore.c)
- [`edkii_vga.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/edkii_vga.c)
- [`SecSerialPortLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/SecSerialPortLib/SecSerialPortLib.c)
- [`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
- [PI 1.8 specification](https://uefi.org/specs/PI/1.8A/)

## Related pages

- [SEC versus PEI entry path](sec_pei_entry.md)
- [PI firmware volume](../01_uefi_concepts/pi/firmware_volume/pi_firmware_volume.md)
- [PEI core](../11_pei_core/pei_core.md)
- [HOB](../01_uefi_concepts/hob/hob.md)
- [BIOS inspection](../04_bios_inspection/bios_inspection.md)
- [Boot menu](../g4del_boot_menu/boot_menu.md)
