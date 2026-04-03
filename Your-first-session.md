# Your first session

This page walks through everything from running scaffy for the first time to being up and running in an AI agent session — including why the session protocols exist and what they actually do.

If you've used AI chatbots (ChatGPT, Claude.ai, etc.) but are newer to AI coding agents, read the section on context windows below. It's the most important thing to understand before you start.

---

## Step 1: Scaffold your project

**New project:**
```bash
scaffy --name my-project --path ~/code --governance standard --platform github
```

This creates `~/code/my-project/` with the full `.collab/` workspace inside it.

**Existing project:**
```bash
cd ~/code/my-existing-project
scaffy --path .
```

This installs `.collab/` into your existing project directory without touching any of your existing files.

**Interactive mode** (if you want to be walked through it):
```bash
scaffy
```

Scaffy will prompt you for mode, path, governance, platform, and license.

---

## Step 2: Find your initial prompt

After scaffolding, open `.collab/initial-prompt.md`. You'll see something like this (for a new project):

```
This project has a `.collab/` collaboration workspace. Before doing anything:

1. Read everything in `.collab/`: start with `collab-contract.md`, then `kanban-board.md`,
   `context.md`, and any summaries in `session-summaries/`.
2. Commit to memory the session trigger phrases and their protocols from `collab-contract.md`:
   `OPEN SESSION`, `SAVE SESSION`, and `CLOSE SESSION`.
3. The kanban board is empty — this is a new project. Wait for my direction before
   drafting plans or tasks.
```

For existing projects, it also instructs the agent to do a non-destructive recon pass — read the codebase, understand the structure, and populate `context.md` — before doing anything else.

---

## Step 3: Start your agent

### Claude Code

Open a terminal in your project directory:

```bash
cd ~/code/my-project
claude
```

Paste the contents of `.collab/initial-prompt.md` as your first message.

Claude Code will read the workspace, internalize the contract and session protocols, and confirm it's ready. For existing projects, it will do the recon pass and then wait for your direction. For new projects, it will acknowledge the empty board and wait.

### Other agents

The same process applies to any agent that reads files — Codex, Gemini, Cursor, Windsurf, etc. Paste the initial prompt, let the agent read the workspace, and proceed from there.

---

## Understanding context windows — the most important thing

Here's something that trips up a lot of people coming from standard chatbots: **AI agents don't have persistent memory.**

When you close a Claude.ai conversation and open a new one, it doesn't remember what you talked about before. It has no access to previous conversations — each session starts completely fresh. AI coding agents work the same way. Every time you start a new session, the agent is starting from zero.

This is fundamentally different from working with a human collaborator, who carries context in their head between meetings. With an AI agent, every session is like briefing a new contractor who has never seen your project before.

**Without scaffy:** You're re-explaining your project every session. What language, what framework, what you're building, where you left off, what's done and what's not. The agent might make reasonable assumptions, but they're guesses — and wrong guesses cause wasted work or broken code.

**With scaffy:** You hand the agent the `.collab/` workspace and say "read this first." In two minutes, it knows the tech stack, the current task state, what happened last session, and what the rules are. The briefing is already written.

The session protocols (`OPEN SESSION`, `SAVE SESSION`, `CLOSE SESSION`) are how you keep that briefing folder current.

---

## The session protocols

These are trigger phrases defined in `collab-contract.md`. When you type one of them exactly, the agent executes a specific protocol. They're not conversational — they're commands.

### `OPEN SESSION`

Type this at the start of any session after the first.

**What the agent does:**
1. Reads the most recent 1-2 session summaries in `.collab/session-summaries/`
2. Reads `kanban-board.md` for current task state
3. Reads `context.md` for stable project facts
4. Delivers a resume: what was accomplished last session, what's in progress or blocked, what's up next, any open questions

**Why it matters:** This is how the agent picks up exactly where you left off. Without it, you're starting cold every time. With it, you're back in context in about 30 seconds.

---

### `SAVE SESSION`

Type this at any point mid-session — especially before a long stretch of work, or if you sense the context window getting full.

**What the agent does:**
1. Writes a session summary to `.collab/session-summaries/` (new file, never overwrites)
2. Updates `kanban-board.md` to reflect current task state
3. Confirms the checkpoint was saved, then continues the session

**Why it matters:** Context windows have limits. Long sessions accumulate a lot of back-and-forth, and at some point older context starts getting pushed out. A mid-session save means that even if the session dies unexpectedly or the context degrades, the next `OPEN SESSION` can reconstruct where you were.

Think of it like hitting Ctrl+S on a document. You don't wait until you're done — you save as you go.

---

### `CLOSE SESSION`

Type this when you're done for the session.

**What the agent does:**
1. Writes a session summary to `.collab/session-summaries/`
2. Updates `kanban-board.md` — moves completed tasks to Done, updates in-progress statuses, adds newly discovered work to Inbox or Backlog
3. Confirms completion

**Why it matters:** This is the write-back step. Everything that happened during the session gets distilled into a summary that the next `OPEN SESSION` will read. Skip this and the next session starts with stale context — the agent won't know what you finished, what's in progress, or what came up.

---

## The rhythm

Once you're in the flow, a working session looks like this:

```
1. Open your terminal, navigate to the project
2. Start your agent (e.g., claude)
3. Type: OPEN SESSION
4. Agent reads the workspace, delivers a resume
5. You say: "Let's pick up where we left off on TASK-007"
6. Work happens
7. Mid-session (optional): SAVE SESSION
8. More work
9. Done for the day: CLOSE SESSION
10. Agent writes the summary and updates the board
```

That's it. The overhead is low — maybe two minutes at the start and two at the end. What you get back is a project where any agent (or any person) can get oriented in seconds, and where no work disappears into the void because a chat window closed.

---

## Tips for better sessions

**Be specific with OPEN SESSION.** After the agent delivers the resume, tell it exactly what you want to work on. "Let's continue TASK-007" is better than "okay, what should we do?" Agents are responsive — they follow your direction better than they lead.

**Don't skip CLOSE SESSION.** It feels optional when you're tired or in a hurry. It's not. The summary is what makes the next session fast.

**Use the ideas directory.** If something comes up during a session that's worth tracking but isn't the current focus, tell the agent to drop it in `.collab/ideas/`. Don't let it get lost in the chat history.

**Keep context.md current.** When something significant changes — new dependency, refactored entry point, changed conventions — update `context.md` during the session. It's the reference that never gets stale.
