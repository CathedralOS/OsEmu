# PCI configuration and the i440FX profile

An empty `pci.Bus` decodes configuration mechanism 1 without any installed
PCI functions. The board can opt into `pci.i440fx()` instead. All guest I/O
uses `pci.claims`, `pci.read` and `pci.write_width` so byte and word accesses
select the correct lanes of the addressed configuration dword.

| Bus, device, function | ID | Modeled registers |
| --- | --- | --- |
| 00:00.0 | 8086:1237 | Host bridge ID, class and programmable attributes |
| 00:01.0 | 8086:7110 | Multifunction ISA bridge and PIRQ routing bytes |
| 00:01.3 | 8086:7113 | Power management base, decode enable and timer |

Unused functions and disabled configuration cycles read as all ones.
Unused fields of present functions read as zero. The cold machine adds
[PIIX4 IDE](ide/) at 00:01.1 and [standard VGA](vga/) at 00:02.0, with
framebuffer and register BARs on the display adapter.
The legacy CPU-presence bitmap at AF00h reports only the bootstrap CPU.

## Shadow memory

PAM0 at configuration offset 59h controls F0000h through FFFFFh with its
high nibble. PAM1 through PAM6 at offsets 5Ah through 5Fh each select two
16 KiB blocks, covering C0000h through EFFFFh. Nibble bits 0 and 1 enable
RAM reads and writes independently. All fields reset to zero.

The board must consult `pci.shadow_read` and `pci.shadow_write` separately
where an ISA ROM overlays RAM. A write-only setting lets firmware copy
bytes from ROM into hidden RAM. A subsequent read-only setting fetches
instructions from the shadow. The controller does not copy bytes when a
PAM field changes. The flash mapping near 4 GiB is unaffected.

## Power management

Program the 64-byte aligned PMBA at offset 40h and enable PMREGMISC bit 0
at offset 80h. PMBA zero leaves the ports unclaimed. The PM timer is a
read-only 24-bit counter at PMBA + 8. `pci.tick_pit` converts explicit
1,193,182 Hz PIT input clocks to 3,579,545 Hz with fractional carry.
Reading the counter never advances it.

The timer status bit latches on each change of counter bit 23. PM1 status
at PMBA + 0 is write-one-to-clear. PM1 enable at +2 and SCI_EN at +4 gate
`pci.sci`. Each status bit has an independent enable in the
[fixed event registers](https://uefi.org/specs/ACPI/6.5/04_ACPI_Hardware_Specification.html).
The board routes RTC alarms to PM1 independently of IRQ8. Callers can
also signal a global lock release or a power button press explicitly.
`pc.sci_deadline` compares timer and alarm deadlines in PIT input clocks.
Sleep transitions, SMBus,
SMM, PCI interrupt routing and USB functions are outside this profile.

Run `omega build --compare-tests devices/build.omg` from OsEmu. The
[Intel 440FX data sheet](https://www.bitsavers.org/components/intel/_dataSheets/290549-001_440FX_PCIset_82441FX_82442FX_Prelim_199605.pdf#page=31)
describes the PAM fields. The [OVMF timer constructor](https://github.com/tianocore/edk2/blob/master/OvmfPkg/Library/AcpiTimerLib/BaseAcpiTimerLib.c)
shows the guest programming sequence.
