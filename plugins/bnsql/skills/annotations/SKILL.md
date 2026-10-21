---
name: annotations
description: "Edit Binary Ninja databases: comments, renames, types, patches. Mutations require SELECT save() to persist (explicit-save model, v0.0.9+)."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

# Annotations (Renames, Comments, Types, Patches)

## Explicit-Save Model (v0.0.9+)

BNSQL opens the database read-mostly. Mutations are applied in-memory but are
**not** written to disk until `SELECT save();` is called.

```sql
UPDATE funcs SET name = 'main' WHERE addr = 0x401000;
SELECT save();      -- without this, the edit is lost on exit
```

This applies to every mutation: UPDATE/INSERT/DELETE on writable tables,
plus `set_name()` / `set_comment()` UDFs.

## Mutation Loop

1. Read current state with `SELECT` (precision before edit).
2. Apply mutation (UPDATE/INSERT/DELETE or `set_*` UDF).
3. Re-read to verify expected change.
4. `SELECT save();` to persist.

## Writable surfaces

| Surface | Operations | Columns |
|---------|------------|---------|
| `funcs` | INSERT/UPDATE/DELETE | `name`, `prototype`, `comment`; INSERT creates a function via BN API |
| `segments` | INSERT/UPDATE/DELETE | `start_addr`, `end_addr`, `perm` (user segments; a memory region's row: DELETE/`perm` only; loader-defined rows: `perm` only) |
| `names` | INSERT/UPDATE/DELETE | `name` (global rename) |
| `comments` | INSERT/UPDATE/DELETE | `comment` |
| `bookmarks` | INSERT/UPDATE/DELETE | `comment` (BN user data Tags; `type` set at INSERT, default `Bookmarks`; `category` must be NULL/empty because BN has no category sub-level) |
| `pseudocode` | UPDATE/DELETE-clear | `comment` |
| `hlil_vars` | UPDATE/DELETE-clear | `name`, `type`, `comment` |
| `types`, `type_members`, `type_enum_values` | INSERT/UPDATE/DELETE | Type system edits |
| `patches` | INSERT/UPDATE/DELETE | Byte-level patches |

Plus UDFs: `set_name(addr, name)`, `set_comment(addr, text)`.

## Quick patterns

### Rename a function

```sql
SELECT name FROM funcs WHERE addr = 0x401000;
UPDATE funcs SET name = 'parse_packet' WHERE addr = 0x401000;
SELECT name FROM funcs WHERE addr = 0x401000;
SELECT save();
```

### Add a comment

```sql
SELECT comment FROM comments WHERE addr = 0x401000;
INSERT INTO comments(addr, comment) VALUES (0x401000, 'Entry point dispatcher');
SELECT save();
```

Or via UDF:

```sql
SELECT set_comment(0x401000, 'Entry point dispatcher');
SELECT save();
```

### Rename an HLIL variable

```sql
UPDATE hlil_vars
SET name = 'packet_len'
WHERE func_addr = 0x401000 AND reg = 'rdi';
SELECT save();
```

### Apply a type to a variable

```sql
UPDATE hlil_vars
SET type = 'PACKET_HEADER *'
WHERE func_addr = 0x401000 AND name = 'packet_len';
SELECT save();
```

### Bulk rename `sub_*` functions matching a pattern

```sql
UPDATE funcs
SET name = 'handler_' || printf('%X', addr)
WHERE name LIKE 'sub_%'
  AND addr IN (
      SELECT to_addr FROM xrefs
      WHERE from_addr = (SELECT addr FROM funcs WHERE name = 'dispatcher_table')
  );
SELECT save();
```

### Patch bytes

`patched_byte` is a scalar byte (0-255), one row per address — patch a NOP sled
one byte at a time:

```sql
INSERT INTO patches(addr, patched_byte) VALUES (0x401050, 0x90);
INSERT INTO patches(addr, patched_byte) VALUES (0x401051, 0x90);
INSERT INTO patches(addr, patched_byte) VALUES (0x401052, 0x90);
INSERT INTO patches(addr, patched_byte) VALUES (0x401053, 0x90);
SELECT save();
```

Use `SELECT * FROM patches` to inventory current patches; the `original_byte`
column preserves the pre-patch byte for safe revert via DELETE.

## Decompiler edits reflect in-session (no manual refresh)

A `hlil_vars` **name/type** rename/retype reflects in the **same session** — the
next `SELECT` against `hlil_vars` (and `pseudocode`) shows the new name/type with
no `decompile(addr, ..., refresh=1)`. The write marks the function for
re-analysis and the write statement's commit flushes analysis once, so a batch
rename/retype in a single `UPDATE` flushes exactly **once** (O(1)) and reads never
wait. Var/pseudocode **comment** writes are immediate metadata (no re-analysis).

## Related skills

- `decompiler` for HLIL variable inspection before rename
- `types` for type creation
- `xrefs` for finding the right targets before mutating

## Failure modes

- **Forgot `save()`:** Edits succeed but vanish on exit. Always pair mutations
  with `SELECT save();`.
- **Capability denied:** Some views may have restricted writes. Check
  `SELECT * FROM capabilities;` for the live feature matrix.
- **Address out of range:** Containing-function lookups return NULL; precede
  mutations with a `SELECT` to confirm the target row exists.
