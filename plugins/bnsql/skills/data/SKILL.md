---
name: data
description: "Query Binary Ninja strings, bytes, and binary patterns. Use the byte_search table for fast byte-pattern search."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

# Data (Strings, Bytes, Binary Pattern Search)

## Tables and views

| Surface | Description |
|---------|-------------|
| `strings` | All discovered strings (content, length, addr, type) |
| `string_refs` | Strings joined with the functions that reference them |

## SQL surfaces

| Surface | Kind | Description |
|---------|------|-------------|
| `byte_search(pattern)` | table (query with `FROM`) | Rows `addr, matched_hex, matched_bytes, size` — all matches |
| `byte_search(pattern, start, end)` | table | Same columns, within `[start, end)` |
| `search_first(pattern)` | scalar | First match address (or NULL) |
| `hex(val)` | scalar | Format integer as hex |

## Byte reads via the `bytes` table

```sql
-- 16 bytes at 0x401000 as uppercase hex
SELECT hex(blob_concat(value)) FROM (
  SELECT value FROM bytes
  WHERE start_addr = 0x401000 AND n = 16
  ORDER BY addr);

-- The same 16 bytes as a BLOB
SELECT blob_concat(value) FROM (
  SELECT value FROM bytes
  WHERE start_addr = 0x401000 AND n = 16
  ORDER BY addr);
```

Replace `0x401000` and `16` with the desired start and byte count. `start_addr` and `n` are hidden input columns paired for bounded reads. `start_addr` is deliberately distinct from the visible `addr` column so any user predicate on `addr` (e.g. inside a JOIN) stays enforceable by SQLite. Use the `patches` table for byte patching.

### Pattern syntax (FlexHex; whitespace between bytes optional)

- `"48 8B 05"` — Exact bytes (hex)
- `"48 ?? 05"` — `??` = any byte wildcard
- `"4?"` / `"?F"` — single-nibble wildcard (`4?` matches `40`–`4F`)

## Quick patterns

### String search

```sql
-- Interesting strings
SELECT content, hex(addr) AS addr
FROM strings
WHERE length > 10
ORDER BY length DESC
LIMIT 20;

-- Password-related
SELECT content, hex(addr) AS addr
FROM strings
WHERE content LIKE '%password%';
```

### String cross-references

```sql
SELECT s.content, hex(s.addr) AS str_addr,
       sr.func_name, hex(sr.func_addr) AS func_addr
FROM string_refs sr
JOIN strings s ON s.addr = sr.string_addr
WHERE s.content LIKE '%error%';
```

### Binary pattern search

```sql
-- Find all RDTSC instructions (opcode: 0F 31) — table-valued, query with FROM
SELECT printf('0x%X', addr), matched_hex FROM byte_search('0F 31');

-- Just the addresses
SELECT addr FROM byte_search('48 8B ?? 00') LIMIT 10;

-- Range-limited search
SELECT addr FROM byte_search('48 8B', 0x140001000, 0x140002000);

-- First match only (scalar)
SELECT printf('0x%X', search_first('CC CC CC'));
```

### Functions containing a specific instruction

```sql
-- Count unique functions using RDTSC
SELECT COUNT(DISTINCT func_start(addr)) AS count
FROM byte_search('0F 31')
WHERE func_start(addr) IS NOT NULL;

-- List those functions
SELECT DISTINCT func_start(addr) AS func_addr, name_at(func_start(addr)) AS func_name
FROM byte_search('0F 31')
WHERE func_start(addr) IS NOT NULL;
```

This is much faster than scanning all disassembly lines:
- `byte_search` lazily scans initialized mapped bytes in bounded pages (table-valued, no JSON)
- `func_start()` is O(1) lookup in the function index

### Raw byte read

```sql
SELECT hex(blob_concat(value)) FROM (
  SELECT value FROM bytes
  WHERE start_addr = 0x401000 AND n = 16
  ORDER BY addr);
```

## Related skills

- `xrefs` for finding the call sites of functions that contain a found
  pattern
- `disassembly` for the surrounding instruction context (`disasm(addr)`)
