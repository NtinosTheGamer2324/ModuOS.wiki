# SQR (Squirrel Binary Format) Specification

## Overview

SQR is ModuOS's native executable/shared-module format. It replaces ELF as the binary
format used by userspace, and is designed around one rule: **every SQR image is
position-independent, no exceptions.** That single constraint is what lets SQR drop most
of the complexity ELF and PE carry for dynamic linking.

SQR files are produced by **sqrpatcher**, a tool that takes a normal ELF binary (built
with `-fpic -pie`) and translates it into SQR — you keep using gcc/clang/lld as your
compiler and linker, sqrpatcher only repacks the output.

## Design Goals

- **Always position independent** — no non-PIC images allowed, no exceptions
- **O(log n) symbol resolution** for both imports and exports (sorted table + binary search)
- **No PLT stubs, no text relocations** — every external reference goes through one
  Import Address Table (IAT); the loader only ever fills in pointers, never patches code
- **Flat-namespace symbol versioning** — ABI evolution without ELF's Verneed/Verdef graph
- **No filesystem search paths** — imports name a module by ID, resolved through ModuOS's
  module registry, not `RPATH`/`RUNPATH` string search
- **One TLS model** — no GD/LD/IE/LE split; ModuOS's loader always eagerly allocates TLS
- **No base relocations at all** — since SQR is PIC-only, there is nothing to rebase
  (this is the one thing SQR does that neither ELF *nor* PE do cleanly)

## File Format

All multi-byte values are **little-endian**. All structures are packed to natural 8-byte
alignment (reserved fields exist purely for alignment and must be zero).

### Header (fixed size, at offset 0)

```
Offset | Size | Type     | Description
-------|------|----------|---------------------------------------------
0x00   | 4    | char[4]  | Magic: "SQR\0"
0x04   | 2    | uint16   | Version (currently 1)
0x06   | 2    | uint16   | Architecture (see SQR_ARCH_* below)
0x08   | 4    | uint32   | Flags (see SQR_FLAG_* below)
0x0C   | 4    | uint32   | Reserved (must be 0)
0x10   | 8    | uint64   | Entry point offset (0 if not executable)
0x18   | 4    | uint32   | Module ID hint (advisory)
0x1C   | 4    | uint32   | Reserved (must be 0)
0x20   | 4    | uint32   | Segment count
0x24   | 4    | uint32   | Reserved (must be 0)
0x28   | 8    | uint64   | Segment table offset
0x30   | 4    | uint32   | Import count
0x34   | 4    | uint32   | Reserved (must be 0)
0x38   | 8    | uint64   | Import table offset
0x40   | 4    | uint32   | Export count
0x44   | 4    | uint32   | Reserved (must be 0)
0x48   | 8    | uint64   | Export table offset
0x50   | 4    | uint32   | IAT slot count
0x54   | 4    | uint32   | Reserved (must be 0)
0x58   | 8    | uint64   | IAT offset
0x60   | 8    | uint64   | String table offset
0x68   | 8    | uint64   | String table size
0x70   | 8    | uint64   | TLS template offset (0 if no TLS)
0x78   | 8    | uint64   | TLS template size
0x80   | 8    | uint64   | Module init function offset (0 if none)
0x88   | 8    | uint64   | Module fini function offset (0 if none)
```

**Note:** Header is exactly 0x90 (144) bytes. There are no gaps other than the
explicit reserved fields shown above.

### Segment Table Entry (repeated `Segment count` times)

```
Offset | Size | Type     | Description
-------|------|----------|---------------------------------------------
0x00   | 8    | uint64   | Virtual address (relative to load base)
0x08   | 8    | uint64   | File size (bytes present in the file)
0x10   | 8    | uint64   | Memory size (>= file size; remainder zero-filled)
0x18   | 4    | uint32   | Permissions (bit0=R, bit1=W, bit2=X)
0x1C   | 4    | uint32   | Alignment
```

**Note:** There is no separate "type" field like ELF's `PT_LOAD`/`PT_DYNAMIC`/etc —
SQR has no segment types other than "loadable", since all linking metadata lives in the
import/export/IAT tables, not in a segment.

### Import Table Entry (repeated `Import count` times)

```
Offset | Size | Type     | Description
-------|------|----------|---------------------------------------------
0x00   | 4    | uint32   | Module name offset (into string table)
0x04   | 4    | uint32   | Symbol name offset (into string table)
0x08   | 4    | uint32   | IAT slot index this import fills
0x0C   | 4    | uint32   | Kind (0 = FUNC, 1 = DATA)
0x10   | 4    | uint32   | Minimum version required (major:16 \| minor:16)
0x14   | 4    | uint32   | Reserved (must be 0)
```

### Export Table Entry (repeated `Export count` times)

```
Offset | Size | Type     | Description
-------|------|----------|---------------------------------------------
0x00   | 4    | uint32   | Symbol name offset (into string table)
0x04   | 4    | uint32   | Kind (0 = FUNC, 1 = DATA)
0x08   | 8    | uint64   | Offset (relative to load base)
0x10   | 4    | uint32   | Version (major:16 \| minor:16)
0x14   | 4    | uint32   | Reserved (must be 0)
```

**Note:** A module may list the same symbol name multiple times at different versions
(e.g. `major=1` and `major=2`) to keep serving older callers — see Versioning below.

### Import Address Table (IAT)

A flat array of `IAT slot count` × `uint64`, zero-initialized in the file. The loader
fills each slot with the resolved address during load. All code that calls or reads an
imported symbol does so through one indirect load from this table — there are no
per-symbol trampolines and no code patching.

### String Table

A blob of NUL-terminated UTF-8 strings, referenced by byte offset from
`String table offset`. Referenced only by `module_name_off` / `symbol_name_off` fields
above.

### TLS Template

Raw bytes, `TLS template size` long, copied into a fresh block for each new thread.
There is only one TLS model in SQR (equivalent to ELF's "initial exec") — the loader
always allocates the block eagerly at thread creation.

## Constants

```c
// SQR_ARCH_*
#define SQR_ARCH_X86_64   1
#define SQR_ARCH_AARCH64  2
#define SQR_ARCH_RISCV64  3

// SQR_FLAG_*
#define SQR_FLAG_EXEC            0x1  // has a valid entry point
#define SQR_FLAG_LIB              0x2  // may be imported from by other modules
#define SQR_FLAG_HAS_TLS          0x4  // TLS template is present
#define SQR_FLAG_SORTED_EXPORTS   0x8  // export table is sorted by hash(name) — enables
                                        // O(log n) lookup; if unset, loader falls back
                                        // to an O(n) linear scan
```

## Symbol Resolution (O(log n))

sqrpatcher always sorts each module's export table by the 64-bit key
`(fnv1a_hash(symbol_name) << 32) | version` and sets `SQR_FLAG_SORTED_EXPORTS`. Lookup
for an import `(name, min_version)` against a module's export table:

1. Binary search on `fnv1a_hash(name)` — **O(log n)** — to find the cluster of entries
   sharing that hash.
2. Scan the cluster (typically 1–3 entries — one per version of that symbol) for the
   highest version satisfying the rule in Versioning below — **O(k)**, k = versions of
   that symbol.
3. Verify the actual string match against the string table as a hash-collision guard.

Total cost: **O(log n + k)**, effectively O(log n) in practice. A tool that can't be
bothered to sort (e.g. a quick hand-written test generator) may emit an unsorted table
and leave `SQR_FLAG_SORTED_EXPORTS` unset — the loader then does an O(n) linear scan
instead. The format itself doesn't change either way, only how the loader walks it.

## Versioning

Each export/import carries a `uint32` version packed as `major:16 | minor:16` — no
separate version section, no string-based `symbol@VERSION` suffixes, no ELF-style
Verneed/Verdef dependency graph.

**Match rule:** an import with `min_version` matches an export with `version` if:

```
(export.version >> 16) == (min_version >> 16)     // major must match exactly
(export.version & 0xffff) >= (min_version & 0xffff) // minor must be >= requested
```

A module that needs to keep an old ABI working alongside a new one simply emits two
export entries with the same `symbol_name_off` at two different majors — same
capability as ELF's symbol versioning, encoded as two integer comparisons instead of a
linked structure.

## Loader Algorithm

```c
void *sqr_load(sqr_header_t *hdr, uintptr_t base) {
    // 1. Map segments
    for (each segment in hdr->seg_table)
        mmap(base + seg.vaddr, seg.memsz, seg.perms);

    // 2. Resolve imports into the IAT
    for (each import in hdr->import_table) {
        module_t *mod = module_registry_lookup(import.module_name);
        uintptr_t addr = sqr_resolve_export(mod, import.symbol_name, import.min_version);
        iat[import.iat_index] = addr;
    }

    // 3. Publish exports for this module
    for (each export in hdr->export_table)
        module_registry_publish(this_module, export.symbol_name,
                                 base + export.offset, export.version);

    // 4. Allocate TLS template if present, run init
    if (hdr->flags & SQR_FLAG_HAS_TLS) tls_register_template(hdr);
    if (hdr->init_offset) ((void(*)(uintptr_t))(base + hdr->init_offset))(base);

    return (void *)(base + hdr->entry_offset);
}
```

No relocation-type switch statement, no arch-specific PLT stub codegen, no two-pass
GOT/PLT bootstrap. Steps 2 and 3 are the only "linking" work the loader ever does.

## sqrpatcher: ELF → SQR Conversion

```
$ sqrpatcher input.elf -o output.sqr
```

1. **Verify PIC-ness.** Reject unless `e_type == ET_DYN`. Reject if any relocation in
   `.rela.dyn`/`.rela.plt` isn't one of `R_*_RELATIVE`, `R_*_JUMP_SLOT`, `R_*_GLOB_DAT`,
   or `R_*_TLS_*` — anything else means the input wasn't truly PIC and sqrpatcher
   refuses to translate it.
2. **Segments.** Copy each `PT_LOAD` program header straight into a `sqr_segment`.
3. **Imports/exports.** Walk `.dynsym`/`.dynstr`:
   - Undefined symbols referenced by `R_*_JUMP_SLOT`/`R_*_GLOB_DAT` → `sqr_import`
     entries, each allocated a fresh IAT slot.
   - Defined, globally visible symbols → `sqr_export` entries.
4. **Rewrite GOT slots to IAT slots.** Because the input was built `-fpic`, call sites
   already load through the GOT (`mov reg, [rip+GOT_offset]`) — this is a **data**
   fixup (relabeling which table a GOT slot points into), not a **code** fixup. No
   disassembly or instruction re-encoding is needed.
5. **TLS.** Copy `.tdata`/`.tbss` as the TLS template. Reject if any TLS relocation
   isn't General-Dynamic/Local-Dynamic-incompatible — require `-ftls-model=initial-exec`
   or `local-exec` on the input.
6. **Emit.** Sort the export table (see O(log n) section), write header + tables +
   string table + concatenated segment data.

## Advantages over ELF

- **No text relocations, ever** — enforced at translation time, not just by convention
- **No PLT stubs** — one IAT indirection replaces per-symbol trampoline code
- **No symbol versioning graph** — two integers instead of Verneed/Verdef
- **No section/segment duality** — one table, not two parallel views of the same data
- **No filesystem-path symbol search** — imports resolve against a module registry, not
  `RPATH`/`RUNPATH` strings
- **One TLS model** instead of four (GD/LD/IE/LE)
- **O(log n) symbol lookup**, guaranteed by a format flag, not dependent on which hash
  style (SysV vs GNU) the linker happened to emit

## Advantages over PE

- **No base relocation table** — PE code isn't inherently PIC, so ASLR needs a full
  `.reloc` table of every absolute address to patch at load. SQR needs none, since it's
  PIC-only from the ground up.
- **No stale bound-imports cache** — PE can pre-bind IAT entries to a specific base,
  which silently goes stale if the target DLL moves; SQR always resolves fresh.
- **One alignment field**, not PE's separate `FileAlignment`/`SectionAlignment` pair.
- **No ordinal-only imports** — everything resolves by `(module, name, version)`, never
  a bare number, so import order can never silently break the ABI.
- **No resource sections / rich header** baked into the core format — cosmetic data
  lives in an optional trailing side-table the loader never has to parse.

## Notes

- All multi-byte values are **little-endian**.
- Export tables should be sorted by `fnv1a_hash(name)` and flagged with
  `SQR_FLAG_SORTED_EXPORTS` for O(log n) lookup; unsorted tables fall back to O(n).
- String table entries are NUL-terminated UTF-8, referenced by byte offset.
- `SQR_FLAG_LIB` modules may be imported from; executables (`SQR_FLAG_EXEC` without
  `SQR_FLAG_LIB`) may not.
- sqrpatcher will refuse to convert any ELF input that isn't fully `-fpic`/`-pie` — this
  is intentional, not a bug, since it's the guarantee that makes the rest of the format
  simple.