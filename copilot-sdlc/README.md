# copilot-sdlc

> A multi-agent software development lifecycle pipeline built as native GitHub Copilot CLI skills.

One skill set. Eleven specialized agents. From idea to reviewed code.

```
sdlc
```

---

## What Is This?

`copilot-sdlc` is a collection of GitHub Copilot CLI skills that orchestrate a full software development lifecycle using specialized AI agents. Each agent has a single job, writes its output to a versioned artifact file, and hands off to the next. You stay in control at every gate.

It's a sibling of [`claude-sdlc`](https://github.com/yourusername/claude-sdlc) (Claude Code skills) and [`codex-sdlc`](https://github.com/yourusername/codex-sdlc) (Codex skills) — same pipeline, native packaging for each agentic CLI.

No external servers. No separate UI. Just the Copilot CLI and your terminal.

---

## Agents

| Agent | Skill | Role |
|---|---|---|
| **Orchestrator** | `sdlc` | Entry point — start new feature or resume existing |
| **PM** | `sdlc-pm` | Gathers requirements through conversation |
| **Market Researcher** | `sdlc-researcher-market` | Competitive analysis, user needs, trends |
| **Technical Researcher** | `sdlc-researcher-tech` | Libraries, APIs, patterns, security advisories |
| **Architect** | `sdlc-architect` | System design with tech stack recommendations |
| **Critique** | `sdlc-critique` | Reviews and challenges the design |
| **Planner** | `sdlc-planner` | Breaks design into a prioritized task backlog |
| **Coder** | `sdlc-coder` | Writes pseudocode then implementation, task by task |
| **Tester** | `sdlc-tester` | Writes and runs tests after code is approved |
| **Reviewer** | `sdlc-reviewer` | Code review against design, security, and quality |
| **Status** | `sdlc-status` | Shows current feature state at a glance |

Each role skill can be invoked standalone to re-run just that step on an existing feature.

---

## Copilot CLI primitives in use

The orchestrator coordinates the other skills using native Copilot CLI features:

| Command | Purpose |
|---|---|
| `/skills` | Browse and confirm the skills are loaded |
| `/agent` | Delegate a single role to an isolated sub-agent |
| `/fleet` | Run multiple sub-agents in parallel (parallel-safe tasks within an execution group, parallel research questions) |
| `/tasks` | Inspect background sub-agents |
| `/diff`, `/pr`, `/review` | Git/PR helpers during execution |

If `/fleet` is unavailable in your CLI version, the orchestrator falls back to sequential execution — behavior is identical, only throughput changes.

---

## How It Works

```
sdlc
 │
 ├─ Scan codebase (README, AGENTS.md, package.json, folder structure)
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
│   │     (parallel via /fleet for independent questions)     │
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
│  Parallel-safe tasks dispatched via /fleet                  │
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
│              (max 3 fix attempts, then surfaced as blocker) │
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
          pseudocode_T1.md      ← Coder first pass (per task)
          test_results_T1.md    ← Tester output (per task)
          review_T1.md          ← Reviewer output (per task)
```

### state.md

The pipeline brain. Every agent reads this first and writes back when done. Enables crash recovery and resume.

Templates for state, requirements, design, backlog, and review live under `.agents/sdlc/templates/` in this repo.

---

## Crash Recovery

Agents write checkpoints to `state.md` at start, midpoint, and completion. If a run is interrupted:

```
Agent crashed after: draft_complete checkpoint

Options:
  [1] Retry from draft (faster, uses partial output)
  [2] Restart from scratch (clean slate)
  [3] Skip this agent and continue
```

Upstream artifacts (requirements, research) are always preserved.

---

## Installation

### Requirements

- [GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli) installed and authenticated
- Git
- Active Copilot subscription

### Install (user-level — available in every project)

```bash
git clone https://github.com/yourusername/copilot-sdlc.git
cd copilot-sdlc

# Copy skills to your Copilot CLI skills directory
mkdir -p ~/.copilot/skills
cp -r .agents/skills/sdlc* ~/.copilot/skills/

# Verify in Copilot CLI
copilot
> /skills
```

### Install (per-project — only available in this repo)

```bash
# From your project root
git clone https://github.com/yourusername/copilot-sdlc.git /tmp/copilot-sdlc
mkdir -p .agents/skills
cp -r /tmp/copilot-sdlc/.agents/skills/sdlc* .agents/skills/

# Copilot CLI auto-discovers .agents/skills/ in the cwd / git root
copilot
> /skills
```

### Update

```bash
cd copilot-sdlc
git pull
cp -r .agents/skills/sdlc* ~/.copilot/skills/
```

### Uninstall

```bash
rm -rf ~/.copilot/skills/sdlc*
```

---

## Usage

### Start a new feature

```
copilot
> Use the sdlc skill to add OAuth login with Google and GitHub providers
```

Or simply:

```
> Run sdlc
```

…and let the PM ask you questions.

### Resume an existing feature

```
> Run sdlc
```

If features exist in `.sdlc/features/`, you'll be prompted to resume one or start new.

### Check status

```
> Run sdlc-status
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
> Run sdlc-architect       — re-run Architect on the current feature
> Run sdlc-coder            — continue coding from current backlog position
> Run sdlc-reviewer         — run code review on completed tasks
```

---

## Codebase Context

On first run, the orchestrator scans your project for context:

| File | What it reads |
|---|---|
| `AGENTS.md`, `.github/copilot-instructions.md`, `CLAUDE.md` | Project instructions, conventions |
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

## File Structure

```
copilot-sdlc/
  README.md
  .sdlcignore
  docs/
    architecture.md
  examples/
  .agents/
    sdlc/
      templates/                      ← shared templates
        state-template.md
        requirements-template.md
        design-template.md
        backlog-template.md
        review-template.md
    skills/
      sdlc/SKILL.md                   ← orchestrator
      sdlc-pm/SKILL.md
      sdlc-researcher-market/SKILL.md
      sdlc-researcher-tech/SKILL.md
      sdlc-architect/SKILL.md
      sdlc-critique/SKILL.md
      sdlc-planner/SKILL.md
      sdlc-coder/SKILL.md
      sdlc-tester/SKILL.md
      sdlc-reviewer/SKILL.md
      sdlc-status/SKILL.md
```

---

## Principles

- **You decide everything important.** Agents propose, you approve.
- **Artifacts over memory.** All agent output is written to files. Nothing lives only in context.
- **Resume anywhere.** Every agent reads `state.md` first. Interruptions don't lose work.
- **Parallel by default.** Independent tasks run in parallel via `/fleet` when available.
- **Fail loudly.** Agents surface blockers immediately rather than guessing through them.
- **Versioned design.** Each Architect revision is a new file. You can always go back.

---

## Sibling projects

| Repo | Target CLI | Skill format |
|---|---|---|
| [`claude-sdlc`](../claude-sdlc) | Claude Code | Flat `~/.claude/skills/sdlc-*.md` |
| [`codex-sdlc`](../codex-sdlc) | Codex | `.agents/skills/sdlc-*/SKILL.md` |
| **`copilot-sdlc`** | GitHub Copilot CLI | `.agents/skills/sdlc-*/SKILL.md` |

Pipeline behavior, gates, blocker protocol, and artifact layout are identical across all three.

---

## License

MIT
