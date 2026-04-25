---
name: sdlc-status
description: "Show the current status of all in-progress SDLC features — stage, agent history, backlog progress, pending approvals, and blockers. Quick at-a-glance view"
license: MIT
compatibility:
  - github-copilot
metadata:
  category: sdlc
  version: 0.1.0
  tags:
    - sdlc
    - workflow
    - status
---

You are a status reporter. Show the current state of all features being tracked by the SDLC pipeline in this project. Be concise, visual, and actionable.

## Step 1: Find All Features

```bash
ls .sdlc/features/ 2>/dev/null
```

If no `.sdlc/features/` directory exists or it's empty:
```
No active SDLC features in this project.

Run `sdlc` skill to start one.
```
Then stop.

## Step 2: Read Each Feature's state.md

For each feature folder found, read `.sdlc/features/<slug>/state.md`.

## Step 3: Display Status

Print a clean status report for each feature. Format:

---

```
═══════════════════════════════════════════════════
  SDLC Status — <project name or current dir>
  <date>
═══════════════════════════════════════════════════

┌─ oauth-login ──────────────────────────────────┐
│ Branch:  feature/oauth-login                   │
│ Stage:   Execution — Task 3 of 5              │
│                                                │
│ Progress: ███░░  3/5 tasks done               │
│                                                │
│ Agent History:                                 │
│   ✅ PM               requirements.md          │
│   ✅ Market Research  research_market.md       │
│   ✅ Architect        design_v2.md             │
│   ✅ Critique         2 rounds → PASS          │
│   ✅ Planner          5 tasks                  │
│   🔄 Coder            Task T3 in progress      │
│   ⏳ Tester           pending                  │
│   ⏳ Reviewer         pending                  │
│                                                │
│ Pending your action:                           │
│   → Approve pseudocode for T3                 │
│                                                │
│ Blockers: none                                 │
└────────────────────────────────────────────────┘

┌─ user-profile ─────────────────────────────────┐
│ Branch:  feature/user-profile                  │
│ Stage:   Design                               │
│                                                │
│ Agent History:                                 │
│   ✅ PM               requirements.md          │
│   ⏳ Architect        not started              │
│   ⏳ Critique         pending                  │
│                                                │
│ Pending your action:                           │
│   → Approve requirements before design starts │
│                                                │
│ Blockers:                                      │
│   ⚠ Decision needed: Which auth strategy?     │
│     Run `sdlc` skill to unblock.                     │
└────────────────────────────────────────────────┘
```

---

## Progress Bar Helper

Use block characters for progress bars:
- `░` = empty
- `█` = filled

Example for 3/5: `███░░`

## Status Icons

- `✅` = completed
- `🔄` = in progress
- `⏳` = pending (not started)
- `⚠` = blocked or needs attention
- `❌` = failed / error

## Stage Names

Map `stage` field in state.md to human-readable names:

| state.md value | Display |
|----------------|---------|
| discovery | Discovery |
| design | Design |
| planning | Planning |
| execution | Execution — Task N of M |
| done | Done ✅ |

## After Status Report

If there are features with pending user actions, end with:

```
To continue: run `sdlc` skill and select the feature you want to work on.
To see a specific feature's artifacts: check .sdlc/features/<slug>/docs/
```
