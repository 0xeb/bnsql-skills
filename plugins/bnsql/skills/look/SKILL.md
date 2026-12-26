---
name: look
description: "Look at what the user sees in the Binary Ninja GUI: the current view, function, address and selection. Use when the user says here, this, what am I looking at, what's selected or what's on my screen in BN. Not for searching the database."
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
---

# Look

Answer "what am I looking at / where is my cursor / what's selected" for a live
Binary Ninja **GUI** session, by capturing the current UI state as a JSON envelope.

## Primary query

```sql
SELECT get_ui_context_json();
```

One 0-arg scalar function; returns a JSON string. No table.

## Trigger patterns

Call it first whenever the user's request is anchored to the live GUI rather than a
fixed address:

- "what am I looking at?" / "what's on screen?" / "what view is this?"
- "what's selected?" / "look at what I'm doing"
- "the current function" / "here" / "this" / "that" / "where I am"

Then use the returned `addr` / function to drive the follow-up query (decompile,
xrefs, disassembly, …).

## Availability (important)

`get_ui_context_json()` is registered in **every** bnsql runtime, but only returns
live data inside the **GUI plugin**, where it snapshots Binary Ninja's `UIContext`
(via BN's bundled Python `binaryninjaui`). Everywhere else it returns a stable
*unavailable* envelope — it never throws and never returns NULL.

- **GUI plugin** → `available: true`, live view/cursor/selection.
- **CLI / `--http` / `--mcp` / headless** → `available: false`,
  `capture.source: "cli"`. There is no GUI to read.

`capture.source` says which path produced the answer:

| `source` | meaning |
|---|---|
| `plugin` | Binary Ninja was the focused window |
| `all_contexts` | BN was **not** focused; read from the open context instead. `capture.context_count` says how many windows were open, so you can tell whether picking one was unambiguous |
| `no_ui_context` | no open window at all |
| `no_view` | a window exists but has no current view |
| `cli` | not the GUI plugin — nothing to read |

**A non-focused Binary Ninja is normal, not an error.** Whoever asks "what is the
user looking at" — a terminal, an MCP client, an agent — holds focus at the moment
it asks, so BN usually does not. `all_contexts` is the ordinary path for remote
callers and its data is exactly as live as `plugin`.

When `available` is false, **fall back to SQL orientation** instead of guessing:
`SELECT * FROM binary;` (file/arch/entry point), `SELECT * FROM entries;`,
`SELECT * FROM segments;`.

## Envelope shape

```jsonc
{
  "available": true,
  "capture":   { "source": "plugin", "fresh": true, "error": null },
  "view":      { "type": "Linear:PE",              // view kind — Linear:PE / Graph:PE
                 "name": "prog.bndb",              // the open file
                 "il":   "HighLevelILFunctionGraph" },
  "code_context": {
    "has_address": true,
    "addr": "0x140001000",
    "function": { "name": "main", "start": "0x140001000", "end": "0x140001234" },
    "segment":  { "start": "0x140001000", "end": "0x140003000" },
    "section":  { "name": ".text", "start": "0x140001000", "end": "0x140003000" }
  },
  "selection": { "start": "0x140001010", "end": "0x140001020" },
  "highlight": { "valid": true, "addr": "0x140001010", "text": "rax" },
  "panes": [                                        // present when the tab is split
    { "is_current": false, "type": "Linear:PE", "il": "NormalFunctionGraph",
      "addr": "0x1400019c0", "selection": { "start": "0x1400019c0", "end": "0x1400019c4" } },
    { "is_current": true,  "type": "Linear:PE", "il": "LowLevelILFunctionGraph",
      "addr": "0x14002333a", "selection": { "start": "0x140023308", "end": "0x140023341" } }
  ]
}
```

Fields degrade gracefully: any piece BN can't supply is omitted or null, and
`code_context.has_address` tells you whether a real address anchor exists (a
chooser/type view may not have one).

### `view.type` and `view.il` are orthogonal — read both

`type` is the view kind (`Linear:PE`, `Graph:PE`); `il` is the IL level
(`NormalFunctionGraph` = disassembly, `MediumLevelILFunctionGraph`,
`HighLevelILFunctionGraph`, …). Switching the IL dropdown does **not** change
`type`, and switching Linear↔Graph does **not** change `il`. Reading only `type`
cannot tell HLIL from disassembly — if the user says "this line", the IL level
decides what they are pointing at.

### `panes[]` — a split tab shows two locations at once

A `UIContext` is a **window**, not a pane, so a split view still reports one
context. `panes[]` lists every frame with exactly one `is_current: true`; the
top-level `code_context` / `selection` / `highlight` always describe that current
pane. When the user is comparing two places side by side, the other pane is in
`panes[]` and is frequently the thing they mean by "the other one".

### `highlight.addr` is the token's REFERENT, not the cursor

Clicking `data_140034260` inside a function reports the **data** address, not the
instruction you clicked on. The two coincide only when a symbol is clicked at its
own definition. Use `code_context.addr` for "where the cursor is" and
`highlight.addr` for "what the token points at".

Related trap: the UI's token text (e.g. `data_140034260`) is a **synthesized
display name**. `data_items.name` holds only user-assigned names and is empty for
auto-named data, so joining `highlight.text` against `data_items.name` finds
nothing. Join on the **address** instead.

And when you follow a highlighted token into `data_items`, an *undefined* variable
reports `data_type: "void"` with `size: 0` — Binary Ninja's own width for an
untyped variable, not a bnsql defect. `addr .. addr + size` is therefore an empty
range for those rows; filter `size > 0` before doing range arithmetic.

## Response template

When you capture context, orient the user before answering:

1. **What you're viewing** — the view type + current function (if any).
2. **What's selected** — the selection range or highlighted token, if present.
3. **Suggested next query** — the concrete SQL you'll run against `addr`.

## Examples

- *"decompile what I'm looking at"* →
  `SELECT get_ui_context_json();` → read `code_context.addr` →
  `SELECT decompile(<addr>);`
- *"who calls this function?"* → capture → `code_context.function.start` →
  `SELECT * FROM callers WHERE callee_addr = <start>;`
- *"what's this selection?"* → capture → `selection.start/end` →
  `SELECT * FROM instructions WHERE addr BETWEEN <start> AND <end>;`
- Running under `--http`/CLI and `available:false` → say so plainly and orient via
  `SELECT * FROM binary;` rather than inventing a "current" address.

## Guardrails

- Never fabricate a "current" address when `available` is false — fall back to SQL
  orientation and tell the user the GUI context isn't reachable from this runtime.
- Treat the capture as a **snapshot**; re-query if the user has since moved.
- `selection` / `highlight` are GUI-only refinements; core fields
  (view, addr, function, segment) are the reliable anchor.

## Related

- `decompiler` — decompile the captured address.
- `xrefs` — callers/callees from the captured function.
- `disassembly` — instructions over the captured selection.
- `connect` — runtime/routing; the canonical surface tally.
