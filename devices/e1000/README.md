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
  No packet waits in a host queue. `Full` signals RX overrun.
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

## Receive checksum offload

The first descriptor contains the 16-bit packet checksum from the
`RXCSUM.PCSS` byte offset through the delivered padding and any retained
FCS. The last descriptor reports IP and transport results in the IPCS,
TCPCS, IPE and TCPE bits, following sections 3.2.3 and 3.2.9 of the
[Intel controller manual](https://www.intel.com/content/dam/doc/manual/pci-pci-x-family-gbe-controllers-software-dev-manual.pdf#page=34).
When neither check ran, IXSM leaves validation to guest software.

At register `5000h`, bit 8 enables IPv4 header checks including options.
Bit 9 enables TCP and UDP checks on complete Ethernet II IPv4 packets.
Setting bit 10 as well enables TCP and UDP on IPv6 without extension
headers. Fragmented packets, invalid transport lengths, UDP without
a checksum, VLAN and SNAP frames get no transport result.

In the [Alpine live test](../../docs/net.md#exercise-the-intel-driver),
Linux 6.12.51 programmed `RXCSUM=0200h`. Temporary diagnostic counters
recorded two verified UDP replies during DHCP and zero checksum errors.
Both ICMP requests succeeded. The normal runner reports the totals
of 11 TX, 5 RX, zero missed frames and zero DMA errors.

## PCI power states

New adapters expose PCI Power Management 1.1 at offset `DCh`. The
[Intel controller manual](https://www.intel.com/content/dam/doc/manual/pci-pci-x-family-gbe-controllers-software-dev-manual.pdf#page=146)
describes the D0 and D3 state transitions in section 6.3.1 and the
capability fields in section 6.3.3.

The two low bits of PMCSR at `E0h` accept D0 (0) and D3hot (3).
The device ignores D1 and D2. D3hot clears I/O and memory decode.
PCI configuration remains accessible, but interrupts go low and
TX and RX cannot touch the guest's descriptors or packet buffers.
This also applies if the guest leaves bus mastering enabled.
Returning to D0 reinitializes the PHY and controller, clears the PCI
command word and retains the BAR assignments. The driver must set up
new rings. Power measurement, D3cold and PME are unavailable.

OSEN byte 21 records whether this capability exists. Bytes 22–23
hold PMCSR, including Data Select. All three bytes were zero in
earlier records. Those restore and reboot with the original PCI
configuration layout.

The [Alpine live guest](../../docs/net.md#exercise-the-intel-driver)
obtained `192.0.2.2/24` by DHCP and pinged the isolated peer twice.
After taking eth0 down and unbinding `e1000`, the guest wrote byte 3
at offset 224 of `/sys/bus/pci/devices/0000:00:04.0/config`.
PMCSR read back as `0003h`. A 182,867,232-byte OSFC preserved that
value. On resume the guest wrote byte 0 at the same offset, checked
`0000h`, rebound the driver and brought eth0 back up. It obtained the
same address by DHCP and received two more replies. Totals across
the two runs were 22 TX, 10 RX and zero missed frames or DMA errors.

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
