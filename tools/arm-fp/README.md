# ARM64 floating-point comparison

Generate one bare A64 program and execute the same bytes on OsEmu and
QEMU. The program runs 15,616 cases, writes Q0 and FPSR through the
PL011 and requests PSCI system off. Each result is 20 bytes, with the
16 register bytes followed by the four status bytes in little-endian
order. FPSR starts at zero on every case.

From the OsEmu checkout, run the generator's unit tests, build the
emulator and compare the two binary serial streams.

```
omega build --compare-tests --build-dir build/arm64/fp tools/arm-fp/build.omg
omega build --build-dir build/arm64/fp/emu apps/arm64/build.omg
cd build/arm64/fp
./arm_fp >fp.Image
emu/osemu_arm64 --raw <fp.Image >osemu.bin
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 128M -nodefaults -display none -serial file:qemu.bin -kernel fp.Image
cmp osemu.bin qemu.bin
wc -c osemu.bin qemu.bin
shasum -a 256 osemu.bin qemu.bin
```

The native generator and `omega run tools/arm-fp/build.omg` at the
repository root produced identical 999,728-byte images. OsEmu and
QEMU 11.0.2 emitted identical 312,320-byte streams with SHA-256
`c7811ddff7ea2bab18f6383742b17a8a2fa50517a72d32d62b6d2ce4494f7693`.
OsEmu retired `0xc6408` instructions and stopped at `0x402f4128`.

## Comparison masks and unary operations

For 15,104 more cases, repeat the comparison with `--masks` from
the same build directory. This also checks that inactive lanes are
cleared and an unordered comparison returns a zero mask.

```
./arm_fp --masks >masks.Image
emu/osemu_arm64 --raw <masks.Image >masks.bin
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 128M -nodefaults -display none -serial file:qemu-masks.bin -kernel masks.Image
cmp masks.bin qemu-masks.bin
wc -c masks.bin qemu-masks.bin
shasum -a 256 masks.bin qemu-masks.bin
```

This 966,960-byte image also matched the output of
`omega run tools/arm-fp/build.omg -- --masks` at the repository root.
QEMU 11.0.2 and OsEmu produced identical 302,080-byte streams with
SHA-256 `8f80b74f1657a2a846aa382eabc875a1f81025da1252485cb1ec26c4ec412faa`.

## Conversions and vector immediates

For 16,128 cases of signed and unsigned conversions, rounding and
immediate expansion, run this comparison in the same directory.

```
./arm_fp --convert >convert.Image
emu/osemu_arm64 --raw <convert.Image >convert.bin
qemu-system-aarch64 -machine virt,accel=tcg,gic-version=2 -cpu cortex-a53 -smp 1 -m 128M -nodefaults -display none -serial file:qemu-convert.bin -kernel convert.Image
cmp convert.bin qemu-convert.bin
wc -c convert.bin qemu-convert.bin
shasum -a 256 convert.bin qemu-convert.bin
```

The native generator and `omega run tools/arm-fp/build.omg -- --convert`
at the repository root produced identical 1,032,496-byte images.
QEMU 11.0.2 and OsEmu emitted identical 322,560-byte streams with
SHA-256 `9ddfdf7ca4e913e2f2c57c7752f629856f213d7b08bebf647cd26f5b25509bd4`.
OsEmu retired `0xccc08` instructions and stopped at `0x402fc128`.

## Locating a difference

For byte N reported by `cmp`, the zero-based case is
`floor((N - 1) / 20)`. In the image, its instruction is at offset
`312 + 64 * case`, followed eight bytes later by two 16-byte source
literals. The form is `floor(case / 256)`.

| Forms | Shape | Operations in order |
| --- | --- | --- |
| 0–10, 11–21, 22–32 | 2S, 4S, 2D | FADD, FSUB, FABD, FMUL, FDIV, FMAX, FMIN, FMAXNM, FMINNM, FMLA, FMLS |
| 33–46, 47–60 | S, D | FABD, FMAX, FMIN, FMAXNM, FMINNM, FNMUL, FMUL, FDIV, FADD, FSUB, FMADD, FMSUB, FSQRT, FCVT |

With `--masks`, forms 0–12, 13–25 and 26–38 are 2S, 4S and 2D.
Forms 39–48 and 49–58 are scalar S and D. Each group starts with
FCMEQ, FCMGE, FCMGT, FACGE and FACGT on two registers. The next five
compare against zero using FCMEQ, FCMGE, FCMGT, FCMLE and FCMLT.
The vector groups end with FABS, FNEG and FSQRT.

With `--convert`, forms 0–11, 12–23, 24–35, 36–47 and 48–59 cover 2S,
4S, 2D, S and D. Each group runs SCVTF, UCVTF, FCVTZS, FCVTZU,
FCVTMS, FCVTMU, FCVTPS, FCVTPU, FCVTNS, FCVTNU, FCVTAS and FCVTAU.
Forms 60–62 sweep all 256 FMOV immediates in 2S, 4S and 2D.

The low lane sweeps all pairs of 16 chosen bit patterns, including
signed zeros, subnormals, infinities and both kinds of NaN. The
upper lanes vary with the case number. The destination overlaps
the first source. The two operand indices select one of four
FPCR.FZ and FPCR.DN combinations per pair. The FPCR rounding mode
stays nearest-even. Conversion instructions with an explicit mode use it.
This checks a finite set of inputs and combinations.

[The guest emitter](../arm-guest/image.omg) is shared with the
[integer shift comparison](../arm-shifts/).
