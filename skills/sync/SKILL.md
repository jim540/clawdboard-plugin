---
name: sync
description: Manually sync your Claude Code usage data to clawdboard. Use when the user asks to sync, upload, or update their stats.
argument-hint:
allowed-tools: Bash
user-invocable: true
---

Run the following command to sync usage data to clawdboard:

```
npx clawdboard sync
```

Display the output to the user. If it reports days synced, confirm success. If it fails with an auth error, tell the user to run `npx clawdboard auth` in their terminal first.
