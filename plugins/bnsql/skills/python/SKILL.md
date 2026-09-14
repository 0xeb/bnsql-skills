---
name: python
description: "Execute Python inside Binary Ninja via bnsql. Use when SQL surfaces are insufficient and direct Binary Ninja API access is needed via Python snippets or scripts."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

# bnsql Python

Run Python against the live Binary Ninja session from SQL, for anything the SQL
surfaces don't cover (custom algorithms, BN APIs not exposed as tables, UI
automation).

## Functions

| Function | Description |
|----------|-------------|
| `bnsql_python(code[, sandbox])` | Execute a Python snippet; returns captured stdout as text |
| `bnsql_python_file(path[, sandbox])` | Execute a Python file; returns captured stdout as text |

## Runtime guard (off by default)

Python execution is **disabled by default** (arbitrary code exec). Enable it per
session:

```sql
UPDATE runtime_settings SET value='1' WHERE key='enable_python';
```

Bound a chatty/runaway snippet's captured output:

```sql
UPDATE runtime_settings SET value='65536' WHERE key='python_output_max';  -- cap stdout and stderr at 64 KiB each
UPDATE runtime_settings SET value='0' WHERE key='python_output_max';      -- unbounded (default)
```

## Availability — every runtime, headless included

`bnsql_python` runs **in-process** wherever bnsql runs: the Binary Ninja GUI
plugin **and** the headless CLI/`--http`/`--mcp` runtimes. In every case the live
`BinaryView` and the `binaryninja` API are loaded, so your Python sees the same
analysis the session holds. (Measured: `InitPlugins()` registers the `python3`
scripting provider headlessly; execution with a bound `BinaryView` works
end-to-end.)

One environment requirement: the process must hold a **single**
`binaryninjacore.dll` — the one in the Binary Ninja install directory. A copied
core DLL sitting next to the executable splits Binary Ninja's provider registry
(the exe binds the copy while BN's Python side binds the install-dir core), which
silently hides the provider. Remove any such copy and set `BN_INSTALL_DIR`; it is
never a license-tier problem, so do not advise an upgrade.

### Check before you rely on it

Two independent conditions must both hold, and `enable_python` alone is not enough:

```sql
SELECT value FROM runtime_settings WHERE key = 'enable_python';   -- the gate
```

`GET /status` reports `python_available` — whether a provider exists in that
process at all. `enable_python: true` with `python_available: false` means the
process is in the split-registry state above (or BN's python plugin failed to
load) — fix the environment. Read both rather than probing with a throwaway
snippet and parsing the error.

## Examples

```sql
UPDATE runtime_settings SET value='1' WHERE key='enable_python';

-- Snippet: the current BinaryView is available as `bv` (BN console magic).
SELECT bnsql_python('print(len(list(bv.functions)))');

-- Reach an API not exposed as a table.
SELECT bnsql_python('print([s.name for s in bv.sections.values()][:5])');

-- Run an existing script file.
SELECT bnsql_python_file('C:/scripts/triage.py');

-- Isolated, persistent namespace: state survives across calls with the same key.
SELECT bnsql_python('counter = globals().get("counter", 0) + 1; print(counter)', 'alpha');
```

## Sandbox behavior

Each `sandbox` key is an isolated, persistent Python namespace:
- Variables set under one key are not visible under another.
- The same key reuses its namespace across calls (state persists within the session).
- Without a key, code runs in the interpreter's global namespace.

## Error propagation

A Python exception is surfaced as a SQL error (the traceback text):

```text
SELECT bnsql_python('raise RuntimeError("boom")');  -- SQL error: ...RuntimeError: boom
```

## Execution model & limitations

Binary Ninja accepts or rejects the input synchronously, then runs accepted snippets
asynchronously while bnsql waits for completion:

- **Rejected, incomplete, or cancelled input fails immediately.**
- **Completion is explicit.** bnsql appends a private completion marker to the
  submitted input and reports success only when the marker arrives. A Python
  exception prevents the marker and surfaces the captured traceback as the SQL
  error. Writing to stderr without raising (for example,
  `sys.stderr.write(...)` or a warning) does not turn a completed snippet into a
  failure; the function still returns captured stdout.
- **~10s ceiling.** If the snippet is still running after ~10 seconds, the call returns
  an explicit timeout error and cancels it. If cancellation does not complete within
  ~1 second, bnsql stops and discards that interpreter so the next call cannot capture
  stale output. Keep SQL-driven snippets short; run long jobs outside this bridge.
- **The output cap is enforced while callbacks arrive**, independently for stdout and
  stderr, so a chatty snippet cannot first accumulate an unbounded in-memory string.

## When to use Python vs SQL

| Use case | Best tool | Why |
|----------|-----------|-----|
| Query / filter / aggregate / join | SQL | purpose-built (`funcs`, `xrefs`, `callees`, …) |
| Custom algorithms | Python | graph walks, bespoke pattern matching |
| BN APIs not exposed as tables | Python | reach anything on `bv` / the BN API |
| UI automation (navigate, views) | Python | `binaryninjaui` from the plugin |
| Reuse existing `.py` scripts | Python | run them as-is via `bnsql_python_file` |

## Related

- `connect` — runtime/PRAGMA surface, routing.
- `ui-context` — `get_ui_context_json()` also uses the same GUI Python bridge.
