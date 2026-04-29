# CLI reference

Complete reference for all `scaffy` flags and options.

---

## Usage

```
scaffy [--name NAME] [--path PATH] [--governance MODE] [--platform PLATFORM]
       [--license LICENSE] [--description TEXT]
       [--upgrade] [--save-session] [--session-id UUID] [--list-sessions]
       [--init-git] [--force] [--dry-run]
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

Sets the governance level. Recorded in `project.yaml` and shapes `collab-contract.md`.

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

Reads `project.yaml` to recover original settings, then diffs the current templates against what's on disk and adds any missing files or directories. Does not overwrite existing files (unless `--force` is passed).

```bash
# Upgrade the project in the current directory
scaffy --upgrade

# Upgrade a specific project
scaffy --upgrade --path ~/code/my-project

# See what would change without writing anything
scaffy --upgrade --dry-run --path ~/code/my-project

# Force-refresh all template files
scaffy --upgrade --force --path ~/code/my-project
```

Requires a `project.yaml` in `.collab/`. If it's missing, scaffy cannot determine the original settings and will abort.

---

### `--save-session`

Exports the current Claude Code session to `.collab/chat-logs/` as a formatted markdown transcript.

Reads the most recently modified session JSONL from `~/.claude/projects/<slug>/` and renders user messages, assistant responses, and tool calls into readable markdown. The session UUID is written into the file header so you can trace it back to the raw JSONL.

**Filename:** `MM.DD.YYYY-claude-chat.md`. If a file for today already exists, a sequence suffix is added: `MM.DD.YYYY-02-claude-chat.md`, `MM.DD.YYYY-03-claude-chat.md`, etc.

> **Currently Claude Code only.** Gemini CLI and Codex CLI support coming soon.

```bash
# Export current session (most recent) to .collab/chat-logs/
scaffy --save-session

# Export a specific session by UUID prefix
scaffy --save-session --session-id 1a60eb36

# Run from a different project directory
scaffy --save-session --path ~/code/my-project
```

---

### `--list-sessions`

Lists the 10 most recent Claude Code sessions for the current project.

```bash
scaffy --list-sessions

# List sessions for a specific project
scaffy --list-sessions --path ~/code/my-project
```

---

### `--session-id UUID`

Specifies a session UUID prefix to export with `--save-session`. Defaults to the most recently modified session.

```bash
scaffy --save-session --session-id 1a60eb36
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

Without `--force`, scaffy skips any file that already exists. With `--force`, it overwrites them. This applies to all scaffold output — `.collab/` files, root-level files, platform templates, and `LICENSE`.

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
scaffy --upgrade --dry-run --path ~/code/my-project
scaffy --upgrade --path ~/code/my-project
```

**Force-refresh all templates (e.g., after changing governance mode in project.yaml):**
```bash
scaffy --upgrade --force --path ~/code/my-project
```

---

## Interactive mode

Run `scaffy` without `--name` and `--path` to use the interactive prompts:

```
What are you initializing?
  1) New project
  2) Existing project
  3) Upgrade existing scaffold
Select [1-3]:
```

Interactive mode walks through every option with a confirmation summary before writing anything.

---

## Python version requirement

scaffy requires Python 3.9 or later. It uses `zoneinfo` from the standard library, which was introduced in 3.9.

```bash
python3 --version   # must be 3.9+
python3 scaffy.py --help
```

On some minimal Linux installations and on Windows, `zoneinfo` may require the `tzdata` package:
```bash
pip install tzdata
```

Windows users: use `scaffy.exe` from the [latest release](https://github.com/ColonelPanicX/scaffy/releases/latest) to avoid the Python dependency entirely.
