# DXE module inventory

This inventory follows the DXE entries in the pinned
[`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf).
The DXE Core starts first; it then dispatches the `APRIORI DXE` list and all
other DXE modules when their `DXE_DEPEX` expressions are satisfied. Textual FDF
order is useful for understanding the image, but DEPEX/protocol availability
determines the actual start order.

## Execution order

1. `DxeIpl` (the final PEIM) loads `DxeMain` and passes the HOB list.
2. `MdeModulePkg/Core/Dxe/DxeMain.inf` initializes the DXE memory/GCD maps,
   handle database, protocol services, event services, and dispatcher.
3. `APRIORI DXE` runs the early `DevicePathDxe`, `Pcd`, and status-code modules.
4. Architectural/runtime modules start: security stub, CPU, driver health,
   BDS, timer, runtime, reset, variable, and fault-tolerant-write services.
5. Platform modules install coreboot-derived SMBIOS/ACPI/GOP information and
   board policy.
6. PCI, ISA, console, graphics, disk, filesystem, SD/eMMC, USB, security,
   network, and Shell modules are dispatched as their dependencies become
   available.
7. BDS invokes the platform boot manager and starts the selected UEFI
   application, Shell, or OS loader.

## APRIORI DXE and core services

| Module | Package/source | Short responsibility |
| --- | --- | --- |
| `DxeMain` | `MdeModulePkg/Core/Dxe` | DXE Core: memory/GCD, handles, protocols, events, and dispatcher. |
| `DevicePathDxe` | `MdeModulePkg/Universal/DevicePathDxe` | Installs device-path protocol support. |
| `Pcd` | `MdeModulePkg/Universal/PCD/Dxe` | Provides DXE PCD services. |
| `ReportStatusCodeRouterRuntimeDxe` | `MdeModulePkg/Universal/ReportStatusCodeRouter/RuntimeDxe` | Routes runtime status-code reports. |
| `StatusCodeHandlerRuntimeDxe` | `MdeModulePkg/Universal/StatusCodeHandler/RuntimeDxe` | Handles status-code output. |
| `SecurityStubDxe` | `MdeModulePkg/Universal/SecurityStubDxe` | Supplies the default security architectural protocols. |
| `CpuDxe` | `UefiCpuPkg/CpuDxe` | Installs CPU architectural services. |
| `DriverHealthManagerDxe` | `MdeModulePkg/Universal/DriverHealthManagerDxe` | Exposes driver-health diagnostics and repair interfaces. |
| `BdsDxe` | `MdeModulePkg/Universal/BdsDxe` | Runs Boot Device Selection and starts boot options. |
| `UiApp` | `MdeModulePkg/Application/UiApp` | Standard setup/front-page application; application, not a driver. |
| `BootManagerMenuApp` | `MdeModulePkg/Application/BootManagerMenuApp` | Displays the boot-device menu; application, not a driver. |
| `FrontPage` | `DasharoPayloadPkg/FrontPage` | Dasharo front-page application. |

## Time, reset, runtime, and variable services

| Module | Short responsibility |
| --- | --- |
| `LocalApicTimerDxe` | QEMU-only local APIC timer support. |
| `VirtioPciDeviceDxe`, `Virtio10Dxe`, `VirtioBlkDxe`, `VirtioScsiDxe` | QEMU-only VirtIO PCI, transport, block, and SCSI support. |
| `HpetTimerDxe` | PC/AT HPET timer support; used for the non-QEMU path. |
| `Metronome` | Provides a simple periodic timer. |
| `WatchdogTimerDxe` | Installs the watchdog timer protocol. |
| `RuntimeDxe` | Installs core UEFI runtime services. |
| `CapsuleRuntimeDxe` | Capsule runtime support; present when capsule support is enabled. |
| `MonotonicCounterRuntimeDxe` | Supplies the UEFI monotonic counter service. |
| `ResetSystemRuntimeDxe` | Implements reset, shutdown, and related reset-system services. |
| `PcatRealTimeClockRuntimeDxe` | PC/AT RTC runtime access. |
| `SmmStoreFvbRuntimeDxe` | Maps coreboot SMMSTORE into the firmware-volume variable-store interface. |
| `FaultTolerantWriteDxe` | Performs fault-tolerant variable-store writes and recovery. |
| `VariableRuntimeDxe` | Provides UEFI variable services using the SMMSTORE-backed FVB. |
| `CpuIo2Dxe` | Publishes CPU I/O and memory access protocols. |
| `NullMemoryTestDxe` | Supplies a no-op memory-test implementation. |

## HII, platform, SMBIOS, ACPI, and graphics

| Module | Short responsibility |
| --- | --- |
| `HiiDatabaseDxe` | Stores HII packages and provides the HII database protocol. |
| `SetupBrowserDxe` | Renders HII setup forms. |
| `DisplayEngineDxe` | Provides the HII display/input engine used by setup. |
| `BlSupportDxe` | Consumes coreboot HOBs, reserves platform MMIO, and publishes SMBIOS/ESRT data. |
| `SmbiosDxe` | Installs SMBIOS tables and the SMBIOS protocol. |
| `LogoDxe` | Installs the UEFI logo protocol and logo image support. |
| `SmbiosMeasurementDxe` | Measures SMBIOS data when measurement is enabled. |
| `AcpiTableDxe` | Installs ACPI tables through the ACPI table protocol. |
| `AcpiPlatformDxe` | Applies G4DEL ACPI/platform fixups and installs coreboot ACPI data. |
| `BootGraphicsResourceTableDxe` | Creates the BGRT entry for the boot splash. |
| `GraphicsOutputDxe` | Publishes GOP using the payload/coreboot framebuffer path. |
| `PlatformGopPolicy` | Selects GOP policy when the Intel GOP path is enabled. |
| `IntelGopDriver.efi` | Optional binary Intel GOP driver selected by `USE_PLATFORM_GOP`. |
| `PciPlatformDxe` | Supplies platform-specific PCI resource and option-ROM policy. |

## PCI, ISA, and console

| Module | Short responsibility |
| --- | --- |
| `PciBusDxe` | Enumerates PCI devices and installs PCI I/O protocols. |
| `PciHostBridgeDxe` | Exposes the PCI host bridge and root-complex resources. |
| `PciSioSerialDxe` / `SerialDxe` | Provides serial I/O; the selected implementation depends on Super I/O configuration. |
| `SioBusDxe` | Enumerates PC/AT Super I/O devices. |
| `Ps2KeyboardDxe` / `Ps2MouseDxe` | Optional PS/2 keyboard and mouse support. |
| `ConPlatformDxe` | Connects console devices to the platform console policy. |
| `ConSplitterDxe` | Combines multiple text input/output devices. |
| `GraphicsConsoleDxe` | Provides text output through GOP. |
| `TerminalDxe` | Implements terminal serial console protocols. |

## Disk, filesystem, SD/eMMC, and USB

| Module | Short responsibility |
| --- | --- |
| `DiskIoDxe` | Block-level disk I/O protocol. |
| `PartitionDxe` | Discovers GPT/MBR partitions and creates handles. |
| `EnglishDxe` | English Unicode collation for filesystem operations. |
| `SataControllerDxe` | SATA controller driver. |
| `AtaBusDxe` | ATA bus enumeration. |
| `AtaAtapiPassThru` | ATA/ATAPI pass-through protocol. |
| `NvmExpressDxe` | NVMe controller and namespace support. |
| `ScsiBusDxe` / `ScsiDiskDxe` | SCSI bus and disk support. |
| `Fat` | FAT filesystem driver. |
| `exfat.inf`, `ext2.inf`, `ntfs.inf`, `ext4.inf` | Optional prebuilt filesystem drivers from `FSDrivers`. |
| `SdMmcPciHcDxe` | SD/MMC PCI host-controller driver. |
| `EmmcDxe` / `SdDxe` | eMMC and SD media drivers. |
| `UhciDxe`, `EhciDxe`, `XhciDxe` | USB 1.x, USB 2.0, and USB 3.x host-controller drivers. |
| `UsbBusDxe` | Enumerates USB devices and creates child handles. |
| `UsbKbDxe` / `UsbMouseDxe` | USB keyboard and mouse input. |
| `UsbMassStorageDxe` | USB mass-storage block devices. |
| `UsbMouseAbsolutePointerDxe` | Absolute USB pointer support. |
| `FtdiUsbSerialDxe` | Optional FTDI USB serial driver. |

## Security, network, and Shell modules

| Module | Short responsibility |
| --- | --- |
| `Hash2DxeCrypto` | Hash2 protocol backed by the crypto package. |
| `Pkcs7VerifyDxe` | PKCS#7 signature verification. |
| `SecureBootConfigDxe`, `SecureBootDefaultKeysDxe` | Optional Secure Boot configuration and default-key installation. |
| `RandomNumberGeneratorDxe` | RNG protocol. |
| `TcgDxe`, `Tcg2Dxe`, `TcgConfigDxe`, `Tcg2ConfigDxe` | Optional TPM 1.2/2.0 measurement and configuration. |
| `OpalPasswordDxe` / `HddPasswordDxe` | Optional OPAL/SATA password support. |
| `UserAuthenticationDxe` | Optional setup-password authentication. |
| `IntelVTdDxe` | Optional Intel VT-d initialization. |
| `NetworkPkg/Network.fdf.inc` modules | Network stack and PXE/HTTP/iSCSI modules when networking is enabled. |
| `DasharoBootPolicies` | Dasharo boot-policy module. |
| `DasharoBootPoliciesVTd` | Optional VT-d-specific boot policy. |
| `G4delDiagCommand` | G4DEL Shell diagnostic command. |
| `TftpDynamicCommand` / `DpDynamicCommand` | Shell TFTP and device-path commands. |
| `Shell` | UEFI Shell application and command environment. |
| `CrScreenshotDxe` | Optional screenshot driver with a graphics/console DEPEX. |
| `EsrtDxe` | Optional firmware-management ESRT support for capsule builds. |

Conditional modules are listed here so the inventory is complete, but they are
not all active in the default G4DEL configuration. Confirm the effective
defines in `DasharoPayloadPkg.dsc` and the FDF conditionals before interpreting
a ROM’s driver list.

Related pages: [DXE Core](../dxe_core.md), [PEI inventory](../../11_pei_core/drivers/README.md),
[EDK2 packages](../../13_edk2_packages/edk2_packages.md), and
[PI execution order](../../01_uefi_concepts/pi/platform_initialization/pi_platform_initialization.md).
