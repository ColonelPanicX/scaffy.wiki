# Optional Enhancements

Nothing in scaffy is mandatory. The `.collab/` workspace is a starting point — every file, every convention, every protocol is yours to adjust, extend, or ignore.

This page collects enhancements that some users find valuable but that don't belong in the default scaffold. Each one is a short recipe: why you'd want it, and how to add it.

---

## Auto-save chat log on CLOSE SESSION

**Why you'd want it:** Every time you close a session with your AI agent, the full conversation gets exported to `.collab/chat-logs/` as a Markdown file. Useful if you want a searchable, persistent record of what was discussed — not just the summary.

**What it requires:** scaffy installed on PATH (`pipx install scaffy-collab`). `--save-chat` works for Claude Code, Codex CLI and Gemini CLI.

**How to add it:** In your project's `.collab/collab-contract.md`, find the `CLOSE SESSION` block and add one line:

```
Before closing, run `scaffy --save-chat` to export this chat to `.collab/chat-logs/`.
```

Your agent will run it as part of the close-out sequence from that point on. (Note that `scaffy --upgrade --force` replaces the contract; re-add the line from the backup afterward.)

**Tips:**
- Run `scaffy --list-chats` to see recent sessions. To save a specific older session: `scaffy --save-chat --session-id <prefix>` (e.g. `559aacce`)
- The `--cli` flag lets you specify the agent explicitly (`--cli claude`, `--cli codex`, `--cli gemini`). If omitted, scaffy auto-detects.
- Chat logs are gitignored by default — they stay local.

---

## More to come

Have an enhancement worth sharing? Open an issue or PR on the [scaffy repo](https://github.com/ColonelPanicX/scaffy).
