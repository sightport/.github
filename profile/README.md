<picture>
  <source media="(prefers-color-scheme: dark)" srcset="sightport-logo-dark.svg">
  <img src="sightport-logo-light.svg" alt="Sightport" height="40">
</picture>


**See what every coding agent was actually told.**

Sightport shows which instruction files Claude Code, Codex, Copilot and Gemini CLI load, and checks that against real Claude Code, Codex, Copilot and Gemini CLI runs. Files that are shadowed, skipped, truncated or untrusted stop failing silently.

```sh
npx @sightport/cli lint                          # free, no signup, runs locally (Node.js 22+)
npx @sightport/cli verify --agent claude --run   # check against a real Claude Code run, no login or tokens
```

- **In the terminal.** Lint every instruction file for Claude Code, Codex, Copilot, Gemini CLI and Cursor, plus Claude settings, hooks and `.mcp.json`. Verify against real Claude Code, Codex and Copilot CLI runs; Gemini CLI verify is next.
- **In CI.** [`sightport/sightport-action@v1`](https://github.com/sightport/sightport-action) puts findings on the pull request diff, with optional SARIF for code scanning. A `.sightport.json` sets your agents and rule levels.
- **Next.** A PR comment with how a change alters each agent's effective context, a chain view that follows context through multi-agent runs, and a macOS desktop app.

Sightport proves a rule reached the model. It can't make a model obey it, and it doesn't write or sync your rules for you.

### Links

- [sightport.dev](https://sightport.dev): try it, roadmap, and the team beta for teams running two or more agents
- [@sightport/cli on npm](https://www.npmjs.com/package/@sightport/cli) (free to use, not open source)
- [Guides](https://sightport.dev/blog): why agents skip CLAUDE.md, AGENTS.md and Copilot instructions, tested against named versions
