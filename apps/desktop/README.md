# OsEmu desktop

Continue a trusted [OSFC checkpoint](../../machines/cold_checkpoint/) in a
native Omega window. The headless runner can handle the long firmware and
installer boot once. Open the resulting file repeatedly to try different
inputs from the same state. Each session has its own RAM, firmware variable
store and writable disks. Keep checkpoints private.

## Start a session

Run from the OsEmu checkout. For Cathedral use the
[two-disk desktop build](../../docs/bundle.md#cold-boot-the-desktop)
and its `STOCK`, `OUT`, `VARS` and `CODE` paths.

```
omega build --build-dir build/reset apps/reset/build.omg
omega build --build-dir build/desktop apps/desktop/build.omg
build/reset/osemu_reset --save-at=6000000000 --secondary "$STOCK/guest.raw" \
  "$VARS" "$OUT/desktop.raw" < "$CODE" > build/picker.osfc 2> build/picker.log
build/desktop/osemu_desktop --save build/picker.osfc > build/next.osfc
build/desktop/osemu_desktop build/next.osfc
```

For an optical boot, pass the original ISO as the second path. Repeat
`--cpu=x86-64-v2` only if used for the initial boot. RAM size and storage
topology come from the file.

```
build/desktop/osemu_desktop --cpu=x86-64-v2 build/alpine.osfc build/apic.iso
```

Use `--reboot` to follow guest resets through the firmware on the same
disks. A reset clears held input and starts a new boot with the same
RAM and clock. Saving is available again after the CPU reaches long mode.
Close the window to stop. `--steps=N` stops after N additional machine
steps. `--save` writes a new OSFC to stdout on close or at that limit.
Always redirect it to a **different** path. Keep the result only on exit
status zero. Serial bytes and diagnostics go to stderr. A guest shutdown,
unhandled operation or pending host release prevents saving. Without
`--save`, all edits to disks and VARS end with the session.

## Display and input

The frontend polls between batches of at most 32,768 steps and samples the
VBE viewport at roughly 30 Hz. Host time only schedules presentation. The
guest clock advances through the PC runner. The native surface accepts
8, 15, 16, 24 and 32 bpp modes up to 8192 pixels per axis within the VGA
memory limit. Disabled VBE displays black. Legacy text and planar modes
are outside this path.

Physical keys feed PS/2 scan set 2. The guest can select translation.
Mouse movement is relative to the last client position, with no pointer
lock. Wheel and side buttons follow guest negotiation. Losing focus releases
held input, with retries for a full i8042 FIFO. New key presses and motion
can be dropped under pressure. Pause, Print Screen and text composition
are unsupported. Native desktop shortcuts may stay with the host.

## Check determinism

`--hidden` requires an explicit step count. It opens a hidden native
surface, skips host input and still submits frames. It needs a graphical
session. Use `osemu_reset` on machines without a display.

```
omega build --compare-tests apps/desktop/bridge/build.omg
omega build --compare-tests apps/desktop/build.omg
build/desktop/osemu_desktop --hidden --steps=1000000 --save build/picker.osfc > build/window.osfc
build/reset/osemu_reset --load --save-at=1000000 < build/picker.osfc > build/control.osfc
cmp build/window.osfc build/control.osfc
```

On macOS arm64 this comparison passed for the full two-disk Cathedral
desktop. The frame captured one step after restoring the window checkpoint
matched the QEMU user picker byte for byte. Other matches included a
Cathedral smoke kernel, a 4 GiB Alpine guest with VirtIO block and Ethernet
and Alpine Linux after a reboot with a sparse disk, SATA
optical drive, MSI and x86-64-v2. The Alpine case used the same ISO with
both commands and `--ram=512` on the headless command. Windows x64 and
Linux x64 were cross-built. The input tests supply Omega window events
directly and check bytes read back through the guest I/O ports.
