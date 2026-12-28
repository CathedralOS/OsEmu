# ARM64 shift and widening product comparisons

Generate one bare A64 program and run it on both OsEmu and QEMU. The
guest exercises SSHR, USHR, SSRA, USRA, SRSHR, URSHR, SRSRA and URSRA.
It writes all 16 bytes of Q0 after each instruction, including the
upper half that scalar and 64-bit vector forms should clear. It then
requests PSCI system off. No firmware, disk or guest OS is needed.

Run from the OsEmu checkout. Keep each serial capture binary and separate
from status output.

```
omega build --compare-tests --build-dir build/arm64/shifts tools/arm-shifts/build.omg
omega build --build-dir build/arm64/shifts/emu apps/arm64/build.omg
cd build/arm64/shifts
./arm_shifts >shifts.Image
emu/osemu_arm64 --raw <shifts.Image >osemu.bin
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 128M -nodefaults -display none -serial file:qemu.bin -kernel shifts.Image
cmp osemu.bin qemu.bin
wc -c osemu.bin qemu.bin
shasum -a 256 osemu.bin qemu.bin
```

The native generator and `omega run tools/arm-shifts/build.omg` at
the repository root produced identical 184,592-byte images. QEMU
11.0.2 and OsEmu emitted identical 61,440-byte streams with SHA-256
`55d42c8d81a5a567056aee115b45880db1c3121f8a6f40bc2463d4740ae28dc7`.
OsEmu retired `0x25808` instructions and stopped at `0x4022d108`.

## Widening products and scalar pairwise addition

The Ubuntu Server ARM64 installer exercised `ADDP D6,V6.2D` and
`UMLAL V2.2D,V6.2S,V3.2S`. To compare these instruction families using
the same PL011 writer, repeat the lab from `build/arm64/shifts`.

```
./arm_shifts --products >products.Image
emu/osemu_arm64 --raw <products.Image >products.ours
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 128M -nodefaults -display none -serial file:products.qemu -kernel products.Image
cmp products.ours products.qemu
shasum -a 256 products.ours products.qemu
```

Cases 0–3599 exercise SMULL, UMULL, SMLAL, UMLAL, SMLSL and UMLSL.
Each group of 180 uses all three lane widths, both source halves and
five register arrangements, including an independent third register.
Cases 3600–3839 alternate the source of scalar ADDP between the
destination register and a separate register. The operands vary by
case. Each row emits the entire 128-bit destination.

The native and Psi generators produced identical images. The QEMU
and OsEmu serial captures were both 61,440 bytes with SHA-256
`8f26f010a8043024bd9b3d876e0a23cb9f4a0509edbf08851387f863c6d0db2d`.
OsEmu retired `0x25809` instructions, including the extra Q2 literal load.

## Locating a difference

For a mismatch at byte N reported by `cmp`, the zero-based case is
`floor((N - 1) / 16)`. The corresponding instruction is at byte offset
`264 + case * 48` in the image. Its encoding is also returned by
`instruction(case)` or `product(case)` in [main.omg](main.omg).

For shifts, the case number divided by 16 selects the shape and immediate.
The remainder's low four bits select accumulation, rounding, unsigned
input and a separate source register, in that order. The test covers
all legal immediate values of these instructions in both source layouts
using fixed operands chosen for lane boundaries, signs, carries and
rounding. It does not exhaust all operand values.

## Scalar register results and flags

Run the third mode from the same directory. It emits a 509,456-byte
program with 7,072 cases. Each case loads X1, X2, X3 and NZCV, executes
one instruction and sends the resulting X3 and NZCV as two little-endian
64-bit words. This includes the upper half of each W destination.

| Cases | Instructions | Coverage |
| ---: | --- | --- |
| 3,072 | Logical shifted registers | All shifts, counts and inverted operands |
| 1,152 | ADD/SUB shifted registers | LSL, LSR, ASR, all counts, with and without flags |
| 2,048 | CSEL, CSINC, CSINV, CSNEG | All 16 conditions and all 16 input flag combinations |
| 256 | MADD, MSUB | Zero, source and destination as accumulator |
| 288 | MOVN, MOVZ, MOVK | All legal halfword positions |
| 256 | ADD/SUB immediate | Both shifts, with and without flags |

```
./arm_shifts --register >register.Image
emu/osemu_arm64 --raw <register.Image >register.bin
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 128M -nodefaults -display none -serial file:register.qemu.bin -kernel register.Image
cmp register.bin register.qemu.bin
shasum -a 256 register.bin register.qemu.bin
```

OsEmu and QEMU 11.0.2 emitted the same 113,152-byte stream with SHA-256
`b9f570e7b2ec36e9a9b3bb845c74396693958bc50d91158940427fcaa18ece63`.
OsEmu stopped at `0x4027c608` after `0x4f6c8` instructions.
