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

The host looks up `translated_v1` through a typed call table while the
image remains live. In order, the ABI parameters are a request word
containing the code length and instruction budget, a mutable 2,048-byte
CPU checkpoint and a 64-byte code buffer. Keep the scalar first. With
Omega `67a11e155d7` a scalar declared after both borrows occupied a
different register on export and import, which failed the refusal checks.
The library restores the CPU, dispatches
only if the live bytes and execution context still match and serializes
the updated state. The verifier compares every checkpoint byte against a
byte-fetching interpreter over 256 deterministic seeds. Checks include
RFLAGS, upper register halves, RIP and wrapping retirement counters.

| Exit | Meaning |
| --- | --- |
| 0 | All comparisons passed and image unloaded |
| 1 | Invalid or missing hex argument |
| 2 | Instruction admission or emission failed |
| 3 | Staging failed, including a pre-existing job |
| 4 | Compiler launch or compilation failed |
| 5 | Library load failed |
| 6 | Missing v1 or unexpected v0 symbol |
| 7 | Invalid code, budget, length or checkpoint accepted, or unexpected state change |
| 8 | Interpreter comparison failed |
| 9 | Unload failed |
| 10 | No eligible recurring PC block found |
| 11 | Native dispatch, reference execution or state comparison failed |
| 12 | Unexpected PC exit, missing native execution or mismatched final state |
| 13 | PC execution budget exhausted |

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
current RAM bytes. It chooses the first eligible prefix and compiles
just that span. The caller never specifies an entry point to translate.

From a fresh build directory with the layout described above, run this
instead of the standalone block example.

```sh
timeout -k 5 300 ./host/x86_dynamic --pc b9640000004801c848ffc975f8f4
```

The program sets ECX to 100, adds RCX into RAX, decrements RCX,
branches back until zero and halts. The initializer, branch and HLT
remain interpreted. Inspect the reported entry RIP, promotion step,
number of native calls and total step count. A passing run requires
native execution and matching HLT exits.

Replay starts two fresh direct-entry PCs. One always single-steps.
The other first single-steps through discovery and invokes the loaded
block on subsequent matching visits. It checks live code bytes, pending
PIC requests, CPU mode and debug conditions before each call. A block
must fit the remaining budget and stop before the next PIT phase wrap.
Other steps use the ordinary PC machine, including timer arbitration,
memory operations and branches. Exact OSCP checkpoints of CPU, device
state, PC clock phase and guest RAM must agree after every native
interval and at HLT.

This validation mode accepts at most 64 initial bytes, executes at most
4,096 steps and selects one block. It stops on unsupported events and
does not integrate native translation into the reset or desktop runner.
The extra reference PC, compiler and checkpoint comparisons are part of
the proof. Do not use this tool for emulator throughput measurements.

### Live verification results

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
