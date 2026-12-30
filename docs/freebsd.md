# FreeBSD 15.2 amd64 from the stock boot-only ISO

Run from the OsEmu root on Linux x86-64. Keep media, checkpoints and
captures under `build/freebsd`. The image contains the FreeBSD loader
and installer. A network installation would require additional payloads.

## Verify the input

Use the [official FreeBSD release directory](https://download.freebsd.org/releases/amd64/amd64/ISO-IMAGES/15.2/).
The two checks use the published SHA-256 values for the compressed
transfer and the guest-visible bytes.

```sh
mkdir -p build/freebsd
D=build/freebsd
ISO=$D/FreeBSD-15.2-RELEASE-amd64-bootonly.iso
BASE=https://download.freebsd.org/releases/amd64/amd64/ISO-IMAGES/15.2
curl -fsSL "$BASE/CHECKSUM.SHA256-FreeBSD-15.2-RELEASE-amd64" -o "$D/SHA256"
curl -fsSL "$BASE/FreeBSD-15.2-RELEASE-amd64-bootonly.iso.xz" -o "$ISO.xz"
(cd "$D" && grep 'bootonly.iso.xz)' SHA256 | sha256sum -c -)
xz -dk "$ISO.xz"
(cd "$D" && grep 'bootonly.iso)' SHA256 | sha256sum -c -)
```

Require both checks to pass before booting. The archive SHA-256 was
`3e95f9b1e3145b2c8af77a3551aa06f924604f9dfce668980c28c961ad76d0c9`.
The 551,546,880-byte ISO had SHA-256
`2ca5341a068df0be1e5f29fccf558403799693eb7466da22bddceda223bd6415`.

## Firmware

Use a matching SeaBIOS 1.16.3 and standard VGA ROM on both machines.
The [Debian comparison](debian.md#inputs) lists the tested ROM hashes.
Adjust the firmware directory for the local installation.

```sh
FW=/usr/share/seabios
ROM=$FW/bios-256k.bin
VGA=$FW/vgabios-stdvga.bin
omega run tools/vga-rom/build.omg <"$VGA" >"$D/video.prefix"
cat "$D/video.prefix" "$ROM" >"$D/display.rom"
omega build --build-dir build/reset apps/reset/build.omg
RUN=build/reset/osemu_reset
```

## Compare the BIOS boot

Use 1 GiB of RAM, one processor, the ATAPI CD and no hard disk or NIC.
The comparison used QEMU 10.0.13 TCG. Wait for the FreeBSD menu before
sending Escape. Increase the first delay if the host needs more time.

```sh
(
  sleep 3
  echo "screendump $D/qemu.ppm"
  echo "sendkey esc"
  sleep 1
  echo "screendump $D/qemu-esc.ppm"
  sleep 1
  echo quit
) | qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 1024 -nic none \
  -vga std -serial file:"$D/qemu.serial" -nographic -boot order=d \
  -debugcon file:"$D/qemu.debug" -global isa-debugcon.iobase=0x402 \
  -bios "$ROM" -cdrom "$ISO" -no-reboot -monitor stdio >"$D/monitor.log"
"$RUN" --ram=1024 --steps=50000000 --map-iso "$ISO" \
  <"$D/display.rom" >"$D/osemu.serial" 2>"$D/osemu.log"
```

QEMU reached `FreeBSD/x86 bootstrap loader, Revision 3.0`, read
`/boot/defaults/loader.conf` and displayed the autoboot countdown.
Escape printed `Exiting menu!` and opened the loader's `OK` prompt.

## Localize a BTX privilege transition

OsEmu's earlier run with Silicon `bac92d5` matched the first 248 QEMU
serial bytes through `Starting the BTX loade`. It then stopped at
`0008:94cb` on opcode `2f` (DAS) inside BTX's exception reporter.
Investigate the preceding IRETD first. To trace it on QEMU, add
`-d in_asm,cpu -dfilter 0x908c..0xa01c -D "$D/gdt.log"` to the
QEMU invocation above. Inspect the first `EIP=00000000` block in
the log. The CS and SS descriptors both have base `0xa000` and
limit `0xffffffff`. The next fetch is at linear address `0xa000`.
The user code issues `INT 0x30` at offset `0x1c` and enters
`0008:93ec` in a flat kernel code segment.

On OsEmu the following independent stops bracket that IRETD. A budget
exit is expected. These absolute steps depend on the device and
scheduler revisions, so check the first CS and IP before comparing.

```sh
for N in 6991850 6991851 6991877
do
  "$RUN" --ram=1024 --steps="$N" --map-iso "$ISO" \
    <"$D/display.rom" >"$D/$N.serial" 2>"$D/$N.log"
  tail -7 "$D/$N.log"
done
```

| Stop | CS:EIP | SS:ESP | Flags |
| --- | --- | --- | --- |
| Before IRETD | `0008:90d1` | `0010:17ec` | `0006` |
| Earlier OsEmu after IRETD fault | `0008:9184` | `0010:17dc` | `0006` |
| QEMU after IRETD | `002b:0000` | `0033:94c00` | `0202` |
| OsEmu with Silicon `81df3f9` after IRETD | `002b:0000` | `0033:94c00` | `0202` |
| Both after INT 0x30 | `0008:93ec` | `0010:17ec` | `0002` |

The OsEmu diagnostic prints linear `rip=0xa000` for the first user fetch.
QEMU prints the offset EIP and the CS base separately. The third stop at
step 6,991,877 verifies the return to the flat kernel code segment.

The revised run used Omega `67a11e155d7`, Silicon `81df3f9` and OsEmu
runner sources corresponding to `c8b9b27`. At 50 million steps
OsEmu reached `FreeBSD/x86 bootstrap loader, Revision 3.0` and returned
1 with `budget exhausted`. The first 311 serial bytes matched QEMU.
QEMU listed a floppy drive and 1,047,424 kB of available extended memory.
OsEmu omitted that drive and reported 1,047,548 kB. Both reported the same
INT 13h hook at `0xf43fe`.

## Boot menu and kernel loading

Two longer cold runs used the same ISO and 1 GiB configuration. The
first sends Escape (set 2 scan code 118) while the timer is still
counting down. The second lets it expire. Both commands should return 1
with `budget exhausted` in the log. Check the exit reason before using
the captures.

```sh
"$RUN" --ram=1024 --map-iso "$ISO" \
  '--frame=150000000,140000000:key:118:0:1,141000000:key:118:0:0' \
  <"$D/display.rom" >"$D/esc.ppm" 2>"$D/esc-frame.log"
cmp -l "$D/qemu-esc.ppm" "$D/esc.ppm" | wc -l
"$RUN" --ram=1024 --progress=10000000 --steps=250000000 --map-iso "$ISO" \
  <"$D/display.rom" >"$D/250m.serial" 2>"$D/250m-steps.log"
```

The interactive run reached the same `OK` prompt as QEMU. The two
720 × 400 PPMs differed in 54 RGB channel bytes. The only changed
pixels were the 9 × 2 cursor immediately after the prompt at zero-based
x = 27–35, y = 397–398. OsEmu drew the cursor and QEMU showed black
in that capture. Cursor visibility can depend on capture time.

With no key input the loader selected **Boot Installer** and printed
`Loading kernel...`, `/boot/kernel/kernel text=0x18dc68` and
`text=0xe79d1c`. At 250 million steps the guest was still in the
32-bit loader at linear IP `0x35766`, CS `0x2b`, SS `0x33`.
This run did not establish kernel entry or installer userspace.

## Checkpoint the privilege transition

Silicon `81df3f9` could run the loader in its non-flat user segments
but rejected a checkpoint during the menu at step 140,000,000 with
`unsupported OSFC processor state`. Silicon `52904e5` accepts the
cached 32-bit bases. It still requires valid ring 3 selectors,
32-bit stack and code segments and a full code segment limit.

```sh
for N in 6991851 6991877
do
  "$RUN" --ram=1024 --save-at="$N" --map-iso "$ISO" \
    <"$D/display.rom" >"$D/$N.osfc" 2>"$D/save$N.log"
done
"$RUN" --ram=1024 --load --save-at=26 --map-iso "$ISO" \
  <"$D/6991851.osfc" >"$D/restored.osfc" 2>"$D/restored.log"
cmp "$D/6991877.osfc" "$D/restored.osfc"
"$RUN" --ram=1024 --save-at=140000000 --map-iso "$ISO" \
  <"$D/display.rom" >"$D/menu.osfc" 2>"$D/menu-fix.log"
"$RUN" --ram=1024 --load --map-iso "$ISO" \
  '--frame=10000000,0:key:118:0:1,1000000:key:118:0:0' \
  <"$D/menu.osfc" >"$D/esc-replay.ppm" 2>"$D/esc-replay.log"
cmp "$D/esc.ppm" "$D/esc-replay.ppm"
```

Both comparisons passed with the `c8b9b27` runner sources and Silicon
`52904e5`. First, restoring the user-mode checkpoint and executing 26
more steps produced the exact cold checkpoint after the interrupt gate
returned execution to kernel mode. Its SHA-256 was
`8ee2cae32879a6ff3200ae08355bc986218140d9087db2c324a7aac8dbdb3bdf`.
Second, restoring the menu and injecting Escape reproduced the entire
cold OsEmu frame byte for byte. The replayed frame command also exited
1 with `budget exhausted`.

## Enter the 64-bit kernel

Resume the menu without pressing Escape. Use 1 GiB RAM and the same
ISO and display ROM. A run on OsEmu `b9ccd88` with Silicon `3c0ced5`
produced a checkpoint at step 720,000,000 with SHA-256
`28cd372045f76191534d0e9c99a5671a2551cbe59b7909ef41e2b20173dda535`.
The loader had finished the kernel and reported missing optional files
`/etc/hostid` and `/boot/entropy`.

```sh
"$RUN" --ram=1024 --load --progress=10000000 --save-at=580000000 --map-iso "$ISO" \
  <"$D/menu.osfc" >"$D/720m.osfc" 2>"$D/720m.log"
"$RUN" --ram=1024 --load --progress=1000000 --steps=50000000 --map-iso "$ISO" \
  <"$D/720m.osfc" >"$D/kernel.serial" 2>"$D/kernel.log"
```

The old processor stopped at `ea 36 1e 03 00 08 00` at linear
`0x31e2f`. To trace the switch on QEMU, use the BIOS boot command
above with no keyboard input. Add
`-d in_asm,cpu -dfilter 0x31e20..0x31e3f -D "$D/jump.log"`.
Wait for kernel entry, then issue `xp /3gx 0x7500a` at the monitor.
QEMU showed a GDT base of `0x7500a` and code descriptor
`0x0020980000000000` at selector 8. The limit field is zero.
The jump entered 64-bit code at RIP `0x31e36` with EFER `0x500`.

Silicon `2e6313f` with OsEmu `b9ccd88` entered long mode at the same
RIP. By step 722,000,000 it was executing at `0xffffffff80b7c3a4`.
By step 724,000,000 CR3 had changed from `0x72000` to `0x2674000`.
The 50-million-step slice returned 1 with `budget exhausted`, CS
`0x20`, SS `0x28` and RIP `0xffffffff8110717f`.

The integrated run with OsEmu `36db48d` and Silicon `856b6f8` continued
from the same 720-million-step checkpoint. These stops permit shorter
replays of later kernel initialization.

```sh
"$RUN" --ram=1024 --load --progress=10000000 --save-at=150000000 --map-iso "$ISO" \
  <"$D/720m.osfc" >"$D/870m.osfc" 2>"$D/870m.log"
"$RUN" --ram=1024 --load --progress=10000000 --save-at=240000000 --map-iso "$ISO" \
  <"$D/870m.osfc" >"$D/1110m.osfc" 2>"$D/1110m.log"
```

At step 870,000,000 the kernel had installed its own IDT and enabled
interrupts. The display had changed from 720 × 400 text to 640 × 480
planar graphics. At step 1,110,000,000 the kernel was still executing.
The next stop on Silicon `856b6f8` was the F2-prefixed MOVSB at
`0xffffffff810e2d36` with RCX 3 and RSI `0xfffff800000b0000`.

To compare the byte copy with QEMU TCG, boot the same ISO without
keyboard input and use `-d in_asm,cpu -dfilter 0xffffffff810e2d18..0xffffffff810e2d42 -D "$D/movs.log"`.
QEMU decoded `f2 a4` at the same RIP and reached `0xffffffff810e2d38`
with RCX zero. Silicon `a7b4e99` recognizes the repeated transfer.
Reading the source address also exercises the inactive region of the
[VGA aperture](../devices/vga/).

The [planar renderer](../devices/vga/#planar-scanout) introduced in
`99832e4` exposes the FreeBSD kernel console from either checkpoint.

```sh
"$RUN" --ram=1024 --load --frame=1 --map-iso "$ISO" \
  <"$D/1110m.osfc" >"$D/kernel.ppm" 2>"$D/kernel-frame.log"
```

Require status 1 with `budget exhausted`. The 640 × 480 frame shows
HPET, PCI, ATA and PS/2 device initialization. QEMU selected 720 × 400
text in this configuration. The 16-color probe compares identical
modes independently of those firmware choices.

## Profile 32-bit loader arithmetic

Use the menu and kernel checkpoints above to separate loader work from
kernel entry. For the following comparisons build `apps/reset/build.omg`
from OsEmu `b79f82a` against each Silicon revision in separate sibling
checkouts. Set `BEFORE` to the runner built with Silicon `5eb665f` and
`AFTER` to the one built with `829f974` plus the isolated change from
`fdf99e2` (cherry-pick that commit onto `829f974` to exclude the intervening
XMM work). The input `menu.osfc` at 140,000,000 steps had SHA-256
`6290bc1fffc987b97e6993d2d890ae0bf572c55d4309953f544548cdc58457e7`.

```sh
for label in before after
do
  case "$label" in
    before) RUNNER=$BEFORE ;;
    after) RUNNER=$AFTER ;;
  esac
  time taskset -c 0 "$RUNNER" --ram=1024 --load --profile --progress=10000000 \
    --save-at=50000000 --map-iso "$ISO" <"$D/menu.osfc" \
    >"$D/loader-$label.osfc" 2>"$D/loader-$label.log" || exit 1
  taskset -c 0 "$RUNNER" --ram=1024 --load --profile --progress=1000000 \
    --save-at=10000000 --map-iso "$ISO" <"$D/720m.osfc" \
    >"$D/entry-$label.osfc" 2>"$D/entry-$label.log" || exit 1
done
for slice in loader entry
do
  cmp "$D/$slice-before.osfc" "$D/$slice-after.osfc" || exit 1
  cmp "$D/$slice-before.log" "$D/$slice-after.log" || exit 1
done
```

The 50-million-step slice recorded 450 of 769 samples on linear page
`0x36000` and 229 on `0x35000`. The loop at `0x36ea2` uses SHLD, NOT,
SHR and SAR on registers. Silicon `829f974` batches these instructions.
An isolated replay of its 79 bytes at CPL0 with synthetic stack data
and 524,288 iterations retired 16,252,930 instructions. Five paired
runs on CPU 2 reduced median user CPU time from 3.282 s (`e73bca5`)
to 2.052 s. Registers, flags, retirement count and test RAM matched.
BTX runs the actual loader at CPL3, which required the follow-up
change to allow validated register blocks in unpaged user code.

Three paired full-system loader runs on CPU 0 alternated the order
of the two builds. Times include reading the ISO for validation,
restoring RAM, executing the guest and saving the checkpoint.

| Silicon | User CPU seconds in run order | Median wall seconds |
| --- | --- | ---: |
| `5eb665f` | 37.142, 49.576, 48.731 | 54.646 |
| `829f974` + `fdf99e2` | 48.050, 44.017, 42.987 | 57.827 |

Median user CPU time fell 9.7%. Concurrent jobs and the spread of
times preclude a claim of faster wall-clock boot. All six runs gave
identical logs and the same checkpoint at step 190,000,000 with
SHA-256 `3708d594436552d4411f3126261b8759d530bedf0d33532d02ac48e2c76e540d`.

The separate 10-million-step replay entered long mode at `0x31e36`
and reached RIP `0xffffffff81106d94` at step 730,000,000. Both builds
and a third runner with Silicon `829f974` alone produced identical
profile logs and OSFC bytes. The resulting checkpoint had SHA-256
`a3d81195f3c77ac7977ab03a68ecd2909435bcef2e3b18d48630e52f02cce45c`.

## IDE resource diagnostic

With OsEmu `e787f7b` and Silicon `a7b4e99`, resume the 1,110,000,000
step checkpoint above for another 70,000,000 steps. The default PIO
profile reaches a kernel page fault during CAM discovery. The console
shows RIP `0xffffffff80543d50`, RAX zero, fault address `0x10` and
thread `cam/scanner`. The later backtrace includes `ata_pcichannel_reset`
and `ata_reinit`. A diagnostic build limiting the cached runner to one
attempt at a time produced an identical checkpoint from 1,150,000,000
to 1,180,000,000 steps.

For a QEMU comparison, trace the same ISO with
`-d in_asm,cpu -dfilter 0xffffffff80543c90..0xffffffff80543df0 -D "$D/cam.trace"`.
At `ata_pci_dmareset+0x20`, the kernel reads the bus resource at
`0x10(%rax)`. QEMU has a valid resource with I/O base `0xc000`.
The default OsEmu PCI function has no BAR4. A checkpoint retains this
choice, so enable [PIIX bus mastering](../devices/ide/#bus-master-ide)
at cold reset.

```sh
"$RUN" --ram=1024 --piix-dma --progress=10000000 --save-at=1250000000 \
  --map-iso "$ISO" <"$D/display.rom" >"$D/dma1250m.osfc" 2>"$D/dma1250m.log"
```

The DMA profile passed CAM discovery. At 1,250,000,000 steps the
console identified `OSEMU ATAPI CD-ROM 1.0`, 269,310 sectors and the
ISO root mount attempt. The controller reported `0x1529b8` bytes read
and zero errors. Keep this checkpoint for testing the user transition.

```sh
"$RUN" --ram=1024 --load --progress=10000000 --save-at=400000000 \
  --map-iso "$ISO" <"$D/dma1250m.osfc" >"$D/dma1650m.osfc" 2>"$D/dma1650m.log"
```

On the earlier `e787f7b` runner, continuing past this point produced
an explicit bus fault at physical `0xfed000f0` after `0x605e1363`
retired instructions. CS `0x43` and opcode `8b 91 f0 00 00 00` identify
a user-mode 32-bit load of the HPET main counter. The PC now accepts
mapped HPET data reads at either privilege level. Instruction fetches
and user-mode writes remain rejected.

The cold and resumed DMA boots on the old build stopped at the same
RIP `0x1604378e0670` with the same retirement count. With the HPET
change the console at two billion steps showed `intpm`, the SMBus
driver and the userland library search path. The live CD also reported
read-only filesystem errors when trying to write entropy files.

```sh
"$RUN" --ram=1024 --load --save-at=350000000 --map-iso "$ISO" \
  <"$D/dma1650m.osfc" >"$D/hpet2b.osfc" 2>"$D/hpet2b.log"
"$RUN" --ram=1024 --load --save-at=1000000000 --map-iso "$ISO" \
  <"$D/hpet2b.osfc" >"$D/hpet3b.osfc" 2>"$D/hpet3b.log"
"$RUN" --ram=1024 --piix-dma --save-at=3000000000 --map-iso "$ISO" \
  <"$D/display.rom" >"$D/cold3b.osfc" 2>"$D/cold3b.log"
cmp "$D/cold3b.osfc" "$D/hpet3b.osfc"
```

With OsEmu `3225082` and Silicon `a7b4e99`, both 104,813,728-byte
checkpoints had SHA-256
`06e3a108b6199ded9831d15a20735f3179b084cae6e0cddc7f18683ec6ef27fd`.
The console showed loopback configuration and startup of devd.

## Reach the installer and run a command

Continue from the three-billion-step checkpoint. At 3,750,000,000
steps the FreeBSD Installer welcome dialog offers Install, Shell and
Live System. Press extended Right, then Enter to start the shell.
Type `uname` and press Enter. Times are relative to each restored
checkpoint and keys use decimal PS/2 set 2 scan codes.

```sh
"$RUN" --ram=1024 --load --save-at=750000000 --map-iso "$ISO" \
  <"$D/hpet3b.osfc" >"$D/hpet3750m.osfc" 2>"$D/hpet3750m.log"
"$RUN" --ram=1024 --load --save-at=90000000,0:key:116:1:1,4000000:key:116:1:0,8000000:key:90:0:1,12000000:key:90:0:0 \
  --map-iso "$ISO" <"$D/hpet3750m.osfc" >"$D/shell.osfc" 2>"$D/shell.log"
PLAN='80000000,0:key:60:0:1,4000000:key:60:0:0,8000000:key:49:0:1,12000000:key:49:0:0,16000000:key:28:0:1,20000000:key:28:0:0,24000000:key:58:0:1,28000000:key:58:0:0,32000000:key:36:0:1,36000000:key:36:0:0,40000000:key:90:0:1,44000000:key:90:0:0'
"$RUN" --ram=1024 --load --save-at="$PLAN" --map-iso "$ISO" \
  <"$D/shell.osfc" >"$D/uname.osfc" 2>"$D/uname.log"
for N in hpet3750m shell uname; do
  "$RUN" --ram=1024 --load --frame=1 --map-iso "$ISO" \
    <"$D/$N.osfc" >"$D/$N.ppm" 2>"$D/$N-frame.log"
  test "$?" = 1 && grep -q 'budget exhausted' "$D/$N-frame.log" || exit 1
done
```

Check the three frames for the welcome dialog, a root prompt and
the following transcript. For QEMU, let the loader autoboot, wait
for the welcome dialog and issue `sendkey` for each of `right ret u n a m e ret`
in the monitor. Wait for the shell prompt before the first letter.
Both systems displayed the same command, response and new prompt.

```text
# uname
FreeBSD
#
```

Restoring the shell with Silicon `a7b4e99` and `3359b37` and replaying
the command produced identical 134,838,592-byte checkpoints. The
controller reported zero DMA errors. No writable disk or external
network was needed for this test. Installation remains unverified.

Check the exact OsEmu frame bytes independently of QEMU's different
console geometry. From the repository root after the commands above,
all three checks should pass.

```sh
(cd "$D" && sha256sum -c - <<'SUMS'
fc047fbf1e29dc95d85a3063f18c0cce6b319a05ee469522ec06f00f212803dd  hpet3750m.ppm
f15ef103e79e6f5b6a9b701bd61528dc082e0f139c29e2cb4094f888a924d434  shell.ppm
156b5829d9ae14496d45d9f6c6ec30f1fa7263e64820f907daa995dfa35d45e8  uname.ppm
SUMS
)
```

For an uninterrupted control with Silicon `3359b37`, replay the
keypresses at their absolute step indices on a cold boot.

```sh
PLAN='3920000000,3750000000:key:116:1:1,3754000000:key:116:1:0,3758000000:key:90:0:1,3762000000:key:90:0:0,3840000000:key:60:0:1,3844000000:key:60:0:0,3848000000:key:49:0:1,3852000000:key:49:0:0,3856000000:key:28:0:1,3860000000:key:28:0:0,3864000000:key:58:0:1,3868000000:key:58:0:0,3872000000:key:36:0:1,3876000000:key:36:0:0,3880000000:key:90:0:1,3884000000:key:90:0:0'
"$RUN" --ram=1024 --piix-dma --progress=10000000 --save-at="$PLAN" \
  --map-iso "$ISO" <"$D/display.rom" >"$D/cold-uname.osfc" 2>"$D/cold-uname.log"
cmp "$D/cold-uname.osfc" "$D/uname.osfc"
```

The uninterrupted and restored states at 3,920,000,000 steps had
SHA-256 `670aa8fe629d75e82d1676bc8afe0980d36d4ca8fe29ff290dbca11b4fe30a74`.
The [key schedule generator](../tools/key-plan/) also reproduced this
state from the shell. See the [offline disk test](freebsd-disk.md)
for the separate Disc 1 experiment.
