# Runtime x86-64 translation and dispatch

This Linux x86-64 experiment takes one register block as a hex string.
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
Unsupported operations fail before staging. The host creates a new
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

This proof excludes paging, memory operations, interrupts and PC board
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
