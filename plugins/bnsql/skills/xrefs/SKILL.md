---
name: xrefs
description: "Analyze Binary Ninja cross-references: callers, callees, imports, data refs. Use the pre-computed callers/callees views for performance."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

# Cross-References

## Tables and views

| Surface | Description | Performance |
|---------|-------------|-------------|
| `xrefs` | `from_addr`, `to_addr`, `type`, `is_code`, `from_func` | Filter by `to_addr = X` or `from_addr = X` |
| `callers` | Pre-computed view: who calls each function | Pure SQL, fast |
| `callees` | Pre-computed view: what each function calls | Pure SQL, fast |
| `imports` | Imported symbols by module | Filter by `module` for narrow scans |
| `string_refs` | Strings and the functions that reference them | Pure SQL |

## CRITICAL: Use views over UDFs

```sql
-- SLOW: 8000+ BN API calls on a medium binary
SELECT func_start(from_addr), to_addr FROM xrefs WHERE is_code = 1;

-- FAST: Pure SQL, milliseconds
SELECT func_addr, callee_addr FROM callees;
```

The `xrefs` table already provides a pre-computed `from_func` column. Use
that when you need the caller function without an extra UDF call:

```sql
SELECT from_func, to_addr FROM xrefs WHERE is_code = 1;
```

## Quick patterns

### Functions ranked by caller count

```sql
WITH caller_counts AS (
    SELECT to_addr, COUNT(*) AS callers
    FROM xrefs
    WHERE is_code = 1
    GROUP BY to_addr
)
SELECT f.name, hex(f.addr) AS addr, c.callers
FROM funcs f
JOIN caller_counts c ON c.to_addr = f.addr
ORDER BY c.callers DESC
LIMIT 10;
```

### Who calls `malloc`?

```sql
SELECT DISTINCT func_name AS caller_name
FROM callees
WHERE callee_name = 'malloc';
```

### Functions called at most 10 times

```sql
WITH cnt AS (
    SELECT to_addr, COUNT(*) AS n
    FROM xrefs WHERE is_code = 1
    GROUP BY to_addr
)
SELECT f.name, COALESCE(c.n, 0) AS calls
FROM funcs f
LEFT JOIN cnt c ON c.to_addr = f.addr
WHERE COALESCE(c.n, 0) <= 10
ORDER BY calls DESC;
```

### Orphan functions (no callers)

```sql
WITH has_callers AS (
    SELECT DISTINCT to_addr FROM xrefs WHERE is_code = 1
)
SELECT f.name, hex(f.addr) AS addr
FROM funcs f
WHERE f.addr NOT IN (SELECT to_addr FROM has_callers);
```

### Import dependencies

```sql
SELECT module, COUNT(*) AS api_count
FROM imports
GROUP BY module
ORDER BY api_count DESC;
```

## Related skills

- `disassembly` for the underlying instruction stream
- `decompiler` for HLIL call sites via `hlil_calls`
- `data` for string cross-references via `string_refs`
