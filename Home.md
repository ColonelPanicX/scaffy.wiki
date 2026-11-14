# scaffy

**scaffy** builds one self-contained `.collab/` directory in your project where you, your AI
agents and your working sessions hand off work without losing context.

> **Coming from 1.x?** Version 2.0.0 reorganizes `.collab/`. See
> [Upgrading from 1.x](Upgrading-from-1.x) before you run anything else.

---

## The pitch

You can build however you want. Scaffy doesn't change that.

But most projects end up with questions that are hard to answer: *Why did we make that decision?
What are we working on right now? Where were we headed?* The answers are scattered across chat
logs, notes, apps and memory. With AI agents it gets worse fast, because agents don't remember
anything between sessions.

Scaffy adds a thin layer of structure that answers those questions without getting in your way:

- A task board, so there's always a clear "what's next"
- A context file, so any agent gets up to speed in seconds
- A North Star, so agents know what matters and notice when work drifts
- Session summaries, so nothing falls through the cracks between chats
- Places for ideas, plans and unsorted files that aren't tasks yet
- A way for agents of different types to work together on one problem
- Issue, PR and git-process templates, already written

It's not a process framework or a compliance tool. It's closer to a well-organized project folder
with a few useful conventions baked in.

---

## Who it's for

- **Solo developers** who want to stop re-explaining their project to their agent every session
- **People using more than one agent** (Claude Code, Codex CLI, Gemini CLI) on the same project
- **Small teams** who need lightweight coordination without a full project-management stack
- **Anyone new to AI-assisted development** who wants a guided starting point
- **Regulated environments** that need auditability from the start

---

## What scaffy creates

```
.collab/
  collab-contract.md     rules your agent follows, including the session protocols
  kanban-board.md        the task board
  context.md             stable project facts
  north-star.md          where the project is headed
  project.yaml           machine-readable settings
  readme.md              a map of this directory
  prompts/               first-session prompt, agent profile, agent-instructions generator
  session-summaries/     one summary per session
  chat-logs/             full transcripts
  brainstorms/           ideas before they're tasks, and brainstorm session records
  project-plans/         long-form plans
  inbox/                 drop zone for unsorted files
  agent-bridge/          channels between agents of different types
  audit/                 reports, reviews, decision records
  playbooks/             coding, git guidelines, your governance mode, agent bridges
  templates/             summaries, brainstorms, plans, issues, PRs
  skills/                the scaffy skill for Claude, Codex and Gemini
```

Plus a `.gitignore`, an optional `LICENSE`, and optional issue and PR templates for GitHub,
GitLab or Azure DevOps.

→ [What scaffy creates](What-scaffy-creates) has a tour of every file.

---

## Quick start

**Install:**

```bash
pipx install scaffy-collab
```

Or download `scaffy.py` (any OS, Python 3.10+) or `scaffy.exe` (Windows, no Python) from the
[latest release](https://github.com/ColonelPanicX/scaffy/releases/latest).

**Scaffold a new project:**

```bash
scaffy --name my-project --path ~/code
```

**Add a workspace to an existing project:**

```bash
scaffy --path ~/code/my-existing-project
```

**Upgrade a workspace to the current version:**

```bash
scaffy --upgrade --dry-run --path ~/code/my-project
scaffy --upgrade --path ~/code/my-project
```

Then install the [agent skill](Agent-Skills) and run `/scaffy initialize`, or paste the
first-session prompt scaffy prints. → [Your first session](Your-first-session)

---

## Wiki contents

| Page | What's there |
|---|---|
| [Upgrading from 1.x](Upgrading-from-1.x) | Moving a 1.x workspace to the 2.0 layout, step by step |
| [What scaffy creates](What-scaffy-creates) | Plain-English tour of every file and directory |
| [Your first session](Your-first-session) | First agent session walkthrough, and why OPEN/SAVE/CLOSE SESSION matter |
| [Agent Skills](Agent-Skills) | The `/scaffy` skill for Claude Code, Gemini CLI and Codex CLI, and every command |
| [North Star](North-Star) | The one-page statement of direction, and the interview that drafts it |
| [Brainstorms and plans](Brainstorms-and-plans) | Brainstorms, facilitated brainstorm sessions, and project plans |
| [Inbox](Inbox) | The drop zone for files you haven't sorted yet |
| [Agent Bridge](Agent-Bridge) | Letting agents of different types work on one problem through shared files |
| [Governance modes](Governance-modes) | None, Lightweight, Standard, Strict: what they mean |
| [Platform templates](Platform-templates) | GitHub, GitLab, Azure DevOps: what gets generated |
| [CLI reference](CLI-reference) | Every flag, with examples |
| [scafrag](Scafrag) | Optional cross-project search companion |
| [Optional Enhancements](Optional-Enhancements) | Small recipes for power users |

---

## Requirements

- Python 3.10+ for `scaffy.py`
- No external dependencies, standard library only
- Windows: `scaffy.exe` needs no Python
