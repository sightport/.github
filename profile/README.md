<picture>
  <source media="(prefers-color-scheme: dark)" srcset="sightport-logo-dark.svg">
  <img src="sightport-logo-light.svg" alt="Sightport" height="40">
</picture>

**See what every coding agent was actually told.**

Sightport shows which instruction files Claude Code, Codex, Copilot and Gemini CLI load, and checks that against real Claude Code and Copilot CLI runs. Files that are shadowed, skipped, truncated or untrusted stop failing silently.

It's built for teams that run more than one agent, or one agent that spawns others.

- **In the terminal.** Lint every instruction file for Claude Code, Codex, Copilot, Gemini CLI and Cursor, then verify against real Claude Code and Copilot CLI runs. Codex and Gemini CLI verify are next.
- **On your desktop.** Browse a repo's load order and see why each file loads, is skipped or is cut short. macOS for now.
- **On every pull request** *(planned)*. A GitHub Action that comments with how a change alters each agent's effective context, before it merges.
- **Chain view** *(planned)*. Follow context through a multi-agent run, from the orchestrator to every sub-agent.

```
$ sightport verify --agent claude
✓ Claude Code 2.1.339  7 files match the prediction
$ sightport lint
! copilot  AGENTS.md is sent twice (CLAUDE.md imports it)
! codex    AGENTS.md passes the 32 KiB budget (lines 412–480 dropped)
```

Sightport proves a rule reached the model. It can't make a model obey it, and it doesn't write or sync your rules for you.

### Status

Sightport is in private beta and isn't publicly available yet. If your team uses two or more coding agents, [join the beta group at sightport.dev](https://sightport.dev/#beta). Our [guides](https://sightport.dev/blog) cover why agents skip CLAUDE.md, AGENTS.md and Copilot instructions, tested against named versions.
