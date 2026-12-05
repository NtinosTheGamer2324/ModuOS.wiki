# Version History

<p align="center">
  <img src="https://img.shields.io/badge/Release-v0.6.9-007ec6?style=for-the-badge" alt="Latest Release">
  <img src="https://img.shields.io/badge/Build-164-brightgreen?style=for-the-badge" alt="Current Build">
  <img src="https://img.shields.io/badge/Architecture-AMD64-blueviolet?style=for-the-badge" alt="Architecture">
  <img src="https://img.shields.io/badge/Status-Active%20Development-orange?style=for-the-badge" alt="Status">
</p>

A chronological record of every ModuOS release, tracking architectural evolution from the original bare-metal prototypes to the current multitasking, networked, modular operating system.

---

## Milestone Overview

| Era | Release | Codename | Build | Major Focus |
| :--- | :--- | :--- | :--- | :--- |
| **Current** | **ModuOS 0.6.9** | *bruh2.0* | `build 164` | SMP and threads, modular filesystems, USB/network drivers, desktop and system utilities |
| | ModuOS 0.6.8 | *bruh* | `build 69` | Account services, SSH, expanded networking, process and shared-memory updates |
| | ModuOS 0.6.7 | *Teletype* | `build 41` | Kernel TTYs and PTYs, multi-console login, windowed apps, system and packaging updates |
| **0.6.x** | ModuOS 0.6.6 | *Hello And Goodbye* | `build 32` | Dynamic linking, networking libraries, MDW, GUI applications, system cleanup |
| **0.6.x** | ModuOS 0.6.5 | *The Awakening of the Squirrel* | `build 93` | Full TCP/IP, MDW Window Manager, AC97 Audio, SQRM DRIVE, UMCS |
| | ModuOS 0.6.4 | *LEGAL & FIXES* | `build 27` | Kernel scheduler refresh, MVC3/NodDS display server, new font pipeline |
| | ModuOS 0.6.3 | *Giati mpro* | `build 9` | Experimental networking service, stability bugfixes |
| | ModuOS 0.6.2 | *Graphics* | `build 4` | Replaced legacy VIDEOCTL with MVC3 graphics pipeline |
| | ModuOS 0.6.1 | *Squirrel* | `build 10` | UserFS IPC virtual filesystem stabilization |
| | ModuOS 0.6.0 | *FlyingBird* | `build 30` | Kernel syscall trampoline (`syscall64`), scheduler overhaul |
| **0.5.x** | ModuOS 0.5.6 | *CreativeNod* | `build 23` | SQRM loadable runtime, Zenith 5.1 shell, Automanager |
| | ModuOS 0.5.5 | *BlueGlass* | `build 16` | Ring 3 userland transition & kernel separation |
| | ModuOS 0.5.0 | *Almond* | `build 13` | Experimental UEFI boot path, initial USB groundwork |
| **0.4.x** | ModuOS 0.4.0 | *Nod* | `build 9` | AHCI/SATA storage driver, PCI bus enumeration, DevFS device tree |
| **0.3.x** | ModuOS 0.3.9 | *Publik* | `build 7` | First public release, Zenith 4.1, early multitasking tests |
| | ModuOS 0.3.8 | *I/O* | `build 5` | Zenith 3 shell, extended I/O subsystems |
| | ModuOS 0.3.7 | *Cables* | — | Polling-based ATA persistent disk access |
| | ModuOS 0.3.6 | *Solinas* | — | Zenith 2 shell update, expanded command set |
| | ModuOS 0.3.5 | *ReWrite* | — | Rebranded to ModuOS; core kernel ground-up rewrite, Zenith 1 shell |
| **Pre-ModuOS** | DinOS 0.1–0.3 | *Glass* / *Sleeping* / *Change* | — | Initial I/O primitives, PS/2 keyboard, color VGA renderer |
| | CoolOS | *Prototype* | — | Initial bare-metal "Hello World" proof of concept |

---

## ModuOS 0.6.x Era

### ModuOS 0.6.9 · *bruh2.0* `build 164`

<p align="left">
  <img src="https://img.shields.io/badge/Release-0.6.9-007ec6?style=flat-square" alt="Version 0.6.9">
  <img src="https://img.shields.io/badge/Build-164-brightgreen?style=flat-square" alt="Build 164">
  <img src="https://img.shields.io/badge/Subsystems-SMP%20%7C%20Filesystems%20%7C%20USB%20%7C%20Userland-informational?style=flat-square" alt="Subsystems">
</p>

> ModuOS 0.6.9, “bruh2.0,” expands SMP and threaded process support, modularizes core filesystems, broadens USB and network driver support, and refreshes the desktop and system image.

| Subsystem | Changes and Additions |
| :--- | :--- |
| **SMP & Process Management** | Added MADT-based CPU discovery and application-processor startup support. Expanded per-CPU scheduling, thread support, synchronization, and related process, syscall, and fault-handling paths. |
| **Filesystems & Storage** | Moved FAT32, ISO9660, and MDFS implementations into SQRM modules, added ext2 module support and filesystem-formatting utilities, and updated the VFS, virtual-drive, ATA, and SATA paths. |
| **USB & Networking** | Expanded EHCI, OHCI, and UHCI module support and host-controller APIs. Added the RTL8168 network driver and its firmware. |
| **Audio & System Services** | Updated AC'97 and Intel HDA modules, added userland audio services, and introduced COM-device and power-management interfaces. |
| **Desktop & Userland** | Added GUI toolkit and configuration libraries, thread support in libc, and new utilities and applications for system management, networking, media, graphics, and setup. |
| **Build & System Image** | Updated UEFI ISO generation and refreshed bundled applications, modules, startup configuration, and system packages for build 164. |

### ModuOS 0.6.8 · *bruh* `build 69`

<p align="left">
  <img src="https://img.shields.io/badge/Release-0.6.8-007ec6?style=flat-square" alt="Version 0.6.8">
  <img src="https://img.shields.io/badge/Build-69-brightgreen?style=flat-square" alt="Build 69">
  <img src="https://img.shields.io/badge/Subsystems-Identity%20%7C%20SSH%20%7C%20Networking%20%7C%20Kernel-informational?style=flat-square" alt="Subsystems">
</p>

ModuOS 0.6.8 expands account management and remote shell access while updating networking support and process identity handling.

| Subsystem | Changes and Additions |
| :--- | :--- |
| **Identity & Account Services** | Added a shared-memory IPC service for account lookup, authentication, password changes, user creation, and deletion. Updated login and identity utilities to use the service and apply user and group credentials. |
| **SSH & Remote Shells** | Added an SSH client with password authentication and pinned host keys, plus an SSH daemon that runs authenticated shell sessions on kernel pseudoterminals. Added the unencrypted URS development daemon and Windows client for loopback-only QEMU use. |
| **Crypto & Networking** | Expanded cryptographic and TLS support, updated DNS and HTTPS client functionality, and added a CA certificate bundle. |
| **Kernel Process & Shared Memory** | Improved credential propagation and privilege handling, restricted shared-memory unlinking to its owner or root, and fixed timed and zero-duration process sleeps. |
| **System Image & Packaging** | Updated bundled applications, modules, system configuration, and service startup for build 69; replaced the RTC source placeholder with its driver implementation. |

---

### ModuOS 0.6.7 · *Teletype* `build 41`

<p align="left">
  <img src="https://img.shields.io/badge/Release-0.6.7-007ec6?style=flat-square" alt="Version 0.6.7">
  <img src="https://img.shields.io/badge/Build-41-brightgreen?style=flat-square" alt="Build 41">
  <img src="https://img.shields.io/badge/Subsystems-TTY%20%7C%20PTY%20%7C%20Userland%20%7C%20Packaging-informational?style=flat-square" alt="Subsystems">
</p>

This update brings interactive terminals into the kernel and extends both the userland and bundled system image.

| Subsystem | Changes and Additions |
| :--- | :--- |
| **TTYs & Virtual Consoles** | Added an in-kernel TTY layer with canonical and raw modes, terminal settings, controlling terminals, session and process-group handling, and job-control signals. Added four virtual consoles with keyboard switching, plus pseudoterminals for terminal applications. |
| **File Descriptors & Process Execution** | Moved file descriptors to per-process tables with shared open-file descriptions and reference counting. Updated process execution, syscall, and fault-handling paths. |
| **Login & Terminal Userland** | Added `getty` and `chvt`, enabled multiple console login sessions, and connected login, shells, and terminal applications to the kernel TTY line discipline. Autostart services can now receive arguments. |
| **Windowed Applications** | Added a reusable window/drawing library and demo, plus the `mddino` game and its bundled sprite asset. |
| **Libraries, Drivers & Networking** | Continued the modular libc migration and updated networking utilities and services, audio modules, and MD64API. |
| **Build & System Image** | Improved TPK archive handling, refreshed bundled applications and system configuration, and removed the unused VineDE sources. |

---

### ModuOS 0.6.6 · *Hello And Goodbye* `build 32`

<p align="left">
  <img src="https://img.shields.io/badge/Release-0.6.6-007ec6?style=flat-square" alt="Version 0.6.6">
  <img src="https://img.shields.io/badge/Build-32-brightgreen?style=flat-square" alt="Build 32">
  <img src="https://img.shields.io/badge/Milestone-Major-blueviolet?style=flat-square" alt="Milestone Major">
  <img src="https://img.shields.io/badge/Subsystems-Network%20%7C%20Dynamic%20Linking%20%7C%20MDW%20%7C%20GUI-informational?style=flat-square" alt="Subsystems">
</p>

A major update focused on expanding the userland ecosystem, introducing dynamic linking, improving networking capabilities, and extending the MDW graphical environment.

#### Removed Components
- Removed BlitStudio.
- Removed FlareX.
- Removed legacy NodDS components.
- Removed `netctl`.
- Removed `netman` in favor of `netd`, the working networking daemon.

#### Networking & Libraries
- Introduced the new `netd` SOCKETS API (`sockets.h`).
- Added a DNS library.
- Added a TLS library.
- Added a CRYPTO library.
- Introduced ModuOS CURL with HTTP/HTTPS support.

#### Dynamic Linking & Modules
- Added dynamic linking support.
- Introduced `LD-MODUOS.SQRL`.

#### MDW & Graphical Environment
- Introduced further development of ModuOS Window(s) (Manager) (MDW/MDWM).
- Added ShellMGR for MDW.
- Added GUI MDPARTED.
- Added GUI App Runner.
- Added GUI TaskBar.
- Added GUI System Info.
- Added GUI File Manager.
- Added GUI Text Editor.
- Added MDBINDKEYS for MDW.
- Added the new `kill` application.

#### Hardware & Kernel Interfaces
- Added the new MD64API API for hardware-accelerated randomness (`$/dev/md64api/urandom`).
- Added the ability to change the PIT Hz through `grub.cfg`.
- Updated ANSI Clear Screen handling in FBCON/VGA.

#### Graphics & Performance
- Introduced Zero-Copy MVC3 with Copy fallback/Legacy support.

#### Build System & Infrastructure
- Upgraded the build system.
- Upgraded Autostart, including downgrade support.
- Removed obsolete LibC components.

#### Audio
- Introduced audio testing infrastructure. This implementation is experimental and will be reworked.

#### General
- Various bug fixes and internal improvements.

*Some smaller changes may not be listed here.*

---

### ModuOS 0.6.5 · *The Awakening of the Squirrel* `build 93`

<p align="left">
  <img src="https://img.shields.io/badge/Release-0.6.5-007ec6?style=flat-square" alt="Version 0.6.5">
  <img src="https://img.shields.io/badge/Build-93-brightgreen?style=flat-square" alt="Build 93">
  <img src="https://img.shields.io/badge/Milestone-Major-blueviolet?style=flat-square" alt="Milestone Major">
  <img src="https://img.shields.io/badge/Subsystems-Network%20%7C%20WM%20%7C%20Audio%20%7C%20DRIVE%20%7C%20UMCS-informational?style=flat-square" alt="Subsystems">
</p>

> [!NOTE]
> ModuOS 0.6.5 is a landmark release delivering a full networking stack, window management, audio architecture overhaul, multi-user identity management, hardware & CPU enhancements, and core SQRM driver infrastructure.

| Subsystem | Changes and Additions |
| :--- | :--- |
| **Networking & TCP/IP** | Added the `netd` background daemon featuring DHCP client auto-configuration, ARP cache management, ICMP echo/ping, UDP communication, and full stop-and-wait TCP connections over shared memory (SHM) mailbox IPC. Added client utilities (`ping_client`, `http_client`, `dns_client`, `arp_test`, `icmp_test`, `net_test`). Fixed e1000 buffer sizing and stuck TX ring descriptor recovery. |
| **Window Management** | Introduced the ModuOS Window Manager (`mdw`) with shared-memory composite rendering, titlebar controls, damage tracking, and demo client apps (`demo_welcome`, `demo_notes`, `mdw_test`). Added standalone graphical text editor `mdedit`. Added the new `gfxclock` graphical clock application. Enhanced NodGL with partial-rect presentation (`NodGL_PresentContextRect`). Fixed non-blocking keyboard input polling in `ntosiux_ttyman`. |
| **Users & Security** | Added new UID syscalls and kernel infrastructure (`getuid`, `setuid`). Added user management applications (`userctl` service and `userctl_client`) with SHA-256 password hashing. Updated shell prompt to display `$` for standard users instead of `#`. Migrated startup services to userland `automan` and removed legacy kernel autostart. |
| **Audio Architecture** | Replaced static tone-only AC97 driver with dynamic BDL interrupt-driven refills, introduced the `audiomanager` SQRM service (`$/dev/audio/aud0`), and added the `wavplay` userland PCM audio player. |
| **SQRM & Storage** | Introduced `SQRM_TYPE_DRIVE` module class allowing third-party storage controllers to register block devices directly into the virtual drive subsystem (`VDRIVE_BACKEND_SQRM`). Added reference RAM disk driver (`ramdrive_sqrm`). Added Multiboot2 bootstrap support for loading kernel modules bundled in `initmod.tpk` prior to disk detection. Added new SQRM panic APIs, optional dependency resolution for SQRM V2 modules, and updated driver tutorial. Added SQRM RTC driver (`rtc_sqrm.c`) and userland `time` utility. |
| **Hardware & CPU** | Enabled advanced CPU instruction sets (SSE, SSE2) at boot. Fixed x87 FPU state handling and resolved IRQ race conditions. Reimplemented clean APIC, IOAPIC, and LAPIC hardware interrupt controller architecture. Delegated USB device enumeration and addressing to `usbmaster_sqrm`, and laid groundwork for the modular `inputmanager` SQRM framework. |
| **Kernel IPC & VFS** | Added POSIX-compliant shared memory (`sys_shm_open`, `sys_shm_unlink`, `sys_mmap` `MAP_SHARED`) with userland demos (`shm_demo_reader`, `shm_demo_writer`). Improved `mmap` syscalls and libc bindings. Added `devfs_invoke()`, vDrive readdir deduplication, and cwd-aware virtual path resolution across mount points. |
| **Shaders & Tooling** | Defined the 64-bit Universal Micro Code Shader (UMCS) ISA with complete tooling suite: assembler (`wumcsc.py`), disassembler (`wumcsd.py`), validator (`wumcs-validate.py`), viewer (`umcs_viewer.py`), and SQRM GPU programmable shader dispatch hooks. Added experimental SINF (SineWave-based font) format. |
| **Boot & Infrastructure** | Added live `--debug` / `--debug=med` bootarg switch in GRUB2, silencing kernel debug spam when debug mode is off. Updated `run.bat` QEMU parameters (GTK display, AC97 audio) and added `setup.bat` bootstrap script. |

---

### ModuOS 0.6.4 · *LEGAL & FIXES* `build 27`

<p align="left">
  <img src="https://img.shields.io/badge/Release-0.6.4-007ec6?style=flat-square" alt="Version 0.6.4">
  <img src="https://img.shields.io/badge/Build-27-brightgreen?style=flat-square" alt="Build 27">
</p>

A major update introducing extensive improvements across kernel architecture, graphics, and userland:

* **Kernel & Scheduling Refresh:** Refreshed memory paging, kernel heap (`kheap.c`), and process scheduler (`scheduler.c`). Updated low-level assembly paths for interrupt service routines (`isr.asm`) and syscall entries (`syscall64_entry.asm`).
* **Graphics & Font Subsystem:** Refreshed MVC3, userland graphics (`libBlit`/`lib_gfx2d`), and FlareX. Replaced legacy font bitmaps with new `Terminus` and `Unicode` fonts. Added a suite of font compilers (BDF, TTF, PF2 to FNT format).
* **NodDS Display Server:** Introduced the NodDS display/window server (`nodds.c`), client API (`nodds_client.h`), and demo clients.
* **New Interactive Applications:** Added `paintgfx` (completely overhauled paint app), `imgview` (image viewer), `ilib_viewer` (interactive library viewer), `tvd_player` (video/TVD player), `maze2d` (game), and `screensaver`.
* **Userland & Build Cleanup:** Cleaned up obsolete networking components (legacy `netctl` files) and redundant utilities. Added a proper `lsblk` implementation and packaging updates for userland (`pakman` / TPK archive format).
* **Licensing & Governance:** Hardened the repository's legal status with a project-wide license update, a mandatory Contributor License Agreement (`LICENSES/CLA.md`), and a contributors registry (`LICENSES/CONTRIBUTORS.txt`).

---

### ModuOS 0.6.3 · *Giati mpro* `build 9`

<p align="left">
  <img src="https://img.shields.io/badge/Release-0.6.3-007ec6?style=flat-square" alt="Version 0.6.3">
  <img src="https://img.shields.io/badge/Build-9-brightgreen?style=flat-square" alt="Build 9">
</p>

This release was a stability and bugfix release, alongside an experimental new networking service.

---

### ModuOS 0.6.2 · *Graphics* `build 4`

<p align="left">
  <img src="https://img.shields.io/badge/Release-0.6.2-007ec6?style=flat-square" alt="Version 0.6.2">
  <img src="https://img.shields.io/badge/Build-4-brightgreen?style=flat-square" alt="Build 4">
</p>

Replaced the broken `VIDEOCTL` graphics path with the new MVC3 hardware-accelerated pipeline.

---

### ModuOS 0.6.1 · *Squirrel* `build 10`

<p align="left">
  <img src="https://img.shields.io/badge/Release-0.6.1-007ec6?style=flat-square" alt="Version 0.6.1">
  <img src="https://img.shields.io/badge/Build-10-brightgreen?style=flat-square" alt="Build 10">
</p>

Focused primarily on fixing and stabilizing UserFS (IPC).

---

### ModuOS 0.6.0 · *FlyingBird* `build 30`

<p align="left">
  <img src="https://img.shields.io/badge/Release-0.6.0-007ec6?style=flat-square" alt="Version 0.6.0">
  <img src="https://img.shields.io/badge/Build-30-brightgreen?style=flat-square" alt="Build 30">
</p>

A consolidation and stabilization release with major kernel and platform refinements:
- Reworked process management and scheduler behavior for reliable multitasking.
- Hardened syscall and userland transition paths with a new `syscall64` entry and user trampoline.
- Removed legacy USB controller stack and cleaned up USB class/driver headers for a more maintainable driver layer.
- Streamlined ATA/vDrive storage support and updated `devfs` integration.
- Pruned legacy network module backends and kept shared graphics module updates for QXL/VMSVGA.
- Updated bootscripts and ISO packaging metadata for the current AMD64 target.

---

## ModuOS 0.4.x – 0.5.x Era

### ModuOS 0.5.6 Experimental · *CreativeNod* `build 23`

The largest release of the 0.5.x cycle. Almost every subsystem received significant work:

| Area | What Changed |
| :--- | :--- |
| **Shell** | Zenith 5 and Zenith 5.1 — two successive shell generations |
| **SQRM** | New module types; service registration and discovery support |
| **Automanager** | System service manager (analogous to systemd) |
| **Storage** | AHCI/SATA fixes; interrupt-driven I/O replacing polling |
| **USB** | Properly functional USB stack |
| **UserFS** | IPC-style virtual filesystem for inter-process communication |
| **NodGL API** | High-level userland graphics/event API |
| **FlareX** | X11-inspired display server and window compositor |
| **Networking** | Initial network stack and driver support |
| **Userland** | Large collection of new applications and utilities |

---

### ModuOS 0.5.5 Experimental · *BlueGlass* `build 16`
A major architectural leap introducing the **SQRM** loadable module runtime and **Ring 3 userland** separation.

---

### ModuOS 0.5.0 Experimental · *Almond* `build 13`
Experimental **UEFI** boot path and initial groundwork for the USB stack.

---

### ModuOS 0.4.0 · *Nod* `build 9`
Hardware support milestone introducing AHCI/SATA storage, PCI bus enumeration, and DevFS device-tree filesystem.

---

## ModuOS 0.3.x Era

### ModuOS 0.3.9 · *Publik* `build 7`
The **first publicly released version** of ModuOS. Shipped with **Zenith 4.1** and early multitasking process experiments.

---

### ModuOS 0.3.8 · *I/O* `build 5`
Shipped with **Zenith 3** shell. Broader I/O subsystem work and stability fixes.

---

### ModuOS 0.3.7 · *Cables*
Implemented polling-based **ATA** disk access — the first persistent storage support.

---

### ModuOS 0.3.6 · *Solinas*
Shipped with **Zenith 2** shell. Expanded command set and improved shell usability.

---

### ModuOS 0.3.5 · *ReWrite*
A pivotal release: the OS was renamed to **ModuOS** and the core kernel was rewritten from scratch. Shipped with **Zenith 1**.

---

## Pre-ModuOS Era

### DinOS 0.3 · *Change*
Introduced VGA with colour output, replacing the earlier monochrome text renderer.

---

### DinOS 0.2 · *Sleeping*
Added PS/2 keyboard support — the first interactive input.

---

### DinOS 0.1 · *Glass*
The first version worth calling an OS. Established the initial kernel structure and basic I/O primitives.

---

### CoolOS *(Prototype)*
The very first proof-of-concept. A bare-metal "Hello World" that established the toolchain and boot flow.