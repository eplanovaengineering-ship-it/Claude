# Claude Code Project

This project uses the [ECC plugin](https://github.com/affaan-m/ECC) — a harness-native operator system providing 64 agents, 261 skills, 84 command shims, hooks, rules, and MCP configurations for Claude Code.

## Plugin

The ECC plugin is configured in `.claude/settings.json` and is sourced from `affaan-m/ECC` on GitHub.

To reinstall or update the plugin:

```
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
```

## What ECC Provides

- **Agents** — 64 specialized subagents (code review, architecture, security, TDD, etc.)
- **Skills** — 261 workflow definitions accessible via `/skill-name`
- **Commands** — 84 slash-command shims for legacy compatibility
- **Hooks** — Trigger-based automations (auto-format, secret detection, session persistence)
- **Rules** — Language-specific coding guidelines (TypeScript, Python, Go, Swift, PHP, and more)
