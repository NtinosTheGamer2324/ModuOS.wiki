# PAK Package Format Specification

## Overview

PAK is a custom package archive format designed for ModuOS. It provides a simple, self-describing container for distributing software, drivers, and system components. A `.pak` file is a zstd-compressed raw archive containing package metadata and a filesystem tree ready to be merged into a target sysroot.

## File Format

A `.pak` file is a **zstd-compressed stream**. After decompression, the raw archive is a flat sequence of entries with no global header — the stream simply ends at EOF.

### Compressed Container

```
Offset | Size | Description
-------|------|------------------------------------------
0x00   | 4    | zstd magic: 0x28 0xB5 0x2F 0xFD (LE: 0xFD2FB528)
0x04   | N    | zstd frame data (frame header + blocks)
```

The zstd frame follows RFC 8878. No dictionary frames are supported.

### Raw Archive (after decompression)

A sequence of entries, one per file or directory. There is no entry count or global header — consumers read until EOF.

#### Entry Structure

```
Offset | Size      | Type      | Description
-------|-----------|-----------|------------------------------------------
0x00   | 4         | uint32 LE | path_len: byte length of path field (includes NUL terminator)
0x04   | path_len  | char[]    | Relative path, NUL-terminated, forward slashes
0x04+N | 4         | uint32 LE | is_dir: 0 = file, 1 = directory
0x08+N | 8         | uint64 LE | data_len: byte length of file data (0 for directories)
0x10+N | data_len  | uint8[]   | File data (absent for directories)
```

**Note:** `N` = `path_len`. Entries are consecutive with no padding between them.

### Required Archive Contents

Every valid `.pak` archive **must** contain at minimum:

| Path          | Type      | Description                        |
|---------------|-----------|------------------------------------|
| `pakdata.ini` | File      | Package metadata (see  pakdata.ini)|
| `sysroot/`    | Directory | Root of the installable file tree  |

All other entries under `sysroot/` are package-defined. Their paths are relative to the archive root and are merged into `/` (or a custom sysroot) on installation.

### Path Rules

- Paths use **forward slashes** only, regardless of host OS
- Paths are **not** prefixed with `/` or `./`
- Directory entries are emitted **before** their contents
- Entries are sorted alphabetically within each directory for reproducibility

### Example Archive Layout

```
[entry] pakdata.ini               (file)
[entry] sysroot                   (directory)
[entry] sysroot/Apps              (directory)
[entry] sysroot/Apps/cat.sqr      (file)
[entry] sysroot/Apps/ls.sqr       (file)
...
```

## pakdata.ini

The `pakdata.ini` file uses standard INI syntax and **must** contain a `[PAKDATA]` section with the following keys:

```ini
[PAKDATA]
name="minhwdrivers"
version="1.0.0"
description="The Minimum SQRM Drivers"
dependencies=""
author="New Technologies Software"
License="GPLv3"
min_kernel_version="0.6.2"
```

### Fields

| Key                 | Required | Description                                                  |
|---------------------|----------|--------------------------------------------------------------|
| `name`              | Yes      | Unique package identifier. Used as the database key.         |
| `version`           | Yes      | Semantic version string: `MAJOR.MINOR.PATCH`                 |
| `description`       | No       | Human-readable description of the package                    |
| `dependencies`      | No       | Comma-separated list of required package names (or empty)    |
| `author`            | No       | Package author or organization                               |
| `License`           | No       | SPDX license identifier (e.g. `GPLv3`, `MIT`)                |
| `min_kernel_version`| No       | Minimum ModuOS kernel version required: `MAJOR.MINOR.PATCH`  |

- All values are **quoted strings**
- Unknown keys are ignored by the package manager
- Key names are **case-sensitive** (`License` not `license`)

## Installation Behaviour

When `pakman` installs a `.pak`:

1. Decompresses the zstd stream into a temporary directory
2. Parses `pakdata.ini` from the archive root
3. Checks `min_kernel_version` against the running kernel via `$/dev/md64api/sysinfo`
4. Checks the package database for an existing installation of the same `name`
5. Recursively copies everything inside `sysroot/` to the target sysroot (default: `$`)
6. Records the package in `$/etc/pakman/db/<name>.ini`
7. Cleans up the temporary directory

## Package Database

Installed packages are tracked at:

```
$/etc/pakman/db/<name>.ini
```

Each record is a copy of the package's `pakdata.ini`, written verbatim at install time. The database directory is created automatically if it does not exist.

## Tooling

### pakman (ModuOS)

The on-device package manager. Built into ModuOS userland.

```
pakman install <file.pak> [--sysroot <path>]
pakman uninstall <name>
pakman list
pakman info <name>
```

### pak_pnv.py (Host / Build System)

Python tool for creating and inspecting `.pak` files on a development machine.

```
pak_pnv.py <folder>                    Pack a source folder into <folder>.pak
pak_pnv.py <folder> -o out.pak         Pack into a specific output path
pak_pnv.py <file.pak> --view           Print the archive tree
pak_pnv.py <file.pak> --unpack         Extract to ./<name>/ folder
pak_pnv.py <file.pak> --unpack -o dir  Extract to a specific folder
```

Requires: `pip install zstd`

### Source Folder Layout

The folder passed to `pak_pnv.py` must match this structure exactly:

```
<package_name>/
├── pakdata.ini
└── sysroot/
    └── ...
```

## Features

- **Self-describing**: Metadata is always inside the archive, never external
- **Sysroot-aware**: Install to any mount point with `--sysroot`
- **Kernel gating**: Packages declare a minimum kernel version requirement
- **Reproducible**: Entries sorted alphabetically; same input always produces the same archive
- **Simple format**: No magic numbers, checksums, or inodes — just length-prefixed entries
- **High compression**: zstd level 19 by default for maximum ratio

## Notes

- All multi-byte integers are **little-endian**
- `path_len` **includes** the NUL terminator byte
- `data_len` is `0` for directory entries; the data field is absent entirely
- There is no archive-level checksum; zstd's built-in frame checksum may optionally be present
- Dictionary-compressed zstd frames are **not** supported
- Maximum decompressed archive size enforced by `pakman`: **64 MiB**