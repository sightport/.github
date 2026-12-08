## Sightport

**See what every coding agent was actually told.**

Sightport shows which instruction and config files Claude Code, Codex, Copilot CLI and Gemini CLI really load, in every sub-agent and on every pull request. Files that are shadowed, skipped, truncated or untrusted stop failing silently.

It's built for teams that run more than one agent, or one agent that spawns others.

- **In the terminal.** Lint every instruction file for every agent, then verify the prediction against real agent runs.
- **On every pull request.** A GitHub Action check shows how a change alters each agent's effective context before it merges.
- **On your desktop.** Browse a repo's load order, and use the chain view to follow context through a multi-agent run.

```
$ sightport verify --agents all
✓ claude-code   7 files loaded as predicted
✗ codex         AGENTS.md truncated at 32 KiB (lines 412–480)
! copilot-cli   AGENTS.md sent twice
```

Sightport proves a rule reached the model. It can't make a model obey it, and it doesn't write or sync your rules for you.

### Status

Sightport is in private beta and isn't publicly available yet. If your team uses two or more coding agents, [join the beta group at sightport.dev](https://sightport.dev/#beta).
