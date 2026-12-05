# Process Management

ModuOS implements a modern preemptive multitasking system with support for both kernel-mode and user-mode processes, complete with process isolation, scheduler fairness, and POSIX-compatible process lifecycle management.

---

## Overview

The process management subsystem provides:

- **Preemptive multitasking** with HTDS (Hybrid-Tree Decay Scheduler) — a vruntime-keyed red-black tree scheduler with per-CPU runqueues and work-stealing
- **User and kernel mode** processes with memory isolation
- **POSIX-style process lifecycle** (fork, exec, waitpid, exit)
- **Lazy FPU context switching** for performance
- **Per-process file descriptors** and filesystem context
- **User identity management** (UID/GID with supplementary groups)
- **Priority scheduling** with nice values (-20 to +19)

---

## Process Structure

Each process is represented by a `process_t` structure containing:

### Core Fields

```c
typedef struct process {
    uint32_t pid;                    // Process ID (0 = idle, 1-255 = user processes)
    uint32_t ppid;                   // Parent process ID
    uint32_t pgid;                   // Process group ID
    uint32_t sid;                    // Session ID
    char name[64];                   // Process name
    
    process_state_t state;           // Current state
    int exit_code;                   // Exit status (when zombie)
    
    // User identity
    uint32_t uid;                    // User ID (0 = mdman/root)
    uint32_t gid;                    // Group ID
    uint16_t groups[32];             // Supplementary groups
    uint8_t group_count;             // Number of supplementary groups
    
    // Scheduling
    cpu_context_t context;           // Saved register state
    rbtree_node_t sched_node;        // Embedded HTDS runqueue node
    uint64_t vruntime;               // Virtual runtime
    int nice;                        // Nice value (-20 to +19)
    uint32_t weight;                 // Weight derived from nice
    uint8_t fpu_state[512] __attribute__((aligned(16)));  // FPU/SSE state
    
    // Memory management
    uint64_t page_table;             // CR3 value (page table physical address)
    void *kernel_stack;              // Kernel-mode stack (16KB)
    void *user_stack;                // User-mode stack base
    
    // User memory regions
    uint64_t user_stack_top;         // Stack top (grows down)
    uint64_t user_stack_low;         // Lowest mapped stack address
    uint64_t user_stack_limit;       // Maximum stack growth
    
    uint64_t user_heap_base;         // Heap start (for sbrk/brk)
    uint64_t user_heap_end;          // Current heap end
    uint64_t user_heap_limit;        // Maximum heap size
    
    uint64_t user_mmap_base;         // mmap region start
    uint64_t user_mmap_end;          // Current mmap end
    uint64_t user_mmap_limit;        // Maximum mmap size
    
    uint64_t user_image_base;        // ELF image start
    uint64_t user_image_end;         // ELF image end
    
    // User-mode entry (for exec)
    uint64_t user_rip;               // User entry point
    uint64_t user_rsp;               // User stack pointer
    int is_user;                     // 1 = user mode, 0 = kernel mode
    
    // File descriptors
    struct fd_file *fd_table[PROCESS_MAX_FDS];  // PROCESS_MAX_FDS == 1024

    // Scheduling accounting
    uint64_t exec_start;             // When current timeslice started
    uint64_t total_time;             // Total CPU time used
    int cpu;                         // Owning runqueue (SMP)
    volatile int need_resched;
    volatile int on_cpu;             // Currently executing on a CPU

    // Arguments and environment
    int argc;                        // Argument count
    char **argv;                     // Argument vector
    int envc;                        // Environment count
    char **envp;                     // Environment vector

    // Filesystem context
    char cwd[PROCESS_MAX_PATH];      // Current working directory
    int current_slot;                // Active mount slot

    // Sleep/wakeup
    void *wait_channel;              // Channel process is sleeping on
    uint32_t sleep_ticks;            // Ticks remaining (timer sleep)
} process_t;
```

### Process States

| State | Description |
|-------|-------------|
| `PROCESS_STATE_READY` | Ready to run, in scheduler queue |
| `PROCESS_STATE_RUNNING` | Currently executing on CPU |
| `PROCESS_STATE_BLOCKED` | Waiting for I/O or event |
| `PROCESS_STATE_SLEEPING` | Sleeping for time period |
| `PROCESS_STATE_ZOMBIE` | Exited, waiting for parent to reap |
| `PROCESS_STATE_TERMINATED` | Terminated (being cleaned up) |

---

## CPU Context Structure

The `cpu_state_t` structure saves callee-saved registers per SysV ABI:

```c
typedef struct {
    uint64_t r15;      // +0
    uint64_t r14;      // +8
    uint64_t r13;      // +16
    uint64_t r12;      // +24
    uint64_t rbx;      // +32
    uint64_t rbp;      // +40
    uint64_t rip;      // +48  - Instruction pointer
    uint64_t rsp;      // +56  - Stack pointer
    uint64_t rflags;   // +64  - Flags (includes interrupt enable flag)
} cpu_state_t;
```

This layout **must match** `context_switch_new.asm` exactly. The `rflags` field preserves the interrupt enable flag across context switches.

---

## Scheduler: HTDS (Hybrid-Tree Decay Scheduler) 

ModuOS uses a per-CPU red-black tree scheduler (HTDS) for fair CPU time distribution. Each CPU owns its own vruntime-keyed tree, and work-stealing moves the least-run task from the busiest runqueue to an idle one.

### Key Concepts

- **vruntime**: Virtual runtime tracking how much CPU time a process has used (adjusted by weight). The scheduler always picks the process with the **lowest** vruntime.
- **Weight**: Derived from nice value — lower nice = higher weight = more CPU time. The static table maps nice to weight (see table below).
- **Per-CPU runqueues**: Each CPU has its own embedded red-black tree (`sched_state.root[cpu]`); no global tree. This avoids cross-CPU locking on the hot path.
- **Work-stealing**: If a CPU has no runnable task, it steals the least-run task (minimum vruntime) from the busiest online queue under the global scheduler lock.
- **Stall detector**: Periodically checks each CPU; if one has queued work but has not run `schedule()` for ~6 seconds, it dumps the run queue state.
- **MIN_GRANULARITY_NS**: A minimum 750µs vruntime charge on voluntary yield so a process that yields quickly cannot be immediately re-preempted by a peer at equal vruntime.
- **Wakeup bonus** (`SCHED_WAKEUP_BONUS_NS`): A one-time vruntime discount applied when waking a sleeping process, so recently-woken work gets priority.
- **Idle processes**: PID 0 is the BSP idle; per-CPU AP idle contexts exist for application processors whose runqueues have drained.

### Nice Values and Weights

| Nice | Weight | Relative CPU % |
|------|--------|----------------|
| -20  | 88761  | ~87x normal    |
| -10  | 9548   | ~9x normal     |
| 0    | 1024   | Normal (100%)  |
| +10  | 110    | ~11% of normal |
| +19  | 15     | ~1.5% of normal|

### Scheduling Algorithm

1. **Tick update** (~1 kHz): `scheduler_tick()` calls `sched_update_curr(p, TICK_NS, cpu)` which adds `(delta_ns * NICE_0_WEIGHT) / weight` to the currently running process's vruntime, then calls `sched_update_min_vruntime(cpu)` to keep the per-CPU min-vruntime floor non-decreasing.
2. **Schedule** (`schedule()`): Acquires the global `sched_lock`, then:
   a. If the previous process is still running on this CPU, charge a minimum granularity's worth of vruntime and re-insert it into the runqueue as `READY`.
   b. Walk left from the root of this CPU's tree to find the process with the minimum vruntime (`sched_pick_runnable`).
   c. If no local runnable process exists, attempt work-stealing: find the CPU with the most runnable tasks and steal its minimum-vruntime task.
   d. Remove the selected task from its runqueue (`rbtree_remove`), assign it to the current CPU, apply the wakeup bonus if applicable, and update the per-CPU min_vruntime floor.
3. **Context switch**: Save old context, load new context, switch CR3 and TSS RSP0.
4. **Voluntary yield** (`yield()`): Marks `need_resched = 1`; on the next IRQ/tick, the scheduler will re-evaluate.

```c
// Tick update (scheduler_tick, ~1 kHz):
p->vruntime += (delta_ns * NICE_0_WEIGHT) / sched_process_weight(p);

// Voluntary yield adds MIN_GRANULARITY_NS worth of vruntime:
prev->vruntime += (MIN_GRANULARITY_NS * NICE_0_WEIGHT) / sched_process_weight(prev);
```

---

## Process Creation

### Kernel-Mode Processes

Created with `process_create()` or `process_create_with_args()`:

```c
process_t *proc = process_create_with_args("myproc", entry_func, priority, argc, argv);
```

- Allocates PID and a 16KB kernel stack
- Uses global kernel page table (shared CR3)
- Runs in ring 0 with full privileges
- Used for: kernel threads, init process, built-in shell

### User-Mode Processes

Created by `fork()` + `exec()` syscalls:

1. **fork()**: Duplicates current process (copy-on-write would be ideal, but currently full copy)
2. **exec()**: Loads ELF binary, replaces process image

User processes:
- Run in ring 3 (unprivileged)
- Have separate page table (per-process CR3)
- Memory isolated: 0x0000400000-0x00007FFFFFFFFFFF user space
- Kernel stack (16KB) mapped for IRQ and syscall handling

---

## Memory Layout

### User-Mode Address Space

| Range | Purpose |
|-------|---------|
| `0x0000000000400000` - `0x00007FFFFFFFFFFF` | User space |
| `0x0000000000400000` - `...` | ELF image (text, data, bss) |
| `0x0000005000000000` - `0x0000005040000000` | Heap (sbrk/brk, 64MB limit) |
| `0x0000006000000000` - `0x0000006010000000` | mmap region (256MB limit) |
| `0x00007FFFFE000000` - `0x00007FFFFFF00000` | User stack (64KB, grows down) |
| `0xFFFF800000000000` - `0xFFFFFFFFFFFFFFFF` | Kernel space (higher half) |

### Kernel-Mode Address Space

Kernel processes use the global kernel page table:
- All kernel code/data in higher half (`0xFFFF800000000000+`)
- Identity mapping for physical RAM
- MMIO regions mapped via `ioremap()`

---

## Process Lifecycle

### 1. Creation

- `process_create_with_args()` allocates PID, stacks, sets up context
- Initial state: `PROCESS_STATE_READY`
- Added to scheduler ready queue

### 2. Execution

- Scheduler picks process with lowest vruntime
- Context switch loads CPU state, switches CR3, updates TSS RSP0
- Process runs until:
  - Time slice expires → preempted
  - Blocks on I/O → `PROCESS_STATE_BLOCKED`
  - Calls `yield()` → voluntary preemption
  - Exits → `PROCESS_STATE_ZOMBIE`

### 3. Exit and Zombie State

When a process calls `exit(code)`:
1. State → `PROCESS_STATE_ZOMBIE`
2. Exit code saved
3. Parent process notified (if waiting in `waitpid()`)
4. Process remains in zombie state until parent calls `waitpid()` to reap it

### 4. Reaping

Parent calls `waitpid(pid, &status, options)`:
- Waits for child to exit
- Retrieves exit code from zombie
- Calls `process_destroy()` to free resources
- Zombie removed from process table

If parent exits before child:
- Orphan zombies are auto-reaped by scheduler

---

## Context Switching

Context switching is implemented in `context_switch_new.asm` with C wrapper
(`switch_to` in `scheduler.c`). The register layout matches `cpu_context_t`
(aka `cpu_state_t`). The FPU state is lazily saved on first use after a
switch.

```c
void switch_to(process_t *prev, process_t *next);
```

### Steps

1. **Save CR3**: Save current CR3 into `prev->page_table` before switching
2. **Update TSS**: Set TSS kernel stack pointer for the incoming process (only if kernel stack is in higher-half)
3. **Lazy FPU**: Call `fpu_lazy_on_context_switch(next)` to set CR0.TS before CR3 switch
4. **TLS base**: Reload FS base MSR if the incoming thread's `fs_base` differs
5. **Call `context_switch_asm`**: Save old context (r15, r14, r13, r12, rbx, rbp, rip, rsp, rflags), switch CR3 if needed, restore new context
6. **Interrupts**: Restored by `popfq` when new context's rflags are popped

---

## Lazy FPU Switching

To avoid expensive FPU state saves on every context switch, ModuOS uses lazy FPU:

1. **On context switch**: Set CR0.TS (Task Switched) bit
2. **First FPU use**: #NM (Device Not Available) exception fires
3. **Exception handler**: 
   - Save current FPU state (if another process owns it)
   - Restore new process FPU state
   - Clear CR0.TS
   - Return to user code

This way FPU state is only saved/restored for processes that actually use FPU instructions.

---

## Fork and Exec

### fork() Implementation

```c
int fork(void) {
    // Allocate new PID
    // Duplicate parent process structure
    // Copy page table (full copy for now, COW would be better)
    // Copy user memory (image, heap, stack)
    // Copy FPU state
    // Copy file descriptors
    // Return 0 to child, child PID to parent
}
```

### exec() Implementation

```c
int execve(const char *path, char *argv[], char *envp[]) {
    // Load ELF binary into memory
    // Parse PT_LOAD segments, map into user space
    // Free old user memory regions
    // Set up new stack with argc, argv, envp
    // Set user_rip to ELF entry point
    // Return to user mode at entry point
}
```

---

## Waitpid and Process Groups

### waitpid() Syscall

```c
pid_t waitpid(pid_t pid, int *status, int options);
```

**Arguments:**
- `pid > 0`: Wait for specific PID
- `pid == 0`: Wait for any child in same process group
- `pid == -1`: Wait for any child
- `pid < -1`: Wait for any child in process group `-pid`

**Behavior:**
- If child is already zombie: return immediately with exit code
- Otherwise: block parent until child exits
- When child exits: wake parent, return PID and status

### Process Groups

Process groups (PGID) allow waiting for groups of related processes:
- Shell sets PGID for pipeline: `cat file.txt | grep foo`
- Parent can `waitpid(0, ...)` to wait for any in group

---

## File Descriptors

Each process has a descriptor table of `PROCESS_MAX_FDS` (1024) entries:

- **0**: stdin
- **1**: stdout
- **2**: stderr
- **3-1023**: Open files

Descriptors reference shared open-file descriptions with reference counting. They are inherited
across `fork()`; `execve()` preserves the descriptor table unless close-on-exec is set.

---

## Syscalls

Processes interact with the kernel through the `SYSCALL`/`SYSRET` fast path:

| Syscall | Description |
|---------|-------------|
| `SYS_EXIT` | Exit process with status code |
| `SYS_FORK` | Create child process |
| `SYS_EXECVE` | Replace process image with new program |
| `SYS_WAIT` / `SYS_WAITX` | Wait for a child process |
| `SYS_GETPID` / `SYS_GETPPID` | Get process and parent IDs |
| `SYS_GETTID` | Get thread ID |
| `SYS_GETUID` / `SYS_SETUID` | Get/set user ID |
| `SYS_GETGID` / `SYS_SETGID` | Get/set group ID |
| `SYS_SBRK` | Grow/shrink heap |
| `SYS_MMAP` / `SYS_MUNMAP` | Map/unmap memory |
| `SYS_THREAD_CREATE` / `SYS_THREAD_JOIN` | Thread lifecycle |
| `SYS_FUTEX` | Futex wait/wake |
| `SYS_YIELD` | Voluntarily yield CPU |
| `SYS_SLEEP` | Sleep for a number of seconds |

---

## Process Table

The global process table `process_table[256]` stores all active processes:

- **PID 0**: Idle process (runs when no other process is ready)
- **PID 1-255**: User/kernel processes
- Protected by a process-table lock for concurrent access

---

## Summary

ModuOS process management provides:

✅ Modern HTDS (red-black tree vruntime) scheduler for fair CPU distribution  
✅ Per-CPU runqueues with work-stealing and idle CPU handling  
✅ Stall detector for SMP runqueue monitoring  
✅ User/kernel mode isolation with separate address spaces  
✅ POSIX-compatible fork/exec/waitpid  
✅ Lazy FPU switching for performance  
✅ Per-process file descriptors and filesystem context  
✅ User identity management (UID/GID)  
✅ Zombie process handling with proper reaping  

This enables ModuOS to run complex multi-process applications with proper isolation and fairness!
