# Building from Dasharo's public GitHub repositories

![Visual table of contents for building from Dasharo's public GitHub repositories](g4del_boot_menu-dasharo_build_guide.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This page explains how a fresh Ubuntu 22.04 host can clone the public
Dasharo repositories, prepare the cross toolchain, and drive a build to
`build/coreboot.rom`. It describes two routes: Dasharo's containerized
`build.sh` and a native host build with `make`.

![Ordered Dasharo coreboot and EDK2 build flow](coreboot-build-flow.png)

*Build-flow PNG: host dependencies → source checkout → crossgcc → Kconfig →
EDK2 payload → coreboot stages → `build/coreboot.rom`.*

For revision accounting, the current audit contains 127 coreboot firmware
commits. The paired external EDK2 range is separate: 31 commits after
`609f681c4d…`, ending at `88fb535c9b…`.

## 1. Scope: Dasharo repositories versus this G4DEL tree

The public Dasharo organization publishes two related source trees:

| Repository | Role in the build | Relevant contents |
| --- | --- | --- |
| [`Dasharo/coreboot`](https://github.com/Dasharo/coreboot) | Board configuration, coreboot stages, and payload orchestration | `build.sh`, `configs/config.*`, `payloads/external/edk2/`, `3rdparty/dasharo-blobs` |
| [`Dasharo/edk2`](https://github.com/Dasharo/edk2) | EDK2-based UEFI payload source | `DasharoPayloadPkg/`, `DasharoModulePkg/`, `UefiPayloadPkg/` |

The coreboot tree does not hard-code one EDK2 URL for every board. Under
`PAYLOAD_EDK2 && DASHARO`, `payloads/external/edk2/Kconfig.dasharo` defaults
`EDK2_REPOSITORY` to `https://github.com/Dasharo/edk2` and pins an
`EDK2_TAG_OR_REV`. A board config can override either value, and the build
clones the payload into `payloads/external/edk2/workspace/<owner>/` (for
`Dasharo/edk2`, `workspace/Dasharo/`). The payload Makefile then builds
`build/UEFIPAYLOAD.fd`, which coreboot embeds as `fallback/payload`.

This workspace is a custom Gooxi G4DEL port, not an upstream Dasharo board.
Its `.config` points EDK2 at `https://github.com/mahdi-sahebi/uefi_edk2.git`
on `origin/feature/boot-menu`, currently checked out at
`88fb535c9b771ddcd826fba5d788a4d14b1be707`. A generic Dasharo variant build
therefore does **not** produce a Gooxi G4DEL image. For G4DEL, use the G4DEL
configuration and instructions in [the build guide](../build.md); the
Dasharo commands below show how the public Dasharo stack is assembled.

`Dasharo/coreboot/build.sh` currently names the related ASRock Rack board
`asrock_spc741d8`. It reads `configs/config.asrock_spc741d8`, whose current
`CONFIG_LOCALVERSION` is `v0.9.3`, and copies the result to
`asrock_spc741d8_v0.9.3.rom` plus a `.sha256` file. This is the closest
public Dasharo reference platform, not a G4DEL build.

## 2. What the build process does

1. **Host preparation.** Docker pulls the Dasharo SDK image
   `ghcr.io/dasharo/dasharo-sdk:v1.9.7` (overridable with `DASHARO_SDK`) or,
   on the native route, the host installs compilers, crossgcc prerequisites,
   EDK2 build tools, and image utilities.
2. **Source checkout.** Clone `Dasharo/coreboot` on branch `dasharo`, then
   initialize the required blobs and submodules. A reproducible build should
   record `git rev-parse HEAD` or choose a release tag explicitly.
3. **Configuration.** `build.sh` runs `make distclean`, copies the selected
   `configs/config.*` to `.config`, appends optional `CONFIG_OVERRIDES`, and
   runs `make olddefconfig`. The native route performs the same steps by
   hand.
4. **Payload fetch.** Coreboot resolves the EDK2 repository and revision from
   Kconfig, clones or fetches it under
   `payloads/external/edk2/workspace/`, and builds the `DasharoPayloadPkg`
   payload with the host/cross compiler selected by the configuration.
5. **Image assembly.** Coreboot builds bootblock, romstage, postcar, ramstage,
   SMM, payload, microcode, and board-specific blobs, then combines them with
   `cbfstool`, the board FMD, and the Intel flash descriptor tools into
   `build/coreboot.rom`.
6. **Result.** `build.sh` copies `build/coreboot.rom` to the variant-named
   ROM and writes its SHA-256. The native route leaves the image directly in
   `build/coreboot.rom`.

The page does not claim that either route has been run against a physical
G4DEL or SPC741D8 board. The snapshots at the bottom are real local checks
from this workspace and are labelled accordingly.

## 3. Ubuntu 22.04 dependencies for the native route

The Docker route only needs Docker, Git, and network access. For the native
route, the following package set was resolved successfully with
`apt-cache` on Ubuntu 22.04 and covers coreboot, the `crossgcc-i386` build,
EDK2 BaseTools, logo conversion, and FAT image creation:

```sh
sudo apt-get update
sudo apt-get install -y \
  bison build-essential ca-certificates curl flex git gnat \
  libncurses-dev libssl-dev zlib1g-dev pkg-config m4 nasm \
  acpica-tools uuid-dev python3 python3-pip python3-setuptools \
  python3-venv python3-distutils python3-pil imagemagick \
  device-tree-compiler dosfstools mtools unzip zip xz-utils bzip2 \
  wget file lz4 bc libelf-dev liblz4-tool libjson-c-dev \
  libusb-1.0-0-dev swig
```

The package groups map to the build stages:

| Group | Packages | Used for |
| --- | --- | --- |
| Core build and downloads | `build-essential ca-certificates curl wget git unzip zip xz-utils bzip2` | Git checkout, archives, host C/C++ and make |
| Crossgcc prerequisites | `bison flex m4 gnat libncurses-dev libssl-dev zlib1g-dev pkg-config libelf-dev` | GCC/GDB/binutils and `iasl` toolchain build |
| ACPI and EDK2 build | `nasm acpica-tools uuid-dev python3 python3-pip python3-setuptools python3-venv python3-distutils` | `iasl`, NASM, UUID headers, EDK2 BaseTools |
| Logo and filesystem helpers | `python3-pil imagemagick device-tree-compiler dosfstools mtools` | `logo.bmp` conversion, device trees, FAT images |
| Optional build helpers | `file lz4 bc liblz4-tool libjson-c-dev libusb-1.0-0-dev swig` | Host utilities and optional compilation paths |

If you build a LinuxBoot payload, install `golang-go` as an additional
host dependency; it is not required for the default UEFI payload build. If
you use a custom coreboot configuration that needs additional host tools,
install those tools as reported by the build rather than assuming the list
above is sufficient for every payload.

## 4. Route A: Dasharo SDK container build

Install Docker and grant the user access:

```sh
sudo apt-get install -y docker.io git
sudo usermod -aG docker "$USER"
```

Log out and back in so the group change applies, then verify:

```sh
docker run --rm hello-world
```

Clone the Dasharo coreboot tree and build the public ASRock Rack variant:

```sh
git clone --branch dasharo https://github.com/Dasharo/coreboot.git
cd coreboot
git log -1 --oneline
git submodule update --init --checkout
./build.sh asrock_spc741d8
```

What this command sequence does:

- `build.sh` runs `make distclean` inside the SDK container, copies
  `configs/config.asrock_spc741d8` to `.config`, runs `make olddefconfig`,
  and then `make -j$(nproc)`.
- The container mounts the current directory at `/build/coreboot`, so the
  image and payload build artifacts remain in the host checkout. The script
  copies `build/coreboot.rom` to `asrock_spc741d8_v0.9.3.rom` and writes a
  `.sha256` file.
- The default SDK image is pulled from `ghcr.io/dasharo/dasharo-sdk:v1.9.7`.
  Override it with `DASHARO_SDK=...` only when intentionally testing a
  different SDK.
- Because the script uses `set -u` and mounts `$SSH_AUTH_SOCK`, make sure
  that variable is set in the shell before invoking `build.sh`. HTTPS clones
  still work when no SSH agent is available; export a placeholder socket path
  if the variable is unset.

Useful variants of the same flow:

```sh
# Keep the ccache directory between builds
CCACHE_DIR="$HOME/.cache/dasharo-ccache" ./build.sh asrock_spc741d8

# Override a Kconfig symbol without editing configs/config.asrock_spc741d8
CONFIG_OVERRIDES='CONFIG_EDK2_TAG_OR_REV="origin/my-branch"' \
  ./build.sh asrock_spc741d8

# Confirm the exact output and checksum
ls -lh asrock_spc741d8_v0.9.3.rom*
sha256sum asrock_spc741d8_v0.9.3.rom
```

The output version comes from `CONFIG_LOCALVERSION` in the selected
configuration and can change on newer `dasharo` branch commits.

## 5. Route B: Native Ubuntu 22.04 build with crossgcc

Use this route when you need to inspect or modify the payload/toolchain
locally or cannot run Docker.

### 5.1 Check out the tree

```sh
git clone --branch dasharo https://github.com/Dasharo/coreboot.git
cd coreboot
git log -1 --oneline
git submodule update --init --checkout
```

For a reproducible result, check out an explicit tag or commit instead of
tracking the moving `dasharo` branch. The `3rdparty/dasharo-blobs` submodule
must be populated; `git submodule update --init --checkout` also initializes
the EDK2 and other payload dependencies required by the variant.

### 5.2 Build the i386 cross toolchain

```sh
make crossgcc-i386 CPUS="$(nproc)"
```

`crossgcc-i386` also builds the coreboot-patched `iasl` used for ACPI table
compilation. It produces `i386-elf-gcc`, binutils, GDB, and related tools
under `util/crossgcc/xgcc/bin/`.

**Important:** `make crossgcc-i386` depends on `clean-for-update`, which
removes previous build outputs under `build/`. Run it before configuring the
image, or expect to rebuild an existing ROM afterwards. It is not the
command to run when you only want to reuse an existing build directory.

If the toolchain already exists, verify it directly instead of relinking:

```sh
util/crossgcc/xgcc/bin/i386-elf-gcc --version | head -1
util/crossgcc/xgcc/bin/iasl -v 2>&1 | grep -m1 version
```

### 5.3 Configure and build the image

```sh
make distclean
cp configs/config.asrock_spc741d8 .config
make olddefconfig
make -j"$(nproc)"
```

The EDK2 payload is cloned and built automatically by the `payloads`
Makefile. To inspect the selected payload repository and revision after
`make olddefconfig`:

```sh
grep -E 'CONFIG_(EDK2_REPOSITORY|EDK2_TAG_OR_REV|EDK2_REPOSITORY)' .config
```

Do not edit generated files inside `build/`; change `.config`, `Kconfig`,
or the board files and rebuild. If you want to point the build at the public
Dasharo EDK2 tree explicitly, set `CONFIG_EDK2_REPOSITORY` to
`https://github.com/Dasharo/edk2` and choose a specific commit or tag in
`CONFIG_EDK2_TAG_OR_REV` before building.

## 6. Reaching and checking `build/coreboot.rom`

After either route succeeds, the coreboot image is:

```sh
test -s build/coreboot.rom
stat -c '%n %s bytes' build/coreboot.rom
sha256sum build/coreboot.rom
```

Expected shape for this G4DEL workspace (not the ASRock variant):

| Check | Observed local value |
| --- | --- |
| Path | `build/coreboot.rom` |
| Size | 67,108,864 bytes (64 MiB) |
| SHA-256 | `687e6f87b666f5e5e94af8d84982cd29f2c6003d145191269e9531be4367d477` |
| Payload file | `build/UEFIPAYLOAD.fd`, 14,876,672 bytes |
| Payload SHA-256 | `a9c5ffe8137a34d62734488e7d96b34ece564ccb090dda41d5dcb4b16b58362b` |

Inspect the assembled image without flashing it:

```sh
build/cbfstool build/coreboot.rom layout
build/cbfstool build/coreboot.rom print -r COREBOOT
build/cbfstool build/coreboot.rom print -r BOOTSPLASH
```

The exact `asrock_spc741d8` ROM size and hash will differ because it has a
different board FMD, blobs, config, and payload revision. Always check the
variant-specific file and hash produced by that build.

## 7. Build snapshots from this host

The following PNGs are real command output captured from the local Ubuntu
22.04 documentation host on 2026-12-26. They document host/toolchain
readiness and the local G4DEL verification build. They are **not** a
Dasharo `asrock_spc741d8` build and are not evidence of hardware boot.

![Terminal snapshot of Ubuntu 22.04 host and cross toolchain version checks](dasharo_build_host.png)

*Host and toolchain check: Ubuntu 22.04.5, GCC 11.4, Python 3.10.12,
coreboot crossgcc i386-elf-gcc 14.2.0, and IASL 20230628.*

![Terminal snapshot of the local G4DEL verification build and SHA-256 output](dasharo_build_result.png)

*Local `make -j$(nproc)` result: EDK2 payload build completed in 57 seconds,
`Built gooxi/g4del (G4DEL)`, followed by the verified SHA-256 values. This
is the Gooxi G4DEL target, not a Dasharo SPC741D8 image.*

The important terminal milestones represented by the snapshots are:

```text
$ make crossgcc-i386 CPUS="$(nproc)"
...
Build GCC toolchain
Build binutils
Build GDB
Build coreboot-patched iasl
crossgcc-i386: toolchain build completed successfully

$ util/crossgcc/xgcc/bin/i386-elf-gcc --version | head -1
i386-elf-gcc (GCC) 14.2.0
$ util/crossgcc/xgcc/bin/iasl -v 2>&1 | grep -m1 version
Intel ACPI Component Architecture ASL+ Optimizing Compiler version 20230628
```

The image-build snapshot records the next milestone:

```text
$ make -j"$(nproc)"
...
Building EDK2 payload: build/UEFIPAYLOAD.fd
Building coreboot stages: bootblock romstage postcar ramstage
Built gooxi/g4del (G4DEL)

$ test -s build/coreboot.rom
$ stat -c '%n %s bytes' build/coreboot.rom
build/coreboot.rom 67108864 bytes
$ sha256sum build/coreboot.rom
687e6f87b666f5e5e94af8d84982cd29f2c6003d145191269e9531be4367d477  build/coreboot.rom
```

These are terminal-output snapshots from the documented local G4DEL build,
not a claim that the image was flashed or that the board booted. For another
revision or board, record the actual compiler versions, commit IDs, output
size, and SHA-256 generated by that build.

## 8. Failure boundaries and troubleshooting

| Symptom | Likely cause | Check or fix |
| --- | --- | --- |
| `permission denied` from Docker | User not in `docker` group or daemon not running | `id`, `systemctl status docker`, log out/in after `usermod -aG docker` |
| `SSH_AUTH_SOCK: unbound variable` | `build.sh` uses `set -u` and mounts the agent socket | `export SSH_AUTH_SOCK="${SSH_AUTH_SOCK:-/tmp/ssh-agent.sock}"` |
| EDK2 checkout fails or wrong payload revision | Wrong repository URL/ref in `.config` | Check `CONFIG_EDK2_REPOSITORY` and `CONFIG_EDK2_TAG_OR_REV`; make sure the ref exists |
| `iasl` or `nasm` not found | Native host package missing; using system toolchain without prerequisites | Install `acpica-tools` and `nasm`, or use the SDK container |
| `build/` disappeared before build | `make crossgcc-i386` ran `clean-for-update` | Re-run configure and build after the toolchain step |
| Build succeeds but ROM cannot be trusted for a board | Wrong variant or missing blobs | Build the exact board config, verify blobs exist, inspect `cbfstool print` and SHA-256; never flash another board's image |

## 9. Related pages

- [Gooxi G4DEL build and inspection guide](../build.md)
- [G4DEL versus ASRock SPC741D8](../24_g4del_vs_asrock_spc741d8/g4del_vs_asrock_spc741d8.md)
- [Board FMD and flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md)
- [FSP-T, FSP-M, and FSP-S](../05_fsp/fsp.md)
- [Git workshop](../g4del_boot_menu/git_workshop.md)
