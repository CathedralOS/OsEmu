# ATAPI CD-ROM and DVD-ROM

`osemu_atapi` models a read-only optical drive as the secondary IDE master.
`atapi.attach(media)` borrows a caller-owned slice of 2048-byte blocks.
The drive works with a single data track and a 32-bit logical block
address. An empty, incomplete or oversized image leaves an identifiable
drive without a medium. `atapi.valid_media(size)` checks those limits.

Use [PIIX4 IDE](../ide/README.md) for PCI decode. A standalone board can
route `atapi.claims(port, width)` to `atapi.read` and `atapi.write` directly.
Sample `atapi.interrupt` after each access to update IRQ15. No host files,
timers or memory allocation are needed.

| Port | Width | Meaning |
| --- | --- | --- |
| 170h | 2 or 4 | Packet words, identification words or data |
| 171h | 1 | Error on read, features on write |
| 172h | 1 | Interrupt reason during packet I/O |
| 173h | 1 | Sector number |
| 174h and 175h | 1 | Byte count low and high |
| 176h | 1 | Device selection, slave absent |
| 177h | 1 | Status with interrupt acknowledgement, or command |
| 376h | 1 | Alternate status without acknowledgement, or control |

## Packet protocol

After reset the sector count and number are 1, and the cylinder bytes
are 14h and EBh. IDENTIFY DEVICE aborts with that signature. IDENTIFY
PACKET DEVICE returns 256 words, including the CD-ROM type, removable
bit, polled 12-byte packet protocol and transfer capabilities.

Set features to zero and write the host's maximum transfer size to the
cylinder registers before PACKET (A0h). The command sets DRQ and reason
1. The guest writes six words without an initial IRQ, as in
[OVMF's IDE packet path](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Bus/Ata/AtaAtapiPassThru/IdeMode.c#L1789-L1867).
The first command byte occupies the low byte of the first word. Within
the CDB and response, multibyte SCSI fields use big-endian order.

Each PIO data phase raises an IRQ with DRQ, reason 2 and the exact byte
count. The implementation rounds a non-final phase down to a whole word.
An odd final byte is followed by zero padding. A dword access finishes
within its current phase. A zero limit permits commands without data.
Completion clears DRQ, sets reason 3 and raises the final IRQ. Setting
nIEN masks the output pin without discarding pending state. Software
reset or DEVICE RESET discards partial transfers. See the
[QEMU ATAPI transfer implementation](https://github.com/qemu/qemu/blob/master/hw/ide/atapi.c)
for the reference byte-count behavior.

`read_words` accepts a contiguous RAM destination for consecutive
16-bit PIO reads within a single disc data phase. It checks the whole
range before copying and refuses a request that would finish the
phase. On refusal neither the drive nor RAM changes. On success only
the destination bytes, transfer cursor and remaining count change.
Read the last word through the normal data port so the controller
can advance the phase and signal IRQ15. Use the IDE wrapper for port
ownership and PCI enable checks.

With [PIIX bus mastering](../ide/#bus-master-ide), IDENTIFY also
reports MWDMA0–2 and UDMA0–2. SET FEATURES selects a mode. Set
features bit 0 for PACKET DMA. The guest sends the same six PIO
command words. A data-in reply waits for bus-master START without
raising an intermediate IRQ. The descriptor list supplies the buffer
size independently of the PIO cylinder limit. Completion raises one
IRQ with reason 3. The [cold Alpine check](../ide/#cold-linux-check)
reads the primary volume descriptor after resuming a checkpoint.

## Command coverage

- TEST UNIT READY, fixed-format REQUEST SENSE, standard INQUIRY and
  supported-pages and serial-number VPD pages.
- READ CAPACITY(10), READ(10), READ(12) and READ CD for Mode 1 user data.
  The full block range must fit before the first data phase. A zero block
  count produces no data.
- READ TOC formats 0 and 1, LBA and MSF addresses, track 1 and lead-out.
- READ DISC INFORMATION and READ TRACK INFORMATION describe a
  finalized session with one Mode 1 data track. A guest can query a
  short length first, then read the last recorded LBA using the track
  number, session number or an LBA on the disc.
  [Linux response layouts](https://github.com/torvalds/linux/blob/master/include/uapi/linux/cdrom.h#L784-L867)
  and [last recorded address lookup](https://github.com/torvalds/linux/blob/master/drivers/cdrom/cdrom.c#L2674-L2707).
- MODE SENSE(6/10) capabilities page 2Ah used by the
  [Linux optical driver](https://github.com/torvalds/linux/blob/master/drivers/scsi/sr.c#L761-L811),
  GET CONFIGURATION feature queries and polled media events.
- PREVENT/ALLOW MEDIUM REMOVAL and START STOP UNIT operate a virtual
  tray. Closing the tray restores the same borrowed medium and raises
  one unit attention when media is present. A paused machine can
  [accept a replacement image](../../tools/change-disc/) when unlocked.

Packet failures report CHECK CONDITION, the sense key in the error high
nibble and details through REQUEST SENSE. These include no medium,
invalid fields, unsupported commands, out-of-range blocks and write
protection. Successful REQUEST SENSE completion clears the saved sense.
No guest write can modify the image. The [SATA optical port](../ahci/#optical-port)
uses the same packet replies with DMA. The IDE profile omits overlapping
commands, audio, raw sector headers, subchannels, multi-track media,
drive latency and asynchronous media changes during a transfer.

## Feature discovery

GET CONFIGURATION (46h) supports all, current and single
[feature queries](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddcdrm/ni-ntddcdrm-ioctl_cdrom_get_configuration).
For a list, the starting feature is inclusive. A single query can
return a supported but inactive feature. An unknown single feature
returns the eight-byte header alone. The data length in that header
describes the full answer minus four even for a short allocation.

The [feature headers](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddmmc/ns-ntddmmc-_feature_header)
describe the profile list, core interface (2 for ATAPI or 7 for serial
ATAPI), [removable tray](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddmmc/ns-ntddmmc-_feature_data_removable_medium),
random readable 2,048-byte blocks, CD read and, on DVD-sized images,
DVD read. Opening the tray clears the current bits on the read features.
An in-flight PIIX checkpoint from the earlier profile-only implementation
can resume if its saved reply matches the old packet and medium exactly.

## DVD-ROM images

The drive selects its profile by image size, following the
[QEMU approach to bare ISOs](https://github.com/qemu/qemu/blob/master/hw/ide/atapi.c#L54-L67).
OsEmu uses 360,000 blocks as the CD limit, equivalent to 80 minutes
at 75 blocks per second. Larger images select DVD-ROM. The drive
identity string stays fixed. MODE SENSE reports DVD-ROM read support
and GET CONFIGURATION reports current profile 10h with the tray closed.
Opening the tray clears the current profile.

READ DISC STRUCTURE (ADh) reports supported formats (FFh), physical
format (00h), no copyright management or region restrictions (01h),
and blank manufacturing information (04h). The [layer descriptor](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddcdvd/ns-ntddcdvd-_dvd_layer_descriptor)
models one virtual layer starting at physical sector 30000h, even for
images larger than a physical single-layer DVD. Logical block addresses
still start at zero. The physical format request fails if the last
sector cannot fit in 24 bits. All images up to the mapped PC runner's 16 GiB
limit fit. There is no layer switching, CSS or Blu-ray support.

The 2,052-byte responses consist of a 64-byte prefix followed by zeros.
PIO emits the zeros on demand. AHCI validates the scatter/gather list
and writes only the requested response length. [PIIX checkpoints](../ide/optical_state.omg)
retain the original record size and validate each active reply by
replaying its packet against the saved medium state. Earlier CD-only
MODE SENSE and GET CONFIGURATION responses on large images are
accepted when they match the earlier profile exactly.

## Verification

From OsEmu run `omega build --compare-tests devices/atapi/build.omg`,
`omega build --compare-tests devices/ahci/build.omg` and
`omega build --compare-tests devices/ide/build.omg`. The tests use
synthetic media and real task-file transfers, including firmware-style
packet writes, split reads, error recovery, tray events, independent IRQ
acknowledgements and optical-only PCI decode.

An additional Linux 6.12.51 probe booted Alpine 3.22.2 under OVMF
with `--ram=512 --ahci-cd-msi`. An Omega guest issued three raw SCSI
queries to `/dev/sr0`. It checked a four-byte length prefix (48),
the single core feature (serial ATAPI), and the current list starting
at 10h (random readable followed by CD read). After OSFC restore the
same queries passed again, sector 16 contained `CD001` and the guest
powered off with no AHCI errors. Windows remains untested.
