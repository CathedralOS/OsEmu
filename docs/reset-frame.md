# Capture a VGA frame from reset

The reset runner starts at physical `0xfffffff0`, executes the firmware
and lets it discover the PCI display and storage devices. Use
`--frame=STEPS` after optional `--ram=MIB` and `--ahci` or `--ahci-cd`. This leaves stdout for a single
binary P6 PPM image. Serial output, firmware debug text and the stop
reason go to stderr. Without this option the runner sends serial bytes
to stdout as usual.

The runner reads the visible VBE viewport from private VGA memory. It
uses the current resolution, stride, pan offsets, color depth and DAC
state. There is no assumption about where the firmware assigned the PCI
framebuffer BAR. This capture path supports 8, 15, 16, 24 and 32 bits per
pixel. With DISPI off, [legacy VGA text](seabios.md#capture-the-legacy-screen)
uses the CRTC geometry and guest font. The [planar renderer](../devices/vga/#planar-scanout)
also supports standard four-plane 16-color graphics including mode 12h.

| Status | What to check |
| --- | --- |
| 0 | The guest halted normally or wrote the success value to the debug port. |
| 1 | Read the stop reason. A step limit is expected for a running menu. An earlier guest fault can also leave a frame. |
| 2 | Check the arguments, media, display mode and output stream. If no supported viewport is active there is no PPM. Discard incomplete output. |

The commands below use a matching Homebrew QEMU 11.0.2 firmware pair
and the Alpine 3.22.2 x86-64 virt ISO. The runner copies the VARS
template into private memory each time.

```
omega build --build-dir build/reset apps/reset/build.omg
omega build --compare-tests apps/reset/scanout/build.omg
FW=/opt/homebrew/share/qemu
CODE="$FW/edk2-x86_64-code.fd"
VARS="$FW/edk2-i386-vars.fd"
ISO=build/linux/alpine-virt-3.22.2-x86_64.iso
build/reset/osemu_reset --frame=1500000000 --cdrom "$ISO" "$VARS" \
  < "$CODE" > build/alpine.ppm 2> build/alpine.log
```

The original ISO reached GNU GRUB 2.12 and displayed **Booting Linux
virt** at this limit. The PPM was 1280 by 800 pixels and 3,072,016 bytes.
This verifies the optical boot and the displayed loader message. It
does not establish Linux userspace startup.

For a primary disk use `--frame=STEPS VARS.fd DISK.raw`. With a CD and
primary disk use `--frame=STEPS --cdrom IMAGE.iso VARS.fd DISK.raw`.
Use `--secondary DATA.raw` in place of the optical option for a second
ATA disk. Both options use the secondary master.

## Hold GRUB for comparison

Alpine's original GRUB menu times out after one second. The
[configuration tool](../tools/grub-config/) can replace the text in
a private copy without resizing the file. It checks the ISO9660 primary
volume descriptor in block 16 and follows `BOOT/GRUB/GRUB.CFG;1`.
It expects 2,048-byte logical blocks and one contiguous extent per
selected entry. It checks the little- and big-endian lengths and
locations, rejects oversized replacements and pads the remaining file
bytes with spaces. It supports ISO files up to 8 GiB. Use a distinct
output path and keep the original for comparison.

Save this 142-byte input as `build/menu.cfg` with LF line endings and a
final newline. The original file has space for 143 bytes.

```text
set timeout=-1
menuentry "Linux virt" {
linux /boot/vmlinuz-virt modules=loop,squashfs,sd-mod,usb-storage quiet
initrd /boot/initramfs-virt
}
```

```
omega build --compare-tests --build-dir build/grub tools/grub-config/build.omg
build/grub/grub_config "$ISO" < build/menu.cfg > build/menu.iso
build/reset/osemu_reset --frame=1300000000 --cdrom build/menu.iso "$VARS" \
  < "$CODE" > build/menu.ppm 2> build/menu.log
```

For a reference boot, copy the VARS template first. The monitor
accepts `screendump build/reference.ppm` once the menu appears, followed
by `quit`.

```
cp "$VARS" build/reference-vars.fd
qemu-system-x86_64 -machine pc -cpu Haswell -accel tcg -m 256M -smp 1 \
  -display none -serial file:build/reference.log -monitor stdio -no-reboot -net none \
  -drive if=pflash,format=raw,readonly=on,file="$CODE" \
  -drive if=pflash,format=raw,file=build/reference-vars.fd \
  -drive media=cdrom,format=raw,file=build/menu.iso,if=ide,index=2
cmp build/menu.ppm build/reference.ppm
```

On this firmware pair both runs produced byte-identical menu frames.
The stock disc also showed the same menu at `--frame=1000000000`.

| Input or output | SHA-256 |
| --- | --- |
| CODE | `33090cc07675baa5190d9f1e84bf5176b33bcbfa9bacac522961150cdb6dbb2a` |
| Initial VARS | `5d2ac383371b408398accee7ec27c8c09ea5b74a0de0ceea6513388b15be5d1e` |
| Original ISO | `b6c45d69829b1b0416ada798353805099d57b8bef9093b85a8319fe5373595d5` |
| Held-menu ISO | `8ec82d76ef886cf5ac73c56f52e4cb4686c690013cad9f74f0c11fad515c7de1` |
| GRUB menu PPM | `570deac11bfc7e151a1193a0a71b6bbd3c18df664b742faffdee8401c871cc14` |
| Stock Booting Linux virt PPM | `783df96751a875ebdc6e677e3a1a4e25676d26ff1145ecd32576fe9cb4577b6b` |

## Send PS/2 input

For absolute input add `--tablet` after any `--smp=2` and before
`--progress`, `--steps` or the frame option on a fresh boot. On restore
the saved configuration applies. The [USB tablet](../devices/uhci/)
accepts `STEP:point:X:Y:BUTTONS[:WHEEL]` in frame and save schedules.
X and Y range from 0 to 32767, increasing right and down. Button bits
0, 1 and 2 select left, right and middle. Wheel deltas range from −127
to 127, positive up. Leave at least one guest poll between press and
release. A point event without a tablet stops with status 2.

Add `--usb-kbd` immediately after `--tablet` to enable port 2.
Send `STEP:hid:USAGE:DOWN` using a decimal USB keyboard usage from
4 through 101 or 224 through 231. For example,
`--save-at=50000000,0:hid:40:1,20000000:hid:40:0` presses and
releases Enter. Each edge occupies a slot until the guest polls the
keyboard. A missing keyboard or full 64-edge queue refuses input.
The existing `key` form continues to use PS/2.

The limit counts runner steps from reset, including firmware execution
and interrupt handling. Set a limit of 1 to 1,000,000,000,000 and append
up to 64 comma-separated entries, with at most 512 events after
expanding keyboard groups. The step indices start at zero, must
increase strictly and must be smaller than the limit. The runner
offers each event to the emulated controller before that step. If the
controller refuses an event the log identifies the step.

- `STEP:power` presses the [ACPI power button](../devices/PCI.md#press-the-power-button).
  Guest software decides whether to shut down.
- `STEP:serial:BYTE` injects one COM1 receive byte, decimal 0 through
  255. Use 13 for Return. Leave enough time for the guest to drain its
  UART between events. A full receiver or internal loopback refuses input.
- `STEP:key:SCAN:EXTENDED:PRESSED` uses decimal set 2 scan codes and
  two flags of 0 or 1.
- `STEP:keys:GAP:EDGES` expands a group of non-extended PS/2 keys.
  Use `+` for press and `-` for release, each followed by exactly
  three decimal scan-code digits. For example, `5:keys:3:+028-028`
  presses A at step 5 and releases it at step 8. The gap must be
  positive. Each edge has the same timing and controller checks as
  a single key. The next entry must follow the final edge. The cold
  runner accepts this form with `--frame` and `--save-at`. The total
  option must still fit within 4,096 bytes.
- `STEP:mouse:DX:DY:BUTTONS` accepts relative movements from -255
  through 255, positive Y up. The button mask has three bits by default.
  Explorer mode also accepts bits 3 and 4 for the side buttons.
- `STEP:wheel:DZ:BUTTONS` accepts a signed vertical delta from -7 to 7.
  A nonzero delta requires a guest that negotiated a wheel. Explorer
  guests also accept side buttons in mask bits 3 and 4. For example
  `--frame=22000000,10000000:wheel:-1:24,13000000:wheel:1:0`
  presses both side buttons and then releases them.

To press and release Enter at the held menu, run

```
build/reset/osemu_reset \
  '--frame=1650000000,1300000000:key:90:0:1,1304000000:key:90:0:0' \
  --cdrom build/menu.iso "$VARS" < "$CODE" > build/enter.ppm 2> build/enter.log
```

The control run with `--frame=1650000000` and no key events still
matched the held menu. With the events above, the menu cleared to a
cursor and the log showed OVMF loading the Linux EFI image at
`0xCF13000`, entry point `0xDA43F6D` with writable OVMF variables.
Both runs reached the step limit.

## Capture several steps in one boot

Join up to 64 strictly increasing step numbers with `+` before the
optional input events. The last number is the stop limit. Each earlier
number requests a P6 frame after that many attempts, before input at
that boundary. This lets a single run capture the menu before Enter
and the display after Linux starts loading.

```
build/reset/osemu_reset \
  '--frame=1300000000+1650000000,1300000000:key:90:0:1,1304000000:key:90:0:0' \
  --cdrom build/menu.iso "$VARS" < "$CODE" > build/sequence.ppm 2> build/sequence.log
```

Stdout carries consecutive PPM images. Each has its own header and
resolution. Some image viewers show only the first. The final image
captures the actual stop, which can precede the requested limit on
guest exit. Start after the guest enables VBE. A missing viewport or
incomplete write returns 2 and the stream should be discarded. Multiple
frames cannot share stdout with a disk or VARS export.

The held-menu run yielded 6,144,032 bytes. The first frame matched
the menu reference and the second matched a separate boot with the
same events and only the final capture. Both stopped at RIP
`0xDA3C9F4` after `0x5C2DCDD2` retired instructions.

## Boot the Alpine initramfs on the serial console

Save the following three lines as `build/serial.cfg` with LF endings
and one final newline. This input is 127 bytes.

```text
linux /boot/vmlinuz-virt console=ttyS0 earlyprintk=serial nokaslr noapic nosmp rdinit=/bin/sh
initrd /boot/initramfs-virt
boot
```

```
build/grub/grub_config "$ISO" < build/serial.cfg > build/serial.iso
build/reset/osemu_reset --cdrom build/serial.iso "$VARS" \
  < "$CODE" > build/serial.out 2> build/serial.log
```

`grub_config` takes one positional argument, the original ISO path.
It reads nonempty, NUL-free configuration bytes from stdin and writes
the complete copy to stdout. There are no editing flags. Check for
status 0 before using the output. This recipe changed only the original
143-byte file at byte offset 17,762,304. The resulting image has SHA-256
`810ceea7ae2267a6ed0d8da7d9b571b6b19d51b93c5e42e1c45941c9e1565ce9`.

`console=ttyS0` and `earlyprintk=serial` send Linux output to the first
serial port. `nokaslr` keeps kernel addresses reproducible. `noapic`
disables the I/O APIC and `nosmp` selects a single CPU. The
`rdinit=/bin/sh` entry runs a shell as PID 1 from the initramfs. This
bypasses Alpine's normal init and installation workflow. Omitting
`--frame` keeps the serial stream on stdout. In QEMU, replace the
menu ISO above with the serial ISO and use `-serial stdio -monitor none`
to interact with this shell.

For a repeatable serial round trip, give the reset runner one command.

```
build/reset/osemu_reset '--shell=/bin/busybox uname -r; echo COLD-$((6*7))' \
  --cdrom build/serial.iso "$VARS" < "$CODE" > build/cold.out 2> build/cold.log
```

This run booted through OVMF, the ATAPI disc and GRUB. Linux reported
`Run /bin/sh as init process` at 11.795996 guest seconds. The serial
transcript ended with

```text
~ # /bin/busybox uname -r; echo COLD-$((6*7))
6.12.51-0-virt
COLD-42
~ #
```

The runner waits for a root prompt on COM1, sends the command through
the UART and stops with status 0 at the next matching prompt. The guest
controls the output. Check the expected response separately since this
does not report the command's exit status. Use a single line and avoid
prompt-like output. This option leaves the boot media and kernel command
line alone. It is mutually exclusive with frame capture.

## Exercise the live system

Use the original ISO and the same GRUB configuration tool as above.
Save these three lines with LF endings as `build/live-alpine.cfg`.

```text
linux /boot/vmlinuz-virt modules=loop,squashfs,sd-mod,usb-storage console=ttyS0 nokaslr noapic nosmp
initrd /boot/initramfs-virt
boot
```

```
build/grub/grub_config "$ISO" < build/live-alpine.cfg > build/live-alpine.iso
build/reset/osemu_reset --ram=1024 '--dialog=localhost login:' \
  --cdrom build/live-alpine.iso "$VARS" < "$CODE" > build/live.out 2> build/live.log
```

The private ISO had SHA-256
`957b3ebb4d85b9efa1b88e1e9c2cfe091f605646362c5ca74d88d86977e394d7`.
The cold guest ran Alpine Init 3.12.0-r0, mounted its ATAPI disc,
installed 28 packages into RAM, started OpenRC 0.62.6 and reached
`localhost login:` on ttyS0. OpenRC warned about clock skew because the
deterministic RTC started in 2000. This is a live CD boot with a changed
GRUB configuration and the distribution's own init.

`--dialog` accepts one argument with literal LF-separated lines.
Odd lines wait for an exact byte string on COM1. Even lines send
text followed by CR. An empty send presses Enter. Each wait must
contain 1 to 128 bytes, the final line must be a wait and the whole
option must fit in 4096 bytes. Use literal newlines in the quoted
argument and omit a trailing newline. The runner stops at the last
match with status 0. A normal guest exit before a match returns 1.
Malformed plans return 2. The matcher sees echoed input, so choose
output markers that differ from the text sent to the guest. Avoid
secrets since arguments and console traffic are visible on the host.

On the disposable live CD the following argument drove the console
through login and checked the result. The guest reported `x86_64`,
`3.22.2`, runlevel `default` and service `firstboot` started. The
runner exited 0 after receiving `LIVE-42`.

```
build/reset/osemu_reset --ram=1024 \
  $'--dialog=localhost login:\nroot\n# \nuname -m; cat /etc/alpine-release; rc-status; echo LIVE-$((7*6))\nLIVE-42' \
  --cdrom build/live-alpine.iso "$VARS" < "$CODE"
```

### Type without pressing Enter

Use `--dialog-raw` to wait for a prompt and send literal bytes.
On a restored checkpoint use `--send-raw` to start with input instead.
Add `--save-` in place of the leading `--` to stop with a new OSFC on
stdout. Each send and wait must be nonempty. LF separates fields and
NUL is excluded. Send an explicit CR for Enter. These examples use
shell ANSI-C quoting to pass the actual bytes.

Restore the [two-core Alpine shell](../devices/fw_cfg/#advertise-com1-for-serial-console-redirection).
Stop on the echo of an unfinished command, then continue it in two ways.

```
build/reset/osemu_reset --ram=512 --load --steps=100000000 \
  $'--save-send-raw=echo RAW-$((7*6))\n$((7*6))' --map-iso build/apic.iso \
  <build/spcr.osfc >build/pending.osfc 2>build/pending.log
build/reset/osemu_reset --ram=512 --load --steps=100000000 \
  $'--send-raw=\r\nRAW-42' --map-iso build/apic.iso <build/pending.osfc
build/reset/osemu_reset --ram=512 --load --steps=100000000 \
  $'--send-raw=-LITERAL\r\nRAW-42-LITERAL' --map-iso build/apic.iso <build/pending.osfc
```

The first continuation printed `RAW-42`. The second printed
`RAW-42-LITERAL`, confirming the shell still had the whole line pending.
An empty raw send returned status 2 and zero stdout bytes.

### Save a pending serial wait

Place `--save-on-budget` after the optional `--steps=N` and before
`--save-dialog`, `--save-send` or their raw forms. When a long-mode
guest is waiting for a match at the step limit, the runner saves an
OSFC with status 0. Check stderr for `serial dialog matched` or
`serial dialog pending --save-on-budget=OFFSET,PREFIX`.

For a pending wait, use `--load`, the printed option and the **same**
dialog argument. OFFSET is the zero-based byte position of the wait in
the plan, excluding the option and equals sign. PREFIX counts the bytes
already matched at the start of that wait. Inputs preceding it are
skipped. The OSFC stores guest state only. It does not bind the plan
or the two numbers, so keep the diagnostic with its checkpoint. Changing
the plan can change the result even if the offsets still fit.

From the pending Alpine line above, stop four bytes into `RAW-42`.

```
build/reset/osemu_reset --ram=512 --load --steps=407558 --save-on-budget \
  $'--save-send-raw=\r\nRAW-42' --map-iso build/apic.iso \
  <build/pending.osfc >build/mid.osfc 2>build/mid.log
build/reset/osemu_reset --ram=512 --load --steps=100000000 --save-on-budget=2,4 \
  $'--save-send-raw=\r\nRAW-42' --map-iso build/apic.iso \
  <build/mid.osfc >build/end.osfc 2>build/end.log
build/reset/osemu_reset --ram=512 --load --steps=100000000 --save-on-budget \
  $'--save-send-raw=\r\nRAW-42' --map-iso build/apic.iso \
  <build/pending.osfc >build/control.osfc 2>build/control.log
cmp build/end.osfc build/control.osfc
```

On the tested image the first run received `RAW-` and reported `2,4`.
The second received only `42`. Both final checkpoints were identical.
Timings can vary across builds. Use the actual printed values.
The runner refuses a pause midway through transmitting a send. Retry
from the previous checkpoint with more steps. A full-length prefix,
a position outside a wait or the original strict mode reaching the
limit without a match returned status 2 and zero checkpoint bytes.
