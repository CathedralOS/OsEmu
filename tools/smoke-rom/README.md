# PC firmware smoke ROMs

The Omega emitter writes a 64 KiB PC firmware image to stdout.
Without options it runs the [ring 3 smoke test](../../README.md)
after the reset bootstrap. The separate `--vars` option emits a
4 KiB blank variable store.

## Resume with 32-bit paging

The protected-mode ROM uses a 4 MiB identity mapping for code and
a 4 KiB mapping from `0xc0005000` to physical `0x3000`. It writes
through the high alias, reads a byte through each mapping and sends
both to COM1. The save point follows the store and precedes the reads.

```
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --paging32 > build/page.rom
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --steps=20000 <build/page.rom >build/cold.out
build/reset/osemu_reset --save-at=14363 <build/page.rom >build/page.osfc
build/reset/osemu_reset --load --steps=6 <build/page.osfc >build/resume.out
qemu-system-x86_64 -machine pc -accel tcg -cpu max -m 256M \
  -nodefaults -monitor none -display none -serial stdio -no-reboot \
  -bios build/page.rom -device isa-debug-exit,iobase=0xf4,iosize=4 >build/qemu.out
cmp build/cold.out build/resume.out
cmp build/cold.out build/qemu.out
```

With Silicon `484dbe7` both OsEmu runs returned 0 after 34 retired
instructions. The saved CPU had retired 28. QEMU returned 33 for
the same debug exit. All three wrote `P4` without a newline.
The native and Psi ROMs matched byte for byte.

## Wake a halted 32-bit processor

With both PICs masked, the firmware installs a 32-bit IDT gate, arms
the local APIC timer and executes STI and HLT. The handler acknowledges
the interrupt and sends `T` to COM1. The caller sends `3` after IRETD.

```
omega build --build-dir build/smoke tools/smoke-rom/build.omg
build/smoke/smoke_rom --timer32 >build/timer.rom
build/reset/osemu_reset --steps=20000 <build/timer.rom >build/timer.out
build/reset/osemu_reset --smp=2 --steps=250000 <build/timer.rom >build/pair.out
build/reset/osemu_reset --save-at=14366 <build/timer.rom >build/timer.osfc
build/reset/osemu_reset --load --steps=24 <build/timer.osfc >build/resume.out
qemu-system-x86_64 -machine pc -accel tcg -cpu max -m 256M \
  -nodefaults -monitor none -display none -serial stdio -no-reboot \
  -bios build/timer.rom -device isa-debug-exit,iobase=0xf4,iosize=4 >build/qemu.out
cmp build/timer.out build/qemu.out
cmp build/pair.out build/qemu.out
cmp build/resume.out build/qemu.out
```

All four wrote `T3`. QEMU exited with status 33. OsEmu reported
36 retired instructions. With two cores the shared scheduler counted
the idle clocks while AP1 waited for SIPI. With one core the runner
advanced to the timer deadline during HLT.

## Start a second CPU

Generate a ROM, start OsEmu at its reset vector, then run the same
bytes on QEMU with two virtual CPUs. No operating system, disk or
external firmware is needed.

```
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --dual > build/dual.rom
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --smp=2 --steps=100000 < build/dual.rom
qemu-system-x86_64 -machine pc -accel tcg -cpu max -smp 2 -m 256M \
  -nodefaults -monitor none -display none -serial stdio -no-reboot \
  -bios build/dual.rom -device isa-debug-exit,iobase=0xf4,iosize=4
```

Both runs must emit `01` without a newline. OsEmu reports debug
exit 10h and returns 0. QEMU maps the same write to status 33.
On macOS arm64 the native emitter and Psi produced identical images.
The OsEmu run took 14,491 total steps, including 37 on AP1.
QEMU 11.0.2 passed with the default TCG configuration and with
`-accel tcg,thread=single`.

The bootstrap processor compares its CPUID and local APIC IDs with
zero, checks [CMOS byte 5Fh](../../devices/rtc/) for two processors,
prints `0` on COM1 and clears shared RAM at 7000h. It sends an INIT
and a startup IPI to APIC ID 1. Vector 06h starts the application
processor at 0600:0000. This CPU loads the shared GDT and page tables,
enters long mode at 6100h, checks both IDs against one, stores its ID
at 7000h and halts. The bootstrap processor prints `1` and exits
only after reading that value. Failed checks or an expired poll
budget write 11h to port F4h. With one CPU both emulators reached
that failure path before printing either digit.

## Exchange two directed interrupts

Use the same commands with `--ipi` in place of `--dual`. The two
CPUs enter long mode as above. Each loads the same IDT, has its own
stack and waits with `STI` followed by `HLT`. The bootstrap processor
sends vector 41h to APIC ID 1. That core prints `A` and returns
vector 42h to APIC ID 0. Each handler checks its local in-service
bit, writes an end-of-interrupt command, verifies the bit cleared
and records the vector in shared memory before `IRETQ`. The bootstrap
processor checks both bytes before printing `B` and exiting.

OsEmu and QEMU 11.0.2 emitted `0AB` and reached the same success port
write as the startup test. OsEmu used 14,531 steps with 59 on AP1.
If either interrupt is lost, the step limit bounds the wait in OsEmu.

To exercise both processors halted together, generate `--ipi-tick`.
After printing `A`, AP1 arms its own one-shot local APIC timer on
vector 43h with a divide-by-one setting and count 32,768. Both cores
wait in `HLT`. The timer must wake AP1 before it can print `T` and
send the reply to the bootstrap processor.

On this ROM `--smp=2 --steps=30000` stopped inside the idle interval,
printing only `0A` with status 1. At 47,317 steps OsEmu finished with
`0ATB`, 79 AP1 steps and status 0. Both QEMU TCG threading modes
produced `0ATB` and status 33.

## Repeat the IPI exchange across a warm reset

Generate `--ipi-reset` and run QEMU with reboot enabled. Leave out
`-no-reboot` so that the firmware can run twice.

```
omega run --target windows_x86_64 tools/smoke-rom/build.omg -- --ipi-reset > build/ipi-reset.rom
build/reset/osemu_reset --reboot --smp=2 --steps=60000 <build/ipi-reset.rom
qemu-system-x86_64 -machine pc -accel tcg -cpu max -smp 2 -m 256M \
  -nodefaults -monitor none -display none -serial stdio -bios build/ipi-reset.rom \
  -device isa-debug-exit,iobase=0xf4,iosize=4
```

After a successful exchange the bootstrap processor writes `IPI1` to
RAM at 1 MiB and requests a system reset by writing 06h to port CF9h.
The reset bootstrap clears the low-memory mailbox. Both processors
must repeat the exchange. Only a second completion with exactly the
saved marker replaces it with `IPI2` and exits successfully.

QEMU 11.0.2 emitted `0AB0AB` and returned 33 with both default and
single-threaded TCG. Without following resets, OsEmu emitted `0AB`
and reported a guest reset at step 14,537. With `--reboot`, OsEmu emitted
`0AB0AB` and returned 0 at step 29,075, including 118 AP1 steps.

To compare four paths across that reset, save two steps before the
request. Capture a second checkpoint three steps before debug exit.
Use an unused filename for the desktop journal.

```
RUN=build/reset/osemu_reset
DESK=build/desktop/osemu_desktop
"$RUN" --smp=2 --save-at=14535 <build/ipi-reset.rom >build/before.osfc
"$RUN" --load --reboot --save-at=14537 <build/before.osfc >build/after.osfc
"$RUN" --reboot --smp=2 --save-at=29072 <build/ipi-reset.rom >build/reference.osfc
"$DESK" --hidden --reboot --steps=14537 --save --record=build/reset.osin \
  build/before.osfc >build/gui.osfc
"$DESK" --hidden --save --replay=build/reset.osin build/before.osfc >build/replayed.osfc
cmp build/after.osfc build/reference.osfc
cmp build/gui.osfc build/reference.osfc
cmp build/replayed.osfc build/reference.osfc
```

All four paths produced the same bytes. This journal captures the
reboot policy and expected final checksum without any external input.

## Repair and retry supervisor page faults

`--fault64` boots through the reset vector with CR0.WP and EFER.NXE
set. It creates three aliases of physical page `0x7000`. The handler
validates the complete error word, CR2 and saved RIP. It installs a
present writable executable PTE, invalidates the translation with
INVLPG and returns with IRETQ. Each three-byte result includes the
error code plus ASCII '0', the result of the retry and the two leaf
bits for dirty and accessed as a digit.

| Access | CR2 | Error | Serial | Observation |
| --- | --- | ---: | --- | --- |
| Missing page read | 0x200080 | 0 | `0R1` | Read 'R', accessed only |
| Protected write after read | 0x201080 | 3 | `3W3` | Read 'W' through the first alias, accessed and dirty |
| Instruction fetch after CALL | 0x202000 | 17 | `AX1` | Saved RIP is the target. RET returns 'X', accessed only |

From the checkout root, point QEMU at the TCG executable and RUN at
the reset binary. Use a separate directory for the outputs.

```sh
set -eu
D=$(mktemp -d build/fault64.XXXXXX)
omega build --compare-tests --build-dir "$D" tools/smoke-rom/build.omg
omega build --build-dir "$D" tools/smoke-rom/build.omg
"$D/smoke_rom" --fault64 >"$D/guest.rom"
rc=0
timeout 20 "$QEMU" -machine pc,accel=tcg,smm=off -cpu max -m 256M \
  -nodefaults -monitor none -display none -serial stdio -no-reboot \
  -bios "$D/guest.rom" -device isa-debug-exit,iobase=0xf4,iosize=4 \
  >"$D/tcg" || rc=$?
test "$rc" = 33
"$RUN" --steps=16000 <"$D/guest.rom" >"$D/model"
printf %s 0R13W3AX1 | cmp - "$D/tcg"
cmp "$D/tcg" "$D/model"
```

QEMU 10.0.13 returned 33, and OsEmu with Silicon 96d8c0f retired
117 instructions and returned 0. The ROM SHA-256 was
`f67ead93d49206b2c70892644f460a2ed3959d1f36486cc95e319a7721ffd265`.
As a negative control, changing the expected write error from 3 to 1
at ROM offset `0xd22f` produced `0R1!` on both machines. QEMU returned
35 and OsEmu reported an unhandled write of 0x11 to port 0xf4.
See [fault checkpoint replay](../cpu-replay/#fault-checkpoint-replay).

## Retry from ring 3

Repeat the supervisor comparison with `--userfault` and expect
`5R17W3EX1`. This variant reuses the original IRETQ bootstrap and
user stack. Three user accesses fault in sequence. The handler
checks the full 64-bit address in CR2, the interrupted RIP and the
error word before authorizing the retry. INT 80h reports the result
from the TSS stack and verifies the saved user CS is 0x2b. Both
serial output and the debug exit happen in ring 0.

| CR2 | Reason | Error | Serial |
| --- | --- | ---: | --- |
| 0x8000200080 | Supervisor leaf read at CPL 3 | 5 | `5R1` |
| 0x8000201080 | Write to a read-only user leaf | 7 | `7W3` |
| 0x8000202000 | Instruction fetch from an NX user leaf | 21 | `EX1` |

The error character is the error word plus ASCII '0'. QEMU TCG
10.0.13 returned 33. OsEmu with Silicon 96d8c0f returned 0 after
131 retired instructions. The ROM SHA-256 was
`93076131620a92cc15bbcb3899f0b6395bcc3729ab3a7b7917d4040e4d0208b9`.

As a negative control, replace the REX.W prefix at offset `0x6050`
with NOP in a disposable ROM. This truncates the expected RIP to
`0x202000`. TCG and OsEmu both printed `5R17W3!` and wrote 0x11 to
the debug exit port. The high bits of the actual fault address were
still present in CR2. Run the [user replay](../cpu-replay/#check-user-mode-returns)
with the unmodified image.

## Restart a repeated copy across a missing page

Repeat the [supervisor comparison](#repair-and-retry-supervisor-page-faults)
with `--repfault` and expect `AB2ABCD0` instead of `0R13W3AX1`.
The guest copies 258 bytes from 0x7100 to 0x200f00 using REP MOVSB.
The first 256 fit in a writable page. The next byte faults. The handler
checks error 2, the saved prefix RIP, CR2 and RDI at 0x201000, RSI at
0x7200 and RCX at 2. A mismatch emits `!` and requests exit 0x11.

The handler prints the final two committed bytes and the remaining
count (`AB2`). It overwrites those source bytes with exclamation marks,
maps the next page, invalidates it and returns. Restarting the whole
copy would corrupt the prefix. The caller prints four destination
bytes straddling the boundary and the low count byte plus ASCII '0'.

Use the same variables and guest. Compare uninterrupted checkpoints
with continuations from each preceding cut. The first three saves
precede COM1 output. The last three follow IRETQ, after zero, one and
two more bytes respectively.

```sh
for t in 14400 14635 14636 14662 14663 14664; do
  "$RUN" --save-at=$t <"$D/guest.rom" >"$D/$t.osfc" 2>"$D/$t.save"
  if test "$t" != 14400; then
    "$RUN" --load --save-at=$((t-prev)) <"$D/$prev.osfc" >"$D/rejoined.osfc"
    cmp "$D/$t.osfc" "$D/rejoined.osfc"
  fi
  "$RUN" --load --steps=1280 <"$D/$t.osfc" >"$D/$t.suffix" 2>"$D/$t.resume"
  if test "$t" -le 14636; then
    cmp "$D/tcg" "$D/$t.suffix"
  else
    printf %s ABCD0 | cmp - "$D/$t.suffix"
  fi
  grep -q 'debug exit 0x10 retired=0x0000000000000054' "$D/$t.resume"
  prev=$t
done
```

With Silicon 9ceb192 and Omega 67a11e155d7, both cold transcripts
matched. QEMU 10.0.13 returned 33 and OsEmu returned 0. At step
14,635 OsEmu stopped at 0xd21c. One step later it entered 0xd100
with the same 44 retired instructions. All five checkpoint pairs
matched byte for byte and all six restores exited at 84 retired
instructions. The ROM SHA-256 was
`16d482f0edea5693d10897fc7e2bb9ab3046350df3932d2470e5fe0054e37bc6`.

## Compare byte arithmetic and flags against TCG

Use the firmware build and variables from
[the supervisor fault check](#repair-and-retry-supervisor-page-faults).
Use fresh output paths and keep the binary COM1 stream off the terminal.

```bash
set -eu
"$D/smoke_rom" --alu8 >"$D/alu.rom"
rc=0
timeout 150 "$QEMU" -machine pc,accel=tcg,smm=off -cpu max -m 256M \
  -nodefaults -monitor none -display none -serial stdio -no-reboot \
  -bios "$D/alu.rom" -device isa-debug-exit,iobase=0xf4,iosize=4 \
  >"$D/tcg" || rc=$?
test "$rc" = 33
test "$(wc -c <"$D/tcg")" -eq 1966080
"$RUN" --steps=10000000 <"$D/alu.rom" >"$D/model" 2>"$D/model.log"
cmp "$D/tcg" "$D/model"
```

After reset and the long-mode transition, the ROM iterates CX from
0 to 65535 for each row. CL supplies AL and CH is the second operand.
The rows in order are ADD, OR, ADC with CF clear and set, SBB with
CF clear and set, AND, SUB, XOR and CMP. All remaining rows start
with CF clear. Each three-byte record contains AL after the operation
and a little-endian flags word. CMP leaves AL intact. PUSHFQ captures
CF, PF, AF, ZF, SF and OF. Exclude undefined AF for logical operations.
For a one-based `cmp` byte position p, record number (p-1)/3 rounded
down gives the row in its high bits and the input CX in its low 16 bits.

QEMU TCG 10.0.13 returned 33 and OsEmu 978c0dd with Silicon
2d485aa exited successfully after 8,519,722 retired instructions.
All 655,360 records matched. The serial SHA-256 was
`55301e966b3417ba742cc0cb11eb053785d47df18e13163f917aefd67c181d3b`.
An extra argument returned 2 without emitting a ROM.

Check the sixth row at CX = 0x7f80. Subtracting 127 and a borrow
from -128 produces zero with OF set. The first three remaining bytes
must be `00 54 08`. Save immediately after STC, SBB and PUSHFQ.
Compare each cold image to a one-step continuation when available,
then compare the complete serial suffix from all three restores.
The loop starts at step 14,375 and executes 13 instructions per pair.

```bash
pair=$((5*65536+0x7f80))
start=$((14375+13*pair))
for cut in 2 3 4; do
  "$RUN" --save-at=$((start+cut)) <"$D/alu.rom" \
    >"$D/$cut.osfc" 2>"$D/$cut.save"
  if test "$cut" -gt 2; then
    "$RUN" --load --save-at=1 --map-osfc="$D/$((cut-1)).osfc" \
      </dev/null >"$D/join.osfc" 2>"$D/join.log"
    cmp "$D/$cut.osfc" "$D/join.osfc"
  fi
  "$RUN" --load --steps=4000000 <"$D/$cut.osfc" \
    >"$D/$cut.suffix" 2>"$D/$cut.resume"
  tail -c +$((3*pair+1)) "$D/tcg" | cmp - "$D/$cut.suffix"
  grep -q 'debug exit 0x10 retired=0x000000000082002a' "$D/$cut.resume"
done
```

Both images and all three suffixes matched.

## Compare byte shifts and rotates against TCG

Repeat the [byte arithmetic comparison](#compare-byte-arithmetic-and-flags-against-tcg)
with `--shift8`, writing the ROM to the same path. Require 344,064
bytes from TCG. Each row runs 8,192 cases. The first two rows
are ROL with CF clear and set. Repeat that pair for ROR, RCL, RCR,
SHL, SHR and SAR in order. Within each row, the input is the case
number shifted right by five. CL holds the low byte of the case
number, so the masked count runs from 0 to 31 for each input.

CMP sets a known initial flags word before CLC or STC. Each record
holds the resulting byte followed by a little-endian flags word.
Check SF, ZF and PF for every case. Include OF only at masked counts
zero and one, AF for rotations and zero-count shifts, and CF except
on SHL and SHR with counts of at least eight.

QEMU TCG 10.0.13 and the reset runner built with the code in
OsEmu 2dd5a3f and Silicon c6cee4f matched on all 114,688 records.
SHA-256 was `1d383139a40442c33d641b78bff4719c6912532c9683996f3075d8265a2dabf3`.
OsEmu retired 2,064,439 instructions. An extra argument returned 2
with no ROM.

For the replay loop above, use `pair=$((5*8192+128*32+1))` and
`start=$((14375+5+18*pair))`. Use cuts 5, 6 and 7, change the
one-step comparison condition to `-gt 5` and require the final
retired count `0x00000000001f8037`. This tests STC, RCL AL,CL and
PUSHFQ. The record begins with `01 45 08`. Both one-step images
and all three restored suffixes matched.
