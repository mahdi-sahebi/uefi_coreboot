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

- [PI firmware volume](../01_uefi_concepts/pi/firmware_volume/pi_firmware_volume.md)
- [DXE core](../12_dxe_core/dxe_core.md)
- [Development conventions](../g4del_boot_menu/development_conventions.md)
- [Boot menu](../g4del_boot_menu/boot_menu.md)
- [UEFI Shell](../g4del_boot_menu/shell.md)
- [BIOS inspection](../04_bios_inspection/bios_inspection.md)
