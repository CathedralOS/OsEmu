# OsEmu desktop

Boot x86-64 firmware or continue a trusted [OSFC checkpoint](../../machines/cold_checkpoint/)
in a native Omega window. The headless runner can handle the long firmware and
installer boot once. Open the resulting file repeatedly to try different
inputs from the same state. Each session has its own RAM, firmware variable
store and writable disks. Keep checkpoints private.

Use `--boot --smp=2` to start a [two-core PC](../../docs/smp.md).
On resume the checkpoint supplies the topology. The two-core profile
requires both processors in long mode to save. Both profiles can follow guest resets
with `--reboot`, including [across replay](../../tools/smoke-rom/#repeat-the-ipi-exchange-across-a-warm-reset).

Use `--boot --hda` to expose [Intel HD Audio](../../devices/hda/) or
`--boot --ac97` for [Intel 82801AA AC’97](../../devices/ac97/).
Playback advances in guest time and updates deterministic counters.
This is a silent sink. The desktop opens no host audio device. A
checkpoint includes the controller, codec and playback position.
Resume uses the stored profile automatically.

## Start a session

Run from the OsEmu checkout. For Cathedral use the
[two-disk desktop build](../../docs/bundle.md#cold-boot-the-desktop)
and its `STOCK`, `OUT`, `VARS` and `CODE` paths.

```
omega build --build-dir build/reset apps/reset/build.omg
omega build --build-dir build/desktop apps/desktop/build.omg
build/desktop/osemu_desktop --boot --disk="$OUT/desktop.raw" \
  --secondary="$STOCK/guest.raw" "$CODE" "$VARS"
```

For an installer, supply a local bootable ISO. This example gives the
guest a blank 64 GiB disk and reserves space for 1024 MiB of writes.
Choose the write budget to fit your workload. A full disk installation
may require substantially more storage than this boot test.
The [stock installer walkthrough](../../docs/installer-menu.md) uses
this hardware to select Ubuntu's HWE kernel and open the GRUB editor.

```
build/desktop/osemu_desktop --boot --ram=4096 --cpu=x86-64-v2 \
  --ahci-cd-msi --boot=cd-once --sparse=64,1024 --cdrom="$ISO" --tsc-per-pit=1024 \
  --reboot --save "$CODE" "$VARS" > build/installer.osfc
```

Place hardware options after `--boot` and before the two firmware paths.
The default is a 256 MiB PC with legacy IDE. Choose one of `--piix-dma`,
`--virtio-blk`, `--nvme`, `--nvme-msi`, `--nvme-msix`, `--ahci`,
`--ahci-msi`, `--ahci-cd` or `--ahci-cd-msi`. Only the last two put
the optical drive on SATA.
The [NVMe profile](../../devices/nvme/) requires a primary disk and
leaves the installer CD on the IDE secondary channel. Choose `--net`
for VirtIO Ethernet or `--e1000` for an [Intel 82540EM](../../devices/e1000/).
Both connect to the same [private Ethernet peer](../../docs/net.md).
Checkpoint inputs restore their saved NIC automatically.
`--spcr` publishes an
[ACPI serial console table](../../devices/fw_cfg/#advertise-com1-for-serial-console-redirection).
Choose `--serial` separately to show COM1 in the host window.
For the [Windows ACPI timer table](../../devices/fw_cfg/#describe-the-windows-pm-timer),
add `--waet` on a fresh boot. A checkpoint restores its table selection.
`--rtc=YYYY-MM-DD` sets a
start date. The two raw disk options each accept up to 128 MiB. A secondary
disk requires IDE and takes the place of a CD. Optical media can be up to
8 GiB when copied or [16 GiB when mapped](#map-large-optical-images).
`--sparse=GiB,MiB` replaces the raw primary with a blank sparse
disk. [Checkpoint size limits](../../machines/cold_checkpoint/) still apply.

With a primary disk and ISO attached, `--boot=cd` or `--boot=disk`
asks OVMF to try that device first. `--boot=cd-once` prefers the CD until
the first guest reset, then prefers the disk while leaving the ISO
available. Pair it with `--reboot` to follow an installer reboot.
The checkpoint carries the current preference. Omit these flags on
resume. The desktop and headless runners produced identical SATA
checkpoints before and after a synthetic guest reset.

### Boot a saved disk

Add `--osad=FILE` to start from a [sparse disk](../../devices/ata_stream/)
exported by the headless runner or the [osfc tool](../../tools/osfc/).
Use the original logical size and an equal or larger write budget.
The desktop reads one record at a time into a private disk. It checks the
geometry, capacity, record layout and checksum before starting the CPU.

```
build/desktop/osemu_desktop --boot --ahci-msi --sparse=64,1024 \
  --osad=build/system.osad "$CODE" build/system-vars.fd
```

This starts at the firmware reset vector with no optical drive attached.
Use the matching firmware variables to preserve boot entries. A fresh
boot requires a bootable disk. To continue an installer in RAM, resume
its checkpoint instead.

## Resume a session

```
build/reset/osemu_reset --save-at=6000000000 --secondary "$STOCK/guest.raw" \
  "$VARS" "$OUT/desktop.raw" < "$CODE" > build/picker.osfc 2> build/picker.log
build/desktop/osemu_desktop --save build/picker.osfc > build/next.osfc
build/desktop/osemu_desktop build/next.osfc
```

For an optical checkpoint, pass the original ISO as the second path.
The CPU profile, RAM size and storage topology come from the file.
An explicit `--cpu=x86-64-v2` requires a matching saved CPU.

```
build/desktop/osemu_desktop build/alpine.osfc build/apic.iso
```

Use `--reboot` to follow guest resets through the firmware on the same
disks. A reset clears held input and starts a new boot with the same
RAM and clock. A single CPU can [save during startup](../../docs/seabios.md#resume-before-long-mode).
Close the window to stop. `--steps=N` stops after N additional machine
steps. `--save` writes a new OSFC to stdout on close or at that limit.
Always redirect it to a **different** path. Keep the result only on exit
status zero. Serial bytes and diagnostics go to stderr. A guest shutdown,
unhandled operation or pending host release prevents saving.

## Keep disks and firmware after shutdown

Use any combination of `--disk-out=NEW`, `--secondary-out=NEW` and
`--vars-out=NEW` in place of `--save`. This works on cold boot and
checkpoint resume. A sparse primary produces OSAD. A raw primary, secondary
disk or variable store produces a byte-for-byte copy of the final device
contents. Each output requires a distinct new path and the corresponding
device. No output is created by default.

Power down the guest normally to flush its filesystem. Closing the window,
reaching a step limit or stopping at a reset also exports the bytes already
committed to the devices. Pending guest writes can be lost. A status 1
stop can produce diagnostic images. Check the log before reusing them.
The program checks paths before starting the CPU and uses exclusive file
creation on exit. The files are written separately. If an export fails,
status 2 indicates that files may be incomplete.

### Keep a sparse primary disk outside the checkpoint

Use `--save-osad=NEW.osad` in place of `--save`. The desktop writes
the checkpoint to stdout and the committed primary disk to a new OSAD
file. Keep **both** outputs only when the command exits 0. Always choose
new paths. The files are written separately. A later I/O error can leave
one file incomplete. This mode requires a sparse primary and excludes
additional disk and VARS exports.

To restore, give `--load-osad=FILE` and the matching checkpoint. The
runner reads the original into a private arena and checks the disk
against the saved OSAD header. Use `--save-osad` again to keep the new
pair, or `--save` to pack the disk back into a self-contained checkpoint
if it fits. A CD still requires the same ISO on resume.

### Record and replay an external disk

Start recording from an existing checkpoint. When using
`--save-osad`, give the journal and output disk distinct new names.
Replay always starts with the **original** pair. For example, in an
Alpine shell waiting in `read a`, send the digit 7 and Return.

```
D=build/desktop/osemu_desktop
"$D" --hidden --map-iso --schedule=34000000,2000000:serial:55,3000000:serial:13 \
  --record=build/in.osin --load-osad=build/before.osad --save-osad=build/after.osad \
  build/before.osfc build/apic.iso >build/after.osfc
"$D" --hidden --map-iso --replay=build/in.osin --load-osad=build/before.osad \
  --save-osad=build/play.osad build/before.osfc build/apic.iso >build/play.osfc
cmp build/after.osfc build/play.osfc
cmp build/after.osad build/play.osad
```

Omit `--save-osad` during playback to verify without writing a new
pair. The journal records whether to compare the packed or external
form. If you request output, match that form. Recording without a
save option uses the source checkpoint's form. A new journal, disk
and checkpoint are separate writes. Keep them only on exit status 0.

In the test, the guest wrote `JOURNAL-7` to sector 134,217,727 and
synced. Both outputs matched across recording, playback and the reset
runner with the same schedule. Verification alone emitted no files.
Using the modified disk with the original checkpoint, requesting
packed output for the external recording and naming the journal and
disk identically all failed before publishing output.

```
APP=build/desktop/osemu_desktop
"$APP" --boot --hidden --smp=2 --steps=30000 --sparse=1,1 \
  --osad=build/first.osad --save-osad=build/link.osad \
  build/tick.rom build/blank.fd >build/link.osfc
"$APP" --hidden --steps=17001 --load-osad=build/link.osad \
  --save build/link.osfc >build/packed.osfc
"$APP" --boot --hidden --smp=2 --steps=47001 --sparse=1,1 \
  --osad=build/first.osad --save build/tick.rom build/blank.fd >build/direct.osfc
cmp build/first.osad build/link.osad
cmp build/direct.osfc build/packed.osfc
```

Use the first disk and blank VARS from the example below. Generate
`tick.rom` with [`--ipi-tick`](../../tools/smoke-rom/). The 68,096-byte
disk was unchanged. The 133,616-byte checkpoint resumed to the same
199,664-byte packed image as the uninterrupted run. An absent disk,
a different blank OSAD and an existing destination each returned 2
before any checkpoint bytes were emitted.

### Check persistence across two firmware boots

This synthetic ROM writes sector 1 on a disposable PIIX disk, programs the
first VARS byte and powers off through ACPI. Use fresh output names.

```
omega run tools/smoke-rom/build.omg -- --persist > build/persist.rom
omega run tools/smoke-rom/build.omg -- --vars > build/blank.fd
build/desktop/osemu_desktop --boot --hidden --steps=25000 --sparse=1,1 \
  --disk-out=build/first.osad --vars-out=build/first.fd build/persist.rom build/blank.fd
build/desktop/osemu_desktop --boot --hidden --steps=25000 --sparse=1,1 \
  --osad=build/first.osad --disk-out=build/second.osad --vars-out=build/second.fd \
  build/persist.rom build/first.fd
cmp build/first.osad build/second.osad
cmp build/first.fd build/second.fd
```

On macOS arm64 both sessions powered off at step `0x3e67`. COM1 changed
from `00` to `11`, confirming the second guest read the new disk word
and flash byte. Both comparisons passed. A headless first boot produced
identical OSAD and VARS files.

## Map large optical images

Add `--map-iso` to use a read-only file mapping. On cold boot still
provide `--cdrom=FILE`. On resume provide the original ISO after the
checkpoint, for example

```
build/desktop/osemu_desktop --map-iso build/menu.osfc "$ISO"
```

Keep the file unchanged and available until the app exits. External
writes can affect a live mapping and truncation may terminate the
process. Omit the option to keep the normal private copy. The guest
sees the same optical device either way. The [headless comparison](../../docs/installer-menu.md#map-the-installer-iso)
measures memory use with a stock Ubuntu ISO.

## Use a serial console

Add `--serial` to a boot or resume command to open COM1 in an 80 by 24
window. The guest must be configured for serial I/O. For example, boot
the [installed Alpine disk](../../docs/alpine-disk.md) with

```
build/desktop/osemu_desktop --boot --serial --ram=1024 --cpu=x86-64-v2 \
  --ahci-msi --rtc=2026-12-29 --sparse=256,512 --osad=build/system.osad \
  "$CODE" "$VARS" 2> build/session.log
```

This view replaces VGA and routes typed text to the UART. It supports
UTF-8, Ctrl-A through Ctrl-Z, Return, Escape, Backspace, Tab, arrows,
Home, End, Insert, Delete and Page Up/Down. The mouse stays on the host.
The [terminal renderer](../../tools/terminal/) draws guest output. The
diagnostic stream on stderr still includes raw guest bytes. Redirect
it to a file to keep control sequences out of your host terminal.

OSFC preserves the UART. The terminal display starts blank on resume
unless you supply `--transcript=FILE` after `--serial`. To show the
page where a saved installer or shell is waiting, use the stderr log
from the save, preferably without interleaved progress messages.

```
build/desktop/osemu_desktop --serial --transcript=build/prompt.log \
  build/prompt.osfc build/apic.iso
```

Supply 5 bytes to 16 MiB of trusted output. The desktop feeds the
terminal through the last match of the five saved COM1 bytes, excluding
trailing diagnostics. A missing match fails before execution. Repeated
prompts can match unrelated logs, so keep each transcript with its own
checkpoint. This display hint never sends input or changes the journal.
Resuming the two-core Alpine shell for 20,000 steps with and without the
log produced identical checkpoints. An unrelated installer log failed
with status 2.

The input queue holds 1,024 bytes and
delivers one at a time when the receiver is empty and out of loopback.
Overflow stops the run. A pending queue prevents checkpoint publication.

## Record and verify input

Start from a trusted OSFC. `--record=NEW.osin` collects accepted COM1, USB tablet and PS/2
input, including retries and key releases on close. **Keep the file
private. It can contain passwords.** Use a new filename. The input
journal needs the original checkpoint, its external primary if any
and any attached ISO to play.

```
build/desktop/osemu_desktop --record=build/session.osin build/picker.osfc
build/desktop/osemu_desktop --hidden --replay=build/session.osin build/picker.osfc
```

Close the recording window while the guest is running. The runner
serializes the final machine to compute the OSFC checksum. Add `--save`
to either command to write this checkpoint to stdout. Redirect it to
a new file. A guest exit before the final checkpoint prevents recording.
Disk and VARS export are separate operations.

Playback checks the journal CRC, initial checksum, inputs, order and
step limit. The journal supplies the reboot setting and duration.
`--steps=N` sets an optional ceiling of up to one trillion attempts.
Live key and mouse input is ignored during playback. Closing early,
refused input or a mismatched final checksum returns status 2 without
publishing a checkpoint. Use the same emulator revision for exact
comparisons. Changes to CPU or device behavior can change the checksum.
See the [journal format](../../machines/replay/#checkpoint-input-journals).

### Compare a scheduled run

`--schedule=` accepts a single stop and up to 64
[timed input events](../../docs/reset-frame.md#send-ps2-input) on boot or
resume. It sets the step limit and disables live input. Recording and
replay require a checkpoint. From the Cathedral user picker, run

```
PLAN='5000000,0:mouse:118:-86:0,120001:mouse:118:-86:0,270002:key:90:0:1,1100003:key:90:0:0,3100004:mouse:4:5:1,4999999:mouse:0:0:0'
build/desktop/osemu_desktop --hidden --save --schedule="$PLAN" \
  --record=build/cat.osin build/picker.osfc > build/orig.osfc
build/desktop/osemu_desktop --hidden --save --replay=build/cat.osin \
  build/picker.osfc > build/play.osfc
build/reset/osemu_reset --load --save-at="$PLAN" < build/picker.osfc > build/head.osfc
cmp build/orig.osfc build/play.osfc
cmp build/orig.osfc build/head.osfc
```

On macOS arm64 this recorded six events in 248 bytes. Each runner
produced the same 161,228,280-byte OSFC. Replaying with a different
starting checkpoint, truncated journal or a 4,999,999-step ceiling
failed before guest execution. Reusing the recording path failed too.

For a shell already waiting on COM1, this schedule sends
`echo $((6*7))` and Return. Choose an interval long enough for the
guest to read each byte.

```
PLAN='25000000,0:serial:101,200000:serial:99,400000:serial:104,600000:serial:111,800000:serial:32,1000000:serial:36,1200000:serial:40,1400000:serial:40,1600000:serial:54,1800000:serial:42,2000000:serial:55,2200000:serial:41,2400000:serial:41,2600000:serial:13'
build/desktop/osemu_desktop --serial --hidden --save --schedule="$PLAN" \
  --record=build/shell.osin build/shell.osfc "$ISO" > build/serial.osfc 2> build/serial.log
build/desktop/osemu_desktop --hidden --save --replay=build/shell.osin \
  build/shell.osfc "$ISO" > build/replay.osfc 2> build/replay.log
build/reset/osemu_reset --ram=512 --load --save-at="$PLAN" --cdrom "$ISO" \
  < build/shell.osfc > build/reset.osfc 2> build/reset.log
cmp build/serial.osfc build/replay.osfc
cmp build/serial.osfc build/reset.osfc
```

On a 512 MiB Alpine shell checkpoint with the SATA CD still present,
the guest printed `42` and returned to the prompt. The journal held
14 events. All three checkpoints had the same SHA-256 digest.

## Display and input

The frontend polls between batches of at most 32,768 steps and samples the
VGA viewport at roughly 30 Hz. Host time only schedules presentation. The
guest clock advances through the PC runner. The native surface accepts
8, 15, 16, 24 and 32 bpp modes up to 8192 pixels per axis within the VGA
memory limit. With DISPI off it can render [VGA text](../../docs/seabios.md#capture-the-legacy-screen)
from the guest's own font and character memory. The window is black when
no supported display mode is active.

Physical keys feed PS/2 scan set 2. The guest can select translation.
Default mouse movement is relative to the last client position, with no pointer
lock. Wheel and side buttons follow guest negotiation. Losing focus releases
held input, with retries for a full i8042 FIFO. New key presses and motion
can be dropped under pressure. Pause, Print Screen and text composition
are unsupported. Native desktop shortcuts may stay with the host.

### Absolute USB pointer

Use `--boot --tablet` to attach the [USB HID tablet](../../devices/uhci/).
A checkpoint restores this setting automatically. The live pointer then
maps the top left and bottom right of the client to (0, 0) and
(32767, 32767), including after resizing. Left, right and middle
buttons and the vertical wheel go to USB. Keyboard events default to
PS/2. Focus loss releases the buttons held by live input. The guest
needs working UHCI and HID drivers. Until then use keyboard navigation.

To exercise the same path with a schedule, use a checkpoint from the
[two-core smoke ROM](../../docs/smp.md) with `--tablet` enabled. Input
steps are relative to that checkpoint. Provide a new journal filename.

```
build/reset/osemu_reset --smp=2 --tablet --save-at=30000 \
  <build/tick.rom >build/start.osfc
PLAN='17001,0:point:8000:16000:1,407:point:32767:1024:5:-5,16999:point:0:0:0:2'
build/reset/osemu_reset --load --save-at="$PLAN" <build/start.osfc >build/after.osfc
build/desktop/osemu_desktop --hidden --save --schedule="$PLAN" \
  --record=build/p.osin build/start.osfc >build/live.osfc
build/desktop/osemu_desktop --hidden --save --replay=build/p.osin \
  build/start.osfc >build/replay.osfc
cmp build/after.osfc build/live.osfc
cmp build/live.osfc build/replay.osfc
```

With the `--ipi-tick` ROM all three runs matched at step 47,001. This
checks pending device state. The Linux test in the controller guide
also checks the actual bytes read by the guest driver.

Repeating the same schedule with `--smp=2 --tablet --usb-kbd --hda`
on the initial boot also produced three byte-identical checkpoints
at step 47,001, including the idle audio controller.
The same check with `--ac97` also matched. The
[Cathedral audio lab](../../docs/bundle.md#cold-boot-the-audio-lab)
repeats the scheduled input comparison during active playback.

### USB keyboard

Use `--boot --tablet --usb-kbd` for a second USB device on port 2.
The VGA window routes physical keyboard usages to the boot keyboard.
The serial window still sends text to COM1. Unmapped keys and repeated
host key-down events are ignored. The keyboard holds up to 64 transitions.
When full, new presses can be dropped and releases retry as the guest
polls. The desktop refuses a save with outstanding host releases.
Scheduled `hid` events specify a USB usage and a 0 or 1 release or
press value. A scheduled `key` event always selects the PS/2 keyboard.

On Alpine, the following sequence made four eight-byte reports appear
on `/dev/hidraw1` for left Shift and A. The recorded desktop run, OSIN
replay and headless save all produced identical checkpoints.

```
PLAN='120000000,20000000:hid:225:1,40000000:hid:4:1,60000000:hid:4:0,80000000:hid:225:0'
build/desktop/osemu_desktop --hidden --save --schedule="$PLAN" \
  --record=build/key.osin build/kbd.osfc build/apic.iso >build/key.osfc
build/desktop/osemu_desktop --hidden --save --replay=build/key.osin \
  build/kbd.osfc build/apic.iso >build/key-replay.osfc
cmp build/key.osfc build/key-replay.osfc
```

## Check determinism

`--hidden` requires an explicit step count. It opens a hidden native
surface, skips host input and still submits frames. It needs a graphical
session. Use `osemu_reset` on machines without a display.

```
omega build --compare-tests apps/desktop/bridge/build.omg
omega build --compare-tests apps/desktop/build.omg
build/desktop/osemu_desktop --hidden --steps=1000000 --save build/picker.osfc > build/window.osfc
build/reset/osemu_reset --load --save-at=1000000 < build/picker.osfc > build/control.osfc
cmp build/window.osfc build/control.osfc
```

On macOS arm64 this comparison passed for the full two-disk Cathedral
desktop. The frame captured one step after restoring the window checkpoint
matched the QEMU user picker byte for byte. Other matches included a
Cathedral smoke kernel, a 4 GiB Alpine guest with VirtIO block and Ethernet
and Alpine Linux after a reboot with a sparse disk, SATA
optical drive, MSI and x86-64-v2. The Alpine case used the same ISO with
both commands and `--ram=512` on the headless command. Windows x64 and
Linux x64 were cross-built. The input tests supply Omega window events
directly and check bytes read back through the guest I/O ports.
