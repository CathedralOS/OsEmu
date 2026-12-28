# UEFI variable storage

The reset runner gives OVMF a private writable copy of VARS adjacent to
read-only CODE. The [OVMF detection routine](https://github.com/tianocore/edk2/blob/master/OvmfPkg/QemuFlashFvbServicesRuntimeDxe/QemuFlash.c)
checks for zero status after sending 50h and 70h. As in
[QEMU CFI01](https://github.com/qemu/qemu/blob/master/hw/block/pflash_cfi01.c),
clearing status clears the ready bit too. A completed program or erase
sets it again. The original test returned ready too early, causing OVMF
to fall back to RAM and save a file on the EFI system partition.

## Reuse a store

Use the [matching CODE and VARS pair](../../docs/reset-frame.md) and
the [Cathedral GPT disk](../../README.md#start-from-the-reset-vector).
Give each output a new name. Shell redirection can truncate an input
before the program starts.

```
omega build --compare-tests firmware/flash/build.omg
omega build --build-dir build/reset apps/reset/build.omg
build/reset/osemu_reset --vars-out "$VARS" build/boot.raw < "$CODE" > build/first.fd 2> build/first.log
build/reset/osemu_reset --vars-out build/first.fd build/boot.raw < "$CODE" > build/second.fd 2> build/second.log
```

The output contains the raw variable array at the stop boundary.
It excludes command mode, guest RAM, CPU and disks. Without a template
the runner starts with one erased 4 KiB sector. Keep a matching
template for OVMF. The bare `--vars-out` option needs stdout to itself.
Status 1 can include a complete
store after a step limit or fault. Check the stop reason before using
it. Discard incomplete output on status 2.

Both runs reported `QemuFlashDetected => Yes`, started the primary
IDE disk, reached the Ring 3 fault test and wrote 0x10 to the debug
port. The template remained unchanged. Each output was 540,672 bytes.

| Store | SHA-256 |
| --- | --- |
| Homebrew QEMU 11.0.2 template | `5d2ac383371b408398accee7ec27c8c09ea5b74a0de0ceea6513388b15be5d1e` |
| First boot | `11d3198afee5c954a95149f26bdf3298a37a9efb572a0d261eca339a19c7b807` |
| Second boot | `abc38ef40913cc4bab2dfb4ebf8a7f07d0294874543c858a87033eb2cdd3a28f` |

QEMU also booted Cathedral using a disposable copy of the first output
and exited with status 33. Use `bootindex=1` for its IDE disk. With
the default device identity and no explicit boot priority, this store
selected the EFI shell on QEMU.

## Save variables with a disk

Use `--vars-out=NEW.fd` after the memory and controller options, before
any step limit, frame or serial input. Supply a VARS template as usual.
The runner checks for an existing destination before boot and creates
the file exclusively at the end. A failed open or write returns status
2. The two files are independent writes. Discard both outputs on error.

For a disposable test, use the [Alpine APIC ISO](../../devices/fw_cfg/#check-the-pci-interrupt-route-under-linux)
as `$ISO`. The first boot writes the final sector of a new 64 GiB disk.
The second boot restores both files, boots the same disc, and reads
that sector without a guest write.

```
build/reset/osemu_reset --ram=4096 --ahci-cd --vars-out=build/a.fd \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; echo PAIRED-$((7*6)) | $b dd of=/dev/sda bs=512 seek=134217727; $b sync' \
  --sparse-out=64,256 --cdrom "$ISO" "$VARS" < "$CODE" > build/a.osad 2> build/a.log
build/reset/osemu_reset --ram=4096 --ahci-cd --vars-out=build/b.fd \
  '--shell=b=/bin/busybox; $b mount -t proc proc /proc; $b mount -t sysfs sysfs /sys; $b mount -t devtmpfs devtmpfs /dev; $b modprobe sd_mod; $b dd if=/dev/sda bs=512 skip=134217727 count=1 | $b hexdump -C' \
  --sparse-out=64,256 --cdrom "$ISO" build/a.fd build/a.osad < "$CODE" > build/b.osad 2> build/b.log
cmp build/a.osad build/b.osad
```

Both runs returned 0. The second log contained `PAIRED-42` and zero
bytes written on the disk port. The 68,096-byte OSAD files matched.
Each VARS output contained 540,672 bytes and changed across the reboot.
