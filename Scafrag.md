# scafrag

`scafrag.py` is an optional companion script for scaffy. If you use scaffy across multiple
projects, scafrag lets you search across all of them at once — finding past decisions, checking
cross-project status, or pulling full context for a project in a single command.

**Nothing in scaffy requires it.** It's there if you want it.

---

## How it works

scafrag walks a root directory looking for `.collab/project.yaml` files — the metadata marker
that scaffy writes into every project. Each workspace it finds becomes an indexed project.

The index is stored locally at `~/.scafrag/index.json`. Search is BM25-style keyword matching —
no external dependencies, no APIs, no embeddings. Fast enough for any realistic project count,
useful enough to surface the thing you half-remember from six months ago.

---

## Requirements

- Python 3.9+
- No external dependencies — stdlib only, same as `scaffy.py`

---

## Setup

### Windows

Download `scafrag.exe` from the [latest release](https://github.com/ColonelPanicX/scaffy/releases/latest).
No Python required — run it directly from Command Prompt or PowerShell:

```
scafrag.exe index --root C:\Users\you\code
scafrag.exe query "authentication"
```

### Mac / Linux

Download `scafrag.py` from the [latest release](https://github.com/ColonelPanicX/scaffy/releases/latest)
and place it wherever you keep `scaffy.py`.

**Optional — make it available everywhere:**

```bash
chmod +x /path/to/scafrag.py
ln -sf /path/to/scafrag.py ~/.local/bin/scafrag
```

---

## Commands

### `index`

Scans a root directory for scaffy workspaces and builds the local index.

```bash
scafrag index --root ~/code
```

- `--root PATH` — directory to scan (default: current directory)
- Outputs a list of discovered projects to stderr
- Index is saved to `~/.scafrag/index.json`

Run this whenever you add a new scaffy project, or after a project's content has changed significantly.

---

### `query`

Searches across all indexed projects using keyword scoring.

```bash
scafrag query "search terms"
scafrag query "search terms" --top 10
scafrag query "search terms" --format json
```

- `--top N` — number of results to return (default: 5)
- `--format text|json|markdown` — output format (default: text)

Results are ranked by relevance. Each result shows the project name, path, a relevance score,
and a snippet of the best-matching passage.

---

### `context`

Dumps the full context for a single project.

```bash
scafrag context my-project
scafrag context my-project --format markdown
```

- Partial name matching supported — `scafrag context unraid` resolves to `unraid-optimization`
- Shows metadata, kanban lane counts, and the full content of `context.md`, `kanban-board.md`,
  `agent-profile.md`, and session summaries (truncated in text mode; use `--format json` for complete output)

---

### `status`

Portfolio view — all indexed projects with kanban lane counts at a glance.

```bash
scafrag status
scafrag status --format markdown
```

Columns: Backlog / Todo / WIP / Blocked / Review / Done

---

### `projects`

Lists all indexed projects with path, governance mode, and last-indexed timestamp.

```bash
scafrag projects
scafrag projects --format json
```

---

## Output formats

All commands (except `index`) support `--format`:

| Flag | Use case |
|---|---|
| `text` (default) | Human-readable terminal output |
| `json` | Agent or script consumption |
| `markdown` | Paste into docs, wikis, or chat |

Output always goes to stdout. Pipe it wherever you want — including directly into an AI agent.

---

## Example queries

**Find past work on a specific topic:**
```bash
scafrag query "authentication middleware"
scafrag query "rate limiting"
scafrag query "database migration"
scafrag query "CI pipeline"
```

**Find blocked or at-risk work:**
```bash
scafrag query "blocked dependency"
scafrag query "waiting on"
scafrag query "deferred until"
```

**Find decisions and reasoning:**
```bash
scafrag query "decided to use"
scafrag query "we chose"
scafrag query "tradeoff"
```

**Find infrastructure and tooling:**
```bash
scafrag query "docker deployment"
scafrag query "AWS infrastructure"
scafrag query "terraform"
```

**Find work in a specific domain:**
```bash
scafrag query "compliance automation"
scafrag query "homelab unraid"
scafrag query "media pipeline"
```

**Portfolio and status checks:**
```bash
scafrag status                              # all projects, kanban summary
scafrag query "in progress" --top 10        # active work across all projects
scafrag query "released shipped deployed"   # recently completed deliverables
```

---

## Agent consumption

scafrag's JSON output is designed to be fed directly into an AI agent for cross-project
reasoning. For example, to give an agent a full portfolio briefing:

```bash
scafrag status --format json
scafrag query "blocked" --format json --top 10
scafrag context my-project --format json
```

scafrag has no opinion on which agent you use — it's plain stdout.
