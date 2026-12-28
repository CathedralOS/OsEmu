# PL031 real-time clock

This device follows the always-running PrimeCell PL031 profile of
[QEMU virt](https://github.com/qemu/qemu/blob/master/hw/rtc/pl031.c).
It has no host clock dependency. The [ARM64 board](../../machines/virt/board.omg)
starts the counter at 1,767,225,600 seconds since the Unix epoch, which
is 2026-01-01 00:00:00 UTC. Each 62,500,000 virtual ticks advances the
32-bit counter by one second. The fractional remainder survives guest
time loads, WFI skips and checkpoints.

The board maps a 4 KiB page at `0x09010000` and routes SPI 2 to GIC
interrupt ID 34. The [device tree](../../firmware/arm64/tree.omg)
advertises the standard [Linux PL031 binding](https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/rtc/arm%2Cpl031.yaml).
Only naturally aligned register offsets are accepted. The board masks
subword values and rejects instruction fetches and 64-bit accesses.

| Offset | Register | Action |
| --- | --- | --- |
| 0x00 | RTCDR | Read current seconds |
| 0x04 | RTCMR | Read or replace the match value |
| 0x08 | RTCLR | Load seconds or read the last load |
| 0x0C | RTCCR | Read one, writes ignored |
| 0x10 | RTCIMSC | Enable IRQ output with bit zero |
| 0x14 | RTCRIS | Read the latched match |
| 0x18 | RTCMIS | Read the IRQ output |
| 0x1C | RTCICR | Write one to acknowledge |
| 0xFE0–0xFFC | ID | PrimeCell and peripheral identifiers |

Setting the load or match register to an equal value latches the event
immediately. A masked event is retained. Clearing it while the values
are equal schedules the next match after the counter wraps. The board
limits CPU windows and idle skips to the next visible interrupt edge.

OSAV v2 adds six little-endian 64-bit fields after the v1 device block,
in order of counter, alarm, last load, phase, interrupt enable and raw
status. Invalid register widths, phases and flag encodings are rejected
before publishing state. A board without a clock continues to emit v1.

```
omega build --compare-tests devices/pl031/build.omg
omega build --compare-tests machines/virt/build.omg
```
