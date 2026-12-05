# Boot Process

This document describes the complete boot sequence of ModuOS from power-on to login prompt.

## Overview

ModuOS boots via the **Multiboot2** protocol with **GRUB2** as the bootloader. The kernel is
`mdsys.sqr`, linked as a higher-half kernel at `0xFFFFFFFF80000000` and loaded physically at
2MB. The boot transitions through several CPU modes before reaching `kernel_main()`.

```
Power On → BIOS/UEFI → GRUB2 → Multiboot2 →
32-bit bootstrap → Long Mode (64-bit) →
kernel_main → mdinit_run → automan (PID 1) → services and getty
```

## Stage 1: Firmware

1. **BIOS/UEFI** initializes hardware and reads the boot medium.
2. Loads GRUB2 from the boot sector or EFI partition.
3. Transfers control to GRUB.

## Stage 2: GRUB2

**Configuration**: `targets/AMD64/iso/ModuOS/System64/boot/grub/grub.cfg`

```text
set timeout=5
set default=0
set gfxmode=1280x720x32,1280x720x32,auto
set gfxpayload=keep

menuentry "NTS / ModuOS" {
    insmod ext2
    insmod multiboot2
    set gfxpayload=keep
    search --no-floppy --set=root --file /ModuOS/System64/mdsys.sqr
    multiboot2 /ModuOS/System64/mdsys.sqr --debug=med
    module2 /ModuOS/System64/initmod.tpk initmod.tpk
    boot
}
```

The compatibility entry adds `--pithz=100 noapic` for systems where APIC delivery is
unreliable. `initmod.tpk` is loaded as a Multiboot2 module and is consumed by SQRM to bring
up bootstrap drivers before the on-disk module directory is available.

GRUB:

1. Displays the graphical boot menu.
2. Loads the kernel and `initmod.tpk`.
3. Parses the Multiboot2 header.
4. Jumps to the kernel entry point in **protected mode (32-bit)**.

### Multiboot2 Header

**File**: `src/arch/AMD64/boot/header.asm`

```nasm
section .multiboot_header
header_start:
    dd 0xe85250d6                                  ; Multiboot2 magic
    dd 0                                           ; i386 protected mode
    dd header_end - header_start                   ; header length
    dd 0x100000000 - (0xe85250d6 + 0 + (header_end - header_start))
    dw 0                                           ; end tag
    dw 0
    dd 8
header_end:
```

**Information provided by GRUB**:

- Memory map (available/reserved regions)
- Boot device information
- Loaded modules (`initmod.tpk`)
- Framebuffer information
- ACPI/SMBIOS table locations
- Kernel command line

## Stage 3: 32-bit Bootstrap

**File**: `src/arch/AMD64/boot/main.asm`

The bootstrap runs from the `.boot.text` section and is identity-mapped.

### 3.1 Entry and Stack

```nasm
start:
    ; Save the Multiboot2 pointer (EBX) before touching memory or the stack.
    mov dword [multiboot_info_ptr], ebx
    mov dword [multiboot_info_ptr + 4], 0

    mov esp, stack_top
    call check_multiboot
    call check_cpuid
    call check_long_mode
    call setup_page_tables
    call enable_paging
    lgdt [gdt64.pointer]
    jmp gdt64.code_segment:long_mode_start
```

The bootstrap stack is 16KB (`stack_bottom`/`stack_top` in `.boot.bss`).

### 3.2 CPU Checks

`check_multiboot` verifies the Multiboot2 magic in `EAX` (`0x36D76289`). `check_cpuid` uses
the `EFLAGS.ID` toggle test. `check_long_mode` queries CPUID leaf `0x80000001` and tests
`EDX[29]` (LM). Failures print a message directly to VGA text memory and halt.

### 3.3 Early Page Tables

`setup_page_tables` builds a minimal hierarchy:

- **Identity map**: PML4[0] → PDPT → PD, 512 × 2MB huge pages covering the first 1GiB.
- **Higher-half map**: PML4[511] → PDPT[510] → PD, mapping
  `0xFFFFFFFF80000000` to physical `0x00200000`.
- **Physmap window**: PML4[272] → PDPT[0] → PD, mapping
  `0xFFFF880000000000` to physical 0 for `phys_to_virt()` access to page tables and frames.

```nasm
; Identity: PML4[0] -> PDPT
mov eax, page_table_l3_low
or  eax, 0b11
mov [page_table_l4 + 0*8], eax

; 512 x 2MiB identity mappings
mov ecx, 0
.low_loop:
    mov eax, 0x200000
    mul ecx
    or  eax, 0b10000011          ; present | writable | huge
    mov [page_table_l2 + ecx*8], eax
    inc ecx
    cmp ecx, 512
    jne .low_loop

; Higher half: PML4[511] -> PDPT[510] -> PD
mov eax, page_table_l3_high
or  eax, 0b11
mov [page_table_l4 + 511*8], eax
mov eax, page_table_l2_high
or  eax, 0b11
mov [page_table_l3_high + 510*8], eax

; Physmap: PML4[272] -> PDPT[0] -> PD
mov eax, page_table_l3_physmap
or  eax, 0b11
mov [page_table_l4 + 272*8], eax
mov eax, page_table_l2
or  eax, 0b11
mov [page_table_l3_physmap + 0*8], eax
```

### 3.4 Enable Paging and Long Mode

```nasm
mov eax, page_table_l4
mov cr3, eax

mov eax, cr4
or  eax, 1 << 5                  ; CR4.PAE
mov cr4, eax

mov ecx, 0xC0000080              ; IA32_EFER
rdmsr
or  eax, 1 << 8                  ; EFER.LME
wrmsr

mov eax, cr0
or  eax, 1 << 31                 ; CR0.PG
mov cr0, eax
```

### 3.5 GDT and 64-bit Jump

```nasm
lgdt [gdt64.pointer]
jmp gdt64.code_segment:long_mode_start
```

The GDT contains a null descriptor and a single 64-bit code descriptor.

## Stage 4: 64-bit Kernel Entry

**File**: `src/arch/AMD64/boot/main64.asm`

```nasm
long_mode_start:
    xor ax, ax
    mov ss, ax
    mov ds, ax
    mov es, ax
    mov fs, ax
    mov gs, ax

    ; Pass the Multiboot2 pointer as the first argument.
    mov rdi, [rel multiboot_info_ptr]
    mov rax, kernel_main
    call rax

.hang:
    cli
    hlt
    jmp .hang
```

`kernel_main()` must never return; the stub halts if it does.

## Stage 5: Kernel Initialization

**Files**: `src/kernel/core/kernel.c`, `src/kernel/core/mdinit.c`

`kernel_main(uint64_t mb2_ptr)` parses the command line, applies debug and PIT options,
honors `noapic`, and then calls `mdinit_run(mb2_ptr)`. The full sequence lives in
`mdinit.c:init()`.

### 5.1 Early Console and Splash

```c
com_early_init(COM1_PORT);
com_early_init(COM2_PORT);
VGA_Clear();
loading();                       /* text-mode logo and version banner */
com_init(COM1_PORT);             /* loopback test */
com_init(COM2_PORT);
```

### 5.2 Interrupts, FPU, and CPU Features

```c
Interrupts_Init();               /* PIC remap, fault handlers, IRQ, PIT, IDT load */
fpu_init();                      /* x87/SSE enable */
cpu_detect_features(&cpu_features);
cpu_enable_features(&cpu_features);
```

Interrupts stay disabled until the heap is ready, so fault paths can safely allocate.

### 5.3 Memory System

```c
memory_system_init((void*)mb2_ptr);
__asm__ volatile("sti");
```

`memory_system_init()` sets the physmap offset to `0xFFFF880000000000`, parses the
Multiboot2 memory map, initializes the physical frame allocator, calls `paging_init()`,
and initializes the kernel heap. It then runs the memory smoke tests.

### 5.4 ACPI, APIC, and Storage

```c
Interrupts_Apic_Init();          /* ACPI, APIC backend, LAPIC timer */
storage_early_init();            /* PCI, AHCI, SATA, ATA, vDrive */
blockdev_register_vdrives();
```

ACPI and the APIC come up before drivers so handlers registered afterwards are routed to
their final controller. If APIC setup fails, the system stays on PIC/PIT. `storage_early_init`
probes PCI and the storage controllers, then unifies all drives behind vDrive.

### 5.5 VFS and SQRM Bootstrap

```c
fs_init();
fd_init();
shm_init();
sqrm_load_initmod();             /* drivers bundled in initmod.tpk */
```

Filesystem modules register through SQRM. `sqrm_load_initmod()` runs before boot-drive
detection so filesystem drivers from `initmod.tpk` are available when scanning partitions.

### 5.6 Boot Drive Detection

```c
boot_drive_index = detect_boot_drive();
```

The kernel scans every ready vDrive for `/ModuOS/System64/mdsys.sqr`. Optical drives are
mounted as whole-disk ISO9660. Hard drives scan MBR partitions 1-4 first, then fall back to
the whole disk. Non-boot mounts are unmounted so they do not clutter the mount table. If no
boot drive is found the kernel continues with a warning; SQRM can still load modules from
`initmod.tpk`.

### 5.7 Remaining SQRM and Devices

```c
sqrm_load_early_drivers();       /* graphics, drive, filesystem modules */
fs_rescan_all();
sqrm_load_late_drivers();        /* USB, network, audio, ... */
devices_late_init();             /* DevFS nodes and input subsystem */
```

`fs_rescan_all()` picks up drives and partitions brought online by external drive modules.
In-kernel USB has been retired in favor of the `uuhci`/`usbmaster` SQRM stack.

### 5.8 Process System and SMP

```c
amd64_gdt_init();
smp_init_bsp_early();
process_management_init();
syscall_init();
smp_init_aps();
```

The GDT is loaded before per-CPU `GS_BASE` setup. Application processors are brought online
only after the BSP's GDT/TSS, vector table, paging, per-CPU state, and APIC are ready.

### 5.9 Init Process

Back in `kernel_main()`:

```c
bootscreen_overlay_set_enabled(0);
VGA_Clear();
tty_init();                                  /* VT1..VT4 and ptys */
process_t *initp = create_init_process("/ModuOS/System64/automan.sqr");
/* automan must be PID 1 */
__asm__ volatile("sti");
for (;;) {
    schedule();
    __asm__ volatile("hlt");
}
```

`automan` (PID 1) starts the userland services: `userctl`, `netd`, and four `getty`
instances. The kernel then idles, scheduling on timer ticks.

## Stage 6: Userland

`getty` presents a login prompt on each virtual console. After authentication, the user
receives the Zenith 5.1 shell. The shell resolves non-built-in commands to
`/Apps/<name>.sqr` and external coreutils.

## Memory Layout After Boot

```text
Virtual:
0x0000000000000000 - 0x00007FFFFFFFFFFF : User space (128TB)
0xFFFF800000000000 - ...                : Kernel heap (grows upward)
0xFFFF880000000000 - 0xFFFF883FFFFFFF   : Physmap window (1GiB, early boot)
0xFFFFFFFF80000000 - 0xFFFFFFFFFFFFFFFF : Kernel code/data

Physical:
0x0000000000000000 - 0x00000000000FFFFF : Real-mode/BIOS area (1MiB)
0x0000000000100000 - ...                : Boot/entry code
0x0000000000200000 - ...                : Kernel image load address
...                                     : Kernel heap, page tables, free RAM
```

Per-process page tables share the higher-half kernel mappings and keep the lower half
private.

## Boot Drive Detection

The boot marker is `/ModuOS/System64/mdsys.sqr`:

```text
for each ready vDrive:
    if optical:
        mount whole disk as ISO9660
    else:
        for partition 1..4:
            mount partition, check marker
        if not found:
            mount whole disk, check marker
    if marker exists:
        record vDrive id and mount slot
        boot drive becomes the current mount (used for /... paths)
        also available via $/mnt/vDriveN/
    else:
        unmount
```

## Debugging Boot Issues

### Serial Logging

Boot output goes to COM1. `run.bat` captures it as `com1.log`; `com3.log` carries the
userland console. Increase verbosity with `--debug=on` or `--debug=med` on the GRUB
command line.

### Common Failures

**Hang after GRUB**

- Multiboot2 header magic or checksum is wrong.
- Kernel is not loaded at the expected physical address.

**Triple fault / reboot**

- Early page tables do not cover the kernel.
- Invalid IDT entry.
- Stack overflow in the bootstrap or early init.

**No boot drive**

- `/ModuOS/System64/mdsys.sqr` is missing from the image.
- The filesystem module for that image did not load from `initmod.tpk`.
- MBR partition table is missing or malformed.

**Black screen**

- Framebuffer hand-off failed; check COM1 for `[FB]` messages.
- The system falls back to VGA text mode.

### QEMU Debug Flags

```bash
qemu-system-x86_64 -d int,cpu_reset -no-reboot
```

## Next Steps

- [Memory Management](Memory-Management.md) - Paging details
- [Interrupt Handling](Interrupt-Handling.md) - IDT/IRQ/APIC setup
- [System Architecture](System-Architecture.md) - Overall design
- [Device Drivers](Device-Drivers.md) - Driver initialization
