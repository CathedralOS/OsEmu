# Ubuntu Server from ARM64 firmware with a writable disk

This lab starts at EDK2 reset. GRUB reads the HWE kernel and initramfs
from the original ARM64 ISO. Casper mounts the live system, systemd
starts as PID 1 and Subiquity uses the PL011 serial console. The guest
has one CPU, 2 GiB RAM, ACPI, a fixed initial clock and two VirtIO
block devices. It has no network adapter.

| Linux device | Medium | Capacity | Access |
| --- | --- | ---: | --- |
| `vda` | Ubuntu 24.04.5 live server ISO | 7,471,704 sectors | Read-only |
| `vdb` | New sparse target | 67,108,864 sectors | Writable, 8 GiB page allowance |

The writable target exists only in private emulator memory until
the launcher exports it. Do not substitute an existing disk for the
blank target in the first command.

## Prepare the lab

Use the [firmware images](../firmware/arm64/) and the
[Ubuntu Server ARM64 ISO](https://cdimage.ubuntu.com/ubuntu/releases/24.04/release/ubuntu-24.04.5-live-server-arm64.iso).
Place the ISO in `build/arm64/casper/` and check it against
[Ubuntu's SHA256SUMS](https://cdimage.ubuntu.com/ubuntu/releases/24.04/release/SHA256SUMS).
The tested 3,825,512,448-byte ISO has SHA-256
`f12484464c7d4d73e2167e0a7dbda1e669f8fae9bcf778dc0944937034b320cb`.
Keep the mapped image unchanged while the emulator runs.

Run from the OsEmu root, in Bash or Zsh for the literal escape sequences.

```
omega build --build-dir build/arm64/edk/app apps/arm64/build.omg
omega build --build-dir build/arm64/edk/grid tools/terminal/build.omg
omega build --build-dir build/arm64/edk/check tools/osav/build.omg
omega build --build-dir build/arm64/edk/disk tools/osad-raw/build.omg
omega build --build-dir build/arm64/edk/vars tools/uefi-vars/build.omg
cd build/arm64/edk
umask 077
ROM=/opt/homebrew/share/qemu/edk2-aarch64-code.fd
VARS=/opt/homebrew/share/qemu/edk2-arm-vars.fd
ISO=../casper/ubuntu-24.04.5-live-server-arm64.iso
shasum -a 256 "$ROM" "$VARS" "$ISO"
```

Allow space for two complete checkpoint pairs at once. Each save
produces an OSAV containing guest memory and device state, and a
separate OSAD containing allocated target pages. Keep the matching
pair together. Each output name must be new. Check the exit status
and final log line before moving to the next step. A successful
`-stop` capture with `unsupported=` preserves the faulting instruction.
A capture with `budget exhausted` can resume the pending wait using
[the reported byte offsets](../firmware/arm64/#continuing-a-long-firmware-run).
In either case the requested serial marker is still pending.

## Boot through systemd

```
app/osemu_arm64 --server=2048 --rtc=2026-12-28 --acpi --map-iso --target=32,8192 --target-out=uinstall1.osad $'--save-uefi-stop=The highlighted entry will be executed automatically\nc\ngrub> \nlinux /casper/hwe-vmlinuz earlycon=pl011,0x09000000 console=ttyAMA0 nokaslr rootfstype=ramfs boot=casper ro\ngrub> \ninitrd /casper/hwe-initrd\ngrub> \nboot\nsystemd[1]: Detected architecture arm64.' "$VARS" "$ISO" <"$ROM" >uinstall1.osav 2>uinstall1.log
app/osemu_arm64 --server=2048 --map-iso --target-osad=uinstall1.osad --target-out=uinstall2.osad '--resave-uefi-stop=Ubuntu 24.04.5 LTS ubuntu-server ttyAMA0' "$ROM" "$ISO" <uinstall1.osav >uinstall2.osav 2>uinstall2.log
cmp uinstall1.osad uinstall2.osad
```

The first run booted Linux `7.0.0-31-generic`. It found the ACPI RSDP
at `0xbcb43018` and the two disks above. The architecture message
arrived at step 27,694,409,053. The second run printed the serial banner
at step 101,423,632,529. Both disk exports were empty 2,048-byte OSAD
headers with SHA-256
`97717c0aba4ab65c4281725efe70a8ffaa5e2161efecc42fd77ed7c1ca2e9712`.
The RTC and ACPI profile are restored from the snapshot.

## Reach the installer

```
app/osemu_arm64 --server=2048 --steps=125000000000 --progress=10000000000 --save-on-budget --map-iso --target-osad=uinstall2.osad --target-out=uinstall3.osad $'--resave-uefi-stop=\x1b[22;29H\x1b[?25h' "$ROM" "$ISO" <uinstall2.osav >uinstall3.osav 2>uinstall3.log
grid/terminal_grid $'--until=\x1b[22;29H\x1b[?25h' <uinstall3.log
```

The wait matches Subiquity's cursor after it draws the serial mode
chooser. Earlier in this run the guest printed `connecting...` and
`waiting for cloud-init...`. The progress reports every 10 billion
steps are host diagnostics on stderr.

The guest reached **Continue in rich mode** at step 189,894,319,945.
The resulting 80 by 24 grid matched the
[QEMU reference](../firmware/arm64/#subiquity-language-chooser) byte
for byte with SHA-256
`bf272a8710a9bad58c0d9e3c66cd29d46d7c03eddbc0972391503867f798d8f9`.
The OSAV used 2,115,145,360 bytes. The target was still blank.

## Continue offline

The following plan presses Enter only after each recorded cursor
sequence. It accepts rich mode, English, the English (US) keyboard,
Ubuntu Server, offline operation, a blank proxy and the default mirror.
The terminal is 80 columns by 24 rows. Check the installer version and
screen before continuing if your cursor locations differ.

```
app/osemu_arm64 --server=2048 --steps=15000000000 --save-on-budget --map-iso --target-osad=uinstall3.osad --target-out=uinstall4.osad $'--resave-uefi-send=\n\x1b[10;19H\x1b[?25h\n\n\x1b[22;36H\x1b[?25h\n\n\x1b[22;36H\x1b[?25h\n\n\x1b[22;29H\x1b[?25h\n\n\x1b[22;36H\x1b[?25h\n\n\x1b[22;36H\x1b[?25h\n\n\x1b[?25h' "$ROM" "$ISO" <uinstall3.osav >uinstall4.osav 2>uinstall4.log
grid/terminal_grid --ppm $'--until=\x1b[10;19H\x1b[?25h' <uinstall4.log >language.ppm
grid/terminal_grid $'--until=\x1b[22;28H\x1b[?25h' <uinstall4.log
```

The language image matched the QEMU render with SHA-256
`0bb100966f963f9b718cdab2255f27d3b64ac4f6f5addce72298c9a470eff5af`.
The captured guest had **Continue without updating** selected at step
193,094,189,510. The next Enter selects it.

```
app/osemu_arm64 --server=2048 --steps=10000000000 --save-on-budget --map-iso --target-osad=uinstall4.osad --target-out=uinstall5.osad $'--resave-uefi-send=\n\x1b[6;4H\x1b[?25h' "$ROM" "$ISO" <uinstall4.osav >uinstall5.osav 2>uinstall5.log
cat uinstall4.log uinstall5.log | grid/terminal_grid $'--until=\x1b[6;4H\x1b[?25h'
cmp uinstall1.osad uinstall5.osad
```

At step 202,701,839,471 the **Guided storage configuration** page
showed `OSEMU-VIRTIO-BLK-002 local disk 32.000G`. Subiquity selected
the entire disk with LVM enabled and LUKS disabled. The target export
still matched the initial empty OSAD.

## Review the proposed partitions

Five Tabs focus **Done**. Two Enter presses open the layout and
the confirmation dialog in turn. Inspect the proposed partitions and
check the named disk before proceeding.

```
app/osemu_arm64 --server=2048 --steps=10000000000 --save-on-budget --map-iso --target-osad=uinstall5.osad --target-out=uinstall6.osad $'--resave-uefi-send=\t\t\t\t\t\n\x1b[21;36H\x1b[?25h\n\n\x1b[?25h' "$ROM" "$ISO" <uinstall5.osav >uinstall6.osav 2>uinstall6.log
cat uinstall5.log uinstall6.log | grid/terminal_grid $'--until=\x1b[21;36H\x1b[?25h'
cmp uinstall1.osad uinstall6.osad
```

The proposed EFI partition was 1.049G FAT32. The installer assigned
2.000G ext4 to `/boot` and 14.472G ext4 to `/` in `ubuntu-vg`. At step
204,571,574,956 the confirmation dialog had **No** selected. The
original disk and the exported target still matched exactly.

The following command authorizes partitioning the **blank guest
target** by selecting **Continue**. Confirm that the previous screen
shows only the intended 32 GiB disk selected before running it. The
installer ISO remains read-only.

```
app/osemu_arm64 --server=2048 --steps=8000000000 --save-on-budget --map-iso --target-osad=uinstall6.osad --target-out=uinstall7.osad $'--resave-uefi-send=\t\n\x1b[8;27H\x1b[?25h' "$ROM" "$ISO" <uinstall6.osav >uinstall7.osav 2>uinstall7.log
cat uinstall6.log uinstall7.log | grid/terminal_grid $'--until=\x1b[8;27H\x1b[?25h'
```

The **Profile configuration** screen appeared at step 205,848,147,294.
The installer had accepted the storage layout and had yet to write any
target pages. This checkpoint is a convenient place to try alternative
profile input without repeating firmware startup.

Use disposable guest data on this isolated machine. Command-line
arguments, transcripts and checkpoints can contain sensitive input.
Keep the files private and never reuse real credentials here.

## From profile to Installing system

For the profile run, keep the same options as above, use
`uinstall7.osav` and `uinstall7.osad` as inputs, and capture
`uinstall8.osav`, `uinstall8.osad` and `uinstall8.log`. In the
`--resave-uefi-send=` plan enter the test name, hostname, username,
test password and its confirmation, with a Tab after each field.
The last Tab focuses **Done**. End that send line with a newline
and wait for `\x1b[22;36H\x1b[?25h`. Use actual Tab, newline and
escape bytes in the argument. Keep the profile input out of tracked
files.

The test reached **Skip Ubuntu Pro setup for now** at step
209,139,874,345. Enter selects it. On **SSH configuration** the
**Install OpenSSH server** box was unchecked at step 209,336,543,222.
Tab and Enter left it unchecked and continued to **Installing system**.

```
app/osemu_arm64 --server=2048 --steps=6000000000 --save-on-budget --map-iso --target-osad=uinstall8.osad --target-out=uinstall9.osad $'--resave-uefi-send=\n\x1b[7;4H\x1b[?25h' "$ROM" "$ISO" <uinstall8.osav >uinstall9.osav 2>uinstall9.log
app/osemu_arm64 --server=2048 --steps=6000000000 --save-on-budget --map-iso --target-osad=uinstall9.osad --target-out=uinstall10.osad $'--resave-uefi-send=\t\nInstalling system' "$ROM" "$ISO" <uinstall9.osav >uinstall10.osav 2>uinstall10.log
```

The installer title appeared at step 209,570,535,827. The target
still matched the empty OSAD. The first visible installation task
on resume was **configuring apt**.

## Continue installation in bounded runs

The installation can take multiple runs. Wait for the final action
without sending another key. The following example compresses the
OSAV stream as it arrives. Use a fresh output basename each time.

```
set -o pipefail
app/osemu_arm64 --server=2048 --steps=100000000000 --progress=10000000000 --save-on-budget --map-iso --target-osad=uinstall10.osad --target-out=uinstall11.osad '--resave-uefi-stop=Reboot Now' "$ROM" "$ISO" <uinstall10.osav 2>uinstall11.log | gzip -1 >uinstall11.osav.gz
gzip -dc uinstall11.osav.gz | check/osav --verify-target=uinstall11.osad
```

Check the final log line and the [checkpoint inspector](../tools/osav/)
output. A verified pair has `target_verified=1`. Stop once the serial
log contains **Reboot Now**. On budget exhaustion, reuse the continuation
option with the same wait. For example, a pending wait with zero
matched bytes resumes as follows.

```
gzip -dc uinstall11.osav.gz | app/osemu_arm64 --server=2048 --steps=100000000000 --progress=10000000000 --save-on-budget=0,0 --map-iso --target-osad=uinstall11.osad --target-out=uinstall12.osad '--resave-uefi-stop=Reboot Now' "$ROM" "$ISO" 2>uinstall12.log | gzip -1 >uinstall12.osav.gz
gzip -dc uinstall12.osav.gz | check/osav --verify-target=uinstall12.osad
```

Two earlier builds stopped in EL0 on `ADDP D6,V6.2D` at step
226,123,103,427 and `UMLAL V2.2D,V6.2S,V3.2S` at step 273,045,675,416.
Both checkpoints verified with zero target pages allocated. Resuming
those exact instructions with the updated CPU reached **executing
curtin install initial step**. Current builds can pass those points
within a single run.

A third checkpoint stopped on `NEG V3.2D,V3.2D` at step 295,238,180,008.
The installer had started partitioning and allocated 3 MiB of target
storage. After that instruction was implemented, the saved guest
continued through filesystem setup into **running 'curtin extract'**.
The [OSAV inspector](../tools/osav/) can show the instruction window at
such a stop. The [VARS inspector](../tools/uefi-vars/) reads the saved
firmware boot options without resuming the guest.

```
gzip -dc uinstall13.osav.gz | check/osav --pc
gzip -dc uinstall13.osav.gz | check/osav --vars | vars/uefi_vars
```

At step 395,238,180,008, while curtin was copying the install image,
the paired target had 16,464 allocated pages. The following commands
verified the checkpoint and the guest's new storage layout independently.

```
gzip -dc uinstall14.osav.gz | check/osav --verify-target=uinstall14.osad
disk/osad_raw --check-ubuntu-lvm uinstall14.osad
```

The [disk inspector](../tools/osad-raw/) found both GPT copies, a FAT32
ESP, an ext4 boot filesystem and a single linear `ubuntu-vg/ubuntu-lv`
mapping to an ext4 root. The separate `--check-uefi-arm64` test still
reported a missing or invalid fallback loader at this intermediate point.
Keep the ISO attached and continue waiting for **Reboot Now**.
