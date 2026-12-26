# Coreboot stages and handoff map

![Summary card](cards/readme.png)

This section is a short, source-linked map of the G4DEL boot path. It separates
coreboot work from the EDK2 payload: coreboot messages occur before UEFI
services exist; EDK2 messages occur after `payload_run()` transfers control.

Every page identifies the owning layer and links to the implementation source.
Coreboot links point into this checkout; EDK2 links point to the pinned
`88fb535c9b…` source revision on GitHub because the optional nested EDK2
checkout is not part of this repository.

![Coreboot to EDK2 build flow](../../02_dasharo_project/coreboot-build-flow.png)

![EDK2 payload flow](../../02_dasharo_project/edk2-build-flow.png)

## Stage order

1. [Reset vector](reset-vector.md) — x86 reset entry and protected-mode setup.
2. [Bootblock](bootblock.md) — minimal SoC and board initialization.
3. [Romstage and FSP-M](romstage-fsp-m.md) — temporary RAM, DRAM training, and memory handoff.
4. [Ramstage and FSP-S](ramstage-fsp-s.md) — device/resource setup and silicon initialization.
5. [Coreboot table and CBMEM](../../01_uefi_concepts/coreboot-table-cbmem.md) — publish the handoff data and shared records.
6. [Payload load](payload-load.md) — select and load the EDK2 payload.
7. [Payload entry and HOBs](payload-entry-hobs.md) — EDK2 consumes coreboot data and builds its HOB list.
8. [DXE core](dxe-core.md) — dispatch UEFI drivers and protocols.
9. [BDS](bds.md) — apply boot policy and select an EFI application.
10. [OS loader](os-loader.md) — EDK2 starts the selected loader; coreboot is no longer executing.

## Related concepts

- [Framebuffer](framebuffer.md)
- [SMMSTORE](../../01_uefi_concepts/smmstore/smmstore.md)
- [Logo and boot splash](logo.md)
- [Is DRAM the same as RAM?](dram-vs-ram.md)
- [Dasharo build guide](../../02_dasharo_project/dasharo_build_guide.md)
- [Current EDK2 revision/count scope](../../g4del_boot_menu/README.md#revision-scope)

## Revision accounting

The current audit contains **127 coreboot firmware commits**, including nine
merges. The paired EDK2 range is external and is counted separately: **31
commits after `609f681c4d…`**, ending at `88fb535c9b771ddcd826fba5d788a4d14b1be707`.
Documentation commits do not change either firmware count.
