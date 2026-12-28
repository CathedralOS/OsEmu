# PCI MSI

This package models a single-vector 64-bit MSI capability. It owns
no host or guest memory. The [AHCI controller](../ahci/#message-signaled-interrupts)
installs it at PCI configuration offset 50h on request. The default
configuration has no capability pointer.

The device merges byte and word writes, then calls `msi.write` with
an aligned register offset relative to the capability. The only
writable control bit is MSI Enable. The address is four-byte aligned
and message data is 16 bits. The layout follows the [PCI MSI fields](https://github.com/torvalds/linux/blob/master/include/uapi/linux/pci_regs.h#L292-L306).

Call `msi.edge` when the request, enable or bus-master state changes.
An asserted interrupt sends one message until the device deasserts
or acknowledges it. Mask INTx whenever MSI is enabled. The PCI
Interrupt Disable bit applies only to INTx. AHCI host reset preserves
PCI programming and clears the interrupt latch.

`msi.vector` decodes the [x86 address and message fields](https://github.com/torvalds/linux/blob/master/arch/x86/include/asm/msi.h#L12-L55)
for one xAPIC, supporting physical, flat logical and cluster logical
destinations with fixed or lowest-priority edge delivery. Unsupported
addresses, upper address words, level triggers, other delivery modes
or unmatched destinations return vector zero. The board delivers valid
messages through the LAPIC. It counts refused messages separately and
never interprets the address as a RAM write.

```
omega build --compare-tests devices/msi/build.omg
omega build --compare-tests devices/ahci/build.omg
omega build --compare-tests --group BusTests::run machines/pc/build.omg
omega build --compare-tests apps/reset/scanout/build.omg
```
