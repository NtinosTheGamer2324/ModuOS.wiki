# Filesystem API

API for implementing new filesystems in ModuOS. Filesystem drivers are **SQRM modules**
that register an `fs_ext_driver_ops_t` table with the VFS.

## Overview

In-tree implementations live in `modules/*_sqrm.c` (`mdfs_sqrm.c`, `fatt32_sqrm.c`,
`fat16_sqrm.c`, `iso9660_sqrm.c`, `ext2_sqrm.c`). The old `src/fs/*.c.no` files are the
retired in-kernel versions.

A module registers itself during SQRM load:

```c
static const fs_ext_driver_ops_t g_myfs_ops = {
    .probe      = myfs_probe,
    .mount      = myfs_mount,
    .unmount    = myfs_unmount,
    .mkfs       = myfs_mkfs,
    .read_file  = myfs_read_file,
    /* ... */
};

int sqrm_module_init(sqrm_api_t *api) {
    return api->fs_register_driver("myfs", &g_myfs_ops);
}
```

## Driver Operations

**Header**: `include/moduos/fs/fs.h`

```c
typedef struct fs_ext_driver_ops {
    int  (*probe)(int vdrive_id, uint32_t partition_lba);
    int  (*mount)(int vdrive_id, uint32_t partition_lba, fs_mount_t *mount);
    void (*unmount)(fs_mount_t *mount);

    int  (*mkfs)(int vdrive_id, uint32_t partition_lba,
                 uint32_t partition_sectors, const char *volume_label);

    int  (*read_file)(fs_mount_t *mount, const char *path,
                      void *buffer, size_t buffer_size, size_t *bytes_read);
    int  (*write_file)(fs_mount_t *mount, const char *path,
                       const void *buffer, size_t size);
    int  (*create_file)(fs_mount_t *mount, const char *path, int truncate);

    int  (*stat)(fs_mount_t *mount, const char *path, fs_file_info_t *info);
    int  (*file_exists)(fs_mount_t *mount, const char *path);
    int  (*directory_exists)(fs_mount_t *mount, const char *path);
    int  (*list_directory)(fs_mount_t *mount, const char *path);

    int  (*mkdir)(fs_mount_t *mount, const char *path);
    int  (*rmdir)(fs_mount_t *mount, const char *path);
    int  (*unlink)(fs_mount_t *mount, const char *path);
    int  (*rename)(fs_mount_t *mount, const char *old_path,
                   const char *new_path);

    fs_dir_t *(*opendir)(fs_mount_t *mount, const char *path);
    int       (*readdir)(fs_dir_t *dir, fs_dirent_t *entry);
    void      (*closedir)(fs_dir_t *dir);
} fs_ext_driver_ops_t;
```

### Semantics

- `probe` returns 1 if the driver recognizes the partition, 0 otherwise.
- `mount` fills `mount->ext_ctx` and any other fields it needs. The core fills
  `mount->ext_ops` and `mount->ext_name`.
- `unmount` is optional; if NULL the core just drops the mount.
- `write_file`, `create_file`, `mkdir`, `rmdir`, `unlink`, and `rename` are optional.
  A NULL write hook makes the filesystem read-only.
- Paths passed to the driver are real filesystem paths such as `/ModuOS/...`. The `$/...`
  namespace router is handled above the driver layer.

## Data Structures

### File Info

```c
typedef struct {
    char     name[260];
    uint32_t size;
    int      is_directory;
    uint32_t cluster;      /* FAT32 cluster or ISO9660 extent */
} fs_file_info_t;
```

### Mount

```c
typedef struct {
    fs_type_t type;
    int       handle;
    int       valid;

    const struct fs_ext_driver_ops *ext_ops;
    void     *ext_ctx;
    char      ext_name[16];
} fs_mount_t;
```

### Filesystem Types

```c
typedef enum {
    FS_TYPE_UNKNOWN  = 0,
    FS_TYPE_FAT32    = 1,
    FS_TYPE_ISO9660  = 2,
    FS_TYPE_EXTERNAL = 3,
    FS_TYPE_MDFS     = 4
} fs_type_t;
```

External drivers (FAT16, ext2, ...) mount as `FS_TYPE_EXTERNAL` with `ext_ops` set.

## Kernel-Side API

```c
int  fs_register_driver(const char *name, const fs_ext_driver_ops_t *ops);
int  fs_ext_mkfs(const char *driver_name, int vdrive_id,
                 uint32_t partition_lba, uint32_t partition_sectors,
                 const char *volume_label);

int  fs_mount_drive(int vdrive_id, uint32_t partition_lba, fs_type_t type);
int  fs_unmount_slot(int slot);
fs_mount_t *fs_get_mount(int slot);

int  fs_read_file(fs_mount_t *mount, const char *path, void *buffer,
                  size_t buffer_size, size_t *bytes_read);
int  fs_write_file(fs_mount_t *mount, const char *path,
                   const void *buffer, size_t size);
int  fs_stat(fs_mount_t *mount, const char *path, fs_file_info_t *info);
int  fs_file_exists(fs_mount_t *mount, const char *path);

int  fs_list_directory(fs_mount_t *mount, const char *path);
int  fs_mkdir(fs_mount_t *mount, const char *path);
int  fs_rmdir(fs_mount_t *mount, const char *path);
int  fs_unlink(fs_mount_t *mount, const char *path);
int  fs_rename(fs_mount_t *mount, const char *old_path, const char *new_path);

fs_dir_t *fs_opendir(fs_mount_t *mount, const char *path);
int       fs_readdir(fs_dir_t *dir, fs_dirent_t *entry);
void      fs_closedir(fs_dir_t *dir);
```

The mount table has `MAX_MOUNTS` (26) slots. `fs_mount_drive(..., FS_TYPE_UNKNOWN)`
auto-detects by probing every registered driver.

## Example: Minimal Filesystem

```c
static int myfs_probe(int vdrive_id, uint32_t partition_lba) {
    uint8_t sector[512];
    if (vdrive_read_sector(vdrive_id, partition_lba, sector) != 0) {
        return 0;
    }
    return memcmp(sector + 3, "MYFS", 4) == 0;
}

static int myfs_mount(int vdrive_id, uint32_t partition_lba,
                      fs_mount_t *mount) {
    myfs_ctx_t *ctx = kmalloc(sizeof(*ctx));
    if (!ctx) return -ENOMEM;

    ctx->vdrive_id = vdrive_id;
    ctx->partition_lba = partition_lba;
    /* read superblock, validate, cache metadata */

    mount->ext_ctx = ctx;
    return 0;
}

static int myfs_read_file(fs_mount_t *mount, const char *path,
                          void *buffer, size_t buffer_size,
                          size_t *bytes_read) {
    myfs_ctx_t *ctx = mount->ext_ctx;
    /* resolve path, read extents, copy into buffer */
    return 0;
}

static const fs_ext_driver_ops_t g_myfs_ops = {
    .probe     = myfs_probe,
    .mount     = myfs_mount,
    .read_file = myfs_read_file,
};
```

## Next Steps

- [File Systems](File-Systems.md) - Filesystem overview
- [MDFS](MDFS/Overview.md) - MDFS-specific documentation
- [Driver API](Driver-API.md) - SQRM module SDK
- [Storage Drivers](Storage-Drivers.md) - Storage access
