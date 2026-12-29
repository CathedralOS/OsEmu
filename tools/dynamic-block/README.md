# Runtime x86-64 translation and dispatch

This Linux x86-64 experiment accepts one register block or a short
direct-entry PC program as a hex string.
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
Silicon admits up to 16 complete flat long-mode register operations
and emits source from fixed templates and decimal integer literals.
In the default mode unsupported operations fail before staging. The host creates a new
`job` directory and declines to reuse one, including after a failed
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
| 6 | Missing v2 or unexpected v1 symbol |
| 7 | Invalid row, code, budget, length or checkpoint accepted, or unexpected state change |
| 8 | Interpreter comparison failed |
| 9 | Unload failed |
| 10 | No eligible recurring PC block found |
| 11 | Native dispatch, reference execution or state comparison failed |
| 12 | Unexpected PC exit, missing native execution or mismatched final state |
| 13 | PC execution budget exhausted |
| 14 | Timed PC execution or pairwise final state check failed |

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

The current PC path also resolves `translated_run_v2`. It passes a
packed request and mutable arrays of 16 GPRs and one RFLAGS word.
In both entries bits 16 and above select the catalog row and bits 8
through 15 hold the instruction grant. The low byte holds the code
length for checkpoint dispatch or branch opcode for loop dispatch. A
scalar mutable borrow on Omega `67a11e155d7` crashed the live test
because the export expected a descriptor. Keep both buffers as fixed
arrays across this ABI. The PC keeps all other CPU and board
state. The host first guards the entire register body as above, then
reads up to two fresh bytes after the body from the same page. Silicon
can fuse any short conditional branch targeting the start of that exact
body. Each native call executes complete trips, counting the branch on
each trip, until the condition fails or the remaining grant is too
small. If only the body fits, or the branch fails admission, it executes
the body once and leaves the branch to the PC. If the body itself
cannot run, the PC advances one step and checks again. The PIT wrap
step always stays in the PC. The host charges the actual retired count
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
