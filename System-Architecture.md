# System Architecture

This document describes the high-level architecture and design of ModuOS.

## Architecture Overview

ModuOS uses a **hybrid kernel** architecture. Core kernel services and most drivers run in kernel
space (Ring 0), while user applications and services run in user space (Ring 3). Drivers,
filesystems, GPU backends, networking, and audio can also be loaded as **SQRM** modules. Userland
communicates with the kernel through system calls, DevFS, shared memory, or service mailboxes.

```
┌─────────────────────────────────────────────────────────┐
│                   User Space (Ring 3)                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │  Shell   │  │  Games   │  │   Apps   │  │   ELF   │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬────┘ │
└───────┼─────────────┼─────────────┼─────────────┼──────┘
        │             │             │             │
        └─────────────┴─────────────┴─────────────┘
             SYSCALL / SYSRET (legacy INT 0x80 retained)
        ┌─────────────────────────────────────────────────┐
        │                                                 │
┌───────┼────────────────────────────────────────────────┼┐
│       │         Kernel Space (Ring 0)                  ││
│  ┌────▼────────────────────────────────────────────────▼┐│
│  │            System Call Interface (syscall.c)         ││
│  └────┬─────────────────────────────────────────────┬───┘│
│       │                                             │    │
│  ┌────▼──────────────┐      ┌──────────────────────▼──┐ │
│  │  Process Manager  │      │   Memory Management     │ │
│  │  - Scheduler      │      │   - Physical allocator  │ │
│  │  - Context Switch │      │   - Paging (PML4)       │ │
│  │  - ELF Loader     │      │   - Kernel Heap         │ │
│  └───────────────────┘      └─────────────────────────┘ │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │        Virtual File System (VFS) Layer             │ │
│  │  ┌────────┐ ┌────────┐ ┌──────┐ ┌───────────────┐  │ │
│  │  │  MDFS  │ │ FAT32  │ │ ISO  │ │ ext2 / DevFS  │  │ │
│  │  └───┬────┘ └───┬────┘ └──┬───┘ └───────┬───────┘  │ │
│  └──────┼──────────┼─────────┼─────────────┼──────────┘ │
│         └──────────┴─────────┴─────────────┘            │
│  ┌────────────────────────────────────────────────────┐ │
│  │              Device Drivers                        │ │
│  │  ┌─────────┐ ┌─────────┐ ┌────────┐ ┌──────────┐  │ │
│  │  │ ATA/SATA│ │  vDrive │ │  VGA   │ │ PS/2/USB │  │ │
│  │  └────┬────┘ └────┬────┘ └───┬────┘ └────┬─────┘  │ │
│  └───────┼───────────┼──────────┼───────────┼────────┘ │
│          └───────────┴──────────┴───────────┘          │
│  ┌────────────────────────────────────────────────────┐ │
│  │          Hardware Abstraction Layer                │ │
│  │  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐           │ │
│  │  │ IDT  │  │ APIC │  │ PCI  │  │ ACPI │           │ │
│  │  └──────┘  └──────┘  └──────┘  └──────┘           │ │
│  └────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
                         │
        ┌────────────────┴────────────────┐
        │       Hardware (Ring -1)        │
        │  CPU  │  RAM  │  Drives  │ I/O  │
        └─────────────────────────────────┘
```

## Core Components

### 1. Boot Subsystem
- **Location**: `src/arch/AMD64/boot/` and `src/kernel/core/mdinit.c`
- **Purpose**: Initialize the CPU and transition to long mode
- **Components**:
  - `header.asm`: Multiboot2 header
  - `main.asm`: 32-bit bootstrap code
  - `main64.asm`: 64-bit kernel entry point
  - `mdinit.c`: Kernel initialization sequence

**Boot Flow**:
```
GRUB → Multiboot2 Header → 32-bit Protected Mode →
Enable Paging → Long Mode → kernel_main() → mdinit →
ACPI/APIC → PCI → storage → SQRM modules → process/SMP → automan
```

### 2. Memory Management
- **Location**: `src/kernel/memory/`
- **Purpose**: Manage physical and virtual memory

**Components**:
- **Physical Memory Manager** (`phys.c`):
  - Bitmap-based allocator
  - 4KB page granularity
  - Tracks free/used pages
  
- **Virtual Memory Manager** (`paging.c`):
  - 4-level paging (PML4 → PDPT → PD → PT)
  - Higher-half kernel at `0xFFFFFFFF80000000`
  - Per-process user address spaces
  - Shared kernel mappings across processes

- **Kernel Heap** (`kheap.c`):
  - Dynamically sized heap starting at `0xFFFF800000000000`
  - `kmalloc`/`kfree` interface with alignment support
  - Page-backed allocation with a free list

**Memory Layout**:
```
0x0000000000000000 - 0x00007FFFFFFFFFFF  User Space (128TB)
0xFFFF800000000000 - 0xFFFFFFFFFFFFFFFF  Kernel Space (128TB)
  0xFFFFFFFF80000000 - 0xFFFFFFFFFFFFFFFF  Kernel Code/Data
```

### 3. Process Management
- **Location**: `src/kernel/process/`
- **Purpose**: Multitasking and process scheduling

**Components**:
- **Process Manager** (`process.c`, `process_table.c`):
  - Process creation/termination
  - Process table (256 max processes)
  - Up to 1024 file descriptors per process
  - POSIX signals, sessions, and process groups

- **Scheduler** (`scheduler.c`):
  - HTDS (Hybrid-Tree Decay Scheduler) with a vruntime-keyed red-black tree
  - Per-CPU runqueues; work-stealing from busier CPU queues when a CPU is idle
  - Stall detector (~6s idle threshold) dumps stuck runqueues
  - Nice values from -20 to +19; `vruntime` accounting with minimum granularity on voluntary yield
  - Preemptive multitasking

- **Threads** (`thread.c`):
  - Threads share address space, heap, mmap area, and file descriptors
  - Futex-based synchronization

- **Context Switcher** (`context_switch_new.asm`):
  - Save/restore CPU state
  - Switch CR3 and TSS RSP0
  - Lazy FPU state switching

**Process States**:
```
READY → RUNNING → BLOCKED/SLEEPING → READY
   ↓
ZOMBIE → TERMINATED
```

### 4. Interrupt Handling
- **Location**: `src/arch/AMD64/interrupts/`
- **Purpose**: Handle CPU exceptions and hardware interrupts

**Components**:
- **IDT** (`idt.c`): Interrupt Descriptor Table setup
- **ISR** (`isr.asm`): Interrupt Service Routines (0-31)
- **IRQ** (`irq.c`): Hardware interrupt dispatch
- **APIC** (`src/arch/AMD64/apic/`): MADT parsing, LAPIC, IOAPIC, and LAPIC timer
- **PIC** (`pic.c`): 8259 fallback when APIC is unavailable
- **Timer** (`timer.c`): PIT and LAPIC timer

**Interrupt Vector Table**:
```
0-31:  CPU Exceptions (Faults)
32+:   APIC/IOAPIC or PIC hardware interrupts
IPI:   SMP reschedule and bring-up vectors
```
System calls use the `SYSCALL`/`SYSRET` fast path rather than an interrupt gate.

### 5. File System Layer
- **Location**: `src/fs/`
- **Purpose**: Abstract file system access

**Architecture**:
- **VFS Core** (`fs.c`): Mount slots, path resolution for `/...`, and `$/...` namespace routing
- **DevFS** (`devfs.c`): Device nodes under `$/dev/...`
- **UserFS / HVFS** (`userfs.c`, `hvfs.c`): IPC-backed virtual filesystems
- **MDFS** (`modules/mdfs_sqrm.c`): Native read/write filesystem
- **FAT16/FAT32** (`modules/fat16_sqrm.c`, `modules/fatt32_sqrm.c`): MS-DOS compatible filesystems
- **ISO9660** (`modules/iso9660_sqrm.c`): CD-ROM filesystem
- **ext2** (`modules/ext2_sqrm.c`): Linux-compatible filesystem
- **File Descriptors** (`fd.c`): Per-process descriptor tables with shared open-file descriptions

**Mount System**:
```
Slot 0..25 → vDrive + partition
$/mnt/vDriveN/... → explicit mount view
$/dev/... → DevFS
```
Mounts are addressed by slot, not by DOS drive letters.

### 6. Device Drivers

**Storage Drivers**:
- **ATA/ATAPI** (`drivers/Drive/ATA/`): IDE drives and CD-ROMs
- **AHCI/SATA** (`drivers/Drive/SATA/`): Modern SATA controllers
- **vDrive** (`drivers/Drive/vDrive.c`): Unified virtual drive abstraction

**Graphics Drivers**:
- **VGA** (`drivers/graphics/VGA.c`): Text mode 80x25
- **Framebuffer console** (`drivers/graphics/fb_console.c`)
- **SQRM GPU modules**: QXL, VMSVGA, MD-VGA, and Intel i915 backends

**Input Drivers**:
- **PS/2** (`drivers/input/ps2/`): Keyboard and mouse
- **USB**: `usbmaster_sqrm` with UHCI/OHCI/EHCI support and HID class modules

**Networking & Audio**:
- **NIC SQRM modules**: e1000 and RTL8168
- **Audio SQRM modules**: AC'97 and Intel HDA, with `audmgr`

**System Drivers**:
- **PCI** (`drivers/PCI/`): Device enumeration
- **ACPI** (`drivers/power/`): Power management
- **APIC** (`arch/AMD64/apic/`): Interrupt controllers
- **RTC** (`drivers/Time/`): Real-time clock
- **SMBIOS** (`kernel/boot/smbios.c`): System information

### 7. System Call Interface
- **Location**: `src/kernel/syscall/`
- **Purpose**: User-kernel communication

**Mechanism**: `SYSCALL`/`SYSRET` fast path (`syscall64_entry.asm`)

**Syscall Convention**:
```
RAX: Syscall number
RDI: Argument 1
RSI: Argument 2
RDX: Argument 3
R10: Argument 4
R8:  Argument 5
R9:  Argument 6
Return: RAX (negative values are -errno)
```

**Available Syscalls** (see `syscall_numbers.h`):
- Process control (exit, fork, execve, wait, signals)
- File I/O (open, close, read, write, stat, directories)
- Memory management (mmap, munmap, shm_open, sbrk)
- Identity (getuid, setuid, getgid, setgid)
- Threads (thread_create, thread_join, futex)
- Mounts and direct vDrive I/O
- Dynamic linker hand-off (`dlinfo`)

### 8. Userland
- **Location**: `userland/`
- **Purpose**: User-space programs

**Programs**:
- `zenith5.1.c`: Default shell
- `coreutils/`: ls, cat, cp, mv, rm, mkdir, mount, and related utilities
- `login.c`, `getty.c`, `chvt.c`: Console login and virtual-console tools
- `userctl.c`, `passwd.c`, `adduser.c`: Account management
- `netd.c`, `mcurl.c`, `sshc.c`, `sshd.c`: Networking and remote access
- `mdw.c`, `mdedit.c`, `mdfm.c`, `mdterm.c`: MDW desktop environment
- `zsfetch.c`, `memtest.c`: System information and memory testing

**Build System**: Separate build with `userland/build.sh` and the user-space linker script

## Design Decisions

### Why Monolithic?
- **Simplicity**: Core services share kernel space and avoid IPC overhead
- **Performance**: Direct function calls for hot paths
- **Learning**: Easier to understand and implement

### Why SQRM Modules?
SQRM keeps the core kernel small while allowing drivers and services to be loaded at boot or
at runtime. Modules run in kernel space but are developed against a stable SDK in `sdk/`.

### Address Space
Each process has its own user page table (CR3). The higher-half kernel mappings are shared by
all address spaces, while the lower half is private to the process. This enables isolation and
per-process `mmap` regions.

### Scheduling Algorithm
HTDS was chosen for:
- Fair CPU distribution across nice values
- Good interactive behavior
- Predictable accounting through `vruntime`
- Per-CPU runqueues (no global tree) for smooth SMP scaling
- Work-stealing keeps idle CPUs busy when other queues have pending work

## Kernel Entry Point

The kernel starts at `kernel_main()` in `src/kernel/core/kernel.c`, with the main initialization
sequence in `src/kernel/core/mdinit.c`:

```c
void kernel_main(void) {
    // 1. Initialize COM ports and parse Multiboot2 info
    // 2. Initialize physical/virtual memory and the kernel heap
    // 3. Set up IDT, ACPI, APIC/IOAPIC, and timers
    // 4. Enumerate PCI, AHCI/SATA/ATA, and vDrive
    // 5. Initialize DevFS and mount filesystems
    // 6. Load SQRM modules (storage, GPU, network, audio, USB)
    // 7. Initialize process management and bring up APs
    // 8. Initialize SYSCALL/SYSRET
    // 9. Launch automan (PID 1), which starts userctl, netd, and getty
}
```

## Data Flow Examples

### File Read Operation
```
User Program → syscall(SYS_READ) →
fd_read() → VFS → MDFS/FAT32/ISO9660/ext2 SQRM module →
vDrive → ATA/AHCI/SATA driver → Hardware
```

### Timer Interrupt
```
LAPIC timer (or PIT fallback) → IDT → timer handler →
scheduler_tick() → schedule() → context_switch() →
Next Process
```

## Next Steps

- [Boot Process](Boot-Process.md) - Detailed boot sequence
- [Memory Management](Memory-Management.md) - Memory subsystem details
- [Process Management](Process-Management.md) - Multitasking internals
- [File Systems](File-Systems.md) - FS implementation
