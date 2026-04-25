# SDLC Workflow Spec

Use this as the shared contract across the SDLC skills.

## Stages

1. discovery
2. design
3. planning
4. execution
5. testing-and-review
6. done

## Shared Rules

- Never skip a user approval gate.
- Persist feature state under `.sdlc/features/<slug>/`.
- Resume from `state.md` when possible.
- Preserve approved artifacts.
- Surface blockers instead of guessing.
- During design, run `architect <-> critique` as a loop until the latest critique verdict is `PASS` or `CONCERNS`.
- A `REWORK` or `FAIL` critique verdict must return to `architect` before any design approval request.
- A `CONCERNS` critique verdict may either trigger another architect revision or be presented to the user for explicit approval with concerns listed.
- Limit the design critique loop to 3 critique rounds total.
- If the limit is reached without a `PASS`, stop and escalate to the user with the unresolved concerns and a recommended next action.
- Keep critique loop state machine-readable in `state.md`, including `rounds_completed`, `conclusion`, `latest_verdict`, and `next_action`.

## Artifacts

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

- requirements
- design
- backlog
- per-task pseudocode
- per-task code
- final wrap-up

## Design Loop Actions

- `approve_gate`
- `revise_with_architect`
- `gather_missing_input`
- `user_decision`

## State Tracking

`state.md` should record critique loop status explicitly:

- `rounds_completed`: current critique round count and max
- `conclusion`: high-level loop status such as `pending`, `concerns noted`, `rework required`, `approved`
- `latest_verdict`: `pending`, `PASS`, `CONCERNS`, `REWORK`, or `FAIL`
- `next_action`: `pending`, `approve_gate`, `revise_with_architect`, `gather_missing_input`, or `user_decision`

## Blocker Types

- Info
- Decision
- Conflict
- Dependency
