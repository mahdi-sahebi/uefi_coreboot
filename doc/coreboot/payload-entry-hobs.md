# Payload entry and HOBs

![Summary card](../images/cards/coreboot/payload-entry-hobs.png)

At payload entry, EDK2 receives the coreboot handoff and converts relevant
records into PI structures. HOBs (Hand-Off Blocks) carry memory, firmware
volume, resource, and platform information from PEI toward DXE.

**Owner:** EDK2 payload entry/PEI. Coreboot produces the table and CBMEM data;
EDK2 parses it and produces the HOB list.

## Coreboot ↔ EDK2 communication sequence

The communication is a memory handoff, not a call from EDK2 back into running
coreboot code:

```text
coreboot ramstage
  ├─ allocates CBMEM records and writes the coreboot table
  ├─ publishes memory, framebuffer, ACPI, console, CBMEM, and payload data
  ├─ loads the CBFS payload (UEFIPAYLOAD.fd)
  └─ payload_run() ───────────────► EDK2 SEC / PEI
                                      │
                                      ├─ CbParseLib reads the coreboot table
                                      ├─ BlSupportPei converts records into HOBs
                                      ├─ PEI passes the HOB list to DXE IPL
                                      └─ DXE/GCD, ACPI, GOP, BDS, and Shell consume it
```

Coreboot's serialized table and CBMEM objects are the producer-side C data;
EDK2's `CbParseLib` is the parser and `BlSupportPei` is the PI/HOB producer.
After `payload_run()` transfers control, EDK2 owns execution and coreboot does
not provide UEFI protocols or services. EDK2 reconstructs the PI view from the
published records: memory descriptors become resource HOBs, the framebuffer
becomes graphics information, ACPI pointers become configuration data, and
platform records become payload-specific HOBs or tables.

## Source links

- [`CbParseLib.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/Library/CbParseLib/CbParseLib.c) — parses coreboot tables.
- [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c) — produces the payload HOBs.
- [`payload_run()`](../../src/lib/prog_loaders.c) — coreboot-to-EDK2 transfer boundary.

## How to inspect it

Check the HOB list pointer, resource descriptors, and memory attributes before
using a later DXE memory-map message. A HOB diagnostic is an EDK2 message and
therefore occurs after coreboot has handed off.
