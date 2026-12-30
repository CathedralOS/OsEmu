# X11 on Alpine's Bochs framebuffer

Start with the 512 MiB [stock live shell](seabios.md#replay-a-checksum-from-the-stock-live-shell)
saved at `BIOS-42`. Use Alpine virt 3.22.2 x86-64, the default CPU,
PIIX ATAPI and a serial console. This is a live system with an
additional application disc. The kernel and initramfs on the boot
disc stay unchanged. Keep media and checkpoints private.

## Prepare a read-only application disc

Use the Alpine v3.22 main and community repositories for x86-64.
Resolve the following set with APK and verify the package signatures
against the keys from the original ISO.

```
xorg-server xf86-video-fbdev twm xterm font-misc-misc xf86-input-evdev
```

The test used APK 2.14.9 from the ISO and 74 verified packages,
including xorg-server 21.1.19-r0 and xterm 399-r0. The installed tree
was 343 MiB. The live guest had only 223.5 MiB free on its root tmpfs.

Create an empty staging directory called `tree`. Use APK's alternate
root with `--initdb --no-scripts --no-chown` and the verified offline
repositories. The unprivileged staging run reported directory ownership
errors and returned zero. Check the files, permissions and symlinks
before using the disc. The Rock Ridge image normalizes ownership.
Prepare the following directories and files within the staging tree.

```sh
mkdir -p tree/etc/X11 tree/sys tree/run tree/root tree/var/log tree/var/lib/xkb
mkfontdir tree/usr/share/fonts/misc
echo 'root:x:0:0:root:/tmp:/bin/sh' >tree/etc/passwd
echo 'root:x:0:' >tree/etc/group
ln -s /proc/self/mounts tree/etc/mtab
```

Use this `tree/etc/X11/xorg.conf` for the device assignments observed
below. Check them again when changing the machine or kernel.

```
Section "ServerFlags"
 Option "AutoAddDevices" "false"
 Option "AutoAddGPU" "false"
 Option "DontVTSwitch" "false"
EndSection
Section "Files"
 FontPath "/usr/share/fonts/misc"
EndSection
Section "Device"
 Identifier "Display"
 Driver "fbdev"
 Option "fbdev" "/dev/fb0"
EndSection
Section "InputDevice"
 Identifier "Keyboard"
 Driver "evdev"
 Option "Device" "/dev/input/event0"
 Option "CoreKeyboard"
EndSection
Section "InputDevice"
 Identifier "Pointer"
 Driver "evdev"
 Option "Device" "/dev/input/event2"
 Option "CorePointer"
EndSection
Section "Screen"
 Identifier "Screen"
 Device "Display"
 DefaultDepth 24
EndSection
Section "ServerLayout"
 Identifier "Seat"
 Screen "Screen"
 InputDevice "Keyboard" "CoreKeyboard"
 InputDevice "Pointer" "CorePointer"
EndSection
```

Build the image with `genisoimage -r -V X11 -o x.iso tree`.
Use the same file for every restore after the disc change.

## Exchange media and start Xorg

Run each line below separately at the serial prompt. With the reset
runner use a separate output path each time. For example, set
`CMD` to the guest line and run this in Bash from the host.

```bash
"$R" --ram=512 --load --steps=2500000000 \
  $'--save-dialog=# \n'"$CMD"$';echo DONE-$((7*9))\nDONE-63' \
  --map-iso "$ISO" <"$IN" >"$OUT" 2>"$LOG"
```

Check the guest output as well as the exit status. The final marker
only establishes that the shell reached the end of the line.

```sh
cat /proc/cmdline /proc/fb; ls /dev/fb*; lsmod | grep -E "drm|bochs|fb"; modprobe bochs; cat /proc/fb; ls /dev/dri; df -h; cat /etc/apk/repositories
modprobe evdev; cat /proc/bus/input/devices; cat /sys/class/graphics/fb0/virtual_size; umount /.modloop && umount /media/cdrom; echo UNMOUNT-$?
```

Expect `0 bochs-drmdrmfb`, `card0`, a 1280 by 800 framebuffer,
keyboard on event0, mouse on event2 and `UNMOUNT-0`. In the test
the unmounted state was at step `0x1bac1021f`. Run
[change_disc](../tools/change-disc/) on the host.

```sh
build/change-disc/change_disc --map-iso build/bench/alpine.iso x.iso \
  <unmount.osfc >disc.osfc
```

Resume `disc.osfc` with `ISO=x.iso`. The bind mounts provide
the guest's existing devices and writable temporary storage.

```sh
mount -t iso9660 -o ro,exec /dev/sr0 /mnt && for d in proc sys dev tmp run; do mount -o bind /$d /mnt/$d; done; mount -o bind /dev/pts /mnt/dev/pts; mount -o bind /tmp /mnt/var/lib/xkb; ls /mnt/usr/libexec; chroot /mnt /usr/libexec/Xorg -version
export DISPLAY=:0 HOME=/tmp; chroot /mnt /usr/libexec/Xorg :0 vt7 -nolisten tcp -noreset -retro -extension GLX -logfile /tmp/Xorg.log >/tmp/out 2>&1 & p=$!; for i in $(seq 1 80);do kill -0 $p || break; grep -q "event2" /tmp/Xorg.log 2>/dev/null && break; sleep 0.25; done; tail -10 /tmp/out; tail -12 /tmp/Xorg.log
```

The server reported 1.21.1.19, Linux 6.12.51-0-virt and pixman 0.46.4.
It loaded the configuration and registered a relative mouse with
scrollwheel support. The server checkpoint was at step `0x1eeb69e8d`.

## Open an interactive terminal

Run the next lines on the serial console using the same save dialog,
one line per restore. Adapt process IDs on a different boot. Allow
time for font loading before taking the reference checkpoint.

```sh
chroot /mnt /usr/bin/xterm -display :0 -title Alpine -geometry 92x30+190+115 -fn 10x20 -bg midnightblue -fg white -e /bin/sh -i >/tmp/term 2>&1 & sleep 1; chroot /mnt /usr/bin/twm -display :0 >/tmp/wm 2>&1 & sleep 1; cat /tmp/term /tmp/wm; grep XINPUT /tmp/Xorg.log; ps | grep -E "Xorg|xterm|twm"
sleep 4; cat /tmp/term /tmp/wm; ps | grep -E "Xorg|xterm|twm|sh -i"; tail -6 /tmp/Xorg.log
sleep 7; cat /tmp/term; for i in 1806 1867 1869; do cat /proc/$i/wchan; echo; ls -l /proc/$i/fd | tail -7; done; ps |tail -15
```

XInput registered the keyboard as device 6 and the mouse as device 7.
The first two checkpoints showed the X root pattern and pointer.
The window manager warned about 15 missing fonts for the fixed font
set. It displayed the window title, and xterm displayed a white
prompt on midnight blue. Only ASCII text was tested. Save this
focused desktop as `watch.osfc`. Its step was `0x21589cba3`.

## Type and drag with PS/2 input

Use the [key plan utility](../tools/key-plan/) and a known good reset
runner. Generate the reference files in a private directory. These
commands assume the paths in `R` and `KEY` are absolute. Check exit 0
for saves. A one-step frame ends with budget exhaustion and exit 1.

```bash
P=$("$KEY" 50000000 100000 '/bin/busybox uname -sr; echo $((6*7))' --enter --compact --delay=1000000) || exit 1
"$R" --ram=512 --load "--save-at=50000000,0:mouse:48:32:0,${P#*,}" \
  --map-iso x.iso <watch.osfc >quick.osfc
"$R" --ram=512 --load '--save-at=40000000,0:mouse:0:243:0,6000000:mouse:0:0:1,12000000:mouse:54:42:1,18000000:mouse:0:0:0' \
  --map-iso x.iso <quick.osfc >moved.osfc
"$R" --ram=512 --load --frame=1 --map-iso x.iso <quick.osfc >quick.ppm
"$R" --ram=512 --load --frame=1 --map-iso x.iso <moved.osfc >moved.ppm
```

Inspect the two PPM files before accepting them as references.
Expect `Linux 6.12.51-0-virt` and `42` on separate lines, then a
new prompt. The title bar should move 54 pixels right and 42 up,
with the same text still visible. A slower 2,000,000-step gap between
key events caused repeated characters and a shell syntax error.

The test used release Omega 67a11e155d7 and Silicon 7b79247 for the
reference frames. A restore while Shift was down at step 6,800,001
of typing reproduced the entire 50,000,000-step checkpoint. A second
restore 15,000,000 steps into the drag, with the left button held,
reproduced the 40,000,000-step checkpoint. The two restored frames
also matched their respective uninterrupted runs.

| Frame | PPM SHA-256 |
| --- | --- |
| Before input | `ed73a57736a420e5afff90d15e760c47e3f267714651bdfa51615aea051930bb` |
| Terminal response | `7e6f258abc7babaa52d344b1814f552e20cafd5e5228b4be22f085165a65bbd4` |
| Window moved | `8739dc37b1a0a17a0e46e27ef0f6b1cab7d8946fc9816582b45212c203d804b2` |

Run the [automated comparison](../tools/cpu-replay/#x11-desktop)
when changing runners. The test covers a single 2D terminal,
window manager, input and replay. It leaves installation of a
persistent desktop, accelerated graphics and additional clients open.

## Compare the desktop against QEMU TCG

Use QEMU 10.0.13 with the same two media images, SeaBIOS and standard
VGA. QEMU can take the second disc from reset. In the host command
below, set `DIR` to the private fixture directory.

```sh
qemu-system-x86_64 -machine pc,accel=tcg,smm=off -m 512 -nic none \
  -vga std -display none -serial mon:stdio -boot order=d \
  -bios build/bench/bios.bin -cdrom build/bench/alpine.iso \
  -drive file="$DIR/x.iso",format=raw,media=cdrom,if=ide,index=3,readonly=on \
  -no-reboot -rtc base=2026-12-28T00:00:00,clock=vm
```

At the ISOLINUX prompt enter `virt console=ttyS0,115200 nokaslr`.
Log in as root, load evdev, check device numbering, and use
`/dev/sr1` in the mount command above. Leave the boot disc mounted.
Start Xorg, xterm and twm as above. Switch to the monitor with
Ctrl+A then C. Use `screendump PATH` for each comparison.
Wait for the terminal prompt before the first capture.

The initial PPM matched `watch.ppm` byte for byte. Use
`mouse_move 48 -32`, then issue `sendkey KEY 20` for each of these
keys individually, waiting for each release before the next key.

```
slash b i n slash b u s y b o x spc u n a m e spc minus s r semicolon spc e c h o spc shift-4 shift-9 shift-9 6 shift-8 7 shift-0 shift-0 ret
```

The frame with the two command results matched `quick.ppm` exactly.
Capture it before the pointer hides. The monitor uses positive Y
down. A single `mouse_move 0 -243` overshot the title bar on TCG.
After repositioning the pointer the window moved correctly. Undo
the drag and return to the same starting position, or repeat from
the terminal response. Use these smaller movements on both guests.

```
mouse_move 0 -120
mouse_move 0 -123
mouse_button 1
mouse_move 54 -42
mouse_button 0
```

Allow repainting between events. The comparison used about 700 ms
of host time between monitor commands. Run this counterpart on OsEmu.

```sh
"$R" --ram=512 --load \
  '--frame=95000000,0:mouse:0:120:0,5000000:mouse:0:123:0,11000000:mouse:0:0:1,17000000:mouse:54:42:1,23000000:mouse:0:0:0' \
  --map-iso x.iso <quick.osfc >short.ppm
```

The resulting PPMs matched exactly. Their SHA-256 was
`7451181799c3ae00f55f1bae853674fcba51f4eebb1848a67df81026c5eb2aaa`.
At the earlier 40-million-step cut in the single-movement test
`moved.ppm` differed from the final TCG frame at 3,036 border
pixels. Advancing `moved.osfc` another 50 million steps with no input
also reproduced the final TCG frame exactly. Keep the intermediate
frame for replay testing. Input timing, pointer motion for the large
delta and wall-clock performance remain separate questions.
