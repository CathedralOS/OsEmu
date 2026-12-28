# PC real-time clock and CMOS

`rtc.reset(memory_mib)` creates a deterministic image with a good battery
and a calendar set to Saturday, 2000-01-01 at midnight. It initializes
conventional and extended memory fields for a single CPU with up to 4 GiB
of contiguous RAM. The initial CMOS checksum covers offsets 10h through
2Dh. Firmware owns later checksum updates.

For a two-core board, call `rtc.set_dual(@mutable clock, true)`
after resetting the clock. CMOS byte 5Fh holds the processor count
minus one. The setting leaves the checksum unchanged. Preserve this
guest-writable byte when restoring an existing clock.

## Choose a boot date

The reset runner accepts `--rtc=YYYY-MM-DD` for dates in 2000 through
2099. Place it after optional `--tsc-per-pit` and before `--steps` or
the action. The initial time is midnight with weekday computed from
the date. Guest clocks advance only as the machine runs. This lets
install media check timestamps without reading the host clock.

In the [v2 checkpoint example](../../machines/cold_checkpoint/#select-the-cpu-before-boot)
insert `--rtc=2024-02-29` after the clock ratio and use `$b date -u`
in each shell. Alpine's rtc_cmos initialized Linux at 1709164801.
Both shells printed `Thu Feb 29 00:00:01 UTC 2024`. An invalid leap
day in 2025 and a date supplied with `--load` returned status 2.
On resume the date and oscillator phase come from the saved machine.

## Board interface

The board may supply a different calendar with `set_time`. The year ranges
from 0000 to 9999. Weekday is programmable independently, with Sunday equal
to 1. The clock uses Gregorian leap years and wraps the century register
after 99. No host time, time zone or daylight saving adjustment is applied.
`set_battery` controls the validity flag without erasing the caller's CMOS.
The board can save the entire `Rtc` value to preserve state across boots.

## Timing and IRQ8

Supply elapsed time through one of two interfaces.

- `tick` advances the 32,768 Hz crystal. `until_irq8` reports the next
  interrupt deadline in crystal clocks.
- `tick_pit` advances by 1,193,182 Hz PIT input clocks, carrying the exact
  fractional remainder in the device. `until_irq8_pit` returns the first
  PIT input clock that reaches the interrupt deadline.

A zero deadline means the line is already asserted or no future rising
edge is scheduled. Re-evaluate `interrupt` after every advance and port
access. Register C latches periodic, alarm and update events even when
masked. Reading C clears all three and lowers IRQ8.

## Guest interface

Port 70h selects a CMOS register and latches the NMI mask in bit 7.
Port 71h reads or writes that register. `nmi_masked` exposes the latch to
the board. The clock supports BCD or binary calendar fields, 12-hour and
24-hour time, wildcard alarms, the SET update inhibit and the eight-crystal-
clock update indication. Invalid calendar writes return false. During SET
the guest can stage a date one field at a time. Clearing SET requires a
valid combined date.

The 32 kHz oscillator selection runs the divider. Other selections stop
it. Releasing divider reset schedules the first update half a second later.
The square-wave output pin and automatic daylight saving are unimplemented.

Run `omega build --compare-tests devices/rtc/build.omg` from OsEmu.
Register behavior follows the [DS12C887 data sheet](https://www.analog.com/media/cn/technical-documentation/data-sheets/2680.pdf#page=13).
Memory fields match the [SeaBIOS CMOS fallback](https://github.com/coreboot/seabios/blob/master/src/fw/paravirt.c#L222-L237).
