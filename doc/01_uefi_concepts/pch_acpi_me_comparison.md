# PCH, ACPI, and ME/CSE: what is different?

These terms appear together in the G4DEL firmware documentation but refer to
different layers of the platform:

| Term | What it is | Where it exists | Main job |
| --- | --- | --- | --- |
| **PCH** | Intel platform-controller silicon | A physical chipset on the board | Provides eSPI/LPC, SPI flash, SMBus, SATA, USB, PCH PCIe ports, PMC, GbE, and other platform I/O |
| **ME/CSE** | An embedded management/security processor and its firmware | Firmware in the Intel `SI_ME` flash region | Performs management, security, boot-policy, and platform services defined by the CSE generation |
| **ACPI** | Standardized tables and AML describing hardware and power control | Firmware tables exposed to the OS through the EFI system table/RSDP | Describes devices, buses, interrupts, timers, sleep states, reset, power, and control methods |

## The shortest distinction

The **PCH is hardware**. The **ME/CSE is firmware running in a separate
embedded engine associated with that platform**. **ACPI is data and control
bytecode describing the platform to the operating system**. ACPI does not
replace the PCH or ME/CSE, and ME/CSE does not generate the complete ACPI
namespace for the OS.

```text
PCH silicon → platform I/O and management devices
ME/CSE firmware in SI_ME → embedded management/security services
Coreboot hardware state → ACPI tables/AML → EDK2 installation → OS consumption
```

## How they meet during G4DEL boot

1. **Bootblock and romstage:** coreboot initializes the CPU, temporary RAM,
   memory, and early PCH/eSPI/SPI access. The ME/CSE image is present in the
   descriptor-defined `SI_ME` region; its validity is separate from ACPI.
2. **Ramstage:** coreboot configures PCH and CPU devices, generates ACPI, and
   publishes the ACPI RSDP and related records in the coreboot table/CBMEM
   handoff.
3. **EDK2 PEI/DXE:** `BlSupportPei` converts the coreboot ACPI pointers and
   FADT-derived values into HOBs. `AcpiPlatformDxe` installs the tables through
   the ACPI table protocol.
4. **Operating system:** the OS enumerates devices and power resources from
   ACPI. It does not consume the coreboot table directly or use the ME flash
   region as its ACPI source.

## Comparison by responsibility

| Question | PCH | ME/CSE | ACPI |
| --- | --- | --- | --- |
| Is it physical hardware? | Yes, chipset silicon | An embedded processor/function; the image artifact is its firmware | No; firmware-provided tables/AML |
| Does it execute instructions? | Hardware controllers execute internally | Yes, its own firmware executes independently of x86 cores | AML methods execute when interpreted by firmware or the OS |
| Does it own SPI flash? | The PCH SPI controller provides host access | Its firmware occupies `SI_ME` and participates in platform services | No; ACPI only describes exposed devices |
| Does it initialize DRAM? | It supports platform I/O; G4DEL DRAM training uses FSP-M | Not the coreboot FSP-M API path | No |
| Does it create ACPI tables? | Its state is represented by tables, but it does not author G4DEL ASL | Not the G4DEL ACPI table producer | Coreboot creates tables; EDK2 installs them |
| Is it visible to Linux? | Devices appear through PCI/ACPI and drivers | Usually indirectly through platform/security behavior | Yes, through `/sys/firmware/acpi/tables`, enumeration, and power management |

## G4DEL source and artifact map

### PCH

- [`chipset.cb`](../../../src/soc/intel/xeon_sp/spr/chipset.cb) lists SPR PCH
  PCI functions and IDs.
- [`devicetree.cb`](../../../src/mainboard/gooxi/g4del/devicetree.cb) applies
  board-specific devices such as ASPEED Super I/O and IPMI.
- [`bootblock.c`](../../../src/mainboard/gooxi/g4del/bootblock.c) opens early
  LPC/eSPI decode and UART windows.
- The [Intel Sapphire Rapids register data sheet](https://cdrdv2-public.intel.com/814094/814094__SPR_Data_Sheet_Vol_2_Registers_Rev_001.pdf)
  is the hardware-register reference; the [coreboot LPC/Super I/O guide](https://doc.coreboot.org/superio/common/pnp.html)
  explains the LPC-connected device model.

### ME/CSE

- [`board.fmd`](../../../src/mainboard/gooxi/g4del/board.fmd) places the ME
  window at `SI_ME@0x3000 0x2fed000`.
- [`me_cse.md`](me_cse/me_cse.md) documents the local image and FPT/BPDT/CPD
  metadata.
- Coreboot CSE support is under
  [`src/soc/intel/common/block/cse`](../../../src/soc/intel/common/block/cse).
- The ME/CSE blob is a build input and flash region; it is not an ACPI table,
  CBFS payload, or EDK2 DXE driver.

### ACPI

- [`dsdt.asl`](../../../src/mainboard/gooxi/g4del/dsdt.asl) includes G4DEL,
  SPR uncore, CPU, and PCH AML definitions.
- [`acpi/platform.asl`](../../../src/mainboard/gooxi/g4del/acpi/platform.asl)
  adds board-specific wake and sleep methods.
- EDK2 [`AcpiPlatform.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/AcpiPlatformDxe/AcpiPlatform.c)
  installs the tables from the coreboot handoff.
- The normative reference is the [ACPI 6.5 specification](https://uefi.org/specs/ACPI/6.5/).

## Common mix-ups to avoid

- PCH PCI function `00:1f.5` is the SPI controller; it is not ME firmware.
- The `SI_ME` flash window is not the `SI_BIOS`/`COREBOOT` region, and neither
  is an ACPI table.
- An ACPI `MCFG` entry describes PCIe ECAM access; it is not PCH hardware and
  does not prove every root port was initialized correctly.
- Successful ACPI installation does not prove that the ME image is valid; an
  ME inspection result does not prove that the OS received correct ACPI.

## Related pages

- [PCH](pch/pch.md)
- [ACPI](acpi/acpi.md)
- [ME/CSE](me_cse/me_cse.md)
- [PCH, ACPI, HOB, and ASPEED communication](pch_acpi_hob_aspeed/pch_acpi_hob_aspeed.md)
- [Board FMD and flash layout](board_fmd/board_fmd_and_flash_layout.md)
