# AArch64 direct Linux boot

The [loader](loader.omg) places an uncompressed Linux arm64 `Image`, a
[flattened device tree](tree.omg) and an optional initramfs in caller-owned
RAM. The CPU enters EL1 with the MMU off. X0 points to the DTB, X1–X3
are zero, and the kernel receives the original initramfs bytes. See the
[Linux arm64 boot protocol](https://docs.kernel.org/arch/arm64/booting.html).

The guest memory bank begins at `0x40000000`. The first 2 MiB hold
the DTB and optional framebuffer. The loader adds the kernel's text offset to `0x40200000`
and aligns the initramfs down to 2 MiB near the end of RAM. It checks the
kernel's declared memory footprint as well as the input byte length before
writing the guest image.

| Image length | Guest RAM | Upper address, exclusive |
| --- | ---: | --- |
| Up to 64 MiB | 256 MiB | `0x50000000` |
| Over 64 MiB, up to 128 MiB | 512 MiB | `0x60000000` |

The [ARM64 application](../../apps/arm64/main.omg) selects this profile.
Casper always selects 512 MiB to make room for the live system.
The independent initramfs limit is 128 MiB. The raw binary mode retains
the 64 MiB input limit. `--dtb` emits the DTB for the supplied Image and
initramfs without starting the CPU.

## ARM64 EDK2 from reset

Use an AArch64 QEMU virt firmware pair. The reference used the
following 64 MiB files distributed with QEMU 11.0.2.

| File | SHA-256 |
| --- | --- |
| edk2-aarch64-code.fd | `47765fe344818cbc464b1c14ae658fb4b854f5c2ceffa982411731eb4865594d` |
| edk2-arm-vars.fd | `b3b855c5a80310168051164986855692d1bdb06e67619856177965cd87c6774f` |

The board resets at EL1h with PC and X0–X30 zero, NZCV.Z set and
interrupts masked. The first two instructions branch to `0x1000` and
`0x50c8`. EDK2 finds the board's DTB at `0x40000000`, the start of
RAM. Firmware boots with no disk or a disk up to 128 MiB use 256 MiB
of RAM and a 10 billion step budget. Larger disks use 512 MiB and
100 billion steps. Supply those as regular files of whole 2,048-byte
sectors up to 8 GiB. The launcher reads the entire disk into memory.
PL031 is present. The first 64 MiB flash bank is
read-only code and the next is a private copy of the variable image.
The [flash model](../../machines/virt/nor.omg) handles 32-bit paired
commands, status, block lock queries, programming, 128-byte write
buffers and 256 KiB erase blocks. Variable changes are private by default.
OSAV v5 captures the private variable bank and pending flash commands.
Add [`--acpi`](#acpi-through-edk2) for firmware-installed ACPI tables.

From the repository root, substitute your local QEMU data directory.
The first invocation waits for `Shell> ` including its trailing space.
The second sends `ver` over PL011 and waits for the next prompt.

```
omega build --build-dir build/arm64/edk/app apps/arm64/build.omg
cd build/arm64/edk
app/osemu_arm64 --uefi-shell /opt/homebrew/share/qemu/edk2-arm-vars.fd </opt/homebrew/share/qemu/edk2-aarch64-code.fd >shell.serial
app/osemu_arm64 $'--uefi-dialog=Shell> \nver\nShell> ' /opt/homebrew/share/qemu/edk2-arm-vars.fd </opt/homebrew/share/qemu/edk2-aarch64-code.fd >ver.serial
```

For comparison, export exactly this board's DTB. The first prompt
appears after the EFI startup delay. Enter `ver` there and wait for
the second prompt, then use Ctrl-A and X to stop QEMU.

```
app/osemu_arm64 --uefi-dtb /opt/homebrew/share/qemu/edk2-arm-vars.fd </opt/homebrew/share/qemu/edk2-aarch64-code.fd >firmware.dtb
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 256M -nodefaults -display none -serial mon:stdio -rtc base=2026-01-01T00:00:00,clock=vm -dtb firmware.dtb -drive if=pflash,format=raw,unit=0,file=/opt/homebrew/share/qemu/edk2-aarch64-code.fd,readonly=on -drive if=pflash,format=raw,unit=1,file=/opt/homebrew/share/qemu/edk2-arm-vars.fd,snapshot=on >reference.serial
head -c 1858 reference.serial | cmp - shell.serial
head -c 2040 reference.serial | cmp - ver.serial
```

EDK2 stable202408 reported UEFI Interactive Shell v2.2 and UEFI v2.70.
Both emulators printed messages about unavailable optional firmware
services including ArmTrngLib and TPM support. The complete UART
prefixes matched, including those diagnostics and terminal escapes.

| Wait | Retired instructions | Serial SHA-256 |
| --- | ---: | --- |
| First prompt | `0x2cb4c556` | `badf5ab1fe86d57a17d226de4ba3b5f6390110fed3cc2ca960836be55a97c424` |
| Prompt after `ver` | `0x2cd5b9a1` | `4d82792c04cc72fb7037b71dcfb22cd313d88acc7a3939a114dc9d327120e7ef` |

### Send individual keys

Use `--uefi-dialog-raw=` to type bytes without adding Enter. Each
LF separates a literal wait from a literal input or vice versa.
Start and end with a wait. Each part must be nonempty and waits are
limited to 128 bytes. Input can include an explicit CR for Enter,
Tab or an arrow key such as ESC followed by `[B`. LF and NUL cannot
be sent in this format. A wait starts once the final input byte
enters the UART. The existing line dialogs still append CR.

The raw variants also support `--save-uefi-dialog-raw=`,
`--load-uefi-dialog-raw=` and `--resave-uefi-dialog-raw=`.
After restoring, `--load-uefi-send-raw=` and
`--resave-uefi-send-raw=` start with input.
The example below pauses EDK2 partway through typing `ver`, again
after the last letter, and finally sends Enter.

```
VARS=/opt/homebrew/share/qemu/edk2-arm-vars.fd
ROM=/opt/homebrew/share/qemu/edk2-aarch64-code.fd
app/osemu_arm64 $'--save-uefi-dialog-raw=Shell> \nve\n\x1b[06;09He' "$VARS" <"$ROM" >keys1.osav 2>keys1.log
app/osemu_arm64 $'--resave-uefi-send-raw=r\n\x1b[06;10Hr' "$ROM" <keys1.osav >keys2.osav 2>keys2.log
app/osemu_arm64 $'--load-uefi-send-raw=\r\nShell> ' "$ROM" <keys2.osav >keys3.serial 2>keys3.log
app/osemu_arm64 $'--uefi-dialog-raw=Shell> \nve\n\x1b[06;09He\nr\n\x1b[06;10Hr\n\r\nShell> ' "$VARS" <"$ROM" >keydirect.serial 2>keydirect.log
cmp keys3.log keydirect.log
```

Both runs stopped at the second prompt after `0x2cd74b39` retired
instructions. With this firmware, the first 1,898 bytes of `keys1.log`,
the first 17 of `keys2.log` and all 125 bytes of `keys3.serial`
reproduced the 2,040-byte uninterrupted transcript exactly.

### Keep the firmware boot order

Put `--vars-out=NEW.fd` first to write a new 64 MiB EDK2 variable
bank after matching the requested serial prompt. The guest UART stays
on stdout. With bare `--vars-out`, redirect stdout to a fresh file and
read serial output from stderr. Both forms work with `--uefi-shell`,
`--uefi-dialog`, `--load-uefi-dialog` and `--load-uefi-send`, including
mapped media and a writable target. For checkpoints use the ordinary
save options, which include the variable bank already.

The firmware template and code inputs stay unchanged. Keep the store
private. Check exit status before using any output file, especially
when also exporting a target. Separate output writes can fail
independently. On a cold restart, supply the exported bank in the
usual variable file position. No RAM or pending device commands are
restored during a cold restart.

This lab uses the Alpine ISO from the
[login lab](#from-firmware-reset-to-the-alpine-login-prompt), with
EDK2 stable202408. Run from `build/arm64/edk`. Start with no disk.
The firmware registered `UiApp` followed by `EFI Internal Shell`.
From the saved prompt move the shell to the front, then attach the
ISO in a new process. The input to the resumed command is the code
image plus the OSAV, which contains its own variable bank.

```
ROM=/opt/homebrew/share/qemu/edk2-aarch64-code.fd
VARS=/opt/homebrew/share/qemu/edk2-arm-vars.fd
ISO=../live/alpine-virt-3.22.2-aarch64.iso
app/osemu_arm64 '--save-uefi-dialog=Shell> ' "$VARS" <"$ROM" >shellvars.osav 2>shellvars.log
app/osemu_arm64 --vars-out=first.fd $'--load-uefi-send=bcfg boot mv 1 0\nShell> \nbcfg boot dump\nShell> ' "$ROM" <shellvars.osav >mv.serial
app/osemu_arm64 --map-iso $'--uefi-dialog=Shell> \nbcfg boot dump\nShell> ' first.fd "$ISO" <"$ROM" >isodump.serial
```

Check the listing. The tested firmware started `Boot0001` first and
listed the shell, `UiApp` and `UEFI Misc Device` in that order. The
last entry was the ISO at `0x0a000000`. The `bcfg` arguments below
are **positions** in this order. Verify them before moving the ISO
from position 2 to position 0.

```
app/osemu_arm64 --vars-out=bootiso.fd --map-iso $'--uefi-dialog=Shell> \nbcfg boot mv 2 0\nShell> \nbcfg boot dump\nShell> ' first.fd "$ISO" <"$ROM" >pick.serial
app/osemu_arm64 --map-iso '--uefi-dialog=GNU GRUB' bootiso.fd "$ISO" <"$ROM" >pickboot.serial
```

The last cold boot started `Boot0002` and reached GRUB after
`0x19b9de92` instructions. The same stores also worked with QEMU
11.0.2. To compare, run the command below once with `first.fd` and
once with `bootiso.fd`, changing `logfile=qvars.serial` to
`logfile=qboot.serial` on the second
run. Enter `bcfg boot dump` at the shell on the first run. Stop with
Ctrl-A then X after the next prompt, or after GRUB on the second run.

```
app/osemu_arm64 --uefi-dtb "$VARS" "$ISO" <"$ROM" >alpine.dtb
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 \
  -smp 1 -m 256M -nodefaults -display none \
  -chardev stdio,id=term,mux=on,signal=off,logfile=qvars.serial \
  -mon chardev=term,mode=readline -serial chardev:term \
  -rtc base=2026-01-01T00:00:00,clock=vm -dtb alpine.dtb \
  -drive if=pflash,format=raw,unit=0,file="$ROM",readonly=on \
  -drive if=pflash,format=raw,unit=1,file=first.fd,snapshot=on \
  -drive if=none,file="$ISO",readonly=on,format=raw,id=disk \
  -device virtio-blk-device,drive=disk,bus=virtio-mmio-bus.0
head -c 3549 qvars.serial | cmp - isodump.serial
head -c 956 qboot.serial | cmp - pickboot.serial
```

Both prefixes matched byte for byte. The first covers the complete
boot listing and the second prompt. The other ends at `GNU GRUB`.
The variable bank produced on resume had the same SHA-256 with
named and stdout export. An independent two-disk run saved at
`BdsDxe: starting` and restored to GRUB with mapped media. It produced
the same 64 MiB bank and OSAD as an uninterrupted copied-media run.

### Reboot through EDK2

By default, PSCI reset stops the runner. Put `--reboot` after any
RAM and clock options and before any `--map-iso` or target options
to return to firmware within the same step budget. Pass the flag
again when restoring a checkpoint. Direct Linux mode has no firmware
to restart and rejects the option.

The board preserves RAM, variable bytes, disk contents, counter time,
RTC time and clock phases. It regenerates the DTB at the base of RAM
and resets CPU registers, pending interrupts, UART, timer comparators,
VirtIO queues and NOR command state. An active serial wait continues,
but a partial match cannot span the reset. The runner stops if a
reset interrupts a partially submitted input line.

The PSCI conduit still reports version 0.2. In addition to
`SYSTEM_RESET`, it accepts the architectural warm reset requested by
[EDK2 ResetWarm](https://github.com/tianocore/edk2/blob/edk2-stable202408/ArmPkg/Library/ArmPsciResetSystemLib/ArmPsciResetSystemLib.c)
through `SYSTEM_RESET2`. Other reset types return invalid parameters.

Use `first.fd` from the boot order lab. Move the ISO to the front and
request a warm reset at the second shell prompt.

```
app/osemu_arm64 --reboot --map-iso $'--uefi-dialog=Shell> \nbcfg boot mv 2 0\nShell> \nreset -w\nGNU GRUB' first.fd "$ISO" <"$ROM" >warm.serial
```

The shell started from `Boot0001`. The runner reported a firmware
restart after `0x2d9a60c0` retired instructions and reached GRUB
from `Boot0002` after `0x47543f52`. With the QEMU command from the
boot order lab using `first.fd`, enter `bcfg boot mv 2 0`, then
`reset -w`. The first 4,028 serial bytes through `GNU GRUB` matched
in QEMU 11.0.2 and OsEmu. Their SHA-256 was
`92d89cb7df34834368a5b4a2d0a1fbace687a8964b6c43d31e97d4c111f975b7`.

Resuming from `--save-uefi-dialog=Shell> ` at the first prompt and
sending the same two lines with `--reboot` and `--load-uefi-send`
reproduced the final 1,441 bytes and both retirement counts. Omitting
`--reboot` on the same resume stopped with status 1 at the reset HVC.

The following test requests a reboot from inside the Alpine Linux
initramfs. It uses the original EDK2 variable template.

```
app/osemu_arm64 --reboot --map-iso $'--uefi-dialog=The highlighted entry will be executed automatically\nc\ngrub> \nlinux /boot/vmlinuz-virt earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rdinit=/bin/sh\ngrub> \ninitrd /boot/initramfs-virt\ngrub> \nboot\n~ # \n/bin/busybox reboot -f\nGNU GRUB' "$VARS" "$ISO" <"$ROM" >linux-reboot.serial
```

Linux printed `reboot: Restarting system`. The runner reported the
restart at `0x6bd1d33f` retired instructions, then started `Boot0001`
again and reached GRUB at `0x858a0c20`. Linux used the firmware
device tree in this test and reported the ACPI interpreter disabled.

### ACPI through EDK2

Add `--acpi` to a fresh firmware boot or `--uefi-dtb`, after any
`--reboot` and before `--map-iso` or target options. The default board
keeps its original DTB. Direct Linux entry has no firmware table loader.

EDK2 finds a [QEMU fw_cfg](https://www.qemu.org/docs/master/specs/fw_cfg.html)
MMIO node at `0x09020000`. Its byte stream exposes `etc/table-loader`,
`etc/acpi/tables` and `etc/acpi/rsdp`. The firmware performs allocation,
relocation, checksums and publication through EFI. There is no DMA
interface. The [board tables](../../machines/virt/acpi.omg) describe
one CPU, PSCI over HVC, GICv2, the generic timer, PL011 and only the
attached VirtIO devices. The MCFG has no PCI segments. Linux gets time
through EFI RTC services. See the [Linux ARM64 table guide](https://docs.kernel.org/arch/arm64/acpi_object_usage.html).

Use the Alpine ISO and firmware from the login lab below. In Bash or
Zsh, boot through GRUB with its default kernel options and log in
as the live image's root user.

```
ISO=../live/alpine-virt-3.22.2-aarch64.iso
ROM=/opt/homebrew/share/qemu/edk2-aarch64-code.fd
VARS=/opt/homebrew/share/qemu/edk2-arm-vars.fd
PLAN=$'localhost login: \nroot\nlocalhost:~# \nls /sys/firmware/acpi/tables; cat /proc/interrupts | grep -E "arch_timer|ttyAMA|virtio"; ls /dev/vd*; dmesg | grep -E "ACPI: Using|psci: probing|ttyAMA0 at|virtio_blk virtio0: \\[vda\\]"\nlocalhost:~# '
app/osemu_arm64 --acpi --map-iso "--uefi-dialog=$PLAN" "$VARS" "$ISO" <"$ROM" >acpi.serial 2>acpi.stop
app/osemu_arm64 --acpi --map-iso --save-uefi-at=22000000 "$VARS" "$ISO" <"$ROM" >acpi.osav 2>save.log
app/osemu_arm64 --map-iso "--load-uefi-dialog=$PLAN" "$ROM" "$ISO" <acpi.osav >resumed.serial 2>resumed.stop
tail -c +95 acpi.serial | cmp - resumed.serial
cmp acpi.stop resumed.stop
```

The save followed the 94-byte firmware banner. All 11,753 remaining
serial bytes and the stop at `0x24c48dde3` retired instructions matched.
OSAV v8 restores ACPI automatically. It inserts an eight-byte little-endian
word after RTC state with the selector in the low 16 bits and byte
cursor above it. The header's flag bit 6 marks a detached target.
The second queue, if present, follows the cursor. Restoring regenerates
the tables from the validated disk layout. Warm reset preserves the
profile and clears the selector and cursor.

For the QEMU comparison, use the command in the boot order lab above
with `-machine virt,accel=tcg,gic-version=2,acpi=on`, the original
`"$VARS"` in place of `first.fd` and the DTB generated here.

```
app/osemu_arm64 --acpi --map-iso --uefi-dtb "$VARS" "$ISO" <"$ROM" >alpine.dtb
```

Both guests listed APIC, DSDT, FACP, GTDT, MCFG and SPCR. Both
reported PSCI from ACPI, GIC routing, timer interrupt 27, VirtIO
interrupt 48, `ARMH0011:00` at `0x9000000` and 156,744 sectors on
`vda`. QEMU also published DBG2, IORT and PPTT. The
[installed Alpine disk](../../docs/arm64-disk.md) booted by itself
with `--acpi` and reached `ARMSETUP login: ` after mounting `vda2`.

### Saving and restoring firmware

Use an absolute step number. Each save writes the checkpoint to stdout
and sends serial output and the stop report to stderr. A restore needs
the same code image and optional disk. The private variables come from
the checkpoint. The restore validates the complete checkpoint, code
and media before applying any guest changes. The following commands
leave firmware files untouched. Use a fresh dialog plan on resume.

```
app/osemu_arm64 --save-uefi-at=350000003 /opt/homebrew/share/qemu/edk2-arm-vars.fd </opt/homebrew/share/qemu/edk2-aarch64-code.fd >phase.osav
app/osemu_arm64 --resave-uefi-at=490000007 /opt/homebrew/share/qemu/edk2-aarch64-code.fd <phase.osav >split.osav
app/osemu_arm64 --save-uefi-at=490000007 /opt/homebrew/share/qemu/edk2-arm-vars.fd </opt/homebrew/share/qemu/edk2-aarch64-code.fd >direct.osav
cmp direct.osav split.osav
app/osemu_arm64 $'--load-uefi-dialog=Shell> \nver\nShell> ' /opt/homebrew/share/qemu/edk2-aarch64-code.fd <split.osav
```

Both saves at 490,000,007 steps matched byte for byte, with SHA-256
`3911dcd2226687865617584df3a47922c772a5466cfe2de00fa859457a42175a`.
The resumed `ver` command reached the second prompt at the same PC
and retired instruction count as the cold boot.

Use `--save-uefi-dialog=PLAN` or `--resave-uefi-dialog=PLAN` to save
when the final serial wait matches. By default a failed wait writes
no checkpoint.
The plan belongs to the launcher, so each resume waits for *new* guest
output. This example takes two checkpoints and issues `ver` between them.
Use the same paths as above.

```
app/osemu_arm64 '--save-uefi-dialog=UEFI Interactive Shell v2.2' /opt/homebrew/share/qemu/edk2-arm-vars.fd </opt/homebrew/share/qemu/edk2-aarch64-code.fd >snap1.osav 2>snap1.log
app/osemu_arm64 $'--resave-uefi-dialog=Shell> \nver\nUEFI v2.70' /opt/homebrew/share/qemu/edk2-aarch64-code.fd <snap1.osav >snap2.osav 2>snap2.log
app/osemu_arm64 '--load-uefi-dialog=Shell> ' /opt/homebrew/share/qemu/edk2-aarch64-code.fd <snap2.osav >snap3.serial
head -c 1001 snap1.log >joined.serial
head -c 987 snap2.log >>joined.serial
cat snap3.serial >>joined.serial
cmp ver.serial joined.serial
```

The two captures stopped at `0x197b8066` and `0x2cc3ff07` retired
instructions. The final stop and all 2,040 serial bytes matched the
uninterrupted run.

If the saved prompt is already on screen, use `--load-uefi-send=PLAN`
or `--resave-uefi-send=PLAN`. The first line goes to the PL011 as
soon as the receiver has room. An empty first line presses Enter.
Continue with a literal wait and optional input and wait pairs.
Only output received after submitting the initial line can satisfy
the first wait. The resave form writes a checkpoint on the final
match and sends the serial transcript to stderr.

```
ROM=/opt/homebrew/share/qemu/edk2-aarch64-code.fd
VARS=/opt/homebrew/share/qemu/edk2-arm-vars.fd
app/osemu_arm64 '--save-uefi-dialog=Shell> ' "$VARS" <"$ROM" >send.osav 2>send.log
app/osemu_arm64 $'--load-uefi-send=ver\nShell> ' "$ROM" <send.osav
app/osemu_arm64 $'--resave-uefi-send=ver\nUEFI v2.70' "$ROM" <send.osav >sent.osav 2>sent.log
app/osemu_arm64 $'--save-uefi-dialog=Shell> \nver\nUEFI v2.70' "$VARS" <"$ROM" >direct.osav 2>direct.log
cmp sent.osav direct.osav
```

The two final checkpoints matched at step `0x2cc3ff07` with SHA-256
`3979bd4f4eea0c8799a32f6c3d237425384c297399d1e8aaf6c38bd9fcd05e47`.
For self-contained Linux checkpoints the equivalent options are
`--load-send=PLAN` and `--resave-send=PLAN`. To wait before sending
use `--load-dialog=PLAN` or `--resave-dialog=PLAN`.

The v5 payload between the RTC registers and sparse RAM holds two
64-bit FNV-1a fingerprints for code and media (zero for absent media),
five 64-bit fields for the flash command phase, error flags, start
offset, word count and words received, all 32 staged 32-bit words
and the entire 64 MiB variable image. All numbers are little-endian.
The code image and block disk remain external. Check their release
hashes separately and keep the checkpoint private.

### Saving at an unsupported ARM64 instruction

`--save-uefi-stop` starts from reset and `--resave-uefi-stop` continues
an OSAV. Both save only if the CPU reaches an unsupported instruction.
Append `=PLAN` to also save on a successful serial dialog. The launch
arguments, external media and output streams follow the firmware save
rules above. For example, use a checkpoint taken before the shell prompt
to wait for the prompt or preserve an earlier unsupported instruction.

```
app/osemu_arm64 '--resave-uefi-stop=Shell> ' /opt/homebrew/share/qemu/edk2-aarch64-code.fd <snap1.osav >next.osav 2>next.log
```

Check stderr for `unsupported=0x` and `saving step=0x`. Either kind of
successful save returns zero. For strict serial matching, continue to
use `--resave-uefi-dialog`. An unsupported instruction remains at the
saved PC. Interrupt entry and fetch translation are retained. The failed
attempt costs no step, CPU cycle or device time. With a core that now
implements the instruction, resume with a fresh plan for the remaining
UART interaction. The launcher skips capture during a partially injected
input line or on any other CPU or board stop. Budget exhaustion also
skips capture unless you pass `--save-on-budget`.

For the EDK2 shell example, `--resave-uefi-stop` and
`--resave-uefi-dialog` produced byte-identical checkpoints at
step `0x2cb4c556`. A three-instruction test ROM wrote one byte on
PL011 before an unsupported opcode. The stop checkpoint matched the
save at step 3 and another retry produced the same bytes.

### Continuing a long firmware run

Put these options after any `--vars-out`, `--server` and `--rtc` flags
and before the target disk or firmware mode. They can appear in any
order alongside `--acpi`, `--map-iso` and `--reboot`.

- `--steps=N` allows 1 to 1,000,000,000,000 steps per invocation.
  A resume adds the allowance to the saved step. Absolute
  `--save-uefi-at` and `--resave-uefi-at` use their existing profile
  limits and reject this option.
- `--progress` prints the absolute step, PC, retired count and timer
  counter to stderr every 100 million steps. Use `--progress=N` for
  powers of ten from 1 million through 10 billion. Saves send their
  serial output to stderr too, so omit this flag for a clean transcript.
  For attached VirtIO disks, `media_used` and `target_used` give the
  current 16-bit completion indices. They wrap at 65,536 requests
  and reset on queue reset. The writable drive adds `target_pages`
  and `target_limit` in 64 KiB pages and flags a failed allocation
  with `target_exhausted`. With `--profile`, the same line includes
  the current instruction word, cumulative sample count and the most
  frequently sampled page by lower bound. Progress values are hex.
- `--save-on-budget` lets a firmware dialog, send or stop capture
  succeed when the allowance runs out. Look for `budget exhausted`
  and `saving step=` before assuming the wait matched. A partially sent
  input line still prevents capture. When using a writable target,
  resume with the matching OSAD from the same run.

OSAV stores guest state. For a pending dialog the launcher also prints
`--save-on-budget=OFFSET,PREFIX` on stderr. Reuse that decimal option
with the **original plan** and its corresponding `--resave-uefi-` mode.
The launcher skips completed inputs, restores the matching prefix
and waits for new output. The offset must point to the first byte of a
wait, and the prefix must be shorter than the wait. The snapshot does
not contain a copy of the plan, so keep the plan alongside the log.

In the example below EDK2 received `ve` before the budget expired.
The next wait had started at byte 11 with 9 bytes already matched.
The stop report included `wait_offset=0xb`, `matched=0x9` and the
decimal continuation option shown below.

```
PLAN=$'Shell> \nve\n\x1b[06;09He\x1b[06;10H\nr\n\x1b[06;10Hr\n\r\nShell> '
app/osemu_arm64 --steps=750244642 --save-on-budget "--save-uefi-dialog-raw=$PLAN" "$VARS" <"$ROM" >partial.osav 2>partial.log
app/osemu_arm64 --save-on-budget=11,9 "--resave-uefi-dialog-raw=$PLAN" "$ROM" <partial.osav >resumed.osav 2>resumed.log
app/osemu_arm64 "--save-uefi-dialog-raw=$PLAN" "$VARS" <"$ROM" >uninterrupted.osav 2>uninterrupted.log
test -s resumed.osav && cmp resumed.osav uninterrupted.osav
```

The final 142 serial bytes and the complete guest checkpoint matched
the uninterrupted `ver` run. An offset of 12 returned status 2 without
writing a checkpoint. A separate ACPI boot of the Alpine virt ISO saved
at 22 million steps with progress every 10 million. The checkpoint
matched `--save-uefi-at=22000000` byte for byte.

### Sample guest execution

Add `--profile` to a UEFI boot or restore before the target or mode.
The [shared sampler](../../apps/profile/README.md) writes a cumulative
list of frequently sampled pages and PCs to stderr at the end of the
run. As with progress logs, capture stderr separately from stdout.

```
app/osemu_arm64 --profile --progress=1000000 --save-uefi-at=22000000 "$VARS" <"$ROM" >profile.osav 2>profile.log
```

The context is the low 48 bits of the active TTBR or zero before MMU
enablement. The instruction word comes from RAM using a copy of the
instruction TLB. Unmapped addresses, flash and MMIO report a zero
word. No sample changes guest state or reads a device.

In a 22 million step EDK2 boot all 338 samples matched with and without
progress logging. The OSAV matched the unprofiled boot. Restoring an
Ubuntu Server snapshot for one billion more steps gave 15,258 samples
and the same OSAV SHA-256 as the unprofiled run.

### Optional UEFI server profiles

Put `--server=1024`, `--server=2048`, `--server=3072` or `--server=4096`
before the firmware option to select 1 to 4 GiB of RAM and a 1 GHz CPU.
The 62.5 MHz timers tick once per 16 CPU steps, including during
firmware startup. Each server profile defaults to 100 billion steps
and enables PL031. Standard firmware options retain their original
memory size and timing.

Use the same profile on resume. Server profiles use OSAV v6 with the
same firmware payload as v5. The header requires RTC flag bit 1 and
stores the CPU phase in bits 2 through 5. This example saves at two
different phases of the counter and compares against a cold boot.

```
app/osemu_arm64 --server=1024 --save-uefi-at=50000003 /opt/homebrew/share/qemu/edk2-arm-vars.fd </opt/homebrew/share/qemu/edk2-aarch64-code.fd >early.osav
app/osemu_arm64 --server=1024 --resave-uefi-at=50000017 /opt/homebrew/share/qemu/edk2-aarch64-code.fd <early.osav >split.osav
app/osemu_arm64 --server=1024 --save-uefi-at=50000017 /opt/homebrew/share/qemu/edk2-arm-vars.fd </opt/homebrew/share/qemu/edk2-aarch64-code.fd >direct.osav
cmp split.osav direct.osav
```

Both captures at 50,000,017 steps had SHA-256
`be8d0daab41acb0cf397f33fed47f00a84f4c2bdc9d90c2f794e226c3f0ecfdf`.

RAM starts at physical address `0x40000000`. The 3 GiB profile ends
at `0xffffffff`. In the 4 GiB profile the last GiB lives above that
boundary. The DTB uses two cells for the size. This example takes
a checkpoint while EDK2 is executing above 4 GiB, then presses Enter
to skip the countdown and asks the shell for its memory map.

```
ROM=/opt/homebrew/share/qemu/edk2-aarch64-code.fd
VARS=/opt/homebrew/share/qemu/edk2-arm-vars.fd
app/osemu_arm64 --server=4096 --acpi '--save-uefi-dialog=or any other key to continue.' "$VARS" <"$ROM" >high.osav 2>high.log
app/osemu_arm64 --server=4096 --steps=1550000000 $'--resave-uefi-send=\nShell> \nmemmap\nShell> ' "$ROM" <high.osav >follow.osav 2>follow.log
app/osemu_arm64 --server=4096 --acpi --steps=2000000000 $'--save-uefi-dialog=or any other key to continue.\n\nShell> \nmemmap\nShell> ' "$VARS" <"$ROM" >full.osav 2>full.log
test -s follow.osav && cmp follow.osav full.osav
```

Both captures matched with SHA-256
`5eec0f7501f294db79ddb483b3de30ff211131151000f6ae55df18d2133dc3fd`.
The resumed shell reported 4,294,967,296 bytes and stopped at
`0x13fdd3c34`. Restoring with `--server=3072` rejected the mismatched
RAM size. A fresh 3 GiB boot reported 3,221,225,472 bytes at
`0xffdd3c34`. A separate Alpine 3.22.2 virt ISO boot with `--server=4096`,
`--acpi` and `--map-iso` found the ACPI RSDP at `0x13cb43018`.
Linux reported 4,194,304 KiB of physical memory and a Normal zone
from `0x100000000` through `0x13fffffff`. The initramfs shell read
`MemTotal: 4008176 kB` in `/proc/meminfo` after reservations.

### From firmware reset to the Alpine login prompt

Use the Alpine 3.22.2 virt ISO linked below. Keep the ISO intact and
start in `build/arm64/edk/` after building the app above. The firmware
reads the EFI loader over VirtIO, GRUB selects Linux virt, and Linux
starts OpenRC. This test stops at getty without sending credentials.

```
app/osemu_arm64 '--uefi-dialog=localhost login: ' /opt/homebrew/share/qemu/edk2-arm-vars.fd ../live/alpine-virt-3.22.2-aarch64.iso </opt/homebrew/share/qemu/edk2-aarch64-code.fd >alpine.serial
app/osemu_arm64 --uefi-dtb /opt/homebrew/share/qemu/edk2-arm-vars.fd ../live/alpine-virt-3.22.2-aarch64.iso </opt/homebrew/share/qemu/edk2-aarch64-code.fd >alpine.dtb
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 256M -nodefaults -display none -serial mon:stdio -rtc base=2026-01-01T00:00:00,clock=vm -dtb alpine.dtb -drive if=pflash,format=raw,unit=0,file=/opt/homebrew/share/qemu/edk2-aarch64-code.fd,readonly=on -drive if=pflash,format=raw,unit=1,file=/opt/homebrew/share/qemu/edk2-arm-vars.fd,snapshot=on -drive if=none,file=../live/alpine-virt-3.22.2-aarch64.iso,readonly=on,format=raw,id=disk -device virtio-blk-device,drive=disk,bus=virtio-mmio-bus.0 >reference.serial
head -c 10709 reference.serial | cmp - alpine.serial
```

The ISO SHA-256 was
`096a0ce0d9cf3489d5d284d4e3c55c499727318b11da41f9de726d0f2e11b50c`.
OsEmu reached `localhost login: ` at PC `0xffff8000808426b4` after
`0x23ca68a7b` retired instructions. All 10,709 bytes from the firmware
banner through the trailing space matched QEMU, including GRUB's menu
and terminal escapes. The serial SHA-256 was
`c21ea736d93908d0213b297a8228369fcc0dea66aca00ebb49d5a38e0bc0c138`.

A second run saved just after GRUB handed control to Linux. The
resumed system reached the same login prompt at the same instruction
count. The 5,917 guest bytes before the save and the 4,792 bytes
after it matched the uninterrupted transcript.

```
app/osemu_arm64 --save-uefi-at=1000000003 /opt/homebrew/share/qemu/edk2-arm-vars.fd ../live/alpine-virt-3.22.2-aarch64.iso </opt/homebrew/share/qemu/edk2-aarch64-code.fd >alpine.osav 2>alpine.log
app/osemu_arm64 '--load-uefi-dialog=localhost login: ' /opt/homebrew/share/qemu/edk2-aarch64-code.fd ../live/alpine-virt-3.22.2-aarch64.iso <alpine.osav >resumed.serial
head -c 5917 alpine.log >joined.serial
cat resumed.serial >>joined.serial
cmp alpine.serial joined.serial
```

### Ubuntu Server from firmware reset

Place the verified [Ubuntu Server ARM64 ISO](#ubuntu-server-live-iso-with-casper)
in `build/arm64/casper/`. Run these commands from `build/arm64/edk/`.
EDK2 loads GRUB from the intact ISO. The serial dialog opens GRUB's
command line with `c`, then selects the HWE kernel and initrd with a
PL011 console. Casper mounts the live installer root. The kernel runs
`/bin/sh` there as PID 1. This stops before launching the installer.

```
app/osemu_arm64 $'--uefi-dialog=The highlighted entry will be executed automatically\nc\ngrub> \nlinux /casper/hwe-vmlinuz earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rootfstype=ramfs boot=casper ro init=/bin/sh\ngrub> \ninitrd /casper/hwe-initrd\ngrub> \nboot\njob control turned off\nuname -mr; readlink /proc/1/exe; grep \' /cdrom \' /proc/mounts; grep \' / \' /proc/mounts | cut -c1-170; cat /cdrom/.disk/info; head -2 /etc/os-release; echo CASPER-$((6*7))\nCASPER-42' /opt/homebrew/share/qemu/edk2-arm-vars.fd ../casper/ubuntu-24.04.5-live-server-arm64.iso </opt/homebrew/share/qemu/edk2-aarch64-code.fd >ubuntu.serial
app/osemu_arm64 --uefi-dtb /opt/homebrew/share/qemu/edk2-arm-vars.fd ../casper/ubuntu-24.04.5-live-server-arm64.iso </opt/homebrew/share/qemu/edk2-aarch64-code.fd >ubuntu.dtb
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 512M -nodefaults -display none -serial mon:stdio -rtc base=2026-01-01T00:00:00,clock=vm -dtb ubuntu.dtb -drive if=pflash,format=raw,unit=0,file=/opt/homebrew/share/qemu/edk2-aarch64-code.fd,readonly=on -drive if=pflash,format=raw,unit=1,file=/opt/homebrew/share/qemu/edk2-arm-vars.fd,snapshot=on -drive if=none,file=../casper/ubuntu-24.04.5-live-server-arm64.iso,readonly=on,format=raw,id=disk -device virtio-blk-device,drive=disk,bus=virtio-mmio-bus.0 >reference.serial
```

For QEMU, press `c` at the menu and enter these three commands at
successive `grub>` prompts. Enter the last line at the shell prompt.
Use Ctrl-A and X to quit after the command returns.

```
linux /casper/hwe-vmlinuz earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rootfstype=ramfs boot=casper ro init=/bin/sh
initrd /casper/hwe-initrd
boot
uname -mr; readlink /proc/1/exe; grep ' /cdrom ' /proc/mounts; grep ' / ' /proc/mounts | cut -c1-170; cat /cdrom/.disk/info; head -2 /etc/os-release; echo CASPER-$((6*7))
```

Linux reported `efi: EFI v2.7 by EDK II`. The command reported
`7.0.0-31-generic aarch64`, `/usr/bin/dash`, read-only ISO9660 at
`/cdrom` on `/dev/vda1`, the writable installer overlay and Ubuntu
24.04.5 LTS. OsEmu matched `CASPER-42` at PC `0xffff800081086bb8`
after `0x664a61584` instructions. The 434 output bytes from the
kernel version through the marker matched QEMU byte for byte.
The boot timing and input echoes differ. With QEMU 11.0.2, the final
prompt and monitor termination message added 22 bytes after the marker.

```
tail -c 434 ubuntu.serial >ubuntu.result
tail -c 456 reference.serial | head -c 434 | cmp - ubuntu.result
shasum -a 256 ubuntu.result
```

Expected SHA-256 is
`77f290b7e7830ed335078a5a153a3b159f620a9655d188eae790edc941312e12`.

### Read-only ISO mapping

For firmware boots and restores, put `--map-iso` after any `--server`
option and before any writable target options. The last argument must
be a regular ISO file containing whole 2,048-byte sectors, from one
sector through 8 GiB. The default launcher copies the file.

With this option, the host maps the ISO read-only. **Keep the ISO
unchanged and untruncated until the process exits.** External edits
may become visible to the guest and truncation can fault the host.
The device gets an immutable byte slice and copies only requested data
into guest RAM. Saving or loading OSAV still scans the entire ISO to
check the media fingerprint. Either input method can restore the
other's checkpoints.

Run in `build/arm64/edk` with the Ubuntu Server image above.

```
ROM=/opt/homebrew/share/qemu/edk2-aarch64-code.fd
VARS=/opt/homebrew/share/qemu/edk2-arm-vars.fd
ISO=../casper/ubuntu-24.04.5-live-server-arm64.iso
/usr/bin/time -l app/osemu_arm64 --server=2048 '--uefi-dialog=GNU GRUB' "$VARS" "$ISO" <"$ROM" >copied.grub
/usr/bin/time -l app/osemu_arm64 --server=2048 --map-iso '--uefi-dialog=GNU GRUB' "$VARS" "$ISO" <"$ROM" >mapped.grub
cmp copied.grub mapped.grub
```

On macOS the two boots reached the same PC `0xbfdd3c34` after
`0x14d0bea68` instructions with identical 956-byte serial logs.
Maximum resident set size through that stop fell from 4,041,916,416
to 221,118,464 bytes. Usage later in the installer depends on how many
pages the guest and host touch.

### Writable VirtIO disk alongside an installer

Insert two options before the UEFI mode and after any `--server` and
`--map-iso` options.
Use `--target=GIB,MIB` for a blank disk or `--target-osad=FILE` for a
previously exported [OSAD](../../devices/ata_stream/). Follow either
with `--target-out=NEW.osad`. The first number sets the logical size in
GiB (1–2,047). The second sets the allocation budget in MiB (1–65,536,
up to the logical size). Each touched 64 KiB page consumes one slot.
Writes that exceed the budget report a guest I/O error.

The optional boot image stays read-only at `0x0a000000` on SPI 16.
The target uses `0x0a000200`, SPI 17 and its own queue and device ID.
The launcher uses private memory and exports the target only on a
successful stop. It refuses to overwrite an existing file. Check the
exit status before using either output. A host I/O error can leave an
incomplete file.

The following lab writes to the first sector of a **new blank guest
disk**. Use the Alpine virt ISO from the login lab above and run in
`build/arm64/edk/` with Bash or Zsh. GRUB starts the unmodified kernel
and initramfs. The serial commands load both VirtIO modules and list
the guest partitions. Leave the blank target option in the first boot.

```
ROM=/opt/homebrew/share/qemu/edk2-aarch64-code.fd
VARS=/opt/homebrew/share/qemu/edk2-arm-vars.fd
ISO=../live/alpine-virt-3.22.2-aarch64.iso
BOOT=$'The highlighted entry will be executed automatically\nc\ngrub> \nlinux /boot/vmlinuz-virt earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rdinit=/bin/sh\ngrub> \ninitrd /boot/initramfs-virt\ngrub> \nboot\n~ # \n/bin/busybox mount -t devtmpfs devtmpfs /dev\n~ # \n/bin/busybox mount -t proc proc /proc\n~ # \nmodprobe virtio_mmio\n~ # \nmodprobe virtio_blk\n~ # \n/bin/busybox cat /proc/partitions\n~ # '
WRITE=$'\necho ARM64-DISK-42 >/dev/vdb\n~ # \n/bin/busybox sync\n~ # '
READ=$'/bin/busybox head -c 14 /dev/vdb\nARM64-DISK-42'
app/osemu_arm64 --target=8,8 --target-out=saved.osad "--save-uefi-dialog=$BOOT$WRITE" "$VARS" "$ISO" <"$ROM" >saved.osav 2>saved.log
app/osemu_arm64 --target-osad=saved.osad --target-out=resumed.osad "--load-uefi-send=$READ" "$ROM" "$ISO" <saved.osav >resumed.serial
app/osemu_arm64 --target-osad=saved.osad --target-out=booted.osad "--uefi-dialog=$BOOT"$'\n'"$READ" "$VARS" "$ISO" <"$ROM" >booted.serial
cmp saved.osad resumed.osad
cmp saved.osad booted.osad
shasum -a 256 saved.osad
```

Alpine reported 78,372 KiB for `vda` and 8,388,608 KiB for `vdb`.
The checkpoint captured step `0x6ed3b8b9`. The resumed guest and a
separate cold boot both read `ARM64-DISK-42`. All three disk exports
were 68,096 bytes with SHA-256
`4cc915abf21e5dad508d1fe87cc27b4cff2652973a7ccb094285b320da25c2cd`.

OSAV v7 keeps the v5 or v6 firmware profile and adds 2,152 bytes after
the board registers. These contain the second transport, its exhaustion
flag and the canonical OSAD header including the disk checksum. Keep
the matching OSAD beside the checkpoint. Restoring the lab with a
different blank 8 GiB disk returned status 2 before any guest output.
The original single-drive modes retain their previous formats.

The target can also boot alone. An EDK2 shell test converted the FAT
disk from [the ESP generator](../../tools/esp/) with
[`osad_raw --from-raw=16`](../../tools/osad-raw/). The shell wrote
`TARGET.TXT` on `fs0:`, resumed from the saved pair and read it back.
Converting the updated OSAD to raw and extracting the file with 7-Zip
independently confirmed the UTF-16LE contents.

The [offline installation lab](../../docs/arm64-disk.md) uses the
stock Alpine live system to partition a blank target and install an
EFI loader, Linux and an ext4 root.

### Grow a writable target's page allowance

Put `--target-budget=MIB` before `--target-osad=FILE` to reserve more
64 KiB slots for a cold boot or a firmware restore. This sets the total
allowance in MiB. The guest sees the same sectors and partition table.
The allowance must cover the original budget and stay within both
the logical size and 65,536 MiB.

Resume with the **original pair**. The launcher verifies the original
slot count, geometry and page records against the saved guest before
making the extra slots available. After a successful save, use both new
files together. The new OSAD also works without `--target-budget`.

The following example reuses `saved.osad` from the Alpine sector test
above. It increases the allowance from 8 MiB to 256 MiB during a restore
and compares the result with setting the larger allowance at reset.

```
app/osemu_arm64 --acpi --map-iso --target-osad=saved.osad --target-out=initial.osad --save-uefi-at=22000000 "$VARS" "$ISO" <"$ROM" >initial.osav
app/osemu_arm64 --map-iso --target-budget=256 --target-osad=initial.osad --target-out=grown.osad --resave-uefi-at=26000000 "$ROM" "$ISO" <initial.osav >grown.osav
app/osemu_arm64 --acpi --map-iso --target-budget=256 --target-osad=saved.osad --target-out=larger.osad --save-uefi-at=26000000 "$VARS" "$ISO" <"$ROM" >larger.osav
cmp larger.osad grown.osad
cmp larger.osav grown.osav
cmp -i 2048 saved.osad grown.osad
```

Both pairs matched at 26 million steps. The last check skipped the
OSAD header, where the slot count and checksum changed, and compared
all original page records including the marker. Substituting the grown
disk for the original, substituting a blank disk of the original size,
shrinking the allowance or exceeding the logical size each returned 2
with empty stdout and no target export.

### Ubuntu Server installer through systemd

For a second writable disk, ACPI and the installer's guided
partitioning screens, follow the [ARM64 Ubuntu Server disk lab](../../docs/arm64-ubuntu.md).
The commands below use only a read-only ISO.

Use the same ISO, firmware and working directory as above. The 2 GiB
server profile runs the normal installer init sequence. The GRUB command
line keeps the serial console and lets Casper start the live root's
systemd. Each invocation defaults to 100 billion steps. Allow
several GiB on the host for checkpoints. Run these examples in Bash
or Zsh so the dialog strings contain actual newlines and escapes.

```
ROM=/opt/homebrew/share/qemu/edk2-aarch64-code.fd
VARS=/opt/homebrew/share/qemu/edk2-arm-vars.fd
ISO=../casper/ubuntu-24.04.5-live-server-arm64.iso
app/osemu_arm64 --server=2048 $'--save-uefi-dialog=The highlighted entry will be executed automatically\nc\ngrub> \nlinux /casper/hwe-vmlinuz earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rootfstype=ramfs boot=casper ro\ngrub> \ninitrd /casper/hwe-initrd\ngrub> \nboot\nsystemd[1]: Detected architecture arm64.' "$VARS" "$ISO" <"$ROM" >sub.osav 2>sub.stop
app/osemu_arm64 --server=2048 --resave-uefi-at=94380000000 "$ROM" "$ISO" <sub.osav >network.osav 2>network.stop
app/osemu_arm64 --server=2048 '--resave-uefi-stop=Ubuntu 24.04.5 LTS ubuntu-server ttyAMA0' "$ROM" "$ISO" <network.osav >login.osav 2>login.stop
app/osemu_arm64 --server=2048 '--resave-uefi-stop=waiting for cloud-init...' "$ROM" "$ISO" <login.osav >init.osav 2>init.stop
```

Linux `7.0.0-31-generic` reported EFI v2.7 by EDK II and 2,097,152 KiB
of memory. At guest time 20.801063 seconds, PID 1 reported
`Detected architecture arm64.` after starting systemd 255.4. This first
checkpoint contained 542,646,352 bytes at step `0x66f8d610a`.
On resume, systemd discovered `/dev/ttyAMA0` and started cloud-init's
network stage.

This boot exercises `USRA v1.2s,v0.2s,#8` at EL0. Starting from step
94,360,000,000, a core without `USRA` stopped there after 94,366,855,666
retired instructions. The `--resave-uefi-stop` capture preserved PC
`0xb7e66b193cec`. Resuming on the updated core to step 94,380,000,000
produced the same complete OSAV as running those 20 million steps on
the updated core directly. Both files had SHA-256
`e63b4e6e831e1fb6d225359dd979e58eebfdc23fe333a606142e5ac86058de71`.
The [ARM64 shift comparison](../../tools/arm-shifts/) tests that
instruction family independently.

The staged boot resumed through two further CPU stops before reaching
the serial banner. An EL0 process converted an unsigned integer to
double with FPCR.FZ set. Another used IC IVAU with SCTLR_EL1.UCI set.
After both fixes, systemd reached its login target and the guest
printed `Ubuntu 24.04.5 LTS ubuntu-server ttyAMA0` at step
`0x1aa5618d95`. Check each stop log before continuing. A line containing
`unsupported=` means the checkpoint preserves the faulting instruction
and the serial wait has yet to match.

The installer next exercised `FABD D23,D0,D26` at EL0. The staged run
resumed at `0xbf74e7e29af0` after adding the instruction. The client
printed `connecting...` and `waiting for cloud-init...`. This last
checkpoint contained 1,555,837,768 bytes at step `0x28913cf726`.
The [floating-point comparison](../../tools/arm-fp/) checks FABD against
QEMU independently. The commands above show the sequence for a current
build. The recorded boot used additional save and resume points at the
earlier unsupported instructions.

### Subiquity language chooser

Continue from `init.osav` in the same directory. The first wait matches
the terminal cursor at the rich mode button. An empty input line sends
Enter. The second wait matches the cursor at English on the completed
language screen. This leaves the installer at that screen. The only disk
attached to this guest is the read-only installer ISO.

```
app/osemu_arm64 --server=2048 $'--load-uefi-dialog=\x1b[22;29H\x1b[?25h\n\n\x1b[10;19H\x1b[?25h' "$ROM" "$ISO" <init.osav >language.serial 2>language.stop
```

For an independent screen comparison, QEMU 11.0.2 used direct Linux
entry with the same HWE kernel, initrd and read-only ISO. Prepare
`hwe-Image`, `hwe-initrd` and `hwe.dtb` as in the
[Casper lab](#ubuntu-server-live-iso-with-casper). In `build/arm64/casper/`
run the following command. Choose rich mode with Enter when prompted
and exit with Ctrl-A then X at the language selector.

```
qemu-system-aarch64 -icount shift=0,sleep=off -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 2048M -nodefaults -display none -serial mon:stdio -rtc base=2026-01-01T00:00:00,clock=vm -kernel hwe-Image -initrd hwe-initrd -dtb hwe.dtb -drive if=none,file=ubuntu-24.04.5-live-server-arm64.iso,readonly=on,format=raw,id=disk -device virtio-blk-device,drive=disk,bus=virtio-mmio-bus.0 -append 'earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rootfstype=ramfs boot=casper ro' >qsub2048.serial
```

Return to `build/arm64/edk/` and run the [terminal tool](../../tools/terminal/).
The prompts move the cursor and make it visible after drawing each
page. Stopping at these sequences skips differences in spinner duration
and any later messages from the emulator or QEMU monitor.

```
omega build --build-dir grid ../../../tools/terminal/build.omg
choose=$'--until=\x1b[22;29H\x1b[?25h'
language=$'--until=\x1b[10;19H\x1b[?25h'
grid/terminal_grid "$choose" <language.serial >choose.grid
grid/terminal_grid "$choose" <../casper/qsub2048.serial >qchoose.grid
grid/terminal_grid "$language" <language.serial >language.grid
grid/terminal_grid "$language" <../casper/qsub2048.serial >qlanguage.grid
grid/terminal_grid --ppm "$language" <language.serial >language.ppm
grid/terminal_grid --ppm "$language" <../casper/qsub2048.serial >qlanguage.ppm
cmp choose.grid qchoose.grid
cmp language.grid qlanguage.grid
cmp language.ppm qlanguage.ppm
shasum -a 256 choose.grid language.grid language.ppm
```

OsEmu stopped at `0xffff800081086bb8` after 203,166,830,003 retired
instructions across the staged boot. Both 80 by 24 text pages and the
960 by 480 image rendered by the same Omega terminal matched QEMU's
serial transcript byte for byte.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `choose.grid` | 714 | `bf272a8710a9bad58c0d9e3c66cd29d46d7c03eddbc0972391503867f798d8f9` |
| `language.grid` | 1,752 | `fa3c441b3db75c4e34f85fe6f0f3151e435c4df7065a5e6d741a5c002a23e226` |
| `language.ppm` | 1,382,415 | `0bb100966f963f9b718cdab2255f27d3b64ac4f6f5addce72298c9a470eff5af` |

## Alpine live boot through getty

`--live-login` runs Alpine's normal initramfs, BusyBox init, OpenRC and
serial getty. It stops at the first `localhost login: ` prompt and sends
no credentials. The kernel and initramfs come from the same ISO that the
guest reads as a whole, read-only VirtIO block device. The matching
release netboot initramfs lacks the ISO filesystem module required here.
This path starts at the Linux entry point and bypasses the ISO's EFI loader.

Use the [Alpine 3.22.2 aarch64 virt ISO](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/aarch64/alpine-virt-3.22.2-aarch64.iso)
and [checksum](https://dl-cdn.alpinelinux.org/alpine/v3.22/releases/aarch64/alpine-virt-3.22.2-aarch64.iso.sha256).
Place both in `build/arm64/live/`. Start in the OsEmu checkout. The
extraction commands use libarchive tar, available as `tar` on macOS
and `bsdtar` on many Linux systems.

```
omega build --compare-tests apps/arm64/build.omg
omega build --build-dir build/arm64/live/app apps/arm64/build.omg
cd build/arm64/live
shasum -a 256 -c alpine-virt-3.22.2-aarch64.iso.sha256
tar xOf alpine-virt-3.22.2-aarch64.iso boot/vmlinuz-virt >vmlinuz-virt
tar xOf alpine-virt-3.22.2-aarch64.iso boot/initramfs-virt >initramfs-virt
app/osemu_arm64 --gzip-payload <vmlinuz-virt >Image.gz
gzip -dc Image.gz >Image
app/osemu_arm64 --live-login initramfs-virt alpine-virt-3.22.2-aarch64.iso <Image
```

The 256 MiB guest found `vda` with 156,744 sectors, installed 28
packages in RAM, started OpenRC 0.62.6 and verified the modloop. The
serial banner identified Alpine Linux 3.22 with kernel 6.12.51-0-virt
on aarch64 at `/dev/ttyAMA0`. OpenRC reported clock skew in both
OsEmu and QEMU. With the files above, OsEmu reached the prompt at
PC `0xffff8000808426b4` after `0x1f0b69964` retired instructions.

Use `--live-dialog=PLAN` to wait for a different literal or to drive
a serial conversation. A plan alternates nonempty output substrings
(up to 128 bytes each) and input lines separated by LF. It ends with
a wait. Each input line gains a carriage return on the PL011. A
single wait sends no input. Keep secrets out of command arguments.

To checkpoint before login, use an absolute step in the range 1 through
10,000,000,000. The OSAV contains the read-only disk. The saved-step
run writes guest output to stderr. A new dialog watches only bytes
emitted after the checkpoint.

```
app/osemu_arm64 --save-live-at=6000000000 initramfs-virt alpine-virt-3.22.2-aarch64.iso <Image >openrc.osav
app/osemu_arm64 '--load-dialog=localhost login: ' <openrc.osav
```

For a reference run with the same DTB and first VirtIO MMIO slot,
use these commands in the same directory. At the login prompt,
Ctrl-A then X quits QEMU.

```
app/osemu_arm64 --live-dtb initramfs-virt alpine-virt-3.22.2-aarch64.iso <Image >live.dtb
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 256M -nodefaults -display none -serial mon:stdio -kernel Image -initrd initramfs-virt -dtb live.dtb -drive if=none,file=alpine-virt-3.22.2-aarch64.iso,readonly=on,format=raw,id=disk -device virtio-blk-device,drive=disk,bus=virtio-mmio-bus.0 -append 'earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr modules=virtio_mmio,virtio_blk,loop,squashfs,isofs'
```

The last 104 serial bytes from QEMU 11.0.2 and OsEmu matched through
the trailing space of the login prompt. Their SHA-256 was
`f2d982f512acaea15af12b3f6061a4a9b0c84bc39a0d7c30e410224c6c145fd7`.
Earlier messages include timestamps that differ between machines.

## Deterministic guest clock

Prefix a new Linux boot or DTB request with `--rtc` to install a
[PL031](../../devices/pl031/) at `0x09010000`. Time starts at
2026-01-01 00:00:00 UTC and follows virtual ticks, including WFI
advances. Host time, time zone and elapsed wall time have no effect.
Firmware boots always have a PL031 with the same default epoch.

Use `--rtc=YYYY-MM-DD` for midnight UTC on any valid date in 2000
through 2099. On firmware boots put it after any `--server` option
and before `--map-iso` or target options. For direct Linux, use it
in place of `--rtc`. Resumes use the saved clock and reject a date
override. In the 1 GiB firmware profile, starting on 2024-02-29 and
resuming step 50,000,003 to 50,000,017 produced the same complete
OSAV as a direct run to the latter step.

Run these examples with the Alpine files above in `build/arm64/live/`.

```
app/osemu_arm64 --rtc '--shell=/bin/busybox date -u' initramfs-virt <Image
app/osemu_arm64 --rtc --live-login initramfs-virt alpine-virt-3.22.2-aarch64.iso <Image
app/osemu_arm64 --rtc --save-prompt initramfs-virt <Image >rtc.osav
app/osemu_arm64 '--load-shell=/bin/busybox date -u' <rtc.osav
app/osemu_arm64 --rtc=2024-02-29 '--shell=/bin/busybox date -u +%Y-%m-%d' initramfs-virt <Image
```

Linux registered `rtc0` and set its initial time to 00:00:07 UTC in
this run. The direct and resumed shell commands both returned
`Thu Jan  1 00:00:14 UTC 2026`. The last command printed `2024-02-29`.
A saved guest carries the presence
and state of its RTC. Omit `--rtc` for all resume operations. Existing
OSAV v1 guests continue to run and save without a clock, while standard
boards with a clock use OSAV v2. The Ubuntu systemd profile below uses
OSAV v3 to store both the timer ratio and the optional RTC.

## Ubuntu 24.04.5 netboot example

Use the [official arm64 netboot tarball](https://cdimage.ubuntu.com/ubuntu/releases/24.04/release/ubuntu-24.04.5-netboot-arm64.tar.gz)
from the [Ubuntu 24.04 release directory](https://cdimage.ubuntu.com/ubuntu/releases/24.04/release/).
Extract `arm64/linux` and `arm64/initrd` as `linux` and `initrd` in
`build/arm64/ubuntu`. All commands below run from the OsEmu repository root.

```
omega build --compare-tests firmware/arm64/build.omg
omega build --build-dir build/arm64/ubuntu/bin apps/arm64/build.omg
build/arm64/ubuntu/bin/osemu_arm64 --zstd-payload <build/arm64/ubuntu/linux >build/arm64/ubuntu/Image.zst
```

The payload option checks the EFI zboot header, compression tag, member
range and frame magic. Use a Zstandard decoder to decompress `Image.zst`
to `Image` in the same directory. For a gzip zboot kernel such as
Alpine's `vmlinuz-virt`, use `--gzip-payload` and a gzip decoder instead.
Keep the initramfs in its original form.

```
build/arm64/ubuntu/bin/osemu_arm64 --dtb build/arm64/ubuntu/initrd <build/arm64/ubuntu/Image >build/arm64/ubuntu/ubuntu.dtb
build/arm64/ubuntu/bin/osemu_arm64 '--shell=/bin/busybox uname -m; echo UBUNTU-$((7*6))' build/arm64/ubuntu/initrd <build/arm64/ubuntu/Image
```

This starts the shell in Ubuntu's installer initramfs. It does not run an
installation or require a network connection. For the larger direct boot
profile the command line includes `rootfstype=ramfs`. A 512 MiB QEMU virt
reference boot reached a shell but reported an initramfs write failure
with the default tmpfs limit. Selecting [ramfs](https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html)
allowed the complete archive to unpack. With 256 MiB the reference kernel
could not find `/bin/sh`.

With the fixtures below, both OsEmu and QEMU virt unpacked the original
initramfs and ran the command through the PL011 console. Check for the
two output lines `aarch64` and `UBUNTU-42`, followed by the next shell
prompt. The OsEmu reference run reported `shell prompt returned` at PC
`0xffff800081086bb8` after `0x7e27380e` retired instructions.

### Local fixture identification

The 24.04.5 sample contained Linux `7.0.0-31-generic`, with a 4 KiB page
granule and zero text offset. The following SHA-256 values identify the
exact local inputs. The release directory's checksum list did not include
the netboot tarball.

| File | Bytes | Local SHA-256 |
| --- | ---: | --- |
| linux | 17,656,200 | `3f18b4b8d4da3ed5efd9b3ad0ed4ab3286178ded979bfdcbd759cc30eb805ce4` |
| Image | 72,220,672 | `8f69c3fcaddd2c1531cce0a0f664958efc3a580d4df7ed0f6e1ed781998514f2` |
| initrd | 81,844,732 | `497a7270e046426571cd6a2af1e43e03c6ddc8fcb691dec6aa6480f712fed517` |

## Capturing the Linux framebuffer

`--fb-shell=COMMAND` boots the same initramfs shell as `--shell=COMMAND`
with a [simple framebuffer](https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/display/simple-framebuffer.yaml)
in `/chosen`. The guest gets an 800×600 XRGB8888 display at physical
address `0x40010000`, with a 3,200-byte stride. A `no-map` reservation
covers 1,920 KiB, ending before the kernel. The PL011 remains the serial
console. When the prompt returns, the launcher writes one binary P6 PPM
to stdout. The serial stream and final status go to stderr.

Use the Ubuntu netboot files above. This command asks Linux to draw a
title, kernel version, driver name and three color swatches on tty1.
The short guest sleep lets the kernel finish copying the console to
the framebuffer. The host only reads the pixels and converts BGRX to RGB.

```
omega build --build-dir build/arm64/fb/app apps/arm64/build.omg
cd build/arm64/fb
app/osemu_arm64 "--fb-shell=/bin/busybox mount -t devtmpfs devtmpfs /dev; /bin/busybox mkdir /proc; /bin/busybox mount -t proc proc /proc; /bin/busybox cat /proc/fb; /bin/busybox printf '\033[?25l\033[0m\033[2J\033[4;6H\033[1;36mOsEmu / ARM64\033[0m\033[6;6H' >/dev/tty1; /bin/busybox uname -mr >/dev/tty1; /bin/busybox printf '\033[8;6H\033[1;32m' >/dev/tty1; /bin/busybox cat /proc/fb >/dev/tty1; /bin/busybox printf '\033[0m\033[10;6H\033[41m     \033[42m     \033[44m     \033[0m\n' >/dev/tty1; /bin/busybox sleep 1" ../ubuntu/initrd <../ubuntu/Image >os.ppm 2>os.serial
```

Linux 7.0.0-31-generic reported `0 simpledrmdrmfb` and switched to a
100×37 color console. A kernel without a working framebuffer driver may
leave the image black. Check the serial output for driver messages.
The Alpine virt initramfs in this lab did not register a display driver.

For comparison, export the framebuffer DTB and start QEMU.

```
app/osemu_arm64 --fb-dtb ../ubuntu/initrd <../ubuntu/Image >fb.dtb
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 512M -nodefaults -display none -serial mon:stdio -kernel ../ubuntu/Image -initrd ../ubuntu/initrd -dtb fb.dtb -append 'earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rootfstype=ramfs rdinit=/bin/sh'
```

At the prompt enter the command inside the double quotes after
`--fb-shell=`. Wait for the next prompt, then press Ctrl-A followed
by C to open the monitor. Enter `pmemsave 0x40010000 0x1d4c00 qemu.raw`
and `quit`. The raw converter requires exactly 1,920,000 bytes.

```
app/osemu_arm64 --fb-ppm <qemu.raw >qemu.ppm
cmp os.ppm qemu.ppm
shasum -a 256 os.ppm
```

Both 1,440,015-byte files had SHA-256
`f4d68ab626b53e069db557785c08cf6de641867a2d1edab655bcb595f1bbc1b4`.
This captures one frame when the command finishes. The profile does
not provide a GPU, display interrupts or a live window.

## Ubuntu Minimal with systemd

Use the Ubuntu Image and initrd above with the unmodified
[Ubuntu Minimal 24.04 LTS release 20261211](https://cloud-images.ubuntu.com/minimal/releases/noble/release-20261211/)
ARM64 SquashFS. Put the disk in `build/arm64/systemd/`. Its
[published SHA-256](https://cloud-images.ubuntu.com/minimal/releases/noble/release-20261211/SHA256SUMS)
is `16b3e058ba6bc29ff9e5fc36489ad201fd1af573ce7a1e8fcfe316c8f984298e`
for 88,600,576 bytes. The image is a read-only filesystem with no
partition table. The board exposes its 173,048 sectors at `/dev/vda`.

```
omega build --build-dir build/arm64/systemd/app apps/arm64/build.omg
cd build/arm64/systemd
shasum -a 256 ubuntu-24.04-minimal-cloudimg-arm64.squashfs
app/osemu_arm64 --rtc --systemd-login ../ubuntu/initrd ubuntu-24.04-minimal-cloudimg-arm64.squashfs <../ubuntu/Image
```

The installer initramfs uses `boot=local` and `overlayroot=tmpfs`.
Writes go to a temporary upper layer in the guest's 512 MiB of RAM.
Linux starts the image's own systemd as PID 1. The offline profile
passes `cloud-init=disabled` because this board has no metadata server.
The installer may warn about missing Casper layers before reporting
`Success: overlayroot:`. Both reference and emulated boots also report
missing `autofs4` and systemd advancing the clock past its build time.

The systemd profile executes 16 CPU steps per 62.5 MHz timer tick.
This models a 1 GHz CPU at one instruction per cycle. It gives udev
time to enumerate ttyAMA0 before systemd's 90-second device deadline.
WFI jumps directly to the next interrupt source in whole counter ticks.
The direct systemd and Casper profiles allow up to 100 billion steps
per run or resume. Other direct Linux profiles retain one step per tick
and a 10 billion step limit.

`--systemd-login` waits for the literal `ubuntu login: ` including its
trailing space. It sends no credentials. For other waits and inputs,
`--systemd-dialog=PLAN` uses the same format as `--live-dialog`.
The OSAV v3 header stores RTC presence in flag bit 1 and the number of
CPU steps since the last counter tick in bits 2 through 5. The snapshot
includes the disk, overlay, device state and RAM. Keep it private.

```
app/osemu_arm64 --rtc --save-systemd-at=17000000003 ../ubuntu/initrd ubuntu-24.04-minimal-cloudimg-arm64.squashfs <../ubuntu/Image >ubuntu.osav
app/osemu_arm64 '--load-dialog=ubuntu login: ' <ubuntu.osav
```

Run the reference with the same DTB and boot arguments in this directory.
Use Ctrl-A then X to stop QEMU.

```
app/osemu_arm64 --rtc --systemd-dtb ../ubuntu/initrd ubuntu-24.04-minimal-cloudimg-arm64.squashfs <../ubuntu/Image >ubuntu.dtb
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 512M -nodefaults -display none -serial mon:stdio -rtc base=2026-01-01T00:00:00,clock=vm -kernel ../ubuntu/Image -initrd ../ubuntu/initrd -dtb ubuntu.dtb -drive if=none,file=ubuntu-24.04-minimal-cloudimg-arm64.squashfs,readonly=on,format=raw,id=disk -device virtio-blk-device,drive=disk,bus=virtio-mmio-bus.0 -append 'earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rootfstype=squashfs boot=local root=/dev/vda ro overlayroot=tmpfs cloud-init=disabled systemd.show_status=true'
```

The Ubuntu guest booted Linux 7.0.0-31-generic, ran systemd
255.4-1ubuntu8.19 as PID 1, started `serial-getty@ttyAMA0.service` and reached
`getty.target`. In the checkpoint test we saved at 17,000,000,003
steps and used `--resave-at` at steps 26,000,000,005, 36,000,000,007
and 39,000,000,011 before the final `--load-dialog`. The wait matched
at PC `0xffff800081086bb8` after `0x0000000afb24d433` instructions
retired. No user logged in. A separate uninterrupted OsEmu boot
reached the same PC and instruction count. All 41,060 guest serial
bytes matched the combined checkpoint runs, with SHA-256
`23265f22979c52161bc53f8105b91300c32a05324893935a482a0defa1755a94`.

```
Ubuntu 24.04.5 LTS ubuntu ttyAMA0

ubuntu login:
```

Those final 51 bytes, including CRLF pairs and the trailing space,
matched QEMU 11.0.2 byte for byte. Their SHA-256 was
`f504fa84183d7b0df35b19d6aa71e5df4d1cfb36153572a42fb257fc3e5e5dd3`.
Timestamps and service ordering earlier in the log differ between the
two emulators.

## Ubuntu Server live ISO with Casper

The ARM64 profile boots the ISO's kernel and initramfs directly and
attaches the entire ISO as a read-only VirtIO block disk. Ubuntu's
Casper scripts discover the partition, mount the installer layers and
build a writable overlay in RAM. `init=/bin/sh` selects a shell in
that live root. This example stops before installation.

Download the [Ubuntu 24.04.5 live server ARM64 ISO](https://cdimage.ubuntu.com/ubuntu/releases/24.04/release/ubuntu-24.04.5-live-server-arm64.iso)
into `build/arm64/casper/`. Check the 3,825,512,448-byte file against
[Ubuntu's SHA256SUMS](https://cdimage.ubuntu.com/ubuntu/releases/24.04/release/SHA256SUMS).
The reference image has SHA-256
`f12484464c7d4d73e2167e0a7dbda1e669f8fae9bcf778dc0944937034b320cb`.
The launcher reads the complete ISO into host memory. It accepts
whole 2,048-byte sectors up to 8 GiB and allocates 512 MiB of guest
RAM for either kernel. Use a tar implementation with ISO support.

```
omega build --build-dir build/arm64/casper/app apps/arm64/build.omg
cd build/arm64/casper
shasum -a 256 ubuntu-24.04.5-live-server-arm64.iso
tar xOf ubuntu-24.04.5-live-server-arm64.iso casper/hwe-vmlinuz >hwe-vmlinuz
tar xOf ubuntu-24.04.5-live-server-arm64.iso casper/hwe-initrd >hwe-initrd
app/osemu_arm64 --zstd-payload <hwe-vmlinuz >hwe.zst
zstd -dc hwe.zst >hwe-Image
app/osemu_arm64 --rtc "--casper-shell=uname -mr; readlink /proc/1/exe; grep ' /cdrom ' /proc/mounts; grep ' / ' /proc/mounts | cut -c1-170; cat /cdrom/.disk/info; head -2 /etc/os-release; echo CASPER-\$((6*7))" hwe-initrd ubuntu-24.04.5-live-server-arm64.iso <hwe-Image
```

The ISO's HWE kernel and initrd matched the netboot `linux` and
`initrd` files above byte for byte. The guest reported
`7.0.0-31-generic aarch64`, PID 1 `/usr/bin/dash`, a read-only ISO9660
mount of `/dev/vda1` at `/cdrom`, and a writable `/cow` overlay
including `ubuntu-server-minimal.ubuntu-server.installer.generic-hwe.squashfs`.
The command printed `CASPER-42` and returned to the shell at
PC `0xffff800081086bb8` after `0x459a8bcd3` retired instructions.
Saving at the first prompt produced a 402,473,800-byte OSAV v4 file.
Running the same command after restoring it yielded the same guest
output, PC and instruction count.

To compare with QEMU, run the following in the same directory. Enter
the same command at the shell prompt, with `echo CASPER-$((6*7))`
at the end. The 610 bytes from the echoed `uname` through the next
`# ` prompt matched QEMU byte for byte, with SHA-256
`37b17ef4f5bead71e8292603e660c73363bd8c61ed39ed5564d5cde3e41b3c01`.

```
app/osemu_arm64 --rtc --casper-dtb hwe-initrd ubuntu-24.04.5-live-server-arm64.iso <hwe-Image >hwe.dtb
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 512M -nodefaults -display none -serial mon:stdio -rtc base=2026-01-01T00:00:00,clock=vm -kernel hwe-Image -initrd hwe-initrd -dtb hwe.dtb -drive if=none,file=ubuntu-24.04.5-live-server-arm64.iso,readonly=on,format=raw,id=disk -device virtio-blk-device,drive=disk,bus=virtio-mmio-bus.0 -append 'earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rootfstype=ramfs boot=casper ro init=/bin/sh'
```

For the default kernel, extract `casper/vmlinuz` and `casper/initrd`,
then use `gzip -dc vmlinuz >Image`. Repeat both boots with `Image`,
`initrd` and a freshly generated `--casper-dtb`. The guest reported
`6.8.0-139-generic aarch64` and used the `generic.squashfs` installer
layer. The 611 command bytes again matched QEMU, with SHA-256
`fdc034a8a7141eb94e8233c54d6c255b3db505cf40f6cd52c9c73522957f839c`.

### Reusing a live shell

Casper checkpoints use OSAV v4. They retain v3 timing, optional RTC,
device state and sparse RAM. The disk field records the ISO byte length
and the payload stores a little-endian 64-bit FNV-1a fingerprint of all
ISO bytes. The checkpoint contains no separate copy of the ISO.
Pass the original ISO again on resume. The loader checks its size and
fingerprint before changing guest state. Verify downloads against
Ubuntu's SHA-256 list separately. Keep the checkpoint private.

```
app/osemu_arm64 --rtc --save-casper-prompt hwe-initrd ubuntu-24.04.5-live-server-arm64.iso <hwe-Image >shell.osav
app/osemu_arm64 '--load-casper-shell=uname -mr; cat /cdrom/.disk/info' ubuntu-24.04.5-live-server-arm64.iso <shell.osav
```

For an intermediate checkpoint use `--save-casper-at=STEP` in place of
`--save-casper-prompt`. Resume with `--resave-casper-at=STEP` for a
later absolute step or `--resave-casper-prompt` to reach the live shell.
Each save writes the binary record to stdout and sends console output
and status to stderr. The RTC setting is inherited on resume.

## Debian 13 netboot and serial check

Place the unmodified `linux` and `initrd.gz` files from the
[Debian trixie ARM64 non-graphical installer](https://deb.debian.org/debian/dists/trixie/main/installer-arm64/current/images/netboot/debian-installer/arm64/)
in `build/arm64/debian`. The kernel is already an uncompressed Image.
The loader passes the gzip archive directly to Linux. The tested inputs
matched Debian's [SHA256SUMS](https://deb.debian.org/debian/dists/trixie/main/installer-arm64/current/images/SHA256SUMS)
for the corresponding `./netboot/debian-installer/arm64/` entries.
Debian updates the files in this directory over time.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| linux | 37,732,288 | `0c57da85c644612106cba32d3528151c73b752ad72eb0f20b898f677406e5e65` |
| initrd.gz | 42,352,790 | `f4a107c98f557563d7129926a2c5314889cc5f1a2561d9a0b4eb916d749e6a1c` |

From the OsEmu repository root, build once and capture the initramfs
shell prompt. The OSAV includes guest RAM and requires no source images
on restore. Keep these snapshots private.

```
omega build --build-dir build/arm64/debian/bin apps/arm64/build.omg
cd build/arm64/debian
bin/osemu_arm64 --dtb initrd.gz <linux >debian.dtb
bin/osemu_arm64 --save-prompt initrd.gz <linux >debian.osav
bin/osemu_arm64 '--load-shell=uname -mr; cat /etc/udebs-source; sleep 1; echo DEBIAN-$((7*6))' <debian.osav
```

For comparison, boot QEMU with the same device tree and type the same
command after the first prompt.

```
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 256M -nodefaults -display none -serial mon:stdio -kernel linux -initrd initrd.gz -dtb debian.dtb -append 'earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rdinit=/bin/sh'
```

The command produced identical output in OsEmu and QEMU 11.0.2.

```
6.12.117+deb13-arm64 aarch64
trixie
DEBIAN-42
~ #
```

The 122 serial bytes compared include the terminal status request
after the first prompt, echoed command, CRLF line endings and the
trailing space of the next prompt. Kernel boot logs vary by CPU and
clock. This checks Debian's installer shell, without installing Debian.
