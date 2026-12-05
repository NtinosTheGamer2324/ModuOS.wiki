# System Call Reference

Complete reference for ModuOS system calls.

The authoritative definitions live in `include/moduos/kernel/syscall/syscall_numbers.h`.
The userland wrappers live in `userland/libc/moduos.h`.

## Calling Convention

ModuOS uses the x86-64 `SYSCALL`/`SYSRET` fast path. The legacy `INT 0x80` entry is
retained for compatibility, but the libc wrappers do not use it.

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

`RCX` and `R11` are clobbered by `SYSCALL` (user RIP and RFLAGS), so argument 4 is
passed in `R10`. This matches the standard x86-64 SysV syscall convention.

### User-Side Wrapper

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

`syscall()`, `syscall4()`, and `syscall5()` are convenience shims over `syscall6()`.

## Process Control

| # | Name | Signature | Notes |
| ---: | :--- | :--- | :--- |
| 0 | `SYS_EXIT` | `int exit(int status)` | Terminates the calling process. |
| 1 | `SYS_FORK` | `int fork(void)` | Clones the current process. |
| 6 | `SYS_WAIT` | `int wait(int *status)` | Waits for a child. |
| 7 | `SYS_EXEC` | `int exec(const char *cmdline)` | Executes a command string. |
| 8 | `SYS_GETPID` | `int getpid(void)` | Returns the process (thread-group) ID. |
| 9 | `SYS_GETPPID` | `int getppid(void)` | Returns the parent PID. |
| 10 | `SYS_SLEEP` | `int sleep(unsigned int seconds)` | Sleeps for whole seconds. |
| 11 | `SYS_YIELD` | `void yield(void)` | Requests a reschedule on return to user mode. |
| 15 | `SYS_KILL` | `int kill(int pid, int sig)` | Sends a signal to a process. |
| 42 | `SYS_WAITX` | `int waitx(int pid, int *status, int options)` | `waitpid`-style wait. |
| 43 | `SYS_EXECVE` | `int execve(const char *path, char *const argv[], char *const envp[])` | Executes an ELF image with an explicit argv/envp. |
| 49 | `SYS_PROCLIST` | `int procs(void *buf, size_t buflen)` | Fills a `md_proclist_entry_u` array. |
| 50 | `SYS_PIDINFO` | `int pidinfo(uint32_t pid, void *out, size_t out_size)` | Fills a `md64api_pid_info_u`. |
| 90 | `SYS_FD_INJECT` | `int fd_inject(int pid, int fd, void *fd_obj)` | Duplicates a descriptor into another process. |

## File I/O

| # | Name | Signature | Notes |
| ---: | :--- | :--- | :--- |
| 2 | `SYS_READ` | `ssize_t read(int fd, void *buf, size_t count)` | Reads from a descriptor. |
| 3 | `SYS_WRITE` | `int write(const char *str)` | Legacy NUL-terminated string write. |
| 4 | `SYS_OPEN` | `int open(const char *path, int flags, int mode)` | Opens a path. |
| 5 | `SYS_CLOSE` | `int close(int fd)` | Closes a descriptor. |
| 23 | `SYS_LSEEK` | `off_t lseek(int fd, off_t offset, int whence)` | Seeks a descriptor. |
| 24 | `SYS_WRITEFILE` | `ssize_t writefile(int fd, const char *buf, size_t count)` | Writes a buffer to a descriptor. |
| 59 | `SYS_RENAME` | `int rename(const char *old, const char *new)` | Renames or moves a path. |

> `SYS_WRITE` (3) is the legacy string call. Use `SYS_WRITEFILE` (24) for descriptor writes.

### Open Flags

From `include/moduos/fs/fd.h`:

```c
#define O_RDONLY   0x0000
#define O_WRONLY   0x0001
#define O_RDWR     0x0002
#define O_CREAT    0x0040
#define O_TRUNC    0x0200
#define O_APPEND   0x0400
#define O_NONBLOCK 0x0800
```

### Seek Origins

```c
#define SEEK_SET 0
#define SEEK_CUR 1
#define SEEK_END 2
```

## Directory Operations

| # | Name | Signature | Notes |
| ---: | :--- | :--- | :--- |
| 17 | `SYS_CHDIR` | `int chdir(const char *path)` | Changes the current directory. |
| 18 | `SYS_GETCWD` | `char *getcwd(char *buf, size_t size)` | Copies the current directory into `buf`. |
| 19 | `SYS_STAT` | `int stat(const char *path, fs_file_info_t *out, size_t out_size)` | Fills a `fs_file_info_t`. |
| 20 | `SYS_MKDIR` | `int mkdir(const char *path)` | Creates a directory. |
| 21 | `SYS_RMDIR` | `int rmdir(const char *path)` | Removes a directory. |
| 22 | `SYS_UNLINK` | `int unlink(const char *path)` | Removes a file. |
| 56 | `SYS_OPENDIR` | `int opendir(const char *path)` | Returns a directory descriptor. |
| 57 | `SYS_READDIR` | `int readdir(int fd, char *name, size_t bufsz, int *is_dir, uint32_t *size)` | Reads one directory entry. |
| 58 | `SYS_CLOSEDIR` | `int closedir(int fd)` | Closes a directory descriptor. |

## Memory Management

| # | Name | Signature | Notes |
| ---: | :--- | :--- | :--- |
| 14 | `SYS_SBRK` | `void *sbrk(intptr_t inc)` | Low-level heap expansion. |
| 39 | `SYS_MMAP` | `void *mmap(void *addr, size_t len, int prot, int flags, int fd)` | Maps anonymous, file, or shared memory. No offset argument. |
| 40 | `SYS_MUNMAP` | `int munmap(void *addr, size_t len)` | Unmaps a region. |
| 51 | `SYS_DEV_MMAP` | `void *dev_mmap(int fd, void *hint, size_t len, int prot, int flags, uint64_t offset)` | Maps device memory. |
| 76 | `SYS_SHM_OPEN` | `int shm_open(const char *name, int oflags, uint32_t mode, uint64_t size)` | Returns a one-shot SHM handle. |
| 77 | `SYS_SHM_UNLINK` | `int shm_unlink(const char *name)` | Removes a shared-memory object. |

`SYS_SBRK` is the low-level primitive; `malloc`/`free` live in userland libc.
`MAP_SHARED` takes a `shm_open()` handle as its `fd`, not a real descriptor.

## Identity, Sessions, and Groups

| # | Name | Signature | Notes |
| ---: | :--- | :--- | :--- |
| 32 | `SYS_GETUID_OF_OTHER_PROCESS` | `int getuid_of_other_process(uint32_t target)` | Reads another process UID. |
| 33 | `SYS_GETUID` | `int getuid(void)` | Returns the real UID. |
| 34 | `SYS_SETUID` | `int setuid(int uid)` | Sets the UID. |
| 35 | `SYS_SETUID_OF_OTHER_PROCESS` | `int setuid_of_other_process(int uid, uint32_t target)` | Sets another process UID. |
| 72 | `SYS_GETGID` | `int getgid(void)` | Returns the GID. |
| 73 | `SYS_SETGID` | `int setgid(int gid)` | Sets the GID. |
| 74 | `SYS_GETEUID` | `int geteuid(void)` | Returns the effective UID. |
| 75 | `SYS_GETEGID` | `int getegid(void)` | Returns the effective GID. |
| 91 | `SYS_SETSID` | `int setsid(void)` | Creates a session. |
| 92 | `SYS_SETPGID` | `int setpgid(int pid, int pgid)` | Sets a process group. |
| 93 | `SYS_GETPGID` | `int getpgid(int pid)` | Returns a process group ID. |
| 94 | `SYS_GETSID` | `int getsid(int pid)` | Returns a session ID. |

## Signals

| # | Name | Signature | Notes |
| ---: | :--- | :--- | :--- |
| 25 | `SYS_RT_SIGRETURN` | `void rt_sigreturn(void)` | Returns from a signal handler. |
| 87 | `SYS_SIGNAL` | `void *signal(int signum, void *handler)` | Installs a handler; returns the old one. |
| 88 | `SYS_RAISE` | `int raise(int signum)` | Raises a signal in the calling process. |
| 89 | `SYS_SIGACTION` | `int sigaction(int signum, const void *act, void *oldact)` | Full `sigaction` form. |

Signal numbers and handler sentinels (`SIG_DFL`, `SIG_IGN`, `SIG_ERR`) are defined in
`syscall_numbers.h`.

## Environment

| # | Name | Signature | Notes |
| ---: | :--- | :--- | :--- |
| 44 | `SYS_PUTENV` | `int putenv(const char *entry)` | `"KEY=VALUE"`. |
| 45 | `SYS_GETENV` | `int getenv(const char *key, char *buf, size_t buflen)` | Returns length or `-errno`. |
| 46 | `SYS_ENVLIST` | `int envlist(char *buf, size_t buflen)` | Dumps `"KEY=VALUE\n"` entries. |
| 47 | `SYS_ENVLIST2` | `int envlist2(size_t *offset, char *buf, size_t buflen)` | Streaming variant; offset starts at 0. |
| 48 | `SYS_UNSETENV` | `int unsetenv(const char *key)` | Removes a variable. |

## Descriptors and Devices

| # | Name | Signature | Notes |
| ---: | :--- | :--- | :--- |
| 68 | `SYS_DUP` | `int dup(int oldfd)` | Duplicates a descriptor. |
| 69 | `SYS_DUP2` | `int dup2(int oldfd, int newfd)` | Duplicates onto a specific descriptor. |
| 70 | `SYS_PIPE` | `int pipe(int fds[2])` | Creates a pipe. |
| 71 | `SYS_INVOKE` | `ssize_t invoke(int fd, const void *in, size_t in_sz, void *out, size_t out_sz)` | Device control operation. |
| 95 | `SYS_FCNTL` | `int fcntl(int fd, int cmd, void *arg)` | Descriptor control. |

## Filesystems and Mounts

| # | Name | Signature | Notes |
| ---: | :--- | :--- | :--- |
| 36 | `SYS_VFS_MKFS` | `int vfs_mkfs(const vfs_mkfs_req_t *req)` | Formats a filesystem. |
| 55 | `SYS_FS_TRACE` | `int fs_trace_set(int enabled)` | Toggles FS tracing; returns previous state. |
| 64 | `SYS_USERFS_REGISTER` | `int userfs_register(const userfs_user_node_t *node)` | Registers a UserFS node. |
| 65 | `SYS_MOUNT` | `int mount(int vdrive_id, uint32_t partition_lba, int fs_type)` | Mounts a partition; returns slot or `-errno`. |
| 66 | `SYS_UNMOUNT` | `int unmount(int slot)` | Unmounts a slot. |
| 67 | `SYS_MOUNTS` | `int list_mounts(fs_mount_info_t *buf, size_t max_entries)` | Lists mounts. |
| 100 | `SYS_DLINFO` | `int dlinfo(dlinfo_t *out)` | Dynamic-linker hand-off for `PT_INTERP` images. |

### Direct vDrive I/O

These bypass the filesystem layer and require `mdman` (UID 0).

| # | Name | Signature |
| ---: | :--- | :--- |
| 96 | `SYS_VDRIVE_WRITE` | `int vdrive_write(uint8_t id, uint64_t lba, uint32_t count, const void *buf)` |
| 97 | `SYS_VDRIVE_READ` | `int vdrive_read(uint8_t id, uint64_t lba, uint32_t count, void *buf)` |
| 98 | `SYS_VDRIVE_WRITE_SECTOR` | `int vdrive_write_sector(uint8_t id, uint64_t lba, const void *buf)` |
| 99 | `SYS_VDRIVE_READ_SECTOR` | `int vdrive_read_sector(uint8_t id, uint64_t lba, void *buf)` |

## Threads, Futexes, and CPU Query

A thread is a schedulable entity that shares its creator's address space, heap, mmap
area, and file descriptors. `getpid()` returns the thread-group ID; `gettid()` returns
the thread's own ID.

| # | Name | Signature | Notes |
| ---: | :--- | :--- | :--- |
| 110 | `SYS_GETTID` | `int gettid(void)` | Returns the kernel thread ID. |
| 111 | `SYS_THREAD_CREATE` | `int thread_create(void *entry, void *user_sp, void *arg, void *tls_base)` | New thread starts at `entry(arg)`. |
| 112 | `SYS_THREAD_EXIT` | `void thread_exit(int retval)` | Never returns. |
| 113 | `SYS_THREAD_JOIN` | `int thread_join(int tid, int *retval_out)` | Blocks until the thread exits. |
| 114 | `SYS_THREAD_DETACH` | `int thread_detach(int tid)` | Releases join state. |
| 115 | `SYS_FUTEX` | `int futex(void *uaddr, int op, uint32_t val, uint64_t timeout_ms)` | `FUTEX_WAIT` / `FUTEX_WAKE`. |
| 116 | `SYS_SET_TLS` | `int set_tls(void *base)` | Sets this thread's FS base. |
| 117 | `SYS_GETCPU` | `int getcpu(unsigned *cpu, unsigned *ncpus)` | Either pointer may be NULL. |

## Deprecated Entries

The header still defines these for source compatibility, but new code must not use them:

| # | Name | Replacement |
| ---: | :--- | :--- |
| 28 | `SYS_INPUT` | `input_line_to_buffer()` / `$/dev/input/kbd0` |
| 29 | `SYS_SSTATS` | `$/dev/md64api/sysinfo` |
| 37 | `SYS_VFS_GETPART` | vDrive userland I/O |
| 38 | `SYS_SSTATS2` | `$/dev/md64api/sysinfo` |
| 41 | `SYS_VFS_MBRINIT` | vDrive userland I/O |

## Error Codes

Kernel implementations return negative `-errno` values. The raw `syscall()` wrappers
return that value unchanged; POSIX wrappers may translate it to `-1` and set `errno`.

From `include/moduos/kernel/errno.h`:

```c
#define EPERM    1
#define ENOENT   2
#define ESRCH    3
#define EINTR    4
#define EIO      5
#define ENXIO    6
#define ENOEXEC  8
#define EBADF    9
#define ECHILD  10
#define EAGAIN  11
#define ENOMEM  12
#define EACCES  13
#define EFAULT  14
#define EBUSY   16
#define EEXIST  17
#define EXDEV   18
#define ENODEV  19
#define ENOTDIR 20
#define EISDIR  21
#define EINVAL  22
#define EMFILE  24
#define ENOTTY  25
#define EROFS   30
#define EPIPE   32
#define ENOSYS  38
```

## Example Usage

```c
#include "moduos.h"

long fd = syscall(SYS_OPEN, (long)"/file.txt", O_RDONLY, 0);
if (fd < 0) {
    /* fd is -errno */
    return;
}

char buffer[1024];
long bytes = syscall(SYS_READ, fd, (long)buffer, sizeof(buffer));
syscall(SYS_CLOSE, fd, 0, 0);

syscall(SYS_EXIT, 0, 0, 0);
```

## Next Steps

- [System Calls](System-Calls.md) - Dispatcher and implementation details
- [Process Management](Process-Management.md) - Process and thread model
- [Kernel API](Kernel-API.md) - Kernel functions
