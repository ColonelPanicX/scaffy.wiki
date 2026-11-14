# Agent Skills

Claude Code, Gemini CLI and Codex CLI can each load reusable instructions as a "skill." scaffy
ships one for each, so your agent knows how to run scaffy and every session protocol without you
explaining it.

**Nothing in scaffy requires them.** The plain trigger phrases (`OPEN SESSION` and so on) work
without a skill. The skill makes them more reliable, especially at the start of a fresh chat, and
adds the commands for the North Star, brainstorm sessions, project plans and agent bridges.

---

## Where to get them

Every scaffold includes all three:

```
.collab/skills/claude/scaffy/SKILL.md
.collab/skills/codex/scaffy/SKILL.md
.collab/skills/gemini/scaffy/SKILL.md
```

The same files are in the repo's [`skills/`](https://github.com/ColonelPanicX/scaffy/tree/main/skills)
folder if you want to install one before scaffolding anything. Both copies come from one source in
`scaffy.py`, so they always match.

| Agent | Folder | How it's invoked |
|---|---|---|
| Claude Code | `skills/claude/scaffy/` | `/scaffy` |
| Gemini CLI | `skills/gemini/scaffy/` | `/scaffy` |
| Codex CLI | `skills/codex/scaffy/` | picked up automatically from what you ask |

---

## Installing

scaffy doesn't install skills for you. Copy the folder for your CLI:

```bash
# from a scaffolded project
mkdir -p ~/.claude/skills && cp -r .collab/skills/claude/scaffy ~/.claude/skills/   # Claude Code
mkdir -p ~/.gemini/skills && cp -r .collab/skills/gemini/scaffy ~/.gemini/skills/   # Gemini CLI
mkdir -p ~/.codex/skills  && cp -r .collab/skills/codex/scaffy  ~/.codex/skills/    # Codex CLI

# or from a clone of the scaffy repo: use skills/... in place of .collab/skills/...
```

To install for one project only, copy into that project's `.claude/skills/`, `.gemini/skills/` or
`.codex/skills/` instead.

### Keeping it current

The installed skill is a copy. After you upgrade scaffy:

```bash
scaffy --upgrade --force --path ~/code/my-project   # refreshes .collab/skills/ (old copies backed up)
cp -r ~/code/my-project/.collab/skills/claude/scaffy ~/.claude/skills/
```

---

## Commands

In Claude Code and Gemini CLI, type `/scaffy` followed by a command. In Codex, say the same thing
in plain words ("open session", "start a brainstorm session on onboarding") and it pulls the skill
in.

### Scaffolding

| Command | What it does |
|---|---|
| `/scaffy` | Scaffold a new project. The agent checks scaffy is installed, asks for name, path, governance mode, platform and an optional description, runs scaffy, and shows you the first-session prompt. |
| `/scaffy my-project ~/code` | Same, with the name and path filled in |
| `/scaffy upgrade ~/code/my-project` | Upgrade an existing workspace |

If scaffy isn't installed, the agent tells you to run `pipx install scaffy-collab` (or
`pip install scaffy-collab`) or download it from the releases page.

### Sessions

| Command | What it does |
|---|---|
| `/scaffy initialize` | First session in a project. Reads the whole workspace including the contract, does a read-only scan of the repo (purpose, languages, entry points, build and test commands), adds starter recon tasks to the board's Inbox if it's empty, and reports what it found. Then it reads the North Star: if it's a draft, it offers to interview you; if it's agreed, it flags anything pulling away from it. Changes nothing in the repo. Use it once. |
| `/scaffy open session` | Every session after that. Reads the latest summaries (newest by date, not filename), the board, context and an agreed North Star. Tells you what was done, what's in progress or blocked, and what's next, and flags work drifting from the North Star and items waiting in the inbox. |
| `/scaffy save session` | Mid-session checkpoint. Writes a summary, updates the board, and gives you a **re-entry prompt** you can paste into a fresh chat to carry on. Then keeps working. |
| `/scaffy close session` | Writes the session summary and updates the board. |
| `/scaffy save chat` | Exports the full transcript to `.collab/chat-logs/MM.DD.YYYY-<agent>-chat.md`. |

### Direction and ideas

| Command | What it does |
|---|---|
| `/scaffy north star` | Interviews you to draft `north-star.md`, or reviews it if it's already agreed. → [North Star](North-Star) |
| `/scaffy brainstorm` | Lists brainstorms with their status |
| `/scaffy brainstorm <title>` | Creates or resumes a brainstorm and workshops it with you |
| `/scaffy brainstorm session <topic>` | Runs a facilitated session: Frame, Diverge, Cluster, Converge, Close. → [Brainstorms and plans](Brainstorms-and-plans) |
| `/scaffy project plan` | Lists project plans with their status |
| `/scaffy project plan <title>` | Creates or resumes a plan and works through it with you |

### Agent bridges

| Command | What it does |
|---|---|
| `/scaffy bridge` | Lists bridges, each role's status, and whether they're open or closed |
| `/scaffy bridge open <name>` | Opens a bridge to an agent of a different type; this agent is the initiator |
| `/scaffy bridge check [name]` | Reads the bridge and replies if there's something to answer. Given a path from another project, this agent joins as the responder. |
| `/scaffy bridge close [name]` | Initiator: posts the closing summary. Responder: acknowledges it. |

→ [Agent Bridge](Agent-Bridge)

None of these commands creates kanban tasks or tickets without your approval.

---

## Initialize vs Open Session

**`/scaffy initialize`** is for the very first session, when the agent has never seen the project.
It reads the contract and scans the repo. Run it once.

**`/scaffy open session`** is for every session after that. It skips the contract and the scan and
reads only the current state, so it's quick.

## Save Chat outside a session

`scaffy --save-chat` detects the agent when it's run from inside a chat. From a plain terminal
after the session has ended, it can't tell, so it asks; pass `--cli claude|codex|gemini` to skip
the question. → [CLI reference](CLI-reference#--save-chat)

---

## Do you need this?

No. Everything the skill knows is in the contract and the README. The skill is a shortcut, so the
agent has it to hand instead of you pasting it in. If you use several agents or scaffold often, it
saves a lot of re-explaining.
