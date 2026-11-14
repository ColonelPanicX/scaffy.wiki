# North Star

`.collab/north-star.md` is one page on where the project is headed. It's the document an agent
checks when it has to decide what matters, and the one you check when a project starts to sprawl.

Every scaffold ships it as a `draft`. Agents don't fill it in on their own; they offer to
interview you.

---

## What's in it

| Section | What it answers |
|---|---|
| **North Star** | One sentence: where the project is headed and why it matters |
| Problem | What's wrong or missing today, and for whom |
| Who It's For | The primary users or beneficiaries |
| What Success Looks Like | Observable outcomes, not features |
| Non-Goals | What the project deliberately won't do, even if asked |
| Guiding Principles | Three to five rules for making trade-offs |
| Off-Course Signals | Warning signs that work is drifting away from the North Star |

Plus a status (`draft` or `agreed`), created and last-revised dates, and a revision log.

---

## Drafting it: `/scaffy north star`

The agent runs a short interview:

1. **It reads first:** `context.md`, the board and any project plans, so it can suggest answers
   instead of starting cold.
2. **It shows the agenda:** the six topics, then the sentence, about 10 to 15 minutes, so
   you know what's coming before the first question.
3. **One topic at a time.** It asks, listens, and writes your answer into the file straight away,
   replacing the placeholder comment. If you stop halfway, the file holds what you've covered.
4. **The sentence comes last**, drawn from your answers (the agent offers two or three options).
   If you offer one early, it's saved as a working draft and checked against the later answers.
5. **Read-back.** The agent reads the whole page back and pushes back on vague success criteria
   and on non-goals that contradict the rest.
6. **You agree it.** The status becomes `agreed`, the fill-in instruction is removed, and an
   `Agreed` row goes in the revision log.

Without the skill, ask your agent to interview you for `north-star.md` one topic at a time; the
contract has the same rules.

## Reviewing it

Run `/scaffy north star` again on an agreed file and the agent switches to review: a short
summary, the date it was last revised, and a question about what prompted the review. Proposed
changes are shown as exact edits first, written only when you approve them, and logged with a
dated revision-log row.

---

## What it changes once agreed

- **`OPEN SESSION`** reads it and points out work on the board that pulls away from it.
- **Brainstorm sessions** use it in the framing phase and score ideas on "North Star fit".
- **Plans and priorities:** agents check them against it and say so when something conflicts,
  rather than quietly going along.
- **Upgrades** never touch it, with or without `--force`.

While it's still a draft, agents skip it so they don't treat placeholders as direction.

---

## Tips

- Keep the sentence short enough to remember. "A single-script tool that builds one self-contained
  `.collab/` directory where humans, agents, and working sessions hand off work without losing
  context" is about the upper limit.
- Non-goals matter more than they look. They're what stop an agent from "helpfully" growing the
  project in a direction you didn't want.
- Revisit it when the project changes direction, not on a schedule.
