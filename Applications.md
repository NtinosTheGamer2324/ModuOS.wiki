# Applications

ModuOS ships a userland built around Zenith 5.1, a set of POSIX-style coreutils, system services,
the MDW desktop, and a collection of graphical demos and games.

Most programs live in `/Apps` and are launched by name from the shell. The shell resolves
`<name>` to `/Apps/<name>.sqr`.

## Shell and Coreutils

### Zenith 5.1
The default interactive shell.

**Built-ins**: `help`, `cd`, `pwd`, `exit`, `cls`/`clear`, `bg <command>`

**Usage**: Started automatically by `getty`/`login`

### Coreutils
| Program | Description |
| :--- | :--- |
| `ls` | List directory contents |
| `cat` | Display file contents |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `mkdir` / `rmdir` | Create and remove directories |
| `touch` | Create empty files / update timestamps |
| `pwd` | Print the current directory |
| `tree` | Recursive directory listing |
| `uname` | System information |
| `whoami`, `id` | User and group identity |
| `printenv` | Environment variables |
| `expr` | Expression evaluation |
| `invoke` | Invoke a DevFS device operation |
| `kill` | Send a signal |
| `time` | Query or display time |

## System and Account Management

| Program | Description |
| :--- | :--- |
| `getty` | Open a login session on a virtual console |
| `login` | Authenticate and start the user shell |
| `chvt` | Switch virtual consoles |
| `userctl` / `userctl_client` | Account service and client |
| `passwd` | Change a password |
| `adduser` / `rmuser` | Create and remove accounts |
| `automan` | PID 1 service manager and autostart runner |
| `power` | Shutdown and reboot helper |
| `setup` | First-boot setup |
| `oobe` | Out-of-box experience |

## Storage and Packaging

| Program | Description |
| :--- | :--- |
| `lsblk` | List block devices |
| `mount`, `umount`, `mounts` | Mount management |
| `mkfs`, `mkfs.fat32`, `mkfs.ext2` | Filesystem creation |
| `mdparted`, `mdparted_gui` | Partition editor (console and GUI) |
| `pakman` | Package manager for `.pak` files |
| `grub-install` | Install GRUB to a disk image |

## Networking and Remote Access

| Program | Description |
| :--- | :--- |
| `netd` | DHCP, ARP, ICMP, UDP, and TCP daemon |
| `ping_client`, `http_client`, `dns_client` | Network test clients |
| `arp_test`, `icmp_test`, `net_test`, `tcptest` | Protocol tests |
| `mcurl` | HTTP/HTTPS client |
| `sshc` | SSH client with password authentication |
| `sshd` | SSH daemon using kernel PTYs |
| `ursd` | Loopback-only URS development shell daemon |

## MDW Desktop and GUI

| Program | Description |
| :--- | :--- |
| `mdw` | MDW window manager |
| `mdwlogon` | Graphical login |
| `mdtaskbar` | Taskbar |
| `mddesktop` | Desktop shell |
| `mdbindkeys` | Global key bindings |
| `shellmgr` | Starts the desktop components |
| `mdedit` | Text editor |
| `mdfm` | File manager |
| `mdterm` | Terminal emulator |
| `gfxclock` | Graphical clock |
| `mdparted_gui` | Graphical partition editor |
| `paintgfx` | Drawing application |
| `screensaver` | Screensaver |
| `win_demo`, `tui_demo` | Window and TUI demos |

## Media and Viewers

| Program | Description |
| :--- | :--- |
| `imgview` | Image viewer |
| `ilib_viewer` | Interactive `.ilib` asset library viewer |
| `tvd_player` | Video/media player |
| `wavplay` | PCM audio player |
| `bmpview` | BMP image viewer |
| `NodGL_demo`, `NodGL_triangle`, `NodGL_benchmark`, `NodGL_stress_test` | NodGL demos |
| `shader_demo`, `mvc3_blit_test` | MVC3 and shader demos |

## System Information and Diagnostics

| Program | Description |
| :--- | :--- |
| `zsfetch` | System information display |
| `mdinfo` | Kernel and system information |
| `sysmon` | System monitor |
| `proc` | Process list |
| `memtest`, `membench` | Memory tests |
| `mdbg` | Debug helper |
| `comview` | COM/serial log viewer |
| `cp437test`, `utf` | Character set tests |
| `audiotest` | Audio test |
| `fputest`, `faultsigtest`, `threadtest` | Kernel feature tests |

## Games and Demos

See [Games](Games.md) for the current list.

## Developing Applications

> See also: [SQR / SQRM / SQRL Formats](SQRELF-Formats.md)

### ELF Format
User programs are ELF64 images packaged with the `.sqr` extension. The loader also supports
`PT_INTERP` dynamic linking through `LD-MODUOS.SQRL`.

### Compilation
Use the userland build script so the correct flags, libc, and linker script are applied:

```bash
cd userland
./build.sh
```

Outputs are placed in `targets/AMD64/iso/Apps/` and shared libraries in
`targets/AMD64/iso/ModuOS/shared/lib/`.

### Entry Point
Userland programs link against `crt0` and define:

```c
int md_main(long argc, char **argv) {
    /* program entry */
    return 0;
}
```

## Next Steps

- [Games](Games.md) - Built-in games
- [Shell Commands](Shell-Commands.md) - Shell usage
- [System Calls](System-Calls.md) - Programming interface
