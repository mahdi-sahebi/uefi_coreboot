# SEC core: first payload stage

![Visual table of contents for SEC core: first payload stage](../images/cards/g4del_boot_menu-sec_core.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

SEC (Security) is the first PI phase after reset in a standard EDK2 firmware
image. In the G4DEL layout, coreboot performs the hardware and DRAM
initialization; it loads `UEFIPAYLOAD.fd`, and control then enters the
payload's SEC/PEI path. The SEC module in this tree is
[`DasharoPayloadPkg/SecCore/SecCore.inf`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/SecCore/SecCore.inf).

Official background: [UEFI PI Specification, Volume 1 (SEC)](https://uefi.org/specs/PI/1.8A/V1_Overview.html)
and [EDK2 SEC core documentation](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Core/Pei/PeiMain.inf).

## Entry and responsibilities

The PEIFV starts with `SecCore.inf` in
[`DasharoPayloadPkg.fdf`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/DasharoPayloadPkg.fdf).
The SEC entry is IA32 assembly in
[`Ia32/SecEntry.nasm`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/SecCore/Ia32/SecEntry.nasm)
and `Ia32/Stack.nasm`, which establish a temporary stack and call
`SecStartup()` in
[`SecMain.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/SecCore/SecMain.c).

The G4DEL SEC implementation does five things before PEI:

1. Reads the coreboot handoff parameter and configures the serial port using
   [`Library/SecSerialPortLib`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Library/SecSerialPortLib/SecSerialPortLib.c).
2. Writes the coreboot version/banner and `[EDK2-DIAG] CHECKPOINT SEC ...` to
   serial, and initializes the optional early VGA text path in
   [`edkii_vga.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/SecCore/edkii_vga.c).
3. Processes library constructors, initializes floating-point state, and sets
   up a temporary IDT in temporary RAM.
4. Fills `EFI_SEC_PEI_HAND_OFF` with the boot firmware volume base/size and
   temporary RAM/stack ranges.
5. Calls `FindAndReportEntryPoints()` in
   [`FindPeiCore.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/SecCore/FindPeiCore.c)
   to locate the `PEI_CORE` FFS file and transfers control to
   `PeiCoreEntryPoint`.

The source includes verification checks for the temporary stack size and
returns from PEI via `ASSERT`; a PEI return to SEC is fatal.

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
[HOB](hob.md). SEC itself does not create the full G4DEL memory map.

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

- [`SecCore.inf`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/SecCore/SecCore.inf)
- [`SecMain.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/SecCore/SecMain.c)
- [`FindPeiCore.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/SecCore/FindPeiCore.c)
- [`edkii_vga.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/SecCore/edkii_vga.c)
- [`SecSerialPortLib.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Library/SecSerialPortLib/SecSerialPortLib.c)
- [`DasharoPayloadPkg.fdf`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
- [PI 1.8 specification](https://uefi.org/specs/PI/1.8A/)

## Related pages

- [PI firmware volume](pi_firmware_volume.md)
- [PEI core](pei_core.md)
- [HOB](hob.md)
- [BIOS inspection](bios_inspection.md)
- [Boot menu](boot_menu.md)
