# Software-Development-Lifecycle-Skills

A unified, multi-agent **Software Development Lifecycle (SDLC) pipeline** packaged natively for three different coding agents. Same pipeline, same gates, same artifact layout — just packaged in the format each CLI expects.

One orchestrator. Eleven specialized agents. From idea to reviewed code, with you in control at every gate.

---

## The three skill sets

| Folder | Target CLI | Skill format | Invocation |
|---|---|---|---|
| [`claude-sdlc/`](./claude-sdlc) | [Claude Code](https://claude.ai/code) | Flat `~/.claude/skills/sdlc-*.md` | `/sdlc`, `/sdlc-pm`, … |
| [`codex-sdlc/`](./codex-sdlc) | [Codex](https://github.com/openai/codex) | `.agents/skills/sdlc-*/` | `$sdlc`, `$sdlc-status`, … |
| [`copilot-sdlc/`](./copilot-sdlc) | [GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli) | `.agents/skills/sdlc-*/SKILL.md` | `Run sdlc`, `Run sdlc-status`, … |

Pipeline behavior, gates, blocker protocol, and artifact layout are identical across all three. Pick the folder that matches the CLI you use — each sub-folder has its own README with installation and usage instructions.

---

## The agents (shared across all three)

| Agent | Role |
|---|---|
| **Orchestrator** | Entry point — start new feature or resume existing |
| **PM** | Gathers requirements through conversation |
| **Market Researcher** | Competitive analysis, user needs, trends |
| **Technical Researcher** | Libraries, APIs, patterns, security advisories |
| **Architect** | System design with tech stack recommendations |
| **Critique** | Reviews and challenges the design |
| **Planner** | Breaks design into a prioritized task backlog |
| **Coder** | Writes pseudocode then implementation, task by task |
| **Tester** | Writes and runs tests after code is approved |
| **Reviewer** | Code review against design, security, and quality |
| **Status** | Shows current feature state at a glance |

Each agent skill can be invoked standalone to re-run just that step on an existing feature.

---

## Pipeline at a glance

```
Discovery → Design → Planning → Execution → Done
   PM       Architect  Planner    Coder
            Critique              Tester
                                  Reviewer
```

Every phase ends with a **★ Gate** where you approve before the pipeline moves on. All agent outputs are written as versioned `.md` files under `.sdlc/features/<slug>/` so nothing lives only in context, and any run can be resumed after an interruption.

See each sub-folder's README for the full phase diagram, decision points, blocker types, and artifact structure.

---

## Principles

- **You decide everything important.** Agents propose, you approve.
- **Artifacts over memory.** All agent output is written to files.
- **Resume anywhere.** Every agent reads `state.md` first; interruptions don't lose work.
- **Parallel by default.** Independent tasks run simultaneously where the CLI supports it.
- **Fail loudly.** Agents surface blockers immediately rather than guessing through them.
- **Versioned design.** Each Architect revision is a new file — you can always go back.

---

## Getting started

1. Pick the CLI you use.
2. Open the matching folder:
   - [`claude-sdlc/README.md`](./claude-sdlc/README.md)
   - [`codex-sdlc/README.md`](./codex-sdlc/README.md)
   - [`copilot-sdlc/README.md`](./copilot-sdlc/README.md)
3. Follow its install instructions and run the orchestrator.

---

## License

MIT — see [LICENSE](./LICENSE).
