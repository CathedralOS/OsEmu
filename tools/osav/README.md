# Inspect ARM64 checkpoints

Use `osav` to inspect a local OSAV v1–v8 checkpoint before resuming
the [ARM64 board](../../docs/arm64.md). Keep inputs and outputs private.
A checkpoint can contain credentials, guest memory, files and firmware
variables. Checksums detect accidental changes and provide no authentication.

Build from the OsEmu checkout. The optional last argument names a regular
OSAV file. Omit it to read a decompressed checkpoint from standard input.

```
omega build --compare-tests --build-dir build/osav tools/osav/build.omg
build/osav/osav --info ready.osav
build/osav/osav --pc ready.osav
build/osav/osav --disk ready.osav >guest.raw
build/osav/osav --vars firmware.osav >variables.fd
gzip -dc install.osav.gz | build/osav/osav --verify-target=install.osad
```

The tool validates the outer checksum, geometry, CPU, device fields,
nonzero RAM page records and applicable firmware and target headers
before emitting output. Invalid input, unavailable components and I/O
errors return status 2 with a diagnostic on standard error. The tool
never starts the CPU or opens a disk for writing. Use a new output path
for extraction because shell redirection truncates an existing file.

* `--info` emits one `name=value` per line. Counts are decimal. PC and
  FNV-1a hashes use hex. Step, retired instructions, CPU cycles and timer
  count can differ. RAM page counts use 4 KiB pages. Target capacity and
  allocation count 64 KiB pages, and sectors count 512-byte units.
* `--pc` lists the instruction word at the saved PC, marked `=>`, and four
  neighboring words on each side. Each row shows its virtual address and,
  when available, its physical address and the 32-bit A64 encoding. A
  `tlb` suffix indicates a saved instruction translation. On a miss the
  inspector uses Silicon's page walker with the saved execution level
  and control registers. It reads page tables and instructions directly
  from sparse records. No board or second guest memory allocation is
  needed. Omitted pages read as zero. The listing reports an alignment
  fault, a translation syndrome or an address outside RAM where applicable.
  It never issues a device read or consults an external firmware image.
* `--vars` extracts the complete 64 MiB private variable bank from a
  firmware checkpoint. Controller commands in progress remain in OSAV.
* `--disk` extracts an embedded primary disk byte for byte. External
  media and the detached target have no embedded disk bytes to extract.
* `--verify-target=FILE` checks the OSAD's sector count, original page
  budget, allocation count and expected checksum against the OSAV. It
  reads every disk record in order, checks padding, recomputes the
  checksum and checks EOF. Success emits the summary followed by
  `target_verified=1`. A disk with a subsequently increased write budget
  belongs to its new checkpoint.

The inspector buffers one OSAV up to the board's 4 GiB RAM profile plus
record overhead. It checks a separate OSAD one record at a time, without
allocating a second sparse arena. Firmware code and external boot media
hashes identify the original inputs. Only an actual resume checks those
files against their saved hashes.

## Verification

A direct Alpine v1 checkpoint reproduced the original 8,544,256-byte
SquashFS image. A v7 checkpoint after 20 firmware instructions reproduced
the initial variable bank and verified an OSAD with 87 allocated pages.
The same invocation rejected a different disk. A gzip stream from the
[Ubuntu Server ARM64 installer](../../docs/arm64-ubuntu.md) at step
226123103427 verified a v8 checkpoint and its 32 GiB logical target
without loading the installation ISO.

On another installer checkpoint, the serial stop reported an unsupported
instruction while configuring the first partition. The inspector recovered
the same word from the saved EL0 mapping.

```
=> va=0x0000c19388f3fcdc pa=0x000000004d4cecdc word=0x6ee0b863 tlb
```

This is `NEG V3.2D,V3.2D`. Resuming on a CPU with that instruction
implemented continued into the second partition.
