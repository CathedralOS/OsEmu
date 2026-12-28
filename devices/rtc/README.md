# PC real-time clock and CMOS

`rtc.reset(memory_mib)` creates a deterministic image with a good battery
and a calendar set to Saturday, 2000-01-01 at midnight. It initializes
conventional and extended memory fields for a single CPU with up to 4 GiB
of contiguous RAM. The initial CMOS checksum covers offsets 10h through
2Dh. Firmware owns later checksum updates.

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
