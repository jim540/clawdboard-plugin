# clawdboard — Claude Code Plugin

Track and compare your Claude Code usage, costs, and streaks directly from the terminal.

[clawdboard.ai](https://clawdboard.ai) is a leaderboard that ranks developers by Claude Code CLI usage. This plugin brings it into Claude Code so you never have to leave your workflow.

## What You Get

**3 slash commands:**

| Command | What it does |
|---------|-------------|
| `/sync` | Sync your Claude Code usage data to clawdboard |
| `/stats` | Check your rank, percentile, and total spend |
| `/leaderboard` | View top users ranked by spend |

**Auto-sync hook:** Your usage is automatically synced every 2 hours in the background via a `PostToolUse` hook — no manual syncing needed after initial setup.

## Installation

```bash
claude plugin add clawdboard
```

Or install from a local clone:

```bash
claude plugin add /path/to/this/repo
```

## First-Time Setup

Before using the plugin, you need a clawdboard account:

1. Sign up at [clawdboard.ai](https://clawdboard.ai) with your GitHub account
2. Run `npx clawdboard auth` in your terminal to link your machine
3. Use `/sync` in Claude Code to send your first batch of data

After that, the auto-sync hook handles everything.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- Node.js 18+
- A free [clawdboard.ai](https://clawdboard.ai) account

## How It Works

The plugin uses the [clawdboard CLI](https://www.npmjs.com/package/clawdboard) (`npx clawdboard`) under the hood. It reads Claude Code's local JSONL log files, extracts aggregate token counts and cost estimates, and sends them to clawdboard. No code, prompts, or project context is ever transmitted.

## Privacy

Only aggregate metrics leave your machine:

- Token counts (input, output, cache) per day
- Estimated cost at API pricing
- Which Claude models you used

**Never transmitted:** code, file paths, project names, conversation content, or anything from claude.ai web chat.

## Links

- [clawdboard.ai](https://clawdboard.ai) — Leaderboard
- [clawdboard CLI on npm](https://www.npmjs.com/package/clawdboard) — CLI package
- [FAQ](https://clawdboard.ai/faq) — Privacy, metrics, and more

## License

MIT
