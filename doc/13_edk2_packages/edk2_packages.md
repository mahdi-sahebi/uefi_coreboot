# EDK2 packages and build metadata

![Visual table of contents for EDK2 packages and build metadata](g4del_boot_menu-edk2_packages.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

The EDK2 tree is not a normal application source tree: it is a collection of
packages, each described by `.dec`, `.dsc`, `.fdf`, and `.inf` files. The DSC
selects libraries/PCDs/components, the FDF lays them out into firmware volumes,
and each INF describes one module. This page is a map for finding the right
G4DEL file before reading code.

The G4DEL workspace checkout is at
`payloads/external/edk2/workspace/mahdi-sahebi` (nested Git repo, feature
branch `feature/boot-menu`, current HEAD `88fb535c9b`). The platform package is
[`DasharoPayloadPkg`](https://github.com/mahdi-sahebi/uefi_edk2/tree/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg).

Official background: [EDK2 Build Specification](https://github.com/tianocore-docs/edk2-BuildSpecification)
and [EDK2 package overview](https://github.com/tianocore/tianocore.github.io/wiki/EDK-II).

## Package and execution order

Package names describe where modules are maintained; they do not by themselves
define boot order. `DasharoPayloadPkg.fdf` places modules in the payload
firmware volumes, while PEI/DXE dependency expressions decide when each module
can run:

```text
coreboot payload jump
  -> DasharoPayloadPkg/SecCore       (SEC)
  -> MdeModulePkg/Core/Pei/PeiMain  (PEI Core)
  -> PEIMs from PEIFV                (PPI/HOB production)
  -> MdeModulePkg/Core/DxeIplPeim   (PEI -> DXE transition)
  -> MdeModulePkg/Core/Dxe/DxeMain  (DXE Core)
  -> APRIORI DXE modules
  -> DXE drivers by DXE_DEPEX        (protocols, devices, storage, UI)
  -> BdsDxe + PlatformBootManager   (BDS policy)
  -> UEFI application or OS loader
```

`MdePkg` supplies PI/UEFI types, protocols, entry-point libraries, and common
library classes. `MdeModulePkg` supplies the generic cores and most drivers.
`DasharoPayloadPkg` supplies the payload-specific SEC, PEI, DXE, diagnostics,
ACPI, GOP, SMMSTORE, and boot-policy modules. `DasharoModulePkg` adds reusable
Dasharo policy modules. Other packages contribute functionality only when the
DSC/FDF and build flags include it.

Use the phase inventories for the module-level view:

- [PEI Core and PEIM inventory](../11_pei_core/drivers/README.md)
- [DXE Core and DXE driver inventory](../12_dxe_core/drivers/README.md)
- [PI phase order and firmware-volume layout](../01_uefi_concepts/pi/platform_initialization/pi_platform_initialization.md)

## Important packages: target and application

The package name tells you **who owns the code**; the DSC/FDF and module
dependencies tell you **whether that code is in this G4DEL payload**. The
following map is the practical way to choose a package when tracing a boot
problem.

| Package | Target | Application in the G4DEL payload |
| --- | --- | --- |
| **`DasharoPayloadPkg`** | The G4DEL/Dasharo platform payload | Board-specific SEC entry, coreboot-table parsing, PEI HOB production, ACPI handoff, PCH/PCI policy, graphics, SMMSTORE, diagnostics, boot menu, and platform boot manager. This is the first package to inspect for G4DEL-specific behavior. |
| **`DasharoModulePkg`** | Reusable Dasharo policy and feature modules | Shared boot policies, VT-d/platform policy, and modules that should not be tied to one board package. It supports `DasharoPayloadPkg` rather than replacing it. |
| **`UefiPayloadPkg`** | Generic UEFI payload integration | Provides the generic payload entry, coreboot handoff helpers, HOB/graphics/BGRT support, and glue used when EDK2 is launched by a bootloader such as coreboot. It is the generic bridge; `DasharoPayloadPkg` supplies the G4DEL policy. |
| **`MdePkg`** | The base PI/UEFI type and interface layer | Defines protocols, GUIDs, PCD/library classes, CPU-independent types, `HobLib`, `BaseLib`, `DebugLib`, PCI interfaces, and standard headers consumed by almost every module. It normally does not provide a complete driver or platform image by itself. |
| **`MdeModulePkg`** | Generic EDK2 firmware cores and drivers | Supplies `PeiMain`, `DxeIpl`, `DxeMain`, variable/FTW services, ACPI table support, PCI/USB/storage, console, HII, BDS helpers, and other reusable modules. The DSC/FDF selects which of these enter the PEI/DXE firmware volumes. |
| **`UefiCpuPkg`** | x86 CPU architectural support | CPU I/O, MP, timer, interrupt, and architectural drivers used after the payload has entered the EDK2 environment. |
| **`PcAtChipsetPkg`** | PC/AT-compatible platform devices | Legacy timer, RTC, and related PC-compatible drivers where the selected platform needs them. |
| **`IntelFsp2Pkg` / `IntelFsp2WrapperPkg`** | Intel FSP API and wrapper integration | Defines the FSP-facing interfaces and wrapper modules. Coreboot performs the G4DEL FSP-T/M/S calls; these packages are not a replacement for coreboot’s FSP call path. |
| **`ShellPkg`** | UEFI Shell environment | Shell application, commands, and libraries used for firmware inspection and bring-up. |
| **`FatPkg`** | FAT filesystem access | Reads EFI applications and boot files from FAT-formatted EFI System Partitions. |
| **`NetworkPkg`** | UEFI network stack | PXE, network protocols, and network boot drivers when networking is enabled in the DSC/FDF. |
| **`SecurityPkg` / `CryptoPkg`** | Security protocols and cryptographic primitives | TPM, Secure Boot, hashing, signature verification, and crypto implementations selected by the build. |
| **`FmpDevicePkg` / `SignedCapsulePkg`** | Firmware update and capsule delivery | Firmware Management Protocol and signed capsule support when capsule-update configuration is enabled. |
| **`OvmfPkg`** | Virtual-machine platform support | QEMU/virtio helpers for virtual targets; it is not the normal G4DEL hardware package. |

### About `MdePayloadPkg`

`MdePayloadPkg` is not a package directory or package target in the G4DEL
checkout described by this guide. The names commonly confused with it are:

- **`MdePkg`** — base UEFI/PI interfaces and libraries;
- **`MdeModulePkg`** — generic PEI/DXE cores and drivers; and
- **`UefiPayloadPkg`** — generic bootloader/payload integration.

For this board, use [`DasharoPayloadPkg.dsc`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dsc)
and [`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
as the image's authoritative package/build files. If another repository or
branch contains a directory named `MdePayloadPkg`, it is a project-specific
package and must be checked through its own `.dec`, `.dsc`, `.fdf`, and `.inf`
files rather than assumed to be an EDK2 standard package.

## How a package becomes a running module

For a package component to execute, all four links must exist:

1. The module has an `.inf` file describing its source, libraries, packages,
   protocols, PPIs, and dependency expression.
2. The platform `.dsc` includes the component and resolves its libraries and
   PCD values.
3. The package `.dec` or another listed package supplies the referenced GUIDs,
   include paths, PCDs, and library classes.
4. The `.fdf` places the module in a PEI or DXE firmware volume, or includes it
   as a boot application. A module listed in the DSC but absent from the FDF
   is not present in the payload image.

This is why a source directory alone does not prove that a driver runs. Check
the module's INF, the DSC component list, the FDF firmware-volume entry, and
the PEI/DXE dependency expression together.

## Metadata file types

| File | Answers | G4DEL example |
| --- | --- | --- |
| `.dec` | What GUIDs, PCDs, includes, and library classes does this package declare? | [`DasharoPayloadPkg.dec`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dec) |
| `.dsc` | Which libraries, PCDs, build flags, and modules make up this platform? | [`DasharoPayloadPkg.dsc`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dsc) |
| `.fdf` | What goes into each firmware volume and in what order? | [`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf) |
| `.inf` | How is one module built and what does it consume/produce? | `SmmStorePei.inf`, `BootManagerMenuApp.inf` |
| `.uni` | User-visible strings/help for a module | `DasharoPayloadPkg/SmmStorePei/SmmStorePei.uni` |

For a new module, the usual mapping is: source `.c` + `.inf` in a package
directory, add a `[Components]` entry in the DSC, and add an `INF`/`FILE` entry
in the appropriate FV in the FDF. A module absent from the FDF is not in the
ROM even if it is listed in the DSC.

## Package map

### Platform and board packages

- **`DasharoPayloadPkg`** — The G4DEL-specific payload platform package:
  SEC (`SecCore`), PEI support (`BlSupportPei`, `SmmStorePei`), DXE support
  (`BlSupportDxe`, `AcpiPlatformDxe`, `SmmStoreFvb`, `PciPlatformDxe`,
  `PlatformGopPolicy`, `GraphicsOutputDxe`), applications (`FrontPage`,
  `G4delDiagCommand`, `ApuConfigurationUi`), boot policy libraries, and the
  board DSC/FDF.
- **`DasharoModulePkg`** — Dasharo feature/boot-policy modules shared across
  boards, including `DasharoBootPolicies` and VT-d policy code.
- **`UefiPayloadPkg`** — Intel's generic payload support code (HOB parsing,
  entry, graphics/BGRT helpers, etc.). The G4DEL package uses it directly and
  via shared libraries.

### Core EDK2 packages

- **`MdePkg`** — Base types, PI/UEFI headers, `BaseLib`, `HobLib`, `DebugLib`,
  `PciLib`, and the base protocol/GUID definitions.
- **`MdeModulePkg`** — Generic drivers and cores: `PeiMain`, `DxeMain`,
  `DxeIpl`, variable services, FTW, ACPI table support, console, HII, UI,
  `BootManagerMenuApp`, disk/partition, PCI, USB, network, and more.
- **`UefiCpuPkg`** — CPU architectural code and drivers (`CpuIo2Dxe`, timer
  and MP helpers) used by x86 platforms.
- **`PcAtChipsetPkg`** — PC/AT-compatible timer and RTC drivers used in the
  DXE phase.
- **`OvmfPkg`** — Used for selected QEMU/virtio and platform helper modules
  when the QEMU build path is enabled.
- **`FatPkg`** — FAT filesystem driver for block devices.
- **`ShellPkg`** — UEFI Shell application, commands, and libraries.
- **`NetworkPkg`** — Network stack and boot drivers enabled by the networking
  options.
- **`SecurityPkg`** — TPM, Secure Boot, hash/crypto, and related security
  drivers.
- **`CryptoPkg`** — Cryptographic library implementations.
- **`FmpDevicePkg`**, **`SignedCapsulePkg`** — Firmware Management Protocol
  and signed capsule support when capsule update is enabled.
- **`EmbeddedPkg`**, **`SourceLevelDebugPkg`** — Embedded helpers and debug
  agent support used by the payload.

### Extra directories in this workspace

- **`FSDrivers`** — Prebuilt filesystem drivers (`exfat`, `ext2`, `ntfs`,
  `ext4`) included as binary modules by the FDF.
- **`CrScreenshotDxe`** — Optional screenshot driver used for capture.
- **`IntelFsp2Pkg` / `IntelFsp2WrapperPkg`** — FSP interfaces used by
  bootloader/platform integration.
- **`edk2-platforms`** (sibling repository under `workspace/`) — Optional
  Intel platform packages, added to `PACKAGES_PATH` only when
  `CONFIG_EDK2_USE_EDK2_PLATFORMS` is enabled.

## How a build finds a package

`payloads/external/edk2/Makefile` sets `WORKSPACE` and `PACKAGES_PATH`, then
invokes EDK2's `build` tool with the platform DSC and FDF:

```sh
export WORKSPACE=/home/uefi/workspace/uefi_coreboot/payloads/external/edk2/workspace
export PACKAGES_PATH="$WORKSPACE/mahdi-sahebi"
# Normal coreboot build invokes this for you:
make -C payloads/external/edk2 DasharoPayloadPkg \
  CONFIG_EDK2_REPOSITORY=... CONFIG_BOARD_GOOXI_G4DEL=y
```

The build output tree is under `payloads/external/edk2/workspace/Build/`.
Coreboot copies the resulting `UEFIPAYLOAD.fd` into the image (the local
artifact is `build/UEFIPAYLOAD.fd`). Build flags are passed from coreboot
Kconfig by `payloads/external/Makefile.mk`, including `BOOTLOADER=COREBOOT`,
`BUILD_ARCH=X64`, serial base, boot timeout, SMMSTORE, and graphics choices.

Common build errors:

- **"Could not find package"**: the package directory is not under
  `PACKAGES_PATH`, or the DSC/FDF path is wrong.
- **Missing GUID/PCD**: the `.dec` is not listed in the module INF `[Packages]`
  or DSC `[Packages]`.
- **Module not in image**: present in `[Components]` but missing from the FDF
  FV.
- **Driver present but not started**: check `[Depex]` and the matching
  protocol/PPI provider.

## Source links

- [EDK2 Build Specification](https://github.com/tianocore-docs/edk2-BuildSpecification)
- [`DasharoPayloadPkg.dec`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dec)
- [`DasharoPayloadPkg.dsc`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.dsc)
- [`DasharoPayloadPkg.fdf`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/DasharoPayloadPkg.fdf)
- [`payloads/external/edk2/Makefile`](../../payloads/external/edk2/Makefile)
- [`payloads/external/Makefile.mk`](../../payloads/external/Makefile.mk)

## Related pages

- [SEC versus PEI entry path](../10_sec_core/sec_pei_entry.md)
- [PI firmware volume](../01_uefi_concepts/pi/firmware_volume/pi_firmware_volume.md)
- [DXE core](../12_dxe_core/dxe_core.md)
- [Development conventions](../g4del_boot_menu/development_conventions.md)
- [Boot menu](../g4del_boot_menu/boot_menu.md)
- [UEFI Shell](../g4del_boot_menu/shell.md)
- [BIOS inspection](../04_bios_inspection/bios_inspection.md)
