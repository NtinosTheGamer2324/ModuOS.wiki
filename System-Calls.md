# System Calls

## Paths and namespaces

Many syscalls accept filesystem paths.

- `/...` - real filesystem paths on the **currently selected mount** (boot drive by default)
- `$/mnt/vDriveN/...` - explicit mount views
- `$/dev/...` - DevFS device nodes

Examples:

```
open("/ModuOS/System64/system.cfg", O_RDONLY, 0)
open("$/dev/input/kbd0", O_RDONLY, 0)
```

System calls provide the interface between user-space programs and the kernel.

## Overview

```
User Program → SYSCALL → syscall64_entry →
syscall_handler() → kernel implementation →
return value in RAX → SYSRET → Resume User Program
```

The current userland uses the x86-64 `SYSCALL`/`SYSRET` fast path. The legacy `INT 0x80` entry
still exists for compatibility but is not what the libc wrappers emit.

## Calling Convention

The register layout follows the x86-64 SysV convention, with the syscall number in `RAX`:

```
RAX: Syscall number
RDI: Argument 1
RSI: Argument 2
RDX: Argument 3
R10: Argument 4
R8:  Argument 5
R9:  Argument 6

Return: RAX (0 or positive on success, negative -errno on failure)
```

`RCX` and `R11` are clobbered by the `SYSCALL` instruction (user RIP and RFLAGS), so argument 4
is passed in `R10`.

### User-Side Wrapper

`userland/libc/moduos.h` provides `syscall()`, `syscall4()`, `syscall5()`, and `syscall6()`:

```c
static inline long syscall6(long num, long a1, long a2, long a3,
                            long a4, long a5, long a6) {
    register long r10 __asm__("r10") = a4;
    register long r8  __asm__("r8")  = a5;
    register long r9  __asm__("r9")  = a6;
    long ret;
    __asm__ volatile ("syscall"
        : "=a"(ret)
        : "a"(num), "D"(a1), "S"(a2), "d"(a3), "r"(r10), "r"(r8), "r"(r9)
        : "rcx", "r11", "memory");
    return ret;
}
```

## Syscall Numbers

**File**: `include/moduos/kernel/syscall/syscall_numbers.h`

The header is the authoritative list. The current assignments are:

| Number | Name | Purpose |
| ---: | :--- | :--- |
| 0 | `SYS_EXIT` | Exit process |
| 1 | `SYS_FORK` | Fork process |
| 2 | `SYS_READ` | Read from descriptor |
| 3 | `SYS_WRITE` | Legacy string write |
| 4 | `SYS_OPEN` | Open file |
| 5 | `SYS_CLOSE` | Close descriptor |
| 6 | `SYS_WAIT` | Wait for child |
| 7 | `SYS_EXEC` | Execute command string |
| 8 | `SYS_GETPID` | Get process ID |
| 9 | `SYS_GETPPID` | Get parent process ID |
| 10 | `SYS_SLEEP` | Sleep (seconds) |
| 11 | `SYS_YIELD` | Yield CPU |
| 14 | `SYS_SBRK` | Grow/shrink heap |
| 15 | `SYS_KILL` | Send signal |
| 16 | `SYS_TIME` | Get time in milliseconds |
| 17 | `SYS_CHDIR` | Change directory |
| 18 | `SYS_GETCWD` | Get current directory |
| 19 | `SYS_STAT` | Stat path |
| 20 | `SYS_MKDIR` | Create directory |
| 21 | `SYS_RMDIR` | Remove directory |
| 22 | `SYS_UNLINK` | Remove file |
| 23 | `SYS_LSEEK` | Seek descriptor |
| 24 | `SYS_WRITEFILE` | Write to descriptor |
| 25 | `SYS_RT_SIGRETURN` | Return from signal handler |
| 32 | `SYS_GETUID_OF_OTHER_PROCESS` | Read another process UID |
| 33 | `SYS_GETUID` | Get UID |
| 34 | `SYS_SETUID` | Set UID |
| 35 | `SYS_SETUID_OF_OTHER_PROCESS` | Set another process UID |
| 36 | `SYS_VFS_MKFS` | Create filesystem |
| 39 | `SYS_MMAP` | Map memory |
| 40 | `SYS_MUNMAP` | Unmap memory |
| 42 | `SYS_WAITX` | `waitpid`-style wait |
| 43 | `SYS_EXECVE` | Execute ELF with argv/envp |
| 44-48 | `SYS_PUTENV` ... `SYS_UNSETENV` | Environment |
| 49 | `SYS_PROCLIST` | List processes |
| 50 | `SYS_PIDINFO` | Query process info |
| 51 | `SYS_DEV_MMAP` | Map device memory |
| 55 | `SYS_FS_TRACE` | Toggle FS tracing |
| 56-58 | `SYS_OPENDIR`, `SYS_READDIR`, `SYS_CLOSEDIR` | Directory iteration |
| 59 | `SYS_RENAME` | Rename path |
| 64 | `SYS_USERFS_REGISTER` | Register UserFS node |
| 65-67 | `SYS_MOUNT`, `SYS_UNMOUNT`, `SYS_MOUNTS` | Mount management |
| 68-70 | `SYS_DUP`, `SYS_DUP2`, `SYS_PIPE` | Descriptor operations |
| 71 | `SYS_INVOKE` | Device `invoke` operation |
| 72-75 | `SYS_GETGID`, `SYS_SETGID`, `SYS_GETEUID`, `SYS_GETEGID` | Group identity |
| 76-77 | `SYS_SHM_OPEN`, `SYS_SHM_UNLINK` | POSIX shared memory |
| 87-89 | `SYS_SIGNAL`, `SYS_RAISE`, `SYS_SIGACTION` | Signals |
| 90 | `SYS_FD_INJECT` | Inject descriptor into another process |
| 91-94 | `SYS_SETSID`, `SYS_SETPGID`, `SYS_GETPGID`, `SYS_GETSID` | Sessions and groups |
| 95 | `SYS_FCNTL` | Descriptor control |
| 96-99 | `SYS_VDRIVE_WRITE`, `SYS_VDRIVE_READ`, `SYS_VDRIVE_WRITE_SECTOR`, `SYS_VDRIVE_READ_SECTOR` | Direct vDrive I/O |
| 100 | `SYS_DLINFO` | Dynamic-linker hand-off |
| 110-117 | `SYS_GETTID` ... `SYS_GETCPU` | Threads, futexes, TLS, CPU query |

Deprecated entries are documented in the header (`SYS_INPUT`, `SYS_SSTATS`, `SYS_SSTATS2`,
`SYS_VFS_GETPART`, `SYS_VFS_MBRINIT`). New code should use DevFS nodes such as
`$/dev/md64api/sysinfo` and the vDrive userland API instead.

## Syscall Implementation

### Dispatcher

**File**: `src/kernel/syscall/syscall.c`

```c
uint64_t syscall_handler(uint64_t syscall_num,
                         uint64_t arg1, uint64_t arg2,
                         uint64_t arg3, uint64_t arg4,
                         uint64_t arg5, uint64_t arg6) {
    switch (syscall_num) {
        case SYS_EXIT:   return sys_exit((int)arg1);
        case SYS_READ:   return sys_read((int)arg1, (void *)arg2, (size_t)arg3);
        case SYS_OPEN:   return sys_open((const char *)arg1, (int)arg2, (int)arg3);
        case SYS_CLOSE:  return sys_close((int)arg1);
        case SYS_GETPID: return sys_getpid();
        /* ... */
        default:         return (uint64_t)-ENOSYS;
    }
}
```

### Error Handling

Kernel implementations return negative `-errno` values. The libc wrappers translate these into
`-1` and set `errno` where appropriate.

Common values:

```c
#define EPERM    1
#define ENOENT   2
#define EBADF    9
#define ENOMEM  12
#define EINVAL  22
#define ENOSYS  38
```

## Next Steps

- [Process Management](Process-Management.md) - Process syscalls
- [File Systems](File-Systems.md) - File I/O implementation
- [Syscall Reference](Syscall-Reference.md) - API reference
