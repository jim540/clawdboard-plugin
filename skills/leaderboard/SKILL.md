---
name: leaderboard
description: View the clawdboard leaderboard with top users ranked by spend. Use when the user asks to see the leaderboard, rankings, or top users.
argument-hint:
allowed-tools: Bash
user-invocable: true
---

Run the following command to display the leaderboard:

```
npx clawdboard leaderboard
```

Display the output to the user. If they want a different time period, re-run with `--period week`, `--period month`, or `--period ytd`. To show more users, use `--limit 20`.

If the command fails with a connection error, the clawdboard server may be down.
