# Upgrading from 1.x

scaffy 2.0.0 reorganizes the `.collab/` directory. Projects scaffolded with 1.x keep working as
they are, but they won't have the new layout or the new protocols (North Star, Brainstorm
Session, Inbox, Agent Bridge) until you upgrade them.

This page is the full procedure. It takes a minute or two per project.

---

## 1. Upgrade scaffy itself

```bash
pipx upgrade scaffy-collab
```

If you run `scaffy.py` directly, download the new one from the
[latest release](https://github.com/ColonelPanicX/scaffy/releases/latest). On Windows, download
the new `scaffy.exe`.

## 2. Preview the upgrade

```bash
scaffy --upgrade --dry-run --path ~/code/my-project
```

Nothing is written. You'll see a **Migrated** list (folders and files being moved), **New
directories**, **New files**, and **Skipped** files that already exist.

## 3. Run the upgrade

```bash
scaffy --upgrade --path ~/code/my-project
```

This moves everything to the 2.0 layout and adds what's missing:

| 1.x | 2.0.0 |
|---|---|
| `supporting-artifacts/` | `inbox/` (contents kept) |
| `guides/git-guidelines.md` | `playbooks/git-guidelines.md` |
| `playbooks/templates/issue-template.md`, `pull-request-template.md` | `templates/` |
| `brainstorms/brainstorm-template.md` | `templates/` |
| `project-plans/project-plan-template.md` | `templates/` |
| `session-summaries/session-summary-template.md` | `templates/` |
| — | `north-star.md` (as a draft), `agent-bridge/`, `skills/<agent>/scaffy/SKILL.md`, `playbooks/agent-bridge-playbook.md`, `templates/brainstorm-session-template.md` |

Empty old folders (`guides/`, `playbooks/templates/`, `supporting-artifacts/`) are removed.

**It never overwrites.** If a file exists in both the old and the new place, the old one stays put
and the upgrade tells you to merge it by hand. If both `supporting-artifacts/` and `inbox/` exist,
each item is moved across unless the inbox already has one with that name.

## 4. Refresh the contract

```bash
scaffy --upgrade --force --path ~/code/my-project
```

Step 3 doesn't change files you already have, and that includes `collab-contract.md`. The 1.x
contract doesn't know about the North Star, the inbox, agent bridges, or the date-aware summary
ordering. `--force` replaces the files scaffy manages:

- `collab-contract.md`
- `.collab/readme.md`
- the playbooks
- the templates and skills

Before replacing anything, it copies the old version to `.collab/.upgrade-backups/<timestamp>/`.
If you edited your contract, compare it with the backup and copy your changes back in.

These are **never** replaced, with or without `--force`:

- `kanban-board.md`
- `context.md`
- `north-star.md`
- `project.yaml`
- `prompts/initial-prompt.md`
- `LICENSE`

## 5. Re-copy the skill

The skill your CLI loads is a copy, so it's still the 1.x version. Copy the new one over it:

```bash
cp -r .collab/skills/claude/scaffy ~/.claude/skills/   # Claude Code
cp -r .collab/skills/gemini/scaffy ~/.gemini/skills/   # Gemini CLI
cp -r .collab/skills/codex/scaffy  ~/.codex/skills/    # Codex CLI
```

If you installed it per project (`.claude/skills/` and so on inside the project), copy it there
instead.

## 6. Start a session

Run `/scaffy open session` (or type `OPEN SESSION`). The agent will see the North Star is still a
draft; run `/scaffy north star` when you have 10 to 15 minutes to fill it in.

---

## Windows GUI

1. Open `scaffy.exe`, choose **Upgrade scaffold**, point it at the project, click **Upgrade!**
2. Run it again with **Force overwrite** checked to refresh the contract (same backups and
   protections as above)
3. Re-copy the skill as in step 5

---

## Things to know

- **Leftover governance playbooks.** 1.x shipped all three `git-governance-*.md` files. 2.0 ships
  only the one for your mode, but the upgrade doesn't delete the other two. Remove them if you
  don't want them.
- **Changing governance mode.** Edit `governance_mode` in `.collab/project.yaml`, then run
  `scaffy --upgrade --force` to add that mode's playbook and contract.
- **`.collab/.gitignore.template`.** If your project already has a `.gitignore`, scaffy writes its
  version here instead of touching yours. Merge any lines you want, then delete it. `--upgrade`
  also lists any agent entries (`.collab/`, agent folders, `AGENTS.md` / `CLAUDE.md` /
  `GEMINI.md`) your `.gitignore` lacks.
- **Anything you added yourself** (extra playbooks, prompts, files in `audit/`) is left alone.
