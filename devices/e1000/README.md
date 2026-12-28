# Intel PRO/1000 MT Desktop

This Omega device models an 82540EM, PCI `8086:100e`. Its caller supplies
RAM and Ethernet frames. It opens no sockets, polls no host interface
and has no clock. Run the controller tests from the OsEmu checkout.

```
omega build --compare-tests devices/e1000/build.omg
```

## Bus and frame contract

* Initialize with `state::attach()`. An all-zero controller is absent.
  Slot 00:04.0, INTA on IRQ10 and MAC `02:00:00:00:00:01` match the
  isolated [VirtIO network profile](../virtio_net/). Choose one per PC.
  BAR0 is a 128 KiB register aperture. BAR1 is a 64-byte I/O window
  with IOADDR and IODATA at offsets 0 and 4. Use aligned 32-bit accesses
  after checking the PCI decoder with `claims` or `ports`.
* The link resolves immediately at 1000 Mb/s full duplex. CTRL reset
  preserves PCI configuration. The PHY responds at MDIO address 1.
  The 64-word read-only Microwire EEPROM supports bit-serial and EERD
  reads. It carries the MAC and a checksum of `baba` hex.
* After a transmit doorbell, call `tx::drain::<Map>` with 1518 bytes
  of scratch space. `Context` consumes a checksum context. `Packet`
  returns the guest frame length without FCS. Repeat while descriptors
  advance, stopping at `Idle`, `Waiting` or `Invalid`. A partial packet
  waits for EOP. Unsupported TSO, VLAN insertion and oversized packets
  complete with a transmit error on requested status writebacks.
* Call `rx::inject::<Map>` with one 14–1518 byte Ethernet frame without
  FCS. The receiver checks address filters, pads to 60 bytes, appends
  CRC32 unless SECRC is set and scatters into up to six descriptors.
  No packet waits in a host queue. `Full` signals RX overrun. The
  receiver marks checksums unverified for the guest network stack.
* DMA requires PCI bus mastering. `Map(address, bytes)` maps a complete
  physical span to a borrowed RAM offset or returns `dma::INVALID`.
  `dma::flat` is for contiguous RAM. Descriptor rings use 64-bit guest
  addresses and support 8–4096 descriptors each in multiples of eight.
  The device rejects overlapping rings, overlapping receive destinations
  and payloads aliasing either valid ring. It validates a complete packet
  before publishing guest bytes or advancing head pointers. Scratch
  bytes are meaningful only on `Packet`.
* Sample `state::interrupt` after register and packet operations. Causes
  are immediate. ICR reads acknowledge them. There is no interrupt
  moderation, MSI, PXE ROM, wake-on-LAN or jumbo-frame support.
* The 896-byte little-endian OSEN v1 record in `checkpoint.omg`
  preserves both rings, pending interrupts, filters, statistics,
  checksum contexts and an interrupted EEPROM read. Save guest RAM
  separately. Restore validates register constraints and active ring
  geometry against the supplied map before replacing the device.

## Scope and references

The design follows the [Intel PCI/PCI-X Gigabit Ethernet controller
manual](https://www.intel.com/content/dam/doc/manual/pci-pci-x-family-gbe-controllers-software-dev-manual.pdf)
and the Linux driver's [PHY identification](https://github.com/torvalds/linux/blob/v6.12/drivers/net/ethernet/intel/e1000/e1000_hw.c#L2981-L2987)
and [EEPROM initialization](https://github.com/torvalds/linux/blob/v6.12/drivers/net/ethernet/intel/e1000/e1000_hw.c#L3252-L3266).
[QEMU's e1000](https://github.com/qemu/qemu/blob/master/hw/net/e1000.c)
provided a cross-check for MDIC and EECD register behavior.
[Oracle's guest networking guide](https://download.virtualbox.org/virtualbox/7.0.14/UserManual.pdf#page=142)
describes the 82540EM as a Windows-compatible adapter. OsEmu testing
has used Linux's e1000 driver. Windows driver behavior remains unverified.
