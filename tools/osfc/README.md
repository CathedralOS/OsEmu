# Inspect or extract an OSFC checkpoint

Use this Omega tool to recover individual disks and firmware files from
a [cold PC checkpoint](../../machines/cold_checkpoint/). Supply a trusted
checkpoint path. The tool reads the saved bytes into private pages.
It does not run the CPU, allocate guest RAM or require the original ISO.

`--info` reports the CPU count. During single-CPU firmware startup it
prints `bootstrap=1` and `rip` is the offset within the code segment.
It prints `primary_external=1` when
the primary disk is [stored separately](../../apps/desktop/#keep-a-sparse-primary-disk-outside-the-checkpoint).
In that case the displayed disk size describes the external file.
Inspection validates the binding in the checkpoint. Restore checks
the external file itself. `--primary` returns 2 with empty stdout for
an external disk. VARS, CODE and the secondary remain extractable.

```
omega build --compare-tests tools/osfc/build.omg
omega build --build-dir build/osfc tools/osfc/build.omg
build/osfc/osfc --info build/picker.osfc
build/osfc/osfc --code build/picker.osfc > build/recovered-code.fd
build/osfc/osfc --vars build/picker.osfc > build/recovered-vars.fd
build/osfc/osfc --primary build/picker.osfc > build/recovered-esp.raw
build/osfc/osfc --secondary build/picker.osfc > build/recovered-data.raw
```

For small inputs use `omega run tools/osfc/build.omg -- --info FILE.osfc`.
Redirect each output to a new path.
Shell redirection truncates an existing destination before the tool runs.
Keep output only on exit status zero.

`--info` reports decimal counts including the cumulative step, retired
instructions, RIP, memory and firmware sizes. Optional firmware tables
appear as `spcr=1` and `waet=1` when present. The storage section identifies
the controller, current firmware boot preference and disk format.
`boot=firmware` leaves boot order to the guest firmware. Sectors are
512 bytes. Sparse pages are 64 KiB. `stored_bytes` gives the exact length
of an extraction. For an OSAD primary, use a matching filename.

```
build/osfc/osfc --primary build/alpine.osfc > build/recovered.osad
```

The OSAD stream contains the page table information and allocated data
needed for a new boot. The [converter](../osad-raw/) can expand it to a
raw disk if needed. Extracted disks reflect writes already committed to
the emulated drive. The running filesystem may still have cached writes
in RAM. Resume the guest and sync the filesystem before taking the
checkpoint when you need a clean disk image.

The tool checks the container checksum, CPU header and checksum, RAM and
VGA page records, storage sizes and any embedded OSAD streams before
writing. An invalid checkpoint or absent drive returns 2 with no payload.
These checks do not authenticate a file or prove that every device can
resume. Use the original ISO for a complete machine restore.

The two-disk Cathedral user-picker checkpoint produced firmware CODE,
primary and secondary disks identical to their original files. An Alpine
checkpoint yielded a 3,672,576-byte OSAD for a 64 GiB SATA disk with 56
allocated pages. Missing and truncated inputs produced no output.

## Inspect, edit or create a PC input journal

Use `--dump-inputs` on an [OSIN recording](../../machines/replay/#checkpoint-input-journals).
Keep both files private because they can contain typed passwords.

```
omega run tools/osfc/build.omg -- --dump-inputs build/in.osin >build/inputs.txt
omega run tools/osfc/build.omg -- --make-inputs build/inputs.txt >build/copy.osin
cmp build/in.osin build/copy.osin
```

For long sessions use the native build. Here is the complete text of a
recording that typed a 7 and Return in a running Alpine shell. The two
checksums depend on the exact machine state.

```
start=5897346880814331046
steps=34000000
reboot=0
check=external:2475021288630077818
2000000:serial:55
3000000:serial:13
```

Use the four header lines in that order. Copy `start=` from `osfc --info`
on the initial checkpoint. Steps are relative to restore and range from
zero through one trillion. Set `reboot=1` to follow guest resets. Use
`check=none` to author new inputs. To verify a known final state, use
`check=inline:N` or `check=external:N` with the final OSFC's decimal
`start` value. External verification covers the binding to the saved
sparse disk. The [desktop runner](../../apps/desktop/) checks these
values when replaying against actual machine state.

Each subsequent line holds one event in decimal schedule syntax.

```
0:key:90:0:1
0:key:90:0:0
1:mouse:-3:5:1
2:wheel:-1:0
3:point:16384:8192:0:1
4:hid:4:1
5:hid:4:0
6:serial:13
7:power
```

The file accepts up to 1,048,575 events with nondecreasing timestamps.
Ties preserve line order, including at the final step. Mouse displacements
can use the full signed 32-bit range. Device availability and input queue
capacity are checked during playback. The converter validates the journal
CRC, record fields, length and ordering. It requires no checkpoint or ISO.
Both the native build and `omega run` reproduced the Alpine recording
byte for byte.

### Send a whole serial line

For a long command use `STEP:line:INTERVAL:TEXT`. The assembler emits the
literal bytes of TEXT at INTERVAL steps apart, then a carriage return
after one more interval. An empty TEXT sends just Return. Each interval
must be positive. The entire row can occupy up to 4,096 bytes. Spaces and
colons in TEXT are preserved. No substitutions or escapes are performed.
Use `serial` for arbitrary control bytes. Dumping shows the expanded events.

For example, use `start=` from the [Alpine DHCP checkpoint](../../docs/net.md#carry-the-lease-across-a-cold-boot-checkpoint)
and put the following in `build/ping.txt`.

```
start=8483698380532625136
steps=60000000
reboot=0
check=none
1000000:line:200000:ip -4 addr show dev eth0; ping -c 1 -W 2 192.0.2.1; echo SERIAL-LINE-$?-$((21*6))
```

```
build/osfc/osfc --make-inputs build/ping.txt >build/ping.osin
build/desktop/osemu_desktop --hidden --serial --map-iso --replay=build/ping.osin \
  --save build/live-net.osfc build/live-alpine.iso >build/ping.osfc 2>build/ping.log
build/osfc/osfc --info build/ping.osfc
```

This sent 82 events. Alpine printed `SERIAL-LINE-0-126`. Repeating
with `check=inline:13013493120053488089` produced an identical checkpoint
on the same starting image. Choose timing that lets the guest drain its
UART. If it refuses an event the runner stops at that event.
