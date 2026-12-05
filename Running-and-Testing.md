# Running and Testing

Guide to running and testing ModuOS.

## Quick Run

```bash
run.bat
```

This launches ModuOS in QEMU with default settings.

## QEMU Options

### Basic Command

```bash
qemu-system-x86_64 -cdrom dist/AMD64/kernel.iso
```

### Recommended Settings

```bash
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

**Options Explained**:
- `-machine pc` / `-cpu max`: Generic PC machine with all emulated CPU features
- `-m 4096M`: 4GB RAM (matches `run.bat`)
- `-smp 2`: 2 CPU cores for SMP testing
- `-serial file:...`: Redirect COM1-COM3 to log files
- `-audiodev` / `-device ac97`: AC'97 audio
- `-netdev` / `-device e1000`: User-mode networking
- `-device ahci`: AHCI storage with three drives
- `-boot d`: Boot from CD-ROM

## Testing Features

### Memory Management
```
# memtest
```

### File System
```
# ls /
# cat /ModuOS/System64/mdsys.sqr
# ls $/mnt/vDrive0/
# ls $/dev
```

### Process Management
```
# proc
# kill <pid>
```

### System Information
```
# zsfetch
```

## Log Files

### COM1 (com1.log)
Kernel debug output:
- Boot sequence
- Driver initialization
- Memory allocation
- File system operations

### COM2 (com2.log)
Additional system logs:
- Process scheduling
- Interrupt handling
- Error messages

### COM3 (com3.log)
Additional serial output from services and userland diagnostics.

## Common Test Scenarios

### Test 1: Boot Sequence
1. Launch QEMU
2. Verify GRUB appears
3. Select ModuOS
4. Wait for the `getty` login prompt
5. Log in and confirm the Zenith 5.1 prompt

**Expected**: Login prompt appears, then a prompt such as `user@host [/]>`.

### Test 2: File Operations
```
# ls /
# cat /ModuOS/System64/system.cfg
# ls $/mnt/vDrive0/
```

**Expected**: Files listed, content displayed

### Test 3: Applications
```
# zsfetch
# memtest
# proc
```

**Expected**: Programs run without errors

### Test 4: Graphical Environment
```
# mdw
```

**Expected**: MDW starts and presents a desktop/window session. A game such as `raygfx` can be
started from the shell or from the desktop.

## Debugging

### GDB Setup

```bash
# Terminal 1: Start QEMU with debugging
qemu-system-x86_64 -cdrom dist/AMD64/kernel.iso -s -S

# Terminal 2: Connect GDB
gdb dist/AMD64/mdsys.sqr
(gdb) target remote localhost:1234
(gdb) break kernel_main
(gdb) continue
```

### QEMU Monitor

Press `Ctrl+Alt+2` to access QEMU monitor.

**Useful Commands**:
- `info registers`: Show CPU registers
- `info mem`: Show memory mappings
- `x/10i $rip`: Disassemble at current instruction

## Performance Testing

### Boot Time
Measure time from GRUB to shell prompt.

**Expected**: ~1-2 seconds in QEMU

### Memory Usage
```
# zsfetch
```

Check reported memory usage.

## Next Steps

- [Debugging Guide](Debugging-Guide.md) - Advanced debugging
- [Quick Start Guide](Quick-Start-Guide.md) - Initial setup
