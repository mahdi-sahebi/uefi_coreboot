# EDK2 payload entry: SEC versus PEI core

This page answers two related questions:

1. What is the difference between the SEC entry and the PEI core entry?
2. Where does the G4DEL payload select its first EDK2 code?

## The short answer

- **SEC entry:** the first EDK2 code after coreboot jumps into `UEFIPAYLOAD.fd`.
  It establishes the temporary execution environment, reads the bootloader
  handoff, and locates the PEI core.
- **PEI core entry:** the `PeiMain`/`PeiCore` entry found by SEC inside the
  PEI firmware volume. It creates the PEI services and dispatches PEIMs such as
  `BlSupportPei`.
- **`SecMain.c` is not the first raw instruction.** The actual entry symbol is
  the IA32 assembly in `SecEntry.nasm`; that assembly calls `SecStartup()` in
  `SecMain.c`.

```text
coreboot payload_run()
  → UEFIPAYLOAD.fd / PEIFV
  → DasharoPayloadPkg/SecCore/Ia32/SecEntry.nasm
  → SecStartup() in SecMain.c
  → FindPeiCore()
  → PEI_CORE file / PeiMain.inf / PeiCoreEntryPoint
  → PEIM dispatch: BlSupportPei, SmmStorePei, FTW, DxeIpl
```

## SEC entry: target and application

SEC is a small bridge between the bootloader and the PI PEI phase. Its target
is the earliest payload execution environment, before normal PEI services are
available. On G4DEL, coreboot has already performed the board's reset,
temporary-RAM, DRAM, and silicon work; SEC consumes the coreboot handoff and
adapts it to the EDK2 PI contract.

SEC is responsible for:

- establishing the temporary stack and early execution state;
- receiving `BootloaderParameter` from coreboot;
- configuring early serial and optional framebuffer diagnostics;
- processing constructors and creating the temporary IDT;
- filling `EFI_SEC_PEI_HAND_OFF` with the boot firmware volume and temporary
  memory ranges; and
- locating and calling the PEI core entry point.

SEC does not dispatch all PEIMs, build the full HOB list, install DXE
protocols, or choose the OS boot option. Those are later PEI, DXE, and BDS
responsibilities.

Relevant code:

- [`SecCore.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/SecCore.inf)
  defines the SEC module and its source/library inputs.
- [`Ia32/SecEntry.nasm`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/Ia32/SecEntry.nasm)
  is the early entry assembly and calls `SecStartup`.
- [`SecMain.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/SecMain.c)
  implements `SecStartup()` and the G4DEL SEC policy.
- [`FindPeiCore.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/SecCore/FindPeiCore.c)
  scans the firmware volume for the PEI core file and transfers control to it.

## PEI core entry: target and application

The PEI core is a generic EDK2 engine. Its target is the PEI execution
environment after SEC has supplied `EFI_SEC_PEI_HAND_OFF`. Its application is
to create PEI services, maintain the PPI database, allocate the HOB list, and
dispatch PEIMs according to their dependency expressions.

On G4DEL, the PEI core and PEIMs:

- consume the SEC handoff and temporary-memory support PPI;
- parse coreboot tables and CBMEM through `CbParseLib`;
- install the EDK2 memory view and create resource/allocation HOBs;
- create ACPI, graphics, SMMSTORE, performance, and system-table GUID HOBs;
- initialize the PEI-to-DXE handoff; and
- call `DxeIplPeim` to locate and enter the DXE core.

The PEI core does not mean that it retrains G4DEL DRAM a second time. FSP-M
and coreboot already initialized physical memory. PEI describes those existing
ranges to EDK2 and reserves the memory needed by PEI itself.

Relevant code:

- Generic PEI core: [`PeiMain.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Pei/PeiMain.inf)
- G4DEL handoff PEIM: [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c)
- Coreboot parser: [`CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c)
- PEI-to-DXE transition: [`DxeIpl.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/DxeIplPeim/DxeIpl.inf)

## Where the payload selects SEC as its start

There are three separate selections. They should not be collapsed into the
statement “`SecMain.c` is the EDK2 base.”

### 1. The SEC module is described by `SecCore.inf`

`SecCore.inf` identifies the SEC module, its assembly sources, and its library
classes. It has no ordinary C `ENTRY_POINT` field: the generated SEC image
starts at `_ModuleEntryPoint` in `Ia32/SecEntry.nasm`, and that assembly calls
`SecStartup()` in `SecMain.c`. The INF does not make a C file into a raw reset
vector.

### 2. The FDF puts SEC first in the PEI firmware volume

[`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
places `SecCore.inf` at the beginning of the PEI firmware volume. SEC then
scans that volume for the file with type `EFI_FV_FILETYPE_PEI_CORE` and finds
`PeiMain`; the PEI core is not selected by the C source file name.

### 3. Coreboot loads the payload and jumps to its image entry

Coreboot's payload loader places the built `UEFIPAYLOAD.fd` in memory and
transfers control to the payload entry supplied by the payload format. The
coreboot integration is configured in
[`payloads/external/Makefile.mk`](../../payloads/external/Makefile.mk) and
[`payloads/external/edk2/Makefile`](../../payloads/external/edk2/Makefile).
The payload's first EDK2 execution is therefore the SEC entry inside the
payload image, not `DxeMain`, `PeiMain`, or a standalone `SecMain.c` address.

## SEC versus PEI at a glance

| Property | SEC entry | PEI core |
| --- | --- | --- |
| First job | Convert bootloader entry into a PI handoff | Run the PEI execution framework |
| Main input | Coreboot `BootloaderParameter`, boot FV, temporary memory | `EFI_SEC_PEI_HAND_OFF` and SEC PPIs |
| Memory state | Temporary stack/heap and early IDT | PEI heap, HOB list, and installed permanent PEI memory view |
| Main output | PEI core entry call and temporary-RAM support PPI | HOB list, PPIs, firmware-volume discovery, and DXE IPL handoff |
| Typical G4DEL code | `SecEntry.nasm`, `SecMain.c`, `FindPeiCore.c` | `PeiMain`, `BlSupportPei`, `SmmStorePei`, `DxeIplPeim` |
| Does it run DXE/BDS? | No | No; it hands off through DxeIpl |

## Related pages

- [SEC core](sec_core.md)
- [PEI core](../11_pei_core/pei_core.md)
- [EDK2 packages](../13_edk2_packages/edk2_packages.md)
- [HOBs](../01_uefi_concepts/hob/hob.md)
- [Coreboot initialization](../03_coreboot_initialization/coreboot_initialization.md)
