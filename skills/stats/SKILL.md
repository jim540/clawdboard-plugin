---
name: stats
description: Check your clawdboard rank, percentile, and total Claude Code spend. Use when the user asks about their rank, stats, or leaderboard position.
argument-hint:
allowed-tools: Bash
user-invocable: true
---

Run the following command to fetch the user's clawdboard rank:

```
npx clawdboard rank
```

Display the output to the user. If the command fails with an auth error, tell the user to run `npx clawdboard auth` in their terminal first to link their GitHub account.
