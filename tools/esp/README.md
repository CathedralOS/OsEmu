# EFI boot disk generator

Build from the OsEmu checkout with an Omega SDK. Use the native application
for binary stdout and keep generated media under the ignored build directory.

```sh
omega build --build-dir build/esp tools/esp/build.omg
build/esp/osemu_esp < BOOTX64.EFI > build/boot.raw
```

To include a Cathedral bundle, pass its path as the only argument.

```sh
build/esp/osemu_esp BUNDLE.BIN < BOOTX64.EFI > build/with-bundle.raw
```

Use a new output path. Shell redirection truncates an existing file before
the tool runs. Only use the resulting image if the process exits successfully.
The generator writes diagnostics to stderr and never opens a block device.

## Guest layout

The output is a complete 64 MiB raw disk with 512-byte sectors, a protective
MBR and primary and backup [GPT structures](https://uefi.org/specs/UEFI/2.10/05_GUID_Partition_Table_Format.html).
One 62 MiB FAT32 EFI System Partition starts at LBA 2048. Its two FATs,
backup boot sector and free-space records describe one-sector clusters.

| Guest file | Input |
| --- | --- |
| `\EFI\BOOT\BOOTX64.EFI` | x86-64 EFI application from stdin |
| `\EFI\CATHEDRAL\BUNDLE.BIN` | Optional nonempty bundle, copied verbatim |

The [Cathedral loader](https://github.com/CathedralOS/Cathedral/blob/fcfec05182eb4f98b3d646d950f62b2b2030bed8/source/kernel/boot/uefi/firmware/esp_bundle.omg#L733)
opens the second path directly. The nine-character directory name uses a
VFAT long-name record and short alias `CATHED~1`. The directory is omitted
when no bundle is supplied.

The file budget is 124,987 clusters for an application alone or 124,986
clusters shared by both files. Each file rounds up independently. The tool
checks PE signatures, machine, optional-header magic, EFI subsystem and
available space. Firmware handles executable loading and signature policy.
Cathedral checks its own bundle format. Dates are fixed at 1980-01-01.
GPT identifiers and the volume serial are derived from input checksums.
Identical input bytes produce identical disks, including identifiers.

## Verification

```sh
omega build --compare-tests tools/esp/build.omg
```

On a host with 7-Zip, an independent round trip can check the filesystem
and both payloads without mounting the image.

```sh
7zz l build/with-bundle.raw
7zz x -so build/with-bundle.raw EFI/BOOT/BOOTX64.EFI | cmp - BOOTX64.EFI
7zz x -so build/with-bundle.raw EFI/CATHEDRAL/BUNDLE.BIN | cmp - BUNDLE.BIN
```

A native build was checked with 7-Zip and macOS `fsck_msdos -n` on the
extracted FAT32 partition. An independent cold-boot check used QEMU 11.0.2
with q35, TCG, OVMF x64 and 256 MiB RAM. The image containing Cathedral's
EFI executable alone reached all 27 boot markers and returned debug exit
status 33. This test verifies the generated media against external firmware.
