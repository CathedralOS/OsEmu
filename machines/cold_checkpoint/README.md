# Checkpoint an x86 firmware boot

The Omega reset runner saves a running machine after the reset CPU has
handed execution to the long-mode core. OSFC v1 supports 64 through
4096 MiB of RAM, the reset runner's 16 MiB VGA card and an optional PIIX
optical drive. Use the same OsEmu and Silicon builds when comparing runs.
The guest sees no special save or resume instructions.

The checkpoint contains RAM, video memory, firmware CODE and writable VARS.
Keep it private. The ISO is external. Supply the same image at restore.
FNV-1a checksums detect accidental damage or mismatched media and provide
no authentication. Load only trusted files.

## Reproduce

Use the [Alpine serial ISO](../../docs/reset-frame.md#boot-the-alpine-initramfs-on-the-serial-console)
with `noapic nosmp` removed as in the [I/O APIC lab](../../devices/fw_cfg/#check-the-pci-interrupt-route-under-linux).
Save it as `build/apic.iso`. These examples use the paired Homebrew
QEMU firmware images. Run from the OsEmu root.

```
omega build --compare-tests machines/cold_checkpoint/build.omg
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --ram=512 --tsc-per-pit=128 --save-at=1050000003 --cdrom build/apic.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/boot.osfc 2>build/boot.log
build/reset/osemu_reset --ram=512 --load --save-at=50000008 --cdrom build/apic.iso <build/boot.osfc >build/next.osfc 2>build/next.log
build/reset/osemu_reset --ram=512 --load --steps=5000000000 '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; echo RESUME-$((7*6)); $b poweroff -fn' --cdrom build/apic.iso <build/next.osfc
```

`--save-at=N` counts **additional execution attempts** from the start
of this invocation. Repeated string operations may stop between elements.
The recorded step is cumulative. Use `--save-at` in place of `--steps`,
serial input or a frame schedule. It sends the binary image to stdout and
all guest text to stderr. Keep the image only for exit status zero.
A stop before the requested step or before long mode returns status 2.

`--load` follows the RAM option and takes the checkpoint on stdin.
It restores the PIT ratio and clock phase. The caller can choose a fresh
`--shell`, `--dialog` or `--frame` plan. Host input schedules, pending
prompt matches and output destinations are outside the record. Time
offsets in a new plan are relative to the resume point.

The test above reached `RESUME-42` and powered off through ACPI S5
after 0x98bb0ee3 retired instructions. A separate `--load --frame=1`
from the first checkpoint produced a 1280×800 PPM. Restoring with
another Alpine ISO of the same length returned status 2.

For an independent comparison, start again at the reset vector.

```
build/reset/osemu_reset --ram=512 --tsc-per-pit=128 --save-at=1100000011 --cdrom build/apic.iso /opt/homebrew/share/qemu/edk2-i386-vars.fd </opt/homebrew/share/qemu/edk2-x86_64-code.fd >build/full.osfc 2>build/full.log
cmp build/full.osfc build/next.osfc
```

The two 86,223,208-byte images matched byte for byte. A second comparison
continued the resumed machine by 1,050,000,020 more steps into the
Linux kernel. Both runs at step 2,150,000,031 produced identical
141,208,600-byte images with SHA-256
`e75c03058dcd39561f375d39b65f81fee70b829655c2f43a4bad2066648c24ff`.
A separate 4 GiB
[high-memory ROM test](../../devices/fw_cfg/#high-memory) saved at step
38,119 with `--tsc-per-pit=1024`. Restoring its 133,448-byte checkpoint
emitted `B` and retired 0x4000037 instructions before the debug exit.

## Record layout

Integers are little endian. The 128-byte header contains the checksum
over bytes 8 through EOF, magic and version, absolute step, backing
sizes, ISO fingerprint, RAM payload size, fw_cfg cursor, PIT state,
flash command and pending device synchronization. Records follow in
this order.

| Bytes | Contents |
| ---: | --- |
| 2048 | Silicon x86 processor and TLB |
| 688 | [Port devices and chipset](../../devices/CHECKPOINT.md) |
| 304 | Local APIC and I/O APIC including timer divider, pins and remote IRR |
| 1144 | VGA PCI, DISPI and legacy registers, latches and palette |
| 2048 | [OSST storage controllers](../../devices/storage_state/) |
| Variable | Firmware CODE, then VARS, then sparse RAM and VRAM page streams |

The next active slice recomputes the fetch aperture, A20 and PAM
mapping. Decoded host cache entries are never deserialized. Restore
checks all page streams and device candidates before publishing state.
The OSST codec supports additional disk topologies independently.
The runner currently rejects hard disks and AHCI for OSFC saves.
