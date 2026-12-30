# Runtime x86-64 translation and dispatch

This Linux x86-64 experiment accepts one register block or a short
direct-entry PC program as a hex string. An optional
[firmware mode](#paged-firmware-mode) accepts a raw reset ROM from stdin.
It uses Silicon's x86 translator to produce typed Omega source, launches
the Omega compiler, loads the resulting shared library into the same
process and compares its results with the Silicon interpreter. The
[earlier dispatch fixture](../native-block/) uses a fixed arithmetic
function. This tool builds the requested block at runtime.

## Trust and scope

Use a private, trusted checkout and trusted compiler, bundled library,
working directory, template files and process environment. The host
executes a compiler and loads native code. A library may execute
initializers before any symbol or guard check. Never run the host from
an untrusted directory or allow another process to modify the files.
The working directory is part of the trust boundary.

Only the guest instruction bytes vary. The compiler path, arguments,
template names, output paths, library path and symbol names are fixed.
Silicon admits up to 16 complete long-mode operations per block
and emits source from fixed templates and decimal integer literals.
Firmware mode can start a block with one guarded MOV from RAM or
a MOV store immediately followed by a matching MOV reload.
All other operands in the block must be registers or immediates.
In the default mode unsupported operations fail before staging. The host
creates a new `job` directory and declines to reuse one, including after a failed
build. A compiler failure prevents loading.

## Run

Start at the OsEmu root with Silicon alongside it, glibc 2.34 or later,
the matching source-tree Omega executable on PATH and its bundled
library next to that compiler checkout. Use a new directory two levels
below the checkout so the generated project's dependencies resolve.

```sh
set -e
umask 077
mkdir -p build
D=$(mktemp -d build/dynamic.XXXXXX)
cp -R tools/dynamic-block/kernel "$D/"
ln -s "$(command -v omega)" "$D/omega"
omega build --compare-tests --build-dir "$D/host" tools/dynamic-block/build.omg
cd "$D"
timeout -k 5 300 ./host/x86_dynamic 4801c84831d848c1c0074801c348ffc9
```

This example executes ADD RAX,RCX, XOR RAX,RBX, ROL RAX,7, ADD RBX,RAX
and DEC RCX. Inspect `job/generated.omg` for the emitted code. Each
additional run needs a fresh private directory with the same layout.

## Checks

The host looks up `translated_v2` through a typed call table while the
image remains live. In order, the ABI parameters are a request word
containing the code length, instruction budget and row index, a mutable 2,048-byte
CPU checkpoint and a 64-byte code buffer. Keep the scalar first. With
Omega `67a11e155d7` a scalar declared after both borrows occupied a
different register on export and import, which failed the refusal checks.
The library restores the CPU, dispatches
only if the live bytes and execution context still match and serializes
the updated state. The verifier compares every checkpoint byte against a
byte-fetching interpreter over 256 deterministic seeds per row. Checks include
RFLAGS, upper register halves, RIP and wrapping retirement counters.

| Exit | Meaning |
| --- | --- |
| 0 | All comparisons passed and image unloaded |
| 1 | Invalid or missing hex argument |
| 2 | Instruction admission or emission failed |
| 3 | Staging failed, including a pre-existing job |
| 4 | Compiler launch or compilation failed |
| 5 | Library load failed |
| 6 | Missing checkpoint v2 or loop v3 entry, or unexpected v1 symbol |
| 7 | Invalid row, code, budget, length or checkpoint accepted, or unexpected state change |
| 8 | Interpreter comparison failed |
| 9 | Unload failed |
| 10 | No eligible recurring PC block found |
| 11 | Native dispatch, reference execution or state comparison failed |
| 12 | Unexpected PC exit, missing native execution or mismatched final state |
| 13 | PC execution budget exhausted |
| 14 | Timed PC execution or pairwise final state check failed |
| 15 | Firmware stopped early or made no native progress |
| 16 | Host memory allocation failed |

Default block mode excludes paging, memory operations, interrupts and PC board
integration. Serialization on every call deliberately exercises the
checkpoint boundary. It is unsuitable for measuring steady-state
emulator performance.

## Initial verification

With Silicon `70d326c` and Omega `67a11e155d7`, both parser tests passed
on Psi and native execution. Four independent compiler and loader runs
matched all 1,024 CPU checkpoints. The other three guest inputs were
`13cc1bd80bec23e385d32bd339cf`, `4d03c74531c949f7d249f7db41ffc44d85ee`
and `c1c020c1d10348c1da0148c1cb3c41c1e507c1ee0249c1ff3f`. These cover
carry inputs, extended registers and masked shift counts. The generated
library has no standalone tests. The host exercises its exported entry.

## Negative controls

After a successful run, the following checks exercise malformed hex,
an unsupported memory operand, a stale job and a missing compiler.
The last case uses a new sibling directory with no compiler link.

```sh
rc=0; ./host/x86_dynamic 0g || rc=$?; test "$rc" = 1
rc=0; ./host/x86_dynamic 480108 || rc=$?; test "$rc" = 2
rc=0; ./host/x86_dynamic 4801c8 || rc=$?; test "$rc" = 3
E=$(mktemp -d ../negative.XXXXXX)
cp -R host kernel "$E/"
cd "$E"
rc=0; ./host/x86_dynamic 4801c8 || rc=$?; test "$rc" = 4
```

## Live block selection on a direct-entry PC

Pass `--pc` before the hexadecimal program. The one-page RAM machine
starts at RIP 0 in flat long mode. The first pass observes instruction
boundaries via the PC interpreter. At a repeated RIP the profiler asks
Silicon for a register-only prefix of two or more operations from the
current RAM bytes. It records up to eight eligible starting addresses in
one Silicon catalog and compiles all of them together. A start inside an
existing body stays interpreted. Each row becomes eligible only after
its own promotion step. The caller never specifies an entry point.

From a fresh build directory with the layout described above, run this
instead of the standalone block example.

```sh
timeout -k 5 300 ./host/x86_dynamic --pc b9640000004801c848ffc975f8f4
```

The program sets ECX to 100, adds RCX into RAX, decrements RCX,
branches back until zero and halts. The initializer and HLT
remain interpreted. Inspect the reported entry RIP, promotion step,
number of native calls and total step count. A passing run requires
native execution and matching HLT exits.

Replay starts two fresh direct-entry PCs. One always single-steps.
The other first single-steps through discovery and invokes the loaded
blocks on subsequent matching visits. It checks live code bytes, pending
PIC requests, CPU mode and debug conditions before each call. A block
must fit the remaining budget and stop before the next PIT phase wrap.
Other steps use the ordinary PC machine, including timer arbitration,
memory operations and unfused branches. Exact OSCP checkpoints of CPU, device
state, PC clock phase and guest RAM must agree after every native
interval and at HLT. After the first native call to each distinct row,
the accelerated PC is cleared and restored solely from its OSCP. A
second comparison checks that restore before execution continues.

This validation mode accepts at most 64 initial bytes, executes at most
4,096 steps and selects up to eight blocks. It stops on unsupported events and
does not integrate native translation into the reset or desktop runner.
The extra reference PC, compiler and checkpoint comparisons are part of
the proof. Total runtime includes compilation and verification.

### Earlier single-body verification results (OsEmu c910970)

Omega `67a11e155d7` and Silicon `a7b4e99` passed four host tests in Psi
and native execution. The standalone chain example also passed after the
addition of PC mode. The following PC inputs passed full checkpoint
comparisons in independent working directories. Each selected RIP 5.

| Guest hex | Promotion step | Native calls | Total steps |
| --- | ---: | ---: | ---: |
| `b9640000004801c848ffc975f8f4` | 4 | 97 | 302 |
| `b90f00000001c831c3ffc975f8f4` | 5 | 14 | 62 |
| `b9030000004801c848ffc983f9017507c605efffffff3185c975eaf4` | 7 | 1 | 21 |

The first loop spans several timer boundaries. The second uses 32-bit
arithmetic. The third overwrites the ADD opcode in RAM with XOR before
the last iteration. That iteration falls back to the interpreter.

The following controls also ran. Immediate halt (`f4`), a single pass
(`4801c848ffc9f4`) and an unsupported NOP loop (`90ebfd`) exited 10
before compiling. A loop ending with UD2
(`b9030000004801c848ffc975f80f0b`) exited 12. An unbounded register
loop (`4801c848ffc9ebf8`) exited 13.

## Native loop dispatch

The current PC path also resolves `translated_run_v5`. It passes a
packed request, 16 GPRs and a two-word array containing RFLAGS and
the current RAM operand (zero for a register block). A store loop
returns the final value in the second word. Older libraries lack
this output and cannot be used with this host.
For loop dispatch, bits 24 and above select the catalog row, bits
8 through 23 hold the instruction grant and the low byte holds the
branch opcode. Checkpoint dispatch retains its v2 layout with the row
at bit 16, an eight-bit grant at bit 8 and length in the low byte. A
scalar mutable borrow on Omega `67a11e155d7` crashed the live test
because the export expected a descriptor. Keep both buffers as fixed
arrays across this ABI. The PC keeps all other CPU and board
state. The host first guards the entire register body as above, then
reads up to two fresh bytes after the body from the same page. Silicon
can fuse any short conditional branch targeting the start of that exact
body. Each native call executes complete trips, counting the branch on
each trip, until the condition fails or the remaining grant is too
small. If only the body fits, or the branch fails admission, a
register or read-only block executes once and leaves the branch to
the PC. Store loops require the live branch. If the body itself
cannot run, the PC advances one step and checks again. Direct-entry
runs leave PIT wrap steps to the PC. The host charges the actual retired count
and computes the next RIP from the live branch and resulting flags.

### Measuring warmed execution

Use `--time` in place of `--pc`. Run each command in a separate fresh
directory as above. A host executable from the first directory can be
reused with a relative path.

```sh
timeout -k 5 300 ./host/x86_dynamic --time b9e80300004801c848ffc975f8f4
timeout -k 5 300 ./host/x86_dynamic --time b9e803000001c831c3ffc975f8f4
```

After the full intermediate checkpoint proof, the tool warms up one
pair and sums 64 measured pairs, alternating execution order. Each
pair uses two fresh direct-entry PCs. The ordinary path gives the PC
its entire remaining budget. The translated path includes checking the
promotion step, instruction bytes, execution context and event budget,
as well as all interpreted steps. Each pair must reach HLT on the
expected step and have identical final OSCP bytes. The monotonic
timers exclude discovery, compilation, loading, PC initialization and
state comparisons. This measures a warmed register loop on a direct-entry
PC. It does not estimate boot time, compilation break-even or QEMU parity.

### Earlier single-block dispatch and timing results

With Silicon `e73bca5` and Omega `67a11e155d7`, five host tests passed
on Psi and native execution. The standalone chain, all three live cases
and all five live negative controls from the earlier verification also
passed. The first two live cases now use 7 calls for 97 native bodies
and 1 call for 14 bodies. The self-modifying guest still executes one
native body before falling back.

Two additional `--time` programs passed all intermediate and final
checks, including the 65 pairs per input.

| Program | Purpose | Calls | Native steps | Total steps |
| --- | --- | ---: | ---: | ---: |
| `b9150000004801c848ffc975f8f4` | Last JNZ at PIT wrap, HLT one step later | 2 | 59 | 65 |
| `b8f0ffffffb9e5030000c1c00311c8ffc97ff7f4` | ROL, ADC consuming carry, DEC, signed JG | 63 | 3,736 | 3,991 |

The two 1,000-trip examples above each ran three times in alternation,
pinned to CPU 2 on a shared Xeon Platinum 8573C cloud worker. Each used
63 native calls. Times are total milliseconds per 64 measured runs in
collection order. The speedup is the median paired ratio. Scheduling
noise was substantial.

| Body | Native steps / total | Ordinary ms | Translated ms | Speedup |
| --- | --- | --- | --- | ---: |
| 64-bit ADD, DEC, JNZ | 2,891 / 3,002 | 36.023, 34.511, 45.965 | 4.109, 2.486, 8.428 | 8.77× |
| 32-bit ADD, XOR, DEC, JNZ | 3,748 / 4,002 | 39.916, 38.344, 51.380 | 5.137, 4.221, 7.712 | 7.77× |

### Address arithmetic sampled in Debian

With Silicon 87024d0, Omega 67a11e155d7 and the OsEmu 36593e4
host, all eight host comparisons passed. Use a fresh directory per
command as above. The first input is MOV, SHL and LEA from the
[Debian partitioner profile](../../docs/debian.md#starting-the-partitioner).
The other two put that sequence inside a synthetic loop which adds
R14 to RAX, decrements RCX and branches back on JNZ.

```sh
./host/x86_dynamic 4c89ea48c1e2044c8db40a00300000
./host/x86_dynamic --pc b9640000004c89ea48c1e2044c8db40a003000004c01f048ffc975e9f4
./host/x86_dynamic --time b9800200004c89ea48c1e2044c8db40a003000004c01f048ffc975e9f4
```

The standalone module matched 256 interpreter checkpoints. Inputs
`488d0500000000` (RIP-relative), `8dc0` (register ModRM) and
`4c8db40a003000` (truncated) exited 2. Reusing the job exited 3.
The 100-trip PC promoted RIP 5 at step 7. Ten native calls retired
540 of 602 steps and passed the intermediate, restore and HLT checks.

Run the 640-trip timed case three times on CPU 0. Each guest retired
3,474 of 3,842 steps in 60 native calls. The 64 measured pairs per
invocation yielded the following totals. Other guests shared the
host quota, with 105 additional throttled periods.

| Run | Ordinary ms | Translated ms | Whole invocation s |
| --- | ---: | ---: | ---: |
| 1 | 184.468 | 27.691 | 9.123 |
| 2 | 195.927 | 40.543 | 9.606 |
| 3 | 199.253 | 39.740 | 9.136 |

The median paired speedup was 5.01× after compilation. Whole
invocations include compilation, loading, verification and both
execution modes. The reset runner does not use this loader.

## Multi-block replay

In a fresh private working directory prepared as above, run a program
that includes a 32-bit ADD loop, an ADC loop and a 64-bit arithmetic
chain. The first loop leaves carry set for the second loop.

```sh
./host/x86_dynamic --time b846ecffffb96400000001c8ffc975fab96400000011c3ffc975fab9640000004801c84831d848c1c0074801c348ffc975eef4
```

On Linux x86-64 with release Omega `67a11e155d7`, the host compiled
three blocks in one library. All 768 seeded CPU comparisons passed.
The replay used all three blocks and restored three OSCP images. It
retired 1,128 of 1,205 instructions in 27 native calls covering 285
body executions. One illustrative run on a shared machine pinned to
CPU 0 measured 30.418 ms ordinary and 4.301 ms translated across 64
warmed pairs. Total wall time including compilation and verification
was 5.77 seconds. These timings cover this direct-entry workload only.

The earlier self-modifying input still used just one native body
before returning to the interpreter. It halted after 21 steps.
Malformed hex, a memory operand, an immediate HLT, a single-pass
program and a NOP loop all declined before staging.

## Paged firmware mode

`--reset --save-at=N[,STEP:serial:BYTE,...]` boots one CPU with 64 MiB RAM, 16 MiB video RAM,
an erased 4 KiB VARS sector and no disks. Stdin supplies a raw,
4 KiB aligned CODE image up to 8 MiB minus one sector. The application
uses the PC host's firmware handoff and cold PC devices. It pauses at
the first eligible repeated paged RIP, compiles one block in a fresh
private directory, checks the generated library against the interpreter
over 256 seeds and continues from the same live machine. The compiler
consumes no guest time. A successful run writes an OSFC checkpoint on
stdout. Serial output, translation counts and diagnostics use stderr.
The ordinary reset and desktop applications are unchanged.

A native call requires an existing executable TLB hit and exact bytes
in ordinary RAM. The host checks A20, live video apertures, the ISA
hole, page boundaries, segment mode and debug state. The firmware
runner can grant up to 16,384 clocks for whole register bodies. It
uses the PC timer and DMA checks to cross quiet PIT ticks. If a
deadline conflicts, it tries 1,024 clocks before falling back to
the interval before the next PIT tick. Each interval must end before
any HPET comparator match or possible LAPIC timer expiry. Even a
masked timer must advance by the number of clocks actually executed.
A pending interrupt, HPET pulse or pending device update sends execution
to the PC. The regular PC handles all other instructions. Both
the interpreter and the native loop stop
for scheduled input at the specified attempt. The timeline accepts
COM1 and PS/2 events, up to 128 bytes for the entire `--save-at`
argument and at most ten billion steps. This profile has no SMP,
disk or network DMA. A run without an eligible block returns 10.

First prepare the [CPU benchmark](../cpu-bench/) with `--long`.
Its COM1 handshake requires a byte after the guest prints `C`.
The plan below sends `G` at step 5,000 on both runs. Run from the
OsEmu root using the same trust assumptions as above.

```sh
set -e
umask 077
D=$(mktemp -d build/paged.XXXXXX)
cp -R tools/dynamic-block/kernel "$D/"
ln -s "$(command -v omega)" "$D/omega"
omega build --compare-tests --build-dir "$D/host" tools/dynamic-block/build.omg
ROM=build/cpu-bench/cpu64.rom
RUN=build/reset/osemu_reset
(cd "$D" && ./host/x86_dynamic --reset --save-at=1000003,5000:serial:71) <"$ROM" >"$D/native.osfc"
"$RUN" --ram=64 --save-at=1000003,5000:serial:71 <"$ROM" >"$D/control.osfc"
cmp "$D/native.osfc" "$D/control.osfc"
"$RUN" --ram=64 --load --save-at=2000003 <"$D/native.osfc" >"$D/replayed.osfc"
"$RUN" --ram=64 --save-at=3000006,5000:serial:71 <"$ROM" >"$D/direct.osfc"
cmp "$D/replayed.osfc" "$D/direct.osfc"
"$RUN" --ram=64 --load --steps=52000000 <"$D/replayed.osfc" >"$D/verdict"
test "$(cat "$D/verdict")" = +
```

### Checkpoint with both timer counters running

Repeat the commands above with the [timer suite](../cpu-bench/#running-timers)
after `--timers --steady --target`. The CPU ROM SHA-256 was
`2529db22451824b6a26fd6c29f0ead09c0db8de9aaf2a39438cb251c41ab9c66`.
At step 1,000,003, the LAPIC current count had fallen from 268,435,456
to 267,937,040. HPET was enabled at counter 186,906 and phase 192.
The native host executed 994,986 instructions in 61 calls. Its OSFC
matched the reset runner and single stepping with SHA-256
`0cf372ef68d88f2d61a0ed194ac9a8cdceb9f8800d9599950b56ef0b3be9ed66`.
After restoring for 2,000,003 additional attempts the OSFC again
matched uninterrupted single stepping with SHA-256
`f2cc970a1a4461b88f45b0eb28c30729e394284efccffe9193b5167c118dbf8a`.
The serial verdict was `+`. This comparison used the integrated host
with Silicon 1323c23 and release Omega 67a11e155d7.

### Guarded stores and reloads

Firmware discovery can promote a MOV store followed immediately by
a MOV load of the same width at the same address. The rest of the
body can only use registers and must preserve the base register.
The PC needs live read and write translations to the same page of
ordinary RAM, distinct from the entire physical instruction page.
It must also validate a conditional jump back to the store. A missing
translation, a changed instruction or insufficient time for a whole
trip sends execution back to the ordinary PC.

Inside a grant, every new store replaces the previous value before
another guest read can observe it. The generated body forwards that
value into the load. It returns the last stored value in word 1,
even if the loop later modifies the source register. The PC commits
the checked four or eight bytes with the resulting GPRs, flags, RIP
and retirement count. The compiled library never receives a pointer
to guest RAM. This relies on the diskless, single-CPU firmware profile
and does not authorize stores with DMA or concurrent observers.

Generate the ROM with [`--load --steady`](../cpu-bench/#read-after-write).
Repeat the paged firmware commands above with 68,000,000 steps for the
final verdict. Use fresh directories for each compilation. With
Silicon 7348f22, the host promoted 0x6020 at step 5,016. It made 61
native calls for 994,987 steps through attempt 1,000,003. The OSFC
matched single stepping with SHA-256
`7d417201827472a1a0662d88e428aa1e5e79715b9229eaebb11456ceeb5a8a6e`.
Restoring for 2,000,003 more attempts matched uninterrupted execution
with SHA-256
`417ff7aa6bfbcddbecca2806128f36a6b5960d0d27f0cef8c43052cf6df20682`.
The guest returned `+`.

For the boundary checks, pass each plan below to both hosts with
`--save-at=` and compare the full OSFC against single stepping.

| Plan | Observation | Native steps |
| --- | --- | ---: |
| `5024,5000:serial:71` | One full trip and the next store | 7 |
| `5025,5000:serial:71` | One full trip, store and reload | 7 |
| `1000011,5000:serial:71,500009:serial:83` | Input during the loop | 940,296 |

All three matched, including RAM. The tests also check a missing
write translation, a remapped write page, a changed edge and a
budget one instruction short. See the [timings](../../docs/roadmap.md#native-store-and-reload-loops).

### Guarded loads from paged RAM

During firmware discovery a repeated RIP may begin with MOV r32 or
r64 from a base register plus displacement followed by at least one
register operation. A missing data translation leaves the slot free
for later discovery. On each call the PC checks the executable page,
live code, clock grant and data translation. Both mappings must point
to ordinary RAM outside the ISA aperture and below active video BARs.
The CPU declines split-page and noncanonical operands. The interpreter
handles misses and faults, including page-table side effects.

The projected entry receives a freshly read value. It cannot access
guest RAM through the ABI. A block that changes its address register
runs once. If the address is invariant and the next two live bytes
are a short conditional jump to the start of the block, the host can
also grant the branch and further complete trips. The PC excludes
DMA, other CPUs and interrupt deadlines for the whole grant. Only
the store and reload pair described below can change RAM from a
native loop. The checkpoint entry refuses memory rows
because it has no RAM input.

Before dispatch the host compares 256 seeded straight-line results
with the interpreter. Its test bus allows exactly one read per trip
of the expected width at linear 4096. For a store row it also
requires exactly one matching write before each read and compares
the last stored value. Other writes fail. The base
register is prepared so the displacement resolves to that address.
For invariant bodies with room for a jump in the 64-byte verifier
buffer, another 256 cases cover all short conditions and varying
budgets. The interpreter executes both the body and the branch and
determines when to exit. The host checks the instruction count and
all 2,048 bytes of CPU state.

To exercise the historical single-load path on Silicon 9611554, use the same recipe above with
[`cpu_bench --load`](../cpu-bench/#read-after-write) in place of
`--long`. The ROM should promote its load at RIP 0x6024. Each store
changes the operand, so the guest's final digest depends on reloading it.

With Silicon 9611554, release Omega 67a11e155d7 and the 524,288-trip
ROM, discovery stopped at step 5,017 and RIP 0x6024. Through step
1,000,003 the host made 142,139 calls for 710,695 native instructions.
The ordinary runner's OSFC matched with SHA-256
`f335080303b11055b141585140ea78c843f53d70af1027e716979d5aa0e05bc1`.
Restore and uninterrupted execution to 3,000,006 both produced
`cfd2f45a30e73635bce1470b825edf2d185e915a4fcf59bd73a6f58874ae0d37`.
The subsequent serial verdict was `+`.

On the same host, `--load --steady --native` passed the positive
and negative guest controls and failed the performance gate. Across
trials 1–5 with 8,388,608 trips, median loop times were 42.416 ms
for TCG 10.0.13 and 5,884.707 ms for the native host. These exclude
startup and compilation. Native dispatch still returns to the PC for
the store and branch on every iteration. See the [reset runner
comparison](../../docs/roadmap.md#forwarding-stores-to-loads) for a
faster implementation of this workload.

### Reusing an invariant RAM operand

Repeat the paged firmware comparison with the 524,288-trip
[`--invariant` ROM](../cpu-bench/#fixed-address-read-loop). Its SHA-256
is `1830d8b399a80e744310e0f789cdba8748c0d781b344fde4731ea9e3127b0a23`.
The back edge targets MOV at 0x6024. The initial store is outside
the loop. With Silicon 1323c23 and release Omega 67a11e155d7, the
host discovered this row at step 5,016. Through step 1,000,003 the
single-use translator made 165,830 calls for 829,150 instructions.
The repeating entry made 61 calls for 994,986 instructions. Both
matched a single-step PC. The OSFC SHA-256 was
`75efdb9f5601d9c0d078608172bcce5f24f356c21d8a467020bbb354c5de6a83`.
Restoring for another 2,000,003 attempts matched uninterrupted
single stepping with SHA-256
`54848ec1550d28a7d1064d956380c041b44a72c520c8c876a627201d42439eb6`.
The serial verdict was `+`.

On the same 1323c23 build, repeat with `--load --steady` and allow 65,000,000 steps for the
last command. Here the branch targets the store before MOV, so the
translator again made 142,139 calls for 710,695 instructions. Both
checkpoints matched single stepping and the guest returned `+`.
Generated modules containing only RAM rows emitted an unused
`guard` import warning. Both paths passed all nine host tests and
the benchmark package passed all 18 comparisons.

### Initial firmware verification with the v2 loop ABI

On Linux x86-64 with release Omega `67a11e155d7`, Silicon `1a7f4a2`
and the reset runner from OsEmu `f9b5ed9`, all ten translator tests
and seven host tests passed in Psi and native execution.
The low and extended arithmetic images from `--long` and `--high`
promoted at step 5,014. Both ran 927,619 instructions in 20,730
native calls by step 1,000,003. Both OSFC comparisons in the recipe
passed for each image. Both restored guests emitted `+`.

With the low image, append `,500009:serial:83` to each cold schedule.
This run took 20,731 native calls and 927,613 native steps, matched
both checkpoints and emitted `+`. Instead appending
`,500009:key:90:0:1,500501:key:90:0:0` caused both applications to
refuse input at step 500,009. The native host returned 15 with empty
stdout. This ROM leaves the keyboard unconfigured.

The steady low ROM from `--long --steady` had SHA-256
`8f932dc4badbd4fac291decd72be51caae5a3264b1809730de1bff23422626d6`.
Using the same handshake and CPU 4 on a shared host, the runners
produced identical snapshots at steps 1,000,003 and 50,000,003.
The latter had SHA-256
`e950e229f49ce2d72264baf980e91c612692908e6d9ba089afccf7728f199b5c`.
It covered 46,609,911 native steps in 1,041,563 calls. Single wall
times including fresh compilation and verification were 3.083 and
4.262 seconds. The ordinary runner took 0.034 and 0.287 seconds.
This verifies execution across translation and input boundaries.
The cost of compilation and frequent exits still dominates.

## Compiled counted loops

The Silicon emitter
can omit flag calculations between complete trips of an independent
INC or DEC loop. A live JNZ and a grant for at least two complete
trips are required. The last trip still executes the full flag writers.

For the comparison use OsEmu `50bc150`, release Omega `67a11e155d7`
and Linux x86-64. Build the baseline host with Silicon `21b197c`.
For the candidate change only Silicon's `processors/x86-translate`
to the implementation at `162e4ea`. Use a fresh private directory
per invocation as above. For example, after building the candidate
in `build/optimized`, run the first input with

```sh
taskset -c 0 timeout -k 5 900 ../optimized/x86_dynamic --time b8f0ffffffb9580200004801c84831d848c1c0074801c348ffc975eef4
```

| Mode | Input | Native / total steps | Calls | Result |
| --- | --- | ---: | ---: | --- |
| --time | b8f0ffffffb9580200004801c84831d848c1c0074801c348ffc975eef4 | 3353 / 3603 | 76 | ADD, XOR, ROL 64 by 7, ADD, DEC, JNZ |
| --pc | b8f0ffffffb99cffffffc1c827ffc175f9b96400000011c8ffc975fab96400000001c8ffc97ffaf4 | 859 / 905 | 22 | ROR 32 by 39, INC, JNZ plus ADC and JG control loops |
| --pc | b9150000004801c848ffc975f8f4 | 59 / 65 | 2 | JNZ at PIT wrap |
| --pc | b96400000031c001c1ffc975f8f4 | 372 / 402 | 7 | Earlier counter write, generic execution |
| --pc | b8ffffffffb964000000c1c020ffc975f9f4 | 287 / 303 | 6 | ROL 32 by 32, masked count zero |

Every row returned 0. The host checks 256 seeded straight-line CPU
checkpoints per translated block, then compares the live loop against
one-step PC execution at each native return, including first-use OSCP
restore and the final halted state. The three-block mixed case emitted
prefix_0 and prefix_2 only. ADC stayed generic. The live JG disables
the prefix in row 2 at dispatch. The alias case emitted no prefix.

### Warmed rotate loop

Each invocation used one warm-up pair and 64 measured pairs as
described above. The seven pairs of invocations ran on CPU 0 with
the baseline first in odd rows. Both hosts retired 562 native bodies
in 76 calls per program. Times exclude compilation and loading.

| Pair | Baseline translated ms | Optimized translated ms |
| ---: | ---: | ---: |
| 1 | 21.866 | 19.864 |
| 2 | 26.225 | 16.738 |
| 3 | 55.871 | 104.324 |
| 4 | 31.626 | 15.148 |
| 5 | 10.779 | 25.013 |
| 6 | 33.243 | 23.325 |
| 7 | 32.805 | 14.334 |

Medians were 31.626 and 19.864 ms. The median of the seven paired
baseline/optimized ratios was 1.425. The optimized host was faster in
five pairs. Large scheduling variation on this shared machine limits
confidence in the magnitude. This experiment measures warmed direct-entry
translation only. It does not establish boot performance or QEMU parity.

### Longer grants through quiet PIT ticks

With Silicon 1a7f4a2, release Omega 67a11e155d7 and the v3 projection,
repeat the paged test on the low and high arithmetic ROMs. At step
1,000,003 with input `5000:serial:71`, each used 976 calls for 994,986
steps. The previous 63-clock cap needed 20,730 calls for 927,619 steps.
Both OSFC files matched ordinary execution, including after restoring
and advancing another 2,000,003 steps. Both restores reached COM1
`+`. Adding `500009:serial:83` on low RAM still matched both snapshots
and the verdict. Pending input reduced the grants to 961,127 native
steps in 10,904 calls. A refused input at 500,009 stopped execution
without publishing a checkpoint.

To measure a longer interval, use cpu-bench's `--long --steady` or
`--alias --steady` cpu64.rom and run each in a fresh private directory
as above with `--reset --save-at=50336664,5000:serial:71`. Compare
stdout to the same schedule on osemu_reset with `--ram=64`.
The timer starts after discovery at step 5,014, loading and seed
checks. It ends at the step budget, after COM1 `+` and before OSFC
serialization. The first loop trip already ran during discovery.

| Mapping | Execution ms, trials 1–5 | Median ms | Median wall s |
| --- | --- | ---: | ---: |
| Low | 31.726, 28.764, 30.312, 46.613, 24.856 | 30.312 | 2.929 |
| Alias | 53.450, 21.969, 27.816, 59.486, 46.616 | 46.616 | 2.974 |

On shared CPU 4, all 12 runs including warm-ups took 49,345 native
calls for 50,331,642 instructions and matched the full ordinary
snapshot (OsEmu f9b5ed9 / Silicon 73b61a0). Wall time includes
compilation. Compare only like timing intervals with the same RAM size.

### Paired mode

The [cpu-bench harness](../cpu-bench/#paired-translated-arithmetic)
drives `--paired` with a 65,536-byte ROM followed by one reply byte.
This opt-in experiment performs two independent 128 MiB boots. It
discovers a candidate using G at step 5,000 during the first boot.
The only retained guest information is the catalog identifying the
generated code. The second boot starts at reset, forwards COM1 to
stdout and waits for input on first transmit. The measured machine
executes through its actual UART, instruction fetch guards and port
0xf4 exit. It returns 33 for byte 16 and 35 for byte 17 only after
executing native instructions. Other stops and budget exhaustion fail.
Use the parent CSV for timing. The internal execution timer includes
the second boot and waiting on stdin in this mode.

### Register MOV and signed group 1 immediates

With Silicon 949a4d0, OsEmu 3a16410 and Omega 67a11e155d7 all eight
host and eleven translator comparisons passed. The generated verifier
matched 1,024 single-body and 512 counted-loop cases plus restore.
Use the fresh-directory procedure above for each of these arguments.

```text
4889ca4883c28089d348ffc9
4883d0804183d97f89db
4d8bd04983c2804589d6ffc9
--pc b9640000004889ca4883c28089d348ffc975f2f4
--pc b9640000004d8bd04983c2804589d6ffc975f2f4
--time b9580200004889ca4883c28089d348ffc975f2f4
--time b9580200004d8bd04983c2804589d6ffc975f2f4
```

The three standalone cases matched 768 interpreter checkpoints.
They include ADD with −128, ADC, SBB and a self-copy that clears the
high dword. Both PC checks promoted at RIP 5 on step 6 and executed
464 of 502 steps in nine native calls. All intermediate checkpoints,
including restore, matched. Each timing case covered 2,801 of 3,002
steps in 56 native calls. On Linux x86-64 CPU 4, the 64 measured
pairs summed to 26.547 / 2.643 ms and 25.045 / 2.599 ms respectively
(ordinary direct-entry PC / translated). These exclude compilation
and use the direct-entry PC interpreter as the control.

### Low-byte extraction from Alpine

With Silicon 23ee8b6 and Omega 67a11e155d7, the host passed eight
comparisons. Silicon passed 13 translator comparisons and the generated
native verifier. Use a separate private directory for each successful
run as above.

```sh
./host/x86_dynamic 0fb6c0c1e708
./host/x86_dynamic --pc b96400000001c80fb6c04801c348ffc975f3f4
```

The first sequence, MOVZX EAX,AL and SHL EDI,8, occurs in the
[Alpine checksum loop](../../docs/roadmap.md#guarded-read-only-loops-in-alpine).
It matched all 256 interpreter checkpoints. Inputs `0fb6c4` (AH),
`0fb600` (memory) and `0fb7` (truncated) returned 2. The second
sequence is a synthetic direct-entry PC loop. It adds ECX to EAX,
keeps the low byte, accumulates into RBX and decrements RCX. Starting
at 100 iterations, the host promoted RIP 5 at step 6. Nine native
calls retired 464 of 502 steps. Intermediate, restore and halt checks
passed. The full Alpine loop still needs memory operands and an
interior conditional branch before it can run in this translator.

## Reusing a trusted firmware module

After a successful single-block firmware compile, rerun the same command
in the same private directory with `--prebuilt` in place of `--reset`
or `--paired-prebuilt` in place of `--paired`. For example, after the
checkpoint recipe above, run from OsEmu with the original D and ROM.

```sh
(cd "$D" && ./host/x86_dynamic --prebuilt --save-at=1000003,5000:serial:71) <"$ROM" >"$D/reused.osfc"
cmp "$D/native.osfc" "$D/reused.osfc"
```

This skips the compiler. The host rediscovers the block, regenerates
its source in memory and compares it and both kernel templates byte
for byte with the job files. Generated source must be shorter than
64 KiB and each template shorter than 16 KiB. The loaded library must
export `translated_match_v1` and match the requested projection and
exact instruction bytes. Seeded interpreter comparisons and live
dispatch guards still run. The job stays read-only. There is no
automatic fallback to compiling or reusing an image.

| Exit | Cause |
| --- | --- |
| 3 | Fresh compilation could not stage a new job, including an existing directory |
| 17 | Prebuilt source or template checks failed |
| 5 | Image could not be loaded |
| 18 | Loaded image failed the identity check, including a missing match entry |

Only reuse jobs you built yourself in a directory you exclusively
control. Library loading can run initializers before checking identity.
These checks detect accidental mismatches and provide no authentication.
Start a new job after changing the compiler, libraries, templates or
execution semantics. Never accept a job from the guest or another user.

### Verify register IMUL and carry

Use Silicon 7cc8826 and the host setup above in a fresh private
directory. This direct-entry input contains three 100-trip loops.

```sh
./host/x86_dynamic --pc bb07000000b964000000486bc381480fafc169d803000080ffc975eeb9640000004c69c003000080490fafc04811c3ffc975eeb9640000006bc901ffc975f9f4
```

The first uses signed imm8, register IMUL and dword IMUL with a
negative immediate. The second writes an extended register and
consumes carry with ADC. The third writes ECX before decrementing it.
Only the first qualifies for a counted prefix. All three passed
256 seeded checkpoint comparisons each and matched single stepping
on the live PC. The host reported 26 native calls, 281 body executions
and 1,209 native steps out of 1,305. See the [reset ROM workload](../cpu-bench/#signed-register-products)
for the separate TCG comparison.

## Direct native register translation

On Linux x86-64 the same host can ask Silicon to emit a bounded
register block directly. This mode skips the compiler subprocess,
shared objects and on-disk translation cache. It requires permission
to make a private anonymous page executable. Use trusted fixtures
and the same host build as above. The regular reset application
does not request this authority.

```sh
X=build/pair-host/x86_dynamic
"$X" --jit 4801c84831d848c1c0074801c348ffc9
"$X" --jit-check
```

The input is decoded before execution. Only Silicon's fixed instruction
templates and validated operands enter the 1,024-byte output buffer.
The host allocates a private 4 KiB read/write page, copies the emitted
prefix, changes the whole mapping to read/execute and calls its start
via a typed function table. The mapping is released on return, including
verification and protection failures. No guest address becomes a pointer.
The only mutable arguments are copies of the sixteen registers and two
words for flags and a sentinel. Recheck the host ABI and emitted templates
when changing the compiler or target. Differential tests can catch wrong
results but cannot make an untrusted native backend safe.

For each supported input check zero and 65,537 iterations for refusal
with unchanged state. Compare one through eight trips over 256 seeds
against byte-fetch execution. Compare one more call at the maximum
65,536 trips. The reported verification interval covers the short checks.
The last timing covers just the maximum-length native call, excluding
its interpreter comparison. The matrix covers both register banks,
32- and 64-bit operands, arithmetic, shifts and rotates at boundary
counts, multi-instruction blocks and admission failures. A failed
matrix run reports the zero-based index of the first failing case as
the number passed.

Use `--reset-jit` in place of `--reset` in the
[firmware comparison](#paged-firmware-mode) or use the
[paired benchmark](../cpu-bench/#direct-native-translation).
The firmware host admits one recurring register-only block and runs
the short checks before the first dispatch. It rechecks the current
executable bytes, paging context, short back edge and quiet clock
grant at every entry. It may combine trips only for JNZ after a final
DEC with no other writer to its counter. The iteration limit is the
smaller of the time available and the distance to zero at the counter
width. An initial zero wraps. Other edges are evaluated after one
body. A short grant or changed instruction returns to ordinary PC
execution. The host commits the projection only on an exact trip count.
The checkpoint contains no host code or addresses.

Exit 2 includes unsupported rows, 8 indicates a differential failure,
9 includes failure to release the mapping, 16 includes allocation
failure. In direct mode 17 reports failure to copy or protect the emitted code.

## Native read loops from a restored PC

These experimental modes start with the same Linux x86-64 host as
`--jit`. Use a trusted long-mode OSFC with one CPU, plain RAM, standard
IDE optical media, default timing and no primary disk or additional
peripherals. The input files are mapped read-only. Keep them stable
throughout the command, including when redirecting output. Never
overwrite either input. All native code is private to this process.

Start with the [Alpine file marker](../../docs/roadmap.md#multiple-loads-in-a-short-x86-loop).
Use `S` for the saved OSFC, `ISO` for the original optical image and
`R` for a regular reset runner. The step count is relative to the
checkpoint. The only output on stdout is the new OSFC. Serial,
timings, counters and diagnostics go to stderr.

```sh
set -eu
umask 077
X=build/pair-host/x86_dynamic
D=$(mktemp -d build/reads.XXXXXX)
"$X" --jit-check
for mode in base check jit; do
    "$X" "--read-$mode" 50000007 "$S" "$ISO" >"$D/$mode.osfc" 2>"$D/$mode.log"
done
"$R" --ram=512 --load --save-at=50000007 --map-iso "$ISO" \
    <"$S" >"$D/control.osfc" 2>"$D/control.log"
for mode in base check jit; do
    cmp "$D/control.osfc" "$D/$mode.osfc"
    "$R" --ram=512 --load --save-at=1000003 --map-iso "$ISO" \
        <"$D/$mode.osfc" >"$D/$mode.next" 2>"$D/$mode.restore"
done
cmp "$D/base.next" "$D/check.next"
cmp "$D/base.next" "$D/jit.next"
```

* `--read-base` runs the ordinary cached PC in the same host.
* `--read-check` executes every proposed batch on copies, runs
  one PC step at a time for its reported length and checks all
  registers, flags, RIP and retirement count. The ordinary PC
  supplies the state for the next batch.
* `--read-jit` checks the first successful batch of each translation,
  capped at eight trips, then commits complete native iterations under a clock grant.
  Zero native steps is a valid fallback. Check the counters before
  attributing a time difference to translation.

The host learns up to two distinct loop heads using Silicon's
read-loop hint. Each has its own code page, plan, original bytes
and verification counter. A page goes from writable to executable
once. Neither page is replaced. A third head or changed code falls
back to the ordinary PC. The counters sum both slots, with
`second read calls` reporting the second slot separately.
It approaches the head only when the PC has a quiet 1,024-clock
interval. Admission requires a complete comparison, conditional exit,
supported body with one or two reads and a direct backward jump on one
executable page. Each dispatch rechecks all instruction bytes,
processor context, alignment controls and each data translation.
The second address may depend on the first read. Positive TLB hits
must map ordinary RAM. A miss or a crossing returns to normal
execution without filling the TLB or walking guest tables speculatively.

The host snapshots one 4 KiB page per read under the grant. The native code
checks each offset and width before using it. An exit or failed read
commits only earlier complete trips. The PC charges those steps,
including the branches, and keeps RIP at the head. Device deadlines
and all other instructions remain with the PC. No host mapping,
translated block or page copy enters a checkpoint.

Exit 1 indicates invalid arguments or a file error. Exit 2 includes
an unsupported checkpoint profile. Exit 8 reports a differential
failure or invalid native result. A premature PC stop exits 15.
Allocation, publication and unmap failures use 16, 17 and 9.
The reported execution interval includes translation, verification
and releasing the code page. It excludes mapping the input files,
restoring the PC and writing the final snapshot. Compare process
elapsed time separately.

### Alternate two read loops

Use Linux x86-64 and the [firmware generator](../cpu-bench/#alternating-read-loop-firmware).
Build the matching reset runner and dynamic host. The optical
image is an unused attachment required by the read host. The
firmware supplies the program. This test runs indefinitely without
a step budget.

```sh
set -eu
umask 077
D=$(mktemp -d build/read-pair.XXXXXX)
omega build --build-dir "$D/bench" tools/cpu-bench/build.omg
omega build --build-dir "$D/reset" apps/reset/build.omg
omega build --build-dir "$D/host" tools/dynamic-block/build.omg
X="$D/host/x86_dynamic"
R="$D/reset/osemu_reset"
"$X" --jit-check
"$D/bench/cpu_bench" --read-rom >"$D/pair.rom"
truncate -s 2048 "$D/blank.iso"
ISO="$D/blank.iso"
"$R" --ram=128 --save-at=10000 --map-iso "$ISO" \
    <"$D/pair.rom" >"$D/start.osfc"
N=50000007
"$R" --ram=128 --load --save-at="$N" --map-iso "$ISO" \
    <"$D/start.osfc" >"$D/control.osfc"
for mode in base check jit; do
    "$X" "--read-$mode" "$N" "$D/start.osfc" "$ISO" \
        >"$D/$mode.osfc" 2>"$D/$mode.log"
    cmp "$D/control.osfc" "$D/$mode.osfc"
done
grep -E '^second read calls [1-9]' "$D/jit.log"
grep '^read checked steps 176$' "$D/jit.log"
```

Each head needs its own initial verification of 8 trips × 11
instructions. The second head must actually run. A matching image
alone would allow a fallback to go unnoticed.

Using Silicon 83b18ca and release Omega 67a11e155d7, compare the
ordinary cached PC and the previous host from OsEmu 9da4fd0 with
the two-page version. Pin to CPU 4 and rotate through all six
orders ABC, BCA, CAB, ACB, BAC, CBA. Drop the first triplet. These
are medians of the host's execution interval, including translation
and initial verification. They exclude restore and save.

| Mode | Median ms | Native steps | Checked steps |
| --- | ---: | ---: | ---: |
| A cached PC | 175.685 | 0 | 0 |
| B one translation | 98.182 | 25,218,798 | 88 |
| C two translations | 28.729 | 49,989,258 | 176 |

All 18 timed images matched the [one-step control](../../docs/roadmap.md#large-data-translations).
The strict run checked 49,989,434 steps against the one-step PC.
The host recorded seven additional throttled periods. The last C
trial used both pages, with 1,651 of 3,332 successful calls on the
second. OSFC SHA-256 was
`90711436f809de1cbfc27d742917f10816bd14cbd4d3f29c068a32f1ff898de6`.

Repeat with the live Alpine ISO attached, still booting the test ROM,
and N=2000007. Verification checked 1,999,459 steps. Native mode
checked 176 and committed 1,999,283 more. All three images matched
the one-step control. Continuing each with the same mode for
1,000,003 more steps matched the corresponding one-step continuation.

Also run all three modes on the [three Alpine intervals](../../docs/roadmap.md#host-instruction-counts-for-three-alpine-intervals)
for 50,000,007 steps each. All nine images matched the earlier
references. Only the file workload used native code, with 88 checked
and 29,459,221 native steps on the first page. No second translation
ran on these intervals. The two-loop speedup applies to the synthetic
firmware. It does not measure Linux boot time or QEMU performance.

### Single read with an immediate limit

Use Silicon fbc21a0 or later. Repeat the preceding protocol in a
fresh directory with `--read-one` in place of `--read-rom`. Replace
the final two grep commands with these checks.

```sh
grep '^read checked steps 40$' "$D/jit.log"
grep -E '^read native steps [1-9]' "$D/jit.log"
grep '^read native steps 0$' "$D/check.log"
grep -E '^read checked steps [1-9]' "$D/check.log"
```

The [single read firmware](../cpu-bench/#single-read-loop-firmware)
walks sixteen pages with a five-instruction loop. Only the first
page snapshot is needed per grant. Both immediate CMP and TEST can
guard the header. The last memory ALU supplies the flags, so an
arithmetic operation after that read still disqualifies the loop.

With release Omega 67a11e155d7 and the same timing protocol as above,
use OsEmu 85141a6 with Silicon 83b18ca as B. Discard one ABC warm-up
before measuring all six orders. The host recorded 72 additional
throttled periods including warm-up.

| Mode | Median ms | Native steps | Checked steps |
| --- | ---: | ---: | ---: |
| A cached PC | 360.682 | 0 | 0 |
| B prior read translator | 394.780 | 0 | 0 |
| C single read translator | 20.759 | 49,976,720 | 40 |

All 18 timed checkpoints matched the one-step PC, SHA-256
`b1cf69be4eb86d12b01631889c1b5aff2b9f3ec45fa08c69eae91b6d9db5cdef`.
Strict mode checked 49,976,760 steps. Resume the native image for
1,000,003 more steps using base, check and jit separately. All three
matched the one-step continuation. Native mode checked 40 steps
again after restore and committed 999,430 more natively.

The two-read ROM retained its earlier counts and matched the one-step
control in all three modes. All nine Alpine images matched too. Only
the same checksum loop ran natively. These results measure synthetic
read throughput and establish no additional native coverage on Alpine.

### Cold serial read benchmark

`x86_dynamic --read-dialog` reads a framed 65,536-byte reset ROM
from stdin, boots a 128 MiB PC, forwards COM1 to stdout and accepts
one reply byte after the first transmitted byte. Use it with the
[stream benchmark](../cpu-bench/#streaming-read-reduction-against-qemu).
The runner uses one native page and the same read guards, clock
accounting, eight-trip verification and fallback as the checkpoint
host. It reports checked steps, native calls, native steps and
total steps on stderr. The limit is 80,000,000 attempted steps.

Exit 33 or 35 requires a reply, actual native execution and a guest
byte write of 16 or 17 to port 244 respectively. Check serial output
as well. An unsupported loop cannot pass via interpreter fallback
alone. A short ROM or an extra argument returns 1. Verification
failure returns 8. A missing guest exit or no native steps returns 15.
