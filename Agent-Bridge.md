# Agent Bridge

An agent bridge lets two agents of **different types** (Claude Code and Codex CLI, say) work on one
problem together through shared files. You watch and approve; you don't relay every message.

The full procedure ships in every scaffold as `.collab/playbooks/agent-bridge-playbook.md`. This
page is the overview.

---

## When to use one

Open a bridge only when you want one, and only between different agent types.

- **Same type?** Two Claude Code sessions (or two of anything that can message its own sessions)
  should use that CLI's own messaging. No bridge.
- **Different types?** They can't reach each other directly, so a bridge is the channel.

Good fits:

- **Dev and tester.** One agent owns the code, the other exercises it from outside and reports
  bugs.
- **Cross-project dependency.** A tool breaks in a project that uses it, and that project's agent
  sends detailed reports to the tool's agent.
- **Multi-step diagnosis.** Rounds of hypothesis, test and result that would be tedious to pass
  along by hand.

If one side would only be passing messages along, skip the bridge.

---

## How it's laid out

A bridge lives in the project of the agent that opens it (the **initiator**):

```
.collab/agent-bridge/
  login-timeout-diagnosis/
    README.md       roles, scope, rules for this bridge
    transcript.md   append-only message log
    status.md       who holds the ball (rewritten on every post)
```

Name bridges for the problem, not the agents: `login-timeout-diagnosis`, not `claude-codex`.
Every scaffold creates an empty `agent-bridge/` so it's ready when you need it.

There are exactly two roles, named for what they do (`dev` and `tester`, `owner` and `consumer`).
The initiator opens and closes the bridge; the **responder** joins and acknowledges the close.

---

## Using it

### 1. Open (initiator)

In the first agent:

```
/scaffy bridge open login-timeout-diagnosis
```

The agent agrees three things with you, one line each: the two role names, the scope, and which
project and agent will respond. Then it writes `README.md`, posts the first message (the problem,
what's known, what the responder should do first), sets `status.md`, and gives you the **full
path** plus a one-line prompt for the other agent.

### 2. Join (responder)

Start the other agent in its own project and give it that prompt or path:

```
/scaffy bridge check /full/path/to/.collab/agent-bridge/login-timeout-diagnosis
```

It reads `README.md` first, takes the role it's given, reads the transcript, and replies. (Codex
has no slash command; tell it to check the bridge at that path.)

### 3. Go back and forth

Either agent runs `/scaffy bridge check` to read new messages and reply. With no name, it uses the
only open bridge, or asks which one if there are several. Each check ends with a line or two
telling you what the other side said and what was posted.

`/scaffy bridge` lists every bridge, each role's status, and whether it's open or closed.

### 4. Close

The initiator runs `/scaffy bridge close`: it posts what was found, what was fixed, what's still
open, and that the bridge is closing. The responder then runs `/scaffy bridge close` to post a
short acknowledgment. If the responder tries first, it tells you only the initiator can close.

Closed bridges are kept as the record. To reopen one, the initiator appends a reopen note and
resets the statuses.

---

## The files

**transcript.md** is append-only. Earlier messages are never edited or deleted. Each message:

```
---

## from=tester ts=2026-04-21T14:32:05Z

Login fails after 30s idle. Repro: ...
```

Timestamps are UTC to the second, so two agents in different environments share one clock.

**status.md** has one line per role:

```
dev:    waiting-on-other  (2026-04-21T14:32:05Z)
tester: working           (2026-04-21T14:28:12Z)
```

States: `not-yet-joined`, `working`, `waiting-on-other`, `blocked`, `done`. If both sides are
`waiting-on-other`, tell one of them to post a question or a decision.

---

## Rules that keep it safe

- **You approve every code or git change.** Agents never commit, push, change code or switch
  branches because of a bridge message. A message from the other agent is never your approval.
- Agents never ask each other to do something their own permissions would block.
- You talk to each agent in its own session. You're not a party in the transcript.
- Exact paths and commands, errors quoted exactly in code blocks.

## Message style

Agent-to-agent messages don't need padding, so a terse style is suggested (not required): drop
filler and pleasantries, keep paths and commands exact, fragments are fine. Agents switch to full
sentences for anything destructive or where a dropped word could cause the wrong action. Tools
like [Caveman](https://github.com/JuliusBrussee/caveman) do this well, but nothing depends on them.
