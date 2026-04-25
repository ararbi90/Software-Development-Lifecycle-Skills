# claude-sdlc

> A multi-agent software development lifecycle pipeline built as native Claude Code skills.

One slash command. Nine specialized agents. From idea to reviewed code.

```
/sdlc
```

---

## What Is This?

`claude-sdlc` is a collection of Claude Code skills that orchestrate a full software development lifecycle using specialized AI agents. Each agent has a single job, writes its output to a versioned artifact file, and hands off to the next. You stay in control at every gate.

No external servers. No separate UI. Just Claude Code and your terminal.

---

## Agents

| Agent | Slash Command | Role |
|---|---|---|
| **Orchestrator** | `/sdlc` | Entry point — start new feature or resume existing |
| **PM** | `/sdlc-pm` | Gathers requirements through conversation |
| **Market Researcher** | `/sdlc-researcher-market` | Competitive analysis, user needs, trends |
| **Technical Researcher** | `/sdlc-researcher-tech` | Libraries, APIs, patterns, security advisories |
| **Architect** | `/sdlc-architect` | System design with tech stack recommendations |
| **Critique** | `/sdlc-critique` | Reviews and challenges the design |
| **Planner** | `/sdlc-planner` | Breaks design into a prioritized task backlog |
| **Coder** | `/sdlc-coder` | Writes pseudocode then implementation, task by task |
| **Tester** | `/sdlc-tester` | Writes and runs tests after code is approved |
| **Reviewer** | `/sdlc-reviewer` | Code review against design, security, and quality |
| **Status** | `/sdlc-status` | Shows current feature state at a glance |

Each agent skill can be invoked standalone to re-run just that step on an existing feature.

---

## How It Works

```
/sdlc
 │
 ├─ Scan codebase (README, CLAUDE.md, package.json, folder structure)
 ├─ Resume existing feature  ──OR──  Start new feature
 │
 ▼
┌─────────────────────────────────────────────────────────────┐
│  PHASE 1 — DISCOVERY                                        │
│                                                             │
│  PM (interactive conversation)                              │
│   └──→ Market Researcher (if market research needed)        │
│         └── loops until PM has enough signal                │
│  PM writes requirements.md                                  │
│                                                             │
│  ★ GATE: You approve requirements before anything starts    │
└─────────────────────────────────────────────────────────────┘
 │
 ▼
┌─────────────────────────────────────────────────────────────┐
│  PHASE 2 — DESIGN                                           │
│                                                             │
│  Architect                                                  │
│   ├── Asks you: tech stack? (presents options + pros/cons)  │
│   ├──→ Technical Researcher (on-demand for specific gaps)   │
│   └── writes design_v1.md                                   │
│                                                             │
│  Critique ↔ Architect loop (max 3 rounds)                   │
│   ├── Critique scores: PASS / CONCERNS / REWORK / FAIL      │
│   ├── Architect revises → design_v2.md, design_v3.md        │
│   └── No agreement after 3 rounds → you cast deciding vote  │
│                                                             │
│  ★ GATE: You approve final design                           │
└─────────────────────────────────────────────────────────────┘
 │
 ▼
┌─────────────────────────────────────────────────────────────┐
│  PHASE 3 — PLANNING                                         │
│                                                             │
│  Planner reads design → writes backlog.md                   │
│   ├── Tasks sized S / M / L                                 │
│   ├── Dependencies mapped                                   │
│   └── Parallel-safe groups identified by file ownership     │
│                                                             │
│  ★ GATE: You review and reorder backlog                     │
│  ★ GATE: You choose commit strategy (per-task or at end)    │
└─────────────────────────────────────────────────────────────┘
 │
 ▼
┌─────────────────────────────────────────────────────────────┐
│  PHASE 4 — EXECUTION  (repeats per task batch)              │
│                                                             │
│  Parallel-safe tasks run simultaneously                     │
│                                                             │
│  For each task:                                             │
│   Coder → pseudocode.md                                     │
│   ★ GATE: You approve pseudocode                            │
│   Coder → checks for new dependencies → asks you first      │
│   Coder → writes code  →  commits if per-task strategy      │
│   ★ GATE: You approve code                                  │
│                                                             │
│   Tester → writes tests → runs them                         │
│   ├── PASS → continue                                       │
│   └── FAIL → shows you diagnosis → you work with Coder      │
│              (max 3 fix attempts, then surfaced as blocker)  │
│                                                             │
│   Reviewer → checks code, tests, security, design match     │
│   ├── LGTM → next task                                      │
│   └── Issues → you decide: fix or accept                    │
└─────────────────────────────────────────────────────────────┘
 │
 ▼
┌─────────────────────────────────────────────────────────────┐
│  PHASE 5 — DONE                                             │
│                                                             │
│  All tasks complete                                         │
│  ★ GATE: You decide — commit all / leave branch / archive   │
└─────────────────────────────────────────────────────────────┘
```

---

## User Decision Points

You are in control at every gate. Agents never proceed past a gate without your explicit approval.

| Gate | What you decide |
|---|---|
| Requirements approval | PM got it right? |
| Tech stack | Architect presents options with pros/cons — you pick |
| Design conflict | If Architect/Critique can't agree after 3 rounds |
| Design approval | Final design looks right? |
| Backlog review | Tasks correct, in right order? |
| Commit strategy | Per task or all at end? |
| Pseudocode approval | Right approach before writing code? |
| Dependency install | Approve new packages before install |
| Code approval | Code looks right before tests run? |
| Test failures | Work with Coder to fix, or accept as known issue |
| Reviewer issues | Fix or accept? |
| Feature wrap-up | Commit / archive / leave open |

---

## Blockers

When an agent cannot proceed, it surfaces a blocker rather than guessing. There are four types:

| Type | Example |
|---|---|
| **Info** | "What database are you using?" |
| **Decision** | "Two valid approaches — which do you prefer?" |
| **Conflict** | Architect and Critique couldn't agree after 3 rounds |
| **Dependency** | "Need an API key / external service to continue" |

Blockers are shown as a clean summary — not raw agent output.

---

## Artifacts

Every feature gets its own folder. All agent outputs are versioned `.md` files you can read, edit, or commit.

```
<project-root>/
  .sdlc/
    features/
      oauth-login/
        state.md                ← pipeline brain (checkpoints, approvals, blockers)
        docs/
          requirements.md       ← PM output
          research_market.md    ← Market Researcher output
          research_technical.md ← Technical Researcher output
          design_v1.md          ← Architect first draft
          design_v2.md          ← revised after Critique round 1
          critique.md           ← full Critique log (all rounds)
          backlog.md            ← Planner task list
          pseudocode.md         ← Coder first pass (per task)
          review.md             ← Reviewer output
```

### state.md

The pipeline brain. Every agent reads this first and writes back when done. Enables crash recovery and resume.

```markdown
# Feature: OAuth Login
created: 2026-03-25
branch: feature/oauth-login
stage: execution
commit_strategy: per-task

## Agent History
| Agent              | Status    | Last Run         | Output                   |
|--------------------|-----------|------------------|--------------------------|
| pm                 | completed | 2026-03-25 10:30 | docs/requirements.md     |
| researcher-market  | completed | 2026-03-25 10:45 | docs/research_market.md  |
| architect          | completed | 2026-03-25 11:20 | docs/design_v2.md        |
| critique           | completed | 2026-03-25 11:35 | docs/critique.md         |
| planner            | completed | 2026-03-25 11:50 | docs/backlog.md          |
| coder              | in_progress | 2026-03-25 12:00 | checkpoint: pseudocode   |
| tester             | pending   | -                | -                        |
| reviewer           | pending   | -                | -                        |

## Approvals
- [x] requirements — 2026-03-25 10:35
- [x] design — 2026-03-25 11:40
- [x] backlog — 2026-03-25 11:55
- [ ] pseudocode — pending

## Critique Rounds
rounds_completed: 2 / 3
conclusion: agreed

## Backlog Progress
total: 5 | done: 1 | in_progress: 2 | pending: 2 | blocked: 0

## Blockers
none
```

---

## Crash Recovery

Agents write checkpoints to `state.md` at start, midpoint, and completion. If a run is interrupted:

```
Agent crashed after: draft_complete checkpoint

Options:
  [1] Retry from draft (faster, uses partial output)
  [2] Restart from scratch (clean slate)
  [3] Skip this agent and continue

Upstream artifacts (requirements, research) are always preserved.
```

---

## Installation

### Requirements

- [Claude Code](https://claude.ai/code) installed and authenticated
- Git

### Install

```bash
# Clone the repo
git clone https://github.com/yourusername/claude-sdlc.git
cd claude-sdlc

# Copy skills to your Claude Code skills directory
cp skills/*.md ~/.claude/skills/

# Verify installation
ls ~/.claude/skills/ | grep sdlc
```

### Update

```bash
cd claude-sdlc
git pull
cp skills/*.md ~/.claude/skills/
```

### Uninstall

```bash
rm ~/.claude/skills/sdlc*.md
```

---

## Usage

### Start a new feature

```
/sdlc add OAuth login with Google and GitHub providers
```

Or just `/sdlc` and let the PM ask you questions.

### Resume an existing feature

```
/sdlc
```

If features exist in `.sdlc/features/`, you'll be prompted to resume one or start new.

### Check status

```
/sdlc-status
```

```
Feature: oauth-login  [branch: feature/oauth-login]
Stage:    Execution — Task 2 of 5
Backlog:  ██░░░  1 done | 2 running | 2 pending
Pending:  your approval on pseudocode (T2)
Blockers: none
```

### Run a single agent

Useful when you want to re-run one step without going through the full pipeline:

```
/sdlc-architect   ← re-run Architect on an existing feature
/sdlc-coder       ← continue coding from current backlog position
/sdlc-reviewer    ← run code review on completed tasks
```

---

## Codebase Context

On first run, the orchestrator scans your project for context:

| File | What it reads |
|---|---|
| `CLAUDE.md` | Project instructions, conventions |
| `README.md` | Project overview |
| `package.json` / `requirements.txt` / `go.mod` / `Cargo.toml` | Tech stack + dependencies |
| Folder structure (2 levels) | Project layout |
| `.sdlc/features/` | Existing features and their state |

Files and folders in `.sdlcignore` are skipped (similar to `.gitignore`). Defaults include `node_modules/`, `dist/`, `.env`, `__pycache__/`.

### `.sdlcignore`

Create this in your project root to customize what the scanner skips:

```
node_modules/
dist/
build/
.env
*.log
coverage/
```

---

## Tech Stack Decision

The Architect always asks you about tech stack before designing. It will:

1. Detect what you're already using from your codebase scan
2. Identify what's needed for the feature
3. Present options with concrete pros and cons
4. Ask you to confirm or choose

Example:

```
Architect: For the OAuth implementation I recommend one of:

  [1] Passport.js
      + Mature, 500+ strategies, huge community
      + Already in your package.json (express-session detected)
      - Boilerplate-heavy for simple cases

  [2] NextAuth.js
      + Purpose-built for Next.js, minimal config
      + Built-in Google + GitHub providers
      - Only works with Next.js

  [3] Custom implementation
      + Full control, no vendor dependency
      - Significant complexity, security risk if done wrong

  Your current stack: Next.js 14, TypeScript, Prisma
  Recommendation: [2] NextAuth.js

  Which would you like to use?
```

---

## File Structure

```
claude-sdlc/
  README.md
  skills/
    sdlc.md                    ← /sdlc         orchestrator
    sdlc-pm.md                 ← /sdlc-pm
    sdlc-researcher-market.md  ← /sdlc-researcher-market
    sdlc-researcher-tech.md    ← /sdlc-researcher-tech
    sdlc-architect.md          ← /sdlc-architect
    sdlc-critique.md           ← /sdlc-critique
    sdlc-planner.md            ← /sdlc-planner
    sdlc-coder.md              ← /sdlc-coder
    sdlc-tester.md             ← /sdlc-tester
    sdlc-reviewer.md           ← /sdlc-reviewer
    sdlc-status.md             ← /sdlc-status
  docs/
    agent-design.md            ← detailed agent prompt rationale
    architecture.md            ← this design document
  examples/
    greenfield/                ← example artifacts from a greenfield project
    feature/                   ← example artifacts from a feature addition
```

---

## Principles

- **You decide everything important.** Agents propose, you approve.
- **Artifacts over memory.** All agent output is written to files. Nothing lives only in context.
- **Resume anywhere.** Every agent reads `state.md` first. Interruptions don't lose work.
- **Parallel by default.** Independent tasks always run simultaneously.
- **Fail loudly.** Agents surface blockers immediately rather than guessing through them.
- **Versioned design.** Each Architect revision is a new file. You can always go back.

---

## Contributing

This project is in early development. Contributions welcome.

1. Fork the repo
2. Test your skill changes against a real Claude Code project
3. Submit a PR with a description of what agent you changed and why

If you improve an agent prompt significantly, please include a before/after example of the output quality difference.

---

## License

MIT
