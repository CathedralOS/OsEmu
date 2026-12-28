# Convert OSAD, raw and QCOW2 disks

Use this Omega utility to move a [sparse primary disk](../../devices/ata_stream/)
between OsEmu and tools that expect a raw image. Use a new destination
path each time. The first path names a regular source file.

```
omega build --build-dir build/osad tools/osad-raw/build.omg
build/osad/osad_raw --to-raw build/sata.osad build/sata.raw
build/osad/osad_raw --from-raw=256 build/sata.raw build/restored.osad
cmp build/sata.osad build/restored.osad
```

The example uses the [64 GiB SATA fixture](../../devices/ahci/#boot-through-ovmf)
with 256 MiB of write capacity. The two OSAD files were byte-identical,
including the marker on the final sector. This test ran on macOS with
the native arm64 compiler. The raw file occupied 64 KiB on disk. A blank
64 GiB image used no data blocks. Both files had the correct logical
length, 68,719,476,736 bytes.

## Export to QEMU

Write a standalone [QCOW2 v3 disk](https://www.qemu.org/docs/master/interop/qcow2.html)
directly from OSAD. There is no backing file. To check against an
independent raw export of the same disk, run these commands.

```
build/osad/osad_raw --to-qcow2 build/sata.osad build/sata.qcow2
qemu-img check -f qcow2 build/sata.qcow2
qemu-img compare -f raw -F qcow2 build/sata.raw build/sata.qcow2
```

Each allocated OSAD page maps to a single 64 KiB data cluster. The
first pass checks the OSAD stream and counts L2 tables. The second
pass writes data, cluster pointers, 16-bit reference counts and the
header. Metadata uses a single L1 cluster, a single refcount table
cluster and one L2 cluster per occupied 512 MiB region. An empty
disk uses four clusters in total. The output preserves the logical
sector count including a partially used final cluster.

QEMU 11.0.2 checked the blank disk, a 64 GiB disk with a marker in
the final sector and a 537,002,496-byte fixture crossing an L2
boundary. The last two matched their raw files. A truncated source
and an existing destination returned status 2.

To reproduce an installed guest boot, use
[`installed8.osad`](../../docs/arm64-disk.md) and replace the raw
conversion with `raw/osad_raw --to-qcow2 installed8.osad installed8.qcow2`.
In the QEMU command change the disk argument to
`if=none,file=installed8.qcow2,snapshot=on,format=qcow2,id=disk`.
The tested 8 GiB installation occupied 2,147 data clusters and
booted to `ARMSETUP login:`. The last 1,449 serial bytes matched the
OsEmu boot of the original OSAD.

## Import from QEMU

Use a stopped guest's standalone disk and select the OSAD write budget
in MiB. The first pass validates the disk before creating the output.
The second repeats the mapping and reference checks, compares the
nonzero page count and fingerprint and seals the OSAD. Allocated zero
clusters become holes.

```
build/osad/osad_raw --from-qcow2=384 build/installed.qcow2 build/returned.osad
build/osad/osad_raw --check-alpine-arm64 build/returned.osad
```

The supported profile covers these [QCOW2](https://www.qemu.org/docs/master/interop/qcow2.html)
features and limits.

- Standalone version 2 or 3, 64 KiB clusters, standard L2 descriptors,
  a single refcount table cluster and 16-bit reference counts.
- One active mapping per allocated cluster. The importer checks both
  metadata and guest data against the refcounts. The L1 entry count
  must match the virtual disk size. Version 3 zero clusters are supported.
- Up to 128 GiB **host file length** and the same virtual geometry and
  page budget as raw import. A fixed 256 KiB bitmap tracks ownership.
  A large virtual disk can have a small host file.
- No backing files, internal snapshots, encryption, compressed clusters,
  shared allocations, incompatible feature bits or autoclear features.
  The importer neither follows paths from the header nor repairs a disk.

QEMU 11.0.2 converted the 8 GiB installed Alpine disk to a fresh QCOW2.
Importing it with a 384 MiB budget passed the GPT, fallback EFI loader
and ext4 checks. A [cold ARM64 boot](../../docs/arm64-disk.md) from
the returned OSAD reached `ARMSETUP login:` with the same 13,981 serial
bytes as the original. Exporting it again produced 1,809 data clusters
and passed `qemu-img check` and `qemu-img compare` against the original
2,147-cluster disk. A backing overlay, compressed image, damaged refcount
block and insufficient page budget each returned 2 without creating a
destination.

## Disk contents and capacity

- `--to-raw` validates the entire OSAD v1 input, including record order,
  end padding and checksum. It writes each allocated 64 KiB page at its
  logical byte offset using `Filesystem::write_at` and sets the exact file
  length. No writes fill the gaps. Some filesystems allocate physical
  storage for holes. Allow room for the entire logical disk on such hosts.
- `--from-raw[=MIB]` accepts 4–4,294,967,295 whole 512-byte sectors and
  stores each nonzero page. The optional budget is 1–65,536 MiB in
  64 KiB pages. Omitting it selects 2,047 pages. A small disk caps
  the budget at its own page count. The reset runner accepts whole
  GiB disk sizes from 1 to 2,047. Use the matching `--sparse=GIB,MIB`.
- A raw file carries no allocation table or write budget. Converting
  it back preserves sector contents. Explicitly allocated zero pages
  become holes, and a different budget also changes the OSAD bytes.
  Compare decoded raw files when either condition applies.

Both conversions make two passes and use a fixed 65,544-byte record
buffer. Raw import reads every logical page, including holes. Keep
the source unchanged until the command exits. The second pass checks
the length and a running checksum against the first pass.

The tool creates the output exclusively after input validation. An
existing path, invalid input or insufficient page budget returns 2.
After creation, a host I/O failure or source change can leave partial
output. Discard the new file on any nonzero exit. The converter does
not open device nodes or replace existing images.

## Check an installation

Check a trusted OSAD in place without creating a raw image. Keep the
source unchanged while the command runs. All check modes stream and validate
the entire OSAD, then search the sorted page records for the required
sectors. The memory footprint is independent of disk size. Each command
takes one source path, emits a diagnostic to stderr and returns zero on
success or 2 on failure.

```
build/osad/osad_raw --check-gpt build/system.osad
build/osad/osad_raw --esp-id build/system.osad
build/osad/osad_raw --check-uefi build/system.osad
build/osad/osad_raw --check-alpine build/system.osad
build/osad/osad_raw --check-uefi-arm64 build/arm64/edk/installed8.osad
build/osad/osad_raw --check-alpine-arm64 build/arm64/edk/installed8.osad
build/osad/osad_raw --check-ubuntu-lvm build/arm64/edk/install.osad
build/osad/osad_raw --check-ubuntu-files install.osad
build/osad/osad_raw --check-ubuntu-efi x86-install.osad
build/osad/osad_raw --check-ubuntu-efi-arm64 arm-install.osad
```

`--check-gpt` checks the protective MBR entry and the primary and
backup GPT headers and matching partition arrays, including CRCs,
partition bounds, overlaps and duplicate partition identifiers. It
expects the 92-byte GPT v1 headers and two arrays of 128 entries of
128 bytes each, at LBA 2 and 32 sectors before the backup header.
This profile allows at most one EFI System Partition. It can check a
partitioning checkpoint before formatting or installing a bootloader.

`--esp-id` requires one EFI System Partition on a validated GPT. It
prints its one-based GPT slot, starting LBA, sector count and unique
partition GUID in the same format as a hard drive node in
[`uefi_vars`](../uefi-vars/README.md). Compare the fields on the
desired active boot entry to check whether it still points at this
partition. This test does not inspect the filesystem or EFI loader.

`--check-uefi` also follows the short names for `EFI/BOOT/BOOTX64.EFI` in a single
FAT32 ESP with 512-byte sectors and two mirrored FATs. It compares
accessed FAT sectors, checks the loader's cluster chain against its
file length and reads the PE32+ x86-64 EFI application fields from
the first sector. Searches stop at 128 sectors per directory. The
loader size limit is 64 MiB.

`--check-alpine` additionally checks the [256 GiB installation](../../docs/alpine-disk.md)
partition ranges and selected ext4 superblock fields on partition 2,
including block count, block size, clean unmount state, extents and
the `OSEMU` label. These are structural checks. They do not verify
signatures, file contents, filesystem integrity or boot success.

The ARM64 checks use the same GPT and FAT32 validation. They look for
`EFI/BOOT/BOOTAA64.EFI` and require the AArch64 machine type `0xaa64`
in the PE32+ EFI application. The ARM64 Alpine profile expects the
Linux filesystem partition in GPT slot 2. Its clean ext4 filesystem
must have extents enabled, the label `OSEMU` and enough 1, 2 or 4 KiB
blocks to cover that partition exactly. Disk size and partition offsets
come from the image. The [ARM64 installation](../../docs/arm64-disk.md)
uses an 8 GiB disk.

Both x86-64 checks passed on the Alpine OSAD. A converted
[Cathedral ESP](../esp/) passed the UEFI check and failed the Alpine
check. A valid OSAD without GPT failed both profiles. Supplying an
output path to a check returned 2 without creating it.

### Ubuntu Server guided LVM layout

`--check-ubuntu-lvm` checks the disk after partitioning and formatting.
It accepts the same guided layout on x86-64 and ARM64. It does not need
an installed EFI loader. Run the matching UEFI check separately after
the installer has written the fallback application.

* The GPT must describe a FAT32 ESP, an ext4 filesystem filling partition
  2 and an LVM physical volume in partition 3. This check allows a mounted
  boot filesystem with journal recovery pending.
* The LVM2 label must occupy the second sector of the physical volume
  and describe a single data area and one preceding metadata area. The
  device size and area bounds must agree with the partition.
* The inspector checks the label, metadata header and active text CRCs.
  It matches the physical volume identifier, data offset and extent
  geometry against the single physical volume described by `ubuntu-vg`.
  The logical volume `ubuntu-lv` must consist of one linear segment
  inside that volume. The inspector follows its physical extent offset
  to the ext4 superblock and verifies that the filesystem fills the LV.
* This profile expects one contiguous active metadata text record up
  to 64 KiB and one assignment per line. Continued arrays are allowed.
  Statements are limited to 1024 bytes after removing comments and
  whitespace outside quoted values. The inspector does not mount the
  logical volume, verify package files or establish bootability.

The on-disk checks follow the LVM2 [label header](https://github.com/lvmteam/lvm2/blob/main/lib/label/label.h),
[physical volume and metadata layouts](https://github.com/lvmteam/lvm2/blob/main/lib/format_text/layout.h),
[single-stripe mapping](https://github.com/lvmteam/lvm2/blob/main/lib/striped/striped.c)
and [CRC seed](https://github.com/lvmteam/lvm2/blob/main/lib/misc/crc.h).

### Ubuntu firmware boot files

Use `--check-ubuntu-efi` for the x86-64 vendor boot path or
`--check-ubuntu-efi-arm64` for AArch64. This checks the installed
`EFI/ubuntu` directory independently of the removable-media fallback
and LVM. The [VARS inspector](../uefi-vars/) lists file paths in
saved boot entries and the firmware preference order.

| Files under `EFI/ubuntu` | x86-64 | AArch64 |
| --- | --- | --- |
| First-stage loader | `shimx64.efi` | `shimaa64.efi` |
| GRUB | `grubx64.efi` | `grubaa64.efi` |
| Configuration redirect | `grub.cfg` | `grub.cfg` |

The probe checks the GPT and FAT32 layout, walks each file chain and
checks the PE32+ application headers for the selected machine. The
configuration must fit in one 512-byte sector and contain an ordered
`search.fs_uuid` command setting `root`, a prefix under `/grub` or
`/boot/grub` and a `configfile` redirect to the main GRUB configuration.
The probe checks the UUID syntax. It does not locate that filesystem,
execute GRUB commands or validate signatures.

Test fixtures used the EFI applications on the Ubuntu 24.04.4 amd64 and
24.04.5 arm64 live server ISOs in synthetic vendor directories. Both
profiles rejected the opposite architecture. A mixed image with an
AArch64 shim and x86-64 GRUB also failed at the GRUB check.

### Ubuntu install files

`--check-ubuntu-files` inspects the guided layout after extraction and
kernel installation. It checks for the Ubuntu ID in `/usr/lib/os-release`
and an allocated 64-bit x86 or ARM ELF executable at
`/usr/lib/systemd/systemd`. On the separate boot filesystem, the probe
looks for the first matching pair of literal `/vmlinuz-VERSION` and
`/initrd.img-VERSION` paths on GRUB kernel and initrd command lines.
It verifies that both files have allocated extents, a plausible leading
header and a size of at least 1 MiB. The GRUB menu is limited to 64 KiB.

This check can distinguish a formatted volume from a partially populated
system. It does not run GRUB, decompress the images or validate their
contents. Use the separate EFI check and a cold boot to test firmware
and operating system startup.

Both synthetic guided-install images (x86-64 and AArch64) passed with
stub kernel and initramfs headers. A real Ubuntu Server 24.04.5 ARM64
snapshot taken during extraction correctly failed at the systemd check.

## List and read ext4 files

The inspector can copy a guest file to standard output without mounting
the filesystem, starting a VM or expanding the sparse disk. Use a
private, new output file and check the exit status before using it.
Shell redirection can truncate an existing file. A host I/O failure can
leave a partial stream.

```
build/osad/osad_raw --list-ext4=/bin installed8.osad
build/osad/osad_raw --list-ubuntu-root=/var/log install.osad
build/osad/osad_raw --list-ubuntu-boot=/ install.osad
build/osad/osad_raw --read-ext4=/etc/alpine-release installed8.osad
build/osad/osad_raw --read-ubuntu-root=/usr/lib/os-release install.osad
build/osad/osad_raw --read-ubuntu-boot=/grub/grub.cfg install.osad >saved-grub.cfg
```

`--read-ext4` and `--read-ubuntu-boot` select GPT partition 2. The latter
path is relative to the boot filesystem, so omit the `/boot` mount point.
`--read-ubuntu-root` resolves the linear root LV in the guided layout.
Use the path on that filesystem, even for links such as `/etc/os-release`
that normally point elsewhere. Reads never follow symlinks.

The corresponding `--list-` options take a directory path. Use `/` for
the filesystem root. The inspector checks the whole directory before
printing any records. It lists names in on-disk order and omits `.`,
`..` and unused slots. Each line starts with a type byte and a space.
`-`, `d`, `l`, `c`, `b`, `p`, `s` and `?` denote regular file, directory,
symlink, character device, block device, FIFO, socket and unknown type.
The type comes from the directory entry. Listing does not open children.
Spaces, backslashes and bytes outside printable ASCII appear as `\xNN`.

On the x86-64 and ARM64 Alpine disks, listing `/bin` showed `- busybox`
and `l ash`. Listing `/bin/ash` returned status 2 with empty stdout. The
ARM64 Ubuntu snapshot taken during extraction already had 932 live
names under `/usr/bin` and a separate boot filesystem containing only
`lost+found` and `efi`.

* Supply an absolute path of up to 4096 bytes and 32 components. Empty
  components, `.` and `..` are rejected. Names are case-sensitive.
* The reader accepts 1, 2 or 4 KiB blocks, 128, 256 or 512-byte inodes,
  32 or 64-byte group descriptors and initialized extent trees. Directory
  scans are limited to 1 MiB each. Regular files are limited to 128 MiB.
  Holes, unwritten extents, encrypted or inline data, bigalloc and
  meta_bg are unsupported.
* The outer OSAD and partition checks precede filesystem reads. The
  reader bounds each access to the selected volume and checks the
  requested extent spans before streaming. It does not verify ext4
  metadata checksums or replay the journal. A saved running VM may
  hold newer data in memory.

The two Alpine 3.22.2 lab disks yielded `/bin/busybox` with the same
SHA-256 as the corresponding official amd64 and AArch64 minirootfs
archives. During an ARM64 Ubuntu installer extraction, the saved root
LV yielded `/etc/lsb-release` identifying Ubuntu 24.04.5 LTS.

The parsers use the Linux kernel documentation for the ext4
[superblock](https://docs.kernel.org/filesystems/ext4/super.html),
[group descriptors](https://docs.kernel.org/filesystems/ext4/group_descr.html),
[inodes](https://docs.kernel.org/filesystems/ext4/inodes.html),
[extent trees](https://docs.kernel.org/filesystems/ext4/ifork.html)
and [directories](https://docs.kernel.org/filesystems/ext4/directory.html).

## Tests

```
omega build --compare-tests devices/ata_stream/build.omg
omega build --compare-tests tools/osad-raw/build.omg
```

The tests cover short final pages, holes, the maximum disk size,
invalid budgets, checksum changes, page order and record padding.
CLI checks also verified refusal of an existing destination, an
identical source and destination path, invalid geometry, a directory,
a malformed header and a raw file exceeding its selected budget.
