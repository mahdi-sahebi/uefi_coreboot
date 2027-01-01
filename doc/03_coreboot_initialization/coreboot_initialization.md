# Coreboot initialization: CPU, RAM, and payload

![Visual table of contents for Coreboot initialization: CPU, RAM, and payload](g4del_boot_menu-coreboot_initialization.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

Coreboot starts the CPU, sets up memory, prepares the hardware, and then
starts the EDK2 UEFI payload. This page uses short, simple bullets. The
details and exact code links are in [FSP](../05_fsp/fsp.md), [CBMEM](../01_uefi_concepts/cbmem.md), and
[Boot enablement](../g4del_boot_menu/boot_enablement.md).

![Coreboot flow stages from reset to the EDK2 payload](g4del_coreboot_flow.png)

*PNG flow of the G4DEL coreboot stages. It comes from source inspection, not a board capture.*

## The short story

1. The CPU starts at the x86 reset vector.
2. The coreboot bootblock runs and makes a small temporary RAM.
3. The romstage starts real RAM with FSP-M.
4. The postcar stage removes the temporary RAM setup.
5. The ramstage sets up devices, tables, and the payload.
6. Coreboot loads the EDK2 payload and jumps to it.

## 1. CPU reset vector

- On x86, the CPU starts at the reset vector near the top of 4 GiB.
- Coreboot puts a small jump there. It points to `_start16bit` in
  [`reset16.S`](../../src/cpu/x86/reset16.S).
- The CPU starts in 16-bit real mode. Coreboot turns off interrupts, loads a
  basic GDT, and switches to 32-bit protected mode in
  [`entry16.S`](../../src/cpu/x86/entry16.S).
- It then jumps to the bootblock C entry path. The reset path is
  [reset16.S](../../src/cpu/x86/reset16.S) and
  [entry16.S](../../src/cpu/x86/entry16.S).

## 2. Bootblock: early setup and temporary RAM

- The bootblock is the first coreboot stage. It is very small.
- It sets up the PCH LPC/eSPI decode and the ASPEED SuperIO serial port
  (`0x2f8`) in
  [`bootblock.c`](../../src/mainboard/gooxi/g4del/bootblock.c).
- On this board, FSP-T runs in the bootblock and uses CPU cache as temporary
  RAM. This "cache-as-RAM" gives C code a small stack and heap before DDR
  works.
- The SoC code also prepares fast SPI, LPC, P2SB, and TCO in
  [`src/soc/intel/xeon_sp/bootblock.c`](../../src/soc/intel/xeon_sp/bootblock.c).
- The common bootblock flow is in
  [`src/lib/bootblock.c`](../../src/lib/bootblock.c). It calls:
  - `bootblock_soc_early_init()`
  - `bootblock_mainboard_early_init()`
  - `bootblock_soc_init()`
  - `bootblock_mainboard_init()`
  - `run_romstage()`
- Temporary RAM uses the CPU cache area `0xfe800000` and size `0x1fff00` on
  this SoC. See [FSP-T](../05_fsp/fsp.md#fsp-t-temporary-ram-in-the-bootblock).

## 3. Romstage: real RAM with FSP-M

- The romstage runs next. It runs from temporary RAM.
- Coreboot calls `fsp_memory_init()` to start FSP-M.
- FSP-M trains DDR memory and returns memory information. Coreboot does not
  write its own DDR training code.
- The G4DEL board callback sets the FSP-M serial UART and provisional IIO
  routing in
  [`src/mainboard/gooxi/g4del/romstage.c`](../../src/mainboard/gooxi/g4del/romstage.c).
- When FSP-M is done, real DRAM is available. Coreboot saves memory-map and
  handoff data for the next stages.
- Main sources:
  [romstage.c](../../src/soc/intel/xeon_sp/spr/romstage.c),
  [memory_init.c](../../src/drivers/intel/fsp2_0/memory_init.c), and
  [FSP-M](../05_fsp/fsp.md#fsp-m-memory-training-and-board-upds).

## 4. Postcar: move to ramstage

- The postcar stage is a small bridge between romstage and ramstage.
- It turns off cache-as-RAM and moves the stack to real memory.
- Then it starts the ramstage from DRAM.
- The postcar loader is in
  [`src/arch/x86/postcar_loader.c`](../../src/arch/x86/postcar_loader.c).

## 5. Ramstage: platform setup and tables

- The ramstage runs in real RAM.
- It runs FSP-S for late silicon setup. See
  [FSP-S](../05_fsp/fsp.md#fsp-s-silicon-init-and-later-phases).
- It sets up PCI devices, CPU/AP startup, USB, storage, and other hardware.
- It creates ACPI tables, SMBIOS tables, CBMEM records, and the coreboot
  table. See [ACPI](../01_uefi_concepts/acpi/acpi.md), [CBMEM](../01_uefi_concepts/cbmem.md), and [HOB](../01_uefi_concepts/hob/hob.md).
- It also writes the boot splash file into CBFS and prepares the payload
  environment. See [Boot splash](../21_boot_splash/boot_splash.md).
- Board diagnostics are in
  [`src/mainboard/gooxi/g4del/ramstage.c`](../../src/mainboard/gooxi/g4del/ramstage.c).

## 6. Payload: load and jump

- The ramstage reaches the coreboot boot state `BS_PAYLOAD_LOAD`.
- `payload_load()` in
  [`src/lib/prog_loaders.c`](../../src/lib/prog_loaders.c) finds the CBFS
  payload and loads it.
- On G4DEL, the CBFS file `fallback/payload` is the EDK2 file
  `build/UEFIPAYLOAD.fd`. It has CBFS type Simple ELF.
- At `BS_PAYLOAD_BOOT`, `payload_run()` gets a HOB-list pointer and jumps to
  the payload entry.
- The EDK2 SEC entry then starts the PI flow: SEC → PEI → DXE → BDS. See
  [PI platform initialization](../01_uefi_concepts/pi/platform_initialization/pi_platform_initialization.md).

## Remember this

| Step | Main job | Result |
| --- | --- | --- |
| Reset vector | Start x86 CPU and enter protected mode | Bootblock can run |
| Bootblock | FSP-T, early PCH/board setup, serial | Small temporary RAM works |
| Romstage | FSP-M memory training | DDR RAM works |
| Postcar | Tear down temporary RAM | Stack moves to DDR |
| Ramstage | FSP-S, devices, ACPI/CBMEM/tables | Payload can start |
| Payload | Load and jump to EDK2 payload | SEC entry runs |

Source inspection proves the code path and the build inputs. It does not
prove that a specific board image finishes every step or reaches an OS.

## Related pages

- [PI platform initialization](../01_uefi_concepts/pi/platform_initialization/pi_platform_initialization.md)
- [FSP](../05_fsp/fsp.md)
- [CBMEM](../01_uefi_concepts/cbmem.md)
- [PCH, ACPI, HOB, and ASPEED](../01_uefi_concepts/pch_acpi_hob_aspeed/pch_acpi_hob_aspeed.md)
- [Evidence and images](../g4del_boot_menu/evidence_and_images.md)
