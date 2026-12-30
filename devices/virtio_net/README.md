# Legacy PCI VirtIO Ethernet

`osemu_virtio_net` moves complete Ethernet frames between guest RAM
and its caller. It has no host network access, sockets, timers or
background service. The caller controls all ingress, egress and link
changes. Keep the device together with its guest RAM across steps.

## Board integration

Import `{osemu_virtio_net}/virtio_net.omg` and keep a mutable `Device`
from `attach()`. Import `{osemu_virtio_net}/queues.omg` for the result
types. The machine adapter supplies guest RAM starting at physical
address zero for every DMA-capable operation. For a PCI hole set
`device.pair.banks.low_end` and `high` before selecting queues. Pack
the second bank immediately after the first. Each queue and each
descriptor's complete payload must fit in one bank. Chains may span
banks. The mapping survives a transport reset.

| Setting | Initial value |
| --- | --- |
| PCI location | 00:04.0, `CONFIG_ADDRESS = 0x80002000` |
| Vendor and device | `1af4:1000`, subsystem `1af4:0001` |
| Class and revision | Ethernet, revision 0 |
| BAR0 | 32 I/O ports starting at `BASE = 0xc040` on direct Linux, `0xc080` on cold PC |
| Interrupt | INTA, `IRQ = 10` |
| Hardware address | `02:00:00:00:00:01` |
| Link | Up |
| Features | CSUM, MAC, STATUS and EVENT_IDX |

Route configuration cycles by function to `config_read` and
`config_write`. Pass the byte offset within the function and access
width in bytes. For port I/O, use `claims` before `read` or `write`.
The latter takes mutable RAM immediately after the device. PCI I/O
enable gates port decoding. Bus master enable and DRIVER_OK gate DMA.
Writing status zero resets features, queues, interrupts and pending
frames while preserving PCI setup and link state.

After any access or external event, synchronize the board interrupt
line to `interrupt(@device)`. The PCI command interrupt-disable bit
masks the line without discarding pending ISR bits. Reading the ISR at
BAR0+19 acknowledges both queue and configuration events. The available
ring's NO_INTERRUPT bit suppresses queue interrupts unless the guest
negotiates EVENT_IDX. A transition through
`set_link(@mutable device, up)` signals a configuration interrupt when
the driver has negotiated STATUS and is ready.

## Frame interface

Supply Ethernet bytes from destination address through payload, without
FCS, preamble or VirtIO header. The accepted range is 14 to 1,518 bytes.
Ingress selection belongs to the caller. A disconnected link prevents
RX and consumes new TX requests without forwarding their frames.

- `inject(@mutable device, ram, frame)` consumes at most one posted RX
  chain. It returns `Delivered`, `NoBuffer`, `Disabled`, `InvalidFrame`
  or `Broken`. No unmatched ingress is retained. A successful delivery
  writes a zeroed ten-byte header followed by the frame. The used length
  includes both.
- `drain(@mutable device, ram, out)` returns `Packet { length }`,
  `Empty` or `TooSmall { needed }`. A short output buffer leaves the
  oldest frame queued. TX notifications copy up to eight complete
  frames into a FIFO. Each TX completion publishes zero bytes written
  to the guest. At capacity the next request waits until a successful
  drain makes room and resumes processing.

## Queue and error behavior

RX is queue 0 and TX is queue 1. Both reuse the legacy block device's
[split-ring layout and descriptor reader](../virtio_blk/ring.omg).
Each queue has 128 direct descriptors at PFN × 4096, the available
ring at +2048 and the used ring at +4096. Sequence indices wrap at
16 bits. Each frame uses a single chain and a ten-byte legacy header.
The header and payload may occupy separate descriptors.

With `VIRTIO_F_EVENT_IDX` (bit 29), each queue reads the little-endian
`used_event` at queue offset 2308. Each completion publishes one entry,
so it requests an interrupt exactly when the **old** 16-bit used index
equals that threshold. Requests remain pending until acknowledged.
For example, a threshold of zero skips the transition from 65535 to
zero and selects the following completion. The device writes the new
index to `avail_event` at offset 5124 to request the next kick. TX
backpressure still resumes on FIFO drain. Both words live in guest
RAM. A checkpoint retains the negotiated bit and queue counters in the
network record. Without bit 29 the adapter leaves both words untouched.

Negotiating `VIRTIO_NET_F_CSUM` enables transmit checksum completion.
Set `VIRTIO_NET_HDR_F_NEEDS_CSUM` in header byte 0 and leave byte 1
zero. The little-endian fields at offsets 6 and 8 specify the start
relative to the Ethernet frame and the checksum position relative to
that start. The device sums from the start through the last byte,
including the partial checksum supplied by the guest. It writes
the result in network order to the FIFO copy, encoding zero as
`0xffff`. Guest buffers retain their original contents. A plain TX
header ignores the offsets. RX still delivers complete frames.

An out-of-range PFN, overlapping rings, overrun, cyclic chain, invalid
direction, queue metadata alias or unsupported TX offload stops the
device with NEEDS_RESET and raises the configuration ISR bit. The device
validates the entire chain before transferring its payload, including
the unused tail of an RX buffer. RX segments must be disjoint. Each
segment is limited to 64 KiB. A short RX chain is a driver error.
Completed requests remain visible. Reset the device to resume service.

The profile omits modern PCI capabilities, MSI-X, indirect descriptors,
packed rings, event indices, merged RX buffers, guest RX checksum and segmentation
offload, control queues and MAC filtering.

## Verification

From the OsEmu root run

```
omega build --compare-tests devices/virtio_net/build.omg
```

The tests send a synthetic experimental EtherType frame through both
queues, check PCI and ISR behavior, exercise FIFO pressure and sequence
wraparound, and verify refusal paths with unchanged guest sentinels.

An isolated direct-entry probe used Alpine 3.22.2's x86-64 virt kernel
and initramfs in a 1 GiB PC with the device on IRQ10. Linux
`6.12.51-0-virt` enumerated `1af4:1000` at 00:04.0 and selected its
legacy VirtIO driver. After `modprobe virtio_net` and `ip link set
eth0 up`, the guest reported carrier 1, MTU 1500 and
`02:00:00:00:00:01`. Injecting one 60-byte EtherType `0x88b5` frame
gave one RX packet and one drop in the guest's protocol stack. TX
completed five packets totaling 426 bytes. The PIC delivered six IRQ10
interrupts and the driver cleared the ISR. The probe used a private
adapter outside the production runner.

In a second isolated run the guest configured `192.0.2.2/24`. The
adapter injected a single 60-byte ARP request from the synthetic peer
`192.0.2.1` at `02:00:00:00:00:02`. The guest recorded that mapping
in `/proc/net/arp`. Draining TX recovered its 42-byte ARP reply to
that peer, alongside six IPv6 frames generated by Linux. The guest
reported 60 bytes received, 558 bytes transmitted, zero drops, zero
errors and eight IRQ10 interrupts. No packets left the emulator.

The [cold PC test](../../docs/net.md#cold-boot-with-a-disk-and-network)
drives the network and disk over separate high-memory queues,
restores live network state twice and checks the final disk bytes.

## Receive credit and wraparound

Run `omega build --compare-tests devices/virtio_net/build.omg`.
The `receive_exhaustion` test publishes 128 distinct RX buffers at
sequence 65408. It checks each payload, used ID and length through
the 16-bit wrap, with interrupts suppressed. A subsequent packet
must return `NoBuffer` without advancing the ring or breaking it.
Reposting only descriptor 7 with interrupts enabled permits exactly
one delivery, writes used slot zero and raises an interrupt that the
guest can acknowledge. Compare the [two-CPU FreeBSD burst](../../docs/freebsd-disk.md#burst-traffic-and-guest-delivery)
for a guest workload where the device never ran out of credit.

The PC suite's `arp_interrupt` test also saves the network state after
a second ARP request has completed TX with no receive credit and the
interrupt pending. It restores onto a fresh adapter with the same RAM
and PIC state. Acknowledging the interrupt and reposting a buffer must
deliver the next reply on both paths. The complete RAM and serialized
network state must agree after the refill. Run from OsEmu with
`omega build --compare-tests machines/pc/build.omg`.
