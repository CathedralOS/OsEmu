# Sample the guest program counter

`osemu_profile` collects bounded guest PC and 4 KiB page histograms for
a command-line emulator. The sampler is independent of the CPU, memory
and guest clock. The ARM64 firmware launcher and the x86 reset runner
expose it via `--profile`.

## Profile a PC boot

Place `--profile` after the audio and input options and before
`--progress`, `--steps` or the stop condition. To profile a slice of
[i686 Linux](../../docs/ia32.md) after the FXSAVE message, start with
the checkpoint and disc from that recipe.

```
build/reset/osemu_reset --ram=512 --load --profile --progress=1000000 \
  --save-at=10000000 --map-iso build/i386.iso \
  <build/linux32.osfc >build/profiled.osfc 2>build/profile.log
build/reset/osemu_reset --ram=512 --load --save-at=10000000 \
  --map-iso build/i386.iso <build/linux32.osfc >build/control.osfc
cmp build/control.osfc build/profiled.osfc
```

On x86, `pc` is the next linear IP on the last processor dispatched.
Both processors contribute to the same histogram. `context` is CR3.
`word` packs the next eight backing bytes in little-endian order. It
can cover multiple instructions or only part of one. A read-only
[inspection window](../../machines/inspect/window.omg) bypasses the
TLB and reads the current page tables without setting accessed or
dirty bits. It returns zero for a short or unavailable word.

For offline x86 compilation, use `--train` in place of `--profile`.
This mode samples only long-mode boundaries and includes up to 512
additional `train ` lines on stderr in bank order. Each line carries
four consecutive 16-digit hexadecimal numbers giving PC, word, CR3
and the lower bound on the sample count. Zero words are omitted.
These logs can disclose guest code, constants and addresses. Keep
them and any generated modules private. Sampling and training state
are local to the host invocation.

To train on the [Alpine replay](../../docs/seabios.md#replay-kernel-decompression-from-the-live-iso),
use the reset runner with `--train` for the first restored slice.
Extract the fixed-width records with `sed -n 's/^train //p'` and
pipe them to [read_profile](../../tools/read-profile/) with `--train`.

When a reset run samples long mode, the extra `profile long_mode=`
row partitions those boundaries by availability of a matching decode
of at most eight bytes. Compare the same runner and cache setup.

* `unavailable` means inspection supplied fewer than eight bytes.
* `missing` means neither bank has a matching short decode. This
  includes long instructions and cold or absent caches.
* `primary` means only the CPU's inline bank matches.
* For a matching secondary entry, `direct` counts specialized
  dispatches, `scalar` counts other scalar instructions, `memory`
  counts remaining instructions with a RAM selector and `general`
  counts the rest. These categories use the same priority as the
  clocked execution window.

A single-CPU reset run using [compiled spans](../../tools/read-profile/README.md#compile-straight-line-spans)
reports `profile compiled spans=` and `steps=` if any spans ran.
These hexadecimal totals count successful calls and guest steps
inside them, including the first instruction. They are independent
of the sample interval and reset on restore.

See [progress-time](../../tools/progress-time/) to measure wall time
between reset reports from a separate process.

These are snapshots before the next instruction. A match does not
guarantee that the processor will use the entry. Interrupts, TLB
checks or device mappings may still change the execution path. Cache
warmth can differ across restores even when guest state agrees.

In a resumed Alpine i686 boot, 143 of 158 samples over ten million
steps were on page `0xc3457000` with CR3 `0x01916000`. This was
after boot driver initialization. Profiling plus progress reports
produced byte-identical OSFCs to uninstrumented runs there and over
three million steps each of single- and dual-core x64 Alpine.

## Integrating a CPU

Allocate one `histogram::Profile { .. }` per profiled run. To keep the
ordinary execution path unchanged, select this mode before entering
the instruction loop.

1. Limit the next existing execution budget with `span(@p, budget)`.
   The returned value is positive for every positive budget.
2. Call `advance(@mutable p, used)` with the steps actually consumed,
   which must not exceed that span. A short interval carries over.
3. When it returns true, call `sample(@mutable p, pc, context, word)`
   once with the next PC. Use a page table base or zero for `context`.
   If an instruction cannot be observed without side effects, pass
   zero. Do not access MMIO or modify translations to obtain a sample.
4. Call `report(@p)` for a cumulative summary on standard error.

Sampling starts at 65,536 steps. A fixed-seed linear congruential
sequence selects subsequent intervals from 32,768 to 98,303 steps to
avoid repeatedly sampling the same phase of short loops. The schedule
is deterministic and independent of intervening progress reports.
A process restart starts a fresh schedule. No histogram is serialized.

## Reading the report

The report lists up to 12 pages and 12 PCs in descending order of
minimum sampled count. Ties use current bin order. Each key includes
the supplied context. Page addresses are virtual, rounded down to
a multiple of 4,096 bytes. `word` is the last observed instruction for
that PC, so self-modifying code and reused addresses can share a bin.
The samples describe instruction-step boundaries, not CPU time or
exact dynamic instruction counts.

Each bank uses the Misra–Gries algorithm with 512 bins. If a new key
arrives when all slots are occupied, subtract one from each count,
drop zeros and discard this sample. Each reduction accounts for 513
observations and removes at most one observation of any key. This
gives the reported lower and upper bounds for each key's sample count.
Keys absent from the bank have at most `pc_error` or `page_error`
observations. Unprinted keys outside the top 12 can still be in the
bank. The counters fit in about 32 KiB per run.

Run the deterministic schedule, tie ordering, eviction and reinsertion
checks from the repository root.

```text
omega build --compare-tests --build-dir build/profile apps/profile/build.omg
```
