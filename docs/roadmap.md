# System emulator roadmap

Track performance against software translation on the same host. A release
candidate should take at most twice QEMU TCG's time on each representative
x86-64 workload and meet or beat TCG on selected workloads. Publish the
individual ratios, including regressions. A boot prompt alone cannot
qualify a machine.

## Evidence and next decisions

| Workload | Evidence | Next gate |
| --- | --- | --- |
| Reset and ISOLINUX | [Cold boot benchmark](../tools/boot-bench/) | Reach 5× TCG, then 2×. Preserve serial, exceptions, interrupt timing and checkpoints. |
| x86 execution | [32-bit and 64-bit loops](../tools/cpu-bench/), Silicon byte-fetch oracle and guarded short decode cache | Reuse hot blocks, validate full state at exits and measure compilation cost. The [typed native fixture](../tools/native-block/) checks register projection only. Silicon `70d326c` adds a separate native compiler proof with full CPU checkpoint comparisons. |
| Alpine | [SeaBIOS](seabios.md), [OVMF](reset-frame.md), [persistent disk](alpine-disk.md) | Compare time to shell, a fixed command and a restored command. Verify persistent writes across a power cycle. |
| Ubuntu | [Live media](ubuntu-iso.md) | Reproduce unattended installation on a disposable disk and reboot it. |
| Debian | [Two installer menu frames](debian.md) matched QEMU after keyboard input | Reach Linux installer userspace, install to a disk and reboot. |
| FreeBSD | [Loader and Escape replay](freebsd.md) | Kernel execution verified. Reach installer userspace and disk boot. |
| Windows | Track each boot stage separately | Use verified stock media. Compare first divergence at firmware, bootloader, kernel, installer, installed boot and desktop. |
| Cathedral | [Kernel](cathedral.md), [desktop](bundle.md) | Exercise a current kernel, persistent workspace and user input after replay. Keep archived and current image results separate. |
| PC devices | [Two CPUs](smp.md), [isolated networking](net.md) | Compare IRQ counts, DMA output, block throughput, input and frame traces with QEMU. Add audio and USB workloads. |

## Execution tiers

1. Keep the single-step interpreter available. Compare the first changed
   register, flag, fault, memory write or device event before optimizing
   another path. Retain the failing guest input.
2. Put decoding, execution and invalidation in Silicon. OsEmu grants a
   bounded interval ending at the next device or input deadline. Test
   budget exhaustion inside a block, mode changes, remapping, code writes
   and pending interrupts. Restores must not depend on a warm cache.
3. Promote frequently reused blocks only after measuring translation cost
   and reuse. Keep generated code separate from guest memory and enforce
   write then execute permissions. Fall back before an unsupported
   instruction. Validate accelerated exits against the same interpreter
   checkpoints, including active SMP and device traffic.

## Measurement history

| OsEmu | Silicon | Scope | Median elapsed | QEMU TCG |
| --- | --- | --- | ---: | ---: |
| c7232ac | c367b36 | SeaBIOS to Alpine prompt | 5.698 s | 0.266 s |
| 2f2c0c1 | c367b36 | Same run, shadow fetch and bootstrap batching | 3.639 s | 0.266 s |
| c7232ac | c367b36 | 10 million cold steps and OSFC output | 3.482 s | — |
| 2f2c0c1 | c367b36 | Same fixed step count and output | 1.990 s | — |

For new rows record both revisions, the compiler and media identity,
warm-up policy, stopping condition, trial range and any output differences.
Compare within a paired run. Host contention changes absolute times.

## Guarded block and RAM measurements

The [CPU runner](../tools/cpu-bench/) at `3bb3a30` ran two separate
comparisons on a four-CPU x86-64 Linux cloud host with release Omega
`67a11e155d7`. The earlier executable used OsEmu `2f2c0c1` and Silicon
`c367b36`. The candidate used Silicon `24eafe3` and OsEmu `c8b9b27` with guarded
bootstrap blocks and clocked conventional RAM. Each cell below is a
median in milliseconds over trials 1–5 after one warm-up. Both negative
and positive guest checks ran before accepting timings.

| 524,288 iterations | Prior | Candidate in A/B | Speedup | QEMU 10.0.13 TCG | Candidate vs TCG | Time ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 64-bit arithmetic | 1533.718 | 76.541 | 20.0× | 1.028 | 61.283 | 59.6× |
| 64-bit memory | 1850.862 | 84.854 | 21.8× | 7.777 | 111.444 | 14.3× |
| 32-bit arithmetic | 481.574 | 48.749 | 9.9× | 2.086 | 48.214 | 23.1× |
| 32-bit memory | 684.375 | 260.555 | 2.6× | 5.219 | 242.333 | 46.4× |

Host timing varied. The 64-bit candidate ranged from 37.75–86.27 ms
for arithmetic and 77.53–189.54 ms for memory in A/B runs. Compare
within each pair of columns. Both `--compare` runs exited 0 and both
`--target` runs exited 2. These loops execute from physical 0x6000,
previously outside the clocked RAM range. They exercise one newly
accelerated mapping and cannot predict overall guest speed. Use the extended RAM control
at 0x106000. Add mixed system calls and kernel workloads.

The earlier eight-byte window by itself added about 8% to the 32-bit
memory loop in alternating process timings pinned to one CPU. The
candidate requests a second validated word for hot code and retains
single-instruction dispatch for cold code. A port exit, device clock
deadline, remapping or an interrupt can stop the batch early.

The same builds ran the [boot suite](../tools/boot-bench/) using its
documented SeaBIOS and Alpine input digests. After one warm-up the
seven-trial medians to the first ISOLINUX prompt were 4.208 s for
the prior build (4.084–5.227 s), 3.316 s for the candidate
(2.187–3.733 s) and 0.290 s for QEMU TCG (0.248–0.396 s).
All prompt captures matched byte for byte. The candidate took 21%
less time than the prior build and 11.4× the time of QEMU.

Cold Alpine checkpoints at 10 million steps and restored checkpoints
at 30 million matched the prior build byte for byte. The candidate
also reproduced the [Debian menu](debian.md) checkpoint at 245 million
steps from reset with the same four keyboard events.

## Long-mode register loops

OsEmu `b9ccd88` with Silicon `3c0ced5` repeats validated register
loops inside the next clock deadline. A/B measurements compare against
`c8b9b27` with `24eafe3` on the same host and compiler as above. The
first unpinned extended-RAM memory run regressed by 19.3%. All six
repeat gates passed with both processes pinned to CPU 3. A smaller
memory regression remained on both mappings.

The first two numeric columns pool trials 1–5 from three runs of
`taskset -c 3 build/cpu-bench/cpu_bench --long --compare` or the
equivalent `--high` command. Each run discarded its own warm-up.
The final columns are independent five-trial `--target` medians
without pinning. Times are in milliseconds for 524,288 iterations.

| Code location and workload | Prior | New | Change in time | New in target run | QEMU TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Low arithmetic | 56.858 | 44.337 | −22.0% | 46.412 | 1.027 | 45.2× |
| Low memory | 101.566 | 106.038 | +4.4% | 110.665 | 9.039 | 12.2× |
| Extended arithmetic | 58.028 | 44.681 | −23.0% | 50.829 | 2.294 | 22.2× |
| Extended memory | 102.098 | 106.034 | +3.9% | 117.241 | 7.895 | 14.8× |

Both target runs failed. Short TCG timings varied substantially, so
use the paired OsEmu columns when judging placement. Next measure
the cost of probing branches that cannot form register loops.

For all four ordinary ROMs (`cpu`, `mem`, `cpu64`, `mem64`), inject
serial G at step 5000 using `--ram=128 --save-at=1000001,5000:serial:71`.
The two builds emitted identical checkpoints at every stop from 999,999
through 1,000,006. Both also emitted identical checkpoints after loading
the 1,000,001 image and running another million steps. The PC test for
a partial register loop checks the LAPIC countdown and PIT phase.

Silicon's standalone native verifier at `70d326c` ran its five-operation
kernel in 24 ms versus 336 ms for its uncached interpreter (median of
four alternating process times pinned to CPU 3). These exclude compiler
time and machine devices. No native translation gain is included in the
OsEmu numbers.

## Loops beginning with a RAM transfer

The next experiment admitted one initial RAM transfer when the live
TLB, physical page, clock and alias checks permitted it. Compare
OsEmu `36db48d` with `b9ccd88` using the preceding pinned protocol.
The measured binary used Silicon `3c0ced5` plus the execution changes
in `856b6f8` before final formatting. It omitted the unrelated
FreeBSD segment fix in `2e6313f`. The target runs also used CPU 3.

| Code location and workload | Prior ms | New ms | Change in time | Target run ms | TCG ms | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Low arithmetic | 43.118 | 45.152 | +4.7% | 45.097 | 1.132 | 39.8× |
| Low memory | 101.118 | 87.817 | −13.2% | 88.197 | 5.183 | 17.0× |
| Extended arithmetic | 44.362 | 43.533 | −1.9% | 47.632 | 1.184 | 40.2× |
| Extended memory | 103.028 | 85.650 | −16.9% | 85.731 | 5.962 | 14.4× |

All six A/B checks passed. Both TCG gates still failed. Use the
[checkpoint suite](../tools/cpu-replay/) before accepting more changes.
The [dynamic translation host](../tools/dynamic-block/) now generates,
compiles and loads isolated register blocks. PC integration still needs
a low-cost calling convention, replay-safe admission and a way to
amortize compiler startup across many reused blocks.
