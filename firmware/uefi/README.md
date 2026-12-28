# Synthetic x64 EFI services

The [EFI runner](../../apps/efi/boot.omg) installs tables for an already
loaded image and starts it directly. The machine supplies 256 MiB of
identity-mapped physical memory. See [the application commands](../../README.md#run-an-x64-efi-application)
for building and running a guest.

## Calling convention

Only an aligned callback address registered in `tables.callback` names a
service. `services.invoke` receives guest RAM, RIP, RCX, RDX, R8, R9 and
RSP after the guest's x64 CALL. Protocol invocations include the receiver
in RCX. Boot services start with the first function argument in RCX.
The fifth argument to GetMemoryMap is at RSP + 40.

The caller supplies identical immutable bytes on every call to
`services.invoke_with_bundle` when a bundle is attached. An empty slice
leaves the filesystem absent. All mutable protocol state is in
`services.State` and guest memory.

The caller resumes successful calls and guest-visible errors by setting RAX
to the returned status and executing the guest RET at the stub's second
instruction. A console result also names a checked UTF-16 range. Malformed
calls, unavailable services and calls after exit return distinct stop
outcomes. A failed optional protocol lookup returns control to the guest.

## Supported profile

| Interface | Guest-visible behavior |
| --- | --- |
| Console | OutputString checks surrogate pairs and scans at most 65,536 UTF-16 units including NUL. |
| Protocol discovery | HandleProtocol and LocateProtocol support the loaded image, graphics output and optional filesystem. |
| Graphics | One 1024 × 768 BGRX mode. QueryMode returns a pool copy. SetMode clears the framebuffer. |
| Files | One root and one read-only handle for `\EFI\CATHEDRAL\BUNDLE.BIN`. Supports OpenVolume, Open, Read and Close. |
| Pool | Sixteen independent BootServicesData allocations, each at most 4096 bytes. |
| Pages | One AllocateAnyPages run of LoaderData below the framebuffer. FreePages accepts the exact live run. |
| Handoff | GetMemoryMap publishes 48-byte descriptors. Allocation and release invalidate prior keys. ExitBootServices checks the current image and key, retires boot and console pointers, then recomputes the system table CRC. |

The runtime table is present for inspection. Runtime calls, virtual-address
relocation, device discovery, real disk filesystems and firmware execution
are outside this profile. The guest validates any bundle header and payload.

Run `omega build --compare-tests firmware/uefi/build.omg` from OsEmu.
The test fixtures back the addresses they touch and check the complete
physical map without allocating a 256 MiB stack array.

The table and protocol layouts follow UEFI 2.10
[boot services](https://uefi.org/specs/UEFI/2.10/07_Services_Boot_Services.html),
[console support](https://uefi.org/specs/UEFI/2.10/12_Protocols_Console_Support.html)
and [media access](https://uefi.org/specs/UEFI/2.10/13_Protocols_Media_Access.html).
