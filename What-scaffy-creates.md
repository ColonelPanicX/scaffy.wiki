# What scaffy creates

When you run scaffy on a project, it generates a `.collab/` directory and a handful of root-level files. Here's what each one does and why it's there.

---

## The `.collab/` directory

`.collab/` is your project's shared workspace. It's where you and your AI agents coordinate — not through the codebase, but alongside it. Everything scaffy puts in `.collab/` is plain Markdown or YAML, so it's human-readable first and agent-readable second.

> **Note:** `.collab/` is gitignored by default. This is intentional — session logs, kanban state, and in-progress ideas are local artifacts. They're useful during active work but not something you want cluttering your repo history or leaking into code review.

---

### `collab-contract.md`

**What it is:** The rules your AI agent follows during a session.

This is probably the most important file in the workspace. It defines the three session trigger phrases (`OPEN SESSION`, `SAVE SESSION`, `CLOSE SESSION`), what an agent is expected to do in each case, and the guardrails that govern behavior — things like "don't run destructive commands without approval" and "never create kanban entries from ideas without sign-off."

When you paste the initial prompt (more on that below), the agent reads this contract and commits the session protocols to its working context. From that point on, typing `OPEN SESSION` isn't just a phrase — it's a trigger that kicks off a specific, repeatable workflow.

Think of it as the standing operating procedure for every session.

---

### `kanban-board.md`

**What it is:** Your task board — the single source of truth for what's happening on the project.

Sections: **Inbox** → **Backlog** → **Sprint Backlog** → **To Do** → **In Progress** → **Blocked** → **In Review** → **Done**

Tasks follow this format:
```
- [ ] TASK-001: Short description (@owner) [p1] [area:backend] [type:feature]
```

The kanban board is intentionally simple — no external service, no login, no sync required. It's a Markdown file your agent can read, update, and reason about directly. When an agent closes a session, it writes task status changes here. When you open a new session, the agent reads this file first to understand where things stand.

If you're connected to an external tracker (GitHub Issues, Jira, Linear), you can configure the contract to treat that as the authoritative source and use the kanban as a local snapshot.

---

### `context.md`

**What it is:** Stable facts about the project that don't change session to session.

Things like: tech stack, entry points, key file paths, build/test commands, naming conventions, known constraints. The kind of information you'd put in a README for a new developer — except this is specifically formatted for an agent to consume quickly.

You fill this in during your first session (the initial prompt tells the agent to do a non-destructive recon and populate it). After that, you keep it updated as the project evolves.

A good `context.md` means an agent can get oriented in seconds instead of asking basic questions or making assumptions.

---

### `project.yaml`

**What it is:** Machine-readable metadata scaffy writes at scaffold time.

```yaml
project: my-project
created: 04.03.2026
governance_mode: standard
platform: github
license: mit
```

This file is what powers `scaffy --upgrade`. When you run an upgrade on an existing scaffold, scaffy reads `project.yaml` to know what options were originally selected, then diffs the current templates against what's on disk and adds anything missing — without touching files that already exist.

You generally don't edit this manually, but it's good to know it's there.

---

### `initial-prompt.md`

**What it is:** The onboarding prompt you paste at the start of your very first session.

This file is generated at scaffold time and tailored to your project. For new projects, it tells the agent that the workspace is fresh and to wait for direction. For existing projects, it instructs the agent to do a recon pass — read the repo, understand the structure, populate `context.md` — before doing anything else.

You only need this once (for the first session). After that, you use `OPEN SESSION` to resume. The file sticks around as a reference.

→ See [Your first session](Your-first-session) for a full walkthrough.

---

### `agent-profile.md`

**What it is:** A fill-in questionnaire for generating your agent instructions file.

Six sections — project description, tech stack, key commands, conventions, guardrails, and an optional note about you. Write in plain text, however feels natural. There's no required format.

Once filled out, use the prompt in `.collab/prompts/agent-md-prompt.md` to hand it to your AI agent. The agent reads the profile and produces a tailored `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, or whatever instructions file your agent reads on startup. This produces a better result than writing the file by hand — the agent can ask follow-up questions if the profile is sparse and knows the right format for its own instructions file.

---

### `brainstorms/`

**What it is:** A staging area for ideas that aren't ready to be tasks yet.

One file per idea, using `brainstorm-template.md` as a starting point. The rule: ideas live here until you review them. An agent should never pull something from `brainstorms/` onto the kanban without your approval.

This solves a real problem: you don't want to lose an idea mid-session, but you also don't want an agent turning a half-formed thought into a TASK and starting work on it. Ideas land here first, you workshop them when ready.

---

### `prompts/`

**What it is:** A directory for reusable agent prompts.

Scaffy seeds this with `agent-md-prompt.md` — the prompt that tells your agent to read `agent-profile.md` and generate your instructions file. Add your own prompts here over time: code review prompts, planning prompts, anything you find yourself pasting repeatedly.

---

### `guides/`

**What it is:** Reference documentation explaining the *why* behind project conventions.

Scaffy seeds this with `git-guidelines.md` — a platform-agnostic governance reference covering the four governance modes, branching strategy, label taxonomy, PR standards, board hygiene, exception paths, and platform-specific notes for GitHub and GitLab.

Think of guides as the reading material. They explain policy, context, and rationale. When you want to know *why* a rule exists, or understand the full picture of a governance mode, you read a guide. When you want to know *what to do right now*, you reach for a playbook.

---

### `playbooks/`

**What it is:** Step-by-step procedures for common operations on the project.

Scaffy seeds this with:

- **`coding-playbook.md`** — a generic, agent-agnostic coding standards guide covering project structure, code style, configuration and secrets handling, error handling, testing, guardrails, and common anti-patterns. Opinionated enough to be useful out of the box, written to be adapted.

- **`git-governance-lightweight.md`**, **`git-governance-standard.md`**, **`git-governance-strict.md`** — one execution playbook per governance mode. Each one covers the same set of operations — starting work, committing, opening a PR, merging, hotfixes — with the procedural detail appropriate for that mode. Lightweight is a few bullet points. Strict has approval gates, exception documentation requirements, and post-hoc review windows.

These playbooks are what makes the `--governance` choice meaningful. The mode stored in `project.yaml` points your agent at the right playbook; the playbook tells it exactly how to operate.

Add your own playbooks as the project grows — a deployment playbook, an incident response playbook, whatever makes sense for your workflow.

### `playbooks/templates/`

**What it is:** Fill-in-the-blank forms for issues and pull requests.

Two files:
- `issue-template.md` — a structured work item template with fields for description, proposed solution, acceptance criteria, test plan, risks, and definition of done. Works for GitHub Issues, GitLab Issues, Jira tickets, or wherever you track work.
- `pull-request-template.md` — a PR/MR template covering summary, linked work items, scope, validation evidence, risk assessment, rollout and rollback plan, and a reviewer checklist.

These are baseline starting points. Copy them into your platform's template directory (`.github/`, `.gitlab/`, `.azuredevops/`) to activate them — or use the `--platform` flag to have scaffy do that automatically at scaffold time.

---

### `session-summaries/`

**What it is:** A log of every work session, written by the agent at session close.

Filename format: `MM.DD.YYYY-agentname-summary.md`  
Multiple sessions on the same day: `MM.DD.YYYY-02-agentname-summary.md`

Each summary includes YAML front matter (date, agent, timezone, one-sentence outcome) and a short bullet log: what was done, what changed, what's blocked, what's next.

When you open a new session — even days later — the agent reads the most recent summaries first. This is how it picks up where you left off without you having to re-explain everything.

---

### `supporting-artifacts/`

**What it is:** A home for non-code project materials.

Architecture diagrams, API specs, design mockups, research notes, exported reports — anything that informs the work but doesn't belong in the codebase itself. Having a defined place for this means agents know where to look (and where to put things) without cluttering the repo root or the session logs.

---

### `audit/`

**What it is:** An audit trail directory, used in Standard and Strict governance modes.

In practice, this is where high-stakes decisions, architecture choices, and significant changes get documented in a way that's separate from the session log. More relevant for regulated environments or team projects where you need a clear paper trail.

---

### `project-plans/`

**What it is:** A home for long-form plans, architecture documents, and multi-phase roadmaps.

Scaffy seeds this with `project-plan-template.md` — a structured template covering goals, phases, constraints, risks, and success criteria. Use it for anything too big to live on the kanban board alone: a major feature redesign, a multi-sprint initiative, an infrastructure migration.

The distinction from `supporting-artifacts/` is intent. Supporting artifacts are reference materials (diagrams, specs, research). Project plans are living documents — they get updated as work progresses, phases complete, and scope changes.

---

### `skills/`

**What it is:** A directory for project-specific agent skills and slash commands.

Agents like Claude Code and Gemini CLI support installable skill files that extend what your agent knows how to do. This directory is the canonical place to keep skills that are specific to this project — things like a `/deploy` command, a `/review` workflow, or a custom session protocol.

To install a skill from here into your agent, copy the skill folder to the agent's skills directory (e.g., `~/.claude/skills/` for Claude Code).

→ See [Agent skills](Agent-Skills) for details on the skills scaffy ships for its own workflow.

---

---

## Root-level files

### `.gitignore`

Scaffy generates a `.gitignore` that excludes `.collab/`, `.claude/`, `.codex/`, `.gemini/`, and other agent-specific directories from version control.

If a `.gitignore` already exists in your project, scaffy won't touch it — instead, it writes the template to `.collab/.gitignore.template` so you can review and merge the relevant entries yourself.

### `LICENSE`

Generated when you pass `--license <type>`. Scaffy supports MIT, Apache-2.0, GPL-3.0, AGPL-3.0, BSD-2-Clause, BSD-3-Clause, MPL-2.0, Unlicense, and None.

Like all files scaffy writes, this won't overwrite an existing `LICENSE` unless you pass `--force`.

### Platform templates

When you select `--platform github`, `--platform gitlab`, or `--platform azure-devops`, scaffy generates issue and PR/MR templates in the appropriate platform-specific directories.

→ See [Platform templates](Platform-templates) for details.
