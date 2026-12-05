# Quick Start Guide

## Paths and namespaces

Inside ModuOS, paths look like:

- `/` – root of the currently selected mount (boot filesystem by default)
- `$/mnt/vDrive0/` … `$/mnt/vDriveN/` – explicit per-drive mount views
- `$/dev/` – DevFS devices

Examples:

```
# dir /
# dir $/mnt/vDrive0/
# dir $/dev
```

Get ModuOS up and running in just a few minutes!

## Prerequisites

Before you begin, ensure you have:

- **Windows** (Linux/macOS may work with modifications)
- **Docker Desktop** - [Download here](https://www.docker.com/products/docker-desktop)
- **QEMU** - [Download here](https://www.qemu.org/download/)
- **Git** - For cloning the repository

## Step 1: Clone the Repository

```bash
git clone https://github.com/NtinosTheGamer2324/ModuOS.git
cd ModuOS
```

## Step 2: Build Docker Environment

ModuOS uses a Docker container with the cross-compilation toolchain (x86_64-elf-gcc, NASM, GRUB tools).

```bash
docker build buildenv -t modu-os
```

This creates a Docker image named `modu-os` containing:
- **x86_64-elf-gcc**: Cross-compiler for x86-64
- **NASM**: Netwide Assembler for assembly code
- **GRUB**: Bootloader tools
- **xorriso**: ISO creation utility

⏱️ **Build time**: ~5-10 minutes (one-time setup)

## Step 3: Create the Disk Images

ModuOS needs a **1GB FAT32-formatted disk image** named `disk.img` in the project root.
The default `run.bat` also attaches `ext2.img` (128MB) and `mdfs_disk.img` (1GB) as test volumes.

### Option A: PowerShell (Windows)

```powershell
# Create blank images
fsutil file createnew disk.img 1073741824
fsutil file createnew ext2.img 134217728
fsutil file createnew mdfs_disk.img 1073741824

# Format disk.img as FAT32 using Disk Management:
# 1. Open Disk Management (diskmgmt.msc)
# 2. Action > Attach VHD > Select disk.img
# 3. Initialize as MBR
# 4. Create volume and format as FAT32
# 5. Detach VHD
```

### Option B: diskpart (Windows)

```cmd
diskpart
> create vdisk file="C:\path\to\ModuOS\disk.img" maximum=1024 type=fixed
> select vdisk file="C:\path\to\ModuOS\disk.img"
> attach vdisk
> create partition primary
> format fs=fat32 quick
> assign letter=X
> detach vdisk
> exit
```

The ext2 and MDFS images can stay unformatted; the OS can initialize them with `mkfs.ext2` and
`mkfs` once booted.

### Option C: Third-Party Tools

- **Win32 Disk Imager**: Create and format disk images
- **Rufus**: Create FAT32 formatted files

> ⚠️ **Important**: The `run.bat` script does NOT create these images automatically. If you do not
> want the ext2/MDFS volumes, remove their `-drive` arguments from `run.bat`.

## Step 4: Build and Run

Simply execute the batch script:

```bash
run.bat
```

This script will:
1. ✅ Check if Docker Desktop is running (starts it if needed)
2. 🔨 Build the kernel and SQRM modules inside the Docker container
3. 📦 Create a bootable BIOS ISO with GRUB2
4. 🚀 Launch QEMU with AHCI storage, USB, networking, and AC'97 audio
5. 📄 Open the log viewer for COM1, COM2, and COM3 output

Use `run.bat --no-rebuild` to skip `make clean`, or `run.bat --run-only` to boot the existing ISO
without rebuilding.

## What You'll See

### Boot Sequence
1. GRUB bootloader menu
2. Kernel splash and initialization messages
3. Hardware detection (ACPI/APIC, PCI, drives, memory)
4. SQRM module loading and filesystem mounting
5. `automan` starts `userctl`, `netd`, and the `getty` consoles
6. A login prompt appears on the virtual console

### Initial Shell

After logging in, `getty` starts `login`, which starts Zenith 5.1:

```
New Technologies Software (c) 2026
Type 'help' for available builtin commands.
Run ls /Apps/ to see installed applications.

<user>@<host>
[/]> _
```

## Basic Commands

Try these commands to explore the system:

```bash
# System information
zsfetch

# List files
ls /
ls $/dev

# Read a file
cat /ModuOS/System64/mdsys.sqr

# Memory test
memtest

# Process list
proc

# Launch a graphical application (from a console with MDW running)
mdw

# Launch a game
raygfx
```

## Optional: Log Viewer Setup

To view real-time COM port logs during execution:

1. Download [Log Viewer v1](https://sourceforge.net/projects/log-viewer-v1/)
2. Place the executable at: `vendor/NTSoftware/Log Viewer.exe`
3. The `run.bat` script will automatically open it

Log files:
- **com1.log**: Kernel debug output
- **com2.log**: Additional system logs
- **com3.log**: Additional serial output

## Troubleshooting

### Docker not starting

```bash
# Manually start Docker Desktop
"C:\Program Files\Docker\Docker\Docker Desktop.exe"

# Wait 30 seconds, then run run.bat again
```

### QEMU not found

Make sure QEMU is installed and in your PATH:

```bash
qemu-system-x86_64 --version
```

### disk.img missing

```
Error: disk.img not found
```

Create the disk image as described in Step 3.

### Build errors

```bash
# Clean build artifacts
docker run --rm -it -v "%cd%":/root/env modu-os make clean

# Rebuild
run.bat
```

### QEMU black screen

- Press `Ctrl+Alt+2` to access QEMU monitor
- Check `com1.log` for kernel panic messages
- Ensure disk.img is properly formatted as FAT32

## Next Steps

- [Shell Commands](Shell-Commands.md) - Learn available commands
- [Applications](Applications.md) - Explore userland programs
- [Games](Games.md) - Play built-in games
- [Building ModuOS](Building-ModuOS.md) - Manual build process
- [Debugging Guide](Debugging-Guide.md) - Debug the kernel

## Manual Build (Advanced)

If you prefer not to use `run.bat`:

```bash
# Build kernel and SQRM modules
docker run --rm -it --privileged -v /dev:/dev -v "%cd%":/root/env modu-os ^
    /bin/bash -c "cd /root/env && make -j12 clean && make -j12 build-AMD64"

# Run in QEMU (matches run.bat)
qemu-system-x86_64 ^
    -machine pc ^
    -cpu max ^
    -m 4096M ^
    -smp 2 ^
    -display gtk ^
    -serial file:com1.log ^
    -serial file:com2.log ^
    -serial file:com3.log ^
    -audiodev dsound,id=snd0 ^
    -device ac97,audiodev=snd0 ^
    -device pci-ohci,id=ohci0 ^
    -device usb-kbd,bus=ohci0.0,port=1 ^
    -device usb-mouse,bus=ohci0.0,port=2 ^
    -device usb-ehci,id=ehci0 ^
    -drive file=fat:rw:.\usb_folder,format=raw,media=disk,if=none,id=usbstick0 ^
    -device usb-storage,drive=usbstick0,bus=ehci0.0,port=1 ^
    -netdev user,id=net0 ^
    -device e1000,netdev=net0,id=nic0 ^
    -drive file=dist\AMD64\kernel.iso,format=raw,media=cdrom,if=none,id=cdrom0 ^
    -drive file=.\disk.img,format=raw,media=disk,if=none,id=disk0 ^
    -drive file=.\ext2.img,format=raw,media=disk,if=none,id=disk1 ^
    -drive file=.\mdfs_disk.img,format=raw,media=disk,if=none,id=disk2 ^
    -device ahci,id=ahci0 ^
    -device ahci,id=ahci1 ^
    -device ide-cd,drive=cdrom0,bus=ahci1.0 ^
    -device ide-hd,drive=disk0,bus=ahci0.1 ^
    -device ide-hd,drive=disk1,bus=ahci0.2 ^
    -device ide-hd,drive=disk2,bus=ahci0.3 ^
    -boot d
```

## Getting Help

- **Issues**: [GitHub Issues](https://github.com/NtinosTheGamer2324/ModuOS/issues)
- **OSDev Community**: [wiki.osdev.org](https://wiki.osdev.org)
- **Documentation**: Continue reading the wiki!
