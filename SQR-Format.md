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
  Import Address Table (IAT), embedded directly in already-mapped segment memory; the
  loader only ever fills in pointers, never patches code
- **Flat-namespace symbol versioning** — ABI evolution without ELF's Verneed/Verdef graph
- **No filesystem search paths for imports** — imports name a module by ID, resolved
  through ModuOS's module registry, not `RPATH`/`RUNPATH` string search
- **One TLS model** — no GD/LD/IE/LE split; ModuOS's loader always eagerly allocates TLS
- **No base relocations at all** — since SQR is PIC-only, there is nothing to rebase
- **Swappable interpreter, ELF-style** — a dynamically-linked image names its loader by
  string, the same mechanism as `PT_INTERP`, so third-party toolchains can ship their own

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
0x58   | 8    | uint64   | IAT base — virtual address (relative to load base) of the
       |      |          | first IAT slot; see "Import Address Table" below. NOT a
       |      |          | file offset — the slots live inside a mapped segment.
0x60   | 8    | uint64   | String table offset
0x68   | 8    | uint64   | String table size
0x70   | 8    | uint64   | TLS template offset (0 if no TLS)
0x78   | 8    | uint64   | TLS template size
0x80   | 8    | uint64   | Module init function offset (0 if none)
0x88   | 8    | uint64   | Module fini function offset (0 if none)
0x90   | 4    | uint32   | Interpreter string offset (into string table; 0 = none —
       |      |          | statically linked, no imports to resolve, kernel runs the
       |      |          | entry point directly)
0x94   | 4    | uint32   | Reserved (must be 0)
```

**Note:** Header is exactly 0x98 (152) bytes. There are no gaps other than the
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
0x08   | 4    | uint32   | IAT slot index this import fills (see "Import Address
       |      |          | Table" — this is an index into the GOT-backed region at
       |      |          | IAT base, not a fresh standalone array)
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

**The IAT is not separate storage — it is the compiler's own GOT, left exactly where
the linker placed it.** Code built `-fpic` already loads imported symbols through
`mov reg, [rip+GOT_offset]`; that GOT slot lives inside one of the image's own RW
segments (normally the data segment), at a fixed vaddr baked into the instruction at
link time.

`IAT base` (header offset 0x58) is the **virtual address, relative to load base**, of
the first such slot. Each import's `IAT slot index` gives its offset from that base in
8-byte units: `slot_vaddr = base + iat_base + (slot_index * 8)`. `IAT slot count` gives
the number of consecutive 8-byte slots covered.

Because these bytes already exist as part of the segment's copied data (zero, since the
original ELF was never relocated), sqrpatcher does not allocate or write any separate
file region for the IAT — `iat_base` simply points into a segment that's already being
emitted. The loader resolves each import and writes the resolved address directly into
mapped segment memory at `slot_vaddr` — no extra table, no code patching, and the
`mov reg,[rip+GOT_offset]` instruction reads the correct value because `GOT_offset` and
`slot_vaddr` are, by construction, the same address.

This is why import IAT slot indices come from the ELF input's actual relocation
offsets (`r_offset` of each `R_*_JUMP_SLOT`/`R_*_GLOB_DAT`), not from a freshly
invented sequential counter — the index must match where the GOT slot really is.

### String Table

A blob of NUL-terminated UTF-8 strings, referenced by byte offset from
`String table offset`. Referenced by `module_name_off` / `symbol_name_off` fields above,
and by the header's `Interpreter string offset`.

### TLS Template

Raw bytes, `TLS template size` long, copied into a fresh block for each new thread.
There is only one TLS model in SQR (equivalent to ELF's "initial exec") — the loader
always allocates the block eagerly at thread creation.

### Interpreter String

If `Interpreter string offset` is non-zero, it names (as a NUL-terminated string in the
string table) the SQR module that must load and link this image before it runs — the
same role `PT_INTERP` plays in ELF. A module with imports but no interpreter string
cannot be run directly by the kernel; a module with `Interpreter string offset == 0`
is either statically self-contained or is itself an interpreter/loader.

On exec, the kernel does not resolve imports itself: it reads this string, loads *that*
module instead, and hands it the real target's path (plus load info) via an
auxv-equivalent on the initial stack. The interpreter maps the real target and its
dependencies, resolves every IAT slot as described above, then jumps directly to the
target's entry point. ModuOS ships one interpreter, `ld-moduos.sqr`, as the default
`sqrpatcher` writes into every dynamically-linked image — but the field is a string, not
a hardcoded kernel constant, so a third-party toolchain can point at a different one.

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

Run by the interpreter (`ld-moduos.sqr`) in userspace, not by the kernel:

```c
uintptr_t sqr_load(sqr_header_t *hdr, uintptr_t base) {
    // 1. Map segments (mmap ANON per segment, copy file bytes in, zero the tail)
    for (each segment in hdr->seg_table)
        mmap(base + seg.vaddr, seg.memsz, seg.perms);

    // 2. Resolve imports directly into GOT slots living inside the mapped segments
    for (each import in hdr->import_table) {
        module_t *mod = module_registry_lookup(import.module_name);
        uintptr_t addr = sqr_resolve_export(mod, import.symbol_name, import.min_version);
        uint64_t *slot = (uint64_t *)(base + hdr->iat_base + import.iat_slot_index * 8);
        *slot = addr;
    }

    // 3. Publish exports for this module
    for (each export in hdr->export_table)
        module_registry_publish(this_module, export.symbol_name,
                                 base + export.offset, export.version);

    // 4. Allocate TLS template if present, run init
    if (hdr->flags & SQR_FLAG_HAS_TLS) tls_register_template(hdr);
    if (hdr->init_offset) ((void(*)(uintptr_t))(base + hdr->init_offset))(base);

    return base + hdr->entry_offset;
}
```

The interpreter calls this once for the real target and once (recursively) for every
module it imports from, then jumps to the return value of the call on the target
itself. No relocation-type switch statement, no arch-specific PLT stub codegen, no
two-pass GOT/PLT bootstrap. Steps 2 and 3 are the only "linking" work ever done.

## sqrpatcher: ELF → SQR Conversion

```
$ sqrpatcher input.elf -o output.sqr [--default-module libc] [--interp ld-moduos.sqr]
```

1. **Verify PIC-ness.** Reject unless `e_type == ET_DYN`. Reject if any relocation in
   `.rela.dyn`/`.rela.plt` isn't one of `R_*_RELATIVE`, `R_*_JUMP_SLOT`, `R_*_GLOB_DAT`,
   or `R_*_TLS_*` — anything else means the input wasn't truly PIC and sqrpatcher
   refuses to translate it.
2. **Segments.** Copy each `PT_LOAD` program header straight into a `sqr_segment`.
3. **Imports/exports.** Walk `.dynsym`/`.dynstr`:
   - Undefined symbols referenced by `R_*_JUMP_SLOT`/`R_*_GLOB_DAT` → `sqr_import`
     entries. Each import's IAT slot index is derived from that relocation's real
     `r_offset` (relative to the lowest such offset, which becomes `iat_base`) — never
     a freshly invented counter; see "Import Address Table" above.
   - Defined, globally visible symbols → `sqr_export` entries.
4. **No GOT rewriting needed.** Because `iat_base`/slot indices are taken directly from
   the existing GOT layout, the copied segment bytes and the import table already agree
   on where every slot lives — there is no separate "move the GOT into an IAT" step.
5. **TLS.** Copy `.tdata`/`.tbss` as the TLS template. Reject if any TLS relocation
   isn't General-Dynamic/Local-Dynamic-incompatible — require `-ftls-model=initial-exec`
   or `local-exec` on the input.
6. **Interpreter string.** If the image has any imports, write the interpreter name
   (default `ld-moduos.sqr`, overridable via `--interp`) into the string table and set
   `Interpreter string offset`. Statically-linked images (no imports) leave it 0.
7. **Emit.** Sort the export table (see O(log n) section), write header + tables +
   string table + concatenated segment data.

## Advantages over ELF

- **No text relocations, ever** — enforced at translation time, not just by convention
- **No PLT stubs** — one IAT indirection (reusing the GOT slot in place) replaces
  per-symbol trampoline code
- **No symbol versioning graph** — two integers instead of Verneed/Verdef
- **No section/segment duality** — one table, not two parallel views of the same data
- **No filesystem-path symbol search** — imports resolve against a module registry, not
  `RPATH`/`RUNPATH` strings
- **One TLS model** instead of four (GD/LD/IE/LE)
- **O(log n) symbol lookup**, guaranteed by a format flag, not dependent on which hash
  style (SysV vs GNU) the linker happened to emit
- **Interpreter selection is one string field**, same power as `PT_INTERP` with none of
  ELF's other baggage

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
- The kernel never resolves imports itself and never hardcodes an interpreter path —
  exec reads `Interpreter string offset` and loads whatever it names.