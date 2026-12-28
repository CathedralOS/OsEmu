# Inspect or extract an OSFC checkpoint

Use this Omega tool to recover individual disks and firmware files from
a [cold PC checkpoint](../../machines/cold_checkpoint/). Supply a trusted
checkpoint path. The tool reads the saved bytes into private pages.
It does not run the CPU, allocate guest RAM or require the original ISO.

`--info` reports the CPU count and prints `primary_external=1` when
the primary disk is [stored separately](../../apps/desktop/#keep-a-sparse-primary-disk-outside-the-checkpoint).
In that case the displayed disk size describes the external file.
Inspection validates the binding in the checkpoint. Restore checks
the external file itself. `--primary` returns 2 with empty stdout for
an external disk. VARS, CODE and the secondary remain extractable.

```
omega build --compare-tests tools/osfc/build.omg
omega build --build-dir build/osfc tools/osfc/build.omg
build/osfc/osfc --info build/picker.osfc
build/osfc/osfc --code build/picker.osfc > build/recovered-code.fd
build/osfc/osfc --vars build/picker.osfc > build/recovered-vars.fd
build/osfc/osfc --primary build/picker.osfc > build/recovered-esp.raw
build/osfc/osfc --secondary build/picker.osfc > build/recovered-data.raw
```

For small inputs use `omega run tools/osfc/build.omg -- --info FILE.osfc`.
Redirect each output to a new path.
Shell redirection truncates an existing destination before the tool runs.
Keep output only on exit status zero.

`--info` reports decimal counts including the cumulative step, retired
instructions, RIP, memory and firmware sizes. The storage section identifies
the controller, current firmware boot preference and disk format.
`boot=firmware` leaves boot order to the guest firmware. Sectors are
512 bytes. Sparse pages are 64 KiB. `stored_bytes` gives the exact length
of an extraction. For an OSAD primary, use a matching filename.

```
build/osfc/osfc --primary build/alpine.osfc > build/recovered.osad
```

The OSAD stream contains the page table information and allocated data
needed for a new boot. The [converter](../osad-raw/) can expand it to a
raw disk if needed. Extracted disks reflect writes already committed to
the emulated drive. The running filesystem may still have cached writes
in RAM. Resume the guest and sync the filesystem before taking the
checkpoint when you need a clean disk image.

The tool checks the container checksum, CPU header and checksum, RAM and
VGA page records, storage sizes and any embedded OSAD streams before
writing. An invalid checkpoint or absent drive returns 2 with no payload.
These checks do not authenticate a file or prove that every device can
resume. Use the original ISO for a complete machine restore.

The two-disk Cathedral user-picker checkpoint produced firmware CODE,
primary and secondary disks identical to their original files. An Alpine
checkpoint yielded a 3,672,576-byte OSAD for a 64 GiB SATA disk with 56
allocated pages. Missing and truncated inputs produced no output.
