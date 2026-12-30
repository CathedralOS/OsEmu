# OsEmu

An embeddable full-system emulator in [Omega](https://github.com/CathedralOS/Omega).
The first machine targets x86-64 PCs, starting with the hardware exercised by
[Cathedral](https://github.com/CathedralOS/Cathedral). The [Cathedral kernel
smoke run](docs/cathedral.md) passes 27 milestones through Ring-3 fault
containment with both synthetic UEFI and a reset-vector boot through
OVMF from a GPT disk. A [separately linked Cathedral user
program](docs/bundle.md) also runs and returns zero. The full Cathedral
desktop reaches its user picker through [OVMF](docs/bundle.md#cold-boot-the-desktop)
and synthetic UEFI. Both 1024×768 frames matched QEMU byte for byte.
The [two-core PC](docs/smp.md) starts both CPUs through OVMF and
passes the Cathedral kernel checks on the bootstrap processor. Alpine
Linux brings both CPUs online and [resumes in either runner](docs/smp.md#resume-both-processors).
The [native desktop app](apps/desktop/) boots firmware or resumes a checkpoint
with live VGA or an [interactive COM1 console](apps/desktop/#use-a-serial-console),
[input recording and replay](apps/desktop/#record-and-verify-input), save on close and
[disk and firmware export](apps/desktop/#keep-disks-and-firmware-after-shutdown).
The [osfc tool](tools/osfc/) inspects checkpoints and extracts embedded disks.
[External OSAD files](apps/desktop/#keep-a-sparse-primary-disk-outside-the-checkpoint)
let large sparse disks grow independently of the checkpoint size limit.
The [disk converter](tools/osad-raw/) exchanges raw and standalone
QCOW2 images with QEMU.
The [boot media checker](tools/boot-media/) inspects x86 BIOS and
x64 or ARM64 UEFI boot images on local installer ISOs.
For serial guests,
[terminal_grid](tools/terminal/) renders the current screen from a UART log.
The [Alpine live CD](docs/reset-frame.md#exercise-the-live-system) boots
through OVMF and GRUB, starts OpenRC and accepts a serial login.
The [legacy BIOS path](docs/seabios.md) boots the same stock ISO
through SeaBIOS and ISOLINUX. With a serial SYSLINUX configuration
it reaches an Alpine root shell and resumes from a checkpoint.
An [X11 session on the live system](docs/alpine-x11.md) ran twm
and xterm from an additional disc. Restoring during typing and a
window drag reproduced the complete checkpoints and screen pixels.
The same PC also runs [IA32 OVMF](docs/ia32.md) through the UEFI
shell using 32-bit PAE paging. A restored shell accepts serial commands.
The optional [`--boot-tlb`](docs/ia32.md#cache-32-bit-translations)
accelerates paged bootstrap code and preserves translations on resume.
The 32-bit Alpine CD ran Linux 6.12.51, started `/init` in user mode
and loaded the boot drivers.
An [Alpine installation](docs/alpine-disk.md) on a 256 GiB sparse SATA
disk booted without the CD to a login prompt in OsEmu and QEMU.
Direct Linux boots also reached shells with Alpine and Ubuntu Base on
VirtIO root disks. A 64-bit Alpine kernel executed a
[32-bit Linux program](tools/ia32-probe/) using INT 80h.
[Ubuntu Server's GRUB menu](docs/installer-menu.md) accepts PS/2
input and replays the resulting kernel selection across both runners.
[Ubuntu Server 24.04.4](docs/ubuntu-iso.md) ran
Casper from a stock amd64 ISO and opened a shell on its live overlay.
With a serial GRUB configuration, x86-64 and ARM64 Ubuntu both reached
[Subiquity's language chooser](docs/ubuntu-iso.md#enter-subiquity-over-com1).

The [ARM64 virt lab](docs/arm64.md) boots Alpine Linux from a VirtIO
MMIO root disk and runs a PL011 serial shell with GICv2 interrupts.
[Alpine's ARM64 live image](firmware/arm64/#alpine-live-boot-through-getty)
reaches the OpenRC login prompt. The [Debian 13 installer](firmware/arm64/#debian-13-netboot-and-serial-check)
boots to an initramfs shell.
[ARM64 checkpoints](docs/arm64.md#save-and-resume) let a new process
continue at an instruction boundary or at a shell prompt.
The [Ubuntu arm64 netboot lab](firmware/arm64/) reaches the installer
initramfs shell and [Ubuntu Base on disk](docs/arm64.md#ubuntu-base-on-arm64)
runs dash as PID 1. [Ubuntu Minimal 24.04.5 LTS](firmware/arm64/#ubuntu-minimal-with-systemd)
starts systemd and reaches the serial login prompt across four checkpoints.
The [isolated network lab](docs/net.md) runs an x86 Linux guest against
an in-memory peer with DHCPv4, DNS, ARP, IPv4 echo and link-local
IPv6 discovery and echo. Cold PCs can use VirtIO
(`--net`) or the [Intel 82540EM](devices/e1000/) (`--e1000`).

## Develop

Keep [Silicon](https://github.com/CathedralOS/Silicon) and OsEmu as sibling
directories. Use Silicon `856b6f8` or newer for the processors and checkpoints.
Run from this checkout with the Omega compiler and matching standard library.

```
omega run --tests core/build.omg
omega build --compare-tests core/build.omg
```

The first command interprets the tests. The second also compiles and executes
them natively and checks agreement. [Physical memory](core/memory.omg) borrows
caller-provided RAM, validates full physical transactions before writing, and
exposes little-endian 8/16/32/64-bit accesses through Silicon's HardwareBus64.

The [PC I/O port router](devices/ports.omg) connects the COM1 UART to IRQ4
on a cascaded 8259A pair. It exposes serial input, output and interrupt
acknowledgement without touching host resources. Unknown ports return an
explicit unhandled result.
The [8259A pair](devices/pic.omg) supports special mask mode as used by
OpenBSD 7.8. A masked in-service line remains visible in the ISR while
other unmasked requests can proceed. A specific end-of-interrupt command
can clear that line. See [Intel's 8259A data sheet, pages 15 and 16](https://www.scs.stanford.edu/10wi-cs140/pintos/specs/8259A.pdf#page=15).

The native Linux and EFI runners enable the translation and instruction
caches. The latter revalidates guest code against physical memory on
each fetch, using page-contained 64-bit reads on ordinary RAM. The cold
machine restricts this optimization to extended RAM with A20 open,
below both enabled VGA BARs. It checks the limit again after each
instruction so moving a BAR cannot leave a cached RAM aperture in use.
Before paging, the reset decoder can also reuse short instructions in
conventional RAM after checking the current bytes, code segment default
size and bounds. VGA, option ROMs and the ISA hole use byte fetches.

```
omega build --compare-tests devices/build.omg
```

The [8254](devices/pit.omg) runs on explicit 1,193,182 Hz input clocks.
Its binary modes 0, 2, 3 and 4 support counter latching and read-back. IRQ0
feeds the primary PIC. Callers choose when to advance time with `ports.tick`.
The [RTC](devices/rtc/) also advances on these ticks. It retains fractional
crystal clocks and routes its interrupt through IRQ8. A halted CPU can wait
for the earliest unmasked timer interrupt from either device.

The [i8042](devices/ps2/) accepts scan set 2 key events and mouse movement
through `ports.key` and `ports.mouse`. The board routes responses to IRQ1
and IRQ12, reasserting the appropriate line as each queued byte advances.
Direct entry starts with A20 enabled. A controller reset request produces
an explicit machine event. The frontends stop and report the request
by default. The cold runner can [follow guest resets](#follow-guest-resets).

```
omega build --compare-tests devices/ps2/build.omg
```

## Run x86-64 code

The [record and replay package](machines/replay/) accepts a RAM-backed
board and ordered external inputs. It records serial and debug bytes,
execution checkpoints and the first stop. Playback checks for divergence
against the same starting state. A trace contains no guest RAM or disks.

The [checkpoint package](machines/checkpoint/) saves a RAM-backed PC at
a step boundary. It includes the CPU, RAM, device state, chipset, clock
phase and caller's step number. Cold firmware, attached storage and
host-side input schedules are outside this format.

The [cold PC checkpoint](machines/cold_checkpoint/) preserves a
long-mode OVMF boot, including firmware, interrupt controllers, VGA and
PIIX or AHCI transfers, MSI and private raw or sparse hard disks. The
reset runner can resume with a new serial command, input schedule or
frame capture. Reattach the original ISO if one was present.

```
omega build --compare-tests machines/replay/build.omg
omega build --compare-tests machines/checkpoint/build.omg
omega build --compare-tests machines/timeline/build.omg
```

```
omega run --target windows_x86_64 apps/headless/build.omg
omega run --target windows_x86_64 apps/headless/build.omg -- baf8030000b058eef4
omega build --build-dir build/cli apps/headless/build.omg
build/cli/osemu
```

The first two commands use Psi's Windows argument provider, including on an
ARM64 Mac. The native macOS argument provider currently requires a sysctl
binding unavailable in Psi. The last two commands build and run for the host.

With no arguments the guest writes `OK` and a newline to COM1 and halts.
The hex example sends `X`. Each guest starts at address zero in long mode
with paging off, CPL 0 and RAM exactly the size of its input (1–4096 bytes).
The runner sends guest serial output to stdout and reports the stop reason,
RIP and retirement count on stderr. Exit 0 means HLT, 1 means an unhandled
exit or the 65,536 instruction limit, and 2 means invalid input.

## PC integration checks

```
omega run --tests machines/pc/build.omg
omega build --compare-tests machines/pc/build.omg
```

[PC execution](machines/pc/pc.omg) dispatches byte port traffic and returns
external serial events or precise processor stops. The [Cathedral fixture](machines/pc/cathedral.omg)
maps the kernel's 43-byte Ring-3 smoke program at `0x0000008000000000`.
The test checks the two software interrupt exits, supplies the first return
value, and verifies the final faulting RIP, CR2, error code and registers.
This starts inside the user task. No kernel or firmware is loaded.

## Cross-check Ring 3 against QEMU

[The smoke kernel](machines/pc/smoke.omg) installs a GDT, IDT and TSS.
It uses IRETQ to enter the same user task. The guest's own interrupt handler
checks both requests and returns the value used by the second call. It sends
`S` through COM1 after checking the response and `P` after checking the page
fault error on the new kernel stack. The PC test also checks saved RIP and CR2.

```
omega run --target windows_x86_64 apps/headless/build.omg -- --smoke
omega run --target windows_x86_64 tools/smoke-rom/build.omg > smoke.rom
qemu-system-x86_64 -machine q35 -accel tcg -cpu max -smp 1 -m 256M -nodefaults -monitor none -display none -serial stdio -no-reboot -bios smoke.rom -device isa-debug-exit,iobase=0xf4,iosize=4
```

Use byte-preserving redirection for the ROM. Both runs should write exactly
`SP` without a newline. OsEmu returns 0. QEMU returns 33 because the guest
writes 0x10 to isa-debug-exit. Guest validation failure writes 0x11 (status 35).
The [ROM generator](tools/smoke-rom/main.omg) adds a reset-to-long-mode
bootstrap. The headless command starts at the kernel's first IRETQ.
The reset runner executes the entire ROM, including that bootstrap.
The [boot benchmark](tools/boot-bench/) checks three reset ROMs against
QEMU TCG and times two OsEmu builds through the first ISOLINUX prompt.
The [CPU benchmark](tools/cpu-bench/) measures sustained arithmetic and
RAM access in protected and long mode. See the [roadmap](docs/roadmap.md)
for results, guest coverage and the next compatibility checks.

The PC integration suite also runs a guest that remaps the PICs, programs
the PIT with Cathedral's divisor, halts, and services eight interrupts.
The test advances time only while halted. The optional [ATA adapter](devices/ata/)
routes a borrowed disk through the secondary ISA ports. Guest programs exercise
IRQ15, identify the disk and write, flush and read a sector.

```
omega build --compare-tests devices/ata/build.omg
```

## Start from the reset vector

```
omega build --compare-tests firmware/flash/build.omg
omega build --build-dir build/reset apps/reset/build.omg
omega run --target windows_x86_64 tools/smoke-rom/build.omg > build/smoke.rom
build/reset/osemu_reset < build/smoke.rom
build/reset/osemu_reset OVMF_VARS.fd < OVMF_CODE.fd
omega build --build-dir build/esp tools/esp/build.omg
build/esp/osemu_esp < BOOTX64.EFI > build/boot.raw
build/reset/osemu_reset OVMF_VARS.fd build/boot.raw < OVMF_CODE.fd > build/cold.serial 2> build/cold.log
omega run --target windows_x86_64 tools/boot-check/build.omg -- --cold < build/cold.serial
build/reset/osemu_reset --cdrom installer.iso OVMF_VARS.fd build/boot.raw < OVMF_CODE.fd
build/reset/osemu_reset --frame=6000000000 --secondary guest.raw OVMF_VARS.fd build/desktop.raw < OVMF_CODE.fd > build/desktop.ppm 2> build/desktop.log
```

The [reset runner](apps/reset/main.omg) starts at physical `0xfffffff0`.
It defaults to 256 MiB of guest RAM. Use `--ram=MIB` as the first
argument for 64 to 16384 MiB. Up to 3072 MiB sits below the PCI
window. More RAM starts at 4 GiB. The installed size determines
both CMOS and the [firmware memory map](devices/fw_cfg/#high-memory).
On Linux, the image loaders request transparent huge pages for
[guest RAM](apps/images/guest_ram.omg). This can speed up the first
access to large regions and increase resident memory for sparse
workloads. Allocation stays demand-paged. Guests see the same
memory map and checkpoint format if the host declines the hint.

For an installer that checks release dates, supply a reproducible
[`--rtc=YYYY-MM-DD`](devices/rtc/#choose-a-boot-date) after the optional
clock ratio and before the step limit. The default remains 2000-01-01.
It uses the [i440FX profile](devices/PCI.md). Debug port 402h writes go
to stderr so the serial stream on stdout contains only guest UART data.
The 64 KiB smoke ROM enters long mode at `0xfe100`, sends `SP` and writes
the success byte to the debug-exit port after 71 instructions. QEMU runs
the same ROM and emits the same bytes.
The [32-bit paging ROM](tools/smoke-rom/#resume-with-32-bit-paging)
tests an earlier checkpoint while the guest is still in protected mode.

### Follow guest resets

Place `--reboot` after `--rtc` or `--load` if present and before
`--steps`, serial or frame options. The runner restarts firmware at
the reset vector for each guest reset. The step budget, scheduled
inputs and serial plan span all boots. A power-off still ends the run.
Repeat the option on resume to keep following resets. A single CPU can
[save during firmware startup](docs/seabios.md#resume-before-long-mode).
With two CPUs wait for both to enter long mode again.

The [board reset](machines/pc/reboot.omg) preserves RAM, video
backing, RTC time, battery-backed CMOS, UEFI variables, disk contents
and the physical CD tray position. It resets the CPU, controller
registers, interrupts and pending transfers. This applies to requests
through CF9h, port 92h and the i8042.

```
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --reset > build/reset.rom
build/reset/osemu_reset --reboot --steps=60000 < build/reset.rom
qemu-system-x86_64 -machine pc -accel tcg -cpu max -smp 1 -m 256M \
  -nodefaults -monitor none -display none -serial stdio -bios build/reset.rom \
  -device isa-debug-exit,iobase=0xf4,iosize=4
```

The ROM stored a boot count at 1 MiB. Both emulators emitted `012`
and reached the debug exit. Without `--reboot`, OsEmu emitted `0`
and exited 1. The [OSFC](machines/cold_checkpoint/) at step 28,764
matched byte for byte when split at step 14,380, four attempts before
the first reset.

From an Alpine initramfs shell checkpoint with AHCI optical MSI,
512 MiB, x86-64-v2 and a 64 GiB sparse disk, the following command
returned through OVMF and GRUB and saved at the second shell.

```
build/reset/osemu_reset --ram=512 --cpu=x86-64-v2 --load --reboot --steps=6000000000 \
  '--save-shell=/bin/busybox reboot -fn' --cdrom build/apic.iso \
  < build/first.osfc > build/second.osfc 2> build/reboot.log
```

Restoring the second image and running BusyBox `date -u` reported
2024-02-29 00:00:04 UTC. The RTC had read 00:00:01 before reboot.
Linux reported 476,732 KiB in MemTotal and the shell returned `RESET-42`.

### Firmware and media

Supply matching raw firmware images aligned to 4 KiB, up to 8 MiB total.
Without a VARS template the runner supplies one erased sector. The loaded
copy is volatile and never changes the original file. The [physical bus](machines/pc/physical.omg)
maps flash above RAM and aliases the last 128 KiB of code into the ISA
window. It combines the i8042 and port 92h A20 gates. Masked transactions
spanning an A20 discontinuity currently fault. Firmware can query memory
and processor count via [fw_cfg](devices/fw_cfg/). This profile has no
TPM. Supervisor data probes inside the [TIS window](https://www.qemu.org/docs/master/specs/tpm.html)
read all ones. The bus still rejects writes and instruction fetches.

To retain [UEFI variables](firmware/flash/) across cold boots, use
`--vars-out` after optional `--ram` and `--ahci` and before `--steps`
or serial options. It writes a raw VARS image on stdout and sends COM1
to stderr. Use a separate output file and keep the original template.
Use `--vars-out=NEW.fd` in the same position to leave stdout available
for serial, frames or a [sparse disk](devices/ata_stream/). This form
requires an input VARS template and refuses an existing destination.
For a resumed machine, put `--vars-out` before `--load`. Add
[`--disk-out`](devices/ata_stream/#export-a-resumed-disk-for-a-cold-boot)
to retain the primary disk for a fresh boot.
For [graphics, variables and disk in one run](devices/ata_stream/#capture-the-installer-display-and-both-writable-images),
use `--vars-out=NEW.fd --frame=STEPS --sparse=64,256 --disk-out=NEW.osad`.

The [cold PC bus](machines/pc/platform.omg) routes xAPIC MMIO and a
[PCI VGA adapter](devices/vga/) with 16 MiB of video memory at 00:02.0.
To describe COM1 to the guest, add [`--spcr`](devices/fw_cfg/#advertise-com1-for-serial-console-redirection)
after the optional `--net` or `--e1000` and before VARS and clock options.
For the [Windows ACPI timer table](devices/fw_cfg/#describe-the-windows-pm-timer),
put `--waet` after optional `--spcr`. Linux verified the linked table.
For two processors on a cold boot, put [`--smp=2`](docs/smp.md) before
`--progress` or `--steps`.
Choose `--hda` for [Intel HD Audio](devices/hda/) or `--ac97` for
[Intel 82801AA](devices/ac97/). Put it after the optional `--smp=2`,
`--tablet` and `--usb-kbd` options and before `--progress` or `--steps`.
The [Linux ALSA probe](tools/hda-probe/) and
[Cathedral audio lab](docs/bundle.md#cold-boot-the-audio-lab) exercise
playback and resume without opening host speakers.
Add [`--profile`](apps/profile/#profile-a-pc-boot) before `--progress`
or `--steps` to sample guest PCs and code pages by address space.
The report goes to standard error, leaving checkpoint output on stdout.
The [I/O APIC](devices/ioapic/) sees the external ISA lines alongside
the legacy PIC, with IRQ0 on GSI2. The local APIC shares its priority
with CR8 and accepts level and edge events. HLT compares the local
deadline with enabled PIT, RTC, [HPET](devices/hpet/) and ACPI
timer interrupts. The [ACPI tables](devices/fw_cfg/#cold-firmware-acpi)
advertise the 64-bit HPET counter and its three comparators.
Cold boots also expose CMPXCHG16B, LAHF/SAHF and PREFETCHW.
To advertise SSE3, SSSE3, SSE4.1, SSE4.2 and POPCNT, put
`--cpu=x86-64-v2` after optional RAM sizing and before the controller
or `--load`. Repeat the same CPU selection on resume. OSFC refuses a
different processor profile. This opt-in changes CPUID from reset and
can lead guest libraries to choose different instructions.
The bus checks each aligned 16-byte operation against both RAM banks,
the A20 gate and current VGA and SATA apertures before accessing memory.
It refuses pairs below 1 MiB, in the PCI hole or outside installed RAM.
An optional [PIIX4 IDE disk](devices/ide/) at 00:01.1 takes a private
copy of a raw image of 4 to 262144 sectors. Changes disappear on exit.
For a larger logical disk, see [sparse ATA streams](devices/ata_stream/).

The optional [ATAPI CD-ROM](devices/atapi/) uses the secondary master
and IRQ15. Put `--cdrom IMAGE.iso` before the optional VARS and disk
arguments. The runner reads the entire disc into private memory. Supply
whole 2048-byte blocks up to 8 GiB. Allow enough host RAM for the image
and guest. For a stable ISO up to 16 GiB use
[`--map-iso IMAGE.iso`](docs/installer-menu.md#map-the-installer-iso).
On restore, [`--map-osfc=IMAGE`](docs/installer-menu.md#map-a-checkpoint)
can also read a stable checkpoint directly from a file.
A PC test exercises packet reads through PCI setup, IRQ15 and
guest INSD. With a private serial GRUB configuration, Alpine 3.22.2
reached [OpenRC and a root login](docs/reset-frame.md). The
[Ubuntu Server 24.04.4 check](docs/ubuntu-iso.md) boots the 3.2 GiB
disc through OVMF and reads its release label inside Linux.

Use `--secondary DATA.raw` in place of `--cdrom` for a private writable
ATA master on IRQ15. Its 4 to 262144 sectors are independent of the boot
disk. For the [desktop](docs/bundle.md), use the stock kernel and bundle
to build the primary ESP and supply the harness's `guest.raw` as data.
Both images stay unchanged on the host. The optional leading
`--frame=STEPS` puts the visible VBE frame on stdout as a PPM and moves
serial data to stderr. The run returns 1 when it reaches its step limit.
See the [frame capture lab](docs/reset-frame.md) for scheduled input,
GRUB menu comparisons and a private serial-console ISO. With that ISO,
use `--shell=COMMAND` in place of `--frame=STEPS` to inject a command
at the shell prompt and stop when the prompt returns. A submitted
command can also end in [ACPI soft-off](devices/fw_cfg/#power-requests).

The [ESP generator](tools/esp/) creates a 64 MiB GPT disk from an EFI
binary and an optional Cathedral bundle. The generated disk with the
archived kernel alone passed all 27 checks in QEMU with OVMF on the
primary IDE channel. This is an independent check of the disk image.

For the cold check use the [archived kernel](docs/cathedral.md) alone,
a fresh Homebrew QEMU 11.0.2 `edk2-i386-vars.fd` template and
`edk2-x86_64-code.fd`. The checker requires the OVMF load and start
messages for Boot0001 on the primary IDE master followed by all 27
kernel stages. OsEmu reported 168 MiB owned memory, eight timer wakes,
a Ring-3 syscall and fault, then debug exit 0x10 at retirement count
`0x39c8692b` with a fresh writable variable store, local APIC enabled
from reset and the
[SMBIOS inventory](devices/fw_cfg/#smbios-inventory).
The raw disk SHA-256 was
`b7d29c8d335b26d9345faee981e800d51cc52a2b86242ac0d1658c52e717f92e`.
This path uses no synthetic EFI services. The PC reports 40 physical
address bits to limit firmware page table construction. The same boot
with 52 bits took `0x7e1507fe` retired instructions. The runner allows
ten billion steps by default. For a serial run, put `--steps=N` after
optional `--ram` and `--ahci` and before `--shell`, `--dialog` or media
options. The range is 1 through one trillion execution attempts.
`--frame` takes its own limit and cannot be combined with `--steps`.

To exercise the [separate user program](docs/bundle.md), give the ESP
builder its bundle as well as the same kernel.

```
build/esp/osemu_esp BUNDLE.BIN < BOOTX64.EFI > build/hello.raw
build/reset/osemu_reset OVMF_VARS.fd build/hello.raw < OVMF_CODE.fd > build/hello.serial 2> build/hello.log
omega run --target windows_x86_64 tools/boot-check/build.omg -- --cold-hello < build/hello.serial
```

This disk (`b0c9c9979d129fd84305917a91e254f4b8081f2122c86ffcedf3a93c86b6e5e6`
SHA-256) passed both OVMF markers and all 29 bundle stages, including
the guest's 300 timer dots, hello message and `Returned(0)`. Debug exit
0x10 occurred after `0x40e13a73` instructions.

Unsupported instructions
in the RAM range include two little-endian words from the corresponding
physical address in the stop report. This preview assumes identity
mapping and never accesses MMIO.

## Run an x64 EFI application

```
omega build --compare-tests firmware/pe/build.omg
omega build --compare-tests firmware/uefi/build.omg
omega build --build-dir build/efi apps/efi/build.omg
build/efi/osemu_efi < BOOTX64.EFI > build/guest.serial 2> build/guest.log
build/efi/osemu_efi BUNDLE.BIN < BOOTX64.EFI
build/efi/osemu_efi --frame=4000000000 BUNDLE.BIN data.raw < BOOTX64.EFI > build/guest.ppm 2> build/guest.log
```

The native [EFI runner](apps/efi/boot.omg) takes up to 64 MiB of PE32+
input. It loads the image at 4 MiB in a 256 MiB PC, installs identity
translations and enters the relocated image with the x64 EFI calling
convention. [Synthetic firmware](firmware/uefi/) provides a console, loaded
image, graphics output, pool, memory map and ExitBootServices. The runner
advances the clocks to the next eligible interrupt on HLT. With a supplied
bundle it also advances the PIT every 64 execution attempts so spinning
tasks can be preempted. The CPU executes the guest's own page table code.
This path skips reset, firmware initialization and disk discovery.

The optional argument mounts one read-only file at
`\EFI\CATHEDRAL\BUNDLE.BIN` on a synthetic system partition. The runner
reads the host file before starting the CPU. Guest path requests never
open host files. Without the argument the filesystem protocol is absent.
See [Cathedral boot checks](docs/cathedral.md) to reproduce the kernel build.
An optional second path attaches a private in-memory copy of a raw
[secondary ATA disk](devices/ata/) with at least four 512-byte sectors
and at most 128 MiB.

Use `--frame=STEPS` to select a positive budget up to ten billion steps
and capture the GOP framebuffer when execution stops. Standard output
contains one binary P6 image at 1024×768. Serial output and diagnostics
go to stderr. Inspect the exit code and log even when an image was written.
The Cathedral compositor lab produced a byte-identical frame in OsEmu
and QEMU. Both runs reported `Returned(4)` after the first two display
checks. The full compositor test remains open.

### Drive a graphical guest

The [session lab](docs/bundle.md) exercises a display server, pointer
and separate applications. At 1.6 billion steps its 1024×768 image
matched the entire QEMU capture. The optional comma-separated list after
the budget supplies up to 64 strictly increasing input times. Time starts
at step zero. Each event arrives before the indicated execution attempt.

```
build/efi/osemu_efi '--frame=1790000000,1600000000:mouse:40:-80:0,1620000000:mouse:40:-80:0,1640000000:mouse:0:0:1,1660000000:mouse:0:0:0,1690000000:key:90:0:1,1710000000:key:90:0:0' session.bin < BOOTX64.EFI > build/click.ppm 2> build/click.log
```

| Event | Fields after step and type |
| --- | --- |
| `mouse` | Relative X and Y counts from −255 to 255, then a three-bit button mask |
| `key` | Decimal scan set 2 code, extended flag and pressed flag |

Positive Y moves up. Mouse button bit 0 is left. Flags are 0 or 1.
The example moves right and down, presses and releases the left button,
then presses and releases Enter. A disabled or full PS/2 device can
refuse a packet. The runner reports the exact step in that case.
In the six-process session the click incremented App One to 1 and
Enter incremented it to 2. Cathedral's independent checker verified
the entire captured frame, including the focused app and pointer.

```
"$BIN/runner/omega-program" --verify-session-ppm build/click.ppm \
  "$CATHEDRAL/source/platform/libraries/bitmap-font/font.hex" build/click.png \
  2,0,0 0,0,0 - - - 120,200 424,184 0 READY 'APP ONE'
```

By default, guest text and COM1 go to stdout. Callback statuses and CPU stops go to
stderr. Exit 0 means EFI success, a Cathedral kernel success signal or a
halt with no available wakeup. A kernel failure signal returns 1. Always
verify the serial milestones separately, since a guest can halt on failure.
Exit 1 includes unsupported operations, guest errors and exhaustion of the
default two-billion-step budget. Exit 2 indicates a host input or image error.

The archived October 24 Cathedral boot-harness application with SHA-256
`4cb77c41fc8ac764d14eb181a77f9b1f2796a3f091743d3491624599cd8d4283`
reached all 15 guest milestones from `Hello from Omega` to `Mapping checked`,
then halted at RIP `0x9c120c`. Two runs produced identical output and
retirement counts. The original QEMU log has the same milestones, with a
different available memory count. Guest artifacts stay outside the repository.

Verify a guest-only transcript with the [marker checker](tools/boot-check/).
Select `--legacy` for the 15-stage image. The default `--full` profile checks
all 27 stages including eight timer wakes and both Ring-3 checks. The checker
rejects missing, reordered and extra lines. It accepts LF or CRLF and a
variable number of owned MiB. The `--hello` profile checks all 29 lines
of the guest program run, including each of the 300 progress dots.

```
omega run --target windows_x86_64 tools/boot-check/build.omg -- --legacy < build/guest.serial
omega run --target windows_x86_64 tools/boot-check/build.omg -- --hello < build/hello.serial
omega build --compare-tests tools/boot-check/build.omg
```

## Enter a Linux x86-64 bzImage

```
omega build --compare-tests firmware/linux/build.omg
omega build --build-dir build/linux-app apps/linux/build.omg
build/linux-app/osemu_linux < vmlinuz-virt
build/linux-app/osemu_linux initramfs-virt < vmlinuz-virt
build/linux-app/osemu_linux '--shell=/bin/busybox uname -a' initramfs-virt < vmlinuz-virt
build/linux-app/osemu_linux --save-shell initramfs-virt < vmlinuz-virt > build/shell.oscp
build/linux-app/osemu_linux '--load-shell=echo OSEMU-$((11*11)); /bin/busybox uname -a' < build/shell.oscp
build/linux-app/osemu_linux amd64/initrd < amd64/linux
```

The [direct loader](firmware/linux/) accepts a relocatable 64-bit bzImage
following [Linux boot protocol 2.12 or newer](https://docs.kernel.org/arch/x86/boot.html).
It prepares the zero page, E820 map, serial command line, GDT, identity
translations and an optional initrd. The kernel input limit is 64 MiB
and the initrd limit is 128 MiB. The PC starts in long mode at the
decompressor with interrupts disabled. No EFI callbacks are available here.
The CLI allocates 1 GiB and allows ten billion execution attempts. The
loader also supports 256 MiB through 1 GiB in 2 MiB increments. Linux
and the reset runner advance the PIT once per 64 active steps by default.
For longer firmware boots the reset runner also accepts a
[clock ratio](devices/fw_cfg/#virtual-clocks-on-the-cold-pc) of up to
1024 steps per PIT tick.

The optional `--shell=COMMAND` mode adds `rdinit=/bin/sh` to the guest
command line. It waits for a root prompt (`~ # `, `/ # ` or `# `), sends one
line via the emulated COM1 receive FIFO, and stops on the next matching
prompt. A prompt match does not verify the command's exit status. The
normal netboot path leaves the init program and serial input alone.

`--save-shell` stops at the first root prompt before sending input. Serial
output goes to stderr and the binary [checkpoint](machines/checkpoint/)
goes to stdout. Use `--load-shell=COMMAND` to branch repeatedly from that
point without reloading a kernel or initrd. Keep snapshots private like
guest RAM. The Alpine run saved 106,797,088 bytes at step `0x5f6dbaa5`.
Two fresh processes resumed that checkpoint, printed `OSEMU-121` and
returned identical serial streams. The guest clock source stayed on
`tsc` and uptime advanced from 11.52 to 12.56 seconds across `sleep 1`. The Linux
runner selects Silicon's Intel-compatible vendor string so glibc takes
its CPU feature discovery path. The feature bits remain unchanged.

For a normal kernel command line use `--save-at=STEPS` to stop after
1 through 10 billion execution attempts. A fresh `--resume` process
continues from the next instruction or interrupt with its own budget.
It leaves the guest serial input alone. OSCP excludes disk state.
For a guest with a VirtIO disk, use [OSVB](machines/virtio_checkpoint/).

```
build/linux-app/osemu_linux --save-at=4100000000 amd64/initrd < amd64/linux > build/init.oscp
build/linux-app/osemu_linux --resume < build/init.oscp
```

The [Alpine 3.22.2 netboot pair](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/x86_64/netboot-3.22.2/)
entered at `0x1000200`, decompressed Linux `6.12.51-0-virt`, enabled its
`ttyS0` console and calibrated the TSC at 76.361 MHz via the PIT.
With 1 GiB it passed the switch to the TSC clocksource and reported
`Freeing initrd memory: 8928K` at 10.64 seconds of guest time. Silicon
`531484a` reached Alpine Init 3.12.0-r0, loaded loop and squashfs, and
started mounting boot media. The same compressed kernel and initramfs
with `--shell=/bin/busybox uname -a` started the shell at 11.4 guest
seconds, reported `6.12.51-0-virt` and `x86_64 Linux`, and returned to
the prompt. BusyBox reported that job control was unavailable.
The [Ubuntu 24.04.4 netboot archive](https://releases.ubuntu.com/noble/ubuntu-24.04.4-netboot-amd64.tar.gz)
provides the amd64 pair in the last command. With 256 MiB and the
original two-billion-step limit, its `6.17.0-14-generic` kernel reached
PCI discovery, AppArmor and IPv4 initialization. With 1 GiB the same
kernel freed 77220 KiB of initrd memory at 25.13 seconds and reached
userspace at `CS=0x33`, `SS=0x2b`. With Silicon `e214806`, the stock
initrd started systemd-udevd 255.4-1ubuntu8.12. A separate run with
`rdinit=/bin/sh` reached Ubuntu BusyBox 1.36.1 after 32.71 guest seconds,
evaluated the arithmetic, reported `6.17.0-14-generic` and returned to
the prompt. A separate shell snapshot at step `0xedabad6d` occupied
285,895,648 bytes and repeated the command after a fresh process restored
it. Neither normal netboot has completed.

```
build/linux-app/osemu_linux '--shell=echo OSEMU-$((11*11)); uname -a' amd64/initrd < amd64/linux
```

### Attach media during direct Linux boot

An optional [AHCI controller](devices/ahci/) presents a writable private
SATA disk to the stock Linux driver with `--ahci-shell=COMMAND`.

The direct loader can enable the same PIIX4 IDE function used for
cold firmware boots or a [legacy VirtIO block device](devices/virtio_blk/)
at 00:03.0 with IRQ11. Put the initrd first and a raw disk or optical
image second. The initrd and raw disks each have a 128 MiB limit.
Optical images can be up to 8 GiB. Disk writes stay
private to this run. Use a whole number of 2048-byte blocks for a CD.
VirtIO checkpoints include the disk. [Casper checkpoints](docs/ubuntu-iso.md#resume-a-live-boot)
keep the CD controller state and require the matching ISO on restore.

| Option | Guest entry |
| --- | --- |
| `--ide=CMDLINE` | Primary disk, full kernel command line supplied by caller |
| `--cdrom=CMDLINE` | Secondary CD, full kernel command line supplied by caller |
| `--ide-shell=COMMAND` | Primary disk and serial shell |
| `--cdrom-shell=COMMAND` | Secondary CD and serial shell |
| `--casper-shell=COMMAND` | Ubuntu live CD with Casper initramfs and `init=/bin/sh`, 100 billion steps |
| `--virtio=CMDLINE` | Private writable VirtIO disk and a caller-supplied kernel command line |
| `--virtio-shell=COMMAND` | Private writable VirtIO disk and an initramfs shell |
| `--root-shell=COMMAND` | Read-only VirtIO SquashFS root and a shell after the initramfs mounts it |
| `--local-shell=COMMAND` | Read-only VirtIO SquashFS root using initramfs-tools with `boot=local` |
| `--save-local-shell=COMMAND` | Capture the PC and local root after running a command |
| `--save-virtio-shell=COMMAND` | Save the PC and private writable drive after the initramfs shell command |
| `--save-root-shell=COMMAND` | Save the PC and read-only drive after the mounted root shell command |
| `--load-virtio-shell=COMMAND` | Restore an OSVB capture from stdin and run a new command |

```
build/linux-app/osemu_linux '--ide=console=ttyS0 nokaslr noapic nosmp root=/dev/sda1 ro' initrd disk.raw < vmlinuz
build/linux-app/osemu_linux '--cdrom-shell=mkdir -p /mnt /proc /sys; mount -t proc proc /proc; mount -t sysfs sysfs /sys; mount -t devtmpfs devtmpfs /dev; modprobe isofs; cat /proc/partitions; mount -t iso9660 -o ro /dev/sr0 /mnt && ls /mnt/boot' amd64/initrd disc.iso < amd64/linux
build/linux-app/osemu_linux '--root-shell=cat /etc/alpine-release; readlink /proc/1/exe; grep " / " /proc/mounts; echo ROOT-$((6*7))' build/linux/initramfs-virt build/rootfs/alpine.squashfs < build/linux/vmlinuz-virt
```

The kernel and initrd must include the required device and filesystem
drivers. Both root shell modes run the normal initramfs initialization.
Ubuntu 24.04.4 mounted the Alpine 3.22.2 virt
ISO on `sr0` and listed its kernel, initramfs and bootloaders. Alpine
mounted the Cathedral ESP on `/dev/vda1` and found `BOOTX64.EFI`.
With the [minirootfs disk](tools/rootfs/), Alpine reported `3.22.2`,
`/bin/busybox` as PID 1, `/dev/vda / squashfs ro,relatime,errors=continue 0 0`
and `ROOT-42`. The latter run uses `init=/bin/sh` on the mounted root.

### Ubuntu Base

Use the [24.04.4 SquashFS disk](tools/rootfs/#ubuntu-base-24044)
and the matching amd64 netboot pair. The first two commands exercise
the initramfs and then Ubuntu's Bash inside the mounted filesystem.
The second pair boots and restores that filesystem as the guest root,
using `init=/bin/sh` as the first process after handoff.

```
build/linux-app/osemu_linux '--save-virtio-shell=mkdir -p /mnt /proc /sys; mount -t proc proc /proc; mount -t sysfs sysfs /sys; mount -t devtmpfs devtmpfs /dev; cat /proc/partitions; mount -t squashfs -o ro /dev/vda /mnt && cat /mnt/etc/os-release' build/ubuntu/amd64/initrd build/ubuntu-base/ubuntu.squashfs < build/ubuntu/amd64/linux > build/ubuntu.osvb
build/linux-app/osemu_linux "--load-virtio-shell=busybox chroot /mnt /bin/bash --noprofile --norc -c 'uname -r; cat /etc/lsb-release; ls -li /usr/bin/perl /usr/bin/perl5.38.2; echo UBUNTU-\$((6*7))'" < build/ubuntu.osvb
build/linux-app/osemu_linux '--save-local-shell=cat /etc/os-release; readlink /proc/1/exe; grep " / " /proc/mounts; ls -li /usr/bin/perl /usr/bin/perl5.38.2; echo LOCAL-$((5*7))' build/ubuntu/amd64/initrd build/ubuntu-base/ubuntu.squashfs < build/ubuntu/amd64/linux > build/local.osvb
build/linux-app/osemu_linux "--load-virtio-shell=uname -r; readlink /proc/1/exe; dpkg-query -W bash; /usr/bin/perl -e 'print 6*7, chr(10)'" < build/local.osvb
```

The mounted disk snapshot at step `0xeee6e98d` occupied `0x15d18a00`
bytes. A fresh process restored it and ran Bash, reporting kernel
`6.17.0-14-generic`, Ubuntu 24.04.4 LTS, inode 361 for both Perl names
and `UBUNTU-42`. The Ubuntu installer initrd can report missing Casper
overlay files on a local boot. The Base archive supplies a minimal
userspace, without those installer layers.

The local boot reported `/usr/bin/dash` as PID 1, `/dev/vda` mounted
read-only as `/` with SquashFS, and `LOCAL-35`. The checkpoint was
`0x15dbaf10` bytes at step `0x1996e81e7`. After restore, `dpkg-query`
reported Bash `5.2.21-2ubuntu4` and Perl printed `42`. This checks shell
handoff and userspace binaries. It skips the installer and systemd.
