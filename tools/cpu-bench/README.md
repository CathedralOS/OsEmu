# Protected-mode and long-mode CPU and memory benchmarks

This Linux x86-64 benchmark boots the same synthetic 64 KiB reset ROM
in OsEmu and QEMU TCG. Each process gets 128 MiB RAM and one CPU.
The guest enters protected mode, copies its test to physical 6000h
and runs from RAM. With `--long` it also installs paging and enters
64-bit mode before the start signal. No operating system, disk, BIOS download or KVM is
needed. For a real BIOS and CD workload see [boot-bench](../boot-bench/).

## Run

Use the matching Omega compiler and library. From the OsEmu root on a
quiet machine, create a new benchmark directory with the following
commands. Keep the two executable links for repeated runs.

```sh
omega build --build-dir build/reset apps/reset/build.omg
omega build --compare-tests tools/cpu-bench/build.omg
omega build --build-dir build/cpu-bench tools/cpu-bench/build.omg
ln -s "$(command -v qemu-system-x86_64)" build/cpu-bench/qemu
ln -s ../reset/osemu_reset build/cpu-bench/osemu
git rev-parse HEAD
git -C ../Silicon rev-parse HEAD
build/cpu-bench/qemu --version
timeout -k 3 180 build/cpu-bench/cpu_bench >build/cpu.csv
timeout -k 3 180 build/cpu-bench/cpu_bench --long >build/cpu64.csv
```

Require exit 0 and 24 data rows per invocation. The outer timeout covers the entire
process group, including serial reads from a stalled guest. The tool
rewrites five protected-mode ROMs or six long-mode ROMs (suffix
`64.rom`) in `build/cpu-bench/`. To compare different
OsEmu binaries, point `build/cpu-bench/osemu` at each executable and
keep separate CSV files. Record the executable and ROM digests with
`sha256sum build/cpu-bench/osemu build/cpu-bench/*.rom`.

## What the guest checks

* **CPU** runs a six-instruction loop with dependent 32-bit addition,
  XOR, rotate, accumulation, decrement and conditional branch.
* **Memory** stores a descending sequence of 32-bit indices at
  `0x200000 + index * 4`, then reads the whole array in a second pass
  mixing each word into two registers. At 524,288 iterations this
  touches 2 MiB and executes eight loop instructions per index.
* **CPU64 and memory64** perform the same operations using RAX, RBX and
  RCX, a 64-bit rotate and a REX.W-prefixed DEC. The memory
  case uses `0x200000 + index * 8`, touching 4 MiB by default.
  By default both use four 2 MiB identity mappings covering the first 8 MiB. Page
  table setup is included in startup. The timed loop includes instruction
  fetch and data access under paging.
* Each ROM compares both full accumulator registers with an independent
  Omega calculation. The protected-mode rejection control corrupts EAX.
  The two long-mode controls independently flip bit 63 of expected RAX
  (CPU) and RBX (memory), leaving the low halves intact. Both emulators
  must report `C!` or `M!` for the corresponding corrupted ROM with
  OsEmu status 1 and QEMU status 35. Positive cases must emit
  exactly `C+` or `M+`. OsEmu's serial dialog stops on the plus sign
  with status 0. QEMU also executes the debug port write and exits 33.

For each workload run, discard trial 0 and take the median of trials 1–5.
The runner alternates execution order, starting new processes for each
trial. It reports nanoseconds from launch to receipt of the first COM1
marker in `*_start_ns` and from that marker to the verdict in
`*_loop_ns`. The second interval includes the start signal, final
comparisons and serial transport. QEMU waits for the runner to send G
through the pipe. OsEmu's deterministic dialog injects G when the marker
is transmitted because stdin holds the ROM. Host scheduling can shorten
the observed OsEmu interval or lengthen either measurement. Use the
256-iteration controls to gauge this noise. Avoid interpreting small
differences as instruction-level costs. No startup time is subtracted.

## Initial sample

OsEmu `2f2c0c1`, Silicon `c367b36`, Omega `67a11e155d7`, QEMU 10.0.13
TCG and a four-CPU Linux cloud host produced these median loop times.

| Workload | Iterations | QEMU | OsEmu |
| --- | ---: | ---: | ---: |
| CPU control | 256 | 0.633 ms | 0.187 ms |
| CPU | 524,288 | 1.585 ms | 472.795 ms |
| Memory control | 256 | 0.732 ms | 0.226 ms |
| Memory | 524,288 | 6.288 ms | 647.141 ms |

The full CPU trials ranged from 1.483 to 2.282 ms for QEMU and from
369.834 to 564.793 ms for OsEmu. Memory ranged from 4.600 to 6.818 ms
for QEMU and from 499.437 to 652.414 ms for OsEmu. These are tight
unpaged loops. Measure long-mode execution and system boot separately.

## Timing gates

Use the same quiet host for both binaries. The optional `--compare` mode
alternates a known-good OsEmu build and the candidate. Both receive the
same serial dialog, ROM and step limit. The first timing columns are
labelled `baseline` in this mode. The optional `--target` mode runs the
normal QEMU TCG comparison and checks the longer-term performance goal.

```sh
ln -s /absolute/path/to/previous/osemu_reset build/cpu-bench/baseline
timeout -k 3 180 build/cpu-bench/cpu_bench --compare >build/changes32.csv
timeout -k 3 180 build/cpu-bench/cpu_bench --long --compare >build/changes64.csv
timeout -k 3 180 build/cpu-bench/cpu_bench --long --target >build/target64.csv
```

Each gate compares the two median loop times independently for arithmetic
and memory. Only trials 1–5 of the longer workload count. An invalid guest
verdict or command line exits 1. Exit 2 means the full suite ran but a
timing check failed. A zero median fails either gate.

* `--compare` flags a slowdown above 10% on either workload. This
  tolerance is a screening threshold for noisy hosts. Repeat a failure
  with competing builds stopped before attributing it to a change.
* `--target` requires both medians to be at most twice QEMU's. Passing
  these synthetic loops would still leave system workloads to measure.

Omit both flags for measurement alone. In either mode the outer timeout
is important because a hung guest may never send its serial marker.

## Extended RAM control

Pass `--high` in place of `--long` to run the same 64-bit loops at
0x106000. This keeps the code inside the same identity-mapped 2 MiB
page and leaves the data addresses unchanged. Only the destination of
the boot copy and the far jump differ. Compare the `cpu64-high` and
`memory64-high` rows with the ordinary long-mode results to distinguish
conventional RAM acceleration from general CPU changes. Both modes
rewrite the same 64-bit ROM filenames. Archive the digests before
switching. Both timing gates work with either mapping.

## Longer samples

When a fast TCG loop takes only a millisecond, scheduling jitter can
dominate the ratio. Place `--steady` immediately after `--long` or
`--high` for 8,388,608 iterations instead of 524,288. The controls
still use 256 iterations. Each long memory pass now accesses 64 MiB.
The fixture extends the identity map through page 33 because the
highest index starts at 66 MiB. The OsEmu budget grows to 80 million
attempts for the larger runs. The serial protocol, digest checks,
trial order, warm-up and pass thresholds are unchanged.

```sh
timeout -k 3 180 build/cpu-bench/cpu_bench --long --steady --compare >build/steady-ab.csv
timeout -k 3 180 build/cpu-bench/cpu_bench --long --steady --target >build/steady-tcg.csv
```

These runs overwrite the corresponding 64-bit ROMs. Regenerate the
standard images before comparing historical checkpoint hashes.
Compare like sizes only. The larger footprint can change cache
behavior independently of timing noise.

## Unaligned copy chain

Use `--copy` in place of `--long` for the same arithmetic control
and a different memory workload. This mode overwrites the long-mode
ROMs in the benchmark directory. Regenerate them with `--long` for
the original integer tests. Example commands are

```sh
timeout -k 3 300 build/cpu-bench/cpu_bench --copy --steady --compare >build/copy-ab.csv
timeout -k 3 300 build/cpu-bench/cpu_bench --copy --steady --target >build/copy-tcg.csv
```

The `copy64` rows count qwords. Each pair is one MOVUPS load and
one MOVUPS store. The guest seeds two different 64-bit words at
2 MiB + 1, copies them forward by 16 bytes and uses that destination
as the next source. Every 256th vector crosses a page boundary.
Read both halves from a fixed final address and compare them to the
original constants. A negative control flips one high bit of the second
expected word. Both runners must report the bad result before timing.

The default measured chain copies 4 MiB. The steady chain copies
64 MiB. This measures dependent transfers, loop overhead, page walks
and split accesses together. It does not measure independent streams
or the guest's general-purpose memcpy implementation.

## Forward string copy

Replace `--copy` above with `--movs` to run the arithmetic control
and one long-mode `CLD; REP MOVSB`. The `movs64` iteration column
counts qwords for consistency with `copy64`. RCX counts bytes. The
short control copies 2 KiB, the normal workload 4 MiB and the steady
workload 64 MiB.

The source starts at 2 MiB + 1 and the destination starts 4,096
bytes higher. Each successive page depends on the preceding stores.
The guest plants two distinct qwords in the first page and checks
the last 16 output bytes at a fixed address. A whole-range memmove
would lose the markers on the long transfers. The negative control
changes one expected word. The same COM1 and debug exit checks apply.

Both long transfers remain in progress through the final
[cpu-replay](../cpu-replay/) checkpoint. Generate the protected-mode
ROMs first, then run `cpu_bench --movs` to replace `mem64.rom`.
Compare against a reset build limited to one instruction per PC
slice. Regenerate the standard ROMs before running other suites.

## Separate store and load timings

Run `--phases` in place of `--long` to time the two passes of
`memory64` in one boot. This mode skips the arithmetic workload and
writes separate `phases-reject64.rom`, `phases-short64.rom` and
`phases64.rom` files. The steady run uses `phases-steady64.rom`
for its full trial and leaves the standard image available for
[checkpoint replay](../cpu-replay/).

```sh
timeout -k 3 180 build/cpu-bench/cpu_bench --phases >build/phases.csv
timeout -k 3 300 build/cpu-bench/cpu_bench --phases --steady --target >build/phases-tcg.csv
timeout -k 3 300 build/cpu-bench/cpu_bench --phases --steady --compare >build/phases-ab.csv
```

The guest emits S on COM1 between the original loops and clears
EAX again. It checks both full accumulators after reading the stored
sequence. Both runners must produce exactly `MS+` or, for the
corrupt RBX control, `MS!` with the same exit codes as `memory64`.
Each trial yields two rows with the same startup measurement.

* `store64` covers M to S. It includes the start signal, descending
  qword stores, decrement and branch. The first writes can incur host
  allocation and page faults.
* `load-mix64` covers S to the verdict. It includes the count
  reload, memory ADD, rotate, register ADD, decrement and branch
  plus the final checks. It reads the same pages in descending order.

Expect 24 data rows. Discard trial 0 and evaluate the two full-size
medians separately. Both gates apply independently to each pass.
No second handshake stalls the guest at S. Delayed host receipt can
move elapsed time from the second pass to the first, especially if the
two serial bytes are already queued when the host runs. Use the short
rows to check for this effect and prefer steady trials for comparisons.

### Nonidentity code mapping

Use `--alias` in place of `--long`, including with `--steady --target`.
The ROM still copies the payload to physical 0x6000 and keeps data
identity mapped. A second 2 MiB PDE maps linear 0x10000000 to zero.
The long-mode jump targets 0x10006000, outside the 128 MiB RAM bank.
This exercises instruction fetch separately from data translation.
Run cpu-replay before changing modes because the ROM filenames are
shared with the identity cases.

On shared Linux x86-64 CPU 4 with release Omega 67a11e155d7,
OsEmu f9b5ed9 / Silicon 73b61a0 and QEMU TCG 10.0.13 passed the
positive and corrupt-result controls. The standard run also passed
all 20 long-mode snapshot comparisons against 0361c2c / 99679b3.
Five steady trials after warm-up at 8,388,608 iterations gave these
medians. Both miss the 2x gate.

| Workload | OsEmu ms | TCG ms | Ratio |
| --- | ---: | ---: | ---: |
| cpu64-alias | 233.380 | 14.708 | 15.87 |
| memory64-alias | 661.335 | 114.329 | 5.78 |

### Dependent address calculations

Use `--lea` in place of `--long`. This replaces the CPU loop with
two address calculations, ROL, DEC and JNZ. The memory ROM remains
the ordinary long-mode workload. The first LEA has an eight-byte
encoding and a scaled index, like the [Debian installer example](../dynamic-block/#address-arithmetic-sampled-in-debian).
The second uses a signed byte displacement. Both destinations are
also inputs. Start RAX and RBX at zero with RCX holding the trip count.

```asm
loop:
    lea rax, [rax + rcx*8 + 0x3000]
    lea rbx, [rax + rbx*2 - 128]
    rol rax, 7
    dec rcx
    jnz loop
```

The addresses are arithmetic results. The loop never dereferences
them. The ROM checks both full registers against an Omega reference.
Run `--lea --steady --target` for the reset runner. Use the paired
instructions below with `--lea --steady --native` for dynamic compilation.
Keep the startup columns since only the latter includes a fresh build.
The CPU rows are labelled `lea64` and `native64-lea` respectively.

### Read after write

Run `--load` in place of `--long`. Each trip stores the descending
counter at 2 MiB + 8 and reloads it with a base plus displacement MOV.
The loaded value feeds ADD, ROL and a second ADD before DEC and JNZ.
The reference computes both accumulators directly from the counter.
This catches an omitted, truncated or cached read when it changes
the final digest. The negative control flips bit 63 in the expected
first accumulator. The separate streaming memory ROM is unchanged.

Use `--load --steady --target` for the reset runner or
`--load --steady --native` for the dynamic host. The corresponding
CPU labels are `load64` and `native64-load`. This measures a dependency
on one repeatedly overwritten location. It does not measure bandwidth.
The suite rewrites the same ROM paths as `--long`.

### Fixed-address read loop

Use `--invariant` in place of `--load` to store the initial count
once. The JNZ displacement changes from −23 to −19 so the first
instruction on subsequent trips is MOV RDI,[RSI+8]. No instruction
writes RSI. Every iteration adds the same operand to RAX, rotates
the sum and adds the result to RBX. Both 64-bit digest checks use
an independent recurrence. The negative control corrupts the high
half of the expected RAX value.

Use `--invariant --steady --target` for the reset runner and
`--invariant --steady --native` for the paired translated runner.
The CPU labels are `invariant64` and `native64-invariant`. The memory
control and ROM paths match `--load`. Run both load suites to test
the distinction between an invariant operand and a changing value
at a fixed address.

### Running timers

Use `--timers --steady --target` to run the long-mode arithmetic and
memory workloads with a running HPET counter and a masked LAPIC
countdown. The ROM maps both controllers through two extra 2 MiB
pages, starts them before the COM1 handshake and jumps to the same
code at 0x6000. The counter values do not enter the digest. The two
rows are `cpu64-timers` and `memory64-timers`. The ROM paths are shared
with `--long`.

For the arithmetic loop use `--timers --steady --native` in the paired
procedure below. The row is `native64-timers`. Verify elapsed device
time separately by repeating the [paged firmware checkpoint
comparison](../dynamic-block/#paged-firmware-mode) with this CPU ROM.
The OSFC must include the 64-byte HPET record and a nonzero LAPIC
current count below its initial count of 0x10000000. Compare the
entire record against single stepping at the same attempt.

### Paired translated arithmetic

`--long --steady --native` measures the [dynamic host](../dynamic-block/)
against TCG. Substitute `--high` or `--alias` for the other code
placements. See also the load, invariant and timer suites above. Follow the host's trust
requirements and use a fresh private directory per suite. Keep the
directory depth shown so the compiler can find Silicon.

```sh
set -eu
umask 077
omega build --compare-tests --build-dir build/pair-host tools/dynamic-block/build.omg
omega build --compare-tests --build-dir build/pair-tool tools/cpu-bench/build.omg
root="$PWD"
D=$(mktemp -d "$root/.pair.XXXXXX")
mkdir -p "$D/build/cpu-bench"
ln -s "$(command -v qemu-system-x86_64)" "$D/build/cpu-bench/qemu"
for t in r 0 1 2 3 4 5 A B C D E F; do
    f="$D/trial$t"
    mkdir "$f"
    ln -s "$(command -v omega)" "$f/omega"
    ln -s "$root/build/pair-host/x86_dynamic" "$f/x86_dynamic"
    cp -R tools/dynamic-block/kernel "$f/"
done
cd "$D"
timeout -k 5 600 "$root/build/pair-tool/cpu_bench" --long --steady --native >pairs.csv
```

Each child receives the same 64 KiB ROM as TCG. OsEmu discovers a
recurring block during a profiling boot with one scheduled input,
compiles it, discards guest state and starts a second 128 MiB machine.
The host checks the generated module against the interpreter before
that boot. Startup includes both boots through the second machine's
first serial byte, compilation, loading and checks. Both timed intervals
begin on receipt of C and include sending G, all loop iterations,
the guest's result checks and receipt of the verdict. Both require
EOF and matching debug exit (33 or 35). The host also requires native
execution. No previously generated library is reused.

Trial r must reject a corrupt result. Trials 0–5 run the short control
and A–F the full loop. Expect 12 data rows. Discard trial zero in
each group. Exit 2 reports a full-loop median above twice TCG's, exit
1 an invalid run. Review startup separately before drawing conclusions
about short or cold workloads.

## Read-modify-write throughput

Run `--update` with the same options as `--phases`. Each cold
guest starts with zeroed RAM. The first pass subtracts RCX from
each qword at 2 MiB + 8 × RCX. The second subtracts that negative
qword from RAX before the rotate and accumulation. This produces
the same two reference digests as the positive store and add pair.
The rejection ROM still corrupts the second digest. The two CSV
rows are `update64` and `subtract-mix64`, with the same M, S and
final serial boundaries as the original phase workload.

```sh
timeout -k 3 300 build/cpu-bench/cpu_bench --update >build/update.csv
timeout -k 3 300 build/cpu-bench/cpu_bench --update --steady --compare >build/update-ab.csv
timeout -k 3 300 build/cpu-bench/cpu_bench --update --steady --target >build/update-tcg.csv
```

The standard run generates `update64.rom` for
[checkpoint comparison](../cpu-replay/). Steady uses
`update-steady64.rom` and preserves the standard image.

## Measuring module reuse

Keep the [paired trial directories](#paired-translated-arithmetic)
private and unchanged. Immediately after a successful fresh run, repeat
it from the same directory using the same suite with `--prebuilt` in
place of `--native`, for example

```sh
timeout -k 5 600 "$root/build/pair-tool/cpu_bench" --long --steady --prebuilt >warm.csv
```

The `prebuilt64` rows include both boots, source and library checks,
and interpreter validation in startup. Each trial starts a new process.
Report fresh and reused totals separately. Follow the
[trust and invalidation requirements](../dynamic-block/#reusing-a-trusted-firmware-module).

For `--prebuilt`, exit 2 also covers the startup plus loop median
exceeding twice TCG. The tool sums both intervals for each trial
before taking the median, omitting warm-ups and transport controls.
The loop and total must both pass. The fresh `--native` timing
gate remains loop-only so cold compilation cost stays visible in
the CSV without changing the existing gate.

## Signed register products

Use `--imul` in place of `--long`, including for the
[paired translated benchmark](#paired-translated-arithmetic).
The CPU loop adds the decreasing counter to RAX, multiplies RAX by
−127, multiplies that value by −2,147,483,645 into RBX and multiplies
RAX by RBX. DEC and JNZ complete each trip. The two constants exercise
signed byte and dword immediates. The third product reads two registers.
The guest checks both 64-bit results against an independent wrapping
Omega calculation. The corrupt ROM flips bit 63 of the expected RAX.
The normal memory workload remains the second control outside native mode.

Within the private trial directory, after preparing the executables
and templates, run the following commands. Keep the reset executable
at `build/cpu-bench/osemu`. Record each exit code, including a
completed timing failure (2). Check all rows before taking medians.

```sh
taskset -c 4 "$root/build/pair-tool/cpu_bench" --imul --steady --target >default.csv
taskset -c 4 "$root/build/pair-tool/cpu_bench" --imul --steady --native >native.csv
taskset -c 4 "$root/build/pair-tool/cpu_bench" --imul --steady --prebuilt >prebuilt.csv
```

The measurements in the [roadmap](../../docs/roadmap.md#signed-register-multiplication)
use the same 8,388,608-trip CPU ROM in all three cases.

### Direct native translation

Use the [direct emitter](../dynamic-block/#direct-native-register-translation)
with the same two-boot protocol, negative control, short trials and
steady trials as the paired translator. Each process discovers the
block, emits and verifies it afresh. Startup includes that work.
Both loop and startup-plus-loop medians must be within twice TCG.
Exit 2 reports a missed timing gate. Exit 1 indicates invalid input
or an invalid trial.

```sh
set -eu
umask 077
omega build --compare-tests --build-dir build/pair-host tools/dynamic-block/build.omg
omega build --compare-tests --build-dir build/pair-tool tools/cpu-bench/build.omg
root="$PWD"
D=$(mktemp -d "$root/build/jit.XXXXXX")
mkdir -p "$D/build/cpu-bench"
ln -s "$(command -v qemu-system-x86_64)" "$D/build/cpu-bench/qemu"
for t in r 0 1 2 3 4 5 A B C D E F; do
    mkdir "$D/trial$t"
    ln -s "$root/build/pair-host/x86_dynamic" "$D/trial$t/x86_dynamic"
done
cd "$D"
for name in long high alias timers imul; do
    "$root/build/pair-tool/cpu_bench" "--$name" --steady --jit >"$name.csv"
    cp build/cpu-bench/cpu64.rom "$name.rom"
done
```

The first four suites exercise the same integer workload at different
addresses or timer settings. IMUL uses the signed product workload.
Save each ROM before the next run
overwrites it. These results cover the CPU loop only. The direct
translator currently declines guest RAM operations.

## Alternating read loop firmware

`cpu_bench --read-rom` writes a 65,536-byte reset ROM to stdout.
It reuses the protected and long-mode bootstrap, then alternates
between two read loops in RAM. Both walk 64 KiB of bytes and use a
dependent table lookup. Their shifts differ. The guest repeats
indefinitely. Use a fixed step budget and compare full checkpoints
as in the [native read test](../dynamic-block/#alternate-two-read-loops).
The command accepts no other switches.

## Single read loop firmware

`cpu_bench --read-one` writes a 65,536-byte reset ROM with the same
bootstrap. It seeds the first and last dwords of a 64 KiB range
starting at 2 MiB with `0x89672345`. Each traversal compares ESI
with an immediate limit, advances ESI by four and adds the dword
at the old address to EAX. It resets ESI at the end and keeps EAX.
Use the same fixed budget and checkpoint comparison as above.

## Streaming read reduction against QEMU

`--stream --steady` compares 8,388,608 descending qword reads.
The guest seeds the first and last qwords of a 64 MiB zeroed
region with `0x8fb14ae291c53765`. Each iteration adds RAX to RBX,
decrements ECX and adds the next word to RAX. The final RAX must
equal twice the seed, and RBX must equal (count − 1) times the seed
modulo 2⁶⁴. The 256-iteration control uses 2 KiB. The negative
control flips bit 63 of expected RAX. Both controls must pass.

Use the [ordinary setup](#run) above, plus the
Linux x86-64 dynamic host with Silicon fbc21a0 or later. From the
repository root, run in an empty private working directory.

```sh
root=$PWD
omega build --build-dir build/read-host tools/dynamic-block/build.omg
D=$(mktemp -d build/stream-test.XXXXXX)
cd "$D"
mkdir -p build/cpu-bench
ln -s "$root/build/cpu-bench/qemu" build/cpu-bench/qemu
ln -s "$root/build/cpu-bench/osemu" build/cpu-bench/osemu
for t in r 0 1 2 3 4 5 A B C D E F; do
    mkdir "trial$t"
    ln -s "$root/build/read-host/x86_dynamic" "trial$t/x86_dynamic"
done
B="$root/build/cpu-bench/cpu_bench"
timeout -k 3 180 "$B" --stream --steady --target >reset.csv
timeout -k 3 180 "$B" --stream --steady --jit >jit.csv
```

The reset command includes the usual memory64 control. Expect
24 data rows. Status 2 with a CPU timing failure means the
`stream64` median missed the gate. Run the second command even if
the first misses. In JIT mode expect 12 data rows for
`jit64-stream`. The gate requires both loop time and launch through
verdict to be within 2× TCG. Each trial uses one cold boot per
emulator. The [native host](../dynamic-block/#cold-serial-read-benchmark)
learns the loop during timed execution. No profile run or generated
module is needed. See the [results](../../docs/roadmap.md#streaming-reads-from-reset).
