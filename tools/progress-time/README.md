# Time reset progress reports

`progress_time` timestamps complete progress lines as they arrive on
stdin. This Linux x86-64 host tool runs outside the PC. It reads the
host monotonic clock and writes CSV. The guest receives no input from
the observer. Use Bash so that a failing command in the pipeline
cannot be hidden by a successful observer.

```bash
set -euo pipefail
umask 077
omega build --compare-tests --build-dir build/progress-time tools/progress-time/build.omg
D=$(mktemp -d build/timing.XXXXXX)
R=build/reset/osemu_reset
T=build/progress-time/progress_time
# Use start.osfc from the SeaBIOS decompression recipe.
"$R" --ram=512 --load --profile --progress=1000000 --save-at=50000007 \
  --map-iso build/bench/alpine.iso <start.osfc 2>&1 >"$D/timed.osfc" |
  tee "$D/timed.log" | "$T" >"$D/timing.csv"
"$R" --ram=512 --load --profile --progress=1000000 --save-at=50000007 \
  --map-iso build/bench/alpine.iso <start.osfc >"$D/control.osfc" 2>"$D/control.log"
cmp "$D"/{control,timed}.osfc
cmp "$D"/{control,timed}.log
wc -l "$D/timing.csv"
```

The [decompression checkpoint](../../docs/seabios.md#replay-kernel-decompression-from-the-live-iso)
starts at step 120 million. Expect a header and 50 records. The order
of the two output redirections matters. The diagnostic stream goes to
the pipe and the binary checkpoint goes to its own file.

* `elapsed_us` is time since observer startup in microseconds. Subtract
  consecutive rows to measure an interval. The first observation can
  include loading the checkpoint. Final serialization is outside the
  last interval.
* `step`, `rip` and `cr3` retain the reset runner's hexadecimal values.
  The address describes the boundary. Use a separate sampled profile
  to attribute work inside the interval.
* The parser accepts the fixed reset prefix through `ticks=`. It ignores
  other lines, including secondary CPU reports. A missing final newline
  discards the incomplete record. Exit 1 means an I/O failure or no
  valid report. Keep the raw log to check the record count and spacing.

Pipe buffering and host scheduling can bunch observations. Replaying
a saved log measures the reader. Use live output and confirm any
performance claim with an uninstrumented paired run.
