# Memory Management

ModuOS implements a three-tier memory system: physical frame allocation, virtual memory
(paging), and the kernel heap.

## Overview

```text
┌─────────────────────────────────────────────┐
│         Kernel Heap (kmalloc/kfree)         │
│              kheap.c                        │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│      Virtual Memory (Paging)                │
│      4-Level Page Tables (PML4)             │
│              paging.c                       │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│      Physical Frame Allocator               │
│   Bitmap + reference counts, 4KB frames     │
│              phys.c                         │
└──────────────────┬──────────────────────────┘
                   │
              Physical RAM
```

## Physical Memory Management

**File**: `src/kernel/memory/phys.c`

### Architecture

The physical allocator manages RAM at **4KB frame granularity** using:

- a **byte-per-frame bitmap** (bit set = frame in use)
- a **32-bit reference count per frame** (for COW and shared mappings)
- a per-allocator spinlock for SMP safety

A frame with `refcnt == 0xFFFFFFFF` is **pinned** and cannot be freed.

```c
static uint8_t  *bitmap;         /* one bit per frame */
static uint32_t *refcnt;         /* one count per frame */
static uint64_t  frame_count;
static size_t    bitmap_size;
static size_t    refcnt_size;
static spinlock_t phys_lock;
```

### Initialization

```c
void phys_init(uint64_t total_mem,
               const void *usable_regions,
               size_t region_count);
```

**Steps**:

1. Parse the Multiboot2 memory map.
2. Compute the frame count and metadata size.
3. Place the bitmap and refcount array in usable RAM.
4. Reserve the first 1MiB, the bitmap/refcount frames, and any ranges registered with
   `phys_protect_early()` (Multiboot2 info, loaded modules).
5. Mark usable regions as free.

`phys_protect_early()` must be called before `phys_init()` for bootloader-owned ranges.

### Frame Allocation

```c
uint64_t phys_alloc_frame(void);              /* first free frame */
uint64_t phys_alloc_frame_below(uint64_t max_phys);
uint64_t phys_alloc_contiguous(size_t nframes);
uint64_t phys_alloc_contiguous_aligned(size_t nframes, uint64_t align);
void     phys_free_frame(uint64_t paddr);
void     phys_reserve_range(uint64_t pstart, uint64_t plen);
```

`phys_alloc_frame()` scans the bitmap for the first free frame and marks it used. The
contiguous variants search within a single physical region so the returned base is
physically contiguous; the aligned variant additionally honors a power-of-two alignment.

### Reference Counting

```c
void     phys_ref_inc(uint64_t paddr);
void     phys_ref_dec(uint64_t paddr);   /* same as phys_free_frame */
uint32_t phys_ref_get(uint64_t paddr);
```

`fork()` and shared-memory mappings use these to keep a frame alive while multiple address
spaces reference it.

### Statistics

```c
uint64_t phys_total_frames(void);
uint64_t phys_count_free_frames(void);
void     phys_get_stats(uint64_t *total, uint64_t *free, uint64_t *used);
```

## Virtual Memory (Paging)

**File**: `src/kernel/memory/paging.c`

### 4-Level Paging Structure

ModuOS uses the standard x86-64 4-level hierarchy:

```text
Virtual Address (48-bit):
┌──────┬──────┬──────┬──────┬──────────────┐
│ PML4 │ PDPT │  PD  │  PT  │    Offset    │
│ 9bit │ 9bit │ 9bit │ 9bit │    12bit     │
└──────┴──────┴──────┴──────┴──────────────┘
  47:39  38:30  29:21  20:12     11:0
```

**Entry format** (64-bit):

```text
Bit 0:     Present (P)
Bit 1:     Read/Write (R/W)
Bit 2:     User/Supervisor (U/S)
Bit 3:     Page-level Write-Through (PWT)
Bit 4:     Page-level Cache Disable (PCD)
Bit 5:     Accessed (A)
Bit 6:     Dirty (D)
Bit 7:     Page Size (PS) - 1 = 2MB/1GB page
Bit 8:     Global (G)
Bits 9-11: Available for OS (ModuOS uses bit 9 for COW, bit 10 for SHARED)
Bits 12-51: Physical address
```

### Boot-Time Tables

The 32-bit bootstrap already builds a minimal address space before entering long mode:

- identity map of the first 1GiB using 2MB pages
- higher-half map of the kernel at `0xFFFFFFFF80000000`
- physmap window at `0xFFFF880000000000` mapping physical 0

`paging_init()` adopts the bootloader's live CR3 rather than rebuilding the tables:

```c
void paging_init(void) {
    /* read CR3, keep it as kernel_master_cr3 */
    /* pml4 = phys_to_virt(cr3 & PAGE_MASK) */
    /* reserve the bootloader page tables */
}
```

It also configures the physmap offset via `paging_set_phys_offset()`; `memory_system_init()`
sets it to `0xFFFF880000000000`.

### Address Space Operations

```c
void      paging_switch_cr3(uint64_t new_cr3_phys);
int       paging_map_page(uint64_t virt, uint64_t phys, uint64_t flags);
int       paging_unmap_page(uint64_t virt);
int       paging_map_range(uint64_t virt_base, uint64_t phys_base,
                           uint64_t size, uint64_t flags);
int       paging_map_2m_page(uint64_t virt, uint64_t phys, uint64_t flags);
int       paging_map_2m_range(uint64_t virt_base, uint64_t phys_base,
                              uint64_t size, uint64_t flags);
uint64_t  paging_virt_to_phys(uint64_t virt);
uint64_t  paging_virt_to_phys_in(uint64_t pml4_phys, uint64_t virt);
uint64_t  paging_get_flags(uint64_t virt);
uint64_t  paging_get_pte(uint64_t virt);
int       paging_set_pte(uint64_t virt, uint64_t pte);
```

`paging_map_page()` and `paging_unmap_page()` walk the **live CR3**, not a cached pointer,
so they remain correct after a context switch.

### Per-Process Address Spaces

```c
uint64_t paging_create_process_pml4(void);
int      paging_map_range_to_pml4(uint64_t *pml4_virt, uint64_t virt_base,
                                  uint64_t phys_base, uint64_t size,
                                  uint64_t flags);
void     paging_free_process_pml4(uint64_t pml4_phys_addr);
void     paging_sync_kernel_mappings(uint64_t *target_pml4);
```

A process PML4 copies the higher-half kernel entries. The lower half is private. Teardown
frees only low-half paging structures; the physical frames are released by the VM region
teardown first.

### MMIO Mapping

```c
void *ioremap(uint64_t phys_addr, uint64_t size);
void *ioremap_wc(uint64_t phys_addr, uint64_t size);       /* write-combining */
void *ioremap_guarded(uint64_t phys_addr, uint64_t size);  /* extra guard page */
```

Framebuffers use `ioremap_wc()` or `ioremap_guarded()`. If the CPU lacks PAT,
`ioremap_wc()` returns NULL and the caller keeps an uncached mapping.

### Page Flags

```c
#define PFLAG_PRESENT  0x1
#define PFLAG_WRITABLE 0x2
#define PFLAG_USER     0x4
#define PFLAG_PWT      0x8
#define PFLAG_PCD      0x10

#define PFLAG_COW      0x200   /* software: copy-on-write */
#define PFLAG_SHARED   0x400   /* software: shared-memory mapping */
```

`PFLAG_COW` and `PFLAG_SHARED` occupy available PTE bits and are interpreted by the fork
and shared-memory paths.

### TLB Management

Page-table updates flush the relevant TLB entries. `paging_switch_cr3()` reloads CR3 when
switching address spaces. The kernel mappings are shared across processes, so a context
switch does not require rebuilding the high half.

## Kernel Heap

**File**: `src/kernel/memory/kheap.c`

### API

```c
void *kmalloc(size_t size);
void *kmalloc_aligned(size_t size, size_t alignment);
void *kzalloc(size_t size);
void  kfree(void *ptr);
void  kheap_stats(void);
```

### Heap Structure

The heap is page-backed with a small free list:

```c
#define KHEAP_START 0xFFFF800000000000ULL
#define MAX_FREE_NODES 256

struct alloc_header {
    uint64_t magic;
    uint64_t size;
    uint64_t pages;
    uint64_t phys_base;
};

struct free_node {
    uint64_t virt;
    uint64_t pages;
    struct free_node *next;
    int used;
};
```

Allocations are rounded up to pages, mapped into the higher-half heap region, and tracked
by `struct alloc_header`. Freed regions return to a fixed pool of 256 nodes and are reused
before new pages are mapped.

### Allocation Algorithm

1. Round the request up to a page multiple.
2. Search the free list for a suitable region.
3. If none is available, map new pages from the physical allocator.
4. Write an `alloc_header` before the returned pointer.
5. `kfree` validates the magic, returns the region to the free list, and checks for list
   cycles.

### Heap Growth

The heap starts at `KHEAP_START` (`0xFFFF800000000000`). `kheap_max` is computed at boot
from available RAM instead of being a compile-time constant. A spinlock protects the
allocator on SMP systems.

## Memory Layout

### Physical Memory Map

```text
0x00000000 - 0x000FFFFF : Real-mode/BIOS area (1MiB)
  0x00000000 - 0x000003FF : Real Mode IVT
  0x00000400 - 0x000004FF : BIOS Data Area
  0x000A0000 - 0x000BFFFF : Video memory
  0x000C0000 - 0x000FFFFF : BIOS ROM

0x00100000 - ...        : Boot/entry code
0x00200000 - ...        : Kernel image load address
...                     : Kernel heap, page tables, free RAM
```

### Virtual Memory Layout

```text
0x0000000000000000 - 0x00007FFFFFFFFFFF : User space (128TB)
0xFFFF800000000000 - ...                : Kernel heap (grows upward)
0xFFFF880000000000 - 0xFFFF883FFFFFFF   : Physmap window (1GiB, early boot)
0xFFFFFFFF80000000 - 0xFFFFFFFFFFFFFFFF : Kernel code/data
```

The bootstrap runs identity-mapped at 1MiB. The main kernel is linked at
`0xFFFFFFFF80000000` and loaded physically at 2MB. Per-process page tables share the
higher-half kernel mappings and keep the lower half private.

## Memory Protection

### Kernel vs. User Space

- **Ring 0** (Supervisor): kernel code, full access.
- **Ring 3** (User): user programs, restricted access.

```c
/* Kernel page */
flags = PFLAG_PRESENT | PFLAG_WRITABLE;

/* User page */
flags = PFLAG_PRESENT | PFLAG_WRITABLE | PFLAG_USER;
```

The `PFLAG_USER` bit is what makes a page reachable from ring 3.

### Copy-on-Write and Shared Pages

`fork()` clones the address space with `PFLAG_COW`; the fault handler copies a frame on the
first write. `MAP_SHARED` mappings use `PFLAG_SHARED` and are ref-counted so the child
shares the same physical frames.

## Debugging

### Heap Statistics

```c
void kheap_stats(void);
```

Prints total allocated blocks, free blocks, and fragmentation information to COM1.

### Page Fault Handler

**File**: `src/kernel/fault/fault.c`

The handler reads `CR2` and decodes the error code. For user-mode write faults on a
`PFLAG_COW` page it allocates a frame, copies the page through the paging scratch area, and
installs a writable PTE. Unhandled user faults terminate the process with `SIGSEGV`
(`128 + 11`); kernel faults panic. A reentrancy guard prevents a fault inside the handler
from recursing.

## Next Steps

- [Process Management](Process-Management.md) - Per-process memory
- [Boot Process](Boot-Process.md) - Early paging setup
- [Kernel API](Kernel-API.md) - Memory functions reference
