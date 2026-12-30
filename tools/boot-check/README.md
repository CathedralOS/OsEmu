# Check a Cathedral serial transcript

Build with `omega build --compare-tests --build-dir build/boot-check tools/boot-check/build.omg`. Feed a complete capture to standard input. Require exit 0. Use `--full` for direct kernel entry and `--cold` for an OsEmu PIIX boot through OVMF. The [kernel replay guide](../../docs/cathedral.md) covers both paths.

Use `--cold-tcg` for QEMU's PIIX disk model QM00001 with OVMF
and the complete kernel smoke workload. It requires both QEMU disk
handoff lines and the same 27 stages as `--cold`. Swapping the
two profiles fails at the first line. The [cold boot benchmark](../boot-bench/#cathedral-cold-boot)
uses these checks directly.
