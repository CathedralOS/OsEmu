# x86 firmware configuration

`fw_cfg.reset(memory_mib)` creates a read-only, single-CPU device for a
headless PC. The caller supplies the same RAM size used by the board.
The device refuses accesses for zero memory or a size above 4075 MiB
to leave a PCI MMIO window below the I/O APIC. The cold machine uses
`split_ram(memory_mib)` to cap low RAM at 3072 MiB and to describe
any remaining RAM above the PCI hole.

Write a 16-bit selector to port 510h and read successive bytes from 511h.
Reselecting restarts the stream. Absent items and reads beyond the end
return zero. Data writes are ignored. Wrong widths, reads from the selector
and DMA ports remain unhandled. The feature bitmap advertises only
programmed I/O.

| Selector | Contents |
| --- | --- |
| 0000h | Four-byte `QEMU` protocol signature |
| 0001h | Revision 1 |
| 0003h | RAM size in bytes |
| 0004h | Headless flag |
| 0005h, 000Fh | Boot CPU count and APIC ID limit, both 1 by default or 2 for dual-core |
| 0019h | Big-endian count and six 64-byte file records, seven with explicit boot order |
| 0020h | `etc/e820`, two or three packed little-endian address ranges |
| 0021h | `etc/acpi/tables`, 1,032 bytes by default or 1,048 for dual-core |
| 0022h | `etc/table-loader`, fifteen 128-byte linker commands |
| 0023h | `etc/acpi/rsdp`, 20-byte revision 0 root pointer |
| 0024h | `etc/smbios/smbios-anchor`, 24-byte SMBIOS 3.0 entry point |
| 0025h | `etc/smbios/smbios-tables`, 309 or 342 bytes of structures |
| 0026h | Optional `bootorder` with two paths in priority order |

The first E820 range describes low RAM starting at address zero.
The second reserves the top 8 MiB below 4 GiB for flash. The optional
third describes RAM starting at 4 GiB. This is the
firmware input map. OVMF derives low memory from the contiguous run at
zero and makes its own reservations for the legacy window and loaded
images. See the [fw_cfg specification](https://www.qemu.org/docs/master/specs/fw_cfg.html)
and [OVMF low-memory detection](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/PlatformInitLib/MemDetect.c#L163-L186).

## Advertise COM1 for serial console redirection

Set `device.spcr = true` before the first firmware read to supply a
revision 4 [Microsoft SPCR](https://learn.microsoft.com/en-us/windows-hardware/drivers/bringup/serial-port-console-redirection-table).
The 16550 uses I/O ports starting at 3F8h, IRQ4 on the 8259 pair and
GSI 4 on the I/O APIC. The table specifies 115200 baud, 8N1, VT-UTF8
and no flow control. Its namespace path resolves to the existing
`\_SB.PCI0.ISA0.COM1` in the DSDT.

The optional 108 bytes follow the HPET table. The RSDT expands backwards
by four bytes, ending at the same offset as before. The linker stream
gains one relocation and one checksum record. With the option disabled
the firmware receives the original streams. The table advertises a
console to guests that support it. Guest settings still control whether
serial redirection is enabled.

In `osemu_reset`, add `--spcr` after the optional `--net` and before
VARS output or clock options. In the desktop app use `--boot --spcr`.
On resume omit the option. `osfc --info` prints `spcr=1` for a saved
machine that includes the table.

To read back the linked table in Linux, use the [Alpine APIC ISO](#verify-both-cores-under-alpine-linux)
and OVMF pair below.

```
build/reset/osemu_reset --ram=512 --cpu=x86-64-v2 --ahci-cd-msi --net --spcr \
  --smp=2 --tablet --usb-kbd --progress --steps=12000000000 \
  '--save-shell=b=/bin/busybox; $b mkdir -p /sys /proc; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b hexdump -C /sys/firmware/acpi/tables/SPCR; $b cat /sys/devices/system/cpu/online; $b cat /proc/tty/driver/serial; echo TABLE-$((7*6))' \
  --sparse=64,128 --map-iso build/apic.iso "$VARS" <"$CODE" >build/spcr.osfc 2>build/spcr.log
build/reset/osemu_reset --ram=512 --load --steps=100000000 \
  '--shell=$b cksum /sys/firmware/acpi/tables/SPCR; echo RESUMED-$((6*11))' \
  --map-iso build/apic.iso <build/spcr.osfc
```

Linux reported `ACPI: SPCR: console: uart,io,0x3f8,115200`, CPUs `0-1`
and a 16550A on IRQ4. The resumed guest reported checksum 1197070233
for the 108-byte table. The desktop and reset runners produced identical
checkpoints at 1,300,000,000 steps on this hardware. Windows EMS still
needs a Windows guest test.

For an independent discovery check, replace just the GRUB configuration
on the Alpine virt ISO as in the [serial boot lab](../../docs/reset-frame.md).

```
linux /boot/vmlinuz-virt earlycon nokaslr rdinit=/bin/sh
initrd /boot/initramfs-virt
boot
```

Run the following with the resulting ISO. Linux printed the expected
marker without an explicit console address. This checks
[early console discovery](https://docs.kernel.org/admin-guide/kernel-parameters.html)
before the transition to a full console driver.

```
build/reset/osemu_reset --ram=512 --spcr --steps=5000000000 \
  '--dialog=ACPI: SPCR: console: uart,io,0x3f8,115200' \
  --map-iso build/early.iso "$VARS" <"$CODE"
```

## Describe the Windows PM timer

Add `--waet` on a fresh boot, after optional `--spcr` and before
clock or VARS output options. The desktop also accepts `--boot --waet`.
The Windows ACPI Emulated Devices Table follows [QEMU's
build_waet](https://qemu.googlesource.com/qemu/+/cd5a79dc98e3087e7658e643bdbbb0baec77ac8a/hw/i386/acpi-build.c#1638).
Its revision is 1 and its flags word is 2. A single 32-bit port
read returns the [chipset](../chipset.omg)'s complete 24-bit PM
timer. The RTC still requires software to read register C to
acknowledge interrupts, so bit 0 stays clear.

The 40-byte WAET follows HPET and optional SPCR. It adds one
RSDT pointer and two loader records for relocation and checksum.
With WAET enabled the MADT starts at 312 instead of 320, leaving
space for all five pointers with two CPUs and both optional tables.
Without the flag, existing firmware layouts are unchanged.

For a guest check, use the same [Alpine APIC ISO](#verify-both-cores-under-alpine-linux)
and firmware as the serial table test.

```
build/reset/osemu_reset --ram=512 --cpu=x86-64-v2 --ahci-cd-msi --net --spcr --waet \
  --smp=2 --tablet --usb-kbd --progress --steps=12000000000 \
  '--save-shell=b=/bin/busybox; $b mkdir -p /sys /proc; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b hexdump -C /sys/firmware/acpi/tables/WAET; $b cksum /sys/firmware/acpi/tables/SPCR; $b cat /sys/devices/system/cpu/online; echo WIN-$((7*6))' \
  --sparse=64,128 --map-iso build/apic.iso "$VARS" <"$CODE" >build/waet.osfc 2>build/waet.log
build/reset/osemu_reset --ram=512 --load --steps=200000000 \
  '--shell=$b cksum /sys/firmware/acpi/tables/WAET; $b cat /sys/devices/system/cpu/online; echo RESUMED-$((6*11))' \
  --map-iso build/apic.iso <build/waet.osfc
```

OVMF installed the table. Linux read flags `02 00 00 00`, reported
CPUs `0-1` and preserved the SPCR checksum. After restore, `cksum`
reported `698612837 40` for WAET. Windows behavior remains untested.

## Describe two cores

Set `device.dual = true` after `reset` or `split_ram` and before
firmware reads the device. Keep this topology fixed across resets
and restores. Only enable it on a board with matching processor,
interrupt delivery and CPUID support. The flag changes firmware data
and leaves processor startup and scheduling to the board.

The dual-core profile describes one socket with two enabled cores and
one thread per core. Both SMBIOS type 4 count fields and their extended
versions report two cores, two enabled cores and two threads. The
processor ID has EAX 600h and EDX 17898B7Dh. The single-core EDX
value is 07898B7Dh. Both advertise debug extensions in bit 2 and
CLFLUSH in bit 19. CPUID leaf 1 reports a 64-byte line. Resuming
an earlier checkpoint preserves its existing firmware tables in RAM
even when CPUID reports new features. The MADT has two enabled
local APIC entries with IDs 0 and 1, corresponding to AML processors
`CPU0` and `CPU1`. The I/O APIC ID is 2. The HPET table moves from
3D0h to 3E0h to leave space for the longer DSDT with a NIC. Its MMIO
address remains FED00000h. The tests read both profiles through the
selector and data ports, apply relocations and verify table checksums
with and without the extra interrupt route.

### Verify both cores under Alpine Linux

Build the [reset runner](../../docs/smp.md) and use the
[APIC ISO](#check-the-pci-interrupt-route-under-linux) with the
unmodified OVMF pair from Homebrew QEMU 11.0.2. The reference image
was Alpine virt 3.22.2 x86-64 with only the GRUB configuration
replaced. Its SHA-256 after patching was
`e1e58e47a424fd535abfd2132f8081bbebf05cec3dcdfa7cc3128924869443dd`.

```
FW=/opt/homebrew/share/qemu
CODE="$FW/edk2-x86_64-code.fd"
VARS="$FW/edk2-i386-vars.fd"
build/reset/osemu_reset --ram=512 --cpu=x86-64-v2 --smp=2 --progress \
  --steps=14000000000 \
  '--shell=b=/bin/busybox; $b mkdir -p /proc /sys; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b cat /sys/devices/system/cpu/online; $b grep -E "processor|physical id|core id|apicid|cpu cores|siblings" /proc/cpuinfo; $b grep -E "CPU0|LOC|RES|CAL" /proc/interrupts; echo SMP-$((6*7))' \
  --cdrom build/apic.iso "$VARS" < "$CODE" > build/smp.serial 2> build/smp.log
```

On macOS arm64 with Silicon `e6810ac`, OVMF found two processors.
After firmware startup Linux 6.12.51-0-virt sent a new startup IPI
to 99000h and reported `smp: Brought up 1 node, 2 CPUs`. The guest
shell printed `0-1` for online CPUs. Both processors reported physical
ID 0, two siblings and two cores. Processor 0 had core and APIC IDs 0,
and processor 1 had core and APIC IDs 1. The runner returned 0 after
`SMP-42` and the next shell prompt. This is an initramfs boot.
Two cold boots produced byte-identical 21,269-byte serial transcripts
and 114,321-byte diagnostic logs, ending at step `0x9e8898e7` with
`0x21c5e5ac` steps on AP1.

For a comparison, use a private copy of VARS and paste the command
after `--shell=` into the serial guest shell without the outer quotes.
Run `/bin/busybox reboot -f` in the guest to finish.

```
cp "$VARS" build/smp-vars.fd
qemu-system-x86_64 -machine pc -cpu Haswell -accel tcg,thread=single \
  -m 512M -smp 2,sockets=1,cores=2,threads=1 -display none -net none \
  -no-reboot -monitor none -serial stdio \
  -drive if=pflash,format=raw,readonly=on,file="$CODE" \
  -drive if=pflash,format=raw,file=build/smp-vars.fd \
  -drive media=cdrom,format=raw,file=build/apic.iso,if=ide,index=2
```

The CPU topology matched. Check for activity on **both** cores in
`/proc/interrupts`. The values below depend on guest timing.

| Interrupt | OsEmu CPU0 | OsEmu CPU1 | QEMU CPU0 | QEMU CPU1 |
| --- | ---: | ---: | ---: | ---: |
| Local timer | 4,707 | 8,236 | 1,565 | 1,441 |
| Rescheduling | 60 | 42 | 97 | 39 |
| Function call | 1,248 | 567 | 214 | 207 |

Linux saw I/O APIC ID 2 in OsEmu and 0 in QEMU. On OsEmu the initial
fast TSC calibration failed, then the kernel refined its estimate to
76.363 MHz and selected the TSC clock source. The PCI bridge reported
no extended MMCONFIG access.

## Choose the disk or CD for a cold boot

When both a primary disk and CD are attached, the reset runner accepts
one of the following options after the controller and before `--net`
or the run options. Omission preserves the normal firmware policy.

| Option | Initial preference | Preference after a guest reset |
| --- | --- | --- |
| `--boot=cd` | CD, disk | CD, disk |
| `--boot=disk` | Disk, CD | Disk, CD |
| `--boot=cd-once` | CD, disk | Disk, CD |

Each path names the actual device on the board. The file follows
[QEMU's boot list encoding](https://github.com/qemu/qemu/blob/master/system/bootdevice.c)
and [OVMF's OpenFirmware path translation](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/QemuBootOrderLib/QemuBootOrderLib.c).
PIIX uses primary and secondary masters on 00:01.1. AHCI uses ports
0 and 1 on 00:03.0. When only the primary moves to AHCI, VirtIO
or [NVMe](../nvme/), the optical path still addresses the PIIX
secondary master. The NVMe path uses [QEMU's namespace suffix](https://github.com/qemu/qemu/blob/master/hw/nvme/ctrl.c)
and [PCI address encoding](https://github.com/qemu/qemu/blob/master/hw/pci/pci.c).
OVMF
translates the paths to EFI boot options and may update private VARS.
Firmware that ignores this file chooses its own order.

Use `--reboot` to follow a guest reset in the same run. The
[cold checkpoint](../../machines/cold_checkpoint/) preserves the
current preference and any in-progress file read. Omit `--boot` on
`--load`. Restoring a checkpoint does not itself consume the one-time
preference. OSFC byte 90 stores the policy in the low two bits and
the device pair in bits 2 through 4. A zero byte preserves the original
six-file directory. The reader rejects inconsistent paths and media.

To exercise two operating systems, prepare the
[APIC Alpine CD](#check-the-pci-interrupt-route-under-linux) as
`build/apic.iso`, and the [Cathedral ESP](../../tools/esp/) without a
user bundle as `build/cathedral.raw`. Use a fresh VARS template.

```
omega build --build-dir build/reset apps/reset/build.omg
FW=/opt/homebrew/share/qemu
CODE="$FW/edk2-x86_64-code.fd"
VARS="$FW/edk2-i386-vars.fd"
build/reset/osemu_reset --ram=512 --cpu=x86-64-v2 --ahci-cd-msi \
  --boot=cd-once --rtc=2026-12-29 --reboot --steps=7000000000 \
  $'--dialog=~ # \n/bin/busybox reboot -fn\nRing-3 fault ok' \
  --cdrom build/apic.iso "$VARS" build/cathedral.raw \
  < "$CODE" > build/cycle.serial 2> build/cycle.log
```

On Homebrew QEMU 11.0.2 firmware, OVMF started Boot0001 on SATA port 1.
Linux entered the initramfs shell and requested a reset at step
`0x9c2f32bf`. The second firmware pass selected Boot0002 on SATA port
0 and Cathedral reached `Ring-3 fault ok`. The runner exited zero.
A separate PIIX DMA run with `--boot=disk` saved at 600,000,000
steps and resumed with the same CD. It reached the same Cathedral
marker through the PIIX primary master.

The CD remains available to the next operating system. The GRUB
binary used in the [Alpine disk installation](../../docs/alpine-disk.md)
searched for the original ISO label even after OVMF selected the
hard disk. With the matching CD still mounted it ran the CD's GRUB
configuration. For an independent disk boot, omit the CD on a fresh
run or [open the tray](../../tools/change-disc/) on an idle checkpoint.

## SMBIOS inventory

The [version detector](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/SmbiosVersionLib/DetectSmbiosVersionLib.c)
checks the anchor against the table size.
[OVMF](https://github.com/tianocore/edk2/blob/master/OvmfPkg/SmbiosPlatformDxe/SmbiosPlatformDxe.c)
installs the structures, adds its own BIOS record and publishes the
final addresses. The [wire layouts](https://github.com/qemu/qemu/blob/master/include/hw/firmware/smbios.h)
describe a single virtual PC with no assigned serial number or UUID.

| Type | Contents |
| --- | --- |
| 1, 2, 3 | CathedralOS OsEmu PC, i440FX board and desktop enclosure |
| 4 | One socket, one thread per core, matching the CPU signature and APIC feature bits |
| 16, 17 | One populated slot, 16 GiB maximum, configured MiB installed |
| 19 | One inclusive KiB range per RAM bank, excluding the PCI hole |
| 127 | End of the input structures |

With the [APIC ISO](#check-the-pci-interrupt-route-under-linux) as
`$ISO`, verify the final inventory inside the guest.

```
build/reset/osemu_reset --ram=4096 --ahci-cd \
  '--shell=b=/bin/busybox; $b mount -t sysfs sysfs /sys; $b cat /sys/class/dmi/id/sys_vendor /sys/class/dmi/id/product_name /sys/class/dmi/id/board_name; $b hexdump -C /sys/firmware/dmi/tables/DMI' \
  --cdrom "$ISO" "$VARS" < "$CODE"
```

Linux reported `SMBIOS 3.0.0 present`, `CathedralOS OsEmu PC/i440FX`
and one of one slots populated. The 423-byte DMI table contained both
type 19 records with KiB ranges 0–0x2FFFFF and 0x400000–0x4FFFFF,
followed by the EDK II BIOS record and the end marker.

## High memory

The reset runner accepts 64 to 16384 MiB. Above 3072 MiB the E820
file grows from 40 to 60 bytes. Selector 3 gives total RAM. CMOS
34h and 35h describe low memory above 16 MiB. Bytes 5Bh through
5Dh give the size of the high bank in 64 KiB units. Only the low
bank bounds the 32-bit PCI resource window in ACPI.

The [physical bus](../../machines/pc/physical.omg) packs both banks
into one allocation. It validates the full access before translating
high guest addresses into backing offsets. The PCI hole never aliases
the high bank. The following Omega ROM maps the first and last words
of the 1 GiB high bank and checks both against a low-memory control.

```
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --high-ram > build/high.rom
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --ram=4096 < build/high.rom
qemu-system-x86_64 -machine pc,max-ram-below-4g=3G -accel tcg -cpu max \
  -smp 1 -m 4096M -nodefaults -monitor none -display none -serial stdio \
  -no-reboot -bios build/high.rom -device isa-debug-exit,iobase=0xf4,iosize=4
```

Both emitted `H` and wrote 10h to the debug-exit port. OsEmu exited
0 and QEMU exited 33. At 4095 MiB OsEmu stopped with a bus fault
at 0x13FFFFFFC. The [Alpine serial ISO](../../docs/reset-frame.md#boot-the-alpine-initramfs-on-the-serial-console)
with `--ram=4096` booted through OVMF and GRUB. Linux reported
`MemTotal: 4017724 kB` and `100000000-13fffffff : System RAM`
in /proc/iomem.

### Executing from high memory

The cold CPU can fetch and load a complete qword from either bank in
a single instruction window. The PCI hole is rejected on every such
access. Moving a VGA BAR over low RAM clips the window at the BAR.
Port writes end the current slice before any further cached access.

The second Omega fixture copies a 34-byte loop to physical 4 GiB and
reads the end of the high bank 16,777,216 times. It verifies the sum
and then emits `B`. Use the same QEMU invocation as above with the new
ROM. The CPU needs the full 4 GiB for this address map.

```
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --high-cpu > build/bank.rom
build/reset/osemu_reset --ram=4096 < build/bank.rom
```

QEMU returned 33 and OsEmu returned 0 at retirement count 0x4000037.
At 4095 MiB the first high-data store faulted at 0x13FFFFFF8. In a
local before-and-after run the loop used 8.68 and 1.08 seconds of host
CPU time respectively. A 4 GiB Alpine SATA boot to 3.1 billion attempts
used 112.20 and 99.93 CPU seconds. Both Alpine runs emitted identical
serial bytes, stopped at RIP 0xFFFFFFFF811767C4 and retired 0xB03B3CAA
instructions. These measurements are specific to the test host.

## Cold firmware ACPI

The default profile matches the single-processor cold PC. The i440FX
tables use 32-bit physical pointers plus the revision 3 FADT's 64-bit
X_DSDT. Each pointer starts as an offset in
`etc/acpi/tables`. Firmware allocates that file on a 64-byte boundary below
4 GiB and the root pointer on a 16-byte boundary in the F segment. The
linker adds the table base to each pointer, then sets the checksums. A raw
file dump therefore needs relocation before its checksum can be verified.
See the [QEMU loader records](https://github.com/qemu/qemu/blob/master/hw/acpi/bios-linker-loader.c)
and [OVMF ACPI installation](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/AcpiPlatformLib/QemuFwCfgAcpi.c).
OVMF discovers tables from the pointer targets and builds its own root tables.

| Offset | Structure | Guest-visible contents |
| --- | --- | --- |
| 000h | FACS | 64-byte control structure without a checksum |
| 040h | FADT (`FACP`) | SCI 9, PM1 events at B000h, control at B004h, 24-bit timer at B008h and reset at CF9h |
| 140h | MADT (`APIC`) | Local APIC 0 at FEE00000h, I/O APIC 0 at FEC00000h, legacy PIC pair |
| 1A0h | RSDT | Pointers to FADT, MADT and HPET |
| 1D0h | DSDT | Processor 0, PCI bus 0, PCI root windows, ISA bridge, slot 3 and optional slot 4 INTA, PIIX4 PM at 00:01.3, root `_S5` and `\_SB.HPET` |
| 3D0h | HPET | Timer block 0 at FED00000h with a minimum periodic interval of 128 ticks |

The [FADT](https://uefi.org/specs/ACPI/6.5/05_ACPI_Software_Programming_Model.html#fixed-acpi-description-table-fadt)
supplies both legacy and extended power register addresses, advertises
the i8042 and reports the RTC century at CMOS index 32h. The reset
register takes byte 06h. On an OVMF boot Alpine installed a 244-byte
revision 3 FACP. Its sysfs dump showed both DSDT fields pointing to
0x1fb7c000, the CF9h byte register and the matching PM I/O addresses.
After OSFC restore, BusyBox `reboot -fn` produced a machine reset
event. This check did not identify which Linux reset method fired.

The ACPI namespace describes the timer as `\_SB.HPET` with hardware
ID `PNP0103`. Its `_UID` matches timer block 0. The `_CRS` buffer
contains one writable fixed memory range, FED00000h–FED003FFh.
The timer leaves the PIT and RTC in place, so firmware assigns it
no legacy IRQs. Guests can route comparators through the I/O APIC.
See [IA-PC HPET 1.0a section 3.2.5](https://www.intel.com/content/dam/www/public/us/en/documents/technical-specifications/software-developers-hpet-spec-1-0a.pdf#page=32).

The [HPET table](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/IndustryStandard/HighPrecisionEventTimerTable.h)
uses the [timer device](../hpet/)'s block ID and base address. Alpine
found ID 80862201h and registered the clocksource. In a shell with
procfs and sysfs mounted, select it with the following commands.

```
c=/sys/devices/system/clocksource/clocksource0
cat "$c/available_clocksource"
echo hpet > "$c/current_clocksource"
cat "$c/current_clocksource"
```

With 512 MiB, x86-64-v2, AHCI optical MSI and 1024 CPU clocks per PIT
clock, the guest still reported `hpet` after OSFC restore. A one-second
sleep advanced /proc/uptime from 0.81 to 1.82 seconds.

With the two-core SPCR command above, Alpine 3.22.2 also exposed
`/sys/bus/acpi/devices/PNP0103:00`. The `path` and `uid` files
returned `\_SB_.HPET` and `0`. Linux listed `fed00000-fed003ff` for
HPET 0 in `/proc/iomem`. Selecting `hpet` before saving and then
restoring a 161,380,256-byte OSFC kept it active. The guest clock
advanced from 12.73 to 13.77 seconds over `sleep 1`. Guest `cksum`
values matched across restore for the 537-byte DSDT, 56-byte HPET
and 108-byte SPCR.

Under PCI0, ISA0 names the bridge at 00:01.0. Its children use
[I/O and IRQ resource descriptors](https://uefi.org/specs/ACPI/6.5/06_Device_Configuration.html#small-resource-data-types).
The keyboard owns the two shared controller ports. The mouse declares
only its interrupt. Compare QEMU's [i8042](https://github.com/qemu/qemu/blob/master/hw/input/pckbd.c),
[serial](https://github.com/qemu/qemu/blob/master/hw/char/serial-isa.c) and
[RTC](https://github.com/qemu/qemu/blob/master/hw/rtc/mc146818rtc.c) declarations.

| Device | Hardware ID | Ports | IRQ |
| --- | --- | --- | --- |
| KBD | PNP0303 | 60h and 64h | 1 |
| MOU | PNP0F13 | Shared with KBD | 12 |
| COM1 | PNP0501 | 3F8h–3FFh | 4 |
| RTC | PNP0B00 | 70h–71h | 8 |

On an Alpine cold boot with I/O APIC routing, Linux enumerated all
four IDs under `/sys/bus/acpi/devices`. The serial log identified
the controller by both PNP IDs and registered ttyS0 and rtc0. The guest
reported interrupts on both i8042 lines and COM1. A data read drops the
I/O APIC input before a queued byte can assert it again. Without that
edge the keyboard probe blocked shutdown in `wait_for_device_probe`.
With it, Alpine registered the translated set 2 keyboard and powered
off through S5. Windows enumeration is still unverified.

PCI0.`_CRS` uses fixed [address descriptors](https://uefi.org/specs/ACPI/6.5/06_Device_Configuration.html#address-space-resource-descriptors)
for buses 00–FF, the I/O space outside CF8–CFF, the legacy VGA window
and a 32-bit PCI memory window. That last window starts at the larger
of 2 GiB and the end of low RAM. It stops immediately below FEC00000h.
Without these windows Linux refused the fixed IDE ports. With them the
Alpine serial disc, 2048 MiB of RAM and a 64 GiB sparse disk booted
without a `pci=nocrs` override. Linux discovered both IDE channels and
read back a marker from LBA 134217727.

The PCI root's [`_PRT`](https://uefi.org/specs/ACPI/6.5/06_Device_Configuration.html#prt-pci-routing-table)
routes INTA on slot 3 to GSI 11. This fixed connection applies to
all functions in the slot. The [SATA controller](../ahci/) uses it at
`00:03.0` on `--ahci` boots. The [VirtIO block device](../virtio_blk/)
uses the same slot on `--virtio-blk` boots. The slot stays empty on
the PIIX-only profile.

With [`--net`](../../docs/net.md#cold-boot-with-a-disk-and-network),
the DSDT grows from 499 to 511 bytes to route slot 4 INTA to GSI 10.
The loader checksums the longer DSDT. All table offsets and file sizes
stay fixed. Omitting the option preserves the original table stream.

With the [UHCI tablet](../uhci/), PCI slot 1 INTD routes to GSI 5.
That option adds 13 bytes to the DSDT and moves HPET another 16 bytes,
independently of the second processor and network options. Together,
these options give a 537-byte DSDT and 1,064 bytes in `etc/acpi/tables`
before the optional 108-byte SPCR.
Alpine bound `uhci_hcd` on 00:01.2 and reported line 5 as IO-APIC
fasteoi. Firmware loader tests relocate and verify checksums for both
the tablet alone and the combined profile.

With [HD Audio](../hda/) or [AC’97](../ac97/), slot 5 INTA routes
to GSI 7. The route
adds 12 bytes to the DSDT and moves HPET and the optional SPCR another
16 bytes. With dual CPUs, networking, USB and audio the DSDT occupies
549 bytes. The complete table file with SPCR occupies 1,188 bytes.
Linux 6.12.51 reported IO-APIC 7-fasteoi for `snd_hda_intel`.

The PIT uses GSI 2 for ISA IRQ0. IRQ9 uses GSI 9 with active-high level
triggering. The PM ports assume the
[OVMF PIIX4 base](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Include/OvmfPlatforms.h)
and [timer initialization](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/AcpiTimerLib/BaseAcpiTimerLib.c).
The board owns PCI decode and SCI enable. The table set has no SMI command
port, suspend or hibernation states, hotplug, or PCI interrupt link devices.

### Power requests

The root [soft-off package](https://github.com/qemu/qemu/blob/master/hw/i386/acpi-build.c)
selects sleep type zero. A write to the enabled PM1 control block
with [SLP_EN](https://uefi.org/specs/ACPI/6.5/04_ACPI_Hardware_Specification.html)
set and that type selected produces `Event::PowerOff`. The strobe
reads back as zero. Both byte lanes, word writes and dword writes
respect the active PM base. The [PIIX reset control](https://github.com/qemu/qemu/blob/master/hw/isa/piix.c)
at CF9h stores the system reset type on bit 1 and requests reset on
bit 2. A dword PCI configuration address write at CF8h has no reset
side effect. The host stops at a reset request and can save the
[writable images](../../firmware/flash/#save-variables-with-a-disk)
for a new invocation.

To test shutdown with the [Alpine serial image](../../docs/reset-frame.md#boot-the-alpine-initramfs-on-the-serial-console)
as `$ISO`, use fresh output paths and a disposable blank disk.

```
build/reset/osemu_reset --ram=512 --vars-out=build/off.fd --steps=3000000000 \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; echo STOP-$((7*6)); $b poweroff -fn' \
  --sparse=64,128 --disk-out=build/off.osad --cdrom "$ISO" "$VARS" < "$CODE"
```

Alpine reported S0 and S5, printed `STOP-42` and `reboot: Power down`.
The runner observed the hardware request, reported `ACPI power off`,
returned 0 and saved a 540,672-byte store and 2,048-byte blank OSAD.
A separate dialog run requiring a final unmatched string returned 1
at power-off. The BusyBox `-n` option skips synchronization. Use this
probe only on disposable media.

Run `omega build --compare-tests devices/fw_cfg/build.omg` from OsEmu.
The ACPI tests read the port streams, apply the linker commands at several
allocation addresses and validate the resulting pointers, headers, checksums,
processor identity, PM registers, PCI route and interrupt overrides. This is a device
test and does not itself run OVMF.

## Check the PCI interrupt route under Linux

Use the [Alpine serial ISO recipe](../../docs/reset-frame.md#boot-the-alpine-initramfs-on-the-serial-console),
removing `noapic nosmp` from the GRUB command line before patching
the image. Save the result as `build/apic.iso`. Use the
[exported SATA disk](../ahci/#restore-with-64-bit-dma) with its
last-sector marker, the OVMF firmware pair and the reset runner.

```
build/reset/osemu_reset --ram=4096 --ahci \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b dd if=/dev/sda bs=512 skip=134217727 count=1 | $b hexdump -C; $b cat /proc/interrupts; $b cat /sys/devices/system/clocksource/clocksource0/current_clocksource' \
  --sparse=64,256 --cdrom build/apic.iso "$VARS" build/sata.osad \
  < "$CODE" > build/apic.serial 2> build/apic.log
```

Under Alpine 3.22.2, Linux used ACPI for routing and reported the
following interrupts after reading `SATA-COLD` from the disk.

```text
  0:       1206   IO-APIC   2-edge      timer
 11:          5   IO-APIC  11-fasteoi   ahci[0000:00:03.0]
 15:         17   IO-APIC  15-edge      ata_piix
```

The AHCI log showed five commands and zero errors. At 512 MiB, using
the original serial ISO with `noapic nosmp`, the same read returned
the marker with five AHCI interrupts on IRQ11 through the legacy PIC.
Both boots completed without a missing PCI interrupt route warning.

## Virtual clocks on the cold PC

In long mode the [cold board](../../machines/pc/platform.omg) advances
the timestamp counter and local APIC input by one tick per execution
attempt. Repeated string instructions count each element. Interrupt
delivery consumes a tick. A halted guest advances to the next deliverable
timer event. An interrupt already pending costs no waiting time.

By default the PIT advances once every 64 ticks. One virtual second corresponds to
76,363,648 timestamp ticks, 1,193,182 PIT clocks and 3,579,545 PM timer
ticks. The PC bus tests check that ratio across a one-second halt,
including the RTC seconds register. The x86 CPU keeps retirement
statistics separately. Word 127 of the version 1 CPU checkpoint
stores the extra elapsed ticks. Original images have zero there.

The reset runner accepts `--tsc-per-pit=64`, `128`, `256`, `512` or
`1024` after any firmware output option and before `--steps`. This sets
the number of CPU and local APIC ticks in one PIT period. The RTC, PM
timer and VGA follow the PIT. A larger ratio gives the guest more work
per virtual second, including during early userspace device discovery.
Polling for a fixed time can therefore consume more execution steps.
At 1024 an Alpine cold boot through OVMF and GRUB refined its TSC to
1221.818 MHz and reported 0.81 and 1.81 seconds of uptime around
`sleep 1`. The PC tests split a repeated store across the clock
boundary and wake a halted CPU partway through a period.

The Alpine boot above reported a refined TSC frequency of 76.363 MHz
and `current_clocksource` returned `tsc`. The initial fast calibration
probe failed, then Linux confirmed the PIT and PM timer agreed.
The kernel also warned that the CPU vendor `SiliconOmega` was unknown.
The clocksource watchdog did not report a skew or reject the TSC.
