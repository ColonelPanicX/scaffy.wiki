# CLI reference

Complete reference for all `scaffy` flags and options.

---

## Usage

```
scaffy [--name NAME] [--path PATH] [--governance MODE] [--platform PLATFORM]
       [--license LICENSE] [--description TEXT] [--ticket-prefix PREFIX]
       [--upgrade] [--save-chat] [--session-id UUID] [--list-chats]
       [--cli {claude,codex,gemini}] [--init-git] [--force] [--dry-run]
```

If `--name` and `--path` are both provided, scaffy runs non-interactively. Otherwise, it prompts for any missing values.

---

## Flags

### `--name NAME`

The name of the project. Used as the folder name for new projects.

- **Suggested format:** lowercase, hyphen-separated (e.g., `my-project`, `scaffy-demo`) — keeps things readable and consistent, but any name works
- **Required for:** new projects in non-interactive mode
- **Not used when:** running on an existing project (`--path` points to the project root)

```bash
scaffy --name my-project --path ~/code
```

---

### `--path PATH`

**New projects:** the parent directory where the project folder will be created.  
**Existing projects:** the root of the existing project to scaffold into.  
**Upgrade:** the root of the project with an existing `.collab/` to upgrade.

Supports `~`, relative paths, and absolute paths.

```bash
# New project — creates ~/code/my-project/
scaffy --name my-project --path ~/code

# Existing project — installs .collab/ into /projects/legacy-app/
scaffy --path /projects/legacy-app
```

---

### `--governance MODE`

Sets the governance level. Recorded in `project.yaml`; shapes `collab-contract.md` and decides which git playbook ships (`.collab/playbooks/git-governance-<mode>.md`; `none` gets none).

| Value | Description |
|---|---|
| `none` | No governance rules or process structure |
| `lightweight` | Minimal guardrails, fast iteration |
| `standard` | Balanced workflow — recommended default |
| `strict` | Full audit trail, compliance-aware |

Default: `standard`

```bash
scaffy --name my-project --path ~/code --governance lightweight
```

→ See [Governance modes](Governance-modes) for a full explanation of each level.

---

### `--platform PLATFORM`

Generates platform-specific issue and PR/MR templates.

| Value | Files generated |
|---|---|
| `github` | `.github/ISSUE_TEMPLATE/issue-template.md`, `.github/pull_request_template.md` |
| `gitlab` | `.gitlab/issue_templates/issue-template.md`, `.gitlab/merge_request_templates/merge-request-template.md` |
| `azure-devops` | `.azuredevops/pull_request_template.md` |
| `none` | No platform files |

Default: `none`

```bash
scaffy --name my-project --path ~/code --platform github
```

→ See [Platform templates](Platform-templates) for details on each.

---

### `--license LICENSE`

Adds a `LICENSE` file to the project root.

| Value | License |
|---|---|
| `mit` | MIT License |
| `apache-2.0` | Apache License 2.0 |
| `gpl-3.0` | GNU General Public License v3.0 |
| `agpl-3.0` | GNU Affero General Public License v3.0 |
| `bsd-2-clause` | BSD 2-Clause "Simplified" License |
| `bsd-3-clause` | BSD 3-Clause "New" or "Revised" License |
| `mpl-2.0` | Mozilla Public License 2.0 |
| `unlicense` | The Unlicense (public domain dedication) |
| `none` | No LICENSE file |

Default: `none`

```bash
scaffy --name my-project --path ~/code --license mit
```

If a `LICENSE` file already exists, scaffy will not overwrite it (unless `--force` is passed).

---

### `--description TEXT`

A short project description injected into `context.md`.

```bash
scaffy --name my-project --path ~/code --description "Python CLI tool for AWS resource export"
```

Optional. Can also be set interactively. If omitted, `context.md` includes a placeholder comment.

---

### `--upgrade`

Upgrades an existing `.collab/` scaffold to the latest templates.

Reads `project.yaml` to recover your original settings, then brings the workspace up to the current version:

1. **Migrates** older layouts: moves `supporting-artifacts/` to `inbox/`, `guides/git-guidelines.md` to `playbooks/`, and templates into `templates/`. It never overwrites; when a file exists in both places, it reports a clash for you to merge by hand.
2. **Adds** any missing directories and files.
3. **Skips** files that already exist, unless you pass `--force`.

With `--force`, scaffy-managed files (contract, `.collab/readme.md`, playbooks, templates, skills) are replaced, and each old version is saved first to `.collab/.upgrade-backups/<timestamp>/`. These are **never** replaced, even with `--force`: `kanban-board.md`, `context.md`, `north-star.md`, `project.yaml`, `prompts/initial-prompt.md`, `LICENSE`.

Coming from 1.x, run the plain upgrade and then the `--force` one; the 1.x contract doesn't have the new protocols until it's refreshed. → [Upgrading from 1.x](Upgrading-from-1.x)

```bash
# Upgrade the project in the current directory
scaffy --upgrade

# Upgrade a specific project
scaffy --upgrade --path ~/code/my-project

# See what would change without writing anything
scaffy --upgrade --dry-run --path ~/code/my-project

# Also refresh scaffy-managed files (backed up first)
scaffy --upgrade --force --path ~/code/my-project
```

Requires a `project.yaml` in `.collab/`. If it's missing, scaffy cannot determine the original settings and will abort.

---

### `--save-chat`

Exports the current agent session to `.collab/chat-logs/` as a formatted markdown transcript. Supported for Claude Code, Gemini CLI, and Codex CLI.

scaffy auto-detects the running agent when invoked from inside a chat session. If run from a plain terminal after the session ends, auto-detection is not possible and scaffy will prompt you to select the agent interactively. Use `--cli` to skip the prompt.

The session UUID is written into the file header so you can trace it back to the raw source.

**Filename:** `MM.DD.YYYY-<agent>-chat.md`. If a file for today already exists, a sequence suffix is added: `MM.DD.YYYY-02-<agent>-chat.md`, etc.

```bash
# Export current session — auto-detect agent (works from inside the chat session)
scaffy --save-chat

# Specify agent explicitly (required when running from a plain terminal after the session)
scaffy --save-chat --cli gemini
scaffy --save-chat --cli codex
scaffy --save-chat --cli claude

# Export a specific session by UUID prefix
scaffy --save-chat --session-id 1a60eb36

# Run from a different project directory
scaffy --save-chat --path ~/code/my-project
```

---

### `--list-chats`

Lists the 10 most recent sessions for the current project. Supports Claude Code, Gemini CLI, and Codex CLI via `--cli`. After the list, scaffy prints a hint showing how to save a specific session by prefix.

```bash
scaffy --list-chats

# List sessions for a specific agent
scaffy --list-chats --cli gemini
scaffy --list-chats --cli codex

# List sessions for a specific project
scaffy --list-chats --path ~/code/my-project
```

---

### `--cli {claude,codex,gemini}`

Specifies which agent CLI to use with `--save-chat` and `--list-chats`. scaffy auto-detects the agent when invoked from inside a live chat session, but cannot detect it when run from a plain terminal after the session ends. In that case, scaffy will prompt interactively — use `--cli` to skip the prompt.

| Value | Agent |
|---|---|
| `claude` | Claude Code |
| `gemini` | Gemini CLI |
| `codex` | Codex CLI |

```bash
scaffy --save-chat --cli gemini
scaffy --list-chats --cli codex
scaffy --save-chat --cli claude
```

---

### `--session-id UUID`

Specifies a session UUID prefix to export with `--save-chat`. Defaults to the most recently modified session. Only the first 8 characters are needed.

```bash
scaffy --save-chat --session-id 1a60eb36
```

---

### `--init-git`

Runs `git init` in the project root after scaffolding.

```bash
scaffy --name my-project --path ~/code --init-git
```

Skip this if the project already has a git repository. Running `git init` on an existing repo is harmless but unnecessary.

---

### `--force`

Overwrites existing files.

Without `--force`, scaffy skips any file that already exists. With `--force`, it overwrites them. When scaffolding, this applies to all output: `.collab/` files, root-level files, platform templates and `LICENSE`.

With `--upgrade`, `--force` is safer: it backs up every file it replaces to `.collab/.upgrade-backups/<timestamp>/`, and it never replaces your project state (kanban, context, North Star, project.yaml, initial prompt, LICENSE).

```bash
scaffy --name my-project --path ~/code --force
scaffy --upgrade --force --path ~/code/my-project
```

Use with care on existing projects. The `.gitignore` has special handling: if it exists and you haven't passed `--force`, scaffy writes the template to `.collab/.gitignore.template` instead of touching your existing one — so that case is always safe.

---

### `--dry-run`

Shows what scaffy would do without writing any files.

Each planned file action is labeled:
- `write    ` — file does not exist, will be created
- `skip     ` — file already exists and will not be overwritten (no `--force`)
- `overwrite` — file exists and will be replaced because `--force` is set

```bash
scaffy --name my-project --path ~/code --dry-run
scaffy --upgrade --dry-run --path ~/code/my-project
```

Always run `--dry-run` first when scaffolding into an existing project. It tells you exactly what will change before anything is written.

---

## Common patterns

**Scaffold a new project with everything:**
```bash
scaffy --name my-app \
       --path ~/code \
       --governance standard \
       --platform github \
       --license mit \
       --description "My application" \
       --init-git
```

**Scaffold into an existing project, preview first:**
```bash
scaffy --path ~/code/my-existing-app --dry-run
scaffy --path ~/code/my-existing-app
```

**Upgrade after a new scaffy release:**
```bash
pipx upgrade scaffy-collab
scaffy --upgrade --dry-run --path ~/code/my-project
scaffy --upgrade --path ~/code/my-project
scaffy --upgrade --force --path ~/code/my-project   # refresh the contract, playbooks, templates, skills
```

**After changing governance mode in project.yaml:**
```bash
scaffy --upgrade --force --path ~/code/my-project
```

---

## Interactive mode

Run `scaffy` without `--name` and `--path` to launch the interactive wizard:

```
╔════════════════════════════════════════╗
║                scaffy                  ║
║  Multi-agent project workspace setup   ║
╚════════════════════════════════════════╝

At any prompt: type  b  to go back,  q  to quit.

What are you initializing?
  [1] New project
  [2] Existing project  (add .collab/ to a project that already exists)
  [3] Upgrade existing scaffold  (add new files to an existing .collab/)
  ────────────────────────────────────────────────────
  [q] Quit
Select [1-3]:
```

The wizard walks through every option — mode, target directory, project name, governance, platform, license, and description — then shows a summary and asks for confirmation before writing anything.

At any prompt:
- Type `b` to go back one step
- Type `q` to quit immediately
- At the first step, `b` shows a "nothing to go back to" message and re-asks the same prompt

---

## Python version requirement

scaffy requires Python 3.10 or later, and exits with a message on anything older.

```bash
python3 --version   # must be 3.10+
python3 scaffy.py --help
```

On some minimal Linux installations and on Windows, `zoneinfo` may require the `tzdata` package:
```bash
pip install tzdata
```

Windows users: use `scaffy.exe` from the [latest release](https://github.com/ColonelPanicX/scaffy/releases/latest) to avoid the Python dependency entirely.
