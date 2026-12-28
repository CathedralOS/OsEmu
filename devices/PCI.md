# PCI configuration and the i440FX profile

An empty `pci.Bus` decodes configuration mechanism 1 without any installed
PCI functions. The board can opt into `pci.i440fx()` instead. All guest I/O
uses `pci.claims`, `pci.read` and `pci.write_width` so byte and word accesses
select the correct lanes of the addressed configuration dword.

| Bus, device, function | ID | Modeled registers |
| --- | --- | --- |
| 00:00.0 | 8086:1237 | Host bridge ID, class and programmable attributes |
| 00:01.0 | 8086:7110 | Multifunction ISA bridge and PIRQ routing bytes |
| 00:01.3 | 8086:7113 | Power management, timer and polling SMBus host |

Unused functions and disabled configuration cycles read as all ones.
Unused fields of present functions read as zero. The cold machine adds
[PIIX4 IDE](ide/) at 00:01.1 and [standard VGA](vga/) at 00:02.0, with
framebuffer and register BARs on the display adapter.
With `--hda` the [Intel HD Audio controller](hda/) occupies 00:05.0
and routes INTA to GSI 7. Its memory BAR is programmable via CF8/CFC.
Alternatively, `--ac97` puts the [Intel 82801AA](ac97/) in the same
slot with two programmable I/O BARs and the same interrupt route.
The legacy CPU-presence bitmap at AF00h reports one bit per local APIC
ID. Reads through `pci.read_topology` return 1 for the single-core
profile or 3 for [two cores](../docs/smp.md). The board passes the
immutable firmware topology independently of guest CMOS writes.
`pci.read` retains the single-core default. This fixed bitmap ignores
writes and does not implement the [modern CPU hotplug registers](https://www.qemu.org/docs/master/specs/acpi_cpu_hotplug.html)
that QEMU 11 exposes at the same ports.

The ACPI-only profile has no SMM execution or SMRAM. PIIX4 PM offset
5Bh reports a fixed 02h, matching the initial DEVACTB value in
[QEMU with SMM disabled](https://github.com/qemu/qemu/blob/master/hw/acpi/piix4.c).
[SeaBIOS](https://github.com/coreboot/seabios/blob/master/src/fw/smm.c)
checks this bit before trying to install an SMI handler in the VGA window.

## Shadow memory

PAM0 at configuration offset 59h controls F0000h through FFFFFh with its
high nibble. PAM1 through PAM6 at offsets 5Ah through 5Fh each select two
16 KiB blocks, covering C0000h through EFFFFh. Nibble bits 0 and 1 enable
RAM reads and writes independently. All fields reset to zero.

The board must consult `pci.shadow_read` and `pci.shadow_write` separately
where an ISA ROM overlays RAM. A write-only setting lets firmware copy
bytes from ROM into hidden RAM. A subsequent read-only setting fetches
instructions from the shadow. The controller does not copy bytes when a
PAM field changes. The flash mapping near 4 GiB is unaffected.

## Power management

Program the 64-byte aligned PMBA at offset 40h and enable PMREGMISC bit 0
at offset 80h. PMBA zero leaves the ports unclaimed. The PM timer is a
read-only 24-bit counter at PMBA + 8. `pci.tick_pit` converts explicit
1,193,182 Hz PIT input clocks to 3,579,545 Hz with fractional carry.
Reading the counter never advances it.

The timer status bit latches on each change of counter bit 23. PM1 status
at PMBA + 0 is write-one-to-clear. PM1 enable at +2 and SCI_EN at +4 gate
`pci.sci`. Each status bit has an independent enable in the
[fixed event registers](https://uefi.org/specs/ACPI/6.5/04_ACPI_Hardware_Specification.html).
The board routes RTC alarms to PM1 independently of IRQ8. Callers can
also signal a global lock release or a power button press explicitly.
`pc.sci_deadline` compares timer and alarm deadlines in PIT input clocks.
The cold board handles S5 power-off and can enable the
[UHCI controller](uhci/) at 00:01.2. SMM is outside this profile.

### Press the power button

The cold PC accepts a `STEP:power` event in reset and desktop schedules.
The button latches PM1_STS bit 8. When the guest enables the fixed event
and SCI, the board asserts IRQ9 until the guest acknowledges the status.
Pressing again with status still set leaves one pending event. Only the
guest can initiate S5. For a guest that handles the switch by shutting
down, allow time for filesystems to unmount and use disk export to
retain the changes.

To check the interrupt directly, use the
[Alpine APIC disc](fw_cfg/#check-the-pci-interrupt-route-under-linux).
Start from an initramfs shell with proc, sysfs and devtmpfs mounted.
In the **guest**, load the drivers from the disc's module image.

```
b=/bin/busybox
$b modprobe sr_mod
$b modprobe isofs
$b modprobe loop
$b modprobe squashfs
$b mkdir /cd /mod
$b mount -r -t iso9660 /dev/sr0 /cd
$b mount -t squashfs -o loop,ro /cd/boot/modloop-virt /mod
$b mount -o bind /mod/modules /lib/modules
$b modprobe button
$b modprobe evdev
$b cat /proc/bus/input/devices
```

Find the handler for `Power Button`. On the 512 MiB single-core AHCI
test it was `event1`. Start a reader with
`$b dd if=/dev/input/event1 of=/events bs=24 count=4 &`
and save the machine as `build/listen.osfc`. Then run from the host.

```
PLAN='20000000,7000000:power'
build/reset/osemu_reset --ram=512 --load --save-at="$PLAN" --map-iso build/apic.iso \
  <build/listen.osfc >build/pressed.osfc
build/desktop/osemu_desktop --hidden --save --map-iso --schedule="$PLAN" \
  --record=build/switch.osin build/listen.osfc build/apic.iso >build/recorded.osfc
build/desktop/osemu_desktop --hidden --save --map-iso --replay=build/switch.osin \
  build/listen.osfc build/apic.iso >build/replayed.osfc
cmp build/pressed.osfc build/recorded.osfc
cmp build/pressed.osfc build/replayed.osfc
build/reset/osemu_reset --ram=512 --load --steps=90000000 \
  $'--send=$b grep -i acpi /proc/interrupts; $b cat /sys/firmware/acpi/interrupts/ff_pwr_btn; $b hexdump -C /events; echo DONE-$((15*7))\nDONE-105' \
  --map-iso build/apic.iso <build/pressed.osfc
```

All three checkpoints matched. Linux 6.12.51 reported one ACPI IRQ9
and one fixed power event. The 96 input bytes contained key code 116
with values 1 and 0, each followed by a synchronization record.

## PIIX4 SMBus host

The [PIIX4 PM function](https://github.com/qemu/qemu/blob/master/hw/acpi/piix4.c)
starts with SMBBA B101h at PCI offset 90h and SMBHSTCFG 09h at D2h.
Moving the 64-byte I/O window or clearing host-enable bit 0 updates
byte-port decode independently of PMBA. The
[Linux piix4 driver](https://github.com/torvalds/linux/blob/master/drivers/i2c/busses/i2c-piix4.c)
uses these settings to discover the host.

The virtual bus has no attached slaves. START sets HOST_BUSY for
108 PIT clocks, one address and acknowledge phase at 100 kHz rounded
up. The unacknowledged address sets DEV_ERR. KILL cancels an active
transaction and sets FAILED. Completion flags clear on a one write.
Guest reads leave the clock unchanged. Only polling is supported.
There is no host I²C access, EEPROM data or block transfer engine.

Run this probe from the OsEmu root.

```
omega build --build-dir build/smbr tools/smoke-rom/build.omg
omega build --build-dir build/reset apps/reset/build.omg
build/smbr/smoke_rom --smbus >build/smb.rom
build/reset/osemu_reset --save-at=15000 <build/smb.rom >build/smb.osfc
build/reset/osemu_reset --load <build/smb.osfc >build/smb.serial
qemu-system-x86_64 -machine pc -accel tcg -cpu max -smp 1 -m 256M -nodefaults -monitor none -display none -serial stdio -no-reboot -bios build/smb.rom -device isa-debug-exit,iobase=0xf4,iosize=4 >build/qemu-smb.serial
cmp build/smb.serial build/qemu-smb.serial
```

The ROM reads SMBBA through CF8h and CFCh, addresses absent slave
30h and polls until idle. At step 15,000 the host was busy with 98
clocks left. The resumed and uninterrupted runs both retired 0x1b13
instructions and sent `40` on COM1, error bit 2 then zero after
acknowledgement. QEMU 11.0.2 sent the same two bytes and exited 33
for guest debug value 10h.

Run `omega build --compare-tests devices/build.omg` from OsEmu. The
[Intel 440FX data sheet](https://www.bitsavers.org/components/intel/_dataSheets/290549-001_440FX_PCIset_82441FX_82442FX_Prelim_199605.pdf#page=31)
describes the PAM fields. The [OVMF timer constructor](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/AcpiTimerLib/BaseAcpiTimerLib.c)
shows the guest programming sequence.
