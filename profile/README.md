<picture>
  <source media="(prefers-color-scheme: dark)" srcset="sightport-logo-dark.svg">
  <img src="sightport-logo-light.svg" alt="Sightport" height="40">
</picture>
 
 
**See what every coding agent was actually told.**
 
 
Sightport shows which instruction files Claude Code, Codex, Copilot, Gemini CLI and Antigravity CLI load, and checks that against real Claude Code, Codex, Copilot CLI, Gemini CLI and Antigravity CLI runs. Files that are shadowed, skipped, truncated or untrusted stop failing silently.
 
```
npx @sightport/cli                               # one-screen summary: what each agent loads and drops (Node.js 22+)
npx @sightport/cli why "<rule text>"             # does this rule reach each agent, and if not, why
npx @sightport/cli lint --fix                    # every finding, with the mechanical ones fixed
npx @sightport/cli verify --agent claude --run   # check against a real Claude Code run, no login or tokens
```
 
- **In the terminal.** Lint every instruction file for Claude Code, Codex, Copilot, Gemini CLI, Antigravity CLI and Cursor, plus Claude settings, hooks and `.mcp.json`. `why` traces one rule to every agent. Verify against real Claude Code, Codex, Copilot CLI, Gemini CLI and Antigravity CLI runs. Free, no signup, runs locally.
- **In the browser.** [Paste a public GitHub repo](https://sightport.dev/check) and get the same lint with nothing to install.
- **In your agent.** `sightport mcp` lets the agent ask for itself: which files each agent loads, whether a rule reaches them, and what the current session actually loaded. In Claude Code: `/plugin marketplace add sightport/agent-plugins`, then `/plugin install sightport@sightport` for the server and a `/sightport:why` skill.
- **In CI.** `sightport/sightport-action@v1` puts findings on the pull request diff, with optional SARIF for code scanning. A `.sightport.json` sets your agents and rule levels.
- **Next.** A PR comment with how a change alters each agent's effective context, a chain view that follows context through multi-agent runs, and a macOS desktop app.
 
Sightport shows whether a rule reaches each agent. It can't make a model obey it, and it doesn't write or sync your rules for you.
 
### Links
 
- [sightport.dev](https://sightport.dev/): try it, roadmap, and the team beta for teams running two or more agents
- [@sightport/cli on npm](https://www.npmjs.com/package/@sightport/cli) (free to use, not open source)
- [Claude Code plugin](https://github.com/sightport/agent-plugins)
- [Guides](https://sightport.dev/blog): why agents skip CLAUDE.md, AGENTS.md and Copilot instructions, tested against named versions
