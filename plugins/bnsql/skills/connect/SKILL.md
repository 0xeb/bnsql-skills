---
name: connect
description: "Connect to Binary Ninja databases and bootstrap sessions. Use when starting analysis, routing to other skills, or setting up CLI/HTTP/MCP connections."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

## CLI Help (verbatim `bnsql --help`)

```
bnsql vX.Y.Z - SQL interface for Binary Ninja

Usage:
  bnsql <file>                                 Interactive mode
  bnsql <file> -c <query>                      Execute query and exit
  bnsql <file> -f <file.sql>                   Execute SQL file
  bnsql <file> --http [port]                   Start HTTP REST server (default: 8080)
  bnsql <file> --mcp [port]                    Start MCP server (default: 9998)

  <file> is a Binary Ninja database (.bndb) OR a raw binary
  (.exe/.dll/firmware/etc.). Raw binaries trigger fresh BN analysis;
  the resulting .bndb is auto-saved next to the source on clean exit.

Options:
  -s, --source <path>    Binary Ninja database (.bndb) OR raw binary
                         (.exe/.dll/firmware/etc.) — raw binaries trigger
                         fresh BN analysis (auto-saved next to source)
  -c, --command <sql>    SQL query to execute
  -f, --file <path>      SQL file to execute
  -i, --interactive      Interactive SQL mode (default)
  --http [port]          Start HTTP REST server (default: 8080)
  --mcp [port]           Start MCP server for Claude Desktop, etc. (default: 9998)
  --bind <addr>          Bind address for server (default: 127.0.0.1)
  --token <token>        Auth token for HTTP/MCP mode
  -q, --quiet            Suppress banner
  -h, --help             Show this help
  -v, --version          Show version

Examples:
  bnsql sample.bndb -c "SELECT name, size FROM funcs LIMIT 10"
  bnsql sample.bndb --http 8080
  bnsql sample.exe --http 8080       # raw PE: BN auto-analyzes, then serves SQL
  bnsql firmware.bin -c "SELECT COUNT(*) FROM funcs"
```

**Key takeaway:** `bnsql <file>` (and the equivalent `-s <file>`) accepts either
an existing Binary Ninja database **or** a raw binary. No manual
`binaryninja --headless` pre-step is needed — point `bnsql` straight at the
`.exe`/`.dll`/firmware/etc. and Binary Ninja creates the database on first
open. The resulting `.bndb` is auto-saved next to the source on clean exit.

---

## Additional Resources

- For CLI reference, REPL commands, server modes, and runtime controls: [references/cli-reference.md](references/cli-reference.md)
- For canonical schema catalog: [references/schema-catalog.md](references/schema-catalog.md)
- For HTTP server guide: [references/server-guide.md](references/server-guide.md)

---

## Quick Start CLI (Do This First)

Use these commands first to avoid guessing behavior or schema:

```bash
# Query a Binary Ninja database
bnsql sample.bndb -c "SELECT * FROM binary"
bnsql sample.bndb -c "SELECT * FROM binary; SELECT COUNT(*) FROM funcs;"

# Interactive REPL
bnsql sample.bndb

# Long-lived HTTP server for iterative analysis
bnsql sample.bndb --http 8080

# Raw binary (.exe/.dll/firmware/etc.) — BN auto-analyzes on first open
bnsql sample.exe --http 8080
bnsql sample.exe -c "SELECT * FROM binary"

# Query over HTTP
curl -X POST http://127.0.0.1:8080/query --data-binary "SELECT name, size FROM funcs LIMIT 5"
```

Critical guardrails:

- Always provide a file argument. The file can be either a Binary Ninja
  database (`.bndb`) **or** a raw binary (`.exe`, `.dll`, firmware blob, etc.)
  — raw binaries trigger fresh BN analysis and the resulting `.bndb` is
  auto-saved next to the source on clean exit. Do **not** pre-build a `.bndb`
  with `binaryninja --headless`; `bnsql raw.exe` does it in one shot.
- Database mutations (UPDATE/INSERT/DELETE, `set_name`, `set_comment`, type edits,
  bookmarks, pseudocode comments, patches) are applied in-memory only. Call
  `SELECT save();` to persist to
  disk before exiting. **This is the explicit-save model introduced in v0.0.9.**
- Discover schema before writing queries against unfamiliar surfaces:
  - REPL: `.schema <table>`
  - SQL: `PRAGMA table_xinfo(<table>);` (or `PRAGMA table_info(<table>);`)
- Start orientation with `SELECT * FROM binary;`.

---

## The GUI plugin (the only route to UI context)

Everything above is the CLI. One surface exists **only** inside a running Binary
Ninja GUI, because it needs a live UI:

- `get_ui_context_json()` — what the user is looking at (see the `look` skill)

`bnsql_python()` / `bnsql_python_file()` work in **every** runtime — headless
CLI/`--http`/`--mcp` and the GUI plugin alike (see the `python` skill). The GUI
plugin remains the route when you specifically want Python against the analyst's
live GUI session.

To reach them, the analyst starts the server from Binary Ninja's `Plugins → BNSQL`
menu, then you query it over HTTP exactly as you would a CLI server:

| Menu command | Effect |
|---|---|
| `Run SQL Query...` | one-off query in a dialog |
| `Show Tables` | list the surface |
| `Start HTTP Server...` | serves the current tab's file; prompts for `port` or `host:port` (empty: first free port from 8080) |
| `Start HTTP Servers for All Tabs` | one loopback server per open file, free ports picked automatically |
| `Stop HTTP Server` / `HTTP Server Status` | stop the current file's server / list every server with its port and file |

Each open file has its own server, so ask the analyst which port serves which
file (`HTTP Server Status` lists them). Closing a file's tab stops its server.

The prompt accepts a bare port (`8080` → loopback) or `host:port`
(`0.0.0.0:8080`, `192.168.1.50:8080`, `[::1]:8080`). **Binding off-loopback
prompts for an auth token** and, if left empty, requires confirming an
unauthenticated exposure — that endpoint can execute Python once `enable_python`
is on, so an open bind is remote code execution on the analyst's workstation. When
a token is set, send it as `Authorization: Bearer <token>` (or `X-XSQL-Token`).

Note the CLI **cannot attach** to a running GUI server — there is no `--url`
option. Use `curl` or any HTTP client against `/query`.

Check what a given endpoint supports before relying on it:

```sql
SELECT value FROM runtime_settings WHERE key = 'enable_python';  -- the gate
```

and `GET /status` reports `python_available` — whether a scripting provider exists
at all. The two are independent: `enable_python: true` with
`python_available: false` means the process environment is broken (typically a
copied `binaryninjacore.dll` beside the executable splitting the provider
registry — see the `python` skill), not that headless lacks Python.

---

## Schema Catalog (Canonical)

Canonical table/view formats live in `references/schema-catalog.md`.

- Source of truth for column shapes and owner skill mapping.
- Sourced from SQL metadata (`pragma_table_list` + `pragma_table_xinfo`).
- Use this before assuming column names for less-common surfaces.

Manual refresh:

1. `SELECT schema, name, type, ncol FROM pragma_table_list WHERE schema='main' ORDER BY type, name;`
2. `PRAGMA table_xinfo(<surface>);`

---

## Session Bootstrap Contract

Use this exact startup flow before deep analysis:

1. Connect to database (`bnsql <file>`, `--http`, or `--mcp`). The file can
   be an existing `.bndb` or a raw binary — never pre-build a `.bndb` with
   `binaryninja --headless`; let `bnsql raw.exe` do it.
2. Run orientation query:
   ```sql
   SELECT * FROM binary;
   ```
3. Validate key entities exist:
   ```sql
   SELECT COUNT(*) AS funcs FROM funcs;
   SELECT COUNT(*) AS xrefs FROM xrefs;
   SELECT COUNT(*) AS strings FROM strings;
   ```
4. Check the capabilities matrix to know what mutations are allowed:
   ```sql
   SELECT * FROM capabilities;
   ```
5. Introspect schema for target surfaces before authoring complex SQL:
   ```sql
   PRAGMA table_xinfo(funcs);
   PRAGMA table_xinfo(xrefs);
   ```
6. Route to a domain skill using the routing matrix below.

Never skip steps 2-5 when the user prompt is broad or ambiguous.

---

## Global Agent Contracts

These contracts apply across all bnsql skills and should be treated as one
shared agent behavior model.

### Read-First Contract

- Read current state first (`SELECT`) before writes (`INSERT`/`UPDATE`/`DELETE`).
- Confirm target precision using stable identifiers (`addr`, `func_addr`, `from_addr`, `to_addr`).

### Anti-Guessing Contract

- Do not assume columns/types for long-tail surfaces (`types`, `type_members`,
  `func_signatures`, `patches`, `capabilities`, `runtime_settings`).
- Introspect via `.schema` or `PRAGMA table_xinfo(...)` before issuing
  uncertain queries.

### Explicit-Save Contract (v0.0.9+)

- Mutations to `funcs`, `segments`, `names`, `comments`, `bookmarks`, `hlil_vars`,
  `pseudocode`, `types*`, `patches`, and the `set_name`/`set_comment` UDFs are
  **applied in-memory but not
  written to disk** until `SELECT save();` is called.
- Always pair a mutation with a `save()` when the user expects the change to
  survive after exit.
- A `hlil_vars` name/type rename/retype reflects in the **same session** (the
  write's commit flushes analysis once) — the next `SELECT` shows it with no
  `decompile(addr, ..., refresh=1)`; a batch rename in one `UPDATE` flushes once.
- **Raw-binary sessions do not persist reliably.** When connected to a raw
  binary (no `.bndb` backing), some writes apply lossily or not at all even
  after `save()` — the `.bndb`-backed session is the durable path. A successful
  mutation on a raw-binary session emits a warning steering you to a `.bndb`.
  For lossless, durable edits, open/save a `.bndb` (`SELECT save();` creates one
  next to the input) and re-run the edit there.

### Performance Contract

- Always constrain high-cost surfaces (`xrefs`, `instructions`, `pseudocode`,
  `hlil_vars`, `hlil_calls`) by key columns (`func_addr`).
- For decompiler surfaces, enforce `func_addr = X` unless explicitly asked for
  broad scans.
- Prefer the `callers` / `callees` pre-computed views over `func_start(addr)`
  / `func_at(addr)` UDFs in bulk xref queries — UDFs call the BN API once per
  row.

### Failure Recovery Contract

- On `no such table/column`: introspect schema and retry.
- On empty results: validate address range, then check `capabilities` for
  whether the surface is available in this binary view.
- On timeout: narrow scope, add constraints, paginate, or split the query.

### Output Contract

- **Selection** — decide *whether and how much* to surface from user intent.
  Answer questions directly ("biggest is `_main`, 2851 bytes"); show supporting
  rows only when they help the user verify; don't dump full tables unprompted;
  never surface data fetched only as an intermediate reasoning step.
- **Fidelity** — when you *do* present code/data, show the real artifact
  (decompilation, actual rows), never a paraphrase.
- **Mechanics** — the HTTP `/query` response is a JSON envelope
  (`{success, results:[{columns,rows,…}]}`). Consume it directly and render in
  your reply. Do **not** pipe responses through `python`/`jq` to pre-render a
  table — that discards the `success`/`elapsed_ms`/`error` fields and makes you
  reason over a lossy view. The CLI (`-c`/`-f`) already prints a table. Reserve
  `jq`/`python` for extracting a value to feed a later query. (For direct
  terminal/pipe use the server can emit `?format=text|csv|tsv`; as an agent,
  consume `json`.)

---

## Skill Routing Matrix (Intent → Skill)

Use this deterministic mapping for initial routing:

| User intent | Primary skill | Typical first query |
|-------------|---------------|---------------------|
| "what does this binary do?" / triage | `analysis` | `SELECT * FROM entries;` |
| disassembly, segments, instructions | `disassembly` | `SELECT * FROM funcs LIMIT 20;` |
| xrefs/callers/callees/import dependencies | `xrefs` | `SELECT * FROM callers WHERE callee_addr = ...;` |
| strings/bytes/pattern search (`byte_search`) | `data` | `SELECT * FROM strings LIMIT 20;` |
| decompile/pseudocode/hlil variables/calls | `decompiler` | `SELECT decompile(0x...);` |
| comments/renames/retyping/save | `annotations` | `SELECT ... FROM funcs WHERE addr = ...;` |
| type creation/struct/enum/member work | `types` | `SELECT * FROM types LIMIT 20;` |
| SQL function lookup/signature recall | `functions` | `SELECT name FROM pragma_function_list;` |
| runtime knobs / pragma surface / timeouts | `connect` | `SELECT key, value FROM runtime_settings;` |
| what's on screen / current view / selection ("here", "this") | `look` | `SELECT get_ui_context_json();` |
| run Python / custom algorithm / BN API not in a table | `python` | `SELECT bnsql_python('...');` |

When prompts span domains, execute in this order:

1. Orientation in `connect`
2. Primary domain skill
3. Adjacent skills for enrichment (e.g. `xrefs` + `decompiler` + `annotations`)

---

## binary

Database orientation surface for quick session metadata. `binary` is a
key/value (EAV) table — three columns `key`, `value`, `type` (`type ∈ {string,
hex, bool, int}`), one row per metadata item; the shape and canonical key names
are shared across the tool family, and the `summary` row is emitted first so
`SELECT * FROM binary` shows the digest up top. The keys are: `summary`,
`tool_name` (`bnsql`), `tool_version` (build version), `processor`, `filetype`,
`image_base`, `entry_point`, `min_addr`, `max_addr`, `is_64bit`, `bits`,
`endianness`, `filename`, `platform` (bnsql extra).
`min_addr` is the first valid/lowest mapped view address (`GetStart`), `max_addr`
the end virtual address (`GetEnd`), and `image_base` the image base of the main
input file (`GetImageBase`) — three distinct values (the image base is not the
min address and not the entry point). Use `SELECT value FROM binary WHERE key =
'entry_point'` to read a single field.

```sql
SELECT * FROM binary;
SELECT value FROM binary WHERE key = 'entry_point';
```

For canonical schema and owner mapping, see `references/schema-catalog.md`.

## runtime_settings

Live table of runtime knobs — columns `key`, `value`, `type`, `scope`,
`kind` (`value`/`action`) and `settable` (1 only when `UPDATE` is accepted), one
**live** row per runtime key. Its `value` column is **writable**: change a value
via `UPDATE runtime_settings SET value='<v>' WHERE key='<key>'` (INSERT/DELETE and
read-only keys are rejected with a capability-scoped error). The two timeout-stack
verbs stay pragmas (`PRAGMA bnsql.timeout_push = <ms>` /
`PRAGMA bnsql.timeout_pop`). Keys: `query_timeout_ms`, `queue_admission_timeout_ms`,
`max_queue`, `hints_enabled`, `enable_python`, `python_output_max`,
`timeout_stack_depth`, `max_timeout_stack_depth`, `timeout_push`, `timeout_pop`.

```sql
SELECT key, value, type, scope, kind, settable FROM runtime_settings;
UPDATE runtime_settings SET value='60000' WHERE key='query_timeout_ms';   -- then re-select to see it tracked
```

---

## What is Binary Ninja and Why SQL?

**Binary Ninja** is a modern reverse engineering platform. It analyzes
compiled binaries (executables, DLLs, firmware) and produces:

- **Disassembly** — Human-readable assembly code
- **Functions** — Detected code boundaries with names
- **Cross-references** — Who calls what, who references what data
- **Types** — Structures, enums, function prototypes
- **HLIL/MLIL** — High/Medium Level IL representations

**BNSQL** exposes all this analysis data through SQL virtual tables, enabling:

- Complex queries across multiple data types (JOINs)
- Aggregations and statistics (COUNT, GROUP BY)
- Pattern detection across the entire binary
- Scriptable analysis without writing plugins or Python scripts

---

## Core Concepts for Binary Analysis

### Addresses

Everything in a binary has an **address** — a memory location where code or
data lives. BNSQL exposes addresses as SQLite INTEGERs (signed 64-bit). Use
`hex(addr)` or `printf('0x%X', addr)` for display; both print the unsigned form.

```sql
SELECT hex(addr) AS addr, name FROM funcs WHERE size > 1000;
```

**High addresses (>= 2^63), e.g. kernel images at `0xFFFFF800...`:** SQL holds
them as negative INTEGERs, so `ORDER BY addr` lists them first. Write them as hex
literals (`0xFFFFF80000100000`) or the negative decimal, never as a decimal
>= 2^63 (SQLite makes that a REAL, which matches nothing). `addr >= <high hex>`
also includes every low address; the high half alone is
`addr BETWEEN <high hex> AND -1`. Details: the disassembly and data skills.

### Functions

Binary Ninja groups code into **functions** with:

- `addr` — Where the function begins
- `name` — Assigned or auto-generated name (e.g. `main`, `sub_401000`)
- `size` — Total bytes in the function

For single-address disassembly (code or data), prefer `disasm(addr)` over
function-scoped queries.

### Cross-References (xrefs)

Binary analysis is about understanding **relationships**:

- **Code xrefs** — Function calls, jumps between code
- **Data xrefs** — Code reading/writing data locations, or data referring to other data (pointers)
- `from_addr` → `to_addr` represents "address X references address Y"

Use table: `xrefs(from_addr, to_addr, type, is_code, from_func)`.

The `from_func` column is pre-computed (no UDF call per row) — use it for
bulk call-graph queries instead of `func_start(from_addr)`.

### Segments

Memory is divided into **segments** with different purposes. For a typical PE:

- `.text` — Executable code
- `.data` — Initialized global data
- `.rdata` — Read-only data (strings, constants)
- `.bss` — Uninitialized data

Use table: `segments`.

### Basic Blocks

Within a function, **basic blocks** are straight-line code sequences:

- No branches in the middle
- Single entry, single exit
- Useful for control flow analysis

Use table: `blocks(start_addr, end_addr, func_addr)`.

### Decompilation (HLIL)

Binary Ninja's **HLIL** (High Level IL) is the closest thing to C-like
pseudocode in BN:

- `pseudocode` table — full-function decompiled text
- `hlil_vars` — local variables detected by HLIL
- `hlil_calls` — call sites discovered in HLIL

Core decompiler surfaces:

- `decompile(addr)` — Returns the entire function as one text block.
  Use this first when the user asks to "decompile", "show pseudocode", or
  "explain function logic".
- `decompile(addr, limit)` — Limit-aware variant; useful when survey-decompiling
  many functions.
- `pseudocode` table — for line-level filtering by `func_addr` / `addr`.
- `hlil_vars` — local variable rename / type / comment updates.
- `hlil_calls` — call-site analysis.

---

## Performance Rules

### CRITICAL: Constraint Pushdown

Some tables have **optimized filters** that use efficient BN API:

| Table | Optimized Filter | Without Filter |
|-------|------------------|----------------|
| `instructions` | `func_addr = X` | O(all instructions) — SLOW |
| `blocks` | `func_addr = X` | O(all blocks) |
| `xrefs` | `to_addr = X` or `from_addr = X` | O(all xrefs) |
| `pseudocode` | `func_addr = X` | **Materializes ALL functions** |
| `hlil_vars` | `func_addr = X` | **Materializes ALL functions** |
| `hlil_calls` | `func_addr = X` *or* `LIMIT` | Lazy: `LIMIT`/bounded decompiles a few; full scan decompiles all |
| `_hlil_ast` | `func_addr = X` *or* `LIMIT` | Lazy (expert table); same as `hlil_calls` |

**Filter `pseudocode`/`hlil_vars` by `func_addr`** (they materialize the whole binary). `hlil_calls`/`_hlil_ast` stream lazily, so a bounded `LIMIT` is also cheap.

### Use Pre-computed Views, Not UDFs

```sql
-- SLOW: One BN API call per row (8000+ for medium binaries)
SELECT func_start(from_addr), to_addr FROM xrefs WHERE is_code = 1;

-- FAST: Pure SQL using pre-computed view
SELECT func_addr, callee_addr FROM callees;
```

The `callers` and `callees` views compute function boundaries once at startup,
not per row. Use them for any bulk call-graph analysis.

---

## Error Handling

- **No decompiler license:** Some HLIL surfaces (`pseudocode`, `hlil_vars`,
  `hlil_calls`) may be empty or unavailable depending on the BN tier. Check
  `capabilities`.
- **Unbounded decompiler scan:** `pseudocode`/`hlil_vars` decompile every
  function (slow — prefer `func_addr`). `hlil_calls`/`_hlil_ast` stream lazily,
  so an unbounded full scan is still heavy but a `LIMIT`/bounded query is cheap.
- **Invalid address:** Containing-function UDFs return NULL; use a scalar
  subquery when you need a nullable scalar result.
- **Forgot `save()`:** Mutations succeed but disappear on exit. Always pair a
  mutation with `SELECT save();` if persistence is required.
