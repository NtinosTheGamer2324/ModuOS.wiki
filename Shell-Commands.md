# Shell Commands

## Paths and namespaces

ModuOS uses the following path namespaces:

- `/...` - real filesystem paths on the **currently selected mount** (boot drive by default)
- `$/mnt/vDriveN/...` - explicit mount views (for example `$/mnt/vDrive0/`)
- `$/dev/...` - DevFS device nodes (for example `$/dev/input/kbd0`)

Examples:

```
/]> ls /
/]> ls $/mnt/vDrive0/
/]> ls $/dev
```

The default shell is **Zenith 5.1**. It provides a small set of built-ins and executes external
programs from `/Apps/<name>.sqr`.

## Shell Built-ins

### help
Show the built-in command list.

**Syntax**: `help`

### cd
Change the current directory.

**Syntax**: `cd <directory>`

**Examples**:
```
/]> cd /ModuOS
/]> cd /ModuOS/System64
/]> cd $/dev
```

### pwd
Print the current working directory.

**Syntax**: `pwd`

### cls / clear
Clear the screen.

**Syntax**: `cls` or `clear`

### bg
Run a program in the background.

**Syntax**: `bg <program> [args]`

**Example**:
```
/]> bg raygfx
[123] Background process started
```

### exit
End the shell session.

**Syntax**: `exit`

## External Programs

Any executable in `/Apps` can be launched by name. Arguments are passed to the program.

```
/]> ls /
/]> cat /ModuOS/System64/system.cfg
/]> zsfetch
/]> proc
/]> kill <pid>
/]> raygfx
```

### Common coreutils
| Command | Description |
| :--- | :--- |
| `ls [path]` | List directory contents |
| `cat <file>` | Display a file |
| `cp <src> <dst>` | Copy |
| `mv <src> <dst>` | Move or rename |
| `rm <path>` | Remove |
| `mkdir <dir>` | Create a directory |
| `rmdir <dir>` | Remove a directory |
| `touch <file>` | Create or update a file |
| `tree [path]` | Recursive listing |
| `uname` | System information |
| `whoami`, `id` | Current identity |
| `printenv` | Environment variables |
| `time` | Current time |

### Mounts and storage
| Command | Description |
| :--- | :--- |
| `mount <vdrive> <lba> <type>` | Mount a filesystem |
| `umount <slot>` | Unmount a slot |
| `mounts` | List mounted filesystems |
| `lsblk` | List block devices |
| `mkfs`, `mkfs.fat32`, `mkfs.ext2` | Create a filesystem |
| `mdparted` | Partition editor |

### Processes and system
| Command | Description |
| :--- | :--- |
| `proc` | List running processes |
| `kill <pid> [signal]` | Send a signal |
| `zsfetch` | System information |
| `memtest` | Memory test |
| `sysmon` | System monitor |
| `power` | Shutdown/reboot |

### Networking
| Command | Description |
| :--- | :--- |
| `ping_client <host>` | ICMP echo test |
| `dns_client <name>` | DNS lookup |
| `http_client <url>` | HTTP test |
| `mcurl <url>` | HTTP/HTTPS client |
| `sshc <host>` | SSH client |
| `sshd` | SSH daemon |

### GUI and games
Launch `mdw` for the desktop, or start a game directly:

```
/]> mdw
/]> raygfx
/]> snakegfx
/]> minesgfx
```

## Next Steps

- [Applications](Applications.md) - Detailed application list
- [Games](Games.md) - Game list
