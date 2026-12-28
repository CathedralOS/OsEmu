# An isolated Ethernet link for a Linux guest

The direct Linux runner accepts `--net-shell=COMMAND` to attach a
[legacy VirtIO Ethernet device](../devices/virtio_net/) and a single
[in-memory peer](../machines/pc/net_peer.omg). Only this mode adds
the network device. It has no host interface, sockets, bridge or
external packet path.

| Endpoint | Ethernet address | IPv4 address |
| --- | --- | --- |
| Guest | `02:00:00:00:00:01` | Configure `192.0.2.2/24` |
| Synthetic peer | `02:00:00:00:00:02` | `192.0.2.1` |

The peer responds to Ethernet ARP requests and unicast IPv4 ICMP
echo requests from the guest for those addresses. It checks the
IPv4 and ICMP checksums, rejects fragments and IP options, and
returns the identifier, sequence and payload. It ignores other
traffic, including IPv6. There is no DHCP, DNS or default route.

## Reproduce the exchange

From the OsEmu root, use the x86-64 Alpine 3.22.2 virt netboot kernel
and matching initramfs described in the [runner guide](../README.md).
The command string is one argument. Keep it single-quoted so the
guest shell expands its variables.

```
omega build --build-dir build/linux-app apps/linux/build.omg
build/linux-app/osemu_linux \
  '--net-shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe virtio_net; $b ip link set eth0 up; $b ip addr add 192.0.2.2/24 dev eth0; $b ping -c 2 -W 2 -s 57 192.0.2.1; echo PING-$?; $b cat /proc/net/arp /proc/net/dev /proc/interrupts' \
  build/linux/initramfs-virt < build/linux/vmlinuz-virt \
  > build/net.serial 2> build/net.log
```

The guest runs the command from an initramfs shell with `/bin/sh`
as PID 1. The runner stops when the next prompt appears. Check the
serial output for `PING-0`, the packet loss report and the peer
mapping in `/proc/net/arp`. A zero runner status means the command
returned to the prompt. The guest prints the separate ping status.

The final stderr line counts frames in hexadecimal. `tx` counts all
frames drained from the guest, including protocols the peer ignores.
`rx` counts replies delivered to guest buffers. `missed` counts valid
replies the device could not deliver, for example if the driver had
no receive descriptors available. Delivery is synchronous with the
guest's queue notification.

The Alpine 3.22.2 run with Linux `6.12.51-0-virt` received both
65-byte ICMP replies and reported 0% packet loss. The ARP table
mapped `192.0.2.1` to `02:00:00:00:00:02`. The guest reported
258 bytes received in three frames, 506 bytes transmitted in six
frames, no errors or drops, and six interrupts on IRQ10. The
runner recorded six TX frames, three RX frames and zero missed
replies. The inbound frames were one ARP reply and two ICMP replies.

The mode requires a nonempty command and an initramfs. It cannot be
combined with a disk, checkpoint or resume option. The ordinary
`--shell` boot remains available without the NIC.

## Tests

```
omega build --compare-tests devices/virtio_net/build.omg
omega build --compare-tests machines/pc/build.omg
omega build --compare-tests firmware/linux/build.omg
```

The PC tests probe PCI using guest instructions, send an ARP request
through the emulated queues and check the IRQ10 line through ISR
acknowledgment. They also exercise odd-length ICMP payloads, padding,
incorrect checksums, truncated datagrams, fragments and missing RX
buffers.
