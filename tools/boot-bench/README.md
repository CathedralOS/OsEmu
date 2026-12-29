# Compare x86 reset boots with QEMU TCG

Run from the OsEmu root on Linux x86-64. The benchmark starts three fresh
processes per trial. Each starts at reset with one CPU, 128 MiB RAM, the
same 256 KiB SeaBIOS and the same stock Alpine virt x86-64 ISO. The timer
starts before process creation and stops at the first line-start
`boot:` on COM1. This includes loading firmware and excludes shutdown.
It measures the firmware and bootloader path. Linux has yet to start.

## Prepare two builds

Keep the sibling Silicon checkout and Omega binary fixed. Before applying
changes, build the reference executable once and keep it under a separate
name. If the changes are already present, use a saved baseline executable
from the same host.

```sh
mkdir -p build/bench
omega build --build-dir build/before apps/reset/build.omg
cp -n build/before/osemu_reset build/bench/baseline
```

After applying changes, set `ROM` and `ISO` to the local images from the
[SeaBIOS recipe](../../docs/seabios.md). Use an empty benchmark directory
apart from the reference binary for initial setup. The launch paths are
relative to the repository root.

```sh
omega build --build-dir build/after apps/reset/build.omg
ln -s ../after/osemu_reset build/bench/candidate
ln -s "$(command -v qemu-system-x86_64)" build/bench/qemu
ln -s "$(realpath "$ROM")" build/bench/bios.bin
ln -s "$(realpath "$ISO")" build/bench/alpine.iso
omega build --build-dir build/smoke tools/smoke-rom/build.omg
build/smoke/smoke_rom >build/smoke.rom
build/smoke/smoke_rom --paging32 >build/paging32.rom
build/smoke/smoke_rom --timer32 >build/timer32.rom
omega build --build-dir build/boot-bench tools/boot-bench/build.omg
omega build --compare-tests tools/boot-bench/build.omg
```

## Run and interpret

```sh
git rev-parse HEAD
git -C ../Silicon rev-parse HEAD
omega --version
build/bench/qemu --version
sha256sum build/bench/{bios.bin,alpine.iso,baseline,candidate}
timeout -k 5 300 build/boot-bench/boot_bench >build/bench/results.csv
```

Require exit 0 before using the CSV. The external deadline covers the
whole group, including blocked pipes and a stalled QEMU. The three
[synthetic ROMs](../smoke-rom/) must first emit exactly `SP`, `P4` and
`T3` through EOF. Successful debug exits are 33 for QEMU and 0 for OsEmu.
The ISO trials use a 40-million-step ceiling for OsEmu. The harness stops
QEMU at the prompt and requires each OsEmu process to exit successfully.
Serial captures are bounded to 4096 bytes. For diagnostics, rerun the
individual guest with stderr visible using the linked recipes.

Discard warm-up row 0. Take the median of rows 1–7 in each microsecond
column. QEMU runs first. Baseline and candidate alternate order.
The two difference columns give the first byte where the candidate
differs from QEMU or baseline through the prompt, starting at 1.
A zero offset means identical bytes. Any baseline difference fails the run.

The final `qemu_cursor_only` column is 1 only when removing complete
cursor positions such as `ESC[04;40H` (two digits per coordinate,
no spaces) from the QEMU capture yields the exact candidate bytes
and at least one such sequence was removed. This is a diagnostic.
It does not alter either raw offset or the verdict.

Inspect
QEMU differences separately because BIOS cursor positioning and serial
interleaving can vary between launches. Keep measurements on an idle
host and report the range alongside the median.

## Verify a fixed amount of work

Compare all guest state at the same step count, independently of serial
timing. Preserve the same media for subsequent restores.

```sh
time build/bench/baseline --ram=128 --save-at=10000000 --map-iso build/bench/alpine.iso <build/bench/bios.bin >build/bench/baseline.osfc 2>build/bench/baseline.log
time build/bench/candidate --ram=128 --save-at=10000000 --map-iso build/bench/alpine.iso <build/bench/bios.bin >build/bench/candidate.osfc 2>build/bench/candidate.log
cmp build/bench/baseline.osfc build/bench/candidate.osfc
```

Check both exit codes and the checkpoint step in the logs before accepting
the comparison. Steps include interrupt handling and partial REP operations.
Divide by elapsed time to report steps per second.

## Firmware fetch and bootstrap results

The baseline was OsEmu `c7232ac`. Both runners used Silicon `c367b36`
and release Omega `67a11e155d7` on a four-CPU Linux x86-64 cloud
instance. The reference used QEMU 10.0.13 TCG and Debian SeaBIOS 1.16.3.
The ISO was Alpine virt 3.22.2. Input SHA-256 digests were
`fc6d2ea888862e6b26d53fb877ab712324726eb8f44eb6baf076c64a31f1c3fb`
for the ROM and
`b6c45d69829b1b0416ada798353805099d57b8bef9093b85a8319fe5373595d5`
for the ISO.

| Time to first prompt | Median | Range over seven trials |
| --- | ---: | ---: |
| QEMU TCG | 0.266 s | 0.235–0.317 s |
| Baseline | 5.698 s | 5.202–6.094 s |
| Shadow fetch and bootstrap batching | 3.639 s | 3.140–3.901 s |

All seven candidate prefixes matched both references. The combined
change cut median elapsed time by 36%. In a separate paired run the
shadow fetch change alone cut the median from 5.879 s to 4.571 s.
Compare within each run because host speed varies.

In the first ten million steps, 80 of 158 guest PC samples fell on page
`0xe9000`. The new path reads an eight-byte word from live shadow RAM
only when read permission covers it and VGA does not claim it. Reads
across a 16 KiB boundary still use the bus. The single-CPU bootstrap
loop returns to the host runner on an event, a mode switch or the
caller’s budget. It advances clocks and samples interrupts every step.
Dual-CPU bootstrap still returns after each step.

With the same warm-up and alternating order, ten million steps including
checkpoint output took a median 3.482 s before and 1.990 s after.
All checkpoints had SHA-256
`05a7820544de31d94f8e0b4c78edeed5912ab3e64a8915824a0dbe1bebe1ce68`,
including a run with profiling and progress every million steps.
Two restores matched through the next 78 serial bytes. These numbers
apply to this boot path only.

## Compare two-core firmware startup

Use the same setup and run the following command to change the ISO
trials to two cores. Keep the three single-CPU ROM preflight checks.
Both OsEmu builds must support `--smp=2`. QEMU uses one socket,
two cores and one thread per core.

```sh
timeout -k 5 600 build/boot-bench/boot_bench --smp=2 >build/bench/dual.csv
```

The trial includes bringing up the application processor under
SeaBIOS and parking it before ISOLINUX runs. Linux SMP performance
requires a separate test. A build with the old fixed quantum can
exhaust the 40-million-step budget in a
[firmware lock loop](../../docs/smp.md#check-seabios-spin-lock-progress).
That build failed the warm-up trial here, after QEMU reached the
prompt. A zero duration for the remaining runner means it was skipped.
Discard all output from failed runs.

### Measured bootstrap batching

Both runners used the scheduler with PAUSE handoff and the optical
PIO path. The candidate also allowed quiet dual-CPU bootstrap grants.
The reference retained one-step grants for dual CPUs. The builds
used release Omega `67a11e155d7`, Silicon `a3aad0c` with the PAUSE
prototype, and OsEmu `39bc646` plus those changes. Pin the benchmark
to CPU 4 with `taskset -c 4`. Other work continued on separate CPUs.
Use QEMU 10.0.13 TCG and the Alpine 3.22.2 virt ISO. Values below are
median seconds and ranges over seven measured trials per configuration.

| CPUs | QEMU | Reference | Candidate | Candidate / QEMU |
| --- | ---: | ---: | ---: | ---: |
| 1 | 0.263 (0.206–0.289) | 3.076 (2.946–3.262) | 3.048 (2.885–3.384) | 11.6× |
| 2 | 0.242 (0.206–0.284) | 6.386 (5.990–7.285) | 3.452 (3.364–3.667) | 14.3× |

Median time fell 46.0% on two CPUs. Single-CPU ranges overlap.
OsEmu serial prefixes agreed in every trial. The QEMU prefix differed
in four single-CPU trials and five dual-CPU trials. A separate capture
reproduced a difference at byte 155. QEMU printed the second ISOLINUX
banner before the final letter of the first banner. All reached the
prompt. The harness records the first difference without normalizing it.

A fixed-work check with `--ram=128 --smp=2 --progress=1000000
--steps=20000000 --map-iso build/bench/alpine.iso` produced identical
serial and diagnostic files for both runners. Both returned 1 at the
budget with RIP `0x10686c`, AP1 steps 673. A dual save at ten million
steps returned 2 because both CPUs had yet to enter long mode.

## Cathedral cold boot

Use the [Linux kernel replay](../../docs/cathedral.md#linux-x86-64-kernel-replay-and-cold-timing)
to stage a GPT disk with the smoke kernel. Keep the two reset runner
links and QEMU link from the first section. This mode uses 256 MiB,
one CPU, a PIIX disk and a 4 MiB OVMF pair. It does not need the
Alpine ISO, SeaBIOS or synthetic ROMs.

```sh
ln -s "$(realpath "$CODE")" build/bench/code.fd
ln -s "$(realpath "$VARS")" build/bench/vars.fd
ln -s "$(realpath "$D/kernel.raw")" build/bench/kernel.raw
sha256sum build/bench/{code.fd,vars.fd,kernel.raw,baseline,candidate}
omega build --compare-tests --build-dir build/boot-bench tools/boot-bench/build.omg
timeout -k 10 660 build/boot-bench/boot_bench --cathedral >build/bench/cathedral.csv
```

Require exit 0 and four rows after the header. Discard warmup row 0
and compare medians of rows 1–3. Each trial starts three processes
in the same order as the Alpine benchmark. Time runs from process
creation through serial EOF. The OsEmu firmware read into the parent
buffer occurs before timing. Sending CODE down the pipe is timed.
QEMU opens CODE read-only and uses throwaway overlays for VARS and
the GPT disk. Both OsEmu runners load fresh copies each time.

Every process must return its debug-exit status and pass the shared
boot checker, including both OVMF handoff lines and all 27 kernel
markers. The two OsEmu transcripts must also match byte for byte.
The first QEMU difference is expected in the firmware disk model.
Use `boot_check --cold-tcg` on a separate QEMU serial capture for
diagnostics and `boot_check --cold` on either OsEmu capture. The
external timeout bounds stalled children. A failed run may leave a
partial CSV, which must be discarded.

### Distinguish cursor commands from reordered output

On Linux x86-64 with Omega 67a11e155d7 the prompt, offset and
cursor tests passed in Psi and native execution. In an Alpine run
on CPU 4, five of seven measured QEMU captures matched through the
prompt. The other two first differed at byte 155 and were not
cursor-only differences. All seven baseline comparisons matched.

In separate QEMU captures the first banner sometimes ended in
`et a` with the final `l` and line ending delayed until after the
second banner. This reproduced the first difference at byte 155.
Other captures contained cursor positions within the banner. The
CSV records the first raw difference even if later bytes realign.
It does not certify identical serial behavior across emulators.

## Boot the stock Alpine ISO to a shell

Use the same `bios.bin`, stock Alpine virt 3.22.2 x86-64 `alpine.iso`,
`qemu` and `candidate` links as above. These modes run one new guest
per invocation, with 512 MiB, one CPU, no NIC or writable disk and the
RTC set to 2026-12-28. They leave the ISO unchanged. These longer runs
are independent of the short ROM checks. Use the same host CPU and
avoid concurrent benchmark runs. The TCG mode replaces the diagnostic
file `build/bench/shell.serial` on each invocation.

```sh
timeout -k 5 5400 build/boot-bench/boot_bench --shell-tcg >build/bench/tcg-shell.csv
timeout -k 5 5400 build/boot-bench/boot_bench --shell >build/bench/osemu-shell.csv
```

Each row gives the stage and cumulative host microseconds since just
before process creation. Require exit 0 and all nine stages. Taking
differences of consecutive timestamps avoids including previous stages.

| Stage | Required serial output |
| ---: | --- |
| 0 | ISOLINUX line starting with `boot:` |
| 1 | `localhost login:` |
| 2 | Root shell prompt |
| 3 | Architecture line `x86_64` |
| 4 | Alpine release line `3.22.2` |
| 5 | Arithmetic result `BIOS-42` |
| 6 | Second shell prompt |
| 7 | POSIX checksum and length `3018728591 1048576` |
| 8 | Completion marker `RUN-72` |

The driver enters `virt console=ttyS0,115200 nokaslr` at the boot
prompt and logs into the live system as root. It runs these commands
in sequence. The expected answers do not occur in the command echo.

```sh
uname -m; cat /etc/alpine-release; echo BIOS-$((6*7))
dd if=/dev/zero bs=4096 count=256 2>/dev/null | cksum; echo RUN-$((9*8))
```

Report time to stage 2 separately from the command interval (stage 8
minus stage 6). The latter includes serial input, process creation,
the pipe, checksum and output. QEMU uses a host-driven serial pipe,
while OsEmu uses its deterministic dialog and a 14-billion-step cap.
The serial matcher reads at most 256 KiB. At the ISOLINUX prompt,
TCG input waits for each printable byte to echo before sending the
next. This consumes at most 256 additional bytes before sending CR.
A whole-line write previously lost the end of the selection on a
cold boot. That trial was discarded. Use an external timeout for a
silent guest. If the run stops after stage 0, inspect the TCG serial
log for a lost boot selection. Discard incomplete runs.

### Repeated file checksum

Use the same media and links. These modes boot once per invocation
and run six checksums in the guest. Pin each process to the same
host CPU. Run the two commands sequentially.

```sh
timeout -k 5 5400 build/boot-bench/boot_bench --file-tcg >build/bench/tcg-file.csv
timeout -k 5 5400 build/boot-bench/boot_bench --file >build/bench/osemu-file.csv
```

Require exit 0 and stages 0 through 14 in order. Stages 0 through 6
are identical to the stock shell check. The guest concatenates eight
copies of its own `/bin/busybox` into `/tmp/bench`. Stage 7 matches
`FILE-72` after preparation. Stages 8 through 13 each require an
entire result line of `2739676990 6469696 /tmp/bench`. These values
depend on the pinned Alpine ISO. Stage 14 requires `RUN-72`.

Exclude the first checksum. Subtract the preceding timestamp from
each timestamp at stages 9 through 13. Report all five intervals and
their median. Each includes the shell loop, launching cksum, file reads,
computation and serial output. Report boot time separately. The
[checkpoint experiment](../../docs/seabios.md#replay-a-checksum-from-the-stock-live-shell)
includes restore time and uses different timing boundaries.

### Compare IDE transports on the live ISO

Run `--shell-dma` or `--file-dma` to enable the optional
[PIIX bus master](../../devices/ide/#bus-master-ide) in OsEmu. The
historical `--shell` and `--file` modes keep the PIO controller.
The DMA variants add only `--piix-dma` after the RAM option. They
use the same media, BIOS, clock, guest commands, time limits, verdicts
and CSV stages. QEMU modes continue to use the standard PC machine.

For the repeated file test, use a single reset executable for both
OsEmu invocations and pin all three processes to the same host CPU.
Run each from the directory containing the links described above.

```sh
set -e
for mode in file-tcg file-dma file; do
    timeout -k 5 5400 build/boot-bench/boot_bench "--$mode" >"build/bench/$mode.csv"
done
```

Each mode boots a new guest. Compare stage 2 separately from the five
warm checksum intervals. The file lives in guest RAM by the time the
checksums run. A difference in checksum time alone cannot establish
a change in disk throughput. These modes test controller exposure and
guest behavior. The guest driver decides when to use DMA.
