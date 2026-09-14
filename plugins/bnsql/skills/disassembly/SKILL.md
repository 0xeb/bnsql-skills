---
name: disassembly
description: "Query Binary Ninja disassembly: functions, segments, instructions, blocks. Use for code-level analysis and instruction inspection."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

# Disassembly

Query Binary Ninja's disassembly: functions, segments, basic blocks, and
per-instruction rows.

## Tables

| Table | Description | Required filter |
|-------|-------------|-----------------|
| `funcs` | All detected functions | none |
| `segments` | Memory segments (writable: INSERT/DELETE/UPDATE start_addr rebase, end_addr resize, perm) | none |
| `blocks` | Basic blocks inside functions | `func_addr = X` for perf |
| `cfg_edges` | Intra-function control-flow edges (`from_addr`, `to_addr`, `edge_type`) | `func_addr = X` for perf |
| `dominators` / `post_dominators` | Immediate dominator/post-dominator trees | `func_addr = X` |
| `loops` | Natural loops (`header_addr`, `latch_addr`, nesting depth) | `func_addr = X` |
| `switch_tables` | HLIL switch bounds and slot counts; physical/default table addresses are unavailable | `func_addr = X` for perf |
| `function_frames` | Stack-frame sizes and stack-base register | none |
| `data_items` | Defined data variables, target-endian scalar preview, section, initialization | none |
| `instructions` | One row per instruction | `func_addr = X` for perf |
| `instruction_operands` | One row per rendered instruction operand | `func_addr = X` for perf |
| `entries` | Entry points / exports | none |

## Quick patterns

### Top functions by size

```sql
SELECT hex(addr) AS addr, name, size
FROM funcs
ORDER BY size DESC
LIMIT 10;
```

### Segment layout

```sql
SELECT name, hex(start_addr) AS start, hex(end_addr) AS end,
       perm, class
FROM segments
ORDER BY start_addr;
```

### Build a memory map (e.g. for a raw firmware image)

```sql
-- Add an unbacked region, then rebase a segment to its physical base.
-- A segment's identity is (start_addr, end_addr, perm) only. Binary Ninja
-- segments have no stored name/class: `name` reads back as seg_<addr> and
-- `class` is derived from perm (CODE if executable, else DATA), so INSERT
-- takes just start_addr/end_addr/perm.
INSERT INTO segments(start_addr, end_addr, perm)
  VALUES (0x20000000, 0x20005000, 6);
UPDATE segments SET start_addr = 0x08000000 WHERE start_addr = 0x0;
```

### Basic-block CFG of one function

```sql
SELECT hex(start_addr) AS bb_start, hex(end_addr) AS bb_end
FROM blocks
WHERE func_addr = 0x401000
ORDER BY start_addr;
```

### Disassembly listing

```sql
-- Single-address view
SELECT disasm(0x401000);

-- Per-instruction rows inside a function (constrained!)
SELECT hex(addr) AS addr, mnemonic, operand0, operand1, operand2, disasm
FROM instructions
WHERE func_addr = 0x401000
ORDER BY addr;

-- Structured operands for the same listing
SELECT hex(addr), operand_index, text, type_name, value, size
FROM instruction_operands
WHERE func_addr = 0x401000
ORDER BY addr, operand_index;
```

### Control-flow structure

```sql
SELECT node_addr, idom_addr, depth
FROM dominators
WHERE func_addr = 0x401000
ORDER BY depth, node_addr;

SELECT header_addr, latch_addr, depth, block_count
FROM loops
WHERE func_addr = 0x401000;

SELECT instr_addr, min_case, max_case, case_count
FROM switch_tables
WHERE func_addr = 0x401000;
```

> **Column name:** the full disassembly text of an `instructions` row is the
> `disasm` column — `SELECT text FROM instructions` fails with
> "no such column: text".

## Performance

`instructions`, `instruction_operands`, `blocks`, CFG/tree/loop tables, and
`switch_tables` are high-cost when scanned unconstrained — they walk every
function in the database. Always pass `func_addr = X`.

## Related skills

- `xrefs` for call-graph and reference analysis (use the `callers`/`callees`
  views, not `func_start()`)
- `decompiler` for HLIL pseudocode
- `data` for `byte_search` binary pattern search (table-valued)

## Canonical reference

For exhaustive table column shapes and SQL function signatures, see
`prompts/bnsql_agent.md` in the bnsql repo. Use
`PRAGMA table_xinfo(<table>)` to confirm any column you're uncertain about.
