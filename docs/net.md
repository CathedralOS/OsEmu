# An isolated Ethernet link for a PC guest

Use `--net-shell=COMMAND` on direct Linux or `--net` on a cold firmware
boot to attach a
[legacy VirtIO Ethernet device](../devices/virtio_net/) and a single
[in-memory peer](../machines/pc/net_peer.omg). For the same peer with
an [Intel 82540EM](../devices/e1000/), use `--e1000` on a cold PC.
The two options share slot 00:04.0 and are mutually exclusive.
The network device
is absent by default. It has no host interface, sockets, bridge or
external packet path.

| Endpoint | Ethernet address | IPv4 address |
| --- | --- | --- |
| Guest | `02:00:00:00:00:01` | DHCP or static `192.0.2.2/24` |
| Synthetic peer | `02:00:00:00:00:02` | `192.0.2.1` |

The peer responds to Ethernet ARP requests and unicast IPv4 ICMP
echo requests from the guest for those addresses. It checks the
IPv4 and ICMP checksums, rejects fragments and IP options, and
returns the identifier, sequence and payload. It also handles DHCPv4,
[local DNS](#resolve-the-two-endpoints) and UDP echo for this single interface.
The peer also answers [link-local IPv6](#check-link-local-ipv6) requests.
Other traffic is ignored. There is no default route.

## Check link-local IPv6

Enable IPv6 on the guest interface and wait for address configuration.
Ping `fe80::1` with an interface scope, for example `ping -6 -c 2 fe80::1%eth0`
on Linux. See the [installed FreeBSD test](freebsd-disk.md#link-local-ipv6)
for VirtIO and checkpoint instructions.

The peer accepts a guest unicast address on `fe80::/64` and checks
the Ethernet source, IPv6 destination, length and ICMPv6 checksum.
It answers unicast echo requests with up to 1,452 bytes of data.
Neighbor solicitations must target the peer at hop limit 255.
Multicast discovery requires the guest source link-layer option.
A unicast probe may omit it. Duplicate address detection uses the
unspecified source with no option and gets an unsolicited advertisement
to all nodes. There are no router advertisements, extension headers
or fragment reassembly.

## Check UDP payload delivery

The isolated peer implements the UDP part of RFC 862 on port 7.
Send a datagram from a nonzero source port on 192.0.2.2 to
192.0.2.1 using the peer's unicast Ethernet address. A single
datagram can contain 0 through 1,472 payload bytes. The reply swaps
the ports and returns exactly those bytes, excluding Ethernet padding.
The peer validates lengths and the IPv4 header checksum, verifies
nonzero UDP checksums and calculates a new checksum for every reply.
Broadcast requests, fragments and invalid checksums receive no reply.
No host socket is opened.

On IPv6 send to port 7 at `fe80::1` with the interface scope.
Payloads can contain 0 through 1,452 bytes. Use a nonzero source
port and a link-local source on the guest interface. The UDP length
must match the IPv6 payload length. Unlike IPv4, a zero checksum
field is always rejected. Swapping both endpoint addresses and
ports preserves the verified UDP checksum, including the all-ones
encoding of a computed zero. No packet state survives the reply.

## Configure the guest automatically

Alpine's netboot initramfs contains the BusyBox DHCP client and its
configuration script. Run the following from the OsEmu checkout.
The guest installs BusyBox applet links so its own script can find
`ip`. No static address is assigned in the command.

```
omega build --build-dir build/linux-app apps/linux/build.omg
build/linux-app/osemu_linux \
  '--net-shell=b=/bin/busybox; $b mkdir -p /usr/bin /usr/sbin; $b --install -s; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe virtio_net; $b ip link set eth0 up; $b udhcpc -i eth0 -n -q -t 3; echo DHCP-$?; $b ip -4 addr show dev eth0; $b ip route; $b ping -c 2 -W 2 192.0.2.1; echo PING-$?' \
  build/linux/initramfs-virt <build/linux/vmlinuz-virt
```

Check the address and routes as well as the lease. A client can
report success even when its configuration script is missing.
With Alpine 3.22.2 and BusyBox 1.37.0 the guest acquired `192.0.2.2`
for 86,400 seconds, installed the local /24 route and received both
ping replies. The peer delivered five frames with zero misses.

### Resolve the two endpoints

Request the [DNS server option](https://www.rfc-editor.org/rfc/rfc2132#section-3.8)
with `-O dns`. The peer supplies `192.0.2.1` when the DHCP parameter
request list includes option 6. On a statically configured guest, pass
that address as the second argument to `nslookup`.

```
build/linux-app/osemu_linux \
  '--net-shell=b=/bin/busybox; $b mkdir -p /usr/bin /usr/sbin; $b --install -s; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe virtio_net; $b ip link set eth0 up; $b udhcpc -i eth0 -n -q -t 3 -O dns; $b cat /etc/resolv.conf; $b nslookup peer.osemu.test 192.0.2.1; $b ping -c 2 -W 2 peer.osemu.test; $b nslookup guest.osemu.test; $b nslookup 192.0.2.1; $b nslookup absent.osemu.test; echo NX-$?; $b ip route' \
  build/linux/initramfs-virt <build/linux/vmlinuz-virt
```

Alpine 3.22.2 wrote `nameserver 192.0.2.1` in `/etc/resolv.conf`.
The guest resolved `peer.osemu.test` to `192.0.2.1` and
`guest.osemu.test` to `192.0.2.2`. Both pings succeeded. The reverse
lookup returned `peer.osemu.test` and the absent name produced
`NXDOMAIN` and `NX-1`. The sole route was `192.0.2.0/24`. VirtIO
reported 17 transmitted frames, 14 received and zero misses.

The [cold Intel profile](#exercise-the-intel-driver) gave the same
forward lookups, ping results, NXDOMAIN and route. Its reverse query
for `192.0.2.2` returned `guest.osemu.test`. The e1000 reported 20
transmitted frames, 14 received, zero misses and zero DMA errors.

The [peer](../machines/pc/dns.omg) recognizes just those two names in
the [reserved test domain](https://www.rfc-editor.org/rfc/rfc2606#section-2)
and their reverse names. It answers A and PTR requests with a 60-second
TTL. For a known name with another type such as AAAA it returns an empty
successful answer. Unknown names always receive a local NXDOMAIN.
The peer makes no host lookups and forwards no packets.

Queries use [DNS over UDP](https://www.rfc-editor.org/rfc/rfc1035#section-4)
on port 53, one uncompressed IN question, up to 512 bytes and at most
one [EDNS version 0 record](https://www.rfc-editor.org/rfc/rfc6891#section-6).
The peer ignores malformed queries and unrecognized EDNS options. It
implements no TCP fallback, recursive resolution, DNSSEC or cache.

### Carry the lease across a cold-boot checkpoint

Prepare the [serial Alpine live ISO](reset-frame.md) and use a fresh
AHCI disk. Here the live guest already has the DHCP script's dependencies.

```
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --ram=1024 --cpu=x86-64-v2 --ahci-cd-msi --net \
  --tsc-per-pit=1024 --rtc=2026-12-28 --steps=30000000000 \
  $'--save-dialog=localhost login:\nroot\n# \nmodprobe virtio_net; ip link set eth0 up; udhcpc -i eth0 -n -q -t 3; echo DHCP-$?; ip -4 addr show dev eth0; ip route; ping -c 2 -W 2 192.0.2.1; echo PING-$?; echo LIVE-$((3*44))\nLIVE-132' \
  --sparse=64,256 --map-iso build/live-alpine.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd \
  </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/live-net.osfc 2>build/live-net.log
build/reset/osemu_reset --ram=1024 --load --steps=300000000 \
  $'--send=ip -4 addr show dev eth0; ping -c 2 -W 2 192.0.2.1; echo REPLY-$?; echo END-$((9*19))\nEND-171' \
  --map-iso build/live-alpine.iso <build/live-net.osfc
```

Linux `6.12.51-0-virt` reported `DHCP-0`, `192.0.2.2/24` and `PING-0`
before capture. After restore it still had the same address and reported
`REPLY-0` without a new DHCP request. Both runs received two replies.
The NIC counters advanced from 8 TX and 5 RX to 13 TX and 7 RX, with
zero missed replies throughout.

### Exercise the Intel driver

Use the [Alpine live image](reset-frame.md) and let it finish booting.
Its full module set includes `e1000`. The ISO's early `rdinit=/bin/sh`
shell lacks this module. The first command reads the PCI driver's sysfs
link, requests a DHCP lease and pings the isolated peer before saving.
Use the same unmodified ISO when resuming.

```
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --ram=1024 --cpu=x86-64-v2 --ahci-cd-msi --e1000 \
  --tsc-per-pit=1024 --rtc=2026-12-28 --steps=30000000000 \
  $'--save-dialog=localhost login:\nroot\n# \nmodprobe e1000; readlink /sys/class/net/eth0/device/driver; ip link; ip link set eth0 up; sleep 3; udhcpc -i eth0 -n -q -t 3; echo DHCP-$?; ip -4 addr show dev eth0; ip route; ping -c 2 -W 2 192.0.2.1; echo PING-$?; cat /proc/interrupts /proc/net/dev; echo LIVE-$((3*44))\nLIVE-132' \
  --sparse=64,256 --map-iso build/live-alpine.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd \
  </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/e1000.osfc 2>build/e1000.log
build/reset/osemu_reset --ram=1024 --load --steps=300000000 \
  $'--send=ip -4 addr show dev eth0; ping -c 2 -W 2 192.0.2.1; echo REPLY-$?; echo END-$((9*19))\nEND-171' \
  --map-iso build/live-alpine.iso <build/e1000.osfc
```

Linux bound `8086:100e` to `../../../bus/pci/drivers/e1000` and used
IRQ10. The interface received `192.0.2.2/24` with an 86,400-second lease
and both ping runs received two replies. The resumed system kept its
lease. The frame counts advanced from 11 TX / 5 RX to 13 TX / 7 RX.
Both runs reported zero missed replies, invalid DMA spans and
unsupported transmit requests.
`osfc --info` reports `network=isolated-e1000` for this profile.

To compare interrupt delivery under different CPU slice lengths,
start again at the original checkpoint. The following 20 COM1
events type `ping -c 1 192.0.2.1` and Return. Use a fresh recording path.

```
omega build --build-dir build/desktop apps/desktop/build.omg
PLAN='40000000,1000000:serial:112,1200000:serial:105,1400000:serial:110,1600000:serial:103,1800000:serial:32,2000000:serial:45,2200000:serial:99,2400000:serial:32,2600000:serial:49,2800000:serial:32,3000000:serial:49,3200000:serial:57,3400000:serial:50,3600000:serial:46,3800000:serial:48,4000000:serial:46,4200000:serial:50,4400000:serial:46,4600000:serial:49,4800000:serial:13'
build/desktop/osemu_desktop --serial --hidden --save --schedule="$PLAN" \
  --record=build/ping.osin --map-iso build/e1000.osfc build/live-alpine.iso \
  >build/e1000-live.osfc 2>build/e1000-live.log
build/desktop/osemu_desktop --hidden --save --replay=build/ping.osin \
  --map-iso build/e1000.osfc build/live-alpine.iso \
  >build/e1000-replay.osfc 2>build/e1000-replay.log
build/reset/osemu_reset --ram=1024 --load --save-at="$PLAN" \
  --map-iso build/live-alpine.iso <build/e1000.osfc \
  >build/e1000-reset.osfc 2>build/e1000-reset.log
cmp build/e1000-live.osfc build/e1000-replay.osfc
cmp build/e1000-live.osfc build/e1000-reset.osfc
```

The tested 185,518,416-byte checkpoint was captured at step
8,755,503,873. All three runs completed 40 million further attempts,
received a reply and emitted OSFC streams with the same SHA-256,
`d57a029678dfebac9d069f0e9e0e61db225557ef2ee2abb1af07202de2c2f764`.
Compare outputs from the same initial checkpoint and builds.

### DHCP behavior

The [DHCP responder](../machines/pc/dhcp.omg) uses the
[DHCPv4 message format](https://www.rfc-editor.org/rfc/rfc2131#section-4.3.1)
and [options](https://www.rfc-editor.org/rfc/rfc2132#section-9).
It offers a fixed reservation in response to DISCOVER, acknowledges
selection, reboot and renewal for that address, and echoes the
[client identifier](https://www.rfc-editor.org/rfc/rfc6842#section-3)
when supplied. A stale address hint in DISCOVER still gets the fixed
offer. A REQUEST for another address or server gets no reply.
The reservation is permanent, so the peer needs no clock or lease
database in checkpoints. It does not support relays, option overload,
dynamic pools, INFORM or boot files.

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

The direct mode requires a nonempty command and an initramfs. It cannot be
combined with a disk, checkpoint or resume option. The ordinary
`--shell` boot remains available without the NIC.

## Cold boot with a disk and network

In `osemu_reset`, place `--net` or `--e1000` after the optional CPU,
storage and boot-order selectors and before `--spcr`, VARS, clock,
step and serial options. Use
`--load` alone for a [checkpoint](../machines/cold_checkpoint/).
The image preserves the network profile, queue positions, pending
interrupts and frame counters. A guest reboot resets the NIC and
counters while retaining the adapter.

Use the [APIC-enabled Alpine ISO](../devices/fw_cfg/#check-the-pci-interrupt-route-under-linux)
and [256 GiB sparse PIIX disk](../devices/ata_stream/#cross-the-28-bit-boundary).
The first boot attaches the same disk via VirtIO. It sends two
odd-length pings and reads the disk's last sector.

```
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --ram=4096 --virtio-blk --net \
  '--save-shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe virtio_blk; $b modprobe virtio_net; $b ip link set eth0 up; $b ip addr add 192.0.2.2/24 dev eth0; $b ping -c 2 -W 2 -s 57 192.0.2.1; echo PING-$?; $b cat /proc/net/arp /proc/net/dev /proc/interrupts; $b dd if=/dev/vda bs=512 skip=536870911 count=1 | $b hexdump -C' \
  --sparse=256,4 --cdrom build/apic.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd build/piix.osad \
  </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/net.osfc 2>build/net-save.log
```

OVMF and Alpine found both PCI functions. Linux assigned Ethernet to
IRQ10, block to IRQ11 and all three queues above 4 GiB. RX used page
frame `0x100b1e`, TX used `0x101158` and block used `0x100a80`.
The guest saw `PING-0`, the peer's MAC address and `LBA-48` on disk.
The first checkpoint held 230,846,640 bytes.

Now send full-MTU packets, write the disk and save again. Finally
drop the guest page cache, verify the write and shut down.

```
build/reset/osemu_reset --ram=4096 --load \
  '--save-shell=$b ping -c 2 -W 2 -s 1472 192.0.2.1; echo LARGE-$?; echo NET-$((8*9)) | $b dd of=/dev/vda bs=512 seek=268435455; $b sync; $b cat /proc/net/dev /proc/interrupts' \
  --cdrom build/apic.iso <build/net.osfc >build/net-next.osfc 2>build/net-next.log
build/reset/osemu_reset --ram=4096 --load \
  '--shell=echo 3 > /proc/sys/vm/drop_caches; $b dd if=/dev/vda bs=512 skip=268435455 count=1 | $b hexdump -C; $b ping -c 1 -W 2 192.0.2.1; echo FINAL-$?; $b cat /proc/interrupts; $b poweroff -fn' \
  --cdrom build/apic.iso <build/net-next.osfc
```

Two independent continuations from the first checkpoint produced
identical 230,916,280-byte images with SHA-256
`397b440476fa91b92e94f45aecb5bb76a594f40f28785dfeb550469802be4c80`.
The guest reported `LARGE-0` and `FINAL-0`, read back `NET-72` and
powered off through ACPI. All five pings succeeded. The NIC counted
12 TX, 6 RX and zero missed frames. Linux counted 12 interrupts
on IRQ10 and 5 on IRQ11.

## Tests

```
omega build --compare-tests devices/virtio_net/build.omg
omega build --compare-tests machines/pc/build.omg
omega build --compare-tests machines/cold_checkpoint/build.omg
omega build --compare-tests devices/fw_cfg/build.omg
omega build --compare-tests firmware/linux/build.omg
```

The PC tests probe PCI using guest instructions, send an ARP request
through the emulated queues and check the IRQ10 line through ISR
acknowledgment. They also exercise odd-length ICMP payloads, padding,
incorrect checksums, truncated datagrams, fragments and missing RX
buffers. DNS coverage includes DHCP option selection, mixed-case A
queries, PTR, AAAA, NXDOMAIN, short reply buffers and malformed EDNS.
