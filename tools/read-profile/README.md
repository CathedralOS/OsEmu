# Profile-guided compilation for x86 read loops

Use this experimental host tool to build a PC runner specialized for a
hot loop observed in a guest profile. The input is one hex argument,
beginning at a CMP or TEST and ending with the complete backward JMP.
The output is an Omega module for an isolated Silicon build. No guest
text becomes source code. The decoder and emitter use fixed templates
and numeric values derived from a bounded plan.

## Reproduce the Alpine checksum experiment

Use sibling OsEmu and Silicon checkouts. Start in OsEmu after committing
the changes you intend to test. Keep the generated module out of the
normal build. These commands use private snapshots of both HEADs.

```sh
set -eu
umask 077
mkdir -p build
D=$(mktemp -d "$PWD/build/read.XXXXXX")
mkdir "$D/OsEmu" "$D/Silicon"
git archive HEAD | tar -x -C "$D/OsEmu"
git -C ../Silicon archive HEAD | tar -x -C "$D/Silicon"
(
    cd "$D/OsEmu"
    omega build --compare-tests --build-dir build/tool tools/read-profile/build.omg
    omega build --compare-tests --build-dir build/base apps/reset/build.omg
    build/tool/read_profile 4839d6741689c7c1e818320648ffc60fb6c0c1e708333c8197ebe5 >../profile.omg
    mv ../profile.omg ../Silicon/processors/x86/read_profile.omg
    omega build --compare-tests --build-dir build/check ../Silicon/processors/x86/build.omg
    omega build --compare-tests --build-dir build/hot apps/reset/build.omg
)
```

Use both reset executables with the [same restored workload](../../docs/roadmap.md#multiple-loads-in-a-short-x86-loop).
The example is the two-load loop sampled during the file checksum.
Check the entire checkpoint and diagnostic log on both sides of a
restore inside the loop. Compare the final serial output and time the
same command with profiling disabled. Report build time separately.

## Selection and fallback

Only short long-mode loops of up to 16 instructions qualify. Each
instruction must fit the eight-byte decode window. The second instruction
must be JZ or JNZ out of the body. The emitter handles shifts, copies,
increments, decrements, swaps, register and immediate ALU operations
and binary reads supported by the common lowering. Unsupported or
malformed input exits 2 without emitting a module. A write failure exits 1.

The PC still checks live code bytes, mappings and timer boundaries.
The generated code compares the header and lowered operations at
each dispatch. A mismatch uses the ordinary plan interpreter. Each
memory operand requires a current translation and a complete authorized
RAM word. A failed read abandons speculative work. The normal trace
walker produces exact flags and partial-trip state before the window
ends. No profile state is serialized. Rebuilding with another profile
or restoring on the default runner requires no checkpoint conversion.
