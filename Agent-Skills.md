# Agent Skills

Each major AI coding agent — Claude Code, Gemini CLI, and Codex CLI — has a way to package reusable instructions as an installable "skill." Scaffy ships a set of these in the [`skills/`](https://github.com/ColonelPanicX/scaffy/tree/main/skills) directory.

**Nothing in scaffy requires them.** They're there if you want them.

---

## What a skill does

Once installed, the skill gives your agent built-in knowledge of scaffy. Instead of explaining what scaffy is and how to invoke it each session, you type `/scaffy` — or in Codex's case, just describe what you want — and the agent already knows what to do.

The skill tells the agent:

- What scaffy is and what it generates
- How to run it non-interactively with the right flags
- How to upgrade an existing scaffold
- Where to find the initial prompt after scaffolding
- How to run session protocols (open/save/close/save-session)

---

## The three skills

| Agent | File | Invocation |
|---|---|---|
| Claude Code | `skills/claude/scaffy/SKILL.md` | `/scaffy` |
| Gemini CLI | `skills/gemini/scaffy/SKILL.md` | `/scaffy` |
| Codex CLI | `skills/codex/scaffy/SKILL.md` | AI-activated |

Each skill is a folder containing a `SKILL.md` file. Claude Code and Gemini CLI use the folder name as the slash command identifier — you type `/scaffy` and the skill fires. Codex works differently: the skill lives in a known location and Codex pulls it in automatically when it detects that scaffolding is what you're after. No slash command, no explicit invocation.

---

## Installing

Clone or download the scaffy repo, then copy the file for your agent:

```bash
# Claude Code — global install
mkdir -p ~/.claude/skills && cp -r skills/claude/scaffy ~/.claude/skills/scaffy

# Gemini CLI — global install
mkdir -p ~/.gemini/skills && cp -r skills/gemini/scaffy ~/.gemini/skills/scaffy

# Codex CLI — global install
mkdir -p ~/.codex/skills && cp -r skills/codex/scaffy ~/.codex/skills/scaffy
```

To install project-locally instead, copy to the equivalent directory inside your project root (`.claude/skills/`, `.gemini/skills/`, `.codex/skills/`) — the skill will only be active in that project.

---

## Using the skill

### Claude Code and Gemini CLI

Type `/scaffy` at the prompt. The agent will:

1. Verify `scaffy` is available (`scaffy --help`) — if not, prompt to install via `pip install scaffy` or the releases page
2. Ask for: project name, target path, governance mode, platform, and an optional description
3. Run scaffy non-interactively with your answers
4. Print the contents of `.collab/prompts/initial-prompt.md` — copy and paste it into a new agent session to kick things off

You can skip the prompts by passing arguments directly after the command:

```
/scaffy my-project ~/code/projects
```

To upgrade an existing scaffold to the latest templates:

```
/scaffy upgrade ~/code/my-existing-project
```

#### Session protocols

All three skills support session protocols. If your project uses scaffy's session conventions, you can trigger them via the skill instead of typing the plain-text keyword:

```
/scaffy open session
/scaffy save session
/scaffy close session
/scaffy save chat
```

This is functionally identical to typing `OPEN SESSION` directly — but because it's a formal skill invocation rather than keyword detection, it tends to be more consistent, especially at the start of a new conversation when context is cold. The plain-text keywords still work; this is just an alternative path.

**`SAVE CHAT`** exports the full session transcript to `.collab/chat-logs/` as a formatted markdown file. The session UUID is preserved in the header so you can always trace it back to the raw source. Filename: `MM.DD.YYYY-<agent>-chat.md` (with a sequence suffix for multiple saves in one day). Supported for Claude Code, Gemini CLI, and Codex CLI.

> **Auto-detection works from inside the chat session.** If you run `scaffy --save-chat` from a plain terminal after the session ends, scaffy can't detect which agent you were using and will prompt you to select it. Use `scaffy --save-chat --cli <agent>` to skip the prompt.

### Codex CLI

No explicit invocation needed. When you tell Codex something like *"set up a scaffy workspace for this project"*, *"initialize the .collab directory"*, or *"open session"*, it activates the skill automatically and walks through the appropriate protocol.

---

## Do you need this?

No. The skill is a convenience layer — useful if you scaffold projects regularly and don't want to re-explain scaffy each time. If you use scaffy occasionally or just prefer running it yourself, skip it entirely.

Everything the skill knows is already in the [README](https://github.com/ColonelPanicX/scaffy) — the skill is just a shortcut so the agent has it at hand without you having to paste it in.
