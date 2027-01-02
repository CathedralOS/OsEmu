# Profile-guided compilation for x86 read loops and spans

Use this experimental host tool to build a PC runner specialized for
hot code observed in a guest profile. Loop mode takes one hex argument,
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

## Compile straight-line spans

Use `read_profile --spans HEX [HEX ...]` for one to eight complete
instruction sequences. Each argument covers 8–96 bytes and 2–24
instructions. Include an ALU operation that sets all arithmetic flags.
With Silicon 06ebc62, copies, immediate moves, LEA and supported RAM
transfers may follow that operation. For example, `--spans 4839c84889d07502`
compares RAX with RCX, copies RDX to RAX and branches on the original
comparison. An optional short or near conditional jump can end a row
with at least two instructions before the jump. The jump
counts toward the 24-instruction limit.
The generator accepts simple RAM reads and register operations with
no carry input. With Silicon da2e86d this includes register IMUL,
INC, DEC, NOT and NEG before the final flag write. Silicon 4d89812
adds 32- and 64-bit register ROL and ROR with an immediate, CL or
implicit count. RCL and RCR still require the interpreter.
With Silicon e45ea61 the row can include indexed RAM reads and one
MOV store of 2, 4 or 8 bytes after the last read. The store needs an
existing writable RAM translation. On a failed guard the CPU executes
the original instructions. Interior branches, unconditional jumps,
multiple stores and incomplete instructions fail the
whole invocation with status 2. A write failure exits 1.

To replay the Alpine decompression experiment, follow the private
build above through the base runner build. In the same subshell,
replace the loop generation and subsequent commands with the following.
The first six rows come from the sampled decompression page. The last
row exercises the x86 suite's deadline and budget test.

```sh
build/tool/read_profile --spans \
  0fb653018d4e080fb63b4883c30248d3e289f183c61048d3e74801fa4801d0488b5424104821c2498d14910fb64a010fb63a440fb7420248d3e829ce400fb6cf450fb7f085c9 \
  488b5424104821c2498d14910fb64a010fb63a440fb7420248d3e829ce400fb6cf450fb7f085c9 \
  4489d2d3e2448d42ff4c89c24821c24e8d04324b8d14810fb64a010fb63a440fb7720248d3e829ce400fb6cf85c9 \
  21c1498d4c8d00440fb601440fb771020fb6490148d3e829ce \
  4189ff41d3e74489f983e9014821c14c01f1498d4c8d00440fb601440fb771020fb6490148d3e829ce \
  440fb60389f14883c30183c60849d3e04c01c0 \
  0fb64e010fb63e440fb7460248d3e885c9 >../profile.omg
mv ../profile.omg ../Silicon/processors/x86/span_profile.omg
omega build --compare-tests --build-dir build/check ../Silicon/processors/x86/build.omg
omega build --compare-tests --build-dir build/hot apps/reset/build.omg
```

Use the [decompression replay](../../docs/seabios.md#replay-kernel-decompression-from-the-live-iso)
with these base and hot runners. The two checkpoints must match
exactly. Compare the sampled logs after checking and removing the
candidate's extra `profile compiled spans=` line. Time unprofiled
runs separately. Compilation is offline and can cost more than a
single boot.

## Learn straight-line spans from samples

Run the reset application with `--train` in the position of `--profile`.
Keep the log and generated module private. They can expose guest code,
immediates and addresses. Collect one representative interval and use the
same isolated build as above. Replace the manual `--spans` command with

```sh
sed -n 's/^train //p' "$LOG" | build/tool/read_profile --train >../profile.omg
```

Each input line contains four consecutive 16-digit lowercase hex fields
and one LF. The fields are PC, instruction word (the first byte is the
least significant), CR3 and the sample count lower bound. Supply one
to 512 records with nonzero words and counts. Bad records, extra arguments,
excess input or no eligible span return status 2 without output.

For each sampled PC the trainer assembles up to 96 bytes from the same
4 KiB page and CR3. It stops at the first missing or disputed byte. Silicon
chooses the longest admitted prefix. The score sums the counts for sampled
PCs inside the prefix and saturates on overflow. Up to eight spans are
emitted by decreasing score, then decreasing length, then input order.
Exact byte suffixes of a selected span are skipped. This heuristic can
miss other entry points. Samples may combine different versions of the
same code. The compiled runner still checks live bytes, mappings,
memory accesses and execution budgets. Compare full checkpoints with
the default build and time runs with sampling off before adopting a profile.

### Train with distinct first words

Use `read_profile --train-wide` in place of `--train` to emit up to
sixteen rows. This uses Silicon's `append_keyed` and `finish_keyed`.
The same ranking and suffix suppression apply. Each selection also
removes all candidates with the same first eight bytes, even at other
addresses. Only one row can run for that key. If its full code or
other guards fail, execution returns to the CPU. The ordinary
`--train` mode can try multiple rows for one key. The wider mode can
lose on workloads with few matches. Both modes fail if the source
would exceed the module buffer.

### Select spans by address and page

Use Silicon [a9b80d6](https://github.com/CathedralOS/Silicon/commit/a9b80d6)
or later. Use `--train-pages` with the same training records. This mode selects
at most sixteen entries by RIP and CR3. Distinct addresses may contain
identical instruction bytes. The trainer drops repeated locations and
redundant suffixes at the same end address in the same address space.
A sampled branch into a suffix keeps that entry eligible.

If the trainer reconstructs a complete read loop, it leaves that
4 KiB page out of the table for that address space. A page match can
start a quiet window even before the first selected instruction. On
that path the ordinary backward branch detector can miss the loop.
Reserving the page lets the faster read loop handler take over. The
policy applies only to `--train-pages`. If no eligible spans remain,
the tool exits with status 2 and emits no module. Samples can still
hide a loop, so time the result against an untrained build.

In the private build tree, keep the ordinary `span_profile.omg` stub
and install the output in `page_spans.omg`. Run this from the OsEmu
checkout with the matching Silicon checkout next to it.

```sh
sed -n 's/^train //p' "$LOG" >samples.txt
build/tool/read_profile --train-pages < samples.txt > ../pages.omg &&
  mv ../pages.omg ../Silicon/processors/x86/page_spans.omg
omega build --offline --build-dir build/pages apps/reset/build.omg
```

A matching page allows the board to offer a quiet RAM window inside
an existing timer reservation with at least twelve attempts left.
Silicon checks the execute translation, exact entry address and live
instruction bytes. A page match alone cannot retire a guest step.
The first attempt is already charged. Settle just the additional
steps actually consumed. A declined window resumes ordinary dispatch
with the original budget.

For a synthetic example, this input selects CMP, MOV and JNE starting
at PC 1 in address space zero.

```text
00000000000000010275d08948c8394800000000000000000000000000000007
```

Check the compiled step count in a separate run with `--profile`.
Time the ordinary and trained builds without profiling. Compare
checkpoints and a continuation on a different interval as well.
The generated module embeds guest data, so keep it out of Git.

A Linux x86-64 probe with Omega `b1ab54eb47a` collected 50,000,007
attempts with `--train` from each of three Alpine checkpoints. Use
only the `train ` lines. The fourth field is a sample count. A trace
timestamp at this position will give misleading ranks.

| Interval | Records | Spans | Compiled steps | Replay attempts |
| --- | ---: | ---: | ---: | ---: |
| Early decompression | 151 | 16 | 39,094,818 | 50,000,007 |
| Later decompression | 333 | 16 | 20,612,852 | 50,000,007 |
| File preparation | 159 | 14 | 2,594,856 | 90,000,007 |

The probe kept the three generated modules in one private build.
Its wrapper tested each module's `contains` in table order and sent
`run` to the first matching module. For a single interval the command
above needs no wrapper. The replay starts overlap training, so these
figures measure coverage on the sampled paths. Sixteen entries from
one page can miss nearly all the work on a different page. Check
coverage on new inputs before using a profile more widely.

On the file replay, the earlier trainer selected 15 spans and
covered 25,809,564 steps. That displaced a specialized read loop.
In a rotating comparison with eight runs per build on one CPU,
median wall and user CPU times in seconds were as follows.

| File replay | Wall | User CPU |
| --- | ---: | ---: |
| Untrained | 1.614 | 1.378 |
| All sampled pages eligible | 3.928 | 3.661 |
| Read loop page reserved | 1.656 | 1.305 |

These timings include checkpoint restore and omit profiling.
The host was busy. The comparison shows the cost of displacing the
read loop, with no clear advantage over the untrained build after
reserving its page.

### Check page profiles on a cold firmware boot

Use the [live IDE workload](../boot-bench/README.md#compare-ide-transports-on-the-live-iso)
with Alpine virt 3.22.2 x86-64, SeaBIOS and 512 MiB. Pin the driver to
one host CPU. Use `--file-dma` for each reset build and `--file-tcg`
for QEMU 10.0.13. Build with release Omega `b1ab54eb47a`. Use OsEmu
`a303a60` and Silicon `a9b80d6` for the runner and the trainer from
OsEmu `a5cf744`. Leave the other profiles empty.

Compare an empty page module, the early decompression module alone
and the three modules described above with the read loop reserved.
The previous runner used OsEmu `5314192` and Silicon `16797a2` before
page training. The modules are compiled into the host before launch.
These measurements include firmware boot and exclude host build time.

All ten runs exited zero after stages 0 through 14, including six
correct file checksums. Rows are in launch order on Linux CPU 4.
Login and shell give cumulative seconds at stages 1 and 2. Warm
gives the five successive intervals ending at stages 9 through 13
in microseconds. The last column counts throttled periods for the
whole cgroup during that run.

| Run | Login | Shell | Warm | Median µs | Throttled |
| --- | ---: | ---: | --- | ---: | ---: |
| TCG | 22.581 | 22.890 | 78466, 79811, 92497, 78303, 77687 | 78466 | 156 |
| Previous | 296.764 | 300.959 | 1436799, 1318442, 1528816, 1373390, 1601209 | 1436799 | 1891 |
| Three modules | 349.219 | 352.278 | 1077698, 960900, 1158344, 971669, 1167796 | 1077698 | 2057 |
| TCG | 21.744 | 21.972 | 69789, 75053, 74513, 69319, 75844 | 74513 | 173 |
| TCG | 20.814 | 21.514 | 223657, 192168, 143759, 185340, 226448 | 192168 | 167 |
| Three modules | 309.049 | 312.187 | 1123245, 972277, 1079633, 1026560, 1160402 | 1079633 | 2143 |
| Empty | 293.329 | 296.163 | 1021603, 960931, 989566, 963817, 988781 | 988781 | 2805 |
| Early only | 283.987 | 286.704 | 1107551, 942283, 1180038, 937957, 1127905 | 1107551 | 2695 |
| Empty | 298.746 | 301.775 | 983285, 923808, 980177, 1038503, 1007867 | 983285 | 2616 |
| TCG | 23.621 | 23.839 | 69430, 68095, 66025, 66201, 67626 | 67626 | 211 |

Use the two empty runs surrounding the early profile as controls.
That profile reached the shell 9–15 seconds sooner, then took about
12% longer per warm checksum. Both three-module runs reached the
shell later than either empty run. The earlier runner had a different
dispatch path, so its slower warm interval cannot establish a gain
from training. Concurrent builds and variable TCG times limit the
precision of this comparison. Keep page training opt-in and check
both phases before selecting a module.

### Keep branch targets inside a longer span

Use `read_profile --train-entries` on the same input to compare a
second selection policy. This requires Silicon `ecb6417` or later.
`--train-entries` and `--train-wide` each choose at most sixteen rows with distinct first
words. The new policy keeps a shorter suffix eligible if a sampled
direct jump in the same address space can reach its first byte.
Silicon resolves unprefixed short and near Jcc and relative JMP.
A possible edge does not establish its frequency or whether the
branch was taken. Ranking, exact decode, live guards and the clock
budget still apply.

For example, if a jump enters at ADD in MOV, ADD, CMP, TEST, an
entry at MOV cannot serve that jump. The trainer can now select
both rows. An extra row can displace another candidate. Use separate
training and replay intervals and compare each profile with the
ordinary build.

The [Silicon replay procedure](https://github.com/CathedralOS/Silicon/blob/ecb6417/execution/ranking.md#direct-selection-by-first-word)
uses 144 training records from an Alpine boot. The trainer emitted
15 wide rows or 16 with branch targets. The profiles matched those
tested privately with Silicon `e25b5ae`, Omega `67a11e155d7` and the
reset runner from OsEmu `24a9eca`. On CPU 4 run 12 balanced trials
per build, including restore, with profiling off. A fourth build
screened the complete code on cache insertion. The table gives
median wall / user CPU milliseconds for the first three builds.
The timing set saw two throttled periods.

| Alpine replay | Default | Wide | Entries | Wide / entries compiled steps |
| --- | ---: | ---: | ---: | ---: |
| Decompression, 50,000,007 steps | 706.5 / 640 | 570.5 / 509.5 | 545.5 / 478 | 35,950,192 / 40,651,442 |
| Before modules, 20,000,003 steps | 928.5 / 767.5 | 948.5 / 823.5 | 984 / 834.5 | 3,181,578 / 3,136,144 |

Collect compiled steps in separate runs with `--profile`. All six
checkpoint cuts and continuations matched. The four remaining cuts
had no span hits. These are ahead-of-time spans in a private runner.
The 81.3% result applies to decompression alone.

## Link trained spans

Use `read_profile --train-chain` in place of `--train` in the isolated
build above. Both modes rank the same sampled spans. Chain mode also
retains each selected PC and CR3, so generated code can disclose guest
addresses. Keep it private. Silicon promotes same-page edges between
distinct rows with a score of at least two at both ends. The scores
describe sampled work, not observed branch frequencies.

Compare the ordinary runner, `--train` and `--train-chain` with the same
checkpoint, sample set and step bound. The compiled span counter counts
entries from the CPU driver. Multiple linked blocks can now share one
entry. Check machine snapshots and elapsed time as well as the counter.

## Rank adjacent regions

Use Silicon `83dee6f` or later. Use the same sample file and freeze the row order throughout. The new
modes select adjacent pairs from the eight rows discovered by chain
training. Keep generated files and diagnostic logs private as above.

1. Generate a linked baseline with `read_profile --train-trial=8`.
   It checks and reserves each span independently. In a separate tree
   run `--train-chain` and look for `machine regionN` declarations to
   discover candidate indices (0 through 7).
2. For each candidate use `--train-observe=N` with the same input.
   Rebuild the reset runner and replay with `--profile` in single-CPU
   mode. The `profile region` line contains PC, CR3, ordered byte
   signature, attempts, retired steps, completed continuations and
   guard exits. A candidate with no attempts has no line.
3. Use `--train-trial=N` to generate the same fusion without counters.
   Check the end snapshot against the baseline. Measure both builds
   over the same interval with profiling and checkpoint output off.
   Interleave launches and use the median elapsed time in microseconds.
4. Prefix the original sample file with one line per measured pair.
   Use `@` followed by the seven fields above and two elapsed times
   (baseline then candidate). Each field is 16 lowercase hex digits,
   without a prefix or spaces. End each record with LF. The reader
   accepts one to eight records. Supply each identity once.
   For example, with `BASE_US` and `PAIR_US` set to the two medians,
   append one observation to a fresh trials file in Bash.

```sh
while read -r prefix kind pc cr3 tag attempts steps links guards; do
    if [[ $prefix == profile && $kind == region ]]; then
        printf '@%016x%016x%016x%016x%016x%016x%016x%016x%016x\n' \
            "$pc" "$cr3" "$tag" "$attempts" "$steps" "$links" "$guards" \
            "$BASE_US" "$PAIR_US"
    fi
done <"$LOG" >>trials
cat trials samples | build/tool/read_profile --train-ranked=1 >../profile.omg
```

For warm measurements you can append two more 16-digit fields
before the LF on a trial line. Give the incremental setup time
in the same unit as the measurements, then a positive number of
equivalent replays expected during one installation. Both fields
must be present together. A nine-field row retains its original
times. Both formats can appear in one file.

For example, append `00000000000000280000000000000004` to charge
40 microseconds over four replays measured in microseconds. Silicon
compares four baseline replays against four warm candidate replays
plus 40 microseconds. A tie leaves the spans independent. Keep each
projected total at or below 10¹². Omit the extra fields if the
candidate measurement already includes setup.

The final digit caps the number of fused pairs (0 through 8).
Silicon discounts measured savings for guard exits and infrequent
continuations. Slower or mismatched samples leave the spans linked
with independent checks. Validate the final build on another interval.
The default runner and the ranked build do not collect trial counters.

## Learn a read loop from samples

Use Silicon ab235db or later. For the [Alpine file interval](../../docs/roadmap.md#host-instruction-counts-for-three-alpine-intervals),
start at the file preparation marker and collect 50,000,007 steps with
`--train --progress=1000000 --save-at=50000007`. Use the command
below in the isolated source tree, then build and test as in the
checksum experiment above.

```sh
sed -n 's/^train //p' "$LOG" | build/tool/read_profile --train-loop >../profile.omg
mv ../profile.omg ../Silicon/processors/x86/read_profile.omg
```

This mode selects one loop using the same 96-byte reconstruction
limit and ranking as span training. Admission requires a complete
guard, supported body and exact back edge. Bytes after the jump
are ignored during discovery. Hand-entered hex still requires an
exact fit. This module can coexist with a separately trained
`span_profile.omg`.

The 159 retained records from the file interval produced exactly
the module used in the manual checksum experiment. Its SHA-256 was
`277447fdb2a63e27a6049829f933ed15c8653cc82f2405228efd98d309885868`.
The training checkpoint matched the default run. The 144 records
from early decompression produced status 2 with no module in loop mode.
