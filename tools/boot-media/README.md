# Check a UEFI installer ISO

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
build/media/boot_media --x64 build/ubuntu/ubuntu-24.04.4-live-server-amd64.iso
build/media/boot_media --arm64 build/arm64/casper/ubuntu-24.04.5-live-server-arm64.iso
```

Both paths returned the following results. LBAs use 2,048-byte
optical sectors. The loader size comes from the FAT directory entry.
All three volumes were FAT12.

| ISO | Catalog LBA | EFI LBA | EFI volume bytes | Fallback path | Loader bytes |
| --- | ---: | ---: | ---: | --- | ---: |
| Alpine 3.22.2 virt x86-64 | 55 | 77 | 1,474,560 | `EFI/BOOT/BOOTX64.EFI` | 724,992 |
| Ubuntu 24.04.4 live server amd64 | 998 | 1660121 | 5,201,920 | `EFI/BOOT/BOOTX64.EFI` | 966,664 |
| Ubuntu 24.04.5 live server arm64 | 1048 | 1864128 | 7,471,104 | `EFI/BOOT/BOOTAA64.EFI` | 987,336 |

Diagnostics go to stderr. Require exit status zero. A mismatch,
unsupported layout or I/O failure returns 2. The Alpine ISO failed
the ARM64 check, the Ubuntu ARM64 ISO failed the x64 check, and
both a directory and raw GPT disk were refused as ISO input.

## What the check covers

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
validates the loader chain against its length. The required PE32+
machine and EFI application fields must fit in the first 512 bytes
of the loader. Multisector catalogs, image-size sentinels, FAT32
and other layouts outside this profile can be bootable elsewhere.

This checks the route into the EFI application. It does not check
the application signature, parse UDF, inspect Windows installation
files or establish that the OS will run. No Windows disc was tested.
For a cold firmware experiment, see [boot order](../../devices/fw_cfg/#choose-the-disk-or-cd-for-a-cold-boot),
[installer output and persistent media](../../devices/ata_stream/#capture-the-installer-display-and-both-writable-images)
and the [disk installation test](../../docs/alpine-disk.md).
