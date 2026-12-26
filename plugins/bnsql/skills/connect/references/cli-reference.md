# CLI Reference

Command-line interface, REPL commands, server modes, runtime controls, database
modification, hex formatting.

---

## Command-Line Interface

BNSQL provides SQL access to Binary Ninja databases via command line or as a
server.

### Binary Provenance

When validating behavior that must match the live Binary Ninja plugin session,
use SDK-path binaries:

- CLI: `bnsql.exe` on `PATH` (or copied alongside `binaryninja.exe`)
- Plugin: `bnsql_plugin.dll` inside Binary Ninja's plugin directory

Set `BN_INSTALL_DIR` so the CLI's delay-loaded BN DLLs resolve.

### Invocation Modes

**0. Fresh Analysis from Raw Binary**

`bnsql <file>` (and the equivalent `-s <file>`) accepts either an existing
Binary Ninja database **or** a raw binary. When the path does not end in
`.bndb`, bnsql calls Binary Ninja to analyze it from scratch. The resulting
`.bndb` is auto-saved next to the source on clean exit. If a sibling `.bndb`
already exists, that's loaded instead.

```bash
bnsql sample.exe --http 8080
bnsql sample.dll -c "SELECT * FROM binary"
bnsql firmware.bin
```

No manual `binaryninja --headless` pre-step is required.

**1. Query or Script (Local)**

```bash
bnsql sample.bndb -c "SELECT * FROM funcs LIMIT 10"
bnsql sample.bndb -c "SELECT * FROM binary; SELECT COUNT(*) FROM funcs;"
```

**2. SQL File Execution**

```bash
bnsql sample.bndb -f analysis.sql
```

**3. Interactive REPL**

```bash
bnsql sample.bndb
```

**4. HTTP Server Mode**

```bash
bnsql sample.bndb --http 8080
# Then query via: curl -X POST http://localhost:8080/query --data-binary "SELECT * FROM funcs"
```

**5. MCP Server Mode (for Claude Desktop and other MCP clients)**

```bash
bnsql sample.bndb --mcp 9998
```

### CLI Options

| Option | Description |
|--------|-------------|
| `-s, --source <path>` | Binary Ninja database (`.bndb`) **or** raw binary (`.exe`/`.dll`/firmware/etc.) — raw binaries trigger fresh BN analysis (auto-saved next to source) |
| `-c, --command <sql>` | Execute SQL query or semicolon-separated script |
| `-f, --file <path>` | Execute SQL from file |
| `-i, --interactive` | Interactive REPL mode (default) |
| `--http [port]` | Start HTTP REST server (default port: 8080) |
| `--mcp [port]` | Start MCP server (default port: 9998) |
| `--bind <addr>` | Bind address for HTTP/MCP server (default: 127.0.0.1) |
| `--token <token>` | Auth token for HTTP/MCP mode |
| `-q, --quiet` | Suppress banner |
| `--log-file <path>` | Write Binary Ninja log output (Info+) to a file; opened once, closed on exit. On Windows a live `tail` may be blocked while a server runs — use `--verbose` for a live view |
| `-V, --verbose` | Raise log level to Debug and echo Binary Ninja logs to stdout |
| `-h, --help` | Show help |
| `-v, --version` | Show version |

There is **no `--url` option** — the CLI always opens a file locally and cannot
attach to an already-running server (the GUI plugin's, or another CLI's). Talk to
a running server with `curl` or any HTTP client against `/query`.

### GUI plugin equivalent (`Plugins → BNSQL`)

`Start HTTP Server...` serves the file open in the current tab and prompts for
`port` **or** `host:port`, mirroring `--http` plus `--bind`:

| Entry | Binds |
|---|---|
| *(empty)* | `127.0.0.1`, first free port from `8080` |
| `8080` | `127.0.0.1:8080` |
| `0` | `127.0.0.1`, random port |
| `0.0.0.0:8080` | all interfaces |
| `192.168.1.50:8080` | one interface |
| `[::1]:8080` | IPv6 literal |

Each open file gets its own server and port; `Start HTTP Servers for All Tabs`
serves every open file on loopback at once. A server always serves the file's
analysis view, even when its tab shows Raw, and stops when the file's tab is
closed. The servers share one set of runtime settings and run one statement at a
time between them.

Binding off-loopback prompts for an auth token (`--token` equivalent) and requires
confirmation if left empty. Send it as `Authorization: Bearer <token>` or
`X-XSQL-Token: <token>`. Without a valid token every request is `401`, including
`/status`.

**A successful off-loopback bind can still be unreachable, and that is usually the
host firewall rather than bnsql.** Verified on Windows: the server listens on
`0.0.0.0` (confirm with `Get-NetTCPConnection -LocalPort <port> -State Listen`;
`LocalAddress` must read `0.0.0.0`, not `127.0.0.1`), yet inbound connections are
dropped until a rule exists for the host process. Check the listening address
first — if it is `0.0.0.0`, the bind worked and the block is network-level, so add
a firewall rule instead of debugging the tool.

### REPL Commands

| Command | Description |
|---------|-------------|
| `.tables` | List all virtual tables |
| `.schema [table]` | Show table schema |
| `.info` | Show database metadata |
| `.clear` / `.reset` | Clear/reset session |
| `.quit` / `.exit` | Exit REPL |
| `.help` | Show available commands |
| `.http start` | Start HTTP server on random port |
| `.http stop` | Stop HTTP server |
| `.http` | Show HTTP server status (start if not running) |

### Performance Strategy

Opening a database has startup overhead (Binary Ninja initialization, analysis
wait for raw binaries). For one small query, use `-c`. For iterative work,
keep one long-lived session (interactive REPL, `--http`, or `--mcp`) and run
many queries against it.

**One-shot:**

```bash
bnsql sample.bndb -c "SELECT COUNT(*) FROM funcs"
```

**Iterative exploration:** Start a server once, then query repeatedly over
HTTP. Each HTTP `/query` body may also be a semicolon-separated script.

```bash
# Terminal 1: open once
bnsql sample.bndb --http 8080

# Terminal 2: query many times, no startup cost
curl -X POST http://localhost:8080/query --data-binary "SELECT * FROM funcs LIMIT 5"
curl -X POST http://localhost:8080/query --data-binary "SELECT * FROM strings WHERE content LIKE '%error%'"
```

---

## Runtime Controls (SQL)

`bnsql` exposes runtime settings through the writable `runtime_settings` table:

```sql
SELECT value FROM runtime_settings WHERE key='query_timeout_ms';         -- get
UPDATE runtime_settings SET value='60000' WHERE key='query_timeout_ms';  -- set (0 disables)
UPDATE runtime_settings SET value='1' WHERE key='hints_enabled';         -- 1/0
```

The full runtime surface is enumerated by the `runtime_settings`
table — columns `(key TEXT, value TEXT, type TEXT, scope TEXT)`, one live row per
key. Change values via `UPDATE runtime_settings SET value=... WHERE key=...`;
`timeout_push`/`timeout_pop` remain PRAGMAs (`PRAGMA bnsql.timeout_push = <ms>` /
`PRAGMA bnsql.timeout_pop`):

```sql
SELECT key, value, type, scope, kind, settable FROM runtime_settings;
```

The `capabilities` table exposes the runtime feature matrix — which mutations
and features are available in the current binary view:

```sql
SELECT * FROM capabilities;
```

---

## Database Modification (Explicit-Save Model, v0.0.9+)

BNSQL opens the database read-mostly. Mutations are applied in-memory and
must be explicitly saved with `SELECT save();`. If you exit without saving,
the edits are lost. The HTTP and MCP servers follow the same model.

Quick capability matrix (verify against the live `capabilities` table for
your version):

| Surface | INSERT | UPDATE | DELETE |
|---------|--------|--------|--------|
| `funcs` | Yes (creates function via BN API) | `name`, `prototype`, `comment` | Yes |
| `segments` | Yes | `start_addr`, `end_addr`, `perm` (memory-region and loader-defined rows: `perm` only) | Yes (a region row removes the region; loader-defined rows: refused) |
| `names` | Yes | `name` | Yes |
| `comments` | Yes | `comment` | Yes |
| `bookmarks` | Yes | `comment` | Yes |
| `pseudocode` | — | `comment` | Yes (clears comment) |
| `hlil_vars` | — | `name`, `type`, `comment` | Yes (clears override) |
| `types`, `type_members`, `type_enum_values` | Yes | Yes | Yes |
| `patches` | Yes | Yes | Yes |
| `runtime_settings` | — | `value` | — |

After any of these mutations, run:

```sql
SELECT save();
```

---

## Hex Address Formatting

BN uses integer addresses. For display, use `printf()` or `hex()`:

```sql
-- 32-bit format
SELECT printf('0x%08X', addr) AS addr FROM funcs;

-- 64-bit format
SELECT printf('0x%016llX', addr) AS addr FROM funcs;

-- Auto-width via hex() UDF
SELECT hex(addr) AS addr FROM funcs;
```

---

## Server Modes

BNSQL supports HTTP-based server modes: **HTTP REST** and **MCP** (Model
Context Protocol).

### HTTP REST Server (Recommended)

Standard REST API for curl, Python, or any HTTP client.

```bash
bnsql sample.bndb --http              # default port 8080
bnsql sample.bndb --http 9000         # custom port
bnsql sample.bndb --http --token X    # with auth
```

```bash
curl -X POST http://localhost:8080/query --data-binary "SELECT name, size FROM funcs LIMIT 5"
```

For endpoints, Python automation patterns, response format, and compatibility
notes, see `server-guide.md`.

### MCP Server

For Claude Desktop and other MCP-aware clients:

```bash
bnsql sample.bndb --mcp 9998
```
