# Typed native block proof

This standalone Linux x86-64 host calls an Omega shared library in process.
It exercises the four arithmetic operations at the heart of the
[CPU benchmark](../cpu-bench/) and compares EAX and EBX after each call.
The library is a hand-lowered, ahead-of-time fixture. No emulator execution
path changes, and this proof makes no speed claim.

## Reproduce

Use a trusted checkout, private build directory, matching Omega compiler
and bundled library, and glibc 2.34 or later. Run from the OsEmu root.

```sh
omega build --build-dir build/native-block tools/native-block/kernel/build.omg
omega build --compare-tests --build-dir build/native-block/host tools/native-block/build.omg
build/native-block/host/verify_block
```

The native run is separate from the two Psi/native oracle comparisons.
Success is silent. The host checks for an absent v0 symbol, requires v1,
runs three wraparound cases followed by a 4,096-step chain, and closes
the handle. The chain starts at EAX = EBX = 0 and ECX = 4096. The host
decrements ECX between calls and advances from the interpreter result
only after the returned register pair agrees.

| Exit | Meaning |
| --- | --- |
| 0 | All 4,099 calls matched and the handle closed |
| 1 | Library could not be loaded |
| 2 | v0 unexpectedly present or v1 unavailable |
| 3 | Register mismatch |
| 4 | Unload failed |

For a missing-image control, copy just the host into a fresh directory.
The copy must exit 1 even when run from the original working directory.

```sh
control=$(mktemp -d build/native-block/empty.XXXXXX)
mkdir "$control/host"
cp build/native-block/host/verify_block "$control/host/"
status=0
"$control/host/verify_block" || status=$?
test "$status" -eq 1
```

## ABI and trust

* The only exported machine takes three unsigned 32-bit integers (EAX,
  EBX, ECX) and returns an unsigned 64-bit integer (EBX high, EAX low).
  It implements wrapping ADD, XOR, ROL by seven and wrapping ADD. The
  separate interpreter in `oracle.omg` steps the typed operations. This
  experiment excludes flags, RIP, branches, faults, memory and timing.
* Following Omega's Linux window import pattern, `dlsym` returns a
  one-field C layout with provenance issued by the lookup boundary.
  The reflected field binding selects the call target. The calling
  policy marks the fourth formal as dispatch-only, so only the three
  integers cross the SysV ABI. The symbol stays inside `compare` while
  the handle is live. No address is cast into a function.
* The host opts into foreign code execution and native image loading.
  It accepts no paths, guest bytes, arguments or symbol names from the
  caller. glibc expands the fixed `$ORIGIN/../libguest_block.so` relative
  to the host. The loader, process environment, directory and compiler
  output must all be trusted. Loading can execute code before any symbol
  checks. A symbol name does not authenticate an image or its signature.
  Never point this proof at user-supplied libraries.
* Production translation still needs validated lowering in Silicon,
  admission of trusted compiler products, guards for code changes and
  execution context, full architectural comparisons, and retirement
  after all consumers leave a block.
