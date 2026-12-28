# PCI NVMe

The controller owns registers and cursors for one namespace. Callers
provide RAM and an [ATA drive](../ata/) for each doorbell. The drive
supplies 512-byte sectors in raw or OSAD storage. Its ATA task file stays
idle. There is no host file access, clock or background I/O.

```
omega build --compare-tests devices/nvme/build.omg
```

## Bus contract

- Use `nvme::reset(msi)` to create a `state::Device`. An all-zero device
  denotes an absent controller. Expose PCI 1b36:0010 at 00:03.0, class
  010802, using `config_read` and `config_write`. This slot is shared
  with the alternative AHCI and VirtIO disk profiles.
- BAR0/BAR1 form one 16 KiB, 64-bit, non-prefetchable aperture. Check
  `claims` on accesses outside RAM. `read` and `write` take dword offsets
  in bytes. Split a 64-bit register access into its two dwords.
- Supply a stable physical address translator to `write::<Map>`. It
  returns the packed offset of a complete span or `prp::INVALID`.
  Use `prp::flat` for a single contiguous bank starting at zero.
- Sample `interrupt` after configuration and register writes for INTA
  on IRQ 11. With one LAPIC, `poll_msi` returns its pending vector or
  zero. For multiple LAPICs, use `pending` with the shared [MSI
  capability](../msi/) and route each edge once. Enabling MSI suppresses
  INTx. A pending completion survives vector masking.

## Scope

This is a bounded subset of the
[NVM Express base specification](https://nvmexpress.org/wp-content/uploads/NVM-Express-1_4c-2021.06.28-Ratified.pdf).
The version register reports 1.3. Admin commands cover Identify, a
single error entry, basic health and firmware logs, current features,
one outstanding asynchronous event request, and creation and deletion
of two paired I/O queues. The namespace is fixed. There are no hotplug
events. Abort reports no command aborted. A reset drops outstanding
requests. The model supports the two queue pairs used by
[EDK II](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Bus/Pci/NvmExpressDxe/NvmExpressHci.c).
It also answers the [Linux 6.8 NVM command-set controller probe](https://github.com/torvalds/linux/blob/v6.8/drivers/nvme/host/core.c#L2821-L2837)
with zero optional command limits.

Submission and completion queues must be contiguous, page-aligned,
disjoint and 2 to 256 entries long. The controller consumes ready
commands synchronously and reserves one completion slot to distinguish
full from empty. Returning space through the CQ head doorbell resumes a
blocked SQ. Invalid doorbell indices or a doorbell with bus mastering
disabled set the fatal status bit. Reset by clearing CC.EN.

Read and Write support 64-bit PRPs, qword-aligned PRP lists, a 4 KiB
page size and up to 128 KiB per command. The entire DMA plan is resolved
before copying any bytes. Data must avoid the live queues. Writes also
preflight the complete sparse allocation. Capacity failures leave the
medium unchanged. The disk is write-through, so FUA has the same effect
as ordinary Write and Flush completes in issue order. There is no
volatile cache, SGL, MSI-X, namespace management, discard or format.

The tests cover the 33-fragment limit, chained and malformed lists,
high memory, completion wrap and backpressure, PCI gating, MSI masking,
error logs, reset, queue removal and sparse exhaustion.

## Snapshot

`checkpoint::save` and `checkpoint::restore` operate on a 304-byte
transport record. Supply the same translator as for doorbells, the
packed RAM length, and the packed offset where the high bank starts
(RAM length for a single bank). Keep RAM and disk data separately.
The record retains the PCI and interrupt configuration, error log,
pending event request, queue mappings, phase and cursors. Restore
checks bounds, queue overlap, bank boundaries and reserved fields
before replacing the controller. A full CQ resumes its blocked SQ on
the next valid acknowledgment.
