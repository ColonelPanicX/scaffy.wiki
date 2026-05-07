# scaffy

**scaffy** bootstraps a `.collab/` collaboration workspace into any new or existing project — giving you and your AI agents a shared, structured memory from day one.

---

## The pitch

You can build however you want. Scaffy doesn't change that.

But here's the thing: most projects, at some point, end up with questions that are hard to answer — *Why did we make that decision? What are we working on right now? Who was doing what?* — and the answers are scattered across chat logs, notes, apps, and memory. When you're working with AI agents, that problem gets worse fast, because agents don't remember anything between sessions.

Scaffy adds a thin layer of structure that answers those questions without getting in your way:

- A place for tasks (so there's always a clear "what's next")
- A place for context (so any agent can get up to speed in seconds)
- A place for session logs (so nothing falls through the cracks)
- A place for ideas that aren't ready to be tasks yet
- Templates for issues, PRs, and code review — already written

It's not a process framework. It's not a compliance tool. It's closer to a well-organized project folder with a few useful conventions baked in.

> *"You can still build your apps however you want — but what if we added just a touch of structure? Might be better in the long run."*

---

## Who it's for

- **Solo developers** who want to stop re-explaining their project to their AI agent every session
- **Small teams** who need lightweight coordination without standing up a full project management stack
- **Anyone new to AI-assisted development** who wants a guided starting point
- **Enterprise/gov developers** who work in regulated environments and need auditability baked in from the start

---

## What scaffy creates

A single command generates a ready-to-use `.collab/` workspace:

```
.collab/
  collab-contract.md        ← rules your agent follows
  kanban-board.md           ← your task board
  context.md                ← stable project facts
  project.yaml              ← machine-readable metadata
  prompts/                  ← initial prompt, agent profile, agent-md generator
  brainstorms/              ← ideas before they're tasks
  session-summaries/        ← logged work history
  supporting-artifacts/     ← diagrams, specs, research docs
  audit/                    ← audit trail
  guides/                   ← git guidelines reference doc
  playbooks/                ← coding standards + per-mode git governance playbooks
  playbooks/templates/      ← issue and PR fill-in-the-blank templates
```

Plus, optionally: `.gitignore`, `LICENSE`, and platform-specific issue and PR templates for GitHub, GitLab, or Azure DevOps.

→ [What scaffy creates](What-scaffy-creates) — detailed tour of every file

---

## Quick start

**Install** (symlink for global access):

```bash
ln -s /path/to/scaffy.py ~/.local/bin/scaffy
chmod +x ~/.local/bin/scaffy
```

Or on Windows, use the standalone `scaffy.exe` from the [latest release](https://github.com/ColonelPanicX/scaffy/releases/latest).

**Scaffold a new project:**

```bash
scaffy --name my-project --path ~/code
```

**Scaffold into an existing project:**

```bash
cd ~/code/my-existing-project
scaffy --path .
```

**Upgrade an existing scaffold to the latest templates:**

```bash
scaffy --upgrade --path ~/code/my-project
```

---

## Wiki contents

| Page | What's there |
|---|---|
| [What scaffy creates](What-scaffy-creates) | Plain-English tour of every file and directory |
| [Governance modes](Governance-modes) | None, Lightweight, Standard, Strict — what they actually mean |
| [Your first session](Your-first-session) | First AI agent session walkthrough + why OPEN/SAVE/CLOSE SESSION matters |
| [Platform templates](Platform-templates) | GitHub, GitLab, Azure DevOps — what gets generated and how to use it |
| [CLI reference](CLI-reference) | All flags, all options, with examples |
| [scafrag](Scafrag) | Optional cross-project search companion — setup, commands, and example queries |
| [Agent Skills](Agent-Skills) | Installable `/scaffy` skills for Claude Code, Gemini CLI, and Codex CLI |
| [Optional Enhancements](Optional-Enhancements) | Recipes for power-user additions — chat log export, custom protocols, and more |

---

## Requirements

- Python 3.9+ (for the `.py` script)
- No external dependencies — stdlib only
- Windows users: use `scaffy.exe`, no Python required
