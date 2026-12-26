# PEI module inventory

This is the PEI-side inventory for the pinned G4DEL payload. It follows the
`PEIFV` entries in [`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf),
not merely every PEIM that exists somewhere in the EDK2 tree. A module is part
of the image only when it is selected by the DSC/FDF and its conditional build
flags are enabled.

## Execution order

`SecCore` runs first and locates the PEI Core. `PeiMain` initializes PEI and
dispatches PEIMs according to PEI dependency expressions. The practical G4DEL
sequence is:

1. `DasharoPayloadPkg/SecCore/SecCore.inf` — SEC entry; creates the temporary
   stack/hand-off structure and transfers control to PEI Core.
2. `MdeModulePkg/Core/Pei/PeiMain.inf` — PEI Core; creates PEI services,
   discovers FVs, and dispatches PEIMs.
3. `MdeModulePkg/Universal/PCD/Pei/Pcd.inf` — publishes PEI PCD services.
4. `DasharoPayloadPkg/SmmStorePei/SmmStorePei.inf` — reads coreboot SMMSTORE
   data and produces variable-flash geometry.
5. `MdeModulePkg/Universal/FaultTolerantWritePei/FaultTolerantWritePei.inf` —
   consumes the SMMSTORE geometry and creates FTW state.
6. `DasharoPayloadPkg/BlSupportPei/BlSupportPei.inf` — parses coreboot tables,
   installs PEI memory, and produces the HOBs consumed later by DXE.
7. `ReportStatusCodeRouterPei` and `StatusCodeHandlerPei` — route PEI status
   messages when enabled.
8. `MdeModulePkg/Core/DxeIplPeim/DxeIpl.inf` — locates DXE Core, prepares the
   final HOB list, and hands off to DXE.
9. `FirmwarePerformancePei.inf` — publishes PEI performance data when
   performance measurement is enabled.

The order is a dependency/order guide, not a promise that every module starts
at the exact textual position: PEI DEPEX expressions can defer a PEIM until
its PPIs are available.

## PEIMs and short responsibilities

| Module | Package/source | Responsibility |
| --- | --- | --- |
| `SecCore` | `DasharoPayloadPkg/SecCore` | First EDK2 payload code; establishes the SEC hand-off and finds PEI Core. |
| `PeiMain` | `MdeModulePkg/Core/Pei` | PEI dispatcher and PEI services implementation. |
| `Pcd` | `MdeModulePkg/Universal/PCD/Pei` | Makes platform configuration data available through PEI PCD services. |
| `SmmStorePei` | `DasharoPayloadPkg/SmmStorePei` | Converts the coreboot SMMSTORE record into variable-store geometry and a HOB/PPI. |
| `FaultTolerantWritePei` | `MdeModulePkg/Universal/FaultTolerantWritePei` | Recovers FTW metadata and publishes the FTW completion information. |
| `BlSupportPei` | `DasharoPayloadPkg/BlSupportPei` | Converts coreboot tables/CBMEM information into memory, graphics, ACPI, SMMSTORE, and system HOBs. |
| `ReportStatusCodeRouterPei` | `MdeModulePkg/Universal/ReportStatusCodeRouter/Pei` | Routes PEI status-code reports to registered handlers. |
| `StatusCodeHandlerPei` | `MdeModulePkg/Universal/StatusCodeHandler/Pei` | Handles or emits PEI status-code messages. |
| `DxeIpl` | `MdeModulePkg/Core/DxeIplPeim` | Performs the PEI-to-DXE transition and invokes DXE Core. |
| `FirmwarePerformancePei` | `MdeModulePkg/Universal/Acpi/FirmwarePerformanceDataTablePei` | Records PEI performance measurements; conditional. |
| `Tcg2ConfigPei` | `DasharoPayloadPkg/Tcg/Tcg2Config` | TPM configuration PEIM; conditional on `TPM_ENABLE`. |
| `TcgPei` / `Tcg2Pei` | `SecurityPkg/Tcg` | Initializes TPM measurement support; conditional on `TPM_ENABLE`. |
| `OpalPasswordPei` | `SecurityPkg/Tcg/Opal/OpalPassword` | Handles OPAL drive-password PEI setup; conditional on TPM and OPAL-password options. |
| `HddPasswordPei` | `SecurityPkg/HddPassword` | Handles SATA HDD-password PEI setup; conditional on `SATA_PASSWORD_ENABLE`. |

The final five security/measurement entries are not necessarily in the default
G4DEL build. Check the active DSC/FDF defines before describing them as
runtime-executed drivers.

## Handoff to DXE

`DxeIpl` is the last PEIM in the normal path. It loads `DXE_CORE`, passes the
PEI HOB list and DXE hand-off data, and transfers control to `DxeMain`. After
that jump, the DXE dispatcher—not the PEI dispatcher—controls module startup.

Related pages: [PEI Core](../pei_core.md), [HOB](../../01_uefi_concepts/hob/hob.md),
[DXE driver inventory](../../12_dxe_core/drivers/README.md), and
[PI platform order](../../01_uefi_concepts/pi/platform_initialization/pi_platform_initialization.md).
