# ModuOS Wiki

Welcome to the ModuOS documentation wiki! This comprehensive guide covers everything you need to know about ModuOS, from getting started to advanced kernel development.

**Current release:** ModuOS 0.6.8 (*bruh*, build 69), November 2026.

## 📖 Table of Contents

### 🚀 Getting Started
Start here if you're new to ModuOS!

- **[Home](Home.md)** - Wiki overview and navigation
- **[Introduction](Introduction.md)** - What is ModuOS? Goals and features
- **[Quick Start Guide](Quick-Start-Guide.md)** - Get up and running in minutes
- **[Building ModuOS](Building-ModuOS.md)** - Detailed build instructions
- **[Running and Testing](Running-and-Testing.md)** - How to run and test the OS

### 🏗️ Architecture & Design
Understand how ModuOS works under the hood.

- **[System Architecture](System-Architecture.md)** - High-level system design and components
- **[Boot Process](Boot-Process.md)** - From GRUB to kernel entry point
- **[Memory Management](Memory-Management.md)** - Physical memory, paging, and heap
- **[Process Management](Process-Management.md)** - Multitasking and scheduling
- **[Interrupt Handling](Interrupt-Handling.md)** - IDT, IRQs, and exception handling
- **[System Calls](System-Calls.md)** - Syscall interface and implementation

### 💾 Subsystems
Deep dive into specific subsystems.

- **[File Systems](File-Systems.md)** - MDFS, FAT32, ISO9660, ext2, and the VFS layer
- **[MDFS (ModularFS)](MDFS/MDFS-Introduction.md)** - Native read/write filesystem
- **[Device Drivers](Device-Drivers.md)** - Hardware abstraction and drivers
- **[Storage Drivers](Storage-Drivers.md)** - ATA, ATAPI, AHCI/SATA
- **[Graphics System](Graphics-System.md)** - VGA text mode and SQRM framebuffer GPU drivers (QXL/VMSVGA/MD-VGA)
- **[Input System](Input-System.md)** - PS/2 keyboard and mouse
- **[PCI Subsystem](PCI-Subsystem.md)** - Device enumeration and management

### 👨‍💻 Development
For contributors and kernel developers.

- **[Project Structure](Project-Structure.md)** - Code organization and layout
- **[Coding Standards](Coding-Standards.md)** - Style guide and conventions
- **[Debugging Guide](Debugging-Guide.md)** - Tools and techniques for debugging
- **[Contributing](Contributing.md)** - How to contribute to ModuOS

### 👤 User Guide
Using ModuOS as an end-user.

- **[Shell Commands](Shell-Commands.md)** - Built-in and userland commands
- **[Applications](Applications.md)** - Available applications and tools
- **[SQR / SQRM / SQRL Formats](SQRELF-Formats.md)** - What .sqr/.sqrm/.sqrl mean (SQRELF)
- **[Games](Games.md)** - Built-in games and controls
- **[Version History](Version-History.md)** - Every release from prototype to present

### 📚 API Reference
Programming interfaces for kernel and user-space.

- **[Kernel API](Kernel-API.md)** - Internal kernel functions
- **[Driver API](Driver-API.md)** - Driver development interface
- **[Syscall Reference](Syscall-Reference.md)** - User-space system calls
- **[Filesystem API](Filesystem-API.md)** - FS driver interface

## 🎯 Quick Navigation by Task

### I want to...

**...get ModuOS running**
→ [Quick Start Guide](Quick-Start-Guide.md)

**...understand how it works**
→ [System Architecture](System-Architecture.md) → [Boot Process](Boot-Process.md)

**...develop a driver**
→ [Driver API](Driver-API.md) → [Device Drivers](Device-Drivers.md) → [Coding Standards](Coding-Standards.md)

**...add a new filesystem**
→ [Filesystem API](Filesystem-API.md) → [File Systems](File-Systems.md)

**...fix a bug**
→ [Debugging Guide](Debugging-Guide.md) → [Contributing](Contributing.md)

**...write a user program**
→ [Syscall Reference](Syscall-Reference.md) → [Applications](Applications.md)

**...understand memory management**
→ [Memory Management](Memory-Management.md) → [Process Management](Process-Management.md)

**...learn about interrupts**
→ [Interrupt Handling](Interrupt-Handling.md) → [Boot Process](Boot-Process.md)

## 📊 Documentation Status

| Section | Status | Last Updated |
|---------|--------|--------------|
| Getting Started | ✅ Complete | 2026 |
| Architecture | ✅ Complete | 2026 |
| Subsystems | ✅ Complete | 2026 |
| Development | ✅ Complete | 2026 |
| User Guide | ✅ Complete | 2026 |
| API Reference | ✅ Complete | 2026 |

## 🔗 External Resources

### Learning OS Development
- [OSDev Wiki](https://wiki.osdev.org) - Comprehensive OS development resource
- [OS Dev Forums](https://forum.osdev.org) - Community help and discussions
- [Intel x86-64 Manual](https://software.intel.com/content/www/us/en/develop/articles/intel-sdm.html) - Official CPU documentation
- [AMD64 Architecture](https://developer.amd.com/resources/developer-guides-manuals/) - AMD processor manuals

### Tools & References
- [GRUB Manual](https://www.gnu.org/software/grub/manual/) - Bootloader documentation
- [QEMU Documentation](https://www.qemu.org/docs/master/) - Emulator guide
- [GDB Manual](https://sourceware.org/gdb/current/onlinedocs/gdb/) - Debugger reference

### Related Projects
- [SerenityOS](https://github.com/SerenityOS/serenity) - Unix-like OS
- [ToaruOS](https://github.com/klange/toaruos) - Educational OS
- [xv6](https://github.com/mit-pdos/xv6-public) - Simple Unix-like teaching OS

## 🤝 Contributing to Documentation

Found an error? Want to improve the docs?

1. Documentation is in the `wiki-repo/` folder
2. Use Markdown format (`.md` files)
3. Follow existing structure and style
4. Submit a pull request

See [Contributing](Contributing.md) for details.

## 💡 Tips for Reading

- **New to OS dev?** Start with [Introduction](Introduction.md) and [System Architecture](System-Architecture.md)
- **Want to code?** Jump to [Quick Start Guide](Quick-Start-Guide.md) and [Contributing](Contributing.md)
- **Debugging issues?** Check [Debugging Guide](Debugging-Guide.md) first
- **Use the search!** Most Markdown readers support text search (Ctrl+F)

## 📝 Documentation Conventions

Throughout this wiki:

- **Code blocks** show actual code examples
- **File paths** use `code` formatting: `src/kernel/kernel.c`
- **Commands** are shown with `$` prompt: `$ make build`
- **Register names** use uppercase: `RAX`, `CR3`, `RIP`
- **Addresses** use hex notation: `0xFFFFFFFF80000000`

## 🆘 Getting Help

- **GitHub Issues**: [Report bugs or ask questions](https://github.com/NtinosTheGamer2324/ModuOS/issues)
- **Documentation**: Search this wiki first!
- **OSDev Community**: [wiki.osdev.org](https://wiki.osdev.org) and forums

## 📄 License

ModuOS is licensed under **GNU General Public License v2.0**.

Documentation is provided under the same license.

---

<p align="center">
  <strong>Happy Hacking! 🚀</strong><br>
  Made with ❤️ by the ModuOS community
</p>
