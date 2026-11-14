# Inbox

`.collab/inbox/` is a drop zone. Put anything that might be useful to the project there before you
know where it belongs: notes, exports, screenshots, specs, a PDF someone sent you, a log you want
an agent to look at.

---

## How it works

1. Drop files into `.collab/inbox/`. No naming rules, no structure.
2. When you're ready, ask your agent to go through it with you: *"Let's sort the inbox."*
3. For each item, the agent proposes what to do with it: move it somewhere in the project, turn it
   into a brainstorm, add facts to `context.md`, put a task on the board, or leave it.
4. Nothing is moved, changed or deleted without your approval.

Where things end up is between you and your agent. scaffy doesn't prescribe a folder for each kind
of file.

`OPEN SESSION` mentions how many items are waiting, but it doesn't sort them unless you ask.

---

## Coming from 1.x

The inbox replaces `supporting-artifacts/`. `scaffy --upgrade` renames the folder, or, if you
already have an `inbox/`, moves each item across. An item whose name is already taken in the inbox
stays where it is and is reported so you can move it by hand. → [Upgrading from 1.x](Upgrading-from-1.x)
