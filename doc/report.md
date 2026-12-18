# G4DEL OS Boot Failure Report

![Visual table of contents for G4DEL OS Boot Failure Report](images/cards/report.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

**Updated:** 2026-12-09  
**Status:** Source correction built; hardware verification pending.

## Finding

The captured Linux failure is a low-memory allocation failure during x86 real-
mode trampoline setup. The Ubuntu 7.0.0-30-generic capture reports `No sub-1M
memory is available for the trampoline` and panics with `Real mode trampoline
was not allocated`. The Kali kernel captures report the same failure. The
1405-09-18 UEFI Shell `memmap -b` capture has no Available descriptor for
`0x1000–0x9ffff`; its Available ranges begin at `0x100000`. This is the memory
Linux needs below 1 MiB for the trampoline.

The source-level cause was in EDK II's low-memory resource HOB. Coreboot
describes `0x1000–0x9ffff` as usable RAM, but EDK II's HOB omitted
`EFI_RESOURCE_ATTRIBUTE_TESTED`. Under the PI HOB-to-GCD mapping, untested
system memory is treated as Reserved, so DXE does not expose it as usable
Conventional memory. This explains the missing low-memory range seen in the
Shell map and the resulting Linux trampoline allocation failure.

## Source Cross-Check

The diagnosis was checked across the platform map, EDK II, the PI specification,
and Linux:

| Layer | Source evidence | Result |
| --- | --- | --- |
| Coreboot G4DEL | `src/soc/intel/xeon_sp/uncore.c` declares `0x0–0xa0000` as RAM and `0xa0000–0xc0000` as legacy VGA/MMIO. | The `0x1000–0x9ffff` interval is platform RAM, with the first 4 KiB retained for the coreboot header. |
| PI HOB attributes | [PI 1.8A HOB definitions](https://uefi.org/specs/PI/1.8A/V3_HOB_Code_Definitions.html) define `EFI_RESOURCE_ATTRIBUTE_TESTED` as indicating that memory has been tested. | A tested attribute is required only when the producer can assert the region is usable RAM. |
| EDK II DXE GCD | [EDK II Gcd.c](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Core/Dxe/Gcd/Gcd.c) recognizes System Memory as GCD system memory when Present, Initialized, and Tested are all set; Present+Initialized without Tested becomes Reserved. The checked-out branch uses the same mapping. | The old HOB attributes account for the missing DXE Conventional memory descriptor. |
| Linux x86 trampoline | [Linux realmode init](https://github.com/torvalds/linux/blob/master/arch/x86/realmode/init.c) allocates the real-mode trampoline with `memblock_phys_alloc_range()` below the real-mode limit and reports failure when no range is available. | The panic follows when Linux's usable memory map offers no allocatable low range. |

This cross-check supports the existing low-memory HOB correction. Coreboot's
G4DEL map marks the interval as RAM after platform memory initialization, and
the correction adds the missing Tested attribute to the EDK II descriptor.
The captured pre-fix Shell map and Linux panic are consistent with that path.
Only a post-flash map and boot can establish that the specific board now
receives and uses the corrected descriptor.

The Fedora 45 log is a useful comparison: it reports the same low range as
Conventional memory and boots. The Kali Live log does not include a complete
EFI/E820/memblock inventory, so its exact allocator inputs are not independently
confirmed. No capture from the failing board runs includes a full-chip ROM
readback hash.

## Correction and Build

EDK II commit `3164a9ddbbd324b4e36f1b5976d2b343b3d29ae2` adds
`EFI_RESOURCE_ATTRIBUTE_TESTED` to the low-memory HOB. It is published on
`origin/fix/os-startup`, which the configured coreboot build selects. A clean
`make clean` followed by `make -j8` completed successfully on 2026-12-09 and
checked out that exact EDK II commit.

| Artifact | Identity |
| --- | --- |
| `build/coreboot.rom` | 64 MiB; SHA-256 `685d22d28a65f29114613c1af6ba61d2b8639154fc9b5c6b65fa6b2d05e1138b` |
| ROM creation time | 2026-12-09 10:54:10 +04 (Asia/Muscat) |
| `build/coreboot-rom-20261209.zip` | SHA-256 `9b61c051cae76a0ebe5e06f0e2a4d953d31535b4a2f124fb78ad898b235049fa`; archive integrity check passed |

The Dec 8 15:03 ROM and ZIP were built before the configured EDK II branch
contained the correction. They are not valid artifacts for testing this fix.

## Is the Problem Fixed?

The source defect has been corrected, and a ROM containing that corrected EDK
II revision has been built. The board-level OS failure is **not yet confirmed
fixed**: the new ROM has not been tied to the failing hardware run by a
full-chip readback hash, and no post-flash Shell map or successful Ubuntu/Kali
boot has been captured.

## Hardware Verification Needed

1. Flash `build/coreboot.rom` and record a full-chip readback SHA-256.
2. In UEFI Shell, capture `memmap -b` and confirm `0x1000–0x9ffff` is Available
   (Conventional memory).
3. Boot Ubuntu and both Kali entries with one-time `efi=debug memblock=debug`
   kernel options. Capture serial and VGA from reset through boot.
4. Confirm Linux allocates the trampoline and reaches a usable OS. If the low
   range is still absent, compare the flashed hash and EDK II revision. If it
   is present but allocation still fails, use the EFI map and memblock output
   to identify the next cause.

See the [capture register](g4del_serial_vga_capture_register.md),
[Kali boot trace](g4del_kali_boot_trace.md), and
[problem ledger](g4del/problem_ledger.md) for capture-specific details and
history.

## Documentation navigation

[Documentation index](README.md) · [Current G4DEL guide](g4del_boot_menu/README.md) · [Glossary](g4del_boot_menu/glossary.md) · [Evidence and images](g4del_boot_menu/evidence_and_images.md) · [Commit audit](g4del_boot_menu/commit_audit.md)
