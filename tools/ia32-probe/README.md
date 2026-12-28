# Run a 32-bit executable under a 64-bit Linux kernel

The Omega utility appends an aligned [newc archive](https://docs.kernel.org/driver-api/early-userspace/buffer-format.html)
to an existing initramfs. The archive adds a static ELF32 executable
at `/ia32-probe`. The original input is copied verbatim. Use a separate
output file. Inputs can be up to 256 MiB.

From the OsEmu root, with an x86-64 kernel that enables IA32 emulation
and an initramfs containing `/bin/sh`, run the following commands.

```
omega build --build-dir build/ia32-probe tools/ia32-probe/build.omg
omega build --build-dir build/linux-app apps/linux/build.omg
build/ia32-probe/osemu_ia32_probe < build/linux/initramfs-virt > build/ia32.initramfs
build/linux-app/osemu_linux --shell=/ia32-probe build/ia32.initramfs < build/linux/vmlinuz-virt
```

Look for `OSEMU-IA32-42` followed by the shell prompt. The program uses
one-byte INC, a stack argument, a near CALL, an ESP-relative load and
RET. It checks the result before reading a pointer through an absolute
32-bit address and invoking the Linux [i386 write and exit system calls](https://github.com/torvalds/linux/blob/master/arch/x86/entry/syscalls/syscall_32.tbl)
via INT 80h. It uses a non-executable stack and needs no guest libraries.

To repeat the test without booting again, save the shell before running
the executable.

```
build/linux-app/osemu_linux --save-shell build/ia32.initramfs < build/linux/vmlinuz-virt > build/ia32.oscp
build/linux-app/osemu_linux --load-shell=/ia32-probe < build/ia32.oscp
```

This exercises direct kernel entry and a 32-bit userspace process.
The kernel and shell remain 64-bit.
