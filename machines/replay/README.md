# Deterministic RAM guest replay

`osemu_replay` runs a [PC](../pc/) against caller-owned RAM and a bounded
byte slice. It takes no host clock, files, console or network authority.
Start each run with an equivalent board and a fresh copy of the same guest
image. The trace records external inputs and selected observations. It
doesn't include a snapshot of memory, disks, firmware, or the device state.

## Using the package

Import `{osemu_replay}/wire.omg` and `{osemu_replay}/replay.omg`. Construct
an input schedule with `wire.receive(step, byte)`, `wire.key(step, code,
extended, pressed)`, `wire.mouse(step, dx, dy, buttons)` and
`wire.wheel(step, dz, buttons)`. Use the
[PS/2 controller](../../devices/ps2/) scan-set-2 key codes and device counts.
Inputs with the same step are injected in slice order.

The following calls capture one byte for the UART echo example in
[tests.omg](tests.omg). The guest loads DX on step 0, reads COM1 on step
1, transmits on step 2 and halts on step 3.

```omega
let inputs: [|wire|::Event; 1] = [|wire|::receive(1u64, 65u8)];
mutable trace: [u8; 120];
let saved: |replay|::Result = |replay|::record(
    @mutable board, @mutable ram, @inputs[..], 4u64, 0u64, @mutable trace[..]
);
```

On `Status::Ok`, use exactly the first `saved.size` bytes. The echo example
uses all 120 bytes. For an oversized allocation, pass a slice ending at
the returned size. Use an independent initial board and RAM for playback.

```omega
let played: |replay|::Result = |replay|::replay(
    @mutable fresh, @mutable initial_ram, @trace[..], 4u64
);
```

The capture arguments after the inputs are a step limit, checkpoint interval
and destination. The replay limit is a safety ceiling. Playback uses the
recorded stop even if its caller would allow more steps. A zero step limit
can record or play a budget stop without attempting an instruction.

One virtual step applies due inputs, advances `pc.active_step` and calls
`pc.step` once. Time starts at zero. An interrupt or REP iteration counts as
an attempt even when the retired instruction count is unchanged. The first
halt, reset, soft-off or unhandled exit ends the run. This adapter leaves halted timer
wakeups and other machine-specific scheduling to the caller. A custom
driver can reuse `events.inject`, `events.observe`, `wire.put` and
`wire.seal`. Use `wire.inspect` before consuming a trace with `wire.get`.

## Results and limits

- `Ok` includes the terminal event in `actual`, its zero-based index and
  step, and the valid trace size.
- `InvalidTrace` includes `wire_status` and the offending record index
  where applicable. Playback checks the entire stream before changing the
  machine. Length, version, checksum, field ranges, timestamp order, step
  ceiling and exactly one final stop are enforced.
- `InvalidSchedule` reports the input index before recording starts.
  Inputs must be ordered and strictly earlier than the step limit.
  `UnusedInput` reports the first pending input if the guest stops early.
- `Capacity` means the buffer or the record count limit was exhausted.
  Allocate 24 bytes plus 32 for each input, UART/debug byte, periodic
  checkpoint and final stop. The ceiling is 1,048,576 records.
- `InputRefused` identifies the trace index and step of a device refusal,
  such as a disabled keyboard or full UART. There is no delayed retry.
- `Diverged` gives the first differing step, trace index, next expected
  record and actual observation. Kind zero means a silent step.

Recording errors return size zero. During execution, refusal, divergence
and running out of space can leave the machine advanced. Restore the
initial state before retrying. Checkpoints sample general registers, RIP,
RFLAGS, CR2 and the retired count. A difference confined to memory or
other device state can remain invisible. The checksum detects accidental
trace damage and supplies no authentication.

## OSRP version 1

All integers are little-endian. The 24-byte header contains ASCII
`OSRP` at byte 0, version 1 as u16 at 4, record size 32 as u16 at 6,
record count as u32 at 8, CRC-32/ISO-HDLC as u32 at 12 and checkpoint
interval as u64 at 16. The checksum covers the entire stream with bytes
12 through 15 treated as zero. Trailing bytes are rejected.

Each record stores step (u64 at 0), kind (u8 at 8), tag (u8 at 9), two
zero bytes, detail (u32 at 12), RIP (u64 at 16) and argument (u64 at 24).
Unused fields are zero. Inputs precede at most one observation at the
same step. For a nonzero interval N, every Nth step emits a checkpoint
unless that step already emitted output or stopped.

| Kind | Tag | Detail | Argument |
| --- | --- | --- | --- |
| 1 Receive | COM1 byte | 0 | 0 |
| 2 Key | Scan code | Bit 0 make, bit 1 extended | 0 |
| 3 Mouse | Five button bits | X + 2³¹ | Y + 2³¹ |
| 4 Send | COM1 byte | Register fingerprint | Retired |
| 5 Debug | Debug byte | Register fingerprint | Retired |
| 6 Check | 0 | Register fingerprint | Retired |
| 7 Stop | Exit code | Exit detail | Exit argument |
| 8 Wheel | Five button bits | Z + 2³¹, Z in -7..7 | 0 |

RIP is zero for inputs and sampled after execution for observations. The
fingerprint starts at 2166136261 and processes RFLAGS, CR2 and registers
0 through 15 in order. For each low then high 32-bit word, XOR it into
the state and multiply by 16777619 modulo 2³².

| Stop code | Detail | Argument |
| --- | --- | --- |
| 0 Budget, 1 Halted, 2 Reset | 0 | 0 |
| 3 Unhandled IN, 4 Unhandled OUT | 0 for IN, value for OUT | Port plus width in bytes shifted left 16 |
| 5 Interrupt, 6 Unsupported | 0 | Vector or opcode |
| 7 General protection, 8 Divide error | 0 | 0 |
| 9 Page fault | Error | Address |
| 10 Bus fault | 0 | Address |
| 11 Gate fault | Error | Vector |
| 12 ACPI power off | 0 | 0 |

Budget records use the number of attempts as the timestamp, immediately
before the next unexecuted instruction. Every other stop uses the step
that produced it.

## Checkpoint input journals

[inputs.omg](inputs.omg) records a session relative to an existing
[OSFC checkpoint](../cold_checkpoint/). Only accepted inputs go in the
journal. The starting OSFC checksum identifies the initial machine.
The optional final OSFC checksum covers RAM, disks, CPU and devices.
Keep journals private. They can include typed passwords.
Use [osfc](../../tools/osfc/#inspect-edit-or-create-a-pc-input-journal)
to convert between OSIN and an editable text schedule.

OSIN v1 uses the same 24-byte header and 32-byte records as OSRP, with
magic `OSIN`, an input count excluding the terminal record, and the
starting OSFC checksum in place of the interval. Input steps count
attempts since restore. Equal timestamps preserve delivery order. Mouse
buttons 3 and 4 require Explorer mode. The terminal record has kind 6
and the total steps. Its tag and RIP are zero. Detail bit 0 enables a
final checksum in the argument and bit 1 enables guest reboots.
Bit 2 selects the external primary form of the final OSFC and requires
bit 0. The checksum then covers the binding to the updated disk,
including the checksum of its pages. All other bits and unused
fields are zero. A release on close can share the
terminal timestamp. The journal fits at most 1,048,575 inputs.

OSIN alone accepts kind 9 for an absolute USB tablet sample. The
tag holds the left, right and middle button bits. The low and high
16-bit halves of the low argument word hold X and Y from 0 to 32767.
The upper 32 bits and RIP are zero. Detail holds the signed wheel
delta from −127 to 127 biased by 2³¹. Use `deliver_cold` with the
machine's UHCI controller. An absent controller refuses the event.
Cold schedules accept `STEP:point:X:Y:BUTTONS[:WHEEL]`.

OSIN kind 10 carries a USB keyboard usage in the tag and a press (1)
or release (0) in detail. The argument and RIP are zero. Supported
usages are 4 through 101 and modifiers 224 through 231. Use
`STEP:hid:USAGE:DOWN` for a USB edge. Existing `key` inputs always
target PS/2, including on a PC with both keyboards.

OSIN kind 11 is a momentary [ACPI power-button press](../../devices/PCI.md#press-the-power-button).
Only the step and kind are nonzero fields when the press is after
step zero. Use `STEP:power` in a cold PC schedule. This sets the
power-button status bit even when the guest has disabled its interrupt.
OSRP rejects kinds 9 through 11. Its power-off stop tag records the
guest's own shutdown.

Call `inspect` with the initial checksum and an independent step ceiling
before playback. On each boundary, `deliver` applies due inputs and
`budget` bounds the next execution slice. A refusal leaves the cursor
at that event. Verify the final machine separately. CRC and checkpoint
checksums only detect accidental changes. Use trusted files.

## Verification

Run `omega build --compare-tests machines/replay/build.omg` from OsEmu.
The tests record and replay the Cathedral ring-3 RAM guest, verify its
serial bytes and exit port, then change a syscall argument to provoke an
earlier failure. Other tests cover same-step PS/2 ordering, UART echo,
missing and extra output, register divergence, byte-identical captures,
budget limits, malformed traces and device refusals.
