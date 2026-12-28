# Cold PC storage checkpoints

The `osemu_storage_state` package encodes a 2,048-byte little-endian
OSST v1 controller record. The first supported profiles are an empty
PIIX bus and a PIIX secondary CD/DVD drive with no hard disk, including
an empty tray. Other profiles fail explicitly.

Call `storage_state.save` with the IDE controller, SATA controller,
optical SATA controller, disc length in bytes and a mutable output
slice of exactly `storage_state.SIZE` bytes. Call `restore` with
mutable controllers and a read-only input slice. Both return a boolean
and leave the output or target unchanged on failure.

Prepare the same device topology before restoring, including PIIX
`fixed_ports`, SATA address width and the original disc. The enclosing
checkpoint binds the actual media contents, RAM and integrity of the
record. It also owns the board's pending interrupt synchronization
flag. OSST alone cannot distinguish images of equal length.

Bytes 0–63 identify the format, topology and expected medium sizes.
Bytes 64–239 embed a full [OSCD v1 record](../ide/optical_state.omg)
including PIIX registers and the ATAPI task file. Its decoder checks
partial packets, transfer position, byte limits and outstanding
metadata replies before publishing the state. The remaining bytes
are reserved and must be zero for these profiles. Restore validates
the entire canonical encoding before committing the decoded fields.

```
omega build --compare-tests devices/storage_state/build.omg
```
