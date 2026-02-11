# Global OpenCode Configuration

This repository contains my global OpenCode configuration (dotfiles-style), stored in `opencode.jsonc`.

## What's Included

- **Theme & Updates**: Set to "one-dark" theme with autoupdate enabled.
- **Agent Overrides**: Custom models for `build` and `plan` agents, plus subagents defined in `.opencode/agents/` markdown files (code-reviewer, doc-agent, security-scanner, test-agent, workflow-agent).
- **MCP Servers**: Context7 remote server configured with API key via `{env:CONTEXT7_API_KEY}`.

## Installation / Usage

1. Clone this repo to a local directory.
2. Set up the config:
   - Symlink/copy `opencode.jsonc` to `~/.config/opencode/opencode.jsonc` for global use.
   - Or use `OPENCODE_CONFIG=/absolute/path/to/opencode.jsonc` to point OpenCode to this file.
3. For Context7: Add your API key to your shell environment as `CONTEXT7_API_KEY`, or create a `.env.local` file (already in `.gitignore`) using `.env.example` as a template.

## Notes

- Config precedence: Remote → Global → `OPENCODE_CONFIG` → Project → Inline. This is global config.
- Never commit secrets; use `{env:...}` or `{file:...}` substitution instead.