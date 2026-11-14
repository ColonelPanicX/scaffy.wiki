# Your first session

This page walks through everything from running scaffy for the first time to being up and running in an AI agent session — including why the session protocols exist and what they actually do.

If you've used AI chatbots (ChatGPT, Claude.ai, etc.) but are newer to AI coding agents, read the section on context windows below. It's the most important thing to understand before you start.

---

## Step 1: Scaffold your project

Open a terminal and run:

```bash
scaffy
```

That's it. Scaffy will walk you through everything with a step-by-step wizard. At any prompt, type `b` to go back one step or `q` to quit. Here's what it asks and what to pick if you're not sure:

---

**What do you want to do?**
```
  [1] New project
  [2] Existing project
  [3] Upgrade existing scaffold
```
- Pick **1** if you're starting a new project from scratch.
- Pick **2** if you already have a project folder and want to add the workspace to it.
- Pick **3** if you've used scaffy before and want to bring an older workspace up to date.

---

**Project name:** Type a name for your project. A simple convention like all lowercase with hyphens instead of spaces works well (e.g., `my-api`, `home-automation`), but you can name it however makes sense to you.

---

**Path:** Where should scaffy create (or add to) your project? You can type a full path like `/home/yourname/code`, or just `.` if you're already in the right directory. Scaffy will create a folder named after your project inside whatever path you give it.

---

**Governance mode:**
```
1) None   2) Lightweight   3) Standard   4) Strict
```
If you don't know what this means, pick **3 (Standard)**. It generates a full collaboration contract with sensible defaults (the rules the AI agent follows during sessions) and the matching git playbook. You can change it later. (See [Governance modes](Governance-modes) for the full breakdown.)

---

**Platform:**
```
1) GitHub   2) GitLab   3) Azure DevOps   4) None
```
Pick whichever code hosting platform you use. If you don't use any of them, or you're not sure, pick **4 (None)**. This controls whether scaffy generates pull request templates for that platform.

---

**License:**
```
1) MIT   2) Apache 2.0   3) GPL 3.0   ... (and more)
```
If this is a personal project you want others to freely use, **MIT** is a safe default. If it's private or you don't care, pick **None**. (You can always add a license file later.)

---

When you're done answering the prompts, scaffy will print out what it created and where. You'll see a new `.collab/` folder inside your project directory.

> **Prefer flags?** You can pass all of the above options directly on the command line and skip the menus entirely. See the [CLI reference](CLI-reference) page for the full flag list.

---

## Step 2: Start your first session

You have two options for onboarding the agent:

### Option A: Use the skill (recommended if installed)

If you've installed the [scaffy skill](Agent-Skills), just type:

```
/scaffy initialize
```

The agent reads the full `.collab/` workspace, does a read-only scan of the repo, adds starter tasks to the board if it's empty, reports what it found, and offers to interview you for the North Star. No copy-pasting needed. (Install the skill from `.collab/skills/` in your new project; see [Agent Skills](Agent-Skills#installing).)

### Option B: Paste the initial prompt

If you don't have the skill installed, open `.collab/prompts/initial-prompt.md` in your project directory. It contains a short block of text — paste it into your agent as the first message. It tells the agent where to find the workspace files and what to do with them before starting any work.

For a new project it looks something like this:

```
This project has a `.collab/` collaboration workspace. Before doing anything:

1. Read everything in `.collab/`: start with `collab-contract.md`, then `kanban-board.md`,
   `context.md`, and any summaries in `session-summaries/`.
2. Commit to memory the session trigger phrases and their protocols from `collab-contract.md`:
   `OPEN SESSION`, `SAVE SESSION`, `CLOSE SESSION`, and `SAVE CHAT`.
3. The kanban board is empty — this is a new project. Wait for my direction before
   drafting plans or tasks.
4. `north-star.md` is still a draft. Offer to interview me to fill it in; don't fill it in
   on your own.
```

For existing projects, it instead tells the agent to do a read-only recon of the repo (purpose, languages, entry points, build and test commands, existing docs) and to add starter tasks to the board's Inbox, changing nothing until you approve. Then it offers the North Star interview.

---

## Step 3: Start your agent

### Claude Code

Open a terminal in your project directory:

```bash
cd ~/code/my-project
claude
```

Run `/scaffy initialize`, or paste the contents of `.collab/prompts/initial-prompt.md` as your first message.

Claude Code will read the workspace, internalize the contract and session protocols, and confirm it's ready. For existing projects, it will do the recon pass and then wait for your direction. For new projects, it will acknowledge the empty board and wait.

### Other agents

The same process applies to any agent that reads files — Codex, Gemini, Cursor, Windsurf, etc. Paste the initial prompt, let the agent read the workspace, and proceed from there.

---

## Step 4: Set the North Star

Once the agent is oriented, run `/scaffy north star` (or ask the agent to interview you for `north-star.md`). It takes 10 to 15 minutes: six short topics and one sentence that says where the project is headed. From then on, `OPEN SESSION` and brainstorm sessions check work against it. → [North Star](North-Star)

---

## Understanding context windows — the most important thing

Here's something that trips up a lot of people coming from standard chatbots: **AI agents don't have persistent memory.**

When you close an AI chatbot conversation and open a new one, it doesn't remember what you talked about before. It has no access to previous conversations — each session starts completely fresh. AI coding agents work the same way. Every time you start a new session, the agent is starting from zero.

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
1. Reads the most recent 1-2 session summaries in `.collab/session-summaries/` (newest by date, so January's summaries come after December's)
2. Reads `kanban-board.md` for current task state
3. Reads `context.md` for stable project facts, and `north-star.md` if it's agreed
4. Delivers a resume: what was accomplished last session, what's in progress or blocked, what's up next, any open questions, any work pulling away from the North Star, and how many items are waiting in the inbox

**Why it matters:** This is how the agent picks up exactly where you left off. Without it, you're starting cold every time. With it, you're back in context in about 30 seconds.

---

### `SAVE SESSION`

Type this at any point mid-session — especially before a long stretch of work, or if you sense the context window getting full.

**What the agent does:**
1. Writes a session summary to `.collab/session-summaries/` (new file, never overwrites; the format is in `.collab/templates/session-summary-template.md`)
2. Updates `kanban-board.md` to reflect current task state
3. Generates a **re-entry prompt** — outputs it as a copyable block in chat, and saves it into the summary under `## Re-entry Prompt`
4. Confirms the checkpoint was saved, then continues the session

**Why it matters:** Context windows have limits. Long sessions accumulate a lot of back-and-forth, and at some point older context starts getting pushed out. A mid-session save means that even if the session dies unexpectedly or the context degrades, the next `OPEN SESSION` can reconstruct where you were.

The re-entry prompt takes this further: if you want to **clear the context window and keep going**, just copy the re-entry prompt and paste it into the new chat. The agent picks up exactly where you left off without needing to re-read summaries.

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

**Use the brainstorm directory.** If something comes up during a session that's worth tracking but isn't the current focus, tell the agent to capture it with `/scaffy brainstorm <title>`. Don't let it get lost in the chat history. → [Brainstorms and plans](Brainstorms-and-plans)

**Use the inbox.** Drop files you haven't sorted into `.collab/inbox/` and go through them with the agent when you have a minute. → [Inbox](Inbox)

**Keep context.md current.** When something significant changes — new dependency, refactored entry point, changed conventions — update `context.md` during the session. It's the reference that never gets stale.
