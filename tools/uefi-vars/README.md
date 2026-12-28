# Inspect saved UEFI boot options

`uefi_vars` reads a raw EDK2 variable bank from a file or standard input.
It prints the live global `BootOrder`, `BootNext` and `Boot####` variables.
Use the order line to read the firmware preference. Other lines appear in
store order and may include entries absent from the preference list.

Run from the OsEmu root with a local VARS file or an existing checkpoint.

```text
omega run tools/uefi-vars/build.omg -- guest-vars.fd
omega build --compare-tests --build-dir build/uefi-vars tools/uefi-vars/build.omg
build/osfc/osfc --vars build/picker.osfc | build/uefi-vars/uefi_vars
build/osav/osav --vars firmware.osav | build/uefi-vars/uefi_vars
```

A factory bank may report `no saved boot options`. A populated bank
might show the following lines.

```text
Boot0000 active "UiApp"
Boot0001 active "UEFI Misc Device"
Boot0002 active "UEFI Misc Device 2"
BootOrder=0000,0001,0002,0003
Boot0003 active "EFI Internal Shell"
```

Hard drive nodes add `part=`, `start=` and `sectors=` in decimal. A
GPT node with a GUID signature also includes `gpt=` with the unique
partition GUID. An MBR node with a disk signature adds `mbr=` in hex.
For a GPT installation, compare these fields to the output of
[`osad_raw --esp-id install.osad`](../osad-raw/README.md).
Generic firmware entries may name a device without any partition.

File-path device nodes add a quoted `file=` field. Backslashes are
doubled. Quotes, control codes and non-ASCII UTF-16 code units use
`\uNNNN` escapes. Other device nodes and optional binary data are omitted.
The command never executes firmware, opens a guest path or edits the input.
A listed option does not establish that its target exists or can boot.

The decoder checks the revision 2 system NV firmware-volume header,
checksum, formatted variable store and record bounds. It accepts standard
and authenticated EDK2 record layouts. It skips deleted, uncommitted and
unrelated entries. A record transitioning to deletion is used only if
there is no committed replacement. Conflicting live entries, malformed
option framing and broken device paths fail before listing. This covers
the saved main store only. It does not authenticate variable signatures,
replay fault-tolerant writes or recover a damaged bank.

Limits are 64 MiB per input, 258 distinct boot variables, 64 KiB per
option and 256 order entries. Unsupported or unreadable input and output
failures return status 2. Checked against AArch64 and x86 QEMU EDK2
factory banks, an ARM64 Ubuntu installer OSAV, an x86 Cathedral OSFC
and an x86 Alpine OSFC.

Layout references include the [EDK2 variable format](https://github.com/tianocore/edk2/blob/master/MdeModulePkg/Include/Guid/VariableFormat.h),
[firmware volume header](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Pi/PiFirmwareVolume.h),
[global variable GUID](https://github.com/tianocore/edk2/blob/master/MdePkg/Include/Guid/GlobalVariable.h)
and [UEFI boot manager](https://uefi.org/specs/UEFI/2.11/03_Boot_Manager.html).
