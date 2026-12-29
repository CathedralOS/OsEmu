# NoCloud seed disk

`seed_disk [meta-data-path]` reads nonempty `user-data` from stdin and
writes a 9 MiB raw disk to stdout. A single MBR partition begins at
sector 2048 and occupies 8 MiB. Its FAT16 label is `CIDATA`. The volume
contains VFAT files `user-data` and `meta-data` in the root directory,
as expected by the [NoCloud data source](https://cloudinit.readthedocs.io/en/latest/reference/datasources/nocloud.html).

From the OsEmu root, with a fresh output path and byte-preserving shell
redirection, run the following example.

```sh
omega build --compare-tests --build-dir build/seed tools/seed-disk/build.omg
printf '#cloud-config\nhostname: seed-test\n' > build/seed/user-data
printf 'instance-id: iid-test-01\n' > build/seed/meta-data
build/seed/seed_disk build/seed/meta-data < build/seed/user-data > build/seed/disk.raw
```

Omit the path for the default metadata `instance-id: iid-osemu` followed
by a newline. Supply a unique instance ID when reusing a cloud image
whose cloud-init cache may already contain that ID. Both files are
copied verbatim. The utility leaves syntax checks to the guest. Each
file occupies at least one 512-byte cluster. Their rounded sizes together
must fit 16,223 clusters. Check status 0 and an output size of 9,437,184
bytes before using an image. Discard partial output on error.

## Use as the start of a disposable disk

The partition has no active flag. Boot from installer media, and keep
the seed disk attached until the guest has read its configuration.
To let the installer repartition the same virtual disk, first extend
the fresh output to the desired logical size. On Linux, for example,
the following commands grow only the file just created and convert it
to a [sparse OSAD image](../osad-raw/).

```sh
truncate -s 16G build/seed/disk.raw
omega build --build-dir build/osad tools/osad-raw/build.omg
build/osad/osad_raw --from-raw=8192 build/seed/disk.raw build/seed/disk.osad
```

Use `--sparse=16,8192` with this OSAD as the input primary disk.
Export guest writes to a new image. Repartitioning can destroy the
seed. Keep the original input files separate and treat the raw disk,
checkpoints and exports as sensitive if the configuration contains
credentials.

## Inspect the volume

On a host with mtools, the byte offset after `@@` selects the FAT16
partition without mounting the disk.

```sh
mdir -i build/seed/disk.raw@@1048576 ::
mtype -i build/seed/disk.raw@@1048576 ::user-data | cmp - build/seed/user-data
mtype -i build/seed/disk.raw@@1048576 ::meta-data | cmp - build/seed/meta-data
```
