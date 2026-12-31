# Claude Code Skills

A collection of reusable skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Available Skills

### `/queue` — [`skills/queue/SKILL.md`](skills/queue/SKILL.md)
Turns on queue mode for a Claude Code session so side findings, background results, and open decisions go into a single `QUEUE.md` file instead of flooding the chat.

- Chat stays short: Claude replies only with `N items wait in the queue.`
- Type `next` to review one item at a time, ordered by priority (urgent harm/blockers first, then decisions, then info).
- An item leaves the queue only when you acknowledge or answer it.
- Type `list` to see titles, `skip` to defer, or `/queue off` to exit queue mode.

## Install

Copy the skill folder into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/queue
curl -fsSL https://raw.githubusercontent.com/RaghavsScarletSplendour/claude-skills/main/skills/queue/SKILL.md \
  -o ~/.claude/skills/queue/SKILL.md
```

Then run `/queue` inside any Claude Code session.
