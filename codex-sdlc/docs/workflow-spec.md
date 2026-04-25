# Workflow Spec

## Goal

Run a software feature through a gated lifecycle:
1. discovery
2. design
3. planning
4. execution
5. testing and review
6. wrap-up

## Core Principles

- Never skip approval gates.
- Preserve all artifacts under `.sdlc/features/<slug>/`.
- Resume from `state.md` rather than restarting blindly.
- Surface blockers instead of guessing.
- Keep each role narrow and accountable.

## Artifact Contract

Each feature lives under:

```text
.sdlc/features/<slug>/
├── state.md
└── docs/
    ├── requirements.md
    ├── research_market.md
    ├── research_technical.md
    ├── design_v1.md
    ├── design_v2.md
    ├── critique.md
    ├── backlog.md
    ├── pseudocode_<taskId>.md
    └── review.md
```

## Approval Gates

- Requirements approval
- Design approval
- Backlog approval
- Per-task pseudocode approval
- Per-task code approval
- Final wrap-up approval

## Blocker Types

- Info
- Decision
- Conflict
- Dependency

## Codex Notes

The orchestrator may use sub-agents where useful, but the file contract is the source of truth. Agents should be specialized, brief, and explicit about outputs.
