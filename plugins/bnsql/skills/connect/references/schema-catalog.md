# Schema Catalog (bnsql)

Canonical column shapes and owner-skill mapping for bnsql virtual tables.

**Always confirm the live shape with `PRAGMA table_xinfo(<table>);`** before
authoring complex queries — the catalog reflects the source-of-truth at
authoring time but bnsql's surfaces evolve.

## How to refresh this catalog

```sql
SELECT schema, name, type, ncol
FROM pragma_table_list
WHERE schema = 'main'
ORDER BY type, name;

PRAGMA table_xinfo(<surface>);
```

## Owner-skill mapping

| Table / View | Primary skill | Notes |
|--------------|---------------|-------|
| `binary` | `connect` | Orientation surface; use first. Key/value: `(key, value, type)`, 14 fact rows (summary first; canonical family keys + `platform` extra) |
| `capabilities` | `connect` | Feature matrix — gate writes by checking this |
| `runtime_settings` | `connect` | Runtime knobs: `(key, value, type, scope, kind, settable)`, 10 live rows; `kind` is `value`/`action` and `settable` is 1 only when `UPDATE` is accepted (`WHERE settable = 1` lists the tunable keys); writable — UPDATE `value` (`UPDATE runtime_settings SET value=... WHERE key=...`). `timeout_push`/`timeout_pop` stay PRAGMAs |
| `funcs` | `disassembly` | Function table; writable for create/rename |
| `segments` | `disassembly` | Memory layout; writable — INSERT/DELETE + UPDATE start_addr (move)/end_addr (resize)/perm on user segments; DELETE/perm on memory-region rows act on the region; loader-defined rows: perm only (their own loader region); a region backing other rows too is refused |
| `blocks` | `disassembly` | Basic blocks; filter by `func_addr` |
| `cfg_edges` | `disassembly` | Intra-function control-flow edges (`func_addr`, `from_addr`, `to_addr`, `edge_type`); filter by `func_addr` |
| `switch_tables` | `disassembly` | Switch/case jump tables via HLIL (`func_addr`, `instr_addr`, `table_addr`, `min_case`, `max_case`, `case_count`, `default_addr`); read-only. `table_addr`/`default_addr` NULL (not exposed by BN) |
| `function_frames` | `disassembly` | Per-function stack frame via GetStackLayout (`func_addr`, `frame_size`, `arg_size`, `local_size`, `saved_reg_size`, `stack_base_reg`, `has_frame_pointer`); read-only, one row per function. `saved_reg_size`/`has_frame_pointer` NULL (not exposed by BN); `stack_base_reg` = arch SP (e.g. `rsp`) |
| `data_items` | `disassembly` | Defined data items via `GetDataVariables` (`addr`, `name`, `data_type`, `size`, `value_repr`, `segment_name`, `is_string`, `is_initialized`); read-only, full-scan. `name`/`data_type`/`value_repr` NULL when unknown; scalar `value_repr` follows the target endianness; `segment_name` is the containing section; `is_initialized` is 1 for loaded data (file bytes or a data memory region), 0 for BSS / unbacked bytes |
| `dominators` | `disassembly` | Dominator tree over CFG blocks via `xsql::graph` (`func_addr`, `node_addr`, `idom_addr` NULL at entry, `depth`, `is_entry`); read-only; filter by `func_addr` |
| `post_dominators` | `disassembly` | Post-dominator tree via `xsql::graph` (`func_addr`, `node_addr`, `ipdom_addr` NULL to exit, `depth`, `is_exit`); read-only; filter by `func_addr` |
| `loops` | `disassembly` | Natural loops via `xsql::graph` (`func_addr`, `header_addr`, `latch_addr`, `start_addr`, `end_addr`, `depth`, `loop_kind`, `block_count`); read-only; filter by `func_addr` |
| `instructions` | `disassembly` | Per-instruction rows; filter by `func_addr` |
| `instruction_operands` | `disassembly` | One row per decoded instruction operand; filter by `func_addr` or `addr` |
| `bytes` | `data` | Addressable bytes with hidden `start_addr` + `n` inputs for bounded reads |
| `byte_search` | `data` | Lazy FlexHex search over initialized mapped bytes; requires hidden `pattern`, with optional range/result bounds |
| `entries` | `analysis` | Entry points / exports |
| `imports` | `xrefs` | Import table |
| `names` | `annotations` | Global names; writable |
| `comments` | `annotations` | Comments; writable |
| `bookmarks` | `annotations` | User bookmarks via BN data Tags (`addr`, `type`, `category`, `comment`); writable — INSERT (`CreateUserDataTag`, default type `Bookmarks`) / UPDATE `comment` / DELETE. INSERT rejects nonempty `category` because BN has no category sub-level |
| `xrefs` | `xrefs` | `from_addr`, `to_addr`, `is_code`, `from_func` |
| `callers` | `xrefs` | Pre-computed view; prefer over `func_start()` UDF |
| `callees` | `xrefs` | Pre-computed view; same |
| `string_refs` | `data` | Strings + the functions that reference them |
| `strings` | `data` | All discovered strings |
| `pseudocode` | `decompiler` | HLIL decompiled text; filter by `func_addr` |
| `hlil_vars` | `decompiler` | HLIL local variables; writable |
| `hlil_calls` | `decompiler` | HLIL call sites |
| `mlil` | `decompiler` | BN IL (default MLIL-SSA; IR tier below HLIL): `func_addr`, `seq`, `addr`, `operation`, `op_name` (native name), `canonical_op` (cross-tool canonical P-code-style op), `size`, `operand_count`, `is_ssa`, `maturity`, `stage`; filter by `func_addr` (+ optional `maturity` — re-lifts at llil/llil_ssa/mlil/mlil_ssa/hlil/hlil_ssa) |
| `mlil_operands` | `decompiler` | 5-kind value operand rows: `func_addr`, `op_seq` (joins `mlil.seq`), `operand_index`, `role` (in\|out), `kind` (reg\|imm\|mem\|var\|result), `text`, `value` (NULL unless imm), `size`, `maturity`, `stage`; filter by `func_addr` (+`maturity`) |
| `ir_ops` | `decompiler` (view) | Canonical low-IR over `mlil`: `func_addr`, `seq`, `addr`, `op` (canonical or NULL), `native_op` (native name), `is_ssa` (maturity-dependent), `maturity`, `stage` (passthrough filters); filter by `func_addr` (+`maturity`) |
| `ir_operands` | `decompiler` (view) | Portable 8-column projection of `mlil_operands`, fixed to default `mlil_ssa`: `func_addr`, `op_seq`, `operand_index`, `role`, `kind` (5-kind or NULL), `text`, `value`, `size`; join to default-rung `ir_ops` on `func_addr` + `op_seq`. Use native `mlil_operands` with explicit `maturity` for alternate rungs |
| `ir_maturities` | `decompiler` (view) | BN IL ladder: `maturity`, `stage`, `ordinal`, `is_default`, `is_ssa` (6 rungs, `mlil_ssa` default, three `*_ssa`) |
| `ir_v_calls` / `ir_v_mem_writes` / `ir_v_mem_reads` / `ir_v_branches` / `ir_v_arith` | `decompiler` (views) | Portable low-IR semantic views over `mlil` (`func_addr`, `seq`, `addr`, `op`); MLIL-SSA is statement-level so `ir_v_arith` is sparse (arith nests in SET_VAR); filter by `func_addr` |
| `types` | `types` | All defined types; writable — INSERT (create by `kind`) / UPDATE `name` (rename) / DELETE |
| `type_members` | `types` | Struct/union member fields; writable — INSERT / UPDATE `member_name`,`member_type` / DELETE |
| `type_enum_values` | `types` | Enum members; writable — INSERT / UPDATE `value_name`,`value` / DELETE |
| `func_signatures` | `types` | Per-function parameter and return type info (read-only; edit via `funcs.prototype`) |
| `types_v_structs` | `types` | Convenience: structs only |
| `types_v_enums` | `types` | Convenience: enums only |
| `patches` | `annotations` | Byte patches; writable |
| `entities` | `analysis` | Unified discovery view (see column shape below) |

**Function (not a table):** `get_ui_context_json()` — owner skill `ui-context`.
Returns a JSON envelope of the live Binary Ninja GUI state (view kind **and IL
level**, cursor, function, segment, selection, highlight, plus a `panes[]` array
when the tab is split). Live only in the GUI plugin; the CLI / `--http` / `--mcp`
runtimes return a stable `{available:false}` envelope. **Binary Ninja does not
need to be the focused window** — when it is not, the capture reports
`capture.source: "all_contexts"` with the same live data. It is a read-only scalar
function, so it does **not** change the table/view/writable surface tally.

**Functions (not tables):** `bnsql_python(code[, sandbox])` /
`bnsql_python_file(path[, sandbox])` — owner skill `python`. Execute Python against
the live session in **every** runtime — headless CLI/`--http`/`--mcp` and the GUI
plugin alike (returns captured stdout). Gated OFF by default
(`UPDATE runtime_settings SET value='1' WHERE key='enable_python'`; cap output via
`UPDATE runtime_settings SET value='N' WHERE key='python_output_max'`). `/status`'s
`python_available` must be true; false means a broken environment (typically a
copied `binaryninjacore.dll` beside the executable — see the `python` skill). Not
part of the table/view/writable tally.

## `runtime_settings` columns

Live table of runtime knobs. One row per key with the **live** value; its `value`
column is **writable** — change a value via
`UPDATE runtime_settings SET value='<v>' WHERE key='<key>'`. (`timeout_push` /
`timeout_pop` remain PRAGMAs: `PRAGMA bnsql.timeout_push = <ms>` /
`PRAGMA bnsql.timeout_pop`.)

| Column | Type | Description |
|--------|------|-------------|
| `key` | TEXT | Runtime key |
| `value` | TEXT | Current live value, as text (writable) |
| `type` | TEXT | `int` or `bool` |
| `scope` | TEXT | `common` for shared settings, `bnsql` for `enable_python`/`python_output_max`, or `action` for dispatch-only verbs (`timeout_push`/`timeout_pop`) |

Keys (10): `query_timeout_ms`, `queue_admission_timeout_ms`, `max_queue`,
`hints_enabled`, `enable_python`, `python_output_max`, `timeout_stack_depth`,
`max_timeout_stack_depth`, `timeout_push`, `timeout_pop`.

## High-cost surfaces (require constraints)

Filter the following by `func_addr` (or equivalent) to avoid full scans /
decompiling every function:

- `instructions` — `func_addr = X`
- `pseudocode` — `func_addr = X`
- `hlil_vars` — `func_addr = X`
- `hlil_calls` — `func_addr = X`
- `xrefs` — `to_addr = X` or `from_addr = X`
- `blocks` — `func_addr = X`

## Discovery surface: `entities` view + `entities_search()` UDF

Unified discovery across functions, symbols, segments, imports, strings, and types.
Owner skill: `analysis`.

`entities` view columns:

| Column | Type | Description |
|--------|------|-------------|
| `name` | TEXT | Entity name |
| `kind` | TEXT | `function`, `symbol`, `segment`, `import`, `string`, or `type` |
| `addr` | INT | Address; `NULL` for `type` rows |
| `parent_name` | TEXT | Owning module for `import` rows (else empty) |
| `qualified_name` | TEXT | Fully-qualified name (e.g. `module!name` for imports) |
| `source` | TEXT | Origin surface (`analysis.functions`, `analysis.imports`, …) |

`entities_search(pattern[, limit][, offset])` — scalar UDF, arities 1/2/3. Case-insensitive
substring match over `name`/`parent_name`/`qualified_name`; returns a JSON array of objects
shaped like the `entities` view rows. `limit` defaults to 50 (max 500); `offset` defaults to
0. Prefer it over `SELECT … FROM entities WHERE name LIKE …` on large databases.

> **Heuristic, not row-identical.** The `entities` view and `entities_search()` UDF are two
> discovery surfaces over the *same six kinds*, but they read from *different sources*: the
> view unions the SQL tables/views (`funcs`, `names`, `segments`, `imports`, `strings`,
> `types`), while the UDF queries the live Binary Ninja API directly. As a result the two can
> differ for `symbol`/`import`/`string` kinds — e.g. the UDF truncates string
> content to 256 bytes. Function, segment, and type identities use the same canonical
> sources/naming in both surfaces. Treat the surfaces as discovery aids, not guaranteed
> row-for-row equivalents. For `type` rows both emit `addr` present with a **null value**
> (not an absent key).

## Surface tally

Canonical count of the bnsql SQL surface (regenerate from `sqlite_master` +
`capabilities` after any surface change — see "How to refresh this catalog"):

- **Tables: 35** — `binary`, `capabilities`, `runtime_settings`, `funcs`, `segments`,
  `blocks`, `cfg_edges`, `switch_tables`, `function_frames`, `data_items`, `dominators`, `post_dominators`, `loops`, `instructions`, `instruction_operands`, `bytes`, `entries`, `imports`, `names`,
  `comments`, `bookmarks`, `xrefs`, `strings`, `patches`, `pseudocode`, `hlil_vars`, `hlil_calls`,
  `mlil`, `mlil_operands`, `_hlil_ast` (advanced), `types`, `type_members`,
  `type_enum_values`, `func_signatures`, `byte_search`.
- **Byte-search details** — `byte_search` has the canonical cross-tool shape.
  It is a hidden-column table that takes both `FROM byte_search('48 8B ?? 00')`
  and `... WHERE pattern = '48 8B ?? 00'`; a bare scan errors (`matched_hex` is output,
  not input). Visible columns (canonical idasql order): `addr, matched_hex, matched_bytes,
  size`. Hidden inputs: `pattern` (required), `start_addr`, `end_addr`, `max_results`.
  FlexHex pattern syntax (`??` byte / `4?` nibble wildcards). Paired scalar
  `search_first(pattern)` returns the first match address (or NULL). It lazily scans
  initialized mapped bytes in bounded pages (no JSON, no `bv->Search`).
- **High addresses (>= 2^63).** Every `addr`-like column holds an address at or
  above `0x8000000000000000` as a negative INTEGER, and every table returns and
  orders such rows the way SQLite does: `ORDER BY addr` lists the high half first
  (`bytes` and `byte_search` walk their windows in that order). Write those
  addresses as hex literals or the negative decimal, never as a decimal >= 2^63 (a
  REAL that matches nothing). `addr >= <high hex>` also includes the low half; the
  high half alone is `addr BETWEEN <high hex> AND -1`. `byte_search`'s hidden
  `start_addr` / `end_addr` are unsigned bounds on where a match starts. `segments`
  bounds are unsigned; the highest `end_addr` is `-1` (`0xFFFFFFFFFFFFFFFF`, Binary
  Ninja's top: a segment cannot reach 2^64). The disassembly and data skills carry
  the examples.
- **Views: 30** — 22 public: `callers`, `callees`, `function_chunks`, `string_refs`,
  `entities`, `disasm_calls`, `hlil_v_calls`, `hlil_v_loops`, `hlil_v_ifs`,
  `hlil_v_comparisons`, `hlil_v_assignments`, `hlil_v_returns`, `types_v_structs`,
  `types_v_enums`, `ir_ops`, `ir_operands`, `ir_maturities`, `ir_v_calls`,
  `ir_v_mem_writes`, `ir_v_mem_reads`, `ir_v_branches`, `ir_v_arith`; plus 8
  internal `_hlil_ast_*` AST-helper views (`_hlil_ast_loops`,
  `_hlil_ast_ifs`, `_hlil_ast_comparisons`, `_hlil_ast_assignments`, `_hlil_ast_returns`,
  `_hlil_ast_derefs`, `_hlil_ast_constants`, `_hlil_ast_vars`).
- **Writable (capability-gated): 12** — `funcs` (INSERT / DELETE / UPDATE
  `name`/`prototype`/`comment`),
  `segments` (INSERT / DELETE / UPDATE `start_addr` move, `end_addr` resize, `perm` on user
  segments; DELETE removes a memory region and `perm` sets its flags, its bounds are refused;
  a loader-defined row takes `perm` only; a region backing other rows too and overlaps are
  refused),
  `names` (INSERT / UPDATE `name` / DELETE), `comments` (INSERT / UPDATE / DELETE), `bookmarks`
  (INSERT / UPDATE `comment` / DELETE), `patches`
  (INSERT / UPDATE `patched_byte` / DELETE), `hlil_vars` (UPDATE `name`/`type`/`comment`,
  DELETE-clear), `pseudocode` (UPDATE `comment`, DELETE-clear), `types` (INSERT create
  by `kind` / UPDATE `name` / DELETE), `type_members` (INSERT / UPDATE `member_name`,
  `member_type` / DELETE), `type_enum_values` (INSERT / UPDATE `value_name`,`value` /
  DELETE), `runtime_settings` (UPDATE `value` — change a runtime knob via
  `UPDATE runtime_settings SET value=... WHERE key=...`; INSERT/DELETE and read-only
  keys are rejected). Gate every write by checking the matching `mutation.*` key in the
  `capabilities` table first. Read-only tables carry explicit negative rows
  (e.g. `mutation.binary.write = false`, `mutation.instructions.write = false`) so you
  can gate up-front; a write to one fails with a capability-scoped error, and even a
  0-row DELETE/UPDATE is denied (no silent success).
- **Pushdown filters (direct-source `filter_eq`/`filter_eq_text`): 22** — `instructions.func_addr`,
  `instruction_operands.func_addr`, `blocks.func_addr`, `cfg_edges.func_addr`,
  `switch_tables.func_addr`,
  `dominators.func_addr`, `post_dominators.func_addr`, `loops.func_addr`, `funcs.addr`,
  `func_signatures.func_addr`, `pseudocode.func_addr`, `hlil_vars.func_addr`,
  `hlil_calls.func_addr`, `hlil_calls.callee_addr`, `_hlil_ast.func_addr`,
  `strings.addr`, `comments.addr`, `names.addr`, `xrefs.to_addr`, `xrefs.from_addr`,
  plus two text filters (`filter_eq_text`) `types.name`, `type_members.type_name`.
- **Multi-constraint pushdowns (`constraint_filter`): 2** — `mlil` and `mlil_operands`
  each push `func_addr` + `maturity` (the 6-form IL ladder) down to one BN IL materialization.
- **Discovery** — the `entities` view + `entities_search()` UDF (arities 1/2/3),
  documented above.
