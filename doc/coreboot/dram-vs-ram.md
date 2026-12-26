# Is DRAM the same as RAM?

![Summary card](../images/cards/coreboot/dram-vs-ram.png)

Not exactly. **RAM** is the broad category of volatile read/write memory.
**DRAM** is one RAM technology: each bit is stored in a capacitor and must be
refreshed. The DIMMs used as system memory on this platform are typically
DDR-family DRAM.

In firmware logs, “DRAM initialization” usually means discovering, training,
and configuring the physical DIMMs. “RAM available” usually means the usable
memory map after that work. They refer to related things, but they are not
synonyms for the same operation.

**Owner:** the platform's physical DRAM is initialized by Intel FSP-M through
coreboot romstage. EDK2 consumes the resulting memory descriptors; it does not
perform the initial board DRAM training in this flow.

## Source links

- G4DEL memory UPDs: [`src/mainboard/gooxi/g4del/romstage.c`](../../src/mainboard/gooxi/g4del/romstage.c).
- FSP-M wrapper: [`src/drivers/intel/fsp2_0/memory_init.c`](../../src/drivers/intel/fsp2_0/memory_init.c).
- EDK2 memory/HOB consumer: [`BlSupportPei.c`](https://github.com/mahdi-sahebi/uefi_edk2/blob/88fb535c9b771ddcd826fba5d788a4d14b1be707/DasharoPayloadPkg/BlSupportPei/BlSupportPei.c).
