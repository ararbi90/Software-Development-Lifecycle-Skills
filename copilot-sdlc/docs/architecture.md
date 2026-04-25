# Architecture

`copilot-sdlc` is the GitHub Copilot CLI port of the same gated multi-agent SDLC pipeline shipped as `claude-sdlc` (Claude Code) and `codex-sdlc` (Codex). This document explains how it maps onto Copilot CLI primitives.

## Skill format

Copilot CLI discovers skills from two locations:

1. **User-level**: `~/.copilot/skills/<skill-name>/SKILL.md`
2. **Repo-level**: `<repo-root>/.agents/skills/<skill-name>/SKILL.md`

Each skill is a directory containing a `SKILL.md` with YAML frontmatter and a body that is the role prompt:

```yaml
---
name: sdlc-pm
description: "Use this skill when ... WHEN: ..."
license: MIT
compatibility:
  - github-copilot
metadata:
  category: sdlc
  version: 0.1.0
  tags: [sdlc, workflow, pm]
---

# Role body — instructions the model follows when this skill is invoked
```

Optional sibling directories (`scripts/`, `references/`, `assets/`) are supported but not used by the v0.1 skills — all guidance lives inline in `SKILL.md`.

## Parallelism

The orchestrator dispatches independent work via Copilot CLI's `/fleet` command. Parallel scenarios:

- **Technical research**: independent research questions during the design phase
- **Backlog execution**: every task within a parallel-safe group (Planner identifies these by file ownership)

When `/fleet` isn't available (older CLI, fleet disabled), every skill still runs — just sequentially. Behavior is identical; only throughput changes. The orchestrator never assumes `/fleet` succeeded.

## Artifacts

All agent output goes to `.sdlc/features/<feature-slug>/`:

```
state.md                  ← pipeline brain
docs/
  requirements.md
  research_market.md
  research_technical.md
  design_v1.md, design_v2.md, ...
  critique.md
  backlog.md
  pseudocode_<taskId>.md
  test_results_<taskId>.md
  review_<taskId>.md
```

Templates for each artifact live in `.agents/sdlc/templates/`.

## Gates

The pipeline enforces 12 user approval gates (see README). The orchestrator never advances past one without explicit user confirmation. Gate state is recorded in `state.md` as checkboxes with timestamps.

## Crash recovery

Every skill writes checkpoints to `state.md` at start, midpoint, and completion. On a fresh `sdlc` invocation, the orchestrator detects in-progress runs and offers resume / restart / skip.

## Sibling parity

Every artifact path, gate, blocker protocol, and crash-recovery branch is byte-for-byte equivalent to `claude-sdlc` and `codex-sdlc`. Only invocation phrasing (`/fleet`, `/agent`, "invoke the X skill") differs to match Copilot CLI's native UX.
