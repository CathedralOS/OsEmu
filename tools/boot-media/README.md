# Check an installer ISO

Use this Omega tool before an optical boot to check for a firmware
boot image of the requested architecture. Supply a trusted, regular
ISO file, including for a Windows installer you already have permission
to use. Keep the file unchanged during inspection. The tool reads
selected blocks and opens no output files.

From the repository root, with your ISO in `build/linux`, use the
interpreter and a read-only directory mapping.

```
omega run --run-directories-readonly "$PWD/build/linux::/iso" \
  tools/boot-media/build.omg -- --x64 /iso/alpine-virt-3.22.2-x86_64.iso
```

Alternatively, build and run the native tool.

```
omega build --compare-tests tools/boot-media/build.omg
omega build --build-dir build/media tools/boot-media/build.omg
build/media/boot_media --ia32 build/linux/alpine-virt-3.22.2-x86.iso
build/media/boot_media --x64 build/ubuntu/ubuntu-24.04.4-live-server-amd64.iso
build/media/boot_media --arm64 build/arm64/casper/ubuntu-24.04.5-live-server-arm64.iso
```

The native checks returned these results. LBAs use 2,048-byte
optical sectors. The loader size comes from the FAT directory entry.
All four volumes were FAT12.

| ISO | Catalog LBA | EFI LBA | EFI volume bytes | Fallback path | Loader bytes |
| --- | ---: | ---: | ---: | --- | ---: |
| Alpine 3.22.2 virt x86 | 55 | 77 | 1,474,560 | `EFI/BOOT/BOOTIA32.EFI` | 503,808 |
| Alpine 3.22.2 virt x86-64 | 55 | 77 | 1,474,560 | `EFI/BOOT/BOOTX64.EFI` | 724,992 |
| Ubuntu 24.04.4 live server amd64 | 998 | 1660121 | 5,201,920 | `EFI/BOOT/BOOTX64.EFI` | 966,664 |
| Ubuntu 24.04.5 live server arm64 | 1048 | 1864128 | 7,471,104 | `EFI/BOOT/BOOTAA64.EFI` | 987,336 |

Diagnostics go to stderr. Require exit status zero. A mismatch,
unsupported layout or I/O failure returns 2. The Alpine ISO failed
the ARM64 check, the Ubuntu ARM64 ISO failed the x64 check, and
both a directory and raw GPT disk were refused as ISO input.

## Check the legacy PC boot entry

```
omega run --run-directories-readonly "$PWD/build/linux::/iso" \
  tools/boot-media/build.omg -- --bios /iso/alpine-virt-3.22.2-x86_64.iso
build/media/boot_media --bios build/ubuntu/ubuntu-24.04.4-live-server-amd64.iso
```

The [SeaBIOS CD boot path](https://github.com/coreboot/seabios/blob/rel-1.17.0/src/cdrom.c)
uses the initial catalog entry. A zero segment defaults to 07c0h and the
transfer rounds up to whole optical sectors. This check requires the x86
platform, no emulation, a valid catalog checksum and a nonempty transfer
within the disc and conventional memory from 0x500 up to 0xa0000. It reads
that transfer without trying to interpret its instructions. Later entries
are ignored in this mode.

Both Alpine 3.22.2 virt x86-64 and Ubuntu 24.04.4 Server amd64 requested
2,048 bytes at physical address 31,744 (0x7c00). The catalog and boot
LBAs were 55 and 56 for Alpine, 998 and 999 for Ubuntu. The ARM64 Ubuntu
ISO failed the BIOS check and passed the UEFI ARM64 check. See the
[SeaBIOS lab](../../docs/seabios.md) for execution from reset.

## What the UEFI check covers

The [UEFI optical boot format](https://uefi.org/specs/UEFI/2.10/13_Protocols_Media_Access.html#iso-9660-and-el-torito)
uses an EFI partition referenced by the
[El Torito boot catalog](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/IndustryStandard/ElTorito.h).
The parser checks the primary descriptor and boot record at LBAs
16 and 17, including block size, volume length and catalog bounds.
It validates the first catalog entry's signature and checksum. It
looks for the first bootable no-emulation entry under platform EFh,
in the default entry or a later section of the first catalog sector.

The ISO limit is 16 GiB. The tool reads a single embedded FAT12 or
FAT16 volume of 2 to 65,535 sectors of 512 bytes. It checks volume
geometry and FAT capacity, compares mirrors if present, searches
the short names through at most 64 clusters per subdirectory and
validates the loader chain against its length. IA32 requires PE32.
The x64 and ARM64 checks require PE32+. The signature, machine,
optional header magic and EFI application fields must fit in the first 512 bytes
of the loader. Multisector catalogs, image-size sentinels, FAT32
and other layouts outside this profile can be bootable elsewhere.

This checks the route into the EFI application. The application
signature and OS execution remain unverified.
For a cold firmware experiment, see [boot order](../../devices/fw_cfg/#choose-the-disk-or-cd-for-a-cold-boot),
[installer output and persistent media](../../devices/ata_stream/#capture-the-installer-display-and-both-writable-images)
and the [disk installation test](../../docs/alpine-disk.md).

## Check a Windows installer on UDF

For a Windows ISO you have permission to use, run the firmware check for
the intended architecture and the separate file check. Microsoft's
[UEFI media recipe](https://learn.microsoft.com/en-us/troubleshoot/windows-server/deployment/create-iso-image-for-uefi-platforms)
uses UDF 1.02. A valid EFI boot image alone says nothing about whether
the larger installation files are readable.

```
build/media/boot_media --x64 build/linux/installer.iso
build/media/boot_media --udf build/linux/installer.iso
omega run --run-directories-readonly "$PWD/build/linux::/iso" \
  tools/boot-media/build.omg -- --udf /iso/installer.iso
```

`--udf` checks for `sources/boot.wim` and one of `sources/install.wim`
or `sources/install.esd`. It reports the partition LBA, both file sizes
in bytes, image counts and boot index. It reads the [208-byte Windows
image headers](https://github.com/ebiggers/wimlib/blob/master/include/wimlib/header.h)
and checks the MSWIM signature, header size, single-part numbering,
nonzero image count and boot index bounds. The boot file must select
an image. The tool neither decompresses nor validates the image contents.

The [UDF reader](udf.omg) uses [ECMA-167, parts 3 and 4](https://ecma-international.org/wp-content/uploads/ECMA-167_3rd_edition_june_1997.pdf).
The supported profile uses 2,048-byte blocks, a recognition sequence
between LBAs 16 and 47, an anchor at LBA 256, up to 64 main descriptor
blocks and one physical partition. It recognizes UDF revisions 1.02,
1.50, 2.00 and 2.01. Descriptor tags must have the expected location,
checksum and a CRC covering the fields used. The reader checks short
and long allocation descriptors, including multiple ordered recorded
extents in a regular file. It accepts embedded data and directories up
to 256 KiB in one extent. It compares ASCII names case-insensitively
in both 8-bit and 16-bit compressed Unicode. Virtual and metadata
partitions, continuation blocks, sparse or split images and fallback
to reserve descriptors are outside this profile.

Both native and Psi runs read synthetic WIM headers from a macOS-built
UDF 1.02 disc and a hybrid ISO/UDF 1.50 disc. Both reported partition
LBA 272, boot index 2 of 2, and six install images. The first used
`install.esd` and the second used `INSTALL.WIM`. An invalid header
and the plain Alpine ISO each returned 2. Omega tests also exercise
a 4 GiB plus 8 KiB file without allocating its contents. These were
metadata fixtures. No Windows media was acquired or tested.
