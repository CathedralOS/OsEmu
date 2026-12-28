# PS/2 controller

This package models an i8042 with an enhanced keyboard and a three-button
mouse. All state lives in `ps2.Controller`. The caller supplies input events
and guest port accesses in order. There is no host I/O or clock.

## Board integration

- `reset()` starts with both clocks inhibited, interrupt enables clear, A20
  low and no pending reset. Direct-entry machines can set A20 with command
  `DF`. Firmware can use `D0` and `D1` to read and write the output port.
- Route byte accesses to `read` and `write` for ports `60` and `64` (hex).
  Check the status register before reading data. Empty reads return `FF`.
  A false write result leaves the controller unchanged, including any
  pending parameter, so the board can report or retry the access.
- Sample `irq1` and `irq12` after each access or accepted event. Only the
  first queued byte drives an IRQ. For an edge-triggered PIC, lower the
  old line on a data read before sampling again. Two consecutive bytes
  from one device need separate edges.
- Sample `a20` for the controller's gate contribution. `take_reset` consumes
  a latched active-low output write or reset pulse. The board decides how
  to combine gate sources and when to reset the machine.

## Event contract

`key` takes a set 2 make code, an E0 flag and a pressed flag. The guest
can select sets 1 and 2 or enable controller translation to set 1.
`mouse` takes relative counts with positive Y up and buttons in bits 0, 1
and 2 for left, right and middle. Each call supplies one sample. Stream
mode reports changes and remote mode accumulates motion for command `EB`.

Events return false when disabled, unsupported or unable to fit in the
64-byte queue. A rejected event never inserts a partial packet. Device
commands that require a resend return `FE` through the guest data port.

Serial line timing, autonomous key repeat, scan set 3, special multi-key
sequences, wheel extensions and controller diagnostics beyond the self and
interface tests are outside this model. Typematic, resolution and sample
rate settings are stored. The event source supplies already sampled counts
and explicit key repeats.

The auxiliary device accepts a full byte after E8h and F3h, including
values used during extension detection. A status request reports the
stored settings. This follows the [QEMU PS/2 parameter handling](https://github.com/qemu/qemu/blob/master/hw/input/ps2.c).
An Ubuntu HWE live system previously reported a failed enable after
probing rate 66h. The following command inside the same restored
[Casper guest](../../docs/ubuntu-iso.md) reproduced the warning before
the fix. Afterward the rescan completed with an acknowledged F4h on
IRQ12 and no new enable warning.

```
echo 1 > /sys/module/i8042/parameters/debug
echo -n rescan > /sys/bus/serio/devices/serio1/drvctl
sleep 1
dmesg | grep -E "i8042|psmouse" | tail -1300
```

Run `omega build --compare-tests devices/ps2/build.omg` from OsEmu. Tests
drive guest port sequences including Cathedral's input initialization.
The controller register layout follows the IBM PS/2
[system board reference](https://www.ardent-tool.com/docs/pdf/ps2_50-60_techref_ch4a_system_board_io_controllers_keyboard.pdf#page=7)
and the [keyboard scan sets](https://www.ardent-tool.com/docs/pdf/ps2_50-60_techref_ch6_keyboard.pdf#page=30).
