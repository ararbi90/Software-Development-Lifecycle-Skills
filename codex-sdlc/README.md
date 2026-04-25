# codex-sdlc

A Codex-native SDLC workflow packaged as real Codex skills.

## Skill layout

Codex discovers skills from `.agents/skills/`. This repo now exposes:

- `.agents/skills/sdlc`
- `.agents/skills/sdlc-pm`
- `.agents/skills/sdlc-researcher-market`
- `.agents/skills/sdlc-researcher-tech`
- `.agents/skills/sdlc-architect`
- `.agents/skills/sdlc-critique`
- `.agents/skills/sdlc-planner`
- `.agents/skills/sdlc-coder`
- `.agents/skills/sdlc-tester`
- `.agents/skills/sdlc-reviewer`
- `.agents/skills/sdlc-status`

Shared references and templates live under `.agents/sdlc/` so each skill stays concise.

## Usage

From a repo where this skill set is available, invoke:

- `$sdlc` for the end-to-end orchestrator
- `$sdlc-status` to inspect state
- any standalone role skill to re-run a specific phase

## Notes

- The workflow persists state under `.sdlc/features/<slug>/`.
- The skill set is repo-usable as-is.
- If you want broader distribution through Codex installation flows, package these skills as a plugin next.
