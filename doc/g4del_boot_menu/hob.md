# HOBs: data passed from PEI to DXE

A Hand-Off Block (HOB) is a read-only data record in a linked list that carries
facts from an earlier phase to a later one. SEC/PEI allocate HOBs in PEI
memory; the list is passed through `DxeIpl` to the DXE core, and remains
available during DXE and later boot phases. HOBs are not UEFI variables and are
not persisted across resets.

Specification: [UEFI PI 1.8, Volume 2 — HOBs](https://uefi.org/specs/PI/1.8A/V2_Platform_Initialization.html).
Header and helper library:
[`PiHob.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Pi/PiHob.h)
and [`HobLib`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Library/DxeHobLib/HobLib.c).

## Basic HOB anatomy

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
| `EFI_HOB_TYPE_HANDOFF` | `PeiMain`/`DxeIpl` | PEI-to-DXE boot mode, memory top, CPU info |
| `EFI_HOB_TYPE_MEMORY_ALLOCATION` | `BlSupportPei`, DXE core | Reserved/allocated memory ranges (e.g. the payload FD) |
| `EFI_HOB_TYPE_RESOURCE_DESCRIPTOR` | `BlSupportPei` | Conventional RAM, reserved memory, MMIO ranges |
| `EFI_HOB_TYPE_FV` / `FV2` / `FV3` | `BlSupportPei` `PeiReportRemainedFvs()` | Firmware volumes discovered in the payload FD |
| `EFI_HOB_TYPE_CPU` | `BlSupportPei` | Physical address bits and `SizeOfMemorySpace` |
| `EFI_HOB_TYPE_GUID_EXTENSION` | many modules | Typed data identified by a GUID (G4DEL platform HOBs) |
| `EFI_HOB_TYPE_UEFI_CAPSULE` | capsule processing | In-memory capsule image for update boot |

## G4DEL platform GUID HOBs

`BlSupportPei` parses the coreboot table and creates the platform records.
Consult the actual structures in
[`DasharoPayloadPkg/Include/Guid`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Include/Guid):

| GUID HOB | Structure / source | What it carries |
| --- | --- | --- |
| `gUefiSystemTableInfoGuid` | `SYSTEM_TABLE_INFO` | Coreboot's ACPI and SMBIOS table base/size |
| `gUefiAcpiBoardInfoGuid` | [`AcpiBoardInfoGuid.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Include/Guid/AcpiBoardInfoGuid.h) | PM event/GPE/control bases, PM timer, reset register/value, PCIe ECAM base/size |
| `gEfiGraphicsInfoHobGuid` | `EFI_PEI_GRAPHICS_INFO_HOB` | Framebuffer base/size, resolution, stride, pixel format from coreboot |
| `gEfiGraphicsDeviceInfoHobGuid` | `EFI_PEI_GRAPHICS_DEVICE_INFO_HOB` | PCI graphics vendor/device and BAR index |
| `gEfiSmmStoreInfoHobGuid` | [`SmmStoreInfoGuid.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Include/Guid/SmmStoreInfoGuid.h) | SMMSTORE MMIO base, block size/count, communication buffer, APM command |
| `gVariableFlashInfoHobGuid` | `VARIABLE_FLASH_INFO` | NVRAM variable, FTW working, and FTW spare ranges |
| `gEdkiiFaultTolerantWriteGuid` | FTW last-write record | Evidence that FTW recovery completed |
| `gEfiTcgPhysicalPresenceInfoHobGuid` | [`TcgPhysicalPresenceGuid.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Include/Guid/TcgPhysicalPresenceGuid.h) | TPM physical-presence PPI address/version and TPM version |
| `gEfiFirmwarePerformanceGuid` | `FIRMWARE_SEC_PERFORMANCE` | SEC performance timestamps from coreboot |
| `gEfiMemoryTypeInformationGuid` | memory type array | Default object counts for DXE memory-type binning |

The source of these values is the coreboot table records defined in
[`Coreboot.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Include/Coreboot.h):
`CB_TAG_MEMORY`, `CB_TAG_SERIAL`, `CB_TAG_FRAMEBUFFER`, `CB_TAG_TIMESTAMPS`,
`CB_TAG_SMMSTOREV2`, and related records. `CbParseLib` validates the coreboot
table checksum and locates records; `BlSupportPei` turns them into HOBs.

## Memory HOBs and the resource map

`BlSupportPei` first records the low-memory layout explicitly:

- `0x00000000..0x00000FFF` — reserved (coreboot table page)
- `0x00001000..0x0009FFFF` — usable system memory below 1 MiB
- `0x000A0000..0x000FFFFF` — reserved VGA/legacy region

Then `ParseMemoryInfo()` walks the coreboot memory map and creates additional
resource and allocation HOBs. `PeiServicesInstallPeiMemory()` establishes the
64 MiB `PEI_MEM_SIZE` region at the top of usable low memory (aligned down to
64 KiB), and the payload FD itself is marked `EfiBootServicesData`.

When debugging memory problems, compare the PI resource HOBs with the
coreboot memory table and the OS's final `E820`/EFI memory map. A mismatch may
come from a missing table update or from a later DXE allocation rather than
from PEI itself.

## How to observe HOBs

The UEFI Shell dynamic command `g4diag` exposes the G4DEL diagnostic library:

```text
FS0:\> g4diag run hob
FS0:\> g4diag run memory
FS0:\> g4diag run acpi
FS0:\> g4diag run all
```

The command is implemented in
[`G4delDiagCommand.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/G4delDiagCommand/G4delDiagCommand.c)
and its checks in
[`G4delDiagnosticChecks.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Library/G4delDiagnosticChecks/G4delDiagnosticChecks.c).
For a static view of the code path, search the EDK2 build log for
`BuildGuidHob` / `BuildGuidDataHob` and cross-reference with the destination
library. A serial log showing `BlSupportPei complete acpi_hob=... smmstore_hob=...`
confirms those two HOBs were created; it does not by itself prove the
consuming DXE drivers accepted them.

## Source links

- [PI 1.8 Volume 2](https://uefi.org/specs/PI/1.8A/V2_Platform_Initialization.html)
- [`PiHob.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/MdePkg/Include/Pi/PiHob.h)
- [`BlSupportPei.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c)
- [`CbParseLib.c`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c)
- [`Coreboot.h`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/Include/Coreboot.h)
- [`DasharoPayloadPkg.dec`](../../payloads/external/edk2/workspace/mahdi-sahebi/DasharoPayloadPkg/DasharoPayloadPkg.dec)

## Related pages

- [PI firmware volume](pi_firmware_volume.md)
- [PEI core](pei_core.md)
- [DXE core](dxe_core.md)
- [ACPI](acpi.md)
- [SMMSTORE](smmstore.md)
- [BIOS inspection](bios_inspection.md)
