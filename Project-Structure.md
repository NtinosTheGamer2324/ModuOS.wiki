# Project Structure

Overview of the ModuOS source code organization.

## Directory Layout

```
ModuOS/
├── buildenv/              # Docker build environment
├── include/               # Header files
│   └── moduos/
│       ├── arch/          # Architecture-specific headers (AMD64)
│       ├── drivers/       # Driver headers
│       ├── fs/            # Filesystem headers
│       ├── kernel/        # Kernel subsystem headers
│       ├── lib/           # Kernel libraries (ILIB)
│       └── usbmaster/     # USB host-controller API
├── src/                   # Kernel source
│   ├── arch/AMD64/        # Boot, GDT, IDT, APIC, SMP, syscalls
│   ├── drivers/           # ATA, AHCI, VGA, PCI, ACPI, input, RTC
│   ├── fs/                # VFS, DevFS, UserFS, HVFS, path handling
│   └── kernel/            # Memory, process, TTY, IPC, SQRM, syscalls
├── modules/               # SQRM loadable modules
│   ├── NET/               # e1000 and RTL8168 drivers
│   ├── QXL/               # QXL GPU driver
│   ├── VMSVGA/            # VMware SVGA GPU driver
│   └── *_sqrm.c           # Filesystems, audio, USB, GPU, services
├── sdk/                   # SQRM SDK and templates
├── userland/              # User-space programs and libc
│   ├── coreutils/         # ls, cat, cp, mv, mount, ...
│   ├── libc/              # ModuOS libc
│   └── thirdparty/        # Vendored third-party code (miniz)
├── targets/AMD64/         # Build target
│   ├── iso/               # ISO filesystem layout
│   └── linker.ld          # Kernel linker script
├── tools/                 # Build, image, and font tooling
├── wiki-repo/             # Documentation wiki source
├── LICENSES/              # Third-party licenses and CLA
├── Makefile               # Build system
├── run.bat                # Build and run script
├── setup.bat              # Environment bootstrap
└── readme.md              # Project README
```

## Source Organization

### Architecture Layer (`src/arch/AMD64/`)

```
arch/AMD64/
├── boot/                  # Multiboot2 header and long-mode entry
│   ├── header.asm
│   ├── main.asm
│   └── main64.asm
├── apic/                  # MADT, LAPIC, IOAPIC
├── interrupts/            # IDT, ISR, IRQ, PIC, PIT
├── smp/                   # AP trampoline
├── syscall/               # SYSCALL/SYSRET entry and context switch
├── user/                  # Ring 3 entry trampoline
├── cpu.c                  # CPU feature setup
├── cpu_features.c
└── gdt.c
```

### Kernel Core (`src/kernel/`)

```
kernel/
├── boot/                  # ACPI boot, boot screen, SMBIOS
├── core/                  # kernel.c, mdinit.c, panic, SMP, preempt
├── debug/                 # Debug and HID debug output
├── drivers/               # Block device, DMA, GPU core, audio glue
├── events/                # Event system
├── exec/                  # Program execution wrappers
├── fault/                 # Fault handling and lazy FPU
├── io/                    # Port I/O
├── ipc/                   # Shared memory
├── lib/ilib/              # In-kernel compression and asset library
├── loader/                # ELF loader and dynamic-link info
├── memory/                # phys, paging, kheap, usercopy, fork memory
├── modules/               # SQRM loader
├── power/                 # Shutdown/reboot
├── process/               # HTDS scheduler, processes, threads, signals
├── security/              # User identity
├── syscall/               # Syscall dispatcher and implementations
├── tty/                   # TTY, PTY, virtual consoles
└── COM/                   # Serial ports
```

### Drivers (`src/drivers/`)

```
drivers/
├── Drive/
│   ├── vDrive.c           # Unified virtual drive layer
│   ├── ATA/               # ATA and ATAPI
│   └── SATA/              # AHCI, SATA, SATAPI
├── graphics/              # VGA, framebuffer console, fonts
├── input/                 # Input abstraction and PS/2
├── PCI/                   # PCI enumeration
├── power/                 # ACPI and PM timer
└── Time/                  # RTC
```

### File Systems (`src/fs/`)

```
fs/
├── fs.c                   # VFS core and mount slots
├── fd.c                   # File descriptors
├── devfs.c                # DevFS
├── userfs.c               # IPC-backed UserFS
├── hvfs.c / hvfs_cache.c  # High-level VFS and cache
├── path.c / path_norm.c   # Path resolution and normalization
└── mbr_update.c           # MBR partition type updates
```

Filesystem implementations themselves are SQRM modules under `modules/`
(`mdfs_sqrm.c`, `fatt32_sqrm.c`, `fat16_sqrm.c`, `iso9660_sqrm.c`, `ext2_sqrm.c`).

### SQRM Modules (`modules/`)

```
modules/
├── NET/                   # e1000 and RTL8168
├── QXL/                   # QXL GPU
├── VMSVGA/                # VMware SVGA GPU
├── audmgr_sqrm.c          # Audio manager
├── ext2_sqrm.c            # ext2
├── fatt32_sqrm.c          # FAT32
├── fat16_sqrm.c           # FAT16
├── hid_sqrm.c             # USB HID
├── iso9660_sqrm.c         # ISO9660
├── mdfs_sqrm.c            # MDFS
├── net_sqrm.c             # Networking core
├── ramdrive_sqrm.c        # RAM disk
├── rtc_sqrm.c             # RTC
├── usbmaster_sqrm.c       # USB host-controller manager
└── ...
```

## Header Organization

Headers follow the same structure as source files:

```
include/moduos/
├── arch/AMD64/
│   ├── apic/
│   ├── interrupts/
│   └── syscall/
├── drivers/
│   ├── Drive/
│   ├── graphics/
│   ├── input/
│   ├── PCI/
│   ├── power/
│   └── Time/
├── fs/
└── kernel/
    ├── memory/
    ├── process/
    ├── syscall/
    └── tty/
```

## Naming Conventions

### Files

- **C files**: lowercase with underscores (`memory.c`, `mdfs_sqrm.c`)
- **Assembly**: lowercase with underscores (`main.asm`, `isr.asm`)
- **Headers**: lowercase matching the C file (`memory.h`)

### Functions

- **Public API**: `subsystem_operation()` format
  - Example: `process_create()`, `fs_mount_drive()`
- **Private/Static**: `static` functions with file-local names

### Types

- **Structs and enums**: `name_t` suffix
  - Example: `process_t`, `fs_mount_t`, `fs_type_t`

### Constants

- **Macros**: `UPPER_CASE_SNAKE`
  - Example: `MAX_PROCESSES`, `PAGE_SIZE`, `PROCESS_MAX_FDS`

## Build Targets

### ISO Layout

```
targets/AMD64/iso/
├── boot/grub/
│   ├── grub.cfg           # GRUB configuration
│   └── *.pf2              # Fonts
├── Apps/                  # User programs
│   ├── zenith5.1.sqr
│   ├── ls.sqr
│   ├── netd.sqr
│   └── ...
└── ModuOS/
    ├── System64/
    │   ├── mdsys.sqr      # Kernel ELF
    │   ├── md/            # SQRM modules
    │   ├── auto/          # automan scripts
    │   └── system.cfg     # System configuration
    └── shared/
        ├── lib/           # Shared libraries and LD-MODUOS.SQRL
        ├── config/        # Desktop configuration
        └── certs/         # CA bundle
```

## Code Dependencies

```
Applications / Games
        ↓
    Syscalls (SYSCALL/SYSRET)
        ↓
   Kernel Core
        ↓
  Memory Manager ←→ Process Manager
        ↓                 ↓
   File Systems      HTDS Scheduler
        ↓                 ↓
   SQRM Modules     Context Switch
        ↓                 ↓
     Drivers         Interrupts / APIC
```

## Next Steps

- [Coding Standards](Coding-Standards.md) - Style guide
- [Building ModuOS](Building-ModuOS.md) - Build process
- [System Architecture](System-Architecture.md) - Design overview
