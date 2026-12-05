# Introduction to ModuOS

## What is ModuOS?

**ModuOS** is a hobby operating system project designed for educational purposes and experimentation. It's a 64-bit operating system written primarily in C with x86-64 assembly for low-level operations.

## Project Goals

- **Learning**: Understand OS fundamentals through hands-on implementation
- **Experimentation**: Test OS design concepts and algorithms
- **Modularity**: Clean separation between kernel, drivers, and userland
- **Simplicity**: Keep code readable and well-documented

## Key Features

### Core Kernel
- **64-bit Long Mode**: Higher-half x86-64 kernel with Multiboot2 boot
- **SMP**: AP bring-up and per-CPU runqueues (up to 8 CPUs)
- **Memory Management**:
  - Physical memory allocator with bitmap tracking
  - Virtual memory with 4-level paging and per-process address spaces
  - Dynamically sized kernel heap
  - Shared memory and `mmap`
- **Process Management**:
  - Preemptive HTDS scheduler with per-CPU runqueues, work-stealing, stall detection, and nice values
  - POSIX-style `fork`, `execve`, `waitpid`, signals, sessions, and process groups
  - Threads with futexes
  - ELF loading and dynamic linking (`LD-MODUOS.SQRL`)
- **SQRM Modules**: Loadable kernel modules for drivers, filesystems, graphics, networking,
  audio, and input
- **Terminals**: Kernel TTY line discipline, PTYs, and four virtual consoles

### Hardware Support
- **Storage**: ATA/ATAPI (IDE), AHCI/SATA controllers, unified `vDrive` layer
- **Graphics**: VGA text, framebuffer console, MVC3, QXL/VMSVGA/MD-VGA SQRM GPUs
- **Input**: PS/2 keyboard and mouse, USB HID through `usbmaster`
- **Networking**: e1000 and RTL8168 SQRM NIC drivers
- **Audio**: AC'97 and Intel HDA SQRM drivers
- **System**: PCI enumeration, ACPI, APIC/IOAPIC/LAPIC, RTC, SMBIOS

### File Systems
- **MDFS (ModularFS)**: Native read/write filesystem with ACL permissions
- **FAT16/FAT32**: MS-DOS compatible file systems
- **ISO9660**: CD-ROM file system (read-only)
- **ext2**: Linux-compatible filesystem
- **DevFS**: Device-tree filesystem at `$/dev/...`
- **UserFS / HVFS**: IPC-backed virtual filesystems
- **VFS**: Mount slots, relative path resolution, and `$/...` namespace routing

### Networking
- **netd**: DHCP, ARP, ICMP, UDP, and TCP over shared-memory IPC
- **Libraries**: DNS, TLS, and crypto
- **Tools**: `mcurl`, `sshc`, `sshd`, and the loopback URS shell

### Userland
- **System Calls**: POSIX-style syscall interface using `SYSCALL`/`SYSRET`
- **Shell**: Zenith 5.1 with external coreutils in `/Apps`
- **Login**: `getty`, `login`, `chvt`, and multi-user account management
- **Desktop**: MDW window manager, NodGL, taskbar, file manager, editor, terminal
- **Standard Programs**: ls, cat, cp, mv, rm, ps, zsfetch, pakman, mdparted
- **Games**: raygfx, snakegfx, minesgfx, neontank, maze2d, mddino, and more

## System Requirements

### Development Environment
- **Docker Desktop**: For the cross-compilation toolchain
- **QEMU**: For testing and emulation (x86_64)
- **Disk Images**: `disk.img` (1GB FAT32) required; `ext2.img` and `mdfs_disk.img` are used by
  the default `run.bat` configuration

### Target Hardware (Virtual)
- **CPU**: x86-64 compatible processor with APIC support
- **RAM**: Minimum 512MB (4GB used by `run.bat`)
- **Storage**: IDE, AHCI, or SATA controller
- **BIOS/UEFI**: Multiboot2-compatible bootloader (GRUB2)

## Design Philosophy

### Monolithic Kernel
ModuOS uses a monolithic kernel architecture where drivers and core services run in kernel space. This simplifies development and provides direct hardware access.

### Modular Components
Despite being monolithic, the code is organized into clear subsystems:
- **arch/**: Architecture-specific code (AMD64)
- **kernel/**: Core kernel services
- **drivers/**: Hardware drivers
- **fs/**: File system implementations
- **userland/**: User-space programs

### Educational Focus
The code prioritizes clarity and documentation over performance. This makes it ideal for learning but not suitable for production use.

## What ModuOS is NOT

- **Not production-ready**: This is a hobby/learning project
- **Not fully POSIX compliant**: Uses a POSIX-style but custom syscall interface
- **Not a secure multi-user system**: UID/GID and login exist, but the security model is
  educational rather than hardened
- **Not a general-purpose distribution**: The userland is small and built specifically for ModuOS

## Technology Stack

- **Language**: C (C99/C11) and x86-64 NASM assembly
- **Bootloader**: GRUB2 (Multiboot2 protocol)
- **Compiler**: GCC cross-compiler (x86_64-elf-gcc)
- **Build System**: GNU Make
- **Emulator**: QEMU (qemu-system-x86_64)
- **Container**: Docker (for reproducible builds)

## Project History

ModuOS is developed by **New Technologies Software** as an educational project to explore operating
system internals, x86-64 architecture, and low-level system programming. The project has been in
active development since the CoolOS/DinOS prototypes and reached its first public release as
ModuOS 0.3.9. The current release is 0.6.8 (November 2026).

## Next Steps

- [Quick Start Guide](Quick-Start-Guide.md) - Get ModuOS running
- [System Architecture](System-Architecture.md) - Understand the design
- [Building ModuOS](Building-ModuOS.md) - Build from source
