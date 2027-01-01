# Dasharo project: coreboot and EDK2

Dasharo is a firmware project built from two cooperating repositories:

- [`Dasharo/coreboot`](https://github.com/Dasharo/coreboot) owns the board
  target, reset/bootblock/romstage/ramstage code, chipset initialization,
  flash layout, Kconfig, payload selection, and final ROM assembly. Its public
  development branch is commonly named `dasharo`.
- [`Dasharo/edk2`](https://github.com/Dasharo/edk2) owns the UEFI payload,
  including `DasharoPayloadPkg`, UEFI drivers, setup applications, Shell, and
  BDS policy. Coreboot builds this payload and embeds it in CBFS; EDK2 does not
  perform coreboot's early hardware initialization.

## How the repositories are connected

Coreboot's EDK2 payload configuration in
[`payloads/external/edk2/Kconfig.dasharo`](../../payloads/external/edk2/Kconfig.dasharo)
sets the EDK2 repository and a pinned `EDK2_TAG_OR_REV`. Therefore, “the
Dasharo branch” is not necessarily the same branch in both repositories:
coreboot may track `dasharo`, while the payload is selected by an explicit EDK2
branch, tag, or commit.

Always record both revisions for a reproducible build:

```sh
git rev-parse HEAD
git -C payloads/external/edk2/workspace/Dasharo rev-parse HEAD
```

The ownership boundary is:

```text
Dasharo/coreboot -> CPU/chipset initialization -> CBMEM/coreboot table
                 -> payload jump
Dasharo/edk2     -> UEFI services -> BDS -> OS loader
```

## Clone the Dasharo sources

To inspect the public Dasharo coreboot tree and its dependencies:

```sh
git clone --branch dasharo https://github.com/Dasharo/coreboot.git
cd coreboot
git submodule update --init --checkout
```

Coreboot can fetch the EDK2 repository automatically during the payload build.
To inspect the payload separately as well:

```sh
git clone https://github.com/Dasharo/edk2.git
cd edk2
git checkout 1c50dad8d6b208bc549cfd8d5e1009b1d0e5f626
```

The commit above is the default `EDK2_TAG_OR_REV` in the current Dasharo
Kconfig; use the revision selected by the coreboot configuration when building
another release. The coreboot payload integration is implemented in
[`payloads/external/edk2`](../../payloads/external/edk2), and the EDK2 source is
normally checked out below `payloads/external/edk2/workspace/`.

## Build a Dasharo coreboot + EDK2 image

For the public reference platform, the containerized build is:

```sh
cd coreboot
./build.sh asrock_spc741d8
```

The script selects `configs/config.asrock_spc741d8`, resolves the EDK2
repository/revision, builds the cross toolchain and payload, then produces
`build/coreboot.rom`. The complete Ubuntu 22.04 dependency list, native
crossgcc route, container route, and build snapshots are in the
[Dasharo build guide](../02_dasharo_project/dasharo_build_guide.md).

## Build this repository's G4DEL port

This repository is a custom Gooxi G4DEL port. Use the G4DEL configuration and
the EDK2 repository/revision recorded in
[`configs/config.gooxi_g4del`](../../configs/config.gooxi_g4del):

```sh
make defconfig KBUILD_DEFCONFIG=configs/config.gooxi_g4del
make crossgcc-i386 CPUS="$(nproc)"
make -j"$(nproc)"
```

This workspace currently points the payload at the custom EDK2
`origin/feature/boot-menu` revision, so a generic `Dasharo/coreboot` checkout
does not by itself produce the G4DEL image. Coreboot prepares hardware and the
coreboot table/CBMEM handoff; EDK2 starts after the payload jump and provides
UEFI services, BDS, and the OS-loader path.
