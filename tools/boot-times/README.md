# Check live Alpine benchmark results

Use the [boot benchmark](../boot-bench/#boot-the-stock-alpine-iso-to-a-shell)
to capture complete runs. Keep the same workload, firmware, ISO, RAM and
host CPU across runs. Check each process exit status before consuming
its CSV. Collect 1, 3 or 5 pairs. Keep the header on every CSV and
concatenate each reference followed by its candidate. There is no
runner identity in the CSV, so the order matters.

```sh
set -e
omega build --compare-tests --build-dir build/boot-times tools/boot-times/build.omg
cat build/bench/tcg-file.csv build/bench/osemu-file.csv >build/bench/pair.csv
build/boot-times/boot_times --file <build/bench/pair.csv
```

For the [USB and audio run](../boot-bench/#usb-enumeration-and-hd-audio-playback)
use `cat build/av/tcg.csv build/av/osemu.csv | build/boot-times/boot_times --devices`.

The first row reports time to the root shell (stage 2) in microseconds.
The second measures one of these intervals.

| Mode | Required stages | Workload |
| --- | --- | --- |
| `--shell` | 0–8 | Stage 8 minus 6, including the pipe, checksum and serial I/O. |
| `--file` | 0–14 | Median of the five differences from 9 minus 8 through 13 minus 12. Excludes preparation and the first checksum. |
| `--devices` | 0–9 | Stage 8 minus 7, including the probe disk read and ALSA drain. Excludes the enumeration sleep. |

For multiple pairs each column uses the median across runs for that
phase. A ratio of 1,000 means a tie. Ratios are rounded to the nearest
thousandth for display. Each verdict compares the original medians.
Keep all input files to inspect variation. A single pair is a smoke
test and gives no estimate of run-to-run variation.

* Exit 0 means both candidate medians were at most twice their references.
* Exit 1 means at least one phase missed the target. Both rows are emitted.
* Exit 2 means invalid arguments, read failure or malformed input.
  The parser expects the exact header, LF line endings, consecutive
  stages and strictly increasing positive timestamps of at most 12 digits.
  The entire batch is limited to 8,192 bytes.

The tool checks timing records only. It relies on the runner for guest
validation and cannot detect a failed process that emitted every row.
