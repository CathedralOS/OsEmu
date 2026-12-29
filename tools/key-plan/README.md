# PS/2 command plans

Generate the argument value for the reset runner's
[`--save-at` input schedule](../../docs/reset-frame.md). The tool prints
one line to stdout. It does not evaluate the command or send input.

From the OsEmu root on Linux x86-64, run

```sh
omega build --compare-tests --build-dir build/key-plan tools/key-plan/build.omg
build/key-plan/key_plan STEPS GAP TEXT [--delay=N] [--enter]
```

Quote the text as a single shell argument. For example, to replay
`uname` on a [FreeBSD](../../docs/freebsd.md) shell checkpoint with a
US keyboard layout and Caps Lock off, use

```sh
PLAN=$(build/key-plan/key_plan 80000000 4000000 uname --enter) || exit 1
build/reset/osemu_reset --ram=1024 --load --save-at="$PLAN" \
  --map-iso build/freebsd/FreeBSD-15.2-RELEASE-amd64-bootonly.iso \
  <build/freebsd/shell.osfc >build/key-plan/uname.osfc
```

The first event presses U without Shift at step 0. The next releases
it at step 4,000,000. Enter is pressed at step 40,000,000 and released
at 44,000,000. The remaining 36,000,000 steps let the guest respond.

* `STEPS` is the run budget. `GAP` is the positive number of attempts
  **between edges**, including modifier presses and releases. The optional
  `--delay=N` sets the first edge relative to the start of the run.
  Use decimal numbers up to 1,000,000,000,000. The final edge must
  precede the budget. Allow enough time for guest keyboard polling.
* `TEXT` accepts printable US ASCII, including spaces and punctuation.
  Shift stays down across consecutive shifted characters. An empty
  argument with `--enter` presses Enter alone. For example,
  `build/key-plan/key_plan 30000000 1000000 'echo "$PATH"' --delay=500000 --enter`
  types the dollar sign and quotes literally for the guest shell.
* A plan holds at most 64 events. Each character and optional Enter
  costs two events. Each run of shifted characters costs two more.
  Unsupported input, invalid timing or exceeding capacity returns
  status 1 with a diagnostic on stderr and no plan on stdout.

The schedule describes keyboard input only. To compare with QEMU, use
the same guest prompt, layout and key sequence. Inspect guest output
before treating the command as completed.
