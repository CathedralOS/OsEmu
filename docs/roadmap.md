# System emulator roadmap

Track performance against software translation on the same host. A release
candidate should take at most twice QEMU TCG's time on each representative
x86-64 workload and meet or beat TCG on selected workloads. Publish the
individual ratios, including regressions. A boot prompt alone cannot
qualify a machine.

## Evidence and next decisions

| Workload | Evidence | Next gate |
| --- | --- | --- |
| Reset and ISOLINUX | [Cold boot benchmark](../tools/boot-bench/) | [Descending fills](#descending-byte-fills-in-cold-firmware) improved time to the prompt. Reach 5× TCG, then 2×. Preserve serial, exceptions, interrupt timing and checkpoints. |
| x86 execution | [32-bit and 64-bit loops](../tools/cpu-bench/), Silicon byte-fetch oracle and guarded short decode cache | [Direct native translation](#direct-native-translation-at-reset) passed both loop and total gates for five synthetic suites. The [paired translations](#native-repeat-with-reduced-contention) beat TCG on one synthetic arithmetic loop. [Register and indexed reductions](#register-and-indexed-reductions) improved the default runner. [Ordered vector copies](#ordered-vector-copies) reached 1.20–1.28× TCG. [Batched qword updates and Linux guest RAM](#batched-qword-updates-and-linux-guest-ram) passed the six steady suites. [Protected-mode reductions](#unpaged-32-bit-register-and-indexed-loops) passed the short ROM gates. [Scaled address calculations](#reusing-decoded-address-arithmetic) passed in the default runner. [Native MOVZX](../tools/dynamic-block/#low-byte-extraction-from-alpine) passed direct-entry checks. [Guarded native loads](../tools/dynamic-block/#guarded-loads-from-paged-ram) passed replay. [Store forwarding](#forwarding-stores-to-loads) closed the gap for one loop. [Native back edges](#native-back-edges-with-timers-and-ram) beat TCG on two loop intervals. [Native store forwarding](#native-store-and-reload-loops) closed another loop gap. [Streaming reads](#streaming-reads-in-the-default-runner) reached 1.37–1.65× TCG with the default runner. Reduce compilation cost. |
| Alpine | [SeaBIOS](seabios.md), [OVMF](reset-frame.md), [persistent disk](alpine-disk.md), [X11 terminal and window drag replay](alpine-x11.md) | [Latest cold run](#alpine-cold-boot-after-the-arithmetic-change) took 14.25–14.30× TCG to shell and 20.40–20.72× on warm file checks. [Shared timer intervals](#sharing-a-timer-interval-across-short-cpu-windows) cold boot and live checksums took 13.16× and 19.71× the midpoint of two TCG runs. [Native reads](#native-reads-in-the-alpine-checksum-loop) matched restored state but saved only 0.4% over 100 million steps. [Offline read profiles](#profile-guided-read-loops-in-the-regular-pc) reduced restored time 3.7%. [Automatically selected spans](#automatic-span-selection-during-alpine-decompression) reduced restored decompression time 8.1–10.1%. Measure other boot phases and persistent writes. |
| Ubuntu | [Stock BIOS menu](ubuntu-iso.md#stock-bios-boot-with-a-nocloud-disk) matched TCG outside the countdown. [OsEmu read the seed instance ID and hostname](ubuntu-iso.md#casper-and-seed-discovery). [Login, kernel and root mount matched TCG](ubuntu-iso.md#verify-the-installed-ubuntu-account) on a TCG-installed disk. | [A file survived shutdown and a fresh disk-only boot](ubuntu-iso.md#verify-persistence-on-a-fresh-pc). The [live ISO finished cloud-init](ubuntu-iso.md#watch-cloud-init-finish). [Subiquity loaded autoinstall data](ubuntu-iso.md#subiquity-reads-the-seed-and-netplan-exits-1) but netplan exited 1. [A faster clock setting](ubuntu-iso.md#repeat-with-1024-tsc-ticks-per-pit-tick) reached autoinstall confirmation. [Curtin partitioned the target and started extraction](ubuntu-iso.md#partitioning-and-the-start-of-extraction). [Profiling extraction](ubuntu-iso.md#profile-the-extraction-step) reduced time by 3.7% on a following interval. [Curtin entered post-installation hooks](ubuntu-iso.md#curtin-post-installation-hooks). [OsEmu completed installation and powered off](ubuntu-iso.md#ubuntu-self-installation-through-acpi-power-off). TCG reached tty2 from the exported disk. [OsEmu logged in and wrote a file](ubuntu-iso.md#login-and-write-on-the-osemu-installation). [A fresh disk-only boot returned the same marker after login](ubuntu-iso.md#read-the-marker-after-a-fresh-disk-only-boot). |
| Debian | [BIOS menu and installer language screen](debian.md#reach-the-debian-installer) matched QEMU. The [offline installer](debian.md#configure-an-isolated-installation-from-the-shell) retrieved packages from CD and [replayed partition writes](debian.md#first-writes-and-replay). [Installation completed](debian.md#finish-installation-and-export-the-primary-disk) and exported an 8 GiB disk at guest reset. [Cold boot](debian.md#cold-boot-the-installed-disk) reached tty1 on OsEmu and TCG. | [Interactive login](debian.md#sign-in-and-write-a-marker) and ACPI shutdown passed. A [second cold boot](debian.md#read-the-marker-after-a-cold-boot) recovered the marker from disk. [Two CPUs and VirtIO networking](debian.md#two-processors-and-isolated-virtio-networking) passed simultaneous IPv4 and IPv6 pings and replay. Test a desktop under load. |
| FreeBSD | [Installer shell and replay](freebsd.md#reach-the-installer-and-run-a-command), [offline UFS installation, cold boots on OsEmu and TCG, persistent file](freebsd-disk.md) | [Repeated from blank media on one revision](freebsd-disk.md#repeat-the-installation-without-recovery). [Two CPUs and isolated ICMP with replay](freebsd-disk.md#exercise-the-installed-system-with-two-cpus-and-ethernet). [Replayed 256 full MTU echoes](freebsd-disk.md#replay-full-mtu-traffic). [UDP echo](freebsd-disk.md#send-a-full-udp-datagram) matched the host checksum. [Numbered UDP stream](freebsd-disk.md#replay-a-sequence-through-udp-echo) matched across a CPU revision and restore. [512-packet burst and paced control](freebsd-disk.md#burst-traffic-and-guest-delivery) reached the guest ICMP stack and replayed mid-burst. [RX exhaustion and wraparound](../devices/virtio_net/#receive-credit-and-wraparound) passed in the device suite. A refill after restoring with a pending IRQ matched RAM and network state. [Link-local IPv6](freebsd-disk.md#link-local-ipv6) passed discovery and 256 echoes each at 1,280 and 1,500 bytes. The latter replayed mid-transfer. [Concurrent IPv4 and IPv6](freebsd-disk.md#concurrent-ipv4-and-ipv6-at-full-mtu) delivered all 2,048 replies and replayed across the VirtIO checksum change. [A fresh boot](freebsd-disk.md#verify-virtio-transmit-checksums) confirmed both IPv4 and IPv6 UDP offloads. |
| Windows | Track each boot stage separately | Use verified stock media. Compare first divergence at firmware, bootloader, kernel, installer, installed boot and desktop. |
| Cathedral | [Current APIC probe](cathedral.md#current-cathedral-apic-mode-probe) matched the TCG success path, [current firmware return from GPT](cathedral.md#cold-firmware-return-from-gpt), [archived kernel replay and timing](cathedral.md#linux-x86-64-kernel-replay-and-cold-timing), [archived desktop replay and persistent workspace](bundle.md#linux-x86-64-desktop-replay) | Exercise the current kernel and trace the [reader page discrepancy](bundle.md#reader-pages-on-desktop-reopen). Keep archived and current image results separate. |
| PC devices | [Two CPUs](smp.md), [isolated networking](net.md) | [Combined USB and audio](#usb-and-audio-on-the-live-iso) reached all ten stages on TCG and OsEmu. Replay during playback preserved HID reports, IRQ counts and the final OSFC. [VirtIO ring events](net.md#compare-virtio-ring-events-on-alpine) passed the Alpine and two-CPU FreeBSD delivery checks. Compare DMA throughput and frame traces next. |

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

## Counted register loops

The PC in OsEmu `3225082` with Silicon `a7b4e99` is the baseline.
The candidate uses OsEmu `c910970` and Silicon `3359b37`. Only
the separate translation tool changed in OsEmu. Silicon can reserve
several trips of a counted loop when the counter is independent,
no operation needs incoming carry and the last trip reconstructs
the observable flags. Memory loops still check individual transfers.

Using release Omega `67a11e155d7` and QEMU 10.0.13 TCG, pin the
[CPU benchmark](../tools/cpu-bench/) to CPU 3 and run `--compare`
and `--target` separately for each placement. Each time below is the
median loop time in milliseconds across five trials after a warm-up.

| 524,288 iterations | Before | After | Change | Target run | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Low arithmetic | 45.972 | 34.761 | −24.4% | 32.409 | 1.713 | 18.9× |
| Low memory | 87.715 | 86.720 | −1.1% | 86.936 | 5.054 | 17.2× |
| Extended arithmetic | 46.369 | 33.622 | −27.5% | 33.479 | 4.893 | 6.8× |
| Extended memory | 87.890 | 86.727 | −1.3% | 88.790 | 5.708 | 15.6× |

Both paired runs passed. Both target runs failed. TCG varied from
0.875 to 5.602 ms on extended arithmetic. Use longer samples before
drawing conclusions from that ratio. All 40 CPU replay comparisons
passed. The [FreeBSD shell](freebsd.md#reach-the-installer-and-run-a-command)
also produced byte-identical checkpoints across these builds.

### Sustained timing

With the same two executables and CPU affinity, use benchmark
`562f818` and add `--steady`. Each memory pass now covers 64 MiB.
The first set overlapped another guest and a media transfer. It
showed a 25–29% arithmetic improvement, a 0.1% low-memory gain and
a 2.1% extended-memory slowdown. To isolate contention, pause other
guests and wait for downloads and builds to finish before repeating.
The table shows the quiet repeat.

| 8,388,608 iterations | Before | After | Change | Target run | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Low arithmetic | 794.992 | 565.088 | −28.9% | 550.235 | 17.534 | 31.4× |
| Low memory | 1475.460 | 1462.406 | −0.9% | 1495.281 | 87.661 | 17.1× |
| Extended arithmetic | 738.246 | 567.017 | −23.2% | 552.501 | 18.478 | 29.9× |
| Extended memory | 1472.075 | 1426.783 | −3.1% | 1422.071 | 82.816 | 17.2× |

Both comparisons passed, and both QEMU gates failed in each set.
The arithmetic gain survived the longer workload. Treat the smaller
memory changes as inconclusive. The [PC translation experiment](../tools/dynamic-block/)
at `c910970` compiled hot spans from a running direct-entry PC and
matched interpreter checkpoints. It was separate from these reset
measurements. Next measure cost per native call and guest instructions
per call before integrating it into reset.

### Native dispatch on the direct-entry PC

OsEmu `417ebac` and Silicon `e73bca5` extended the
[translation host](../tools/dynamic-block/#verified-dispatch-and-timing-results)
to run several trips through a short conditional back edge within the
PC event budget. Median paired speedups were 8.77× for a 64-bit loop
and 7.77× for a different 32-bit loop against ordinary direct-entry
execution. Each measurement covered 64 fresh PC pairs with a warm
translation, excluding compilation, discovery and loading. This host
checks OSCP checkpoints on replay. The reset runner remains separate.

### Rejected RAM flag optimization

Compared OsEmu `6caa31a` and Silicon `e73bca5` against an experimental
Silicon change that suppressed flag generation on the leading arithmetic
load of a RAM loop if a later operation overwrote the flags before use.
All CPU checkpoint comparisons passed. On the same cloud worker, the
first run was heavily contended. Repeat with other workloads paused,
CPU 3, `--steady --compare`, the same compiler and five measured pairs
after a warm-up. Median times in milliseconds were

| Placement and workload | Existing | Experiment | Change |
| --- | ---: | ---: | ---: |
| Low arithmetic | 604.801 | 614.568 | +1.6% |
| Low memory | 1873.514 | 1874.133 | +0.03% |
| Extended arithmetic | 1095.584 | 1107.039 | +1.0% |
| Extended memory | 1807.930 | 1860.138 | +2.9% |

The candidate passed the 10% regression ceiling but did not improve
either memory median. Removed the extra dispatch logic. Keep the
load followed by ADD versus ADC differential for future work.

### Page-local store runs

Compared OsEmu `13df339` and Silicon `e73bca5` with a build from
the same sources plus the indexed store changes. The guest can store
a fixed value or the index itself. Silicon bounds the run to one
writable page and the remaining counter and instruction budget.
The PC must also grant the entire interval before the next event.
On refusal, only the existing single-iteration path can do a write.
The read and arithmetic phases still use the previous loop machinery.

Use release Omega `67a11e155d7`, QEMU 10.0.13 TCG, CPU 3 and the
[steady workload](../tools/cpu-bench/) with 8,388,608 iterations.
The first contended low-placement run failed the arithmetic gate.
Pause the competing guests and compilers for the paired comparisons
and the separate TCG runs below. Each entry is the median loop time
in milliseconds over trials 1–5 after a warm-up.

| Workload | Before | After | Change | Target run | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Low arithmetic | 779.627 | 750.292 | −3.8% | 719.218 | 24.298 | 29.6× |
| Low memory | 1952.374 | 1583.504 | −18.9% | 1629.107 | 111.418 | 14.6× |
| Extended arithmetic | 754.700 | 725.177 | −3.9% | 737.352 | 27.620 | 26.7× |
| Extended memory | 2003.573 | 1597.263 | −20.3% | 1656.272 | 111.901 | 14.8× |

Both quiet comparisons passed. Every measured memory trial improved.
The arithmetic ranges overlap, so the small differences there are
inconclusive. Both TCG gates failed. All 40 CPU replay checkpoint
comparisons passed with the default-size images. Measure the read
phase separately before extending this approach to loads.

Silicon `2b40d42` passed 377 x86 comparison tests. The opt-in PC
passed 123. Repeating the [FreeBSD DMA replay](freebsd-disk.md#diagnose-a-failed-128-kib-dma-write)
from `pre-write` for 500 million steps with the new runner and
`--profile` produced identical progress records, OSFC and OSAD to
the unprofiled `13df339` run. The sampler assigned 3,830–3,831
of 7,628 samples to page `0x8291f7000` with CR3 `0x3bd8000`.
The busiest individual PC accounted for at most 40 samples. Evaluate
decode reuse across the page before specializing any one loop.

### Unaligned vector moves

The hot FreeBSD page above includes MOVUPS loads and stores. The PC
now accepts a complete 16-byte RAM write after checking the bank and
both endpoints. Silicon checks the page and permissions and keeps
split accesses on the bus. The [copy benchmark](../tools/cpu-bench/#unaligned-copy-chain)
at `b4e72f4` tests the instruction pair directly.

The baseline used OsEmu `b79f82a` and Silicon `5eb665f`. The candidate
added the PC pair write and the x86 changes from Silicon `5b6bb27`.
Both builds excluded concurrent bootstrap work. Use release Omega
`67a11e155d7`, CPU 4, `--copy --steady`, first with `--compare` and then
`--target` against QEMU 10.0.13 TCG. Other emulators and Omega builds
were paused. An unrelated compiler build continued on another CPU.
Each value below is the median loop duration in milliseconds over five
trials after a warm-up.

| Workload | Before | After | Change | Target run | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Arithmetic | 443.893 | 473.324 | +6.6% | 446.904 | 13.924 | 32.1× |
| Unaligned copy, 64 MiB | 1716.338 | 557.719 | −67.5% | 527.969 | 52.901 | 10.0× |

The arithmetic samples overlapped (424–527 ms before and 452–558 ms
after). Both comparisons met the 10% regression threshold and both
TCG targets failed. Every measured copy pair improved. All 40 replay
checks passed with the steady copy ROM and the larger checkpoint
buffers in `16be564`. The FreeBSD replay from `pre-write` again matched
all 50 progress samples and both output files. That replay checked
correctness only. The microbenchmark does not establish a speedup
for the whole installation.

### Resume register loops across clock boundaries

Silicon `62eac40` retains validated register loops across grants.
With the [steady CPU benchmark](../tools/cpu-bench/), median arithmetic
time fell 38.0% at low placement and 37.0% at extended placement. Memory
took 6.6% longer at low placement and 13.2% less time at extended
placement. Keep testing both placements. All 40 checkpoint pairs
passed at each placement and 379 x86 tests agreed on Psi and native.

In a separate low-placement comparison, OsEmu took 361.927 ms for
arithmetic and 1214.342 ms for memory. QEMU 10.0.13 TCG took 16.394 ms
and 86.779 ms respectively. These are still 22.1× and 14.0× TCG time.
Measure the cost of validating and entering a block against the cost
of executing its body before extending this path to more instructions.

### Firmware and optical input

[Debian optical PIO](debian.md#time-the-optical-transfer) took 56.7%
less elapsed time over a fixed 30,000,001-step interval. Checkpoints
and disk contents matched through the first billion steps after Enter.
[Two-core SeaBIOS](smp.md#check-seabios-spin-lock-progress) progressed
past the firmware lock with the PAUSE hint now in Silicon `1f8a000`. With
[quiet grants](../tools/boot-bench/#measured-bootstrap-batching), median
time to the Alpine prompt fell from 6.386 to 3.452 seconds. The
remaining gap is 14.3× on two CPUs and 11.6× on one. [Restoring both
processors during startup](smp.md#resume-during-startup) reproduced
the uninterrupted 20-million-step Alpine image byte for byte.

### Register-only execution across PIT ticks

For a warmed register loop Silicon `80d23c5` can accept an entire interval or
decline it without executing an instruction. The PC allows up to 1,024
attempts only when no device can interrupt, transfer data or observe
the interval. A stale translation, changed instruction or approaching
loop exit returns to the usual short window. The PC advances the PIT
and related devices by the elapsed ticks, keeping only the residual
phase. The first prototype missed the phase reduction. OSFC correctly
refused the inconsistent state. The following results use the fix.

The baseline used OsEmu `25ff96d` with Silicon `1f8a000`. The candidate
added only the longer register window path. Use release Omega
`67a11e155d7` and the [CPU benchmark](../tools/cpu-bench/) pinned to
CPU 4. The guest on that CPU was paused. Builds and another guest
continued on other CPUs. Run `--long --steady --compare`, then
`--high --steady --compare`, checking [replay](../tools/cpu-replay/)
after each placement. Use `--long --steady --target` separately with
QEMU 10.0.13 TCG. Values are median milliseconds for 8,388,608
iterations over five trials after warm-up.

| Placement and workload | Before | After | Change | Target run | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Low arithmetic | 375.685 | 181.579 | −51.7% | 197.424 | 14.953 | 13.2× |
| Low memory | 1213.363 | 1121.717 | −7.6% | 1304.978 | 89.212 | 14.6× |
| Extended arithmetic | 358.852 | 183.751 | −48.8% | | | |
| Extended memory | 1209.714 | 1208.034 | −0.1% | | | |

Both paired comparisons passed, with 40 checkpoint comparisons per
placement. Both TCG timing gates failed. Measure memory access and
arithmetic dispatch separately. The longer interval only applies to
register work, so these runs do not establish a memory speedup.

A separate cold-entry regression exposed a missed promotion. Filling
the TLB at the loop head left its first decode in the primary bank.
Subsequent primary hits bypassed the caller-owned bank indefinitely.
Silicon `a355b8f` copies an entry to the second bank on a validated hit.
All 381 x86 and 125 PC comparisons passed with this change. The PC
test warmed the loop in 60 steps, crossed four quiet PIT ticks in 255
more steps and stopped the next grant after four steps before the
next tick. The timing table above predates the cold-entry change.

### Cold-page promotion and boot copies

The [stock Ubuntu interval](ubuntu-iso.md#measure-descending-byte-transfers)
fell from 25.737 to 21.136 seconds with Silicon `25da4c2` and the PC
transfer guard. All five measured pairs and the warm-up reproduced the
same progress log, OSFC and OSAD.

Using that runner as baseline, change only Silicon to `a355b8f` to
measure promotion. Use the preceding steady workload, compiler, TCG
version and CPU affinity, with other guests and builds on other CPUs.
The table gives two separate runs of five measured trials each after
warm-up, in milliseconds. Execution order was low then extended,
the separate low TCG run, then low and extended again.

| Workload | First baseline | First candidate | Second baseline | Second candidate |
| --- | ---: | ---: | ---: | ---: |
| Low arithmetic | 192.973 | 185.891 | 192.517 | 178.568 |
| Low memory | 1221.203 | 1197.710 | 1267.150 | 1193.720 |
| Extended arithmetic | 220.226 | 200.086 | 176.666 | 171.920 |
| Extended memory | 1186.839 | 1237.722 | 1194.488 | 1200.516 |

All four paired performance gates passed. The variation between runs
is substantial. Use the cold-page test to establish promotion directly.
The first replay attempts lacked the 32-bit ROMs. After adding the
default images, both second runs passed all 40 checkpoint comparisons
per placement. The separate low run took 195.587 vs 19.089 ms for
arithmetic (10.2× TCG) and 1169.110 vs 89.298 ms for memory (13.1×).
Both TCG gates failed.

### Indexed reads and separate store timing

OsEmu `fdd7e24` ran with Silicon `a355b8f` and then `91cd291`.
The second build gathers up to 16 side-effect-free reads on one
translated RAM page. The CPU must prove an independent index, stable
base and register tail that reconstructs flags. It reserves all clocks
before applying any values. A carry consumer, a changed address or
a refused grant keeps the original per-iteration path available.

Use Omega `67a11e155d7` and QEMU 10.0.13 TCG on Linux x86-64.
Other builds and guests shared the machine on other CPUs. Pin the
[benchmark](../tools/cpu-bench/) and [replay](../tools/cpu-replay/)
to CPU 4. Generate the default 32-bit and standard split ROMs first.
Use `--phases`, `--long`, then `--high`, each with `--steady --compare`.
Run replay after each, passing `--phases` only for the split trial.
Finally run `--phases --steady --target` and `--long --steady --target`.
Times below are median milliseconds over trials 1–5 after the warm-up,
8,388,608 iterations. The split run emits a serial marker between
passes and has independent timing noise.

| Workload | Before | After | Change | Target run | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Stores | 361.801 | 381.483 | +5.4% | 356.243 | 68.353 | 5.2× |
| Reads and arithmetic | 933.345 | 790.805 | −15.3% | 716.477 | 18.880 | 37.9× |
| Low arithmetic | 199.491 | 196.768 | −1.4% | 194.200 | 17.167 | 11.3× |
| Low full memory | 1433.041 | 1115.195 | −22.2% | 984.881 | 92.981 | 10.6× |
| Extended arithmetic | 256.974 | 239.897 | −6.6% | | | |
| Extended full memory | 1341.551 | 1106.482 | −17.5% | | | |

All 382 x86 tests passed, including the interpreter differential
with an early deadline and a carry-consuming tail. All three paired
timing gates and 90 checkpoint comparisons passed. All four TCG
timing gates failed. Target the read pass first. Check longer grants
against the exact PIT phase, clock deadline and first page boundary.

### Indexed reads across PIT ticks

Using the same five-trial procedure, host affinity, compiler, TCG
and ROMs as above, compare the previous runner (Silicon `91cd291`)
against Silicon `21b197c` and the PC quiet interval for indexed reads.
These grants allow up to 128 reads from the same translated page.
Silicon checks the current loop bytes, permission and mapping before
entry. The PC excludes active DMA and pending interrupt sources and
advances the PIT only for completed instructions. Other guests and
builds ran on separate logical CPUs. Times are median milliseconds.

| Workload | Before | After | Change | Target run | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Stores | 398.633 | 399.884 | +0.3% | 382.904 | 70.065 | 5.5× |
| Reads and arithmetic | 724.053 | 437.543 | −39.6% | 453.722 | 22.942 | 19.8× |
| Low arithmetic | 285.010 | 300.801 | +5.5% | 193.648 | 14.204 | 13.6× |
| Low full memory | 1182.553 | 746.856 | −36.8% | 732.895 | 89.692 | 8.2× |
| Extended arithmetic | 236.779 | 191.700 | −19.0% | | | |
| Extended full memory | 1082.854 | 815.512 | −24.7% | | | |

The arithmetic controls moved in opposite directions. Treat them as
noise until replicated. All three paired gates and 90 checkpoint
comparisons passed. All four QEMU timing gates failed. The next
measurement should isolate store grants and retain the independent
read timings to catch interference.

All 383 x86 and 126 PC comparisons passed on Psi and native. The PC
test crosses eight PIT ticks and then three on the shortened last
grant, stopping at 720 retired instructions with TSC 720.

### Contiguous indexed stores across PIT ticks

Compare the preceding runner (OsEmu `b1ad038`, Silicon `21b197c`)
against the same PC implementation with Silicon `99679b3`.
Use the same compiler, binaries for benchmark and replay, TCG version,
CPU affinity and five-trial procedure. A store run needs a writable
cached translation, a disjoint executable page and one ordinary RAM
span. Both ends must pass the board's aperture checks. The grant
accounts for all complete trips before committing any bytes.
The table reports median milliseconds.

| Workload | Before | After | Change | Target run | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Stores | 382.730 | 208.137 | −45.6% | 196.162 | 52.631 | 3.7× |
| Reads and arithmetic | 444.112 | 416.478 | −6.2% | 401.543 | 24.813 | 16.2× |
| Low arithmetic | 383.864 | 434.927 | +13.3% | 206.377 | 15.332 | 13.5× |
| Low full memory | 1514.895 | 1174.635 | −22.5% | 669.734 | 97.034 | 6.9× |
| Extended arithmetic | 205.965 | 206.894 | +0.5% | | | |
| Extended full memory | 844.249 | 633.004 | −25.0% | | | |

The first low arithmetic run failed the 10% regression gate. The
other paired gates passed. The low memory baseline ranged from 766
to 2706 ms in that run. Two consecutive repeats of
`--long --steady --compare` passed on CPU 4, still with other builds
and guests on the host. Arithmetic took 203.000 vs 206.423 ms and
194.060 vs 204.810 ms. Memory took 995.114 vs 711.262 ms and
798.176 vs 666.100 ms. Watch the arithmetic cost in subsequent runs.
All 90 checkpoint comparisons and 384 x86 tests passed. The four
TCG timing gates still failed. Focus on the cost of executing each
register operation inside a grant, including the read pass.

All 127 PC tests passed. The store test stopped at 1,023 clocks of
a 1,024-clock grant and then used 57 clocks to exit the loop. The
destination bytes, PIT phase, TSC and retirement count matched the
expected boundaries.

### Resume at the loop head after a short grant

Compare OsEmu `0361c2c` and Silicon `99679b3` with the trip-length
hint. When a validated indexed loop cannot run a long grant, for
example because the next page needs translation, the PC rounds the
ordinary window down to a whole number of trips when possible. Every
instruction still runs through the normal checks. The hint alone
cannot authorize a read, write or time advance.

Use the same compiler, host, CPU 4, TCG and five-trial procedure
as above, with other guests and builds running on the host. After
the separate target comparisons, repeat the three paired timing
commands twice. Values are median milliseconds for baseline and
candidate, with 8,388,608 iterations in each trial.

| Workload | Pair 1 | Pair 2 | Pair 3 | Target run | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Stores | 199.084 / 210.244 | 221.341 / 206.136 | 264.700 / 247.329 | 203.389 | 72.103 | 2.8× |
| Reads and arithmetic | 448.799 / 388.210 | 461.128 / 382.881 | 503.131 / 404.355 | 374.819 | 23.797 | 15.8× |
| Low arithmetic | 208.671 / 212.013 | 208.718 / 210.449 | 222.869 / 207.769 | 207.599 | 19.037 | 10.9× |
| Low full memory | 605.488 / 617.298 | 635.222 / 618.533 | 613.546 / 618.105 | 645.490 | 106.730 | 6.0× |
| Extended arithmetic | 234.053 / 232.588 | 231.821 / 200.538 | 211.264 / 206.379 | | | |
| Extended full memory | 639.437 / 548.774 | 642.673 / 607.556 | 646.159 / 593.655 | | | |

Read time fell 13.5%, 17.0% and 19.6%. Full memory time improved
consistently only in extended RAM. The changes in low RAM ranged
from a 2.6% reduction to a 2.0% increase. All nine paired commands
and the 90 initial replay comparisons passed. All four TCG timing
gates failed.

Silicon `73b61a0` passed all 384 x86 comparisons. All 127 PC tests
passed. With four clocks before PIT wrap, the PC test refills a
cold data translation with a three-instruction trip. The next
1,023-clock grant and final 54 clocks preserve the exact destination
range, PIT phase, TSC and instruction count.

### Native execution through quiet timer periods

The [paged translation measurements](../tools/dynamic-block/#longer-grants-through-quiet-pit-ticks)
cover both identity and [aliased code](../tools/cpu-bench/#nonidentity-code-mapping).
At one million steps the shared PC timer policy reduced native calls
from 20,730 to 976. The 50-million-step snapshots matched on both
mappings. Compilation still costs seconds. Measure the complete serial
interval against TCG with fresh machine state and report startup separately
before drawing conclusions from the 30–47 ms post-promotion medians.

### Paired serial timing after scalar native lowering

With [cpu-bench --native](../tools/cpu-bench/#paired-translated-arithmetic),
Silicon b7f4195, Omega 67a11e155d7 and QEMU 10.0.13 TCG, all three
placements of one arithmetic ROM met the 2× loop target. CPU 4 was
shared with host scheduling while other cores ran guests and builds.
Each row reports medians after discarding the warm-up, in milliseconds.

| Placement | TCG startup | OsEmu startup | TCG loop | OsEmu loop | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: |
| Low | 49.950 | 2397.813 | 15.761 | 22.560 | 1.43× |
| Extended | 41.701 | 2095.591 | 13.491 | 22.078 | 1.64× |
| Alias | 57.508 | 2213.269 | 16.925 | 21.085 | 1.25× |

Trial order for the full loop, TCG / OsEmu milliseconds

| Placement | 1 | 2 | 3 | 4 | 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Low | 15.761 / 138.024 | 14.053 / 18.839 | 13.980 / 19.402 | 16.771 / 22.560 | 41.838 / 33.699 |
| Extended | 36.337 / 18.817 | 13.491 / 21.074 | 17.006 / 32.104 | 12.965 / 22.078 | 13.037 / 34.060 |
| Alias | 16.925 / 41.580 | 17.635 / 19.170 | 13.518 / 21.085 | 17.518 / 20.179 | 13.935 / 41.549 |

Each 8,388,608-trip loop includes all iterations from the serial
start signal. The additional profiling boot and fresh compilation
dominate startup. Large outliers remain. Separate 64 MiB runs with
`--reset --save-at=50336664,5000:serial:71` matched ordinary reset
snapshots on all three ROMs with 49,345 native calls per run. These
results exclude memory operations, cold compile latency from loop
time and OS workloads. Next reduce native exits when device deadlines
allow, then measure memory translation separately.

### Longer native grants with deadline fallback

Repeat the preceding paired experiment with a 16,384-clock ceiling.
The PC tests each interval against pending input, DMA and interrupt
deadlines and can shorten it to 1,024 clocks or stop before the next
PIT tick. The ordinary reset scheduler keeps its previous slice size.
Run low, extended and alias in order, then reverse order, then forward
again. Retain every measured trial including scheduling outliers.

| Mapping | Round 1 TCG / native ms | Round 2 | Round 3 | Pooled TCG / native ms | Native wins |
| --- | ---: | ---: | ---: | ---: | ---: |
| Low | 14.301 / 10.388 | 22.366 / 10.824 | 16.858 / 27.968 | 16.320 / 12.892 | 9/15 |
| Extended | 14.479 / 10.165 | 31.689 / 10.172 | 15.487 / 11.338 | 17.137 / 11.073 | 9/15 |
| Alias | 17.349 / 13.547 | 18.380 / 10.643 | 20.796 / 10.259 | 17.863 / 10.597 | 12/15 |

Each round uses five measured pairs per mapping. All nine commands
passed the 2× gate and eight beat the TCG median. The pooled columns
are medians of the 15 samples per placement. Median startup including
compilation was 2,250 / 2,340 / 2,306 ms versus 55 / 64 / 64 ms for
TCG in table order. The compiler cost outweighs these loop savings in
every cold run. This is one dependent arithmetic loop on a shared host.

For all three steady ROMs the 64 MiB timed checkpoint used 3,073 calls
instead of 49,345 for 50,331,642 native steps and matched the ordinary
machine at step 50,336,664. Low and extended snapshots at step
1,000,003 used 61 calls instead of 976. They matched ordinary execution
there and after restoring for 2,000,003 more steps. Both reached COM1
`+`. An additional byte at step 500,009 also matched those checks
with 10,449 calls. A refused keyboard input stopped at exactly 500,009
and produced no snapshot.

### Indexed reads with scalar accumulators

Repeat the preceding ordinary reset benchmark procedure using OsEmu
9ece6b0, Silicon b7f4195 as baseline and the register_loop.omg change
in dc25f04 as candidate. Same release compiler, CPU 4 and shared host.
The clock and page checks still precede the batch. Silicon carries
the loaded value and accumulator in scalars until the last register
tail, which reconstructs flags in the existing executor. Aliases and
unsupported shapes take the generic path.

| Median ms | A/B 1 | A/B 2 | A/B 3 | Candidate against TCG | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Stores | 243.231 / 298.277 | 212.576 / 195.446 | 198.469 / 195.780 | 267.554 | 73.658 | 3.6× |
| Reads and arithmetic | 384.866 / 251.791 | 398.414 / 233.077 | 394.078 / 238.375 | 247.770 | 30.708 | 8.1× |
| Low arithmetic | 228.849 / 230.528 | 197.738 / 195.384 | 326.736 / 285.707 | 201.445 | 13.370 | 15.1× |
| Low full memory | 616.253 / 500.903 | 573.897 / 462.614 | 652.231 / 450.409 | 467.729 | 89.903 | 5.2× |
| Extended arithmetic | 229.170 / 201.960 | 219.317 / 210.395 | 214.440 / 204.839 | | | |
| Extended full memory | 605.354 / 476.842 | 593.446 / 453.195 | 652.370 / 504.880 | | | |

Reads improved 34.6%, 41.5% and 39.5%. Full memory time fell in
all six comparisons. The first store median regressed 22.6% and
failed the paired gate. The other two improved 8.1% and 1.4%.
All 90 replay comparisons passed. All four TCG gates failed.
An earlier incomplete suite used an old replay binary without
phase support. Its only timing pair measured 251.845 / 203.111
for stores and 416.499 / 275.207 for reads.

Two follow-up experiments stayed outside the default runner. Enlarging
the scratch array to 512 words and the PC grant to 4,096 clocks cut read
time by 17.5%, 15.1% and 8.6% but increased store time by 18.2%, 3.2%
and 6.5%. Trying a single ordinary trip after a declined indexed grant
increased read time by 9.0%, 13.9% and 4.0%. Both experiments passed
the same 90 replay comparisons.

A third experiment batched qword reads through an optional RAM callback.
Its read medians changed by −4.0%, +1.3% and +12.6%. All 90 replays
matched. The batch callback remains excluded. The scalar reduction
passed all 385 Silicon x86 comparisons, including short grants, refusal,
32-bit and 64-bit rotates and an aliased destination.

### Register reductions on the ordinary PC

The register path in Silicon de3221a keeps a counter and two distinct
dependent values in scalars across complete trips. It accepts three
to five operations including optional feedback and immediate rotates.
Carry readers, mixed widths and aliases use the existing plan. The PC
still reserves the clocks and materializes the last trip's flags.

Build apps/reset at 9ece6b0 with dc25f04 and de3221a, respectively.
Use the paired commands from the indexed read tests. CPU 4 hosted
the harness and both children. On the shared host, low arithmetic
times fell by 63–68% and extended arithmetic by 65–71%. Four of nine
paired commands missed a memory gate. Repeat with other guest and
build processes pinned to CPUs 0 and 1. The cgroup throttling count
stayed constant during this second ordinary run.

| Median ms, second run | A/B 1 | A/B 2 | A/B 3 | Candidate against TCG | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Low arithmetic | 158.194 / 48.509 | 165.232 / 49.900 | 179.717 / 52.209 | 53.803 | 14.034 | 3.83× |
| Extended arithmetic | 157.432 / 52.879 | 162.040 / 55.602 | 169.922 / 55.384 | | | |
| Stores | 160.148 / 169.736 | 155.825 / 164.277 | 164.874 / 184.629 | 169.017 | 62.251 | 2.72× |
| Reads and arithmetic | 212.327 / 182.493 | 192.369 / 180.909 | 213.673 / 264.225 | 192.437 | 21.319 | 9.03× |
| Low full memory | 401.193 / 380.758 | 391.663 / 382.508 | 385.661 / 347.497 | 385.210 | 79.335 | 4.86× |
| Extended full memory | 349.761 / 373.110 | 407.971 / 413.109 | 384.075 / 344.392 | | | |

All 90 OSFC comparisons passed in each run. The third split-memory
command failed both A/B gates. Store medians rose in all three rounds.
Both full memory commands passed in every second-run round, but
all four TCG gates still failed. Track stores independently.

### Native repeat with reduced contention

With the same CPU affinity, repeat the paired native host from 201f6dc
in alias, extended and low order. Reuse the host built with b7f4195.
The fresh kernels used the library tree at dc25f04. The cgroup recorded
five additional throttled periods across this repeat and the interval
between suites. All three timing gates passed. The translated loop was
faster in 14 of 15 measured pairs. Startup includes cold compilation.

| Mapping | TCG startup ms | Native startup ms | TCG loop ms | Native loop ms |
| --- | ---: | ---: | ---: | ---: |
| Low | 44.532 | 1847.825 | 14.230 | 9.590 |
| Extended | 46.742 | 2014.938 | 15.065 | 11.156 |
| Alias | 45.103 | 1782.485 | 18.334 | 10.776 |

These three mappings exercise one synthetic guest. The first serial
interval is measured on a second freshly reset PC after code discovery.
Cold startup, full-system performance and the memory suite remain
outside the competitive range.

Silicon de3221a passed 386 x86 comparisons on Psi and native.

### Large data translations

A 64 MiB stream touches 16,384 distinct 4 KiB pages even if the
guest maps them with 32 large leaves. Keep the existing 64 TLB slots
and use one tag bit for a 2 MiB data slice. All execution tiers now
consume the same translations. Fetch, read and write tags remain
distinct. The RAM fast path still stops at 4 KiB boundaries.

Two experiments informed this choice. Unrolling groups of four
stores changed paired store time by +20.3%, −5.1% and −1.5%, so
keep the original writes. Unconditionally replacing a fetch entry
with a large data translation took 292.242 ms for load and mix
against 186.227 ms previously. A collision can repeat for the entire
2 MiB slice. Fall back to 4 KiB indexing on such a conflict.

Repeat the low, extended and phase benchmarks with OsEmu 9ece6b0,
Silicon de3221a and the revised TLB. Run on CPU 4 with other guests
and compilers on CPUs 0 and 1. No new cgroup throttle periods occurred.
Each pair is the median of five 8,388,608-iteration trials in ms
before and after. The last columns use separate live TCG comparisons.

| Workload | Pair 1 | Pair 2 | Pair 3 | OsEmu | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Low arithmetic | 50.752 / 49.147 | 52.810 / 56.300 | 51.096 / 48.641 | 49.727 | 14.450 | 3.44× |
| Extended arithmetic | 53.433 / 48.417 | 54.832 / 52.932 | 51.301 / 51.653 | | | |
| Stores | 155.500 / 54.065 | 163.287 / 60.087 | 160.503 / 57.388 | 74.677 | 49.360 | 1.51× |
| Reads and arithmetic | 196.195 / 78.143 | 182.274 / 92.628 | 192.157 / 82.489 | 83.762 | 22.467 | 3.73× |
| Low full memory | 343.505 / 124.223 | 393.379 / 132.555 | 372.778 / 130.090 | 144.079 | 70.044 | 2.06× |
| Extended full memory | 359.375 / 131.733 | 329.288 / 154.882 | 341.324 / 120.511 | | | |

All nine paired commands passed. Only stores passed the 2× TCG
threshold. Old snapshots load with the original entries. A new snapshot
can contain large entries that older readers will reject. To compare
complete OSFC bytes with identical TLB semantics, build a second reset
runner from the same candidate with the input limit of PC
`active_cached` clamped to one. All 90 cpu-replay comparisons passed
against this single-step control (phases, low and extended, including
repeated protected-mode cases). This checks window execution and restore.
Both builds share the same page walker.

Repeat the Debian partman profile for 150 million steps. After one
candidate warmup, wall times in seconds in B/A, A/B and B/A order
were 11.188/12.503, 11.544/11.391 and 11.222/12.162. The median
fell 7.7% including restore, profiling and save. All progress logs and
OSAD files matched. Comparing the warmup OSFC to the old control with
`cmp -l` found differences only in the image and CPU checksums,
TLB validity mask and two TLB slots. All bytes beyond the 2,048-byte
CPU record matched.

Silicon f9f20e7 passed 388 x86 comparisons. The PC suite passed all
127 comparisons with the cold store test crossing into another leaf.

### Longer grants after large data translations

With large pages available, retry 4,096 quiet clocks and 512 words
of read scratch against 1,024 and 128. Keep the 1,024-clock fallback
if the longer grant would run into a device deadline. The native
runner retains its separate 16,384 limit. Use the same benchmark
protocol. All nine A/B commands and all 90 checkpoint comparisons
passed against the shorter windows.

| Workload | Pair 1 | Pair 2 | Pair 3 | OsEmu | TCG | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Low arithmetic | 47.149 / 39.618 | 52.467 / 36.856 | 52.599 / 39.729 | 40.469 | 14.084 | 2.87× |
| Extended arithmetic | 46.385 / 36.777 | 51.243 / 37.135 | 57.675 / 43.278 | | | |
| Stores | 53.919 / 49.257 | 53.912 / 50.076 | 51.641 / 54.133 | 46.728 | 51.204 | 0.91× |
| Reads and arithmetic | 78.457 / 56.479 | 84.390 / 66.362 | 72.056 / 54.561 | 55.584 | 20.647 | 2.69× |
| Low full memory | 130.071 / 103.622 | 130.724 / 109.114 | 141.522 / 117.135 | 102.179 | 67.046 | 1.52× |
| Extended full memory | 169.953 / 108.516 | 127.541 / 102.769 | 142.754 / 108.800 | | | |

The low full memory and store medians passed the live 2× TCG
threshold. Both target commands returned 2 because arithmetic and
the separate read phase still missed it. These are synthetic loops
on the ordinary PC runner. The result does not establish parity on
operating system workloads.

Silicon 38fcd85 passed 388 x86 comparisons. All 127 PC comparisons
passed with the extended read test. A subsequent four-case run also
passed with a 40-tick PIT deadline in the store test, forcing a
4,096-clock request down to 1,024 and retiring 1,023 clocks of
complete trips.

Two follow-ups remain experimental. A RAM span callback for contiguous
qwords cut read time by 9–12% in a run with 111 throttled periods but
lost 35% in one extended arithmetic pairing. Repeating at reduced load
gave changes of +8.7%, −6.6% and −6.6% for reads, with three additional
throttled periods. Raising the ordinary ceiling to 16,384 clocks with
4,096 and 1,024 fallbacks improved arithmetic in all six pairs by
3–11% but two commands failed the regression check. Stores regressed
19% in one round and low full memory regressed 33% in another despite
zero additional throttled periods. All three suites passed their 90
replay comparisons. Retain the simpler 4,096-clock path and per-word
RAM validation.

### Cathedral cold boot regression check

The [automated cold run](../tools/boot-bench/#cathedral-cold-boot)
compares OsEmu 2ba57b6 and 5fa57ff with Silicon 38fcd85 and QEMU
10.0.13 on CPU 4. Use the [archived smoke kernel](cathedral.md#linux-x86-64-kernel-replay-and-cold-timing).
The interval includes startup, firmware and the guest through COM1 EOF.
Times in seconds exclude trial 0 in each run.

| Run | TCG | Before | High CODE reads | Median vs TCG |
| --- | --- | --- | --- | ---: |
| 1 | 3.620, 3.923, 3.830 | 28.099, 29.527, 28.082 | 30.844, 27.891, 29.950 | 7.82× |
| 2 | 3.529, 3.873, 4.036 | 27.379, 28.974, 28.592 | 26.784, 30.690, 28.479 | 7.35× |

All 24 processes including warmups passed. The OsEmu captures were
byte-identical within every pair. TCG first differed at byte 119 in
the disk name. The second run restricted the guest build and other
emulators to CPUs 0 and 1. The cgroup still added 45 throttled periods,
up from 20. Median changes of +6.6% and −0.4% leave the full-boot
effect unresolved despite the earlier [firmware interval](cathedral.md#firmware-profile)
improvement. Preserve both checks when changing the execution path.

### Forward string transfers

Run [cpu-bench](../tools/cpu-bench/#forward-string-copy) from b5a1bab
with `--movs --steady`, once with `--compare` then three times with
`--target`. The control runner is 5fa57ff with Silicon 38fcd85.
The new runner resumes warm REP MOVSB spans within the earlier of
the two page boundaries. A board grant can cover up to 4,096 clocks
if timers, external inputs and interrupt lines permit it. The memory
ROM SHA-256 was
`e4afddf82d1b247a344ecf74faa6d9900330ad16cbaf118ffdaccd3dfefb1e57`.

On Linux x86-64 CPU 4, Omega 67a11e155d7, QEMU 10.0.13, the cgroup
added three throttled periods across these four commands. Times below
are milliseconds between serial markers, excluding startup and trial 0.

| 64 MiB copy | Reference trials 1–5 | OsEmu trials 1–5 | Median ratio |
| --- | --- | --- | ---: |
| Previous OsEmu | 2448.407, 2548.475, 2457.760, 2547.475, 2376.361 | 73.884, 80.053, 82.183, 106.487, 76.489 | 0.033× |
| TCG 1 | 147.682, 145.227, 142.336, 146.987, 235.433 | 83.699, 77.789, 86.241, 86.302, 78.873 | 0.57× |
| TCG 2 | 159.458, 231.345, 151.181, 154.778, 155.223 | 95.510, 93.285, 74.725, 101.300, 76.543 | 0.60× |
| TCG 3 | 146.820, 150.230, 160.345, 159.623, 237.916 | 107.848, 92.532, 79.682, 82.029, 76.149 | 0.51× |

The copy median fell 96.7%. An intermediate build restricted to
the next PIT tick took 302.619 ms against 86.104 ms for the longer
grants in a separate comparison. Both passed the 40 cpu-replay pairs
against the single-step large-page control, including a restore in
the middle of REP MOVSB. The final comparison passed the paired
gate. All three TCG commands returned 2 because arithmetic remained
outside 2× (37.943/16.238, 33.825/14.472 and 43.525/19.617 ms).
These results apply to a page-dependent synthetic transfer. Overlaps
within a granted span, debug watchpoints, cold translations and MMIO
still require ordinary execution.

A separate [Debian profile](debian.md#profile-the-next-package-retrieval)
from the partman checkpoint produced byte-identical logs, disk and
machine checkpoints. The machine SHA-256 was
`68ef010db5acc665ed82f16c1b029e5de72aa0145aaa22c46f9214e2a7790bda`.
This single pair took 16.973 and 11.563 seconds including restore and
save. The archived Cathedral GPT cold boot also matched the original
serial and exit logs, ending at 810,321,821 retired instructions in
28.997 seconds. These guest runs check correctness only.

Silicon 8a5e1ff passed 388 x86 comparisons. All 131 PC comparisons
passed, including the new cases for overlap, PIT and timestamp
accounting, and a page boundary inside a large mapping.

### Register and indexed reductions

Use the reset runner from a22bba2 with Silicon 8a5e1ff as the
baseline. The candidate with Silicon ba7b51c selects the feedback operator once per
additive loop. For indexed qword reads, the PC can lend Silicon
a read-only RAM span. Silicon folds in guest order into temporary
registers and commits only after the clock grant. Unavailable
spans still use individual peeks. The last register tail always
runs with live flags.

Run [cpu-bench](../tools/cpu-bench/) on CPU 4 with Omega 67a11e155d7
and QEMU 10.0.13 TCG. Run three rounds of `--phases`, `--long`,
`--high` with `--steady --compare`, then three with `--steady --target`
including `--movs`. Repeat separately for `--alias` and finish with
one `--copy --steady --target`. Other active emulators and compilers
shared CPUs 0 and 1. The cgroup added ten throttled periods in the
first suite and zero in the second.

Each cell reports three runs in order. Each number is the median
of trials 1–5 at 8,388,608 iterations in milliseconds, rounded after
testing. Ratios divide candidate time by TCG time within each run.
The two sets of candidate times come from separate comparisons.

| Loop | Previous | Candidate vs previous | TCG | Candidate vs TCG | Ratio |
| --- | --- | --- | --- | --- | --- |
| Arithmetic | 32.19, 33.30, 31.33 | 24.53, 23.45, 23.32 | 13.67, 13.86, 13.45 | 23.32, 24.71, 23.52 | 1.71, 1.78, 1.75 |
| Memory | 93.46, 101.37, 91.19 | 69.76, 68.51, 70.60 | 61.94, 60.61, 64.35 | 70.75, 74.98, 83.60 | 1.14, 1.24, 1.30 |
| Arithmetic high | 29.98, 31.97, 33.84 | 23.53, 35.35, 24.56 | 13.35, 14.08, 13.47 | 24.68, 24.96, 27.09 | 1.85, 1.77, 2.01 |
| Memory high | 94.89, 94.01, 94.02 | 72.67, 69.93, 70.47 | 72.93, 68.69, 63.17 | 72.73, 83.33, 70.49 | 1.00, 1.21, 1.12 |
| Arithmetic alias | 31.27, 32.03, 35.42 | 24.57, 23.61, 24.87 | 13.69, 12.94, 14.00 | 24.51, 23.19, 23.45 | 1.79, 1.79, 1.68 |
| Memory alias | 91.26, 90.68, 93.92 | 126.91, 66.34, 70.14 | 62.17, 58.86, 66.60 | 71.85, 71.87, 72.37 | 1.16, 1.22, 1.09 |
| Store | 41.07, 41.99, 41.90 | 40.82, 42.30, 48.47 | 42.85, 45.61, 41.86 | 43.74, 42.35, 43.51 | 1.02, 0.93, 1.04 |
| Load and mix | 52.99, 50.52, 49.18 | 28.60, 30.53, 31.76 | 18.83, 18.48, 19.66 | 31.13, 27.60, 28.97 | 1.65, 1.49, 1.47 |

Nine of twelve paired comparisons passed. Three exceeded the 10%
limit on one loop each (high arithmetic 2, stores 3, alias memory 1).
All three missed workloads passed in both other rounds. Fourteen of
fifteen TCG commands including MOVSB passed the 2× gate. The MOVSB
medians were 77.54, 70.72 and 70.72 ms against 141.78, 138.05 and
156.35 ms. The separate unaligned MOVUPS copy still took 494.06 ms
against 52.96 ms (9.33×). All timings exclude startup.

Before switching mappings in round one, run each standard-size
smoke command and [cpu-replay](../tools/cpu-replay/) with the
one-step control. All 130 pairs matched, including restores.
The Debian partman profile again matched the baseline log, sparse
disk and machine image. The timing gates apply only to synthetic
loops. Neither cold firmware nor a full installation qualifies yet.

All 388 Silicon x86 and 131 PC comparisons passed on Psi and native,
including the three indexed PIT cases with conventional RAM and
both directions in extended RAM.

### Ordered vector copies

Use the same Linux host, CPU, benchmark and compiler as for
[register and indexed reductions](#register-and-indexed-reductions).
The baseline is OsEmu b743a4e with Silicon ba7b51c. Run
`--copy --steady --compare` once and `--copy --steady --target`
three times. The cgroup added ten throttled periods. All four
commands passed. Each number is the median of measured trials
1–5 in milliseconds between serial markers.

| 64 MiB unaligned copy | Reference | Candidate | Ratio | Arithmetic control, reference / candidate |
| --- | ---: | ---: | ---: | ---: |
| Previous build | 465.341 | 75.479 | 0.16× | 24.152 / 24.285 |
| QEMU TCG 1 | 54.723 | 69.839 | 1.28× | 16.155 / 31.680 |
| QEMU TCG 2 | 54.406 | 65.552 | 1.20× | 16.786 / 23.710 |
| QEMU TCG 3 | 54.106 | 68.629 | 1.27× | 17.355 / 24.467 |

An earlier build that stopped at every page boundary took 104.814 ms
against 465.642 ms. The next build allows up to 256 ordered load
and store pairs, including a split vector only when both translations
are warm, physically contiguous and authorized for that access.
Each vector loads both halves before writing either. A later vector
can read data written by an earlier one. The core reconstructs the
last XMM value, executes the last pointer and counter updates with
live flags and charges the actual completed instructions.

All 40 steady copy checkpoint pairs matched the single-step control.
The standard phase, low and high replays added 90 matching pairs.
Separate steady comparisons against the previous runner passed all
three low-address runs, two high-address runs and none of the three
phase runs. Load and mix exceeded the 10% regression gate in rounds
1 and 2 (31.219 to 37.947 and 30.981 to 35.275 ms), high memory in
round 1 (79.874 to 90.433 ms), and stores in round 3 (44.627 to
54.584 ms). Separate TCG checks passed phases and low memory plus
arithmetic. High memory took 76.486 ms against 75.120 ms, but high
arithmetic missed at 29.459 ms against 13.886 ms.

Repeat the [FreeBSD pre-write test](freebsd-disk.md) with each
runner, using the same OSFC, OSAD, Disc 1 ISO and 500,000,000 steps.
All 50 progress records, the entire log, the sparse disk and the
machine checkpoint matched between b743a4e with ba7b51c and the
vector build. Against the earlier PRD repair run the log and sparse
disk matched but the machine image differed in both builds.

Repeating the three controls with the competing guests on separate
CPUs added 84 throttled periods and passed seven of nine regression
checks. Low memory in round 2 rose from 91.369 to 226.238 ms and
high arithmetic in round 3 rose from 25.112 to 28.389 ms. All three
TCG checks passed. With the two other OsEmu guests paused the
cgroup added no throttled periods. Eight of nine regression checks
passed. High memory in round 2 rose from 73.155 to 81.195 ms. The
regressions varied between repetitions. Keep tracking them.

| Reduced contention | TCG | OsEmu | Ratio |
| --- | ---: | ---: | ---: |
| Arithmetic | 12.852 | 24.804 | 1.93× |
| Memory | 68.515 | 78.487 | 1.15× |
| Arithmetic high | 13.566 | 24.891 | 1.83× |
| Memory high | 62.560 | 73.903 | 1.18× |
| Store | 48.784 | 43.995 | 0.90× |
| Load and mix | 23.008 | 34.542 | 1.50× |

Silicon e2f8f8f passed 390 x86 comparisons. The 132 PC comparisons
also passed. Tests cover incomplete spans, overlapping vectors,
missing or noncontiguous write translations, board refusal and the
final XMM and RAM contents after a page crossing.

### Retry unsuccessful loop scans periodically

Compare 8502efd with Silicon e2f8f8f against a runner with a
64-byte per-CPU retry table. A backward branch whose loop body
fails the structural scan skips the next 31 eligible attempts at
its slot. Ordinary dispatch still executes the guest instructions.
An alias or a changed loop can defer planning but cannot authorize
execution. A clock refusal after planning leaves the hint unchanged.

Repeat the [Cathedral cold boot regression check](#cathedral-cold-boot-regression-check)
twice on CPU 4 with the same toolchain and disk. The cgroup added
842 and 135 throttled periods respectively. For the repeat, pause
the other OsEmu guests and leave QEMU and the PC build on CPUs
0 and 1. All 24 processes passed, including warmups. Both OsEmu
serial captures matched in each trial. Times in seconds omit trial 0.

| Run | TCG | Previous | Retry table | Median change | Median vs TCG |
| --- | --- | --- | --- | ---: | ---: |
| 1 | 3.709, 3.761, 3.388 | 23.732, 25.722, 24.341 | 22.451, 22.181, 21.338 | −8.9% | 5.98× |
| 2 | 4.285, 3.653, 3.748 | 24.069, 25.304, 25.437 | 22.628, 23.902, 22.839 | −9.7% | 6.09× |

All six measured pairs improved. The separate
[450 million step check](cathedral.md#firmware-profile) produced
identical logs and checkpoints. The machine image SHA-256 was
`f72a5d9dd402c82b846d156b80b4061b6812d7f75a1b80b5391d5f75b50a5f71`.

Run three paired CPU checks each for phases, long, high, steady
copy and steady MOVS. A 256-byte prototype failed five of the
15 checks on a repeat. The 64-byte version passed all 15. Four
of the five separate TCG checks passed. In long mode cpu64 took
31.70 ms against 12.68 ms (2.50×), missing the target. Store64
took 44.20 ms against 50.80 ms (0.87×) and MOVS took 78.07 ms
against 149.55 ms (0.52×). All 170 checkpoint pairs across these
modes matched the single-step control, including split runs.

Silicon 08700f9 passed 391 x86 and 132 PC comparisons. The new
test changes an unsupported shift to a supported rotate while a
retry hint is active. The engine eventually constructs the new
plan and matches single-step flags, registers, RIP and retirement.

### Memory arithmetic

Use OsEmu 953432f with the [update workload](../tools/cpu-bench/#read-modify-write-throughput).
Compare Silicon 08700f9 with direct memory-destination binary
arithmetic on validated write translations. Like the interpreter,
the direct path reads and writes through the same mapping. It
excludes LOCK and commits flags only after a successful store.

Run the standard workload once and replay it against the single-step
runner. Then use `--update --steady` three times with `--compare`
and three times with `--target`. Pin the benchmark to CPU 4 and
other guests and the PC build to CPUs 0 and 1. The cgroup added
three throttled periods. Each value is the median loop time in
milliseconds for trials 1 through 5, excluding trial 0.

| Pass | Previous | Direct | TCG | Direct against TCG |
| --- | --- | --- | --- | --- |
| update64 | 1637, 1670, 1619 | 604, 582, 580 | 30.20, 32.46, 29.77 | 603, 584, 563 |
| subtract-mix64 | 55.37, 39.33, 38.61 | 37.67, 39.04, 37.44 | 18.63, 19.64, 19.70 | 34.33, 34.28, 33.92 |

All three paired checks passed. Median update time fell 64.4%.
The update pass still took 18.0–20.0× TCG and failed every target
check. The consuming pass took 1.72–1.84×. Ten checkpoint pairs
matched at and across the phase boundary. The benchmark and replay
tools passed 14 and three comparisons respectively.

Silicon 855a788 passed 392 x86 and 132 PC comparisons. The new
checks cover distinct read and write translations, a high-byte
source register, a refused direct store with a live carry and a
read-only page fault with unchanged flags and memory.

### Batched qword updates and Linux guest RAM

Repeat the [memory arithmetic](#memory-arithmetic) checks on the
same host. Silicon validates a loop with a leading unlocked qword
ADD or SUB, an independent INC or DEC counter and JNZ. The counter
may supply the operand. ADC and SBB still need incoming carry.
Only disjoint words within one writable translation qualify. The
PC must accept every byte and reserve the clocks before a run.
The final counter operation recomputes all arithmetic flags except
carry, which must come from the last update in guest order.

The first batch build processed one word per iteration. The next
processed four where possible and specialized subtract and add
reductions over contiguous input. The final build also requested
Linux transparent huge pages for guest RAM. Each cell gives the
three medians in milliseconds of the 64 MiB update pass. Each
comparison runs a fresh guest. No throttled periods were added
during any of the three six-command suites.

| Change | Previous | Candidate | TCG | Candidate against TCG |
| --- | --- | --- | --- | --- |
| Single-page batches | 721, 707, 741 | 87, 106, 100 | 32.71, 28.59, 30.49 | 80.29, 72.48, 70.60 |
| Four-word batches | 73.97, 68.68, 71.16 | 65.16, 64.99, 66.12 | 29.69, 30.81, 31.43 | 66.64, 77.39, 67.50 |
| Large-page hint | 70.98, 64.85, 65.16 | 23.72, 22.90, 22.70 | 26.28, 29.07, 26.54 | 21.16, 22.13, 20.16 |

The first two builds failed all three target checks. The last
passed all three. In those runs the update pass took 0.76–0.81×
TCG, and subtract-mix took 1.52–1.71×. The ten standard replay
pairs matched the single-step runner at each stage.

Separately, touch every 4 KiB of the 128 MiB allocation before
reset as a diagnostic. In three comparisons this moved the median
startup from 2.81 to 52.04 ms and the update pass from 66.42 to
19.68 ms. Keep demand allocation. With the large-page hint the
paired startup medians were 2.70–2.98 ms before and 2.78–3.16 ms
after. The host used Linux THP mode `madvise`. For the Cathedral
450 million step interval, sampling smaps_rollup five seconds in
showed 0 and 8 MiB of anonymous huge pages with about 73 and 79
MiB resident respectively. The serial logs and checkpoints matched
Silicon 855a788, including the same `f72a5d9d` machine image above.

Repeat the five other steady suites three times against 855a788
and once against TCG. The cgroup added three throttled periods.
All 15 paired and five TCG checks passed. The standard long, high
and phase ROMs plus steady copy and MOVS matched all 170 single-step
checkpoint pairs. Measured TCG runs below use five trials following
one warmup. These are loop timings on one Linux x86-64 host.

| Suite | Loop | TCG ms | OsEmu ms | Ratio |
| --- | --- | ---: | ---: | ---: |
| phases | store64 | 41.23 | 27.22 | 0.66× |
| phases | load-mix64 | 18.11 | 28.93 | 1.60× |
| long | cpu64 | 15.06 | 23.68 | 1.57× |
| long | memory64 | 59.23 | 56.13 | 0.95× |
| high | cpu64-high | 12.82 | 23.72 | 1.85× |
| high | memory64-high | 62.30 | 56.32 | 0.90× |
| copy | cpu64 | 13.06 | 23.29 | 1.78× |
| copy | copy64 | 51.32 | 46.03 | 0.90× |
| movs | cpu64 | 12.88 | 23.87 | 1.85× |
| movs | movs64 | 129.30 | 52.38 | 0.41× |

The image package built for Linux, Windows and macOS on x86-64
and Arm64. Runtime checks here used Linux x86-64 only. Linux may
back a sparsely touched region with more physical memory. Hosts
that decline MADV_HUGEPAGE retain their default allocation policy.

Repeat the Cathedral cold check against 855a788 with all other
guests and builds sharing CPUs 0 and 1. All 12 processes passed
and the cgroup added 11 throttled periods. After warmup the three
TCG boots took 3.503, 3.234 and 3.197 s. The previous runner took
22.163, 22.251 and 23.522 s. The combined runner took 22.041,
21.302 and 21.799 s. All three pairs improved but the median fell
only 2.0%. Cold boot still took 6.74× TCG.

Silicon ccdeadd passed 394 x86 comparisons, including forward and
backward ADD and SUB, final carry, tail words, board refusal and
a tight clock deadline. The PC integration passed 132 comparisons.
Use OsEmu 3a13cc6 with the accompanying PC update grant for the
combined results. The Debian 1 GiB guest also resumed from the
pre-change clock setup interval and used 308 MiB of anonymous
huge pages in a sample during disk discovery.

### Cached signed register multiply

The firmware profile includes 32-bit IMUL with a register source at
0xfffcd378 and 0xfffcd3d5. On a validated short decode, dispatch
two- and three-operand register IMUL directly for 32- and 64-bit
operands. Preserve the ordinary signed product and overflow rules.
Memory sources and 16-bit register merging still use normal dispatch.

Compare 7d72a42 and Silicon ccdeadd with the changed CPU using the
same CPU 4, release Omega and Cathedral media. At 450 million steps,
warm up in baseline then candidate order and run BA, AB, BA.
All eight logs and checkpoints matched the earlier firmware
interval byte for byte. Four throttled periods were added. Measured
times were 12.244, 12.926 and 12.333 seconds before and 11.295,
11.403 and 11.698 seconds after. The median fell 7.5%.

Repeat the full cold benchmark twice. Each set includes a warmup
excluded below. The PC compiler moved off CPU 2 during the first
set. The second kept the other workloads on CPUs 0 and 1 throughout.
Both sets passed with identical serial output between OsEmu builds.

| Added throttled periods | TCG s | Previous s | Candidate s | Change in median |
| ---: | --- | --- | --- | ---: |
| 270 | 3.460, 3.350, 3.507 | 22.476, 21.968, 21.670 | 25.462, 21.928, 22.246 | +1.3% |
| 25 | 3.514, 3.571, 3.364 | 21.573, 23.650, 23.115 | 20.977, 21.276, 21.530 | −8.0% |

Four of six measured pairs improved. The repeat median was 6.06×
TCG. The short interval is the more consistent result.

The same reset build passed all six x86-64 steady TCG gates on CPU 4
with five measured trials per workload. The two medians in each cell
are TCG and OsEmu in milliseconds. The copy and MOVS suites repeat
the low-address CPU control.

| Suite | First workload | Second workload |
| --- | ---: | ---: |
| phases | store 41.22 / 27.90 | load-mix 18.95 / 28.73 |
| long | CPU 13.26 / 24.08 | memory 61.79 / 58.06 |
| high | CPU 14.09 / 24.49 | memory 58.45 / 58.01 |
| copy | CPU 12.90 / 23.86 | copy 52.21 / 48.09 |
| movs | CPU 12.62 / 24.03 | MOVS 137.92 / 57.59 |
| update | update 29.92 / 23.00 | subtract-mix 18.43 / 28.88 |

Seventeen of eighteen paired comparisons passed against the previous
build. The first copy run missed the 10% gate on its CPU control
(28.00 to 31.01 ms). The next two controls improved and the actual
copy medians changed by −3.0%, −3.2% and +5.2%. Two throttled periods
were added across the suite. Replay passed five standard runs, one
phase run and one update run against the scalar control, covering 60
distinct pairs. Silicon `9277834` passed 395 x86 and 132 PC comparisons.

### Unpaged 32-bit register and indexed loops

Baseline OsEmu aa3cfae and Silicon 9277834. Use the default
`cpu_bench --compare` three times followed by three `--target` runs
and `cpu_replay`. Same Omega release, CPU 4 and TCG setup as above.
Five measured trials follow one warmup at 524,288 iterations.
The values below are medians in ms, in invocation order.

| Workload | Previous | New paired | TCG | New against TCG |
| --- | --- | --- | --- | --- |
| Register | 39.08, 38.02, 36.87 | 1.56, 1.41, 1.62 | 1.21, 1.29, 1.32 | 1.38, 1.49, 1.46 |
| Memory | 187.95, 194.08, 193.40 | 4.25, 4.12, 3.98 | 4.00, 4.38, 3.90 | 4.05, 4.08, 4.04 |

All six timing gates and 40 checkpoint pairs passed. Six throttled
periods were added. At the median of the three paired medians the
speedups were 24.4× and 46.9×. These short protected-mode ROMs
do not measure paged kernel code or complete guest boots.

The first register-only prototype needed the board to return at the
loop head instead of waiting for a PIT boundary. That made arithmetic
competitive but increased memory time from 182 to 202 ms in one run.
Silicon now also accepts one leading indexed dword access, bounded by
an ordinary RAM page supplied by the board. Both current instruction
words must match. The last register tail executes with live flags.
Interrupts, debug state, paging, segmentation and short budgets can
decline the longer grant. A refused memory block cannot run through
the register-only path.

Repeat the 100,000,003-step [Ubuntu boot loader](ubuntu-iso.md)
interval. Both builds matched the earlier log, OSFC and OSAD byte for
byte, including warmups. With redundant paired fetches the measured
baseline took 16.427, 14.812 and 18.947 s versus 18.662, 15.630 and
18.517 s. Keep decoded memory blocks out of the ordinary register
pair probe. The separate grant still revalidates both words.

| Order | Prior s | New s |
| --- | ---: | ---: |
| AB warmup | 27.865 | 15.680 |
| BA | 17.872 | 17.309 |
| AB | 18.122 | 18.393 |
| BA | 16.077 | 17.692 |

Five throttled periods were added in the repeat. The medians were
17.872 and 17.692 s. Two of the three pairs slowed, so there is no
clear boot-loader speedup.

Silicon dbffe40 passed 96 reset comparisons. All 133 PC comparisons
passed, including A20, SMP, RAM size and BAR checks for the page
grant. The PC host and reset application built with zero registered
comparisons. The ROM gates and Ubuntu replay above exercise the runner.

### Debian instruction mix and native register coverage

The [Debian sample](debian.md#long-mode-decode-availability) showed a
matching secondary decode at 2,997 of 3,045 boundaries. Reordering the
instruction fields to bring operands closer to the validation bytes
did not help. Compare 3a16410 with that experiment on CPU 4, first AB
for warmup, then BA, AB, BA. All eight profile logs, machine snapshots
and sparse disks matched with zero added throttled periods. Baseline
times including I/O were 10.886, 10.660 and 11.695 s. The experiment
took 11.541, 11.594 and 11.477 s. Discarded.

Silicon 949a4d0 adds register MOV and signed byte immediates to
[dynamic translation](../tools/dynamic-block/#register-mov-and-signed-group-1-immediates).
Two warmed 600-trip programs ran in about a tenth of their direct-entry
interpreter time. This remains a separate host with runtime compilation.

### Descending byte fills in cold firmware

Use the [Alpine boot benchmark](../tools/boot-bench/) with the same
ROM and ISO, release Omega 67a11e155d7, QEMU 10.0.13 and CPU 4.
Compare 3a16410 / dbffe40 with the PC grant and Silicon 24deb1d.
One profile to the first prompt found 73 of 316 samples in a
five-instruction fill loop. Its destination included PAM shadow RAM.
Read and write enables there are independent.

The board rechecks the current bytes, page, RAM bounds, A20, SMP
and video mapping before a bulk write. Silicon checks the zero test,
index decrement, unscaled indexed byte store, backward jump and
register aliases. At most 819 stores fit in a 4,096-step interval.
A data page boundary or earlier clock deadline can shorten a run.
The first version used eight stores per grant. Extending the grant
reduced the time for the first five million steps appreciably.
With the final build, compare separate cold starts with `--profile`
and `--save-at` as in the fixed-work recipe. Each log and OSFC matched.

| Steps | Previous s | New s |
| ---: | ---: | ---: |
| 1,000,000 | 0.507 | 0.227 |
| 3,500,003 | 0.520 | 0.300 |
| 5,000,000 | 0.646 | 0.390 |
| 10,000,000 | 1.318 | 1.061 |

The single observations include saving the machine. The full cold
benchmark below instead stops the timer at the serial prompt. Each
row uses the median and range of seven trials after one warmup.
Background guests and a compiler ran on CPUs 0 and 1.

| Added throttled periods | TCG s | Previous s | New s | Faster pairs |
| ---: | --- | --- | --- | ---: |
| 10 | 0.212 (0.165–0.347) | 2.819 (2.743–2.971) | 2.508 (2.421–2.556) | 7/7 |
| 0 | 0.191 (0.171–0.228) | 2.478 (2.361–2.595) | 2.190 (2.171–2.407) | 6/7 |

The median fell 11.0% and 11.6%, to 11.8× and 11.5× TCG.
Both OsEmu builds emitted identical bytes. QEMU differed in six
and two measured trials respectively. The repeat used 460d829 and
neither difference was cursor-only. See the serial diagnostics in
the benchmark README. The remaining hot page around 0x106000
accounted for 157 samples in the original profile.

All 98 x86 reset and 133 PC comparisons passed on Psi and native.
The PC host and reset applications built with zero registered comparisons.

### Rejected shift and memory comparison experiments

Against d4662b5 / 24deb1d, allow implicit-count 32-bit shifts
in register blocks and skip flags overwritten by nonzero shifts.
Then try combining CMP or TEST on a base-plus-disp8 RAM operand
with up to two following conditional jumps. The second build passed
100 Silicon reset comparisons, including both branch outcomes and
short grants. Each variant matched the previous log and machine bytes
at 1,000,000, 3,500,003, 5,000,000, 10,000,000, 13,999,999, 15,000,000
and 20,000,000 cold steps.

Using the same Alpine setup as above, the median seconds to prompt
after one warmup were as follows. Each round used seven pairs on CPU 4.

| Change | TCG | Previous | Candidate | Faster pairs | Added throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: |
| Shifts | 0.197 | 2.278 | 2.251 | 5/7 | 4 |
| Both | 0.199 | 2.127 | 2.292 | 1/7 | 7 |
| Both, repeat | 0.189 | 2.189 | 2.253 | 2/7 | 0 |

OsEmu serial streams agreed throughout. TCG differed in one, three
and one measured trials, respectively. No difference was cursor-only.
The small first result did not establish a repeatable benefit. The
combined implementation regressed both rounds. Neither was retained.

### Live Alpine shell and checksum

The [stock shell benchmark](../tools/boot-bench/#boot-the-stock-alpine-iso-to-a-shell)
on CPU 4 used OsEmu d4662b5, Silicon 24deb1d, Omega 67a11e155d7,
QEMU TCG 10.0.13 and the ISO above. The 256 KiB SeaBIOS SHA-256 was
`fc6d2ea888862e6b26d53fb877ab712324726eb8f44eb6baf076c64a31f1c3fb`.
All four timed runs from reset passed all nine checks. The diagnostic
TCG build also passed on CPU 2, excluded from the table. Earlier
experiments without a TCG serial log stalled at boot selection.
Use the external timeout and retain the log when diagnosing failures.

| Run in order | Shell s | 1 MiB checksum command s | Added throttled periods |
| --- | ---: | ---: | ---: |
| TCG | 23.895579 | 0.084056 | 1 |
| OsEmu | 381.868495 | 2.582747 | 979 |
| TCG | 25.567582 | 0.056108 | 110 |
| TCG | 22.838007 | 0.056566 | 104 |

These cold runs had no warmup. Other guest and compiler work ran on
different CPUs under a shared quota. The single OsEmu observation was
16.0× the TCG median to the root prompt and 45.7× for the checksum
interval. This is an initial measurement. Repeat in alternating order
before attributing smaller changes to a code revision. Profile the
restored command separately from startup and measure replay costs.

A separate protected-mode prototype joined a leading conditional
exit to the following register block. All seven fixed-work checks in
the preceding section matched. On the short 128 MiB boot benchmark
the median rose from 2.265 to 2.371 seconds over seven pairs with
242 additional throttled periods. Only two pairs improved. The
prototype was discarded.

### Multiple loads in a short x86 loop

[Restore the Alpine shell](seabios.md#replay-a-checksum-from-the-stock-live-shell)
from step `0x1b6a3be21`. With Silicon 24deb1d, 172 of 669 samples
during the 1 MiB command landed on one page in userspace. The loop
has a conditional exit, a byte load and an indexed table load. It
finishes with an exchange and a direct jump. Neither a fixed trip
count nor a single memory stream describes it.

The candidate validates up to 16 instructions against current code
bytes after a backward jump. It can reuse those decodes until a
branch leaves the sequence, a data translation misses or the grant
runs out. Only register operations and pure reads qualify. If the
first trip fails or the board declines the elapsed clocks, restore
the registers, flags, instruction pointer and retirement count.
The regular runner handles the next instruction.

The 1 MiB profile, serial output and machine image matched at step
`0x1b93a6c8c`. The OSFC SHA-256 was
`fd74d5ed656d45a2d6275f4972b86628d1209766a93aad0d3d02d92ac02bbe3b`.
Standard CPU and memory ROM replay passed against single stepping.

One CPU 4 run of each steady target suite passed against TCG 10.0.13.
The table shows candidate / TCG loop time using the medians of trials
1–5. The host added 58 throttled periods across the six invocations.
These synthetic ratios do not predict the live shell result.

| Suite | First pass | Second pass |
| --- | --- | --- |
| long | CPU 1.78× | memory 1.07× |
| high | CPU 1.75× | memory 0.89× |
| phases | store 0.52× | load-mix 1.48× |
| copy | CPU 0.98× | copy 0.78× |
| movs | CPU 1.67× | MOVS 0.38× |
| update | update 0.77× | subtract-mix 1.41× |

The reset executables used the d4662b5 PC with Omega 67a11e155d7,
comparing Silicon 24deb1d and 4dfced1. The machines had no NIC.
Pin to CPU 4. Alternate AB, BA, AB, BA, with one additional AB, BA
for 1 MiB. Exclude the first pair in each round. Times are medians
in seconds including OSFC restore. Both serial and diagnostic streams
matched in every pair. Other guests and builds shared the host quota.

| Input | Previous | Candidate | Added throttled periods |
| --- | ---: | ---: | ---: |
| 1 MiB pipe | 3.501 | 3.585 | 218 |
| 1 MiB pipe repeat | 4.270 | 4.197 | 62 |
| 8 MiB pipe | 12.837 | 12.265 | 451 |
| 8 MiB pipe repeat | 13.193 | 12.091 | 538 |
| 6,469,696 byte file | 4.569 | 3.814 | 183 |

The 1 MiB result was inconclusive. Both larger pipe runs improved
(4.5% and 8.4%). The file took 16.5% less time. Prepare it by
concatenating eight copies of `/bin/busybox` into `/tmp/bench` at the
same restored prompt. In the same shell line follow the redirection
with `&& echo FILE-$((9*8)) && cksum /tmp/bench; echo RUN-$((9*8))`.
Save at `FILE-72`, then time restores with `--steps=500000000`
and `--dialog=RUN-72`. Expect `2739676990 6469696 /tmp/bench`.

From that file marker, both builds also matched with `--profile`,
`--progress=1000000` and `--save-at=50000007`. The checksum page
accounted for 591 of 769 samples. Restore that checkpoint for
1,000,003 more steps with the same progress spacing and no profile.
At the millionth step RIP was inside the loop at `0x561c0831d0a0`.
The final OSFC matched the one-instruction PC runner byte for byte
(`00ca04cfc12ac3b026599fc120cf69c5015809557a3ec4fd6b8ad79f41385e28`).
All 397 x86 comparisons passed, including a rejected clock grant
and a load replaced by a store after warming the cache.

### Live Alpine file checksums

The [repeated file benchmark](../tools/boot-bench/#repeated-file-checksum)
uses the same eight copies of BusyBox as the restored run. The driver
prepares the file in each live guest and measures successive serial
results without saving or restoring. On CPU 4, run TCG 10.0.13 first,
then the d4662b5 PC with Silicon 4dfced1, Omega 67a11e155d7 and the
same Alpine and SeaBIOS images as the live shell test. Both passed
all 15 stages. These are seconds from one cold boot each.

| Runner | Root prompt | First checksum | Following five checksums | Median excluding first | Throttled periods added |
| --- | ---: | ---: | --- | ---: | ---: |
| TCG | 36.016281 | 0.110648 | 0.108482, 0.119544, 0.129305, 0.107635, 0.108946 | 0.108946 | 370 |
| OsEmu | 500.827034 | 3.549611 | 3.282308, 3.525002, 5.210616, 3.765431, 3.637788 | 3.637788 | 5273 |

Time to the prompt was 13.9× TCG. The median file pass took 33.4×
TCG. The host also ran builds and installers on other CPUs and
throttled through nearly every quota period. Repeat under a quieter
quota before using these absolute times to grade small changes.
The file result includes process startup and guest file reads. Use
the fixed-step profile above to distinguish time inside the checksum
loop from time in the kernel and shell.

### Rejected shift flag deferral

In the [read-only trace](#multiple-loads-in-a-short-x86-loop), omit
the flags for SHL and SHR only when the next decoded instruction is
a binary operation that overwrites them without reading carry. Keep
live flags for a cut between the two instructions and roll back the
interval on a failed read. Both file checksum checkpoints and logs
above matched, including the stop inside the loop. Use the same
restored file command with four alternating pairs per round.

| Round | 4dfced1 median s | Prototype median s | Added throttled periods |
| --- | ---: | ---: | ---: |
| 1 | 4.112 | 4.263 | 342 |
| 2 | 3.815 | 4.660 | 126 |

After excluding warmup the prototype won only one of three pairs in
each round. Discard it. Its additional test build was stopped before
completion and is excluded from the 397 comparisons for 4dfced1.

### Dependent address calculations

Use the [LEA suite](../tools/cpu-bench/#dependent-address-calculations)
with 8,388,608 iterations. On CPU 4, run the steady target check
with the e29ec60 PC and Silicon 4dfced1, then use the paired native
host with Silicon 87024d0. Both use Omega 67a11e155d7 and QEMU TCG
10.0.13. The CPU ROM SHA-256 was
`4e105d094e1b80eac292be2870d44d57c0b55473cd0c39c9f76f4aa0db4f3e34`.
All guest verdicts and rejection controls matched. The benchmark
passed 15 Omega comparisons. Times below are medians in milliseconds
over trials 1–5, excluding trial 0. Other guests shared the quota.

| Runner | TCG startup | OsEmu startup | TCG loop | OsEmu loop | OsEmu / TCG loop | Added throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Reset | 76.972 | 4.487 | 27.693 | 1215.012 | 43.87× | 1 |
| Dynamic | 96.915 | 3794.633 | 33.565 | 23.606 | 0.70× | 6 |

The reset CPU gate failed. Its memory control passed at 0.78× TCG.
The dynamic loop beat TCG in this run but compilation and validation
cost more than the entire reset run. For a short-lived guest even
the faster loop loses overall. Measure the default register plan
against the same ROM before changing the default execution tier.

### Reusing decoded address arithmetic

Repeat the [address workload](#dependent-address-calculations) on CPU 4
with the same ROM digest, compiler and TCG. Use Silicon 7d612f0 for the candidate and the e29ec60 PC for both
reset binaries. Alternate the reference and candidate using
`--lea --steady --target` for TCG and `--lea --steady --compare`
for Silicon 4dfced1. Each cell gives the median loop time in milliseconds
over trials 1–5. Compare only within a row. The earlier 1215 ms result
came from a different run.

| Runner | Round | Reference | Candidate | Candidate / reference | Memory ratio |
| --- | ---: | ---: | ---: | ---: | ---: |
| TCG | 1 | 21.739 | 25.833 | 1.19× | 0.85× |
| TCG | 2 | 14.160 | 22.638 | 1.60× | 0.90× |
| TCG | 3 | 14.844 | 20.622 | 1.39× | 0.89× |
| 4dfced1 | 1 | 616.604 | 21.105 | 0.034× | 0.85× |
| 4dfced1 | 2 | 659.027 | 21.241 | 0.032× | 0.91× |
| 4dfced1 | 3 | 633.911 | 21.045 | 0.033× | 0.78× |

The first prototype recomputed the scaled counter every iteration and
took 2.19–2.39× TCG. Advancing it by a constant increment and skipping
multiplication by one reduced the dependency chain. This path requires
no runtime compiler. The guest still checks both results and rejects a
corrupt result. The address case in the ROM is synthetic. No installer
speedup follows from this comparison.

Run [cpu-replay](../tools/cpu-replay/) against single stepping after the
LEA run, before replacing the 64-bit ROMs. All 40 pairs agreed. The
six remaining steady target checks also passed. Loop ratios to TCG
in suite order were long 1.65/0.87, high 1.40/0.89, phases 0.66/1.32,
copy 1.50/0.89, MOVS 1.77/0.40 and update 0.56/1.49. The host added
52 throttled periods across the 12 benchmarks and replay. An earlier
prototype run sharing the quota with both installers missed the CPU
threshold in copy and MOVS and the load threshold in update. Pinning
the installers away from CPU 4 and reducing concurrent CPU use helped
limit contention. These are individual passes, not stable upper bounds.

Repeat the [restored file test](#multiple-loads-in-a-short-x86-loop).
Both intermediate checkpoints and logs matched 4dfced1 byte for byte.
The cut at step `0x1bb727d84` still falls in the checksum loop. Four
alternating pairs produced the same checksum and serial output. After
warmup, median time was 3.299 s before and 3.277 s after. That difference
is smaller than the variation between runs.

Omega agreed on 398 x86, 98 reset CPU and 135 PC comparisons. The
[Debian disk replay](debian.md#first-writes-and-replay) also matched
the previous CPU across the first writes to the installation disk.

### Guarded read-only loops in Alpine

The [earlier trace](#multiple-loads-in-a-short-x86-loop) used full
arithmetic flags even inside the body of the loop. For a leading CMP
or TEST followed by JZ or JNZ, compute the zero condition directly.
Allow only register updates and pure RAM reads with no carry inputs
inside the loop. Execute the next comparison with full flags before
every observable stop. If a read fails, discard the speculative
updates and replay the trace with the ordinary operations.

Use the [restored checksum runs](seabios.md#replay-a-checksum-from-the-stock-live-shell)
and file marker described above, with the e29ec60 PC, Omega 67a11e155d7
and CPU 4. Compare to Silicon 7d612f0. Alternate the order of each pair
and exclude the first pair per round. All serial results and diagnostic
logs matched. Both intermediate file checkpoints, including the profile
and the cut inside the checksum loop, matched byte for byte.

| Input | Pairs after warmup | Previous median s | Candidate median s | Candidate wins | Added throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: |
| File 1 | 3 | 4.619 | 3.255 | 3 | 0 |
| File 2 | 3 | 3.431 | 3.250 | 3 | 0 |
| File 3 | 3 | 3.159 | 3.109 | 2 | 0 |
| 8 MiB pipe | 5 | 10.326 | 10.148 | 3 | 105 |

The first file round had unusually slow baseline runs. The pipe result
was within run-to-run variation. The prototype that still computed
flags on memory-source arithmetic had smaller gains in two file rounds
(2.941 to 2.921 s and 3.077 to 2.829 s). Its initial single-window test
failed on both engines. The final version compares with single stepping
after each returned window, including an input that crosses the last
page-contained qword after two successful speculative iterations.

One run of each steady target suite passed against TCG 10.0.13.
The 14 ratios ranged from 0.41× (MOVS) to 1.93× (long CPU), with two
throttled periods across the seven invocations. All 40 replay pairs
agreed with single stepping after the LEA suite.

Silicon 7e12dc4 passed 399 x86 and 135 PC comparisons. Run the
[stock live file check](../tools/boot-bench/#repeated-file-checksum)
on CPU 4, TCG first, then 7e12dc4, then 7d612f0. Every guest reached
all 15 markers, including all six checksum lines. The live pass column
is the median of five intervals after warmup. All times are seconds.

| Runner | Shell prompt | Live pass | Final marker | Added throttled periods |
| --- | ---: | ---: | ---: | ---: |
| TCG | 25.078 | 0.092540 | 25.891 | 119 |
| 7e12dc4 | 399.655 | 2.442621 | 419.398 | 1291 |
| 7d612f0 | 382.804 | 2.561742 | 403.400 | 11 |

The candidate reduced the median live pass by 4.65% but reached the
prompt 4.4% later and took longer overall. One boot each with different
throttling cannot establish a startup regression or improvement.
The candidate still took 15.94× TCG to reach the prompt and 26.40×
for the live pass. Next measure the cost of memory reads and per-op
dispatch on this workload. The synthetic ratios alone cannot qualify
the system for the 2× target.

### Forwarding stores to loads

The [read-after-write ROM](../tools/cpu-bench/#read-after-write)
overwrites one qword on every trip. The stored counter is loaded into
a different register before the accumulator updates. With
`--load --steady`, the CPU ROM SHA-256 was
`d652a48ef2e60208a296db2a24dbed23d40660422ba7adccabdbdf41c7ba80c8`.

On CPU 4, the 7e12dc4 reset runner took 1,234.460 ms against 24.955 ms
for TCG 10.0.13. [Native translation](../tools/dynamic-block/#guarded-loads-from-paged-ram)
with Silicon 9611554 took 5,884.707 ms against 42.416 ms for TCG.
Both passed the guest checks and missed the timing target. A single
guarded load per native call leaves the store and branch outside
the translated block.

Silicon e7a7033 handles an invariant RAM address in the default
runner. The CPU validates both read and write translations, the
code page and the counter. Only a PC clock grant excluding observers
permits the final store to stand for all the earlier writes. A changed
base, alias with the instruction page or missed translation sends
execution back to regular dispatch. All 402 x86 comparisons passed.

Build both reset runners with the same PC from OsEmu f2328b0 and
Omega 67a11e155d7. Configure `baseline` with Silicon 9611554 and
`osemu` with e7a7033. Alternate `--load --steady --target` against
TCG with `--load --steady --compare` against the baseline. Each cell
is the median time in ms for trials 1–5 at 8,388,608 iterations.
The host added 331 throttled periods over the six invocations.

| Round | TCG | Candidate vs TCG | Ratio | Previous | Candidate vs previous | Speedup |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 33.062 | 50.652 | 1.53× | 1240.735 | 27.987 | 44.3× |
| 2 | 27.704 | 27.929 | 1.01× | 1291.078 | 45.499 | 28.4× |
| 3 | 23.536 | 26.148 | 1.11× | 1175.823 | 27.657 | 42.5× |

All three TCG target runs passed both workloads. The independent
streaming memory control in the second comparison took 82.105 ms
against 68.408 ms, failing the 10% regression gate. Its other two
ratios were 1.02× and 0.93×.

For a lower-contention repeat, pin both concurrent guest installers to
CPU 0 and the benchmark to CPU 4. Repeat the comparison three times,
then the TCG target once each for load, long, high, lea, phases, copy,
movs and update. The host added one throttled period. All gates passed.
The memory control took 1.04×, 1.01× and 1.01× the baseline time.
The read-after-write loop sped up 38.7×, 34.3× and 34.6×. Against TCG
it took 26.541 ms versus 21.660 ms (1.23×). These figures apply only
to the synthetic loop.

With the current [replay tool](../tools/cpu-replay/) and the
single-step reference, all four ROMs passed, including the steady
load and streaming memory images. An older replay executable refused
the streaming memory restore. Independent captures of its 2.7 MiB
checkpoint and 5.2 MiB resumed image matched byte for byte. Rebuilding
the tool with the current 8 MiB capacity resolved the failure.

A separate experiment kept one translated page per load within a
guarded read-only loop. The Alpine file profile, cut and serial output
matched e7a7033. With the same file marker and alternating AB and BA
order, five pairs after warmup took median 2.864 s before and 2.872 s
after. Four pairs got slower. The experiment was discarded.

### Resuming read loops between timer deadlines

Silicon dd8ce9b remembers two addresses after a successful read loop.
It can resume at an instruction boundary inside that loop. The CPU
checks the translations, instruction bytes and back edge again, then
executes the remaining suffix with full flags. A refused clock grant
also rolls back the suffix. No addresses are added to OSFC.

The PC can grant more than one PIT interval when the LAPIC has
more counts remaining than requested clocks and HPET cannot reach
a comparator. Stopped timers also qualify. Advance both controllers
by the actual clocks used, excluding the first attempt already charged.
The other quiet interval conditions still apply, including DMA, input,
interrupt, CPU count and memory mapping.

Using the file marker and 8 MiB pipe from the earlier Alpine tests,
compare OsEmu 0730db2 and Silicon e7a7033 against this PC and dd8ce9b.
Pin the runners to CPU 4 with release Omega 67a11e155d7. Alternate AB
and BA starting with AB in the first round and BA in the next two.
Exclude the first pair. Each cell is the median time in seconds across
the five remaining pairs, including restore.

| Input | Previous | Candidate | Candidate wins | Throttled periods added |
| --- | ---: | ---: | ---: | ---: |
| File, round 1 | 2.750 | 2.456 | 5 | 0 |
| File, round 2 | 2.829 | 2.310 | 5 | 2 |
| Pipe | 9.085 | 8.781 | 4 | 273 |

The file median fell 10.7% and 18.3%. The smaller pipe difference
is inconclusive. All serial output and diagnostic logs matched.
Both intermediate file checkpoints, progress samples and the profile
matched. The cut inside the loop again had SHA-256
`00ca04cfc12ac3b026599fc120cf69c5015809557a3ec4fd6b8ad79f41385e28`.

All 403 CPU and 136 PC tests agreed between Psi and native. The tests
cover a declined grant after a partial trip, stale branch bytes, an
entry inside an instruction, active timer advancement and refusal at
timer deadlines. Replaying the installed [Ubuntu username](ubuntu-iso.md#verify-the-installed-ubuntu-account)
to 30 million steps also matched the earlier frame byte for byte.

The steady TCG tests used the verified runner on CPU 4. Each cell
below is the OsEmu/QEMU ratio of medians for the two ROMs in order
at 8,388,608 iterations. Both ratios must be at most 2.00.

| Suite | First run | Reduced contention |
| --- | --- | --- |
| load | 1.34 / 0.91 | 1.26 / 0.96 |
| long | 1.80 / 0.89 | 1.83 / 0.91 |
| high | 1.95 / 0.94 | 1.59 / 0.84 |
| lea | 1.57 / 0.99 | 1.39 / 1.00 |
| phases | 0.62 / 1.50 | 0.70 / 1.65 |
| copy | 2.65 / 0.65 | 1.98 / 0.90 |
| movs | 1.81 / 0.39 | 1.62 / 0.33 |
| update | 0.72 / 1.69 | 0.89 / 2.08 |

The first run incurred 108 throttled periods, including replay after
load. All 40 replay comparisons matched single stepping. Sharing a
core among background guests removed throttling in the second run.
Each run missed one timing gate. Three further rounds of update, copy
and long added three throttled periods and passed all nine gates.
The repeated copy arithmetic control took 1.30–1.78× and subtract-mix
took 1.51–1.62×. Keep the two misses in view for regression testing.

The [live file test](../tools/boot-bench/#repeated-file-checksum)
from reset on the same core reached all 15 stages on both runners.
Use stages 9 through 13 minus the preceding stage, excluding the
warmup, for the live pass median. All times below are seconds.

| Runner | Shell prompt | Live pass | Final marker | Added throttled periods |
| --- | ---: | ---: | ---: | ---: |
| QEMU TCG 10.0.13 | 23.686 | 0.075988 | 24.377 | 152 |
| a436bfa and dd8ce9b | 437.588 | 2.428200 | 457.768 | 3840 |

This is 18.47× to the shell and 31.96× per live pass. The live
pass changed by less than 1% from the earlier 2.442621 s result.
The restored speedup has yet to produce a clear gain in a cold run.
The background builds and guests throttled the two runners unequally.
Repeat both in isolation before drawing conclusions about boot time.

### Timer costs on x86 register and memory loops

Use the [running timers ROMs](../tools/cpu-bench/#running-timers)
from 32e9b78 with Silicon dd8ce9b. All 17 harness tests passed on
Psi and native. On CPU 4 the a436bfa reset runner took 38.659 ms
against TCG's 13.161 ms for arithmetic (2.94×) and 96.566 ms against
62.258 ms for memory (1.55×). Both controllers were running. A fixed
HPET limit of 1,024 clocks forced the PC to recheck timers frequently,
even with all three comparators far from the current counter.

Check the fractional phase and all three comparator distances for up
to 16,384 clocks. This covers the 4,096-clock reset grant and the
longer native firmware budget. A comparator at the endpoint disallows
that grant. The five HPET tests include a wrapping counter, nonzero
phase and a disabled comparator. All passed on Psi and native.

With release Omega 67a11e155d7, alternate `--timers --steady --compare`
against a436bfa and `--timers --steady --target` against QEMU TCG
10.0.13. Each pair shows the median milliseconds per runner at
8,388,608 iterations, after the warmup trial. The second time in each
pair is the candidate with the shared PC timer check and longer HPET
limit. CPU 4 ran all six suites and the subsequent replay with one
additional throttled period total.

| Round | Arithmetic before / after | Memory before / after | Arithmetic TCG / after | Memory TCG / after |
| --- | ---: | ---: | ---: | ---: |
| 1 | 41.584 / 27.800 | 108.429 / 62.622 | 12.779 / 24.842 | 56.704 / 52.414 |
| 2 | 36.028 / 24.757 | 91.176 / 55.090 | 12.557 / 24.222 | 62.681 / 54.225 |
| 3 | 36.736 / 23.429 | 96.470 / 59.486 | 12.333 / 24.087 | 58.141 / 54.656 |

Arithmetic time fell 31–36% and memory time fell 38–42%.
All three target runs passed at 1.93–1.95× and 0.87–0.94× TCG
respectively. Both builds passed the 40 single-step replay comparisons.
The arithmetic result has little margin and these loops do not test
delivery of a timer interrupt inside a general operating system.

### Compact operations for read-only loops

Compare Silicon dd8ce9b with 3ef3bea on the same a436bfa PC before
the HPET change. Silicon lowers the validated loop for one grant.
It can combine shifts with binary reads and narrow a result across
independent operations. A register consumed by an address or another
instruction prevents the corresponding combination. The original
clock cost, translations and RAM bounds still apply.

Repeat the restored Alpine file comparison above on CPU 4. Use six
alternating pairs with the first excluded, starting with the old
build in round 1 and the new build in round 2. Both builds matched
at the profile and the cut checkpoints, including all diagnostic logs.
The cut SHA-256 remained
`00ca04cfc12ac3b026599fc120cf69c5015809557a3ec4fd6b8ad79f41385e28`.

| Round | Previous median s | Candidate median s | Wins | Added throttled periods |
| --- | ---: | ---: | ---: | ---: |
| 1 | 2.478 | 2.238 | 5/5 | 190 |
| 2 | 2.466 | 2.143 | 5/5 | 151 |

The restored command took 9.7% and 13.1% less time. These measurements
include restore. All 404 x86 tests agreed between Psi and native. The
serialized CPU comparisons used identical TLB and cache settings for
single stepping and accelerated execution.

### Native back edges with timers and RAM

The [native host](../tools/dynamic-block/#reusing-an-invariant-ram-operand)
now reuses a RAM operand across a short conditional back edge if the
entire body preserves its address. The PC checks the current load and
code translations, exact body and branch bytes, and timer deadlines
before each call. In 1,000,003 attempts on the fixed-address ROM the
native call count fell from 165,830 to 61, with identical checkpoints.
Changing the branch to include the store still requires a new read.

Use the [paired native protocol](../tools/cpu-bench/#paired-translated-arithmetic)
with Silicon 1323c23, release Omega 67a11e155d7, QEMU TCG 10.0.13 and
the PC timer changes above. Run the three suites in order on CPU 4
in fresh private directories. One throttled period occurred during
timers. All positive and negative controls passed. Each column is a
separate median in milliseconds across trials 1–5 for 8,388,608
iterations. Total is the sum of startup and loop time in each trial
before taking the median. It includes discovery, compilation, loading
and verification for OsEmu.

| Suite | TCG loop | Native loop | Ratio | TCG total | Native total | Ratio |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| invariant | 18.352 | 6.593 | 0.36× | 54.374 | 1511.689 | 27.80× |
| timers | 12.825 | 9.131 | 0.71× | 49.915 | 1545.943 | 30.97× |
| load | 22.952 | 4494.158 | 195.80× | 108.440 | 6121.087 | 56.45× |

Two execution intervals beat TCG. None of the totals met 2×.
For the load case the [ordinary runner](#forwarding-stores-to-loads)
already batches stores to one location. Extend native admission to
cover the complete loop only when intermediate writes cannot be
observed. Separately reduce the cost of compiling a single short body.

### Native store and reload loops

With Silicon 7348f22, repeat the preceding paired native protocol in
the order shown below. The host now executes both the store and the
following reload under a single grant. The [firmware checks](../tools/dynamic-block/#guarded-stores-and-reloads)
compare RAM and CPU state after full trips, individual memory
instructions, input delivery and restore. Each new process still
compiles and verifies its own library.

| Suite | TCG loop ms | Native loop ms | Ratio | TCG total ms | Native total ms | Ratio | Throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| load 1 | 20.319 | 6.480 | 0.32× | 54.985 | 1445.090 | 26.28× | 0 |
| invariant | 20.077 | 6.590 | 0.33× | 57.051 | 1486.741 | 26.06× | 0 |
| timers | 16.194 | 9.216 | 0.57× | 57.086 | 1535.514 | 26.90× | 1 |
| load 2 | 20.829 | 6.663 | 0.32× | 60.686 | 1728.138 | 28.48× | 4 |
| load 3 | 23.328 | 7.224 | 0.31× | 61.057 | 1863.469 | 30.52× | 7 |

All five timing gates passed. The earlier 4494.158 ms load loop now
takes 6.480–7.224 ms. At 1,000,003 attempts native calls fell from
142,139 to 61. This only applies to loops with matching ordinary RAM
mappings, no outside observers and a branch that returns to the store.
Nineteen Silicon translator tests, 512 additional generated-code cases
and nine host tests passed. The direct register and PC smoke tests
also passed with the new ABI, including refusal of stale jobs and
memory operands on the register-only entry. Generated modules with
only memory rows still warn about an unused guard import.

Compilation and verification dominate the total. Preserve the cold
figures when measuring any reuse. Separately test general guest code
where stores are observable and cannot be combined.

### Trusted module reuse

With Silicon ab992bc's identity emitter, run the
[paired protocol](../tools/cpu-bench/#measuring-module-reuse) on CPU 4
using release Omega 67a11e155d7 and QEMU TCG 10.0.13. For each suite
run one fresh generation and three passes reusing the same private
jobs. Each starts a new process. As above, total is the median of
per-trial startup plus loop time in ms across five measured trials
of 8,388,608 iterations. No cgroup throttling was recorded.

| Suite | Pass | TCG loop | OsEmu loop | TCG total | OsEmu total | Total ratio |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| load | fresh | 21.043 | 6.985 | 62.321 | 1637.964 | 26.28× |
| load | reuse 1 | 22.230 | 6.922 | 58.249 | 41.752 | 0.72× |
| load | reuse 2 | 21.947 | 6.724 | 64.768 | 42.318 | 0.65× |
| load | reuse 3 | 24.928 | 6.668 | 60.315 | 40.999 | 0.68× |
| timers | fresh | 12.525 | 9.800 | 49.029 | 1509.127 | 30.78× |
| timers | reuse 1 | 12.904 | 11.010 | 48.298 | 41.572 | 0.86× |
| timers | reuse 2 | 15.577 | 10.226 | 52.354 | 40.231 | 0.77× |
| timers | reuse 3 | 15.260 | 10.469 | 61.635 | 40.987 | 0.66× |
| invariant | fresh | 18.913 | 6.831 | 60.743 | 1579.652 | 26.01× |
| invariant | reuse 1 | 18.375 | 6.677 | 54.286 | 40.204 | 0.74× |
| invariant | reuse 2 | 19.115 | 6.692 | 54.057 | 40.321 | 0.75× |
| invariant | reuse 3 | 19.791 | 6.672 | 54.807 | 41.237 | 0.75× |

All controls passed. With the compiler link removed, the load checkpoint
at 1,000,003 matched both fresh generation and single stepping. Restoring
it to 3,000,006 matched uninterrupted single stepping and the guest
finished with the expected verdict. Changed templates, generated source,
an unrelated loop, a missing library, a previous ABI and a different
current library failed with no checkpoint output. Direct and PC smoke
tests passed. Psi and native agreed on 21 translator, nine host and
18 benchmark tests.

Reuse is opt-in for trusted single-block jobs. These specialized
ROM results exclude the original compilation cost on reuse. They
do not predict performance on a general-purpose kernel.

### Fixed-address reductions in the reset runner

Silicon 04aa2f4 reuses invariant loads in guarded register reductions.
With the same e92700c PC, compare dd8ce9b to the reduction change
before merging the compact read plan. Use release Omega 67a11e155d7,
CPU 4, `--invariant --steady --compare` and the TCG 10.0.13 target.
Five measured 8,388,608-iteration trials after a warm-up gave median
loop times of 657.667 and 21.998 ms (29.90× speedup). The streaming
control took 52.736 and 49.145 ms. In the TCG pass, fixed-address
times were 17.979 and 21.539 ms (1.20×), streaming times 60.606 and
49.899 ms (0.82×). The run added 54 throttled periods.

Repeat with the integrated 04aa2f4 CPU and PC from 3d59253 using
[steady target mode](../tools/cpu-bench/). Each cell is the ratio of
OsEmu to TCG median loop times. Run the suites in this order. After
each of the first three, run [cpu-replay](../tools/cpu-replay/)
on the same ROMs against the single-step PC with the large checkpoint
reader. All 120 comparisons passed. The first pass added 206 throttled
periods including replay.

| Suite | First loop | Second loop |
| --- | ---: | ---: |
| load | 2.071× | 0.844× |
| invariant | 1.271× | 0.959× |
| timers | 1.784× | 0.872× |
| long | 2.002× | 0.958× |
| high | 1.829× | 0.990× |
| lea | 1.496× | 0.939× |
| phases | 1.075× | 1.621× |
| copy | 1.868× | 0.933× |
| movs | 1.862× | 0.404× |
| update | 0.757× | 1.594× |

Repeat load and long three times in alternation without replay, adding
63 throttled periods. Load ratios were 1.220×, 1.348× and 1.427×.
Long ratios were 1.777×, 1.849× and 1.872×. All six streaming controls
were within 0.933–0.998×. Both initial misses remain relevant to the
stability of the timing gate.

### Gate startup plus execution on module reuse

Re-run the [trusted jobs](#trusted-module-reuse) with the independent
2× limit on each of the loop and trial total medians. All 19 benchmark
tests agreed in Psi and native execution. All three suites passed on
CPU 4 with nine throttled periods. Times in milliseconds include
startup, rediscovery and verification.

| Suite | TCG total | OsEmu total | Ratio |
| --- | ---: | ---: | ---: |
| load | 57.274 | 40.305 | 0.704× |
| timers | 47.707 | 34.657 | 0.726× |
| invariant | 53.103 | 39.805 | 0.750× |

### Profile-guided read loops in the regular PC

Use [read-profile](../tools/read-profile/) with Silicon 41f8df5 and
release Omega 67a11e155d7 on Linux x86-64. The 27-byte loop in the
Alpine checksum lowers to five operations. The generated scalar code
runs in the regular scheduler, including two dependent RAM reads on
each trip. It requires an offline build. The default runner has no
guest profile. The profiled reset build took 95.975 seconds on CPU 4.

The CLI's three tests and all 23 translator tests passed in Psi and
native mode. Run all 407 x86 tests twice, once with the default profile
and once with generated code. Both passed. Additional generated probes
covered a fault after successful reads, changing the plan, a short
grant and a 13-operation register body. The CLI refused missing, odd,
malformed, oversized and extra arguments and changed back edges with
empty stdout.

Repeat the [restored Alpine file test](#multiple-loads-in-a-short-x86-loop).
After 50,000,007 steps and after restoring for another 1,000,003, both
full checkpoints and logs matched the earlier interpreter comparisons.
The cut SHA-256 remained
`00ca04cfc12ac3b026599fc120cf69c5015809557a3ec4fd6b8ad79f41385e28`.
The final serial stream included `2739676990 6469696 /tmp/bench`.

Each row gives five measured pairs after one warm-up. Alternate the
order on CPU 4. Start with the baseline in the first round and the
candidate in the second. Timings include checkpoint restore.

| Baseline | Median s | Profile median s | Wins | Added throttled periods |
| --- | ---: | ---: | ---: | ---: |
| Before the profile interface | 2.346 | 2.179 | 5/5 | 140 |
| Same revision, default profile | 1.953 | 1.880 | 5/5 | 1 |

The same-revision improvement was 3.7%. A separate prototype granted
read-only page views to the generated loop. Its checkpoints matched
but it won only three of five pairs (2.537 to 2.394 seconds, 298
throttled periods). Keep the per-access checks until the page approach
demonstrates consistent gains. The build cost exceeds the benefit for
a single checksum. Measure cold kernel and userspace paths separately.

### Alpine kernel decompression

Use the [early boot checkpoint](seabios.md#replay-kernel-decompression-from-the-live-iso)
with PC 3d59253 and Silicon 04aa2f4. At 120 million steps, 972 of the
first 1,007 long-mode samples belonged to page `0x359c000`. During
the next 50,000,007 steps the page accounted for 765 of 769 samples.
The secondary decode bank classified 549 as direct, 33 as scalar and
183 as memory. Only four were missing.

A prototype combined three successive loads from one base on the
ordinary path, checking both following instructions with a single
code word. The data fit within one translated RAM word. Both OSFC
comparisons and all logs matched. Against the default-profile build
with Silicon 41f8df5 on CPU 4, alternate six baseline/candidate pairs
starting with the baseline and exclude the first pair. Median time
fell from 1.102 to 1.087 seconds but only two of five pairs improved.
There was one throttled period. Drop the per-instruction check and
test longer spans with static load grouping.

### Compiled spans during kernel decompression

Use Silicon 96d8c0f. All 409 x86 tests passed in both the default
and generated builds on Psi and native. The same comparison passed
for 26 translator tests and four profile tool tests. Invalid input,
an unsupported trailing row and a ninth row returned status 2 with
empty output. Writing to `/dev/full` returned status 1.

Build [the seven-row profile](../tools/read-profile/README.md#compile-straight-line-spans)
with release Omega 67a11e155d7 on Linux x86-64. Six rows describe
straight-line code from the sampled page. The seventh exercises
variable shifts, adjacent loads and budget boundaries in the CPU tests.
The default PC takes no profile. Its reset build took 107.095 seconds
on CPU 4. The generated build took 104.926 seconds.

The profile recorded 1,068,068 successful calls covering 14,620,424 of
50,000,007 steps (29.2%). At 170,000,007 and again after restoring
to 171,000,010, both full OSFC images matched the
[reference hashes](seabios.md#replay-kernel-decompression-from-the-live-iso).
The extra counter line was the only difference in the sampled logs.
Both unprofiled commands exhausted the budget at the same IP with
identical diagnostics and no serial output.

Time the same replay without sampling or saving. Pin to CPU 4 and
alternate order in each of six pairs per round. Exclude the first pair.
The two runners use the same source except for the generated module.
Times include restore. Other guest and compiler jobs ran concurrently.

| First runner | Default median s | Profile median s | Profile wins | Added throttled periods during timing |
| --- | ---: | ---: | ---: | ---: |
| Default | 1.145 | 1.065 | 4/5 | 72 |
| Profile | 1.175 | 1.101 | 4/5 | 56 |

Elapsed time fell 7.0% and 6.3%. Against Silicon 41f8df5 the new
default alone produced mixed results (1.523 to 1.418 seconds and
1.463 to 1.484 seconds, 174 and 176 throttled periods). Treat that
comparison as inconclusive. An earlier version checked all seven
prefixes on every instruction and lost three of five pairs. Publish
the prefix hint once per decode and recheck the full sequence only
on a possible hit. Measure full cold boots separately before drawing
conclusions about the gap to TCG.

### Profiled cold boot and live checksums

Generate both modules in the same private tree using the
[read loop and span recipes](../tools/read-profile/). Build reset
once after installing both modules. The build took 100.988 seconds
with release Omega 67a11e155d7. Exclude build time from these results.
Use [boot_bench](../tools/boot-bench/#repeated-file-checksum) with
Alpine virt 3.22.2 x86-64, SeaBIOS and 512 MiB, first with `--file-tcg`
and then with `--file`. Pin each to CPU 4. Both cold boots passed all
15 stages. Each guest returned `2739676990 6469696 /tmp/bench` six
times. The table uses seconds and excludes the first checksum.

| Runner | Shell prompt | Five live passes | Median | Final marker | Added throttled periods |
| --- | ---: | --- | ---: | ---: | ---: |
| QEMU TCG 10.0.13 | 22.939 | 0.070475, 0.072907, 0.067806, 0.070837, 0.071465 | 0.070837 | 23.505 | 125 |
| Both profiles | 412.279 | 1.575525, 1.958684, 1.976554, 2.210035, 2.067065 | 1.976554 | 428.357 | 2151 |

The ratios were 17.97× to the shell and 27.90× per checksum, well
above the 2× target. The previous cold test measured 18.47× and
31.96×. Each result uses one boot per runner. Background work and
throttling differed, so these comparisons cannot isolate the effect
of compilation. Next measure time spent outside the decompressor and
the cost of abandoning long read loops at translation boundaries.

### Keeping a prefix after a late read miss

A private generated module on Silicon 41f8df5 returned the number
of complete iterations on a late data miss, leaving its register
results for the exact trace walker. Compare against the unchanged
generated [file checksum loop](#profile-guided-read-loops-in-the-regular-pc).
Both checkpoints matched, along with the diagnostic and serial
streams. The final output was `2739676990 6469696 /tmp/bench`.

On CPU 4, alternate six pairs and discard the first. The median fell
from 2.018 to 2.004 seconds with two wins. Reversing the starting
order gave 2.162 to 2.133 seconds with four wins. Neither round
added throttled periods. The changes of 0.7% and 1.3% were small
compared with run-to-run variation. Keep the existing all-or-nothing
read profile. The next useful measurement is the frequency and
cost of misses across a complete guest workload.

### Indexed scalar copies and two kernel placements

An experimental build on Silicon 96d8c0f added a fast path for
indexed MOV or MOVZX, a matching store, ADD, CMP and JNE. It
preserved overlapping transfers in guest order. It limited runs to
current read and write translations, page boundaries, clock grants
and ordinary RAM disjoint from the executing frame. A first version
regressed the early 50 million steps twice. The revision considered
copies after the ordinary register scan failed at a store.

Start from the [120 million step checkpoint](seabios.md#replay-kernel-decompression-from-the-live-iso).
Compare the default runner and the revision with release Omega
67a11e155d7. For the first replay advance 500,000,007 steps. To get
the second starting point restore that output and advance another
600,000,000 steps with profiling and 10 million step progress.
Time the next 280,000,007 steps from there. The same five instructions
appeared at `0x359cc40` and `0xffffffff81598140`.

For both replays the full OSFC, profile and progress matched, as did
the checkpoint and log after restoring for another 1,000,003 steps.
A separate instrumented build counted 1,091,854 grants for 26,312,890
steps early and 658,313 grants for 15,563,920 later. The average
grant covered fewer than five iterations. All 412 experimental x86
comparisons and all 136 PC comparisons passed on Psi and native.
Checkpoint comparisons also passed on all six
standard, phased and update [replay ROMs](../tools/cpu-replay/).

Pin to CPU 4. Alternate six pairs with no profiling, progress or
checkpoint output. Drop the first pair. Columns give median seconds
including restore, candidate wins and added throttled periods.

| Interval | First | Default | Candidate | Wins | Throttled |
| --- | --- | ---: | ---: | ---: | ---: |
| Early | Default | 9.775 | 9.533 | 3/5 | 565 |
| Early | Candidate | 9.336 | 9.212 | 3/5 | 2 |
| Late | Default | 9.235 | 9.197 | 3/5 | 173 |
| Late | Candidate | 9.030 | 9.557 | 1/5 | 250 |
| Late, compiler paused | Candidate | 9.555 | 9.486 | 1/5 | 0 |

Keep the default dispatch. The early gain was small and the candidate
lost four of five pairs in the last two rounds. A future implementation
should amortize dispatch over more of the surrounding code.

### Default reset runner after span support

Run [cpu-bench](../tools/cpu-bench/) from 0974924 with Silicon 96d8c0f,
release Omega 67a11e155d7 and QEMU TCG 10.0.13 on Linux x86-64 CPU 4.
The unprofiled reset executable was built during the 8cb6613 work.
Use `--target` alone for protected mode. For the remaining rows use
the named switch followed by `--steady --target`. Each suite passed
all guest verdicts and both timing checks. The values are the ratios
of OsEmu to TCG median loop times for the longer workloads, trials
1–5. They exclude process startup and the warmup. The reference and
candidate ran sequentially with other jobs on separate cores. The
host added 96 throttled periods across the run.

| Suite | First loop | Second loop |
| --- | ---: | ---: |
| Protected | 1.178 | 0.812 |
| long | 1.649 | 0.820 |
| high | 1.800 | 0.880 |
| alias | 1.706 | 0.902 |
| lea | 1.697 | 0.877 |
| invariant | 1.121 | 0.880 |
| timers | 1.520 | 0.879 |
| load | 1.170 | 0.795 |
| phases | 0.613 | 1.506 |
| update | 0.721 | 1.585 |
| copy | 1.818 | 0.943 |
| movs | 1.771 | 0.384 |

Twelve of 24 medians beat TCG. Several suites reuse control loops.
Treat these as regression checks. The [cold guest test](#profiled-cold-boot-and-live-checksums)
still shows a much larger gap.

### Sampling mixed code during Alpine startup

Use the default 8cb6613 runner with Silicon 96d8c0f and release Omega
67a11e155d7. From the [decompressor checkpoint](seabios.md#replay-kernel-decompression-from-the-live-iso)
advance 500,000,007 steps with profiling and million-step progress.
Restore and save after another 600, 400 and 550 million steps in
sequence, keeping profiling enabled and using ten million steps
between reports. Continue with the [progress timer](../tools/progress-time/)
for the three intervals below. The timer sees each progress line
through a pipe. Omit the first reading of each interval when taking
differences because it includes loading the checkpoint.

| Cumulative end step | Reports | Slowest 10M steps, s | Step at end of slowest sample | Long-mode samples | Busiest page and context, min–max |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 3,620,000,007 | 145 | 4.828 | 2,400,000,007 | 22,177 | 2,709–2,730 |
| 5,070,000,007 | 145 | 6.589 | 4,760,000,007 | 22,177 | 3,777–3,797 |
| 6,870,000,007 | 180 | 4.409 | 6,110,000,007 | 27,519 | 1,104–1,132 |

These single measurements used CPU 0 under variable host load.
Do not compare the absolute times with CPU 4 runs. The top page
was in userspace for the first two intervals. In the last interval
even the busiest kernel page accounted for only about 4% of samples.
The slowest interval ended at user RIP `0x00007f55d84f462a`.
Each RIP identifies one boundary in a long interval. Measuring
the host execution paths shared across these pages should help
separate dispatch costs from guest memory accesses.

### Paired IDE boots and paced serial input

Use the [transport comparison](../tools/boot-bench/#compare-ide-transports-on-the-live-iso)
with the same executable and media as the [profiled cold boot](#profiled-cold-boot-and-live-checksums).
The reset sources were 8cb6613 and Silicon 96d8c0f with both optional
profiles, compiled by release Omega 67a11e155d7. Run sequentially
on Linux x86-64 CPU 4 with guest and build work on other cores.
An initial TCG attempt stopped after stage 0. ISOLINUX had received
only `virt console=tty`. Discard it. With per-character echo pacing,
three successive TCG boots passed every stage. The times below use
microseconds from the CSV. Drop the first checksum from each boot.

| Runner | Shell | Five warm intervals | Median | Final marker | Added throttled periods |
| --- | ---: | --- | ---: | ---: | ---: |
| TCG 10.0.13 | 30941711 | 127158, 100325, 107102, 111484, 91708 | 107102 | 31809022 | 314 |
| TCG 10.0.13 | 29420164 | 111964, 99886, 106743, 105705, 101508 | 105705 | 30197849 | 303 |
| TCG 10.0.13 | 27927078 | 84791, 82501, 79840, 83763, 78139 | 82501 | 28592701 | 191 |
| PIIX DMA enabled | 419901330 | 2014037, 1939859, 2054324, 1982976, 1994685 | 1994685 | 438528765 | 3307 |
| PIO | 467397125 | 2001071, 1863522, 1888119, 2007771, 1955247 | 1955247 | 484974207 | 4803 |

All five runs passed 15 stages and returned `2739676990 6469696 /tmp/bench`
six times. Relative to the median TCG shell time and the median of
the three TCG checksum medians, the DMA run took 14.27× and 18.87×.
The PIO run took 15.89× and 18.50×. Neither meets the 2× objective.

The DMA run reached the shell 47.5 seconds earlier. Its full process
used 394.7 seconds of user CPU versus 383.8 for PIO. Throttling was
heavier during PIO, and the warmed file resides in guest RAM. Repeat
under comparable load and measure device transfers separately before
attributing any speedup to the controller.

### Host instruction counts for three Alpine intervals

Use [host-cost](../tools/host-cost/) at 7799239 with Callgrind 3.24.0.
Profile the default reset runner built with 8cb6613, Silicon 96d8c0f
and release Omega 67a11e155d7 on Linux x86-64. Check its text base
against the entry stub. The call at `0x561040` targets `0x401000`.
The matching sidecar accounted for all but one instruction in each
longer run. Inlined functions contribute to their caller.

Replace the cold arguments in the tool example with
`--ram=512 --load --steps=N --map-iso build/bench/alpine.iso`
and supply the checkpoint on stdin. For each input run once at N=1
and once at one plus the indicated number of steps. Both must report
budget exhaustion. Subtract the shorter run to remove startup and
restore costs. Use the [decompressor checkpoint](seabios.md#replay-kernel-decompression-from-the-live-iso),
the checkpoint at 2,170,000,007 steps in [mixed startup](#sampling-mixed-code-during-alpine-startup)
and the [file preparation marker](#multiple-loads-in-a-short-x86-loop).

| Start | Additional steps | One-step Ir | Longer Ir | Difference per step | CPU batch self Ir |
| --- | ---: | ---: | ---: | ---: | ---: |
| Decompression | 1,000,000 | 1,084,453,994 | 1,356,347,775 | 271.9 | 158,718,839 |
| Mixed startup | 2,000,000 | 1,552,443,090 | 2,778,902,356 | 613.2 | 357,813,594 |
| File ready | 15,000,000 | 1,706,238,636 | 4,809,471,374 | 206.9 | 773,791,927 |

The batch dispatcher accounted for 58%, 29% and 25% of the respective
differences. In mixed startup the page walker, decode preparation
and PC issue loop each contributed another 6% or more. The read-loop
body cost 375 million instructions in the file interval. These are
exclusive instruction counts. They do not measure cycles, stalls
or the wall time of a complete boot or checksum. In particular,
`restore_candidate` alone accounted for 1.06–1.65 billion instructions
in the one-step controls, including validation of the ISO and checkpoint.

### Page-relative fetch and runtime straight-line caching

Compare two private Silicon 96d8c0f variants with the default runner
from the [host instruction study](#host-instruction-counts-for-three-alpine-intervals).
The PC runtime in 9cb6e8a matches 8cb6613. Use release Omega
67a11e155d7. One variant computes the physical offset and secondary
index using the invariant page tag and disables static profile probes
in builds without a profile. The other learns branch successors after
four visits and caches up to 16 read-only sequences of 4–12 operations,
checking every byte, data access and clock grant on reuse.

Run the three inputs for 50,000,007 steps with `--profile`,
`--progress=1000000` and `--save-at`. Continue each for 1,000,003
steps with the same progress spacing and profiling off. All machine
images matched at both cuts. Diagnostics matched after removing the
additional span counter from the runtime prototype. The final file
checkpoint retained the single-step SHA-256. Runtime spans covered
11,632,164 steps during decompression, 970,931 during mixed startup
and 198,945 after the file preparation marker.

Time the same inputs with `--steps`, without progress, profiling or
saving. Include restore and pin to CPU 4. The first round alternated
pairs, dropping one warm-up pair. The second rotated the order of
all three runners across six permutations, dropping the first one.
Report the median of five times per runner and input in seconds. Other jobs
ran on different cores. Throttling is the increase across the row.

| Input | Steps | Default | Page-relative | Runtime cache | Throttled |
| --- | ---: | ---: | ---: | ---: | ---: |
| Decompression | 50,000,007 | 1.195 | 1.115 | — | 52 |
| Mixed | 50,000,007 | 2.701 | 2.669 | — | 111 |
| File ready | 50,000,007 | 1.430 | 1.473 | — | 51 |
| Decompression | 150,000,007 | 3.113 | 3.085 | 3.447 | 285 |
| Mixed | 150,000,007 | 10.096 | 10.233 | 10.466 | 736 |

Keep both variants experimental. The smaller page-relative changes
had inconsistent effects. The runtime cache slowed both longer tests.
An unsuccessful admission could evict a useful row. Test publishing
only completed rows and collecting reuse evidence on the branch path.

### Fault delivery, permission repair and retry

Run the [three-alias supervisor ROM](../tools/smoke-rom/#repair-and-retry-supervisor-page-faults)
and [ten-cut replay](../tools/cpu-replay/#fault-checkpoint-replay) with
release Omega 67a11e155d7. TCG 10.0.13 and the default 8cb6613 reset
runner with Silicon 96d8c0f agreed on `0R13W3AX1` and debug exit 0x10.
Both also produced `0R1!` and exit value 0x11 for the altered error code.
The negative replay stopped at the expected 14,419-step check.

The default build matched the [single-step PC control](#large-data-translations)
and the same-revision executable with both optional profiles. In each
pair the ten cold cuts and both restores across all nine intervals
agreed byte for byte. The SHA-256 of the final 128 MiB guest's OSFC was
`320c4e8f0ee6fff6f053ccf517a1d58077e863c7ad57bb34cdb86fa429d5e8eb`.
This covers synchronous supervisor faults, saved RIP, error word,
CR2, INVLPG, return and leaf accessed and dirty bits. Test user
permissions and interrupt delivery during retries separately.

The emitter test and four replay tool comparisons passed on Psi and
native. The original protected, long-mode, phased and update ROMs
also passed the replay tool with the default and profiled runners.

### User page permissions and privilege transitions

The [ring 3 ROM](../tools/smoke-rom/#retry-from-ring-3) matched QEMU
TCG 10.0.13 for the three permission faults. Both runners rejected
a truncated expected RIP at the instruction fetch. All ten
[user cuts](../tools/cpu-replay/#check-user-mode-returns) and the nine
adjacent restores on each side passed against the same single-step
and profile controls as the supervisor test. Substituting the supervisor
ROM in the user test failed at step 14379 on the CPU state check.
Two emitter and four replay tests passed in Psi and native modes.
Both supervisor and user ROMs passed on the single-step and default
builds. The six original replay workloads still passed.

### Second runtime cache experiment

Revisit the [straight-line cache](#page-relative-fetch-and-runtime-straight-line-caching).
Reuse one byte for static and runtime hints. Learn on branches and
publish only completed rows to a 16-slot FIFO. Fold the page terms
into fetch and accept immediate MOV operations. Keep the same PC,
Silicon base and compiler. The first variants passed 410 x86 and
26 translator tests for page-relative fetch and 411 x86 tests for
the runtime cache. The second runtime build's x86 test job was
interrupted by a host disconnect. Its full unit suite is unverified.

All three 50,000,007-step OSFC pairs and the 1,000,003-step restores
matched the baseline byte for byte. The new cache covered 17,688,695
steps early, 1,224,709 in mixed startup and 677,644 in the file test.
Both supervisor and ring 3 ROMs matched the reference serial streams.

Repeat the 150,000,007-step intervals on CPU 4 with alternating pairs,
discarding the first of six pairs. Values are median seconds.

| Input | Default elapsed | Cache elapsed | Default user | Cache user | Throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: |
| Decompression | 3.396 | 3.646 | 2.995 | 3.205 | 161 |
| Mixed | 10.378 | 11.809 | 9.841 | 10.912 | 792 |

The revision lost all five measured pairs on both inputs. More coverage
alone did not justify plan assembly, byte validation, local register
copies and the second dispatch loop. Keep it out of the default CPU.

### Automatic span selection during Alpine decompression

Use OsEmu 1696de2, Silicon ed78cca and release Omega 67a11e155d7.
Follow the [decompression replay](seabios.md#replay-kernel-decompression-from-the-live-iso)
from step 120,000,000. Run the first 50,000,007 steps with
`--train` in place of `--profile`. Pass the 144 retained records to
[read_profile](../tools/read-profile/README.md#learn-straight-line-spans-from-samples).
The eight-span module had SHA-256
`0860c398e7637ac403c0e2a00e11090264ea4dd9015fdf086ee2402779c5ba46`.
The default and specialized reset builds took 93.973 and 97.684
seconds respectively. All 409 x86 tests passed on Psi and native with the learned spans.
The default runner remains independent of the
trainer. This is offline compilation and requires a rebuild.

Use that same module on all three inputs. Start the second interval
from the replay's final checkpoint at 171,000,010. Use the
[mixed startup](#sampling-mixed-code-during-alpine-startup) checkpoint
at 2,170,000,007 for the third. Run each for 50,000,007 steps and
restore for another 1,000,003 steps. The default and generated builds
matched on both full machine images per input and all diagnostics
except the span counters. The training checkpoint also matched the
default. No mixed startup steps hit this profile.

| Start | Span calls | Steps covered | Default s | Compiled s | Compiled wins | Throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Training | 2,948,640 | 17,205,418 | 1.159 | 1.065 | 4/5 | 93 |
| Later decompression | 2,909,850 | 16,965,644 | 1.179 | 1.060 | 5/5 | 79 |
| Mixed startup | 0 | 0 | 3.271 | 3.192 | 2/5 | 408 |

Times include restore and 50,000,007 steps without sampling, progress
or save. Pin to CPU 4 and alternate the first runner over six pairs
starting with the default. Discard the first pair and take medians.
The timed runs matched on serial output and final diagnostics.
Elapsed time fell 8.1% on the training interval and 10.1% on later
decompression. Mixed startup had substantial contention with concurrent
jobs and no consistent win. These results cover specific intervals
and do not establish a whole-boot speedup or parity with TCG.

### Read loop exits and page reuse

Use the [learned loop](../tools/read-profile/README.md#learn-a-read-loop-from-samples)
and eight learned spans together. Compare OsEmu 7c95f22 and Silicon
ed78cca with two private builds. One changes the emitted loop to keep
the incoming registers of the first trip that fails a RAM check. The
exact walker then starts at that trip's CMP instead of repeating prior
trips. The other takes read-only page views for the initial base
registers after checking the translation and full RAM range, with the
ordinary read check outside these views.

Repeat the [Alpine file test](#multiple-loads-in-a-short-x86-loop).
Both checkpoint files and both logs agreed across the three variants.
The final SHA-256 still matched the single-step result. To repeat
four checksums from one restore, pass the following arguments in
place of the single-checksum step limit and dialog.

```bash
--steps=1500000000 \
  $'--dialog=RUN-72\nfor i in 1 2 3;do cksum /tmp/bench;done;echo END-$((8*9))\nEND-72'
```

Use release Omega 67a11e155d7 and CPU 4. Run all six permutations of
the three builds, dropping the initial baseline, exit, page triplet.
All timed outputs and diagnostics matched, with one or four copies
of `2739676990 6469696 /tmp/bench` as appropriate. Times are median
seconds including restore.

| Checksums | Baseline | Keep completed trips | Reuse pages | Added throttled periods |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 2.118 | 2.115 | 2.050 | 163 |
| 4 | 7.413 | 7.493 | 7.366 | 750 |

Neither change produced a consistent gain across workloads. Retain
the original emitter. The new CPU regression checks a denied grant
and a later indexed read fault after four complete trips, including
the exact register state before and after the fault.

### Alternate data translation slot

A private 64-entry TLB variant retained the usual primary index.
A small data translation could use the slot at primary XOR 13 when
the primary was occupied and the alternate held no instruction
translation. On a primary miss the data path also checked this slot
before the large mapping. The experiment changes TLB contents and
checkpoint validation. Keep it out of published builds.

Use the preceding baseline with both trained modules, then compare
a single checksum and 50,000,007 steps from mixed startup. Pin to
CPU 4, alternate order across six pairs, start with the default
and discard the first pair. Serial and stop diagnostics matched.
No claim of full checkpoint equivalence applies to this variant.

| Interval | Default median s | Alternate median s | Alternate wins | Added throttled periods |
| --- | ---: | ---: | ---: | ---: |
| File checksum | 2.203 | 2.260 | 2/5 | 112 |
| Mixed startup | 2.699 | 2.728 | 1/5 | 169 |

### USB and audio on the live ISO

Using OsEmu 12fa0f5, Silicon 738fc28, Omega 67a11e155d7 and QEMU
10.0.13 TCG, run the [combined device workload](../tools/boot-bench/#usb-enumeration-and-hd-audio-playback).
Pin each runner to Linux CPU 4 in turn. Other guest jobs were running
on separate CPUs under the same host quota. All ten serial stages passed
in each cold boot, including the HID character devices and ALSA drain.
Use [boot_times](../tools/boot-times/) with each TCG reference and the
same single OsEmu run. The two comparisons show reference variation.
More OsEmu runs are needed to estimate its variance.

| Runner in order | Boot to shell, s | Disk copy through ALSA drain, ms | Completion, s |
| --- | ---: | ---: | ---: |
| TCG | 34.406 | 119.963 | 36.686 |
| OsEmu | 531.205 | 328.511 | 537.214 |
| TCG | 34.268 | 126.646 | 36.640 |

The boot ratios were 15.439× and 15.501×. The probe ratios were 2.738×
and 2.594×. Both phases missed the 2× target on both comparisons.
The probe interval excludes the two-second guest sleep and includes
the disk read, executable setup and playback. It cannot isolate audio
device overhead. The two TCG runs counted 131 and 128 UHCI interrupts
on IRQ10 and 38 and 39 HDA interrupts via MSI. A separate OsEmu
[checkpoint run](../tools/boot-bench/#restore-during-playback-and-usb-input)
counted 51 and 38 on IRQ5 and IRQ7 respectively. The interrupt routes
and USB device identities differ. Verify the actual reports and
PCM digest when changing DMA or interrupt delivery.

### Comparing generated instruction bytes

Repeat the [automatic span experiment](#automatic-span-selection-during-alpine-decompression)
with OsEmu 095b734, Silicon 738fc28 and Omega 67a11e155d7. Compare
the existing full-span byte equality check with a private emitter
using constant little-endian qwords. The candidate guards the entire
page interval, peeks every eight bytes, and overlaps the last word
when the length is not divisible by eight. Both builds use the same
144 records and the same eight spans. Run each interval for 50,000,007
steps and resume for 1,000,003 more. The six OSFCs and all diagnostics,
including the compiled instruction counts, matched. All 28 translator
and seven profile tool comparisons passed.

Pin to CPU 4. Alternate the order over six pairs, exclude the first
and measure restore plus 50,000,007 steps without instrumentation.
The table shows elapsed medians in seconds. Other guests were running
on the same host quota.

| Interval | Byte equality | Qwords | Qword wins | Added throttled periods |
| --- | ---: | ---: | ---: | ---: |
| Training | 1.227 | 1.211 | 3/5 | 50 |
| Later decompression | 1.086 | 1.103 | 2/5 | 57 |
| Mixed startup | 2.836 | 2.853 | 2/5 | 163 |

Keep the byte comparison. The small training gain did not carry over
to the later decompression window. Neither profile ran a compiled
span on mixed startup.

### Register products in mixed startup

Use the [mixed Alpine interval](#sampling-mixed-code-during-alpine-startup)
at step 2,170,000,007. Collect 50,000,007 steps with `--train`,
`--progress=1000000` and `--save-at`. Pass the same 188 records to
[read_profile](../tools/read-profile/#learn-straight-line-spans-from-samples)
using Silicon 738fc28 and da2e86d. The latter handles register IMUL,
INC, DEC, NOT and NEG before a final arithmetic flag write. The
longest new row here covers 18 instructions including four products.
Keep the default unprofiled runner as a third control.

The new module SHA-256 was
`8c82cd4da86f8141df78127d0f00eda489c52ac113f67a57b0bfc471205ec0a5`.
The preceding module had SHA-256
`8c82c9760e55cc93f3ce56c923281dee159a7d84ffd1206efcf7f017cc0d14d0`.
All 29 translator and seven profile comparisons passed. All 411 x86
comparisons passed with both the default CPU and an isolated
eight-instruction test profile from Silicon’s x86-translate README.
The latter build additionally asserted exactly one span call for
the full grant and none for a deadline or modified ADD.

Use the same [50,000,007 plus 1,000,003 step protocol](seabios.md#replay-kernel-decompression-from-the-live-iso)
on that input and on its final checkpoint at 2,221,000,017. The
three runners matched on both complete checkpoints per input and
all diagnostics apart from span counters. The older profile covered
4,317,573 steps in 825,734 calls and the new one covered 5,499,877 in
783,467 calls. Neither profile ran a span in the following interval.

Use release Omega 67a11e155d7, one Linux CPU (4), the same ISO and
the reset sources from 12fa0f5. After a warm-up per build run all six
orderings on each input, with restore included and profiling, progress
and save off. Other guest jobs ran concurrently on separate CPUs.
Medians below are elapsed seconds for 50,000,007 steps.

| Input | Default | Prior profile | Expanded profile | Added throttled periods |
| --- | ---: | ---: | ---: | ---: |
| Training | 2.9085 | 2.9545 | 2.8635 | 303 |
| Following | 4.519 | 4.791 | 4.925 | 522 |

The expanded profile beat the previous one in four of six training
rounds and the default in three. The 27.4% increase in covered
instructions does not establish a repeatable throughput gain. Keep
this specialization opt-in.

### Full-word secondary decode validation

Test the default reset runner from 12fa0f5 against the same sources
at 79d160a with a private Silicon da2e86d change. For both promotions
in `cpu.batch`, save the complete fetched qword into the secondary
entry. Require a length of one through eight and exact equality of
the whole word on reuse. This trades a variable shift for extra
misses when bytes after an instruction differ. Leave primary hits,
loop checks and fetch bounds unchanged.

Use release Omega 67a11e155d7 and the [three Alpine inputs](#host-instruction-counts-for-three-alpine-intervals)
plus the later startup input at 2,221,000,017. All four pairs
matched on both checkpoints and complete logs for 50,000,007 steps
with profiling and 1,000,000-step progress followed by 1,000,003
steps with progress only. Time the first interval with profiling,
save and progress off on CPU 4. Include restore. Discard a warm-up
pair and alternate order over seven pairs beginning with the candidate.
Other guests and compression shared the CPU quota.

| Interval | Default median seconds | Full word | Full word wins | Added throttled periods |
| --- | ---: | ---: | ---: | ---: |
| Decompression | 1.639 | 1.828 | 2/7 | 269 |
| Mixed startup | 3.518 | 3.568 | 1/7 | 578 |
| File ready | 1.790 | 1.802 | 2/7 | 217 |
| Later startup | 4.827 | 4.501 | 6/7 | 442 |

Keep length-masked validation. Only later startup improved consistently
in elapsed time and its median user CPU time changed from 4.210 to
4.156 seconds. The host throttled heavily throughout the experiment.

### Signed register multiplication

Use the [IMUL reset benchmark](../tools/cpu-bench/#signed-register-products),
release Omega 67a11e155d7 and QEMU TCG 10.0.13 on Linux x86-64 CPU 4.
The default runner came from OsEmu 7e423f4 with Silicon da2e86d.
The dynamic host added Silicon 7cc8826. All 30 translator, nine
dynamic host and 20 benchmark comparisons passed. Each mode rejected
the damaged ROM and accepted the short and steady controls.
The steady CPU ROM SHA-256 was
`da4594879e5692c7f5c81b13a0e61b463a2aad2ec5b35a63b36c4e29e5803a9c`.

Times are medians of trials 1–5 in milliseconds. Sum startup and loop
per trial before taking the total median. The host ran other guests
and a build on different cores. The last row repeats the same warmed
suite with fresh processes and the same private libraries.

| Runner | TCG loop | OsEmu loop | TCG total | OsEmu total | Exit |
| --- | ---: | ---: | ---: | ---: | ---: |
| Default | 29.309 | 1,154.225 | 120.376 | 1,158.214 | 2 |
| Fresh translation | 31.328 | 27.383 | 78.675 | 2,074.693 | 0 |
| Prebuilt | 29.642 | 28.540 | 65.639 | 55.002 | 0 |
| Prebuilt repeat | 33.431 | 27.330 | 73.973 | 55.060 | 0 |

The fresh gate covers the loop only. Its median startup was
2,047.597 ms including profiling, compilation, loading and interpreter
checks. The warmed loops and totals beat TCG here. The regular runner
took 39.38× TCG for the loop. This is one synthetic dependency chain.
The host does not translate arbitrary guest startup paths.

### Counted products in the regular runner

Use the same IMUL ROM and release Omega with the regular reset
executable. Compare OsEmu 7e423f4 with Silicon da2e86d, a private
Silicon build admitting IMUL to ordinary register plans, and
Silicon 7b79247 with the product reduction documented in Silicon’s x86 README.
The reset sources were unchanged through f00d491. None of these
runners builds or loads a library during a trial. Run the three
`--imul --steady --target` suites in order and then in reverse.
The host added 345 throttled periods. Times are steady loop medians
for trials 1–5, in milliseconds.

| Run | TCG | Regular runner | Ratio |
| --- | ---: | ---: | ---: |
| Original | 28.786 | 1,197.274 | 41.59× |
| Register plan | 35.922 | 175.061 | 4.87× |
| Product reduction | 31.050 | 32.336 | 1.04× |
| Product reduction | 31.477 | 49.784 | 1.58× |
| Register plan | 29.174 | 173.639 | 5.95× |
| Original | 29.086 | 1,154.191 | 39.68× |

The reduction removed 95.7–97.3% of the original loop time in this
test. Run the [previous timing gates](../tools/cpu-bench/#timing-gates)
and IMUL on CPU 4. The first run overlapped a build and added 313
throttled periods. Invariant and update exited 2. Repeat the entire
set after the build with guest jobs on separate CPUs. The second
run added 116 throttled periods. All 13 suites exited 0. Each cell
gives the two independent ratios to TCG for the long cases.

| Suite | First run | Second run |
| --- | ---: | ---: |
| Protected | 1.037 / 1.024 | 1.195 / 1.033 |
| long | 1.806 / 1.034 | 1.591 / 0.914 |
| high | 1.584 / 0.934 | 1.818 / 0.885 |
| alias | 1.309 / 1.176 | 1.966 / 0.962 |
| lea | 1.599 / 0.954 | 1.639 / 0.952 |
| invariant | 2.174 / 0.677 | 1.223 / 0.879 |
| timers | 1.899 / 1.007 | 1.524 / 0.997 |
| load | 1.380 / 0.975 | 1.251 / 0.947 |
| phases | 0.926 / 0.819 | 0.660 / 1.385 |
| update | 0.616 / 2.643 | 0.769 / 1.362 |
| copy | 0.824 / 0.682 | 1.761 / 0.920 |
| movs | 1.573 / 0.556 | 1.830 / 0.382 |
| imul | 0.973 / 0.855 | 1.029 / 0.939 |

All 411 x86 comparisons passed. The [replay suite](../tools/cpu-replay/)
matched the original runner at every cut and continuation on four
ROMs. Use the steady IMUL CPU ROM and standard memory control. The
steady memory control failed the 8 MiB comparison tool limit.
Both checkpoints and full diagnostics also matched across the four
[restored Alpine intervals](#full-word-secondary-decode-validation).
Those comparisons check state only. No real-guest speedup was measured.

### Direct native translation at reset

Silicon cf799f9 emits a fixed set of x86-64 register operations in Omega.
The Linux [dynamic host](../tools/dynamic-block/#direct-native-register-translation)
checks the projection against the byte-fetch interpreter. The host
publishes an anonymous page once, executes under the existing PC
clock and memory guards and releases the page. No compiler process
or shared library is needed on the timed path.

Run the [paired benchmark](../tools/cpu-bench/#direct-native-translation)
on CPU 4 with release Omega 67a11e155d7 and QEMU 10.0.13 TCG. The
first host build used cf799f9 and the original direct emitter.
Run in table order, discarding trial zero and the short controls
from the timings. Take the median of trials 1–5 in milliseconds.
Sum startup and loop within each trial before taking the total
median. Other guests and a compiler ran on separate cores. The
host added 102 throttled periods. Each trial used a fresh process.

| Placement or device | TCG loop | Direct loop | TCG total | Direct total |
| --- | ---: | ---: | ---: | ---: |
| Identity | 14.729 | 9.223 | 107.101 | 18.625 |
| High | 14.755 | 8.696 | 69.664 | 15.286 |
| Alias | 24.589 | 9.931 | 110.029 | 19.762 |
| Timers | 35.985 | 16.899 | 123.300 | 41.617 |
| Timers | 13.292 | 9.140 | 72.255 | 16.196 |
| Alias | 16.600 | 9.050 | 68.183 | 16.299 |
| High | 13.324 | 8.617 | 61.287 | 16.010 |
| Identity | 20.636 | 8.446 | 74.525 | 15.189 |

All eight gates passed, including negative controls. These placements
use the same synthetic arithmetic body. They do not measure OS boot.
At step 1,000,003 the identity run had promoted at 5,014 and issued
994,986 native steps in 61 calls. Compare the full OSFC for each ROM
at steps 1,000,003 through 1,000,008 inclusive against the regular
reset runner with Silicon 7b79247. Use 64 MiB RAM and schedule
`5000:serial:71` on both hosts. All 24 pairs matched. Restore the
last output for each ROM in the regular runner for another 2,000,003
steps. All four matched a continuous run through 3,000,011.

Repeat with Silicon c8d2111, adding MOVZX and signed multiplication
to the emitter. The direct host's `--jit-check` passed all 281 cases
(274 admitted and seven refusals). The 11 dynamic host and 20 CPU
benchmark comparisons agreed on Psi and native. Run five suites
and then reverse the order. The host added 38 throttled periods.

| Placement or body | TCG loop | Direct loop | TCG total | Direct total |
| --- | ---: | ---: | ---: | ---: |
| Identity | 14.986 | 8.635 | 71.443 | 15.749 |
| High | 14.275 | 8.767 | 48.544 | 16.045 |
| Alias | 13.876 | 8.094 | 58.184 | 15.444 |
| Timers | 12.525 | 8.324 | 45.991 | 15.052 |
| IMUL | 26.680 | 26.084 | 62.214 | 33.786 |
| IMUL | 26.605 | 26.099 | 61.518 | 34.671 |
| Timers | 12.825 | 8.646 | 45.566 | 15.655 |
| Alias | 13.422 | 8.940 | 52.880 | 16.753 |
| High | 17.316 | 9.559 | 71.740 | 17.219 |
| Identity | 13.855 | 8.392 | 48.275 | 15.512 |

All ten gates passed. The two IMUL loop differences were only
1.9–2.2%. The larger improvement was at startup. The medians for
discovery, translation, validation and launch through the first
serial byte were 7.003 and 6.763 ms. The earlier fresh compiler path
took 2,047.597 ms on a different run. All 30 additional OSFC pairs
and five continuations matched. Use the same cuts and RAM as above.
The next target is native execution of ordinary guest RAM reads
with exact exits at translation and device boundaries.

### Debian kernel configuration spans

Restore the [Debian installer](debian.md) at step 347,360,000,000
with 1,024 MiB RAM, the matching external disk and the mapped
13.8.0 netinst ISO. Use OsEmu f00d491, Silicon 7b79247 and release
Omega 67a11e155d7. Sample 100,000,007 steps using `--train`.
Three code pages in one context accounted for 1,283 of 1,536 samples.
Use the [profile tool](../tools/read-profile/) on the 363 records.
It selected eight spans. The loop selector declined this input.
The generated span module had SHA-256
`f559cb330ed07067e6a0aed923ed372aee781aebf573b595807b1593b4c005c1`.

Compare default A with profiled B, built from the same runtime
sources in a private archive. Save after 100,000,007 steps with
`--profile --progress=1000000`. Restore A's output on both runners
and repeat for another 100,000,007 steps. Both pairs matched on
the full OSFC, OSAD and logs after excluding the compiled span
counter. B executed 12,547,899 steps in 3,365,932 calls on the
training interval and 12,258,234 in 3,287,907 calls on the next one.

Repeat from each start with `--steps=100000007 --progress=1000000`,
no profiling or output checkpoint. Pin each process and the live
[observer](../tools/progress-time/) to CPU 4. Compare all progress
records against the saved runs and the serial and diagnostic streams
within each pair. All matched. Subtract the first timestamp from the
last for 99 million steps excluding restore. Discard one AB warm-up
and alternate BA and AB for five pairs. Other guests and builds
added contention. The host registered 3,119 throttled periods.

| Interval | A median seconds | B median seconds | B wins | Paired B/A range |
| --- | ---: | ---: | ---: | ---: |
| Training | 3.671 | 3.245 | 3/5 | 0.77–1.09 |
| Following | 3.947 | 3.919 | 3/5 | 0.96–1.15 |

The median fell 11.6% on the training interval and only 0.7% on
the following one. Keep the profile optional. Similar numbers of
accelerated steps did not predict repeatable savings.

### Native reads in the Alpine checksum loop

Use Silicon 9bc184d, release Omega 67a11e155d7 and the
[restored PC host](../tools/dynamic-block/#native-read-loops-from-a-restored-pc).
Restore the 512 MiB live Alpine checkpoint at the file marker,
step `0x1b8684aba`. The first eligible body learned by the host
occupied 27 bytes. No training file or guest address was supplied.

In the first prototype a 50,000,007-step run completed 35,577,740
steps natively in 142,847 successful calls including the initial check.
Another run verified 35,577,795 steps individually. The OSFC matched
the regular reset runner with Silicon 7b79247. After a further
1,000,003 steps all matched the earlier single-step result
`00ca04cfc12ac3b026599fc120cf69c5015809557a3ec4fd6b8ad79f41385e28`.

The first version copied two full pages even for short deadlines.
Require at least 1,024 quiet clocks before attempting alignment or
translation. That lowered successful calls to 29,122 including the
first 88 checked steps. The native path executed 29,459,221 more
steps. A private variant used two separate read-only RAM pointers,
reducing available host registers from eight to seven. Its output
and continuation also matched.

Pin both processes to CPU 4, alternate order starting with the
baseline and discard one warm-up pair. Take the median of the next
five runs per mode. Compare every checkpoint against the regular
runner. Times in seconds cover the host execution interval.
Other guests and builds were active. The initial three comparisons
use the ordinary PC in the same executable as baseline.

| Steps | Variant | Baseline | Variant time | Wins | Throttled periods |
| ---: | --- | ---: | ---: | ---: | ---: |
| 50,000,007 | All grants | 1.193 | 1.344 | 1/5 | 353 |
| 50,000,007 | Quiet grants | 1.256 | 1.191 | 4/5 | 369 |
| 50,000,007 | Separate pointers | 0.965 | 0.904 | 4/5 | 145 |
| 50,000,007 | Pointers vs quiet copies | 0.933 | 0.951 | 2/5 | 141 |
| 100,000,007 | Quiet grants | 2.457 | 2.447 | 3/5 | 219 |

Keep the page copies in this opt-in host. Separate pointers did not
win a direct comparison. The 5.2% median saving at 50 million steps
narrowed to 0.4% in the longer test, which included the full checksum
and the return to the shell. That run reported 55,006,644 native steps.
The checksum was `2739676990 6469696 /tmp/bench` on every trial.
Process medians including restore and output were 3.689 seconds
for the ordinary path and 3.752 seconds with translation.
Repeat 50,000,007 steps from decompression, mixed startup and its
later checkpoint. Neither path issued native steps on these three
controls. All six OSFCs matched the regular runner.

The final build passed 12 native/Psi comparisons and all 281 register
and nine read checks. The verification mode single-stepped 29,459,309
proposed steps in the shorter checksum interval. Both modes reproduced
the reference snapshots and continuation above. Zero steps, a surplus
argument, empty media, an ISO as checkpoint and a mismatched image
all failed with empty stdout. The five steady JIT suites from
[direct native translation](#direct-native-translation-at-reset)
each passed again in one run with 17 additional throttled periods.

### Live Alpine X11 replay

Use the [application disc and focused terminal](alpine-x11.md)
with release Omega 67a11e155d7. On CPU 4 the two-stage
[`cpu_replay --x11`](../tools/cpu-replay/#x11-desktop) passed in
52.339 seconds with other guests active. The ten launches include
checkpoint I/O, ISO validation and two frames. This is a correctness
test. The reset executable SHA-256 values were
`de4bb40c459da08b27a7c4b043d9f167e8b2cd66b52496c2950bf8969ebc6684`
and `581d79b26f4d90904328370f139383db547f0d54d330d12ddaf3d0949ed3672c`.
The four original ROMs also passed on that pair. Substituting the
post-drag frame for the terminal response failed at `quick.ppm`
with status 1. Compare presentation latency against TCG next.

### REP MOVSD in the live desktop

Use the [two shorter mouse movements](alpine-x11.md#compare-the-desktop-against-qemu-tcg)
from the focused terminal response. Start at `quick.osfc`. Use
`--save-at` with the same 95,000,000-step plan in place of `--frame`,
plus `--progress=1000000`. Release Omega 67a11e155d7, OsEmu 5e147e5
and Silicon 9bc184d are the source baselines. The comparison runner
used the unchanged reset path with Silicon 7b79247.

One baseline run with `--profile` sampled 1,456 step boundaries.
Two REP MOVSB sites accounted for at least 269 samples and one kernel
REP MOVSD site for at least 93 across three address spaces. At step
12,000,000 the latter still had 263 dwords to copy. The candidate
admits disjoint forward copies from ordinary RAM into RAM or the
linear PCI framebuffer. It charges time per dword, stops before an
element crossing either page boundary and consults live PCI routing.

Pin each reset process to CPU 4. Run AB, BA, AB, BA, AB, BA with
the earlier build as A and discard the first pair. Wall time includes
process launch, restore, ISO checking and writing a roughly 200 MiB
OSFC to tmpfs. Builds and guests were active. The host registered
1,639 throttled periods. Each cell is in seconds.

| Pair | Earlier wall | Candidate wall | Earlier user | Candidate user |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 14.192 | 12.815 | 9.457 | 8.547 |
| 2 | 13.074 | 11.626 | 9.173 | 8.122 |
| 3 | 13.916 | 11.783 | 9.378 | 8.213 |
| 4 | 13.550 | 12.578 | 9.457 | 8.250 |
| 5 | 14.255 | 12.940 | 9.559 | 8.732 |
| Median | 13.916 | 12.578 | 9.457 | 8.250 |

Median elapsed time fell 9.6% and user time fell 12.8%. Every run
including warm-up matched the 95 progress samples and complete OSFC.
The [single-step control](#large-data-translations) also matched,
with checkpoint SHA-256
`98e0ea52413af3f521351afb18b1d70a121dd7407ccddecf4e5a4b706de97bda`.
The TCG comparison above is visual. It gives no timing ratio.

Silicon a4ce3b3 passed 412 native/Psi comparisons. All 145 PC tests
passed, including live BAR changes, unaligned boundaries, overlap
and retirement checks. The candidate repeated both X11 replay
stages and the four original CPU ROMs against the previous runner.

### Default Alpine boot between two TCG runs

Build the reset executable from OsEmu 6b2d55c and Silicon a4ce3b3
with release Omega 67a11e155d7, leaving the read and span profiles
empty. Use the [IDE workload](../tools/boot-bench/#compare-ide-transports-on-the-live-iso)
on the stock Alpine 3.22.2 ISO. Pin the runner to Linux CPU 4.
Run `--file-tcg`, `--file-dma`, then `--file-tcg` again, saving a
separate CSV for each. All three cold boots returned success at
stage 14 after six checksums of `2739676990 6469696 /tmp/bench`.
Times are microseconds. Each row excludes the first checksum from
the five intervals and their median.

| Runner | Shell | Five warm intervals | Median | Final marker | Added throttled periods |
| --- | ---: | --- | ---: | ---: | ---: |
| TCG 10.0.13 | 22907522 | 74428, 77932, 74565, 156931, 64259 | 74565 | 23697355 | 89 |
| OsEmu with DMA | 434093337 | 2253981, 2037218, 2151330, 2003417, 2406125 | 2151330 | 453474639 | 3876 |
| TCG 10.0.13 | 28719059 | 100088, 94147, 93945, 89865, 94411 | 94147 | 29512161 | 294 |

[boot_times](../tools/boot-times/) with `--file` returned 1 against
each TCG reference. Shell ratios were 18.950× and 15.115×. Warm file
ratios were 28.852× and 22.851×. Using the arithmetic midpoint of
each pair of reference values gives 16.82× and 25.50×. Both phases
miss the 2× target even against the slower TCG run.

Other guests and compilers shared the host quota. The TCG processes
used 22.279 and 22.330 seconds of user CPU despite different wall
times. OsEmu used 379.209 seconds. One candidate run cannot estimate
its variance. The [earlier DMA result](#paired-ide-boots-and-paced-serial-input)
used both optional profiles and different sources. These measurements
do not isolate the effect of any single change.

### Accessed entries in the x86 page walker

Use OsEmu 6b2d55c, release Omega 67a11e155d7 and the default reset
runner with Silicon a4ce3b3 and bc073aa. The latter computes common
reserved bits once per PAE or long-mode translation and continues
directly when the entry needs no accessed or dirty bit write.
The existing fault priority, supervisor bus access and wait-cycle
tests passed as part of 412 x86 native and Psi comparisons.

Repeat the [mixed startup instruction count](#host-instruction-counts-for-three-alpine-intervals)
at 2,000,001 steps using Callgrind. Total host instructions including
restore fell from 2,778,967,355 to 2,764,516,979. Both restores cost
1,504,096,110 instructions in `restore_candidate` alone. Exclusive
instructions in `paging.omg::walk` fell from 78,927,520 to 64,100,712
(18.8%). The separate 28,105,662 in `decode.omg::accept` were identical.
Inspect the declaration path as well as the symbol name.

Run each of the three inputs above for 50,000,007 steps with
`--progress=1000000` and `--save-at`, then restore and save again
after 1,000,003 steps. Each pair of complete OSFCs and logs matched.
Time the initial interval separately with `--steps=50000007`, no
progress and no save. Alternate first runner across six pairs on
CPU 4, starting with a4ce3b3. Discard the first pair. Times are
medians in seconds including restore. All timed serial and exit
diagnostics matched.

| Interval | Prior elapsed | New elapsed | Prior user | New user | Elapsed wins | Throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Mixed startup | 3.663 | 3.316 | 2.678 | 2.517 | 3/5 | 525 |
| File ready | 1.907 | 1.733 | 1.295 | 1.206 | 3/5 | 314 |
| Decompression | 1.518 | 1.399 | 1.144 | 1.034 | 3/5 | 232 |

Guest runs and compiler jobs shared the CPU quota. Even decompression,
with little page-walk work, showed a large timing change. Rely on the
instruction count for evidence of less work in the walker. These
timings do not establish a whole-guest speedup.

### Forward branches and approaching native read loops

Two private variants passed their checkpoint checks but failed to
improve consistently. Neither is enabled. Use release Omega
67a11e155d7 and pin to CPU 4 with other guests and builds active.

The first variant paired cached wide binary operations with a short
forward conditional branch when both fit the freshly fetched qword.
It reserved a clock for the additional instruction and left backward
branches to loop detection. With OsEmu 6b2d55c and Silicon a4ce3b3
repeat the [page walker protocol](#accessed-entries-in-the-x86-page-walker).
All six OSFC pairs and progress sequences matched.

| Interval | Prior elapsed s | Paired elapsed s | Paired wins | Added throttled periods |
| --- | ---: | ---: | ---: | ---: |
| Mixed startup | 3.889 | 3.911 | 3/5 | 506 |
| File ready | 2.266 | 2.191 | 3/5 | 362 |
| Decompression | 1.693 | 2.249 | 0/5 | 293 |

The second variant kept a table of remaining instruction counts
for the [native read loop](#native-reads-in-the-alpine-checksum-loop).
On an interior hit the regular PC could issue up to that many steps
instead of one. Only a guarded head could enter native code.
Compare the earlier 5754934 host on Silicon 7b79247 with this variant
on 6b2d55c and a4ce3b3, plus the ordinary cached PC in the variant.
The builds also differ in MOVSD support. Run all six permutations
in the order ABC, BCA, CAB, ACB, BAC, CBA and drop the first triplet.
The medians below cover the execution interval in seconds.

| Steps | A prior native | B adjusted native | C cached | Added throttled periods |
| ---: | ---: | ---: | ---: | ---: |
| 50,000,007 | 1.206 | 1.185 | 1.199 | 533 |
| 100,000,007 | 2.828 | 2.984 | 3.132 | 919 |

Both native modes retired 55,006,644 steps natively on the longer
run. The new host passed the 281 register and nine read checks.
Its separate verification runs checked 29,459,309 and 55,006,732
steps individually. All timed and verification images matched the
ordinary reset runner on Silicon bc073aa at both cuts.

### Larger decode bank in the reset runner

Compare the [page walker](#accessed-entries-in-the-x86-page-walker)
build (OsEmu 6b2d55c with Silicon bc073aa) to the same runner with
Silicon a78b59b, requesting `LARGE_BANK` in place of `EXTRA` and
using the corresponding index for profiling. The CPU uses 18 index
bits when given 262,144 entries and 16 for smaller slices. The
desktop, Linux and dynamic-block applications still request 65,536
entries. Each hit still requires a match against live bytes. The
secondary cache stays outside the checkpoint.

With release Omega 67a11e155d7 on Linux x86-64, repeat the same
three 50,000,007-step restores and 1,000,003-step continuations.
Repeat mixed startup with an initial 150,000,007 steps too. All
eight pairs of complete checkpoints and logs matched. The mixed
Callgrind run at 2,000,001 steps including restore went from
2,764,516,979 to 2,628,600,728 host instructions. Exclusive
`decode.omg::prepare` fell from 77,305,866 to 44,245,336 and
`code_cache.omg::validate` from 58,003,765 to 34,828,681.

A fixed 18-bit prototype took 9.944 s against 11.156 s over the
longer interval (5/5 wins). In separate runs on CPU 2 sampling
Linux VmHWM once per second, the highest readings were 331,268 KiB
for the original and 348,296 KiB for the prototype, up 16.6 MiB.
The prototype could lose coverage with a smaller caller-owned bank.
Repeat timings with capacity selection, CPU 4, six alternating
pairs starting with the smaller bank. Discard the first pair.
The following medians include restore without progress or save.

| Interval | Steps | Small s | Large s | Small user s | Large user s | Large elapsed wins | Throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| File ready | 50,000,007 | 2.001 | 2.064 | 1.320 | 1.315 | 2/5 | 306 |
| Decompression | 50,000,007 | 1.536 | 1.616 | 1.139 | 1.177 | 1/5 | 224 |
| Mixed startup | 150,000,007 | 12.817 | 12.123 | 9.976 | 9.277 | 4/5 | 1,728 |

Repeat the [cold Alpine comparison](#default-alpine-boot-between-two-tcg-runs)
in the order below on CPU 4. Both OsEmu runs used PIIX DMA. All
four processes reached stage 14 and returned success after the six
expected checksum lines. Use stage 2 for shell time and the median
of the five warm differences for the file. User CPU covers the whole
process. Builds and other guests shared the quota.

| Runner | Shell s | Warm file ms | Final marker s | User CPU s | Added throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: |
| QEMU 10.0.13 TCG | 29.399702 | 97.997 | 30.164510 | 23.138 | 302 |
| Small | 456.483725 | 2113.440 | 475.033554 | 377.012 | 4,722 |
| Large | 417.466346 | 1887.963 | 434.260769 | 345.109 | 4,282 |
| QEMU 10.0.13 TCG | 26.329709 | 115.768 | 27.252477 | 15.297 | 274 |

The longer startup and cold boot favor the larger bank despite
the cost in decompression. In this single cold pair shell time fell
8.5%, warm checksum time fell 10.7% and user CPU fell 8.5%. Treat
these as observations under load. Against the two TCG runs
`boot_times --file` reported 14.200× and 15.855× to the shell and
19.266× and 16.308× on warm checksums. The ratios against the
midpoints are 14.98× and 17.66×. All four target comparisons missed.

### Larger bank regression checks

With OsEmu f3f413c and Silicon a78b59b all 413 Silicon x86 comparisons
passed on Psi and native. The reset application itself registered
zero comparisons. The [X11 replay](alpine-x11.md) matched terminal
and dragged window pixels across restores. All four CPU replay ROMs
passed against the smaller bank. The [Debian installer](debian.md)
advanced to 98% of base installation and the new runner matched 15
progress samples from its earlier kernel configuration stage.

Run [cpu-bench](../tools/cpu-bench/) with release Omega 67a11e155d7
and QEMU 10.0.13 TCG on CPU 4. Start with protected mode using
`--target`, then each named mode with `--steady --target`. Discard
trial zero and divide the median OsEmu loop time by the median TCG
loop time for trials 1–5. There were 118 additional throttled periods
in the first pass. Smaller ratios are better.

| Mode in order | First loop | Second loop |
| --- | ---: | ---: |
| Protected | 1.236 | 1.113 |
| long | 2.017 | 1.041 |
| invariant | 1.164 | 0.889 |
| timers | 1.816 | 0.958 |
| high | 1.796 | 0.980 |
| imul | 0.970 | 1.004 |
| lea | 1.413 | 0.834 |
| load | 1.418 | 1.009 |
| alias | 1.901 | 0.836 |
| copy | 1.840 | 0.942 |
| movs | 1.806 | 0.299 |
| phases | 0.628 | 1.564 |
| update | 0.822 | 1.715 |

All guest verdicts passed. Only `--long` missed the timing gate.
Two immediate repeats of that suite produced 2.126 and 1.406 for
arithmetic, 0.924 and 1.006 for memory. Retain both failures.

### Deferring register reduction masks

Use OsEmu f3f413c and Silicon a78b59b versus 0e8512b with release
Omega 67a11e155d7. The new fold masks before rotation, then truncates
the two results only on the final trip. All 413 x86 comparisons passed
including new 32-bit ROL and ROR cases with feedback and dirty high bits.

Run [cpu-bench](../tools/cpu-bench/) in the mode order below, repeating
`--steady --compare` followed by `--steady --target` three times per
mode on CPU 4. Each number is a ratio of trial 1–5 median loop times.
A first pass under load added 536 throttled periods. Three of 12 A/B
runs failed the 10% regression check. Long arithmetic hit 2.130× TCG
on the third run, the only miss in that set of TCG comparisons.

Repeat after compilation and checkpoint compression. Two guests
were running on other cores. The cgroup added zero throttled periods.

| Mode | Arithmetic vs prior | Arithmetic vs TCG 10.0.13 | Memory vs prior | Memory vs TCG |
| --- | --- | --- | --- | --- |
| long | 0.880, 0.835, 0.871 | 1.541, 1.424, 1.445 | 0.995, 0.924, 0.893 | 0.968, 0.908, 0.926 |
| invariant | 0.817, 0.866, 0.821 | 1.027, 1.034, 0.948 | 1.036, 0.994, 1.013 | 0.959, 0.960, 0.944 |
| high | 0.882, 0.877, 0.849 | 1.487, 1.644, 1.501 | 0.964, 1.147, 0.944 | 0.992, 0.992, 0.973 |
| timers | 0.845, 0.946, 0.804 | 1.567, 1.562, 1.494 | 1.003, 1.003, 0.975 | 0.969, 0.973, 0.967 |

All 12 arithmetic comparisons improved. The second high-address
memory comparison failed the regression gate. The other two improved.
All 12 TCG runs passed. Repeat the full [larger bank suite](#larger-bank-regression-checks)
once with the new build. All 26 loop gates passed with 28 additional
throttled periods. Each row shows the two loop ratios against TCG.

| Mode | First loop | Second loop |
| --- | ---: | ---: |
| Protected | 0.952 | 1.036 |
| long | 1.629 | 0.986 |
| invariant | 1.046 | 0.981 |
| timers | 1.615 | 0.942 |
| high | 1.501 | 0.962 |
| imul | 0.996 | 0.959 |
| lea | 1.531 | 0.944 |
| load | 1.089 | 0.967 |
| alias | 1.477 | 0.931 |
| copy | 1.332 | 0.943 |
| movs | 1.511 | 0.388 |
| phases | 0.682 | 1.564 |
| update | 0.769 | 1.589 |

The suites reuse controls. These are synthetic loop results only.
The earlier cold boot measurement used Silicon a78b59b.

### Grouping hot fields in decoded instructions

A private Silicon 0e8512b layout variant put dispatch, the span hint,
opcode, source, destination, operation, flags-only selector, width and
RAM selector first in `decode.Instruction`. Immediate, displacement,
form and common addressing fields followed, with incremental decode
and most prefixes last. Keep the original field order in production.

Use release Omega 67a11e155d7 and the reset runtime from f3f413c.
Repeat the [page walker comparisons](#accessed-entries-in-the-x86-page-walker)
at 50,000,007 and another 1,000,003 steps. All six complete images
and logs matched the recorded reference. For timing, alternate six
pairs on CPU 4 with the original first, excluding pair zero from
medians and wins. Run mixed startup for 150,000,007 steps, then
decompression and file preparation for 50,000,007 each. Include
restore and omit save and progress. Timed serial and exit logs
matched. Three other guests shared the quota.

| Interval | Original s | Grouped s | Original user s | Grouped user s | Grouped elapsed wins | Added throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Mixed startup | 10.195 | 10.573 | 9.811 | 10.089 | 1/5 | 655 |
| Decompression | 1.443 | 1.271 | 1.279 | 1.136 | 4/5 | 58 |
| File ready | 1.541 | 1.647 | 1.248 | 1.247 | 1/5 | 83 |

Decompression improved 11.9% but mixed startup regressed 3.7%.
File elapsed time rose 6.9% with almost unchanged median user time.

### Native read loops with independent RAM pages

Revisit [native reads](#native-reads-in-the-alpine-checksum-loop)
using OsEmu a202b91, Silicon 0e8512b and release Omega 67a11e155d7.
The control uses one 8 KiB snapshot. A private variant passed two
independently bounded 4 KiB immutable pages to the emitted code in
RDX and RCX. It saved the trip limit on the stack to retain eight
guest register slots. Both loads checked their own address and width
before accessing RAM. No pointer survived the clock grant.

All 40 translator and 12 host comparisons passed, as did the 281
register and nine read checks. Repeat the [file marker comparison](../tools/dynamic-block/#native-read-loops-from-a-restored-pc)
with the 512 MiB Alpine image at step 7,388,809,914. Base, check and
native modes reproduced the complete reference OSFC at 50,000,007
steps and after another 1,000,003. The verification run checked
29,459,309 steps individually. The translated run executed 29,459,221
steps after an 88-step check. The longer interval included the full
file checksum and executed 55,006,644 steps natively.

Alternate the order of the two hosts on CPU 4, discarding one
warm-up pair per row. Compare every save against the reference.
The first pass ran alongside three other guests. For the second,
reverse the starting order and place two of the guests on one core.
Repeat the longer interval with two other guests, starting with the
control. Times are medians in seconds. Execution excludes restore
and save. Process elapsed includes both. Wins count paired trials.

| Pass | Steps | Copy execution | Direct execution | Direct wins | Copy elapsed | Direct elapsed | Direct wins | Added throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| First | 50,000,007 | 1.003 | 0.984 | 3/5 | 2.542 | 2.472 | 3/5 | 152 |
| First | 100,000,007 | 2.683 | 2.716 | 2/5 | 4.625 | 4.293 | 3/5 | 272 |
| Reversed | 50,000,007 | 1.051 | 1.100 | 2/5 | 2.665 | 2.752 | 3/5 | 3 |
| Reversed | 100,000,007 | 2.660 | 2.806 | 4/5 | 5.132 | 4.754 | 4/5 | 3 |
| Longer series | 100,000,007 | 2.790 | 2.738 | 5/11 | 4.919 | 4.927 | 4/11 | 18 |

All 72 timed images matched. Removing page copies did not give a
repeatable execution win. Keep the existing snapshot interface.

### Clocked dispatch across executable pages

A private Silicon 0e8512b variant extended the instruction batch on
a page change when the target passed the normal fast-window checks,
had a live executable TLB hit with the same permission bits and
received a clock grant. Every instruction still checked the live
bytes. The new test warmed both pages, denied a clock, limited
execution to one extra tick and replaced the target NOP with HLT.
All 414 x86 comparisons passed.

Use the same runtime, compiler and [three intervals](#grouping-hot-fields-in-decoded-instructions).
All six images and logs matched again. Repeat six alternating pairs
on CPU 4 with the original first. Discard the warm-up pair and take
median times including restore. Other guests and compilation shared
the host. The original ran faster in 14 of 15 measured pairs. Keep
the handoff out of the default instruction path.

| Interval | Original s | Handoff s | Original user s | Handoff user s | Handoff elapsed wins | Added throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Mixed startup | 11.556 | 11.936 | 10.787 | 11.306 | 1/5 | 286 |
| Decompression | 1.400 | 1.535 | 1.285 | 1.433 | 0/5 | 0 |
| File ready | 1.538 | 1.673 | 1.365 | 1.451 | 0/5 | 0 |

### Sharing a timer interval across short CPU windows

Move the handoff to the PC scheduler. A RAM window ending on a
budget exit can return to Silicon under the same timer deadline
if the deferred count still matches, interrupt state stays quiet
and no priority change or device synchronization is pending.
Continue through the normal fetch and TLB checks. Controller
access settles the clocks and prevents reuse of that interval.

Use the [same three intervals](#grouping-hot-fields-in-decoded-instructions)
with the reset runtime from f3f413c, Silicon 0e8512b and release
Omega 67a11e155d7. All six complete Alpine saves and logs matched.
From the [Debian installer](debian.md) at 494,660,000,000 steps,
run another 150,000,000 with `--progress=10000000`. All 15 samples
matched the a78b59b installation run.

Repeat six alternating pairs per workload on CPU 4 and discard
the first pair. Start with the original runner, then repeat with
the candidate first and place the two Ubuntu guests on one core.
Compare medians in seconds including restore. Each run ended on
budget exhaustion with matching output and diagnostics.

| Pass | Interval | Original s | Shared s | Original user s | Shared user s | Shared elapsed wins | Added throttled periods |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| First | Mixed startup | 11.658 | 11.140 | 10.772 | 10.212 | 4/5 | 947 |
| First | Decompression | 1.292 | 1.456 | 1.209 | 1.287 | 2/5 | 94 |
| First | File ready | 1.551 | 1.666 | 1.292 | 1.344 | 1/5 | 95 |
| Reversed | Mixed startup | 10.573 | 10.444 | 10.213 | 9.917 | 4/5 | 13 |
| Reversed | Decompression | 1.421 | 1.383 | 1.320 | 1.279 | 3/5 | 1 |
| Reversed | File ready | 1.625 | 1.379 | 1.325 | 1.229 | 5/5 | 2 |
| Longer | Decompression | 3.596 | 3.634 | 3.446 | 3.496 | 3/5 | 3 |
| Longer | File ready | 2.763 | 2.778 | 2.617 | 2.583 | 3/5 | 0 |

The longer series starts with the original and uses 150,000,007
decompression steps and 100,000,007 file steps. The startup win
repeated. File and decompression changed direction between passes.

Repeat [Callgrind](#host-instruction-counts-for-three-alpine-intervals)
at the longer of the two step counts there. Totals include restore.
Scheduler counts are exclusive instructions in `issue` and the
new `ram_windows` helper combined. The CPU batch counts were
identical. Both sidecars left one instruction unattributed per run.

| Steps | Original total | Shared total | Original scheduler | Shared scheduler |
| ---: | ---: | ---: | ---: | ---: |
| 2,000,001 mixed | 2,628,600,728 | 2,580,934,512 | 73,482,076 | 33,382,130 |
| 1,000,001 early | 1,360,503,041 | 1,361,363,355 | 4,828,434 | 5,687,864 |
| 15,000,001 file | 4,686,944,409 | 4,590,767,981 | 194,969,354 | 116,127,149 |

Repeat the [cold Alpine comparison](#default-alpine-boot-between-two-tcg-runs)
using the same two reset builds and PIIX DMA. Each guest reached
stage 14 with all six expected checksums. User time covers the
whole process. The two runs of TCG 10.0.13 bracket the OsEmu runs.

| Runner | Shell s | Warm file ms | Final marker s | User CPU s | Added throttled periods |
| --- | ---: | ---: | ---: | ---: | ---: |
| TCG | 33.974598 | 108.692 | 34.860774 | 26.520 | 318 |
| Original | 427.146184 | 2196.876 | 444.611067 | 435.249 | 388 |
| Shared | 414.693637 | 1921.874 | 430.931575 | 429.897 | 24 |
| TCG | 29.066302 | 86.284 | 29.844683 | 28.365 | 7 |

Keep the scheduler change. Time to shell fell 2.9% and warm file
time fell 12.5% in this pair. Host throttling differed, user CPU
fell only 1.2% and there is only one cold pair. Against the TCG
midpoints the shared version still took 13.16× to the shell and
19.71× for the warm file. All four `boot_times --file` comparisons
returned 1. The next large cost is still CPU dispatch, which used
340,042,155 host instructions in both mixed startup profiles.

All 146 PC comparisons passed on Psi and native. The new test
alternates between two executable pages with the local timer and
HPET active, then replaces one jump with HLT and checks the exact
elapsed clocks.

Repeat the [13 CPU suites](#larger-bank-regression-checks) in
the same order on CPU 4. All returned 0 with 161 additional
throttled periods. Of 26 synthetic loop medians, including repeated
controls, 15 beat TCG and all passed the 2× gate. The largest
ratio was 1.553× on subtract-mix64.

### Dispatch continuation experiment

Repeat the three Alpine intervals above on CPU 4 using OsEmu
39d8ccb with Silicon 0e8512b. In a private variant, return the
clock decision from the same match that increments the saved
deferred count. In Silicon's batch loop, use the limit as a
sentinel for a refused continuation and carry the actual step
count separately. Keep all timing, budget and page guards.

All six checkpoint images and logs matched the earlier references.
Use the first timing pass above, discarding one warm-up pair.
The last two columns count exclusive host instructions in
`batch` for the shorter Callgrind inputs above.

| Interval | Original median s | Variant median s | Original Ir | Variant Ir |
| --- | ---: | ---: | ---: | ---: |
| Mixed startup | 10.700 | 10.968 | 340,042,155 | 340,852,185 |
| Decompression | 1.412 | 1.569 | 162,728,999 | 162,878,678 |
| File ready | 1.619 | 1.626 | 764,246,126 | 766,700,713 |

Reject the variant. All three median elapsed times and all three
instruction counts increased. The host recorded 442 additional
throttled periods over the series.

### Skip unused compiled span hints

Compare OsEmu 39d8ccb with Silicon 0e8512b against the same
runner with Silicon 83b18ca declaring whether it has compiled
rows. Use release Omega 67a11e155d7. The ordinary build can skip
checking the hint before validating a secondary decode. Regenerate
private span profiles with the matching translator.

An earlier experiment also moved the primary bank fallback into a
helper. Omega inlined it. That version cost 324,536,481 exclusive
instructions in the mixed batch profile. A constant guard alone
reduced the count to 319,362,641 but produced unreachable branch
warnings. The final version queries a pure machine with the same
counts and no warnings.

Repeat the [Callgrind runs](#host-instruction-counts-for-three-alpine-intervals)
on CPU 4. Totals include restore. Batch counts are exclusive.

| Interval | Original Ir | Guarded Ir | Original batch Ir | Guarded batch Ir |
| --- | ---: | ---: | ---: | ---: |
| Mixed startup | 2,580,934,512 | 2,560,258,534 | 340,042,155 | 319,362,641 |
| Decompression | 1,361,363,355 | 1,351,396,147 | 162,728,999 | 152,758,255 |
| File ready | 4,590,767,981 | 4,542,250,758 | 764,246,126 | 715,725,367 |

All six Alpine checkpoint images and logs matched the earlier
references. All 40 translator and 413 default x86 comparisons
passed on Psi and native. Regenerate the [seven-row span module](../tools/read-profile/#compile-straight-line-spans)
and repeat the x86 suite. All 413 comparisons passed again.

Use the alternating order and warm-up rules above. The first
two passes used 150,000,007 mixed and 50,000,007 early and file
steps. The last pass used 200,000,007 mixed and 150,000,007 early
and file steps. Include restore and report medians in seconds.

| Pass | Interval | Original elapsed | Guarded elapsed | Original user | Guarded user | Guarded elapsed wins |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| First | Mixed | 12.341 | 12.103 | 9.555 | 9.519 | 4/5 |
| First | Early | 1.618 | 1.561 | 1.219 | 1.177 | 3/5 |
| First | File | 1.996 | 1.810 | 1.332 | 1.253 | 4/5 |
| Reversed | Mixed | 10.345 | 10.513 | 9.688 | 10.044 | 4/5 |
| Reversed | Early | 1.268 | 1.262 | 1.126 | 1.064 | 3/5 |
| Reversed | File | 1.501 | 1.867 | 1.275 | 1.421 | 1/5 |
| Longer | Mixed | 12.556 | 12.847 | 12.059 | 12.091 | 2/5 |
| Longer | Early | 3.339 | 3.020 | 3.113 | 2.864 | 3/5 |
| Longer | File | 6.842 | 6.657 | 6.027 | 6.457 | 2/5 |

Throttled periods increased by 1,703, 497 and 43 respectively.
Keep the guard for the 6.1–6.4% reduction in batch instructions
and the repeated decompression improvement. The longer file run
used more CPU, and mixed startup changed direction. These results
do not establish a cold boot speedup.

Repeat the [13 CPU suites](#larger-bank-regression-checks) on
CPU 4 with one added throttled period. All 13 returned zero.
Of 26 synthetic loop medians including repeated controls, 13
beat TCG and all passed the 2× gate. The largest ratio was
1.559× for cpu64-alias.

### Two independent native read translations

The [restored PC experiment](../tools/dynamic-block/#alternate-two-read-loops)
now retains two loop heads. Both code pages are immutable once
published. Each head has its own plan, byte guard and single-step
verification. The synthetic alternating test improved from
98.182 to 28.729 ms for 50,000,007 steps with Silicon 83b18ca.
All 18 timed images and a strict verification run matched the
one-step PC. All nine Alpine comparisons matched, though none
used the second translation. Measure coverage on additional
guests before changing default dispatch.

All 21 CPU benchmark and 12 dynamic block comparisons passed
on Psi and native. The host also passed 281 register and nine
read checks. The firmware generator rejected an extra switch
with status 1 and no binary output.

### Native loops with a single read

With Silicon fbc21a0 the restored host accepts single reads and
immediate comparisons or tests. The [64 KiB walk](../tools/dynamic-block/#single-read-with-an-immediate-limit)
fell from 360.682 ms on the cached PC to 20.759 ms in native mode
for 50,000,007 steps. Strict verification checked 49,976,760 steps.
The one-step PC matched all three modes again after restore.
The earlier alternating ROM remained byte-identical. A conflicting
switch with the new ROM command returned 1 with empty stdout.
All 41 Silicon translator, 22 CPU benchmark and 12 host comparisons
agreed on Psi and native. Direct execution passed 281 register and
15 read checks. Additional real guest coverage remains open.

### Streaming reads from reset

Use the [stream suite](../tools/cpu-bench/#streaming-read-reduction-against-qemu)
with Silicon fbc21a0, release Omega 67a11e155d7, QEMU TCG 10.0.13
and the default reset binary from OsEmu 39d8ccb built with
Silicon 83b18ca. The cold native host translates during the serial
interval. The installed ROM hash for the 64 MiB walk was
`30551fe9bcc1bb299cb7106cf1a8886c195a159f856c42e08e16446e20017304`.

Pin to CPU 4 and run reset, native, native, reset, reset, native.
Each row gives the median of trials 1–5 in milliseconds after
discarding trial 0. The host recorded 166 additional throttled
periods. Earlier single runs gave 52.889 and 199.207 ms for TCG
and reset, then 33.604 and 46.967 ms for TCG and native.

| Host | TCG loop | OsEmu loop | Ratio | TCG launch through verdict | OsEmu launch through verdict |
| --- | ---: | ---: | ---: | ---: | ---: |
| Reset | 31.979 | 205.596 | 6.43 | 99.526 | 208.590 |
| Native | 46.444 | 53.469 | 1.15 | 95.710 | 56.850 |
| Native | 53.741 | 52.419 | 0.98 | 96.586 | 55.700 |
| Reset | 31.881 | 214.648 | 6.73 | 112.420 | 217.783 |
| Reset | 39.808 | 212.847 | 5.35 | 96.830 | 215.793 |
| Native | 30.707 | 48.600 | 1.58 | 93.958 | 51.890 |

All guest controls passed. Reset failed the stream timing gate
each time. Callgrind on the first 3,000,001 steps with the ordinary
serial dialog counted 190,561,869 host instructions. The folded
read body used 128,803,618 and the trip loop used 40,452,549.
Native passed both gates each time. The TCG medians varied enough
that a single win does not establish a sustained advantage.

With an immediate G after the ROM, the cold host verified 48 steps
and committed 50,297,142 natively across 16,377 calls before the
guest exited at step 50,334,845. The short and corrupted controls
returned C+ and C! with statuses 33 and 35 respectively. Empty input
and an extra argument both returned 1 with no stdout.

As an independent check, boot the same ROM in the one-step PC with
the blank ISO from the [two-loop protocol](../tools/dynamic-block/#alternate-two-read-loops)
and `--save-at=10000,5000:serial:71`. Run 50,000,007 more steps.
Base, strict verification and native checkpoints matched the
one-step continuation, SHA-256
`de85a27f5a996dfb8c0266a26d49783ee160c84fd8379986845cfc34e37e7eb0`.
Strict mode checked 49,949,742 steps. Both earlier read fixtures
matched their references in all three modes. All 23 benchmark and
12 dynamic host comparisons passed on Psi and native.

### Streaming reads in the default runner

Repeat the [stream experiment](#streaming-reads-from-reset) with
OsEmu 8306608, Silicon 9ceb192 and release Omega 67a11e155d7.
Use the previous reset binary from OsEmu 39d8ccb and Silicon
83b18ca as `build/cpu-bench/baseline`. Run `--stream --steady`
with `--compare` for that baseline and `--target` for QEMU TCG
10.0.13. Pin to CPU 4. Use the order below. Each value in ms
is the median of trials 1–5 after discarding trial 0.

| Reference | Reference loop | New loop | New / reference |
| --- | ---: | ---: | ---: |
| Previous | 227.292 | 65.377 | 0.29 |
| TCG | 38.122 | 55.764 | 1.46 |
| TCG | 39.045 | 57.482 | 1.47 |
| Previous | 218.684 | 47.617 | 0.22 |
| Previous | 163.517 | 44.609 | 0.27 |
| TCG | 34.417 | 47.175 | 1.37 |

The cgroup recorded 97 more throttled periods.
Repeat in the same order after the default test build finished.
Only one more throttled period occurred.

| Reference | Reference loop | New loop | New / reference |
| --- | ---: | ---: | ---: |
| Previous | 162.370 | 46.937 | 0.29 |
| TCG | 34.973 | 57.731 | 1.65 |
| TCG | 33.197 | 46.169 | 1.39 |
| Previous | 160.667 | 46.665 | 0.29 |
| Previous | 161.003 | 48.429 | 0.30 |
| TCG | 32.833 | 46.726 | 1.42 |

All 12 commands returned 0. The new runner was 3.32–3.46× faster
than the previous one on the second pass and passed the 2× gate in
every TCG comparison on both passes.

The ordinary runner recognizes an equality-terminated cursor update
and RAM reduction with an optional second accumulator. A read-only
grant can reuse a positive translation within a page. Each qword
still goes through the board's range check and memory probe.
Repeat Callgrind on the first 3,000,001 steps. A private version
without page reuse needed 87,281,130 host instructions. The final
version needed 63,810,107, down 66.5% from 190,561,869. The fold
itself accounted for 43,036,286. No native host or training is needed.

Repeat the one-step checkpoint comparisons for stream, one-read
and two-read firmware. All three 50,000,007-step saves matched.
All six Alpine checkpoints and progress logs matched in the mixed,
decompression and file intervals. The 415 Silicon x86 tests passed on
Psi and native both with the default modules and with the generated
Alpine checksum and seven-row span profiles.

Run the [13 suites](#larger-bank-regression-checks) and then stream
on CPU 4. All 14 returned 0 with 65 more throttled periods.
Of 28 loop medians including repeated controls, 14 beat TCG. The
largest ratio was 1.682× on cpu64 in the long suite. These are
synthetic results. The checkpoint comparisons establish equivalence
for the sampled Alpine intervals and say nothing about boot speed.

### Shared VirtIO ring events

Run `omega build --compare-tests` for devices/virtio_blk,
devices/virtio_net, machines/virtio_checkpoint and machines/pc.
With Silicon 9ceb192 and release Omega 67a11e155d7 all 25, 14,
5 and 146 comparisons respectively passed on Psi and native.
The PCI storage and Ethernet devices use the same per-completion
threshold check. Legacy flag suppression remains available and
the MMIO profile has the same offered features as before.

The [block replay](../devices/virtio_blk/#pci-event-indices-and-disk-replay)
matched the TCG disk contents and restored the earlier driver state.
Against OsEmu 39c4f23 the [Alpine network run](net.md#compare-virtio-ring-events-on-alpine)
reproduced the full serial and diagnostic streams. Restore the
[FreeBSD burst](freebsd-disk.md#verify-virtio-ring-events-on-both-cpus)
from the cut at 6,380,000,000 steps and run the remaining
1,220,000,000 with the shared helper. The log and both final
images matched 39c4f23 byte for byte. These delivery and replay
checks establish no reduction in interrupt count or host time.

### Restore checksums on installation media and sparse disks

Compare f2f5b68 with Silicon 9ceb192 against the same reset runner
with Silicon 2d485aa and its shared incremental FNV-1a loop in
devices/ata_stream. Use release Omega 67a11e155d7 on Linux x86-64.
Keep the existing OSFC envelope routine for zero-filled memory.
The OSAD reader still checks the stream as it loads records. Restore
also checks the resulting disk against the saved OSFC binding.

Run one step from each checkpoint on CPU 4. Time the whole process
with Bash `time`, including stdin, verification and cleanup. Require
status 1, budget exhaustion, identical stdout and identical stderr.
Use the [Alpine mixed startup input](#host-instruction-counts-for-three-alpine-intervals)
at 2,170,000,007 steps. For [FreeBSD cut](freebsd-disk.md#verify-virtio-ring-events-on-both-cpus)
use 1024 MiB and its detached disk. For [Ubuntu fast331](ubuntu-iso.md#profile-the-extraction-step)
use 3072 MiB, its detached disk and the stock mapped ISO.

```bash
taskset -c 4 "$RUN" --ram=1024 --load --steps=1 \
  --load-osad="$D/cut.osad" <"$D/cut.osfc" >"$OUT" 2>"$LOG"
taskset -c 4 "$RUN" --ram=3072 --load --steps=1 \
  --load-osad="$D/fast331.osad" --map-iso "$ISO" \
  <"$D/fast331.osfc" >"$OUT" 2>"$LOG"
```

Alternate pairs starting with the original. Discard a separate warmup
pair on Alpine and FreeBSD. Include all four Ubuntu pairs. Collect
Callgrind 3.24 counts separately as above without subtracting startup.

| Guest | Pairs | Original Ir | Shared Ir | Original median s | Shared median s |
| --- | ---: | ---: | ---: | ---: | ---: |
| Alpine | 12 | 1,552,489,061 | 1,149,214,849 | 0.455 | 0.488 |
| FreeBSD | 6 | 13,807,225,567 | 6,029,668,550 | 3.095 | 3.111 |
| Ubuntu | 4 | — | — | 45.866 | 38.127 |

Host instructions fell 26% and 56% respectively. Time did not improve
consistently. The shared loop won three Ubuntu pairs, but the original
ranged from 25.191 to 54.333 seconds. The host recorded 0, 7 and 51
additional throttled periods respectively. In an earlier six-pair
Alpine comparison, changing only Silicon took 0.405 s vs 0.443 s.
Using the zero-word envelope routine for the ISO took 0.525 s
and 1,278,234,937 instructions. Leave that variant out.

The six Silicon core comparisons cover every prefix and split of
an unaligned 32-byte sample. All seven ATA stream, 20 storage state and 21 cold
checkpoint comparisons passed on Psi and native. Changing one ISO
byte without changing its length, truncating the checkpoint by one
byte and changing one checkpoint byte reproduced the original
diagnostics, empty stdout and status 2. The six Alpine saves and
logs matched at 50,000,007 and another 1,000,003 steps in each of
the three intervals. The FreeBSD replay from cut for 1,220,000,000
steps reproduced the full machine, disk and log byte for byte.

### Map an immutable OSFC on restore

Repeat the [one-step restore](#restore-checksums-on-installation-media-and-sparse-disks)
with the [mapped checkpoint option](installer-menu.md#map-a-checkpoint).
Use the same executable for both paths. To isolate mapping, this
build used f2f5b68 plus the loader changes and Silicon 9ceb192.
Redirect stdin from /dev/null in mapped runs. The ISO is mapped in
both cases. Check the exit code and both output streams as above.
Report medians in seconds and count the pairs faster with mapping.
Alternate order on CPU 4. Exclude a separate warmup pair for Alpine
and include all Ubuntu pairs. The CPU cgroup recorded 0 and 165
additional throttled periods respectively.

| Input | OSFC bytes | stdin wall | mapped wall | stdin system | mapped system | Faster pairs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Alpine | 115,714,080 | 0.427 | 0.350 | 0.133 | 0.053 | 11/12 |
| Ubuntu | 3,031,747,416 | 44.428 | 25.626 | 17.049 | 3.941 | 4/4 |

Sample Linux `RssAnon` from the runner's /proc status every 250 ms
on another CPU. The highest observed Ubuntu values across the four
runs were 6,520,516 KiB using stdin and 3,571,740 KiB mapped. Sampling
can miss peaks. File-backed pages still use host memory. The difference
is close to the size of the private input buffer. Timing varied widely,
with mapped Ubuntu runs between 16.504 and 37.164 s. These numbers
measure restore and exit, not steady guest throughput.

Combine the mapping path with 4f6ca7a and Silicon 2d485aa.
With stdin disconnected, all six Alpine saves and progress logs,
the FreeBSD two-CPU replay including its external disk and the
Ubuntu fast331 one-step frame matched the earlier references.
Both the isolated and combined loaders rejected all 12 negative
cases with status 2 and empty stdout. Repeat the three corruption
checks above. Also try a missing file, empty option value, directory,
empty file, 8 GiB plus one byte, copied CD, duplicate option, missing
required ISO and trailing argument. The reset and images builds
have no registered test comparisons. These were native CLI runs.

### Plain register rotates in compiled spans

With Silicon 4d89812 and Omega 67a11e155d7 all 42 translator tests,
seven read-profile tests and 416 x86 comparisons passed on Psi and
native. Repeat x86 with the rotate row `c1c02048d3ca48d1c24801d0`
alone. All 416 passed again, including the cuts after each rotate.
The [Ubuntu kernel setup profile](ubuntu-iso.md#profile-kernel-setup)
covered 83,524 additional steps per 100,000,007 and gave no reliable
elapsed improvement over the default. Focus next on direct dispatch.

### Test two adjacent register instructions and byte arithmetic

A private Silicon 4d89812 experiment let a decoded register copy
share its validated fetch with an immediately following register
ALU or shift. Both instructions had to fit in the same fetched
qword. Reserve the second clock before changing either register.
All six Alpine checkpoints and logs matched. The Ubuntu fast451
profile interval matched the default OSFC SHA-256, disk and log.

Repeat the [Alpine instruction counts](#host-instruction-counts-for-three-alpine-intervals)
with mapped input, OsEmu 978c0dd and Silicon 2d485aa as the baseline.
Use the longer count in each pair and report exclusive batch Ir.

| Interval | Baseline | Paired |
| --- | ---: | ---: |
| Decompression | 152,758,255 | 169,825,593 |
| Mixed startup | 319,362,641 | 358,418,146 |
| File ready | 715,725,367 | 806,278,940 |

Reject the prototype. The extra dispatch checks increased work
on all three inputs. Before changing flag calculation, run the
[new cold arithmetic comparison](../tools/smoke-rom/#compare-byte-arithmetic-and-flags-against-tcg).
All 655,360 results and defined flag sets matched TCG. The three
cuts around SBB also passed, including restored output and retirement.

### Arithmetic flag calculation

Use the same mapped Alpine inputs and release Omega as in the
[paired fetch experiment](#test-two-adjacent-register-instructions-and-byte-arithmetic).
Compare the original with a nibble parity lookup alone, then with
both parity and the new carry and overflow expressions in Silicon
c6cee4f. The final candidate reduces the arithmetic function from
704 to 624 bytes of native code. Callgrind counts below are exclusive
to `arithmetic` except the last two columns, which include restore.

| Interval | Original | Parity | Both | Original total | Both total |
| --- | ---: | ---: | ---: | ---: | ---: |
| Decompression | 28,182,659 | 27,290,547 | 25,716,057 | 968,877,048 | 965,908,707 |
| Mixed startup | 44,301,147 | 42,335,985 | 40,046,231 | 2,157,006,459 | 2,152,609,345 |
| File ready | 119,802,904 | 114,720,390 | 108,401,464 | 4,130,223,307 | 4,117,556,134 |

Both variants reproduced the full QEMU byte arithmetic stream.
The combined change passed 417 x86 comparisons on Psi and native
and matched all six Alpine saves and progress logs. Run the
[13 suites](#larger-bank-regression-checks) followed by stream on
CPU 4 with TCG 10.0.13, OsEmu c960e27 and the combined change.
All gates returned 0 with six additional throttled periods.
Of 28 long-workload loop medians, including repeated controls, ten
beat TCG. Ratios are OsEmu divided by TCG, excluding trial zero.

| Suite | First loop | Second loop |
| --- | ---: | ---: |
| Protected | 0.173 | 0.734 |
| long | 1.366 | 1.044 |
| invariant | 0.926 | 0.994 |
| timers | 1.754 | 1.134 |
| high | 1.355 | 1.063 |
| imul | 0.968 | 1.064 |
| lea | 1.528 | 1.078 |
| load | 1.185 | 0.925 |
| alias | 1.657 | 1.006 |
| copy | 1.574 | 0.887 |
| movs | 1.629 | 0.437 |
| phases | 0.673 | 1.324 |
| update | 0.697 | 1.486 |
| stream | 1.588 | 1.046 |

Treat the protected arithmetic ratio with care. Three TCG trials
took 6.97–7.07 ms and two took 1.26–1.73 ms. The OsEmu median was
1.20 ms. These gates do not isolate the effect of the flag change.

### Alpine cold boot after the arithmetic change

Repeat the [default Alpine comparison](#default-alpine-boot-between-two-tcg-runs)
on CPU 4 using Omega 67a11e155d7 and unprofiled reset executables.
Run both DMA builds between TCG runs. The baseline uses OsEmu 978c0dd
and Silicon 2d485aa. The candidate uses OsEmu c960e27 and the flag
calculations from Silicon c6cee4f. Ubuntu installation and a build ran
on other CPUs under the same quota. All four runs reached stage 14
with six correct checksums. Times are microseconds, excluding the first
checksum from the warm median.

| Runner | Shell | Warm median | Final marker | Added throttled periods |
| --- | ---: | ---: | ---: | ---: |
| QEMU TCG 10.0.13 | 23,636,626 | 77,916 | 24,225,185 | 2 |
| Baseline | 338,607,311 | 1,605,348 | 351,914,889 | 57 |
| Candidate | 337,922,326 | 1,614,487 | 351,500,129 | 44 |
| QEMU TCG 10.0.13 | 23,710,676 | 79,148 | 24,397,042 | 0 |

All four pairings returned 1 from `boot_times --file`. The candidate
took 14.25–14.30× TCG to reach the shell and 20.40–20.72× for the
warm median. Against the baseline the shell time fell 0.20% and the
warm median rose 0.57%. A single run per build cannot distinguish
these differences from noise. Keep the full boot test alongside the
synthetic gates. Focus next on reducing dispatch work across common
guest code, including loops with dependent memory reads.

### Combined read-loop dispatch experiment

Repeat the three [Callgrind intervals](#test-two-adjacent-register-instructions-and-byte-arithmetic)
with OsEmu 2dd5a3f and Silicon c6cee4f. Compare a private variant
with the loop header and lowered operations in one recursive machine.
Position zero compares the header. Each lowered operation advances
the count, charging the remaining guest instructions at the back edge.
Keep the original grant limit and roll back on failed reads.

The short intervals agreed on stdout and budget diagnostics.
Decompression and mixed startup were unchanged at 966,024,706 and
2,152,866,104 host instructions. File work rose from 4,118,543,369
to 4,188,826,050 including restore. The separate header and body
used 79,599,848 and 374,943,945 instructions. The combined loop
used 524,696,220, a 15.4% increase over their sum. Reject the
variant without promoting it to longer replay or timing trials.

### Conditional exits in compiled spans

Use Omega 67a11e155d7, OsEmu b866367 and Silicon c6cee4f or
532b79c. Follow the [span training instructions](../tools/read-profile/#learn-straight-line-spans-from-samples)
on the Alpine decompression checkpoint. Use `--ram=512 --load --train
--steps=50000007`, mapped OSFC and mapped ISO. Feed the same
144 records to both tools. Seven of the new module's eight rows
ended in conditional jumps. Keep both modules in private builds.

All 43 translator tests and seven tool comparisons passed.
All 418 x86 comparisons passed in the default build and with
the two [conditional branch probes](https://github.com/CathedralOS/Silicon/tree/532b79c/processors/x86-translate#compiling-straight-line-spans).
In the latter build an extra assertion required three compiled
steps only with a full grant and unchanged displacement.
Repeat the [three Alpine comparisons](#page-relative-fetch-and-runtime-straight-line-caching)
with mapped inputs. All six OSFC files and all diagnostics except
the compiled counters matched across all three builds.

At 50,000,007 decompression steps the prior profile committed
17,833,450 steps in 2,935,701 calls. Conditional exits raised this
to 21,910,360 steps in 3,603,861 calls. Neither profile ran in the
other intervals. Pin to CPU 4 and omit progress, profiling and
saving. Time a warm-up in column order, then all six permutations.
Medians in seconds include restore. No new throttled periods were
recorded. All timed serial and diagnostic outputs matched.

| Interval | Default | Previous profile | Conditional exits |
| --- | ---: | ---: | ---: |
| Decompression | 1.0940 | 1.0510 | 1.0500 |
| Mixed startup | 2.4420 | 2.4585 | 2.4235 |
| File ready | 1.2875 | 1.2865 | 1.3130 |

Repeat the [short Callgrind intervals](#test-two-adjacent-register-instructions-and-byte-arithmetic).
Host instructions including restore were as follows.

| Interval | Default | Previous profile | Conditional exits |
| --- | ---: | ---: | ---: |
| Decompression | 966,024,706 | 931,896,034 | 921,225,601 |
| Mixed startup | 2,152,866,104 | 2,197,137,565 | 2,197,138,483 |
| File ready | 4,118,543,369 | 4,218,308,598 | 4,218,309,516 |

The new profile improved decompression elapsed time by 4.0% against
the default. A 1 ms difference against the previous profile cannot
establish a speedup from branch handling. Both profiles increased
dispatch work when no row ran. Keep the default build unprofiled.

### Accounting for inactive compiled spans

Repeat the conditional exit test with Silicon 532b79c, the same
eight-row module and a private change to the instruction count.
Start with one step and replace that count only on a successful
compiled dispatch, relying on the generated budget contract.
The six reference OSFCs and logs agreed after excluding the
span counters. Decompression coverage was unchanged.

| Interval | Previous total Ir | Variant total Ir | Default s | Previous s | Variant s |
| --- | ---: | ---: | ---: | ---: | ---: |
| Decompression | 921,225,601 | 917,168,649 | 1.1230 | 0.9725 | 1.0110 |
| Mixed startup | 2,197,138,483 | 2,184,838,181 | 2.3030 | 2.3690 | 2.3325 |
| File ready | 4,218,309,516 | 4,190,842,693 | 1.1875 | 1.2020 | 1.2135 |

Both a checked assignment and a one-step sentinel cost more
instructions than the variant on all three short intervals.
Six timed permutations on CPU 4 recorded no additional throttling.
The lower instruction count failed to predict the elapsed result
on two of the three inputs. Keep the original dispatch accounting.

### Regression check after the Silicon x86 split

Build OsEmu cf42ab7 with Silicon 89fb4b8 and release Omega 67a11e155d7.
Use the default profiles. The reset runner SHA-256 was
`35980fee21c3cf93f58853f1081fc0faa2b3367b618f57554a4dbfbd6bf94929`.
The Linux and desktop applications also built. In a separate copy,
the generated read loop and five span rows passed the same 419 x86
comparisons as the default build. The rows covered two conditional
branches, products, rotates and the decompression deadline case.

The [smoke ROMs](../tools/smoke-rom/) reproduced all 655,360 arithmetic
and 114,688 shift records from QEMU TCG 10.0.13 byte for byte.
The supervisor, user and REP fault retries also agreed. Replaying
50,000,007 steps from each Alpine decompression, mixed startup and
file-ready checkpoint, then restoring each result for 1,000,003 more
steps, matched all six reference checkpoints. Progress logs agreed
after excluding the compiled span counter.

Run the [CPU benchmark](../tools/cpu-bench/) on CPU 2 with the same
TCG version. Use `--target` for protected mode, followed by each
named mode with `--steady --target` in the order shown. The Ubuntu
reboot ran on CPU 4. The host recorded no additional throttled periods.
Each ratio divides the median OsEmu loop time by the median TCG loop
time for trials 1–5 of the longer workload.

| Suite | First loop | Second loop |
| --- | ---: | ---: |
| Protected | 1.117 | 1.200 |
| long | 1.580 | 0.797 |
| invariant | 1.051 | 0.911 |
| timers | 1.513 | 0.874 |
| high | 1.430 | 0.857 |
| imul | 0.982 | 0.918 |
| lea | 1.346 | 0.898 |
| load | 1.149 | 0.835 |
| alias | 1.601 | 0.891 |
| copy | 1.522 | 0.890 |
| movs | 1.396 | 0.383 |
| phases | 0.582 | 1.537 |
| update | 0.678 | 1.510 |
| stream | 1.540 | 0.849 |

All 14 suites passed the 2× gates. Fourteen of the 28 ratios were
below one, counting repeated controls. CPU placement and host load
differed from the earlier run, so the change in the number of wins
cannot be attributed to the refactor. This run did not retime the
full Alpine boot or warm file workload.

### Cached kernel RAM across PIT periods

Build the candidate against Silicon 951967d0. Use OsEmu 288e4c6 as the control.
At the start of a PIT period, a single active CPU can try a longer
interval if the board can exclude interrupts, device work and timer
deadlines. Preserve priority for the existing specialized loops. The
new path follows decoded branches on one page and rechecks bytes before
each step. A short prefix can resume normal dispatch within the same
period. Settle its controller ticks first. The ordinary return path
then accounts for the combined phase exactly once.

Use Omega 67a11e155d7 on Linux x86-64, 512 MiB RAM and the mapped Alpine
ISO. Repeat the [Alpine intervals](#host-instruction-counts-for-three-alpine-intervals)
with a separate build of each reset runner. Use the decompression
checkpoint at 171,000,010, module startup at 2,170,000,007 and file
replay at 7,388,809,914. Run on CPU 4. Rotate the control, a version
returning every short prefix directly to the scheduler, and the version
resuming normal issue. Reverse order within each round. These are medians
of six launches each, including restore, with other jobs sharing the host.

| Interval | Guest steps | Control | Return prefix | Resume |
| --- | ---: | ---: | ---: | ---: |
| Decompression | 50,000,007 | 1.047 s | 0.929 s | 0.922 s |
| Module startup | 20,000,003 | 1.307 s | 1.292 s | 1.298 s |
| File replay | 50,000,007 | 1.0495 s | 1.081 s | 1.059 s |

The control uses Silicon faf0f77. All snapshots and profile logs
matched, including another kernel startup interval and two 1,000,003
step continuations. The elapsed improvement was clearest on decompression.
Callgrind counted 2,023,174,148 to 1,834,667,345 host instructions in
its first 5,000,000 steps including restore. On the file replay the
count fell from 8,270,647,792 to 8,236,149,876 but elapsed time rose
0.9%. Treat the small differences as inconclusive.

### Shorter reservations near a timer edge

A known register, string, read or indexed loop can run when a long
quiet interval would reach a timer edge. Keep the existing full and
1,024-step probes. If both fail for a specialized loop, try 512, 256
and 128 steps in order, always below the caller's limit. Recheck all
the ordinary quiet-clock conditions for each size. The first tick has
already been charged. Settle only the extra ticks the CPU actually used.
An ordinary RAM window keeps its previous two probes.

Use the [four-checksum dialog](#multiple-loads-in-a-short-x86-loop)
with the command below. Restore the marker just before the first
checksum of eight concatenated BusyBox binaries on Alpine. The
checkpoint used here starts at step 7,388,809,914.

```bash
"$runner" --ram=512 --load --steps=1500000000 \
  $'--dialog=RUN-72\nfor i in 1 2 3;do cksum /tmp/bench;done;echo END-$((8*9))\nEND-72' \
  --map-iso build/bench/alpine.iso < "$checkpoint"
```

Compare the PC before and after the change with Omega `67a11e155d7`
and the x86 CPU from Silicon `3b699bb`. A third runner adds a 2,048-step
probe before 1,024 for specialized loops. All three use the same
low-RAM word reader, no generated profile and no sampling. On CPU 4
run all six permutations twice, including process startup and restore.
Times are medians in milliseconds. The file interval is the first
50,000,007 steps of the same restored workload without the dialog.

| Interval | Earlier wall | Shorter wall | With 2,048 wall | Earlier user | Shorter user | With 2,048 user |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Four checksums | 5,653.5 | 4,998.5 | 5,222 | 5,268.5 | 4,586 | 4,683 |
| File interval | 1,097 | 978.5 | 1,045.5 | 918 | 826 | 853 |
| ISO decompression | 718.5 | 696.5 | 667.5 | 628.5 | 607.5 | 606 |
| Module startup | 1,303.5 | 1,342.5 | 1,311 | 1,153 | 1,163 | 1,168.5 |
| Services | 1,271 | 1,256 | 1,307 | 1,124 | 1,102 | 1,157.5 |

All 144 checksums were `2739676990 6469696 /tmp/bench`. Timed
serial output and final diagnostics matched. For each variant, compare
full checkpoints with the earlier runner at the four fixed-step cuts,
before and after module startup and after another 1,000,003 steps at
each cut. All twelve comparisons per variant agreed. Use 50,000,007
steps for decompression and 20,000,003 for each kernel interval.

Callgrind on the file interval counted 7,856,428,717, 6,934,382,471
and 6,873,392,296 host instructions respectively. All include
1,239,207,055 instructions restoring the checkpoint. The 2,048-step
probe reduced this count slightly further but lost time on both file
measurements. Keep the three shorter probes.

There were 1,157 throttled periods during this comparison. A separate
CPU 1 run of the four checksums in ABBA and BAAB order twice had 69
throttled periods. Median wall time fell from 9,882.5 to 8,699.5 ms.
All 64 sums matched. The absolute times varied widely on this host.
Treat the small changes outside the checksum workload as inconclusive.

For a separate [cold Alpine run](../tools/boot-bench/#repeated-file-checksum),
use the same CPU 4 and binaries in the order below. Each boot reached
stage 14 and returned success. All 24 checksum lines matched the expected
value. Times are microseconds, with stage 2 for the first shell prompt
and stage 6 for the second. Warm intervals are successive differences
for stages 9 through 13.

| Runner | First prompt | Second prompt | Five warm intervals | Warm median |
| --- | ---: | ---: | --- | ---: |
| QEMU TCG | 19,423,494 | 19,533,592 | 102993, 72673, 67697, 79992, 67128 | 72,673 |
| Shorter | 278,171,770 | 279,434,511 | 1090187, 1088908, 1079161, 1014623, 1120617 | 1,088,908 |
| Earlier | 272,114,865 | 273,382,924 | 1226032, 1132528, 1207921, 1267303 | 1,207,921 |
| QEMU TCG | 19,564,465 | 19,640,303 | 77539, 66107, 78509, 68681, 79506 | 77,539 |

Warm median time fell 9.9%. Time to the first prompt rose 2.2% in
this pair. Other builds and experiments shared the machine, with
528 throttled periods on the shorter-grant run and 400 on the earlier
runner. This pair leaves the effect on boot time uncertain. The new
runner took 14.2–14.3 times as long as TCG to the first prompt and
14.0–15.0 times as long for the median warm checksum.

### Qword strings in low RAM

Silicon [#218](https://github.com/CathedralOS/Silicon/pull/218) can
resume forward REP MOVSQ and STOSQ after an ordinary first attempt.
The PC accepts a complete run within the remaining deadline, with both
ends in ordinary low RAM and no physical overlap on copies. The CPU
clips to whole qwords on the current data pages, excludes stores to the
executing page and checks the live instruction bytes. A refusal returns
to ordinary dispatch. Neither the CPU nor the board rounds the grant
up to a page.

Use the checkpoint in the previous section and the same 512 MiB PC.
Prepare the second checkpoint once with the earlier runner. Include
startup and restore in each timed invocation.

```bash
"$earlier" --ram=512 --load --steps=1500000000 \
  $'--save-dialog=RUN-72\necho READY-$((7*6))\nREADY-42' \
  --map-iso build/bench/alpine.iso < "$checkpoint" > "$ready"

"$runner" --ram=512 --load --steps=1500000000 \
  $'--dialog=:~# \nfor i in 1 2 3 4;do cp /tmp/bench /tmp/dup || exit 1;done;cksum /tmp/dup;echo COPY-$((6*7))\nCOPY-42' \
  --map-iso build/bench/alpine.iso < "$ready"

"$runner" --ram=512 --load --steps=1500000000 \
  $'--dialog=:~# \ndd if=/dev/zero of=/tmp/z bs=65536 count=512 2>/dev/null && echo FILL-$((6*7))\nFILL-42' \
  --map-iso build/bench/alpine.iso < "$ready"
```

The second checkpoint starts at step `0x1bdf46268`. Use Omega
`67a11e155d7` with no generated profile or sampling. The main
comparison used the following builds.

| Build | OsEmu | Silicon |
| --- | --- | --- |
| Earlier | `5a9e205` | `f11ece4` |
| Qwords | `8600818` | `f11ece4` |
| Combined | `8600818` | `32a86d0` ([quiet retirement](https://github.com/CathedralOS/Silicon/pull/225)) |

On CPU 4, run all six orders twice. The table shows medians in
milliseconds across twelve launches of each build. Use the same
fixed-step intervals as in the preceding section. The fill runs to
the success marker. All timed serial output and final diagnostics
matched. The cgroup recorded 670 throttled periods.

| Interval | Earlier wall | Qwords wall | Combined wall | Earlier user | Qwords user | Combined user |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Fill 32 MiB | 3,066 | 2,815 | 2,750 | 2,824.5 | 2,602.5 | 2,553.5 |
| File interval | 1,074.5 | 1,063.5 | 1,052.5 | 850.5 | 864.5 | 841 |
| ISO decompression | 708.5 | 696 | 682 | 644.5 | 637 | 620.5 |
| Module startup | 1,318.5 | 1,317.5 | 1,292 | 1,164.5 | 1,167.5 | 1,164 |
| Services | 1,293.5 | 1,288.5 | 1,303 | 1,127 | 1,123.5 | 1,127 |

For each candidate, full checkpoints matched the earlier runner
at all six fixed cuts and after 1,000,003 additional steps from
each cut. The cuts cover the last four rows plus the intervals
before and after module startup.

On CPU 2 compare the earlier and combined builds in ABBA and BAAB
order twice. The median of eight copy runs fell from 7,017.5 to
6,605 ms wall and 6,569.5 to 6,158.5 ms user. Every copy dialog
returned `2739676990 6469696 /tmp/dup`. With `--save-dialog`, full
checkpoint bytes matched at `0x1c6977063` and after another 1,000,003
steps. The four-checksum dialog changed from 8,870.5 to 9,117.5 ms
wall and 8,327.5 to 8,227 ms user. All 64 checksums matched. The
cgroup recorded 759 throttled periods during the copy comparison
and 968 during the checksum comparison.

An earlier build pair also improved copying on CPU 4. Callgrind
counted 23,388,609,820 and 20,675,913,404 host instructions in
the first 50,000,007 copy steps, including restore. The same
pair showed a 5.4% slowdown in decompression wall time despite
identical host instruction counts for its first five million steps.
A separate 8 MiB fill with `count=128` and `cksum /tmp/z` returned
`2532515601 8388608 /tmp/z` on both. The fill and copy results
are the clearest improvements. Differences on other workloads
vary with the build and the shared host.

Repeat the [cold Alpine DMA boot](../tools/boot-bench/#repeated-file-checksum)
on CPU 4. All runs reached stage 14. Times below are in microseconds.
Measure the first prompt at stage 2, the second at stage 6 and the
five warm intervals from stage 8 through stage 13.

| Runner | First prompt | Second prompt | Five warm intervals | Warm median |
| --- | ---: | ---: | --- | ---: |
| QEMU TCG | 20,147,007 | 20,256,058 | 80188, 76480, 71694, 72350, 69120 | 72,350 |
| Combined | 280,665,597 | 281,962,780 | 1165463, 1140398, 1108229, 1044945, 1117344 | 1,117,344 |
| Earlier | 289,810,947 | 291,327,446 | 1159719, 1133222, 1239960, 1099655, 1217896 | 1,159,719 |
| QEMU TCG | 20,349,699 | 20,449,104 | 71794, 70121, 71117, 80377, 74498 | 71,794 |

Time to the first prompt fell 3.2% and the median warm interval
fell 3.7% in this pair. The combined build took 13.8–13.9 times
as long as TCG to the first prompt and 15.4–15.6 times as long
per warm checksum. The host recorded 1,701 throttled periods on
the combined run and 1,964 on the earlier run. The previous build
pair went the other way, from 288.4 to 295.1 seconds to the first
prompt and 1,138 to 1,262 ms per warm checksum. With one cold
boot per build and substantial contention, a repeatable change
in overall boot time remains unproven.
