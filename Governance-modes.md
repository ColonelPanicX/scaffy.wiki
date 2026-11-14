# Governance modes

Scaffy offers four governance modes. Pick the one that matches how much structure you actually want — not how much you think you should want.

You set the mode once at scaffold time with `--governance`. It gets recorded in `project.yaml` and shapes what gets written into `collab-contract.md` (the rules your agent follows).

---

## None

**For:** You want the workspace basics — session memory, a task board, a context file — without any process overhead.

**What you get:**
- The full `.collab/` directory structure
- No rules or guardrails in `collab-contract.md`
- No agent behavior constraints beyond "read the workspace first"

**When to use it:**
- You know what you're doing and you'll define your own conventions
- You're experimenting and don't want a process layer yet
- You're scaffolding a project for someone else who will configure it themselves

**Honest take:** None mode is a blank slate. It's not "no governance" in the sense of chaos — you're still getting the task board and session logs. It's just that there are no enforced rules around how they're used. Great if you're a self-directed person who finds process templates annoying. Not great if you want your agent to operate with any consistency over time.

---

## Lightweight

**For:** Solo projects, prototypes, and early-stage work where you want some structure without ceremony.

**What you get:**
- A collab contract with minimal guardrails
- "Write things down" as the primary expectation
- Kanban is encouraged but loosely enforced
- Session summaries expected but not gate-checked

**When to use it:**
- Weekend projects and side experiments
- The "I just want to try something" phase
- You're working alone and don't need the full coordination layer
- You want to be able to move fast and add rigor later

**Honest take:** This is the mode for people who know structure is useful but aren't ready to commit to a full workflow. You get the filing cabinet without the filing system. Most solo projects start here and graduate to Standard once they become real.

---

## Standard

**For:** Active projects, small teams, anything you're taking seriously.

**What you get:**
- A collab contract with clear rules: no destructive commands without approval, ideas don't become tasks without sign-off, session logs are required
- Kanban is the source of truth — tasks are tracked, statuses are kept current
- `OPEN SESSION` / `SAVE SESSION` / `CLOSE SESSION` protocols are enforced
- Session summaries are written at every close
- WIP limit of ~3 items in progress at a time

**When to use it:**
- You're building something you actually care about
- You want an agent you can hand context to and trust it will operate predictably
- Small teams where multiple people (or agents) might touch the same project
- Projects you'll come back to after a break and need to resume quickly

**Honest take:** Standard is the recommended default for most projects. It's where the scaffy workflow really pays off — session continuity, clear task state, an agent that behaves consistently. The process overhead is real but it's also pretty light once you're in the rhythm of it.

---

## Strict

**For:** Regulated environments, compliance-sensitive work, team projects with accountability requirements.

**What you get:**
- Everything in Standard, plus:
- Full audit trail requirements
- Structured decision logging in `audit/`
- Explicit approval gates before significant changes
- Tighter constraints on what an agent can do autonomously
- Review checkpoints built into the contract

**When to use it:**
- Government or enterprise projects with audit requirements
- Work where someone other than you needs to verify what happened and why
- Projects where the cost of an unreviewed agent action is high
- Anything that will be handed off to another team or audited after the fact

**Honest take:** Strict mode is for when the stakes are high enough that "it was an AI agent" isn't a sufficient explanation for something going wrong. If you're in a FISMA, FedRAMP, or similar environment, this is your mode. The overhead is real — this is not a casual development mode — but for the work it's designed for, that overhead is the point.

---

## Comparing modes at a glance

| Feature | None | Lightweight | Standard | Strict |
|---|---|---|---|---|
| `.collab/` workspace | ✓ | ✓ | ✓ | ✓ |
| Kanban board | ✓ | ✓ | ✓ | ✓ |
| Session summaries | — | encouraged | required | required |
| Agent guardrails | — | minimal | standard | strict |
| Audit trail | — | — | — | required |
| Approval gates | — | — | — | required |
| Idea-to-task gate | — | — | required | required |
| WIP limit | — | — | ~3 | ~3 |

---

## Governance playbooks

Each mode has a matching execution playbook. scaffy writes **only the one for your mode** to `.collab/playbooks/`:

| Mode | Playbook |
|---|---|
| Lightweight | `git-governance-lightweight.md` |
| Standard | `git-governance-standard.md` |
| Strict | `git-governance-strict.md` |

These playbooks translate the mode's principles into concrete steps — starting work, committing, opening PRs, merging, and hotfix paths. The companion reference, `.collab/playbooks/git-guidelines.md`, explains the *why* behind each mode; the playbooks cover the *how*.

There is no playbook for None mode — the intentional absence of process is the point.

---

## Upgrading your governance mode

Governance mode is recorded in `project.yaml`. To move from Lightweight to Standard (or any other change):

1. Edit `governance_mode` in `.collab/project.yaml`.
2. Run `scaffy --upgrade --force`. This writes the new mode's contract and adds its playbook. The old contract is backed up to `.collab/.upgrade-backups/<timestamp>/`, and your board, context and North Star aren't touched.
3. Read the new `collab-contract.md` to check the rules fit where the project is now. The previous mode's playbook stays in `playbooks/`; delete it if you don't want it.
