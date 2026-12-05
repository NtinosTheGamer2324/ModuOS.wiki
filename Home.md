# ModuOS Wiki

Welcome to the **ModuOS** documentation wiki! ModuOS is a hobby 64-bit operating system written in C and x86-64 assembly, designed for learning operating system development and experimentation.

**Current release:** ModuOS 0.6.8 (*bruh*, build 69), November 2026.

## 📚 Documentation Sections

### Getting Started
- [Introduction](Introduction.md) - Overview of ModuOS and its goals
- [Quick Start Guide](Quick-Start-Guide.md) - Get up and running in minutes
- [Building ModuOS](Building-ModuOS.md) - Detailed build instructions
- [Running & Testing](Running-and-Testing.md) - How to run and test the OS

### Architecture & Design
- [System Architecture](System-Architecture.md) - High-level system design
- [Boot Process](Boot-Process.md) - From GRUB to kernel entry
- [Memory Management](Memory-Management.md) - Physical memory, paging, and heap
- [Process Management](Process-Management.md) - Multitasking and scheduling
- [Interrupt Handling](Interrupt-Handling.md) - IDT, IRQs, and exception handling
- [System Calls](System-Calls.md) - Syscall interface and implementation

### Subsystems
- [File Systems](File-Systems.md) - MDFS, FAT32, ISO9660, ext2, and VFS layer
- **[MDFS (ModularFS)](MDFS/MDFS-Introduction.md)** - Native filesystem - **See MDFS subfolder for detailed docs**
  - [Overview](MDFS/Overview.md)
  - [ACL Permissions](MDFS/ACL-Permissions.md) - NTFS-like access control
  - [How to Replicate](MDFS/How-To-Replicate.md)
- [Device Drivers](Device-Drivers.md) - Hardware abstraction and drivers
- [Storage Drivers](Storage-Drivers.md) - ATA, ATAPI, AHCI/SATA
- [Graphics System](Graphics-System.md) - VGA text mode and SQRM framebuffer GPU drivers (QXL/VMSVGA/MD-VGA)
- [Input System](Input-System.md) - PS/2 keyboard and mouse
- [PCI Subsystem](PCI-Subsystem.md) - Device enumeration and management

### Development
- [Project Structure](Project-Structure.md) - Code organization
- [Coding Standards](Coding-Standards.md) - Style guide and conventions
- [Debugging Guide](Debugging-Guide.md) - Tools and techniques
- [Contributing](Contributing.md) - How to contribute to ModuOS

### User Guide
- [Shell Commands](Shell-Commands.md) - Built-in and userland commands
- [Applications](Applications.md) - Available applications
- [SQR / SQRM / SQRL Formats](SQRELF-Formats.md) - What .sqr/.sqrm/.sqrl mean (SQRELF)
- [Games](Games.md) - Built-in games documentation
- [Version History](Version-History.md) - Every release from prototype to 0.6.8

### API Reference
- [Kernel API](Kernel-API.md) - Internal kernel functions
- [Driver API](Driver-API.md) - Driver development interface
- [Syscall Reference](Syscall-Reference.md) - User-space system calls
- [Filesystem API](Filesystem-API.md) - FS operations

## 🔗 Quick Links

- [GitHub Repository](https://github.com/NtinosTheGamer2324/ModuOS)
- [Issue Tracker](https://github.com/NtinosTheGamer2324/ModuOS/issues)
- [OSDev Wiki](https://wiki.osdev.org) - General OS development resources

## 📝 License

ModuOS is licensed under **GNU General Public License v2.0**. See [LICENSE](../LICENSE.md) for details.

---

<p align="center">Made with ❤️ for learning and fun</p>
