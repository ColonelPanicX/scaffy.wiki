# Brainstorms and project plans

Two places for work that isn't a ticket yet: `brainstorms/` for ideas, and `project-plans/` for
work big enough to need a plan. The rule for both: **nothing becomes a kanban task without your
approval.**

---

## Brainstorms

`.collab/brainstorms/` is where ideas go when you don't want to lose them but aren't ready to
commit to them. Nothing in it has to go anywhere. Ideas can sit, evolve slowly, or be parked
for good.

### One idea: `/scaffy brainstorm <title>`

Creates `.collab/brainstorms/<title>.md` from `.collab/templates/brainstorm-template.md` and starts
workshopping: the agent asks what the idea is, fills in the sections with you, and adds a dated
entry to the **Discussion Log**. Run it again with the same title to pick up where you left off.

Status moves through `drafting` → `workshopping` → `parked` or `graduated`. When an idea becomes a
ticket, note the issue number in the file and leave it in place as the record.

`/scaffy brainstorm` with no title lists every brainstorm with its status.

You don't need the skill for this. Write a file in `brainstorms/` however you like and tell your
agent "look at this idea, does it have legs?"

### An open question: `/scaffy brainstorm session <topic>`

For a question with many possible answers ("how should we handle offline mode?", "what should v2
focus on?"), a session gets you from a blank page to a shortlist. The agent facilitates five
phases and writes `.collab/brainstorms/<topic>-session-MM.DD.YYYY.md` as it goes.

First it asks how deep to go: **quick** (about 15 minutes, around 10 ideas), **standard** (about
30 minutes, around 20 ideas, the default) or **deep** (no cap). Then the phases:

1. **Frame.** Agree the question, the constraints, and what a good outcome looks like. If the
   North Star is agreed, the framing includes a North Star check. You confirm the framing before
   moving on.
2. **Diverge.** You go first, so your ideas aren't anchored by the agent's. Then the agent adds
   ideas from angles you haven't covered. Nothing is judged in this phase.
3. **Cluster.** Group the ideas into themes and name them.
4. **Converge.** Agree on criteria (by default: fits the question, effort, risk, North Star fit,
   each High/Medium/Low), rate the strongest candidates, and you pick the shortlist.
5. **Close.** Open questions and proposed next steps. Status is set to `complete`.

The file is saved after every phase, so if a session is interrupted you can resume it. Shortlisted
ideas can become their own brainstorm files or a project plan, but only when you say so.

---

## Project plans

`.collab/project-plans/` is for work that's too big to live on the board alone: a redesign, a
migration, a multi-release feature.

`/scaffy project plan <title>` creates a plan from `.collab/templates/project-plan-template.md`
and works through it with you: the goal, background, phases with their tasks, risks and
dependencies, and open questions. Status: `draft` → `active` → `complete` or `archived`.

`/scaffy project plan` with no title lists every plan with its status.

Plans are living documents; update them as phases finish and scope changes. Tasks from a plan go
onto the board when you approve them.

---

## Which one?

| You have... | Use |
|---|---|
| A half-formed thought | `brainstorm <title>` |
| A question and no clear answer | `brainstorm session <topic>` |
| A decided direction that needs phases and tasks | `project plan <title>` |
| A small, clear piece of work | Just put it on the board |
