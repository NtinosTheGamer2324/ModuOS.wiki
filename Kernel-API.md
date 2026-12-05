# Kernel API Reference

Internal kernel functions and interfaces. All prototypes below are taken from the headers
under `include/moduos/`.

## Memory Management

### Physical Memory

**Header**: `include/moduos/kernel/memory/phys.h`

```c
void     phys_init(uint64_t total_mem, const void *usable_regions,
                   size_t region_count);
void     phys_protect_early(uint64_t pstart, uint64_t plen);

uint64_t phys_alloc_frame(void);
uint64_t phys_alloc_frame_below(uint64_t max_phys);
uint64_t phys_alloc_contiguous(size_t nframes);
uint64_t phys_alloc_contiguous_aligned(size_t nframes, uint64_t align);
void     phys_free_frame(uint64_t paddr);
void     phys_reserve_range(uint64_t pstart, uint64_t plen);

void     phys_ref_inc(uint64_t paddr);
void     phys_ref_dec(uint64_t paddr);
uint32_t phys_ref_get(uint64_t paddr);

uint64_t phys_total_frames(void);
uint64_t phys_count_free_frames(void);
void     phys_get_stats(uint64_t *total, uint64_t *free, uint64_t *used);
```

Frames are 4KB and tracked with a bitmap plus per-frame reference counts.

### Virtual Memory

**Header**: `include/moduos/kernel/memory/paging.h`

```c
void      paging_init(void);
void      paging_set_phys_offset(uint64_t offset);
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

uint64_t  paging_create_process_pml4(void);
void      paging_free_process_pml4(uint64_t pml4_phys_addr);
void      paging_sync_kernel_mappings(uint64_t *target_pml4);

void     *ioremap(uint64_t phys_addr, uint64_t size);
void     *ioremap_wc(uint64_t phys_addr, uint64_t size);
void     *ioremap_guarded(uint64_t phys_addr, uint64_t size);
```

### Kernel Heap

**Header**: `include/moduos/kernel/memory/memory.h`

```c
void *kmalloc(size_t size);
void *kmalloc_aligned(size_t size, size_t alignment);
void *kzalloc(size_t size);
void  kfree(void *ptr);
void  kheap_stats(void);
```

## Process Management

**Header**: `include/moduos/kernel/process/process_new.h`

```c
void process_management_init(void);
void scheduler_init(void);

process_t *process_create(const char *name, void (*entry)(void), int priority);
process_t *process_create_with_args(const char *name, void (*entry)(void),
                                    int priority, int argc, char **argv);
process_t *create_init_process(const char *path);

void process_exit(int status);
void process_kill(uint32_t pid);
void process_yield(void);
void process_sleep(uint64_t ticks);
void process_wake(uint32_t pid);

process_t *process_get_current(void);
process_t *process_get_by_pid(uint32_t pid);

void schedule(void);
void scheduler_add(process_t *p);
void scheduler_remove(process_t *p);
void scheduler_tick(void);
```

The scheduler is HTDS (Hybrid-Tree Decay Scheduler) with an embedded red-black tree. `process_sleep()` takes ticks, not
milliseconds; convert with `ms_to_ticks()`.

## File System

**Header**: `include/moduos/fs/fs.h`

```c
void fs_init(void);
void fs_rescan_all(void);

int  fs_mount_drive(int vdrive_id, uint32_t partition_lba, fs_type_t type);
int  fs_unmount_slot(int slot);
fs_mount_t *fs_get_mount(int slot);

int  fs_read_file(fs_mount_t *mount, const char *path, void *buffer,
                  size_t buffer_size, size_t *bytes_read);
int  fs_write_file(fs_mount_t *mount, const char *path,
                   const void *buffer, size_t size);
int  fs_stat(fs_mount_t *mount, const char *path, fs_file_info_t *info);
int  fs_file_exists(fs_mount_t *mount, const char *path);
int  fs_directory_exists(fs_mount_t *mount, const char *path);
int  fs_list_directory(fs_mount_t *mount, const char *path);

int  fs_mkdir(fs_mount_t *mount, const char *path);
int  fs_rmdir(fs_mount_t *mount, const char *path);
int  fs_unlink(fs_mount_t *mount, const char *path);
int  fs_rename(fs_mount_t *mount, const char *old_path, const char *new_path);

fs_dir_t *fs_opendir(fs_mount_t *mount, const char *path);
int       fs_readdir(fs_dir_t *dir, fs_dirent_t *entry);
void      fs_closedir(fs_dir_t *dir);

int  fs_register_driver(const char *name, const fs_ext_driver_ops_t *ops);
int  fs_mbr_get_partition(int vdrive_id, int part_no,
                          uint32_t *out_start_lba, uint32_t *out_sectors,
                          uint8_t *out_type);
```

## Interrupt Handling

**Headers**: `include/moduos/arch/AMD64/interrupts/idt.h`, `irq.h`, `pic.h`, `timer.h`

```c
void idt_set_entry(int vector, void (*isr)(), uint8_t flags);
void idt_set_ist(int vector, uint8_t ist);
void idt_load(void);

void pic_remap(uint8_t offset1, uint8_t offset2);

void irq_init(void);
int  irq_install_handler(int irq, irq_handler_t handler);
int  irq_install_handler_flags(int irq, irq_handler_t handler, uint32_t flags);
int  irq_register_shared_handler(int irq, irq_shared_handler_t handler,
                                 uint32_t flags);
void irq_uninstall_handler(int irq);
int  irq_mask_line(int irq);
int  irq_unmask_line(int irq);
int  irq_enable_apic_backend(void);

void pit_init(uint32_t frequency);
```

Handlers must not send an EOI; `irq_dispatch()` does that for the active controller.

## Console and Debug

**Headers**: `include/moduos/kernel/COM/com.h`, `include/moduos/drivers/graphics/VGA.h`

```c
void com_write_string(uint8_t port, const char *str);
void com_write_byte(uint8_t port, char c);
void com_printf(uint8_t port, const char *fmt, ...);

void VGA_Write(const char *str);
void VGA_Writef(const char *fmt, ...);
void VGA_Clear(void);
```

`COM_LOG_INFO`, `COM_LOG_WARN`, `COM_LOG_ERROR`, and `COM_LOG_DEBUG` wrap the serial
output with level prefixes.

## Next Steps

- [Syscall Reference](Syscall-Reference.md) - User-space API
- [Driver API](Driver-API.md) - Driver development
- [Filesystem API](Filesystem-API.md) - FS driver interface
