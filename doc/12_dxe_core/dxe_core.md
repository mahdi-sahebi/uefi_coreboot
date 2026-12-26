# DXE: driver execution and the boot manager

![Visual table of contents for DXE: driver execution and the boot manager](g4del_boot_menu-dxe_core.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

DXE (Driver Execution Environment) is the phase where most of the UEFI
platform is constructed. The DXE core creates the handle database, protocol
interfaces, memory services, and GCD; drivers then bind PCI/console/storage
devices and the Boot Device Selection (BDS) phase chooses what to boot.

In G4DEL, the DXE core is the standard EDK2
[`MdeModulePkg/Core/Dxe/DxeMain.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Dxe/DxeMain.inf),
listed after the `APRIORI DXE` block in
[`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf).

Reference: [UEFI PI 1.8, Volume 2 — DXE](https://uefi.org/specs/PI/1.8A/V2_Platform_Initialization.html)
and [UEFI Specification — Boot Services](https://uefi.org/specs/UEFI/2.10/06_Services_Runtime.html).

## From DXE IPL to DXE core

`DxeIplPeim` passes the HOB list and the DXE services table to `DxeMain`.
The core then:

1. Initializes the memory map from the handoff/resource HOBs and constructs
   the GCD memory and I/O spaces.
2. Allocates the initial DXE memory pool and creates the handle/protocol
   database.
3. Runs the `APRIORI DXE` list. On this board the early list includes device
   path, PCD, report-status, and status-code drivers.
4. Dispatches DXE drivers in dependency order, evaluating `DXE_DEPEX`
   expressions and protocol dependencies.
5. Transfers control to BDS after driver dispatch settles.

The FDF orders the early dependencies explicitly:

```text
APRIORI DXE
  DevicePathDxe
  PcdDxe
  ReportStatusCodeRouterRuntimeDxe
  StatusCodeHandlerRuntimeDxe
  ...
```

A driver that is present but never started usually has an unsatisfied
`[Depex]`. Check `drivers`, `dh`, and the serial log rather than assuming the
package was omitted.

## G4DEL platform drivers

### `BlSupportDxe`

Source: [`BlSupportDxe.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportDxe/BlSupportDxe.c)

- Consumes the PEI HOBs (`gUefiSystemTableInfoGuid`, `gEfiGraphicsInfoHobGuid`,
  `gEfiSystemResourceTableGuid`, and the ACPI board info).
- Reserves the IOAPIC and HPET MMIO ranges in the GCD.
- Publishes SMBIOS tables and the ESRT from coreboot, and updates graphics
  resolution PCDs for the console.

### ACPI, PCI, SMMSTORE, and variable services

- [`AcpiPlatformDxe`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/AcpiPlatformDxe/AcpiPlatform.c)
  installs the coreboot-provided ACPI tables and applies board-specific
  fixups. See [ACPI](../01_uefi_concepts/acpi/acpi.md).
- `PciHostBridgeDxe`, `PciBusDxe`, `PciPlatformDxe`, and the chipset/SoC
  drivers enumerate PCI devices. On G4DEL this includes the Intel PCH, SATA,
  NVMe, xHCI, and other integrated controllers.
- `SmmStoreFvbRuntimeDxe` connects the SMMSTORE-backed variable store before
  `VariableRuntimeDxe`; `FaultTolerantWriteDxe` provides FTW recovery. The
  topology is detailed in [SMMSTORE](../01_uefi_concepts/smmstore/smmstore.md).
- `GraphicsOutputDxe` or the Intel GOP path publishes the Graphics Output
  Protocol, and `GraphicsConsoleDxe`/`ConSplitterDxe` bind keyboard and
  serial input to the console.

The order is visible in `DasharoPayloadPkg.fdf`: APRIORI first, then variable
and FTW drivers, platform support, ACPI, PCI, ISA/console, graphics, storage,
filesystem, USB, and finally the UiApp/BootManagerMenuApp/FrontPage/Shell
applications.

## BDS and the boot flow

BDS is not a separate bootloader: it is the platform boot policy run inside
the DXE environment. `UiApp` is the standard boot manager/setup browser;
Dasharo adds `PlatformBootManagerLib` to select boot options and menus.

`PlatformBootManagerLib` in
[`DasharoPayloadPkg/Library/PlatformBootManagerLib`](https://github.com/mahdi-sahebi/uefi_edk2/tree/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib)
implements:

- `PlatformBootManagerBeforeConsole()`: initializes the USB diagnostics path,
  registers console devices, and determines whether the boot menu should be
  enabled from the `BootMenuEnable` variable and the `PcdBootMenuKey` (F12).
- `PlatformBootManagerAfterConsole()`: connects consoles, runs preboot and USB
  diagnostics, registers the UEFI Shell boot option, then displays the boot
  key/countdown and launches the boot menu or selected boot option.
- `PlatformBootManagerWaitCallback()` and `PlatformBootManagerUnableToBoot()`:
  draw the countdown and fall back to the boot manager menu.

The boot menu application is `BootManagerMenuApp.inf`; the file GUID is
`mBootMenuFile` in
[`PlatformBootManager.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c).
By default, when the menu is enabled and the platform is not in fast/quiet
boot, the platform launches `BootManagerMenuApp` rather than `FrontPage`.
`FrontPage` is still built and can be launched explicitly, but it is not the
default auto-launch target.

Key bindings relevant to this flow:

| Input | Effect |
| --- | --- |
| F12 | `PcdBootMenuKey` — select the boot manager menu |
| ESC / F2 | Setup menu key defined by the platform |
| F3 | UEFI Shell from `BootManagerMenuApp` |
| F5 / F6 | Restart / shutdown from `BootManagerMenuApp` |
| F11 | No longer used as the front-page launch key |

See [Boot menu](../g4del_boot_menu/boot_menu.md), [Boot enablement](../g4del_boot_menu/boot_enablement.md), and
[UEFI Shell](../g4del_boot_menu/shell.md) for the user-facing behavior.

## Inspecting the DXE environment

From the UEFI Shell:

```text
FS0:\> drivers
FS0:\> dh -d
FS0:\> devtree
FS0:\> pci
FS0:\> dmpstore -l
FS0:\> g4diag run all
```

On the serial console, search for `[GX-BDS]`, `[GX-GOP]`, `[EDK2-DIAG]`, and
`SMMSTORE`. The `BootManagerMenuApp` and `PlatformBootManagerLib` print status
around menu launch and boot option registration. For a full inventory of
drivers in a ROM, use `UEFIExtract` and inspect the DXEFV contents as described
in [BIOS inspection](../04_bios_inspection/bios_inspection.md).

## Source links

- [`DxeMain.inf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/MdeModulePkg/Core/Dxe/DxeMain.inf)
- [`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
- [`DasharoPayloadPkg.dsc`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dsc)
- [`PlatformBootManager.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/PlatformBootManager.c)
- [`BlSupportDxe.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportDxe/BlSupportDxe.c)
- [`G4delUsbDiagnostics.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/PlatformBootManagerLib/G4delUsbDiagnostics.c)

## Related pages

- [PI firmware volume](../01_uefi_concepts/pi/firmware_volume/pi_firmware_volume.md)
- [PEI core](../11_pei_core/pei_core.md)
- [HOB](../01_uefi_concepts/hob/hob.md)
- [EDK2 packages](../13_edk2_packages/edk2_packages.md)
- [ACPI](../01_uefi_concepts/acpi/acpi.md)
- [SMMSTORE](../01_uefi_concepts/smmstore/smmstore.md)
- [Boot menu](../g4del_boot_menu/boot_menu.md)
- [UEFI Shell](../g4del_boot_menu/shell.md)
- [BIOS inspection](../04_bios_inspection/bios_inspection.md)

The complete FDF-derived list and a short description of each module is in the
[DXE module inventory](drivers/README.md). It includes APRIORI modules,
platform drivers, storage/USB drivers, security modules, Shell components, and
conditional drivers.
