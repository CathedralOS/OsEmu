# Attribute host instructions to Omega machines

`host_cost` consumes an Omega symbol sidecar followed by one uncompressed
Callgrind dump on standard input. It counts exclusive host instructions
(`Ir`) per machine. This measures work performed by the host, independent
of guest instruction counts and elapsed time.

By default use a static Linux x86-64 Omega executable with **text base 0x401000**.
This base is explicit in `cost.omg`. A row covers addresses starting at
that base plus the decimal text offset, up to but excluding the start plus
the byte count. Check the base for a new compiler or linker. Keep the
sidecar published alongside the exact profiled binary. Matching totals
alone cannot detect a mismatched sidecar or base.

From the OsEmu root, with Omega and Valgrind on PATH, run the following
commands. Set `bin` to an existing directory containing both artifacts.

```sh
omega build --compare-tests --build-dir build/host-cost/tool tools/host-cost/build.omg
omega build --build-dir build/host-cost/tool tools/host-cost/build.omg
bin=build/spans/prod/probe
rc=0
valgrind --tool=callgrind --dump-instr=yes --compress-pos=no --compress-strings=no \
  --callgrind-out-file=build/host-cost/test.cg "$bin/osemu_reset" \
  --ram=512 --steps=10000 --map-iso build/bench/alpine.iso \
  <build/bench/bios.bin 2>build/host-cost/test.log || rc=$?
test "$rc" = 1 && grep "budget exhausted" build/host-cost/test.log
cat "$bin/omega-symbols.tsv" build/host-cost/test.cg |
  build/host-cost/tool/host_cost >build/host-cost/cost.tsv
tail -n +2 build/host-cost/cost.tsv | sort -k1,1nr | head
```

The first TSV column is self Ir. The remaining columns preserve the
machine ID, text offset, byte count, label and full declaration including
the source path. The final `unknown` row includes addresses outside symbol
ranges, such as runtime helpers. A cost immediately following `calls=`
is inclusive and is excluded. All other address records contribute to
the sum, which must equal both `summary` and `totals`.

Input must be LF-terminated. Use the default single-event `Ir` layout
with `positions: instr line`, sorted nonoverlapping positive-length
symbol ranges and absolute hexadecimal addresses. Limits are 4,096
symbols, 1 MiB of retained metadata, 4,096 bytes per line and unsigned
64-bit counts. The dump streams through a fixed buffer. Failure exits
nonzero. The tool validates input before writing the report.

## Dynamically linked runners

Use `--dynamic` for a non-PIE Linux x86-64 Omega executable with
**text base 0x410000**. Check the executable LOAD segment with
`readelf -l` first. This mode assumes the stripped main image appears
as `ob=???` in the uncompressed dump and shared libraries have names.
It requires an object before the first address and at least one
`ob=???` record. Confirm that no other image uses that marker.

```sh
cat "$bin/omega-symbols.tsv" build/host-cost/dynamic.cg |
  build/host-cost/tool/host_cost --dynamic >build/host-cost/dynamic.tsv
```

An address in a named library can be a relative offset that coincides
with an absolute address in the executable. The extra `shared` row
counts all named objects together, including compiled Chi providers,
the loader and libc. Only main-image addresses can match Omega symbols
or contribute to `unknown`. Callee metadata (`cob`, `cfi`, `cfn`) does
not switch the current object. Sum all rows, including both remainders,
to recover the dump's exclusive instruction count.
