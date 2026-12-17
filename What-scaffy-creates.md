# What scaffy creates

When you run scaffy on a project, it generates a `.collab/` directory and a few root-level files.
Here's what each one does and why it's there.

> Upgrading a 1.x workspace? The layout changed in 2.0.0. See [Upgrading from 1.x](Upgrading-from-1.x).

---

## The `.collab/` directory

`.collab/` is your project's shared workspace: where you and your AI agents coordinate, next to
the codebase rather than in it. Everything in it is plain Markdown or YAML, readable by people
first and agents second.

```
.collab/
  collab-contract.md
  kanban-board.md
  context.md
  north-star.md
  project.yaml
  readme.md
  prompts/
  session-summaries/
  chat-logs/
  brainstorms/
  project-plans/
  inbox/
  agent-bridge/
  audit/
  playbooks/
  templates/
  skills/
```

> **Note:** `.collab/` is gitignored by default, as are the agent instruction files (see
> [`.gitignore`](#gitignore)). Session logs, board state and half-formed ideas
> are working material. They're useful during active work, but you don't want them in your repo
> history or in code review.

---

### `collab-contract.md`

**What it is:** The rules your AI agent follows.

This is the most important file in the workspace. It defines the session trigger phrases
(`OPEN SESSION`, `SAVE SESSION`, `CLOSE SESSION`, `SAVE CHAT`), what the agent does for each, and
the guardrails: no destructive commands without approval, ideas don't become tasks without sign-off,
how to treat the North Star, the inbox and agent bridges.

When the agent reads it on the first session, typing `OPEN SESSION` stops being just a phrase and
becomes a trigger for a specific, repeatable procedure. Think of it as the standing operating
procedure for every session.

The contract's wording depends on your [governance mode](Governance-modes).

---

### `kanban-board.md`

**What it is:** The task board, and the single source of truth for what's happening.

Sections: **Inbox** → **Backlog** → **Sprint Backlog** → **To Do** → **In Progress** → **Blocked** → **In Review** → **Done**

Tasks follow this format:
```
- [ ] TASK-001: Short description (@owner) [p1] [area:backend] [type:feature]
```

(`TASK` is the default prefix; set your own with `--ticket-prefix`.)

It's a Markdown file, so there's no external service, login or sync. The agent reads it at the
start of a session and writes status changes to it at the end. If you use an external tracker
(GitHub Issues, Jira, Linear), you can make that authoritative and use the board as a local
snapshot.

---

### `context.md`

**What it is:** Stable facts about the project that don't change session to session.

Tech stack, entry points, key file paths, build and test commands, naming conventions, known
constraints: what you'd tell a new developer, written for an agent to take in quickly. Fill it in
during your first session and keep it current as the project changes. A good `context.md` means an
agent gets oriented in seconds instead of guessing.

`scaffy --upgrade` never replaces it.

---

### `north-star.md`

**What it is:** One page on where the project is headed.

The problem, who it's for, what success looks like, non-goals, guiding principles, the warning
signs of drift, and a one-sentence North Star. It ships as a `draft`; the agent interviews you to
fill it in (`/scaffy north star`). Once you mark it `agreed`, `OPEN SESSION` and brainstorm
sessions check work against it. It changes only with your approval, and upgrades never touch it.

→ [North Star](North-Star)

---

### `project.yaml`

**What it is:** Machine-readable settings, written at scaffold time.

```yaml
project: my-project
created: 04.03.2026
governance_mode: standard
platform: github
license: mit
```

This is what powers `scaffy --upgrade`: it reads the settings you chose, then adds whatever the
current version has that your workspace doesn't. You rarely edit it by hand, except to change
governance mode. Don't delete it.

---

### `readme.md`

**What it is:** A map of the `.collab/` directory, for people and agents who open it cold. It's
refreshed by `scaffy --upgrade --force`.

---

### `prompts/`

**What it is:** Reusable prompts.

- **`initial-prompt.md`:** the first-session prompt scaffy prints when it finishes. For a new
  project it tells the agent the board is empty and to offer the North Star interview. For an
  existing project it asks for a read-only recon of the repo first, then the same North Star offer. You only need it once; after
  that, use `OPEN SESSION` (or run `/scaffy initialize` instead of pasting it at all).
- **`agent-profile.md`:** a fill-in questionnaire (project description, tech stack, key commands,
  conventions, guardrails, a note about you). Plain text, no required format.
- **`agent-md-prompt.md`:** paste this into your agent after filling in the profile, and it writes
  one tailored `AGENTS.md` for the project root, plus `CLAUDE.md` and `GEMINI.md` that contain
  only `@AGENTS.md`, so every agent reads the same instructions. Edit `AGENTS.md` only.

Add your own prompts here over time: review prompts, planning prompts, anything you paste often.

→ See [Your first session](Your-first-session).

---

### `session-summaries/`

**What it is:** A log of every work session, written by the agent.

Filename: `MM.DD.YYYY-<agent>-summary.md`. More than one session on the same day:
`MM.DD.YYYY-02-<agent>-summary.md`, and so on.

Each summary has front matter (date, agent, timezone, a one-sentence outcome) and a short log:
what was done, what changed, what's blocked, what's next. `SAVE SESSION` summaries also include a
re-entry prompt. `OPEN SESSION` reads the newest ones first, ordering them by date rather than
filename so a new year sorts correctly.

The format is `templates/session-summary-template.md`.

---

### `chat-logs/`

**What it is:** Full session transcripts, exported with `SAVE CHAT` or `scaffy --save-chat`.

Filename: `MM.DD.YYYY-<agent>-chat.md`. The session ID is in the header so you can trace it back to
the raw source. Works for Claude Code, Codex CLI and Gemini CLI.

---

### `brainstorms/`

**What it is:** Ideas that aren't ready to be tasks, and records of brainstorm sessions.

One file per idea (`/scaffy brainstorm <title>`), plus one file per facilitated session
(`/scaffy brainstorm session <topic>` writes `<topic>-session-MM.DD.YYYY.md`). An agent never moves
anything from here onto the board without your approval, so you can capture a half-formed thought
mid-session without it turning into work.

→ [Brainstorms and plans](Brainstorms-and-plans)

---

### `project-plans/`

**What it is:** Long-form plans for work too big for the board alone: a redesign, a migration, a
multi-phase feature.

Plans are living documents, updated as phases finish and scope changes. `/scaffy project plan
<title>` starts one from `templates/project-plan-template.md`.

→ [Brainstorms and plans](Brainstorms-and-plans#project-plans)

---

### `inbox/`

**What it is:** A drop zone for files you haven't sorted.

Notes, exports, screenshots, specs: drop them in before you know where they belong, then go
through them with your agent. The agent proposes where each item goes and changes nothing without
your approval. `OPEN SESSION` mentions how many are waiting. (In 1.x this was
`supporting-artifacts/`.)

→ [Inbox](Inbox)

---

### `agent-bridge/`

**What it is:** Shared channels between agents of different types (Claude Code and Codex CLI, say)
working on one problem.

It's empty until you open a bridge. Each bridge is a folder with a `README.md`, an append-only
`transcript.md` and a `status.md`. Closed bridges are kept as a record.

→ [Agent Bridge](Agent-Bridge)

---

### `audit/`

**What it is:** Reports, reviews and decision records, kept separate from the session log.

Architecture decisions, security reviews, significant changes: things you want a clear paper trail
for. It matters most in Standard and Strict governance, or anywhere someone may need to check what
happened and why.

---

### `playbooks/`

**What it is:** Step-by-step how-tos.

- **`coding-playbook.md`:** general coding standards (structure, style, configuration and secrets,
  error handling, testing, guardrails, anti-patterns). Opinionated enough to be useful, written to
  be trimmed.
- **`git-guidelines.md`:** the reasoning behind the governance modes: branching, labels, PR
  standards, board hygiene, exception paths, platform notes for GitHub and GitLab. (In 1.x this
  lived in `guides/`.)
- **`git-governance-<mode>.md`:** the execution playbook for **your** mode only: starting work,
  committing, opening a PR, merging, hotfixes. Lightweight is a few bullets; Strict has approval
  gates and exception records. Mode `none` gets no git playbook.
- **`agent-bridge-playbook.md`:** the full procedure for agent bridges.

Add your own as the project grows: deployment, incident response, whatever fits.

---

### `templates/`

**What it is:** Every starting-point file in one place.

| Template | Used for |
|---|---|
| `session-summary-template.md` | Session summaries |
| `brainstorm-template.md` | A single brainstorm |
| `brainstorm-session-template.md` | A facilitated brainstorm session |
| `project-plan-template.md` | Project plans |
| `issue-template.md` | Issues or tickets on any tracker |
| `pull-request-template.md` | Pull or merge requests |

The issue and PR templates are platform-neutral. Copy them into `.github/`, `.gitlab/` or
`.azuredevops/` yourself, or pass `--platform` and scaffy writes platform-native versions for you.
(In 1.x these were scattered across `playbooks/templates/` and the work folders.)

---

### `skills/`

**What it is:** The scaffy skill for each agent CLI, plus any project-specific skills you add.

```
skills/claude/scaffy/SKILL.md
skills/codex/scaffy/SKILL.md
skills/gemini/scaffy/SKILL.md
```

scaffy doesn't install them. Copy the one for your CLI to where it loads skills (for Claude Code,
`~/.claude/skills/`). `scaffy --upgrade --force` refreshes these copies; copy again afterward.

→ [Agent Skills](Agent-Skills)

---

## Root-level files

### `.gitignore`

Keeps agent material out of version control: `.collab/`, the agent folders (`.claude/`,
`.codex/`, `.gemini/`) and, since 2.0.2, the agent instruction files (`AGENTS.md`, `CLAUDE.md`,
`GEMINI.md`). They describe how your agents work, not how the project works, and they often
hold local paths and personal notes you don't want in a public repo.

**Opting out:** to commit any of them, delete its line from `.gitignore`. A file git already
tracks stays tracked until you run `git rm --cached <file>` (the file stays on disk).

If your project already has a `.gitignore`, scaffy leaves it alone and writes its version to
`.collab/.gitignore.template` so you can merge the lines you want. Since 2.0.3, `scaffy` and
`scaffy --upgrade` also print any of the entries above that your `.gitignore` lacks, as lines to
add.

### `LICENSE`

Written when you pass `--license <type>`: MIT, Apache-2.0, GPL-3.0, AGPL-3.0, BSD-2-Clause,
BSD-3-Clause, MPL-2.0 or Unlicense. scaffy won't overwrite an existing `LICENSE` unless you pass
`--force`, and `--upgrade` never replaces it.

### Platform templates

With `--platform github`, `gitlab` or `azure-devops`, scaffy writes issue and PR/MR templates
where that platform looks for them.

→ [Platform templates](Platform-templates)
