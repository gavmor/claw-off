# The Great American Claw-off

Comparative trials of autonomous agent harnesses. NanoClaw is the incumbent. Everything else is a challenger.

## Contenders

| Harness | Lang | ⭐ | Angle |
|---------|------|----|-------|
| [swarmclaw](https://github.com/swarmclawai/swarmclaw) | ? | ? | Self-hosted MCP multi-agent runtime |
| [hive](https://github.com/aden-hive/hive) | Python | 10K | Self-improving production harness |
| [loom](https://github.com/teradata-labs/loom) | Go | 29 | Observability-first enterprise harness |
| [AlexClaw](https://github.com/thatsme/AlexClaw) | Elixir | ? | BEAM/OTP personal agent |
| [helix](https://github.com/helixml/helix) | ? | ? | Private agent fleet, isolated envs |
| [everything-claude-code](https://github.com/affaan-m/everything-claude-code) | JS | 157K | Meta-layer / skills system |
| [agent-of-empires](https://github.com/njbrake/agent-of-empires) | Rust | 1.6K | tmux+worktrees multi-agent TUI |
| [1code](https://github.com/21st-dev/1code) | TS | 5.4K | Coding agent orchestration layer |
| [loop](https://github.com/axeldelafosse/loop) | Bun | ? | Minimal continuous-loop baseline |
| [continuous-claude](https://github.com/AnandChowdhary/continuous-claude) | Shell | 1.3K | PR-loop autonomy |
| [beehive](https://github.com/storozhenko98/beehive) | ? | ? | Agents across isolated git workspaces |
| [outworked](https://github.com/outworked/outworked) | ? | ? | UX wrapper for Claude Code |

## Structure

```
contenders/<name>/        trial notes, config, task logs
lab-notebook.md           running observations and verdicts
scoring.md                rubric and final scores
```

## Scoring Rubric

| Axis | Weight |
|------|--------|
| Setup friction | 20% |
| MCP / tool surface | 15% |
| Multi-agent coordination | 20% |
| Memory & context | 15% |
| Observability | 15% |
| Self-hosting cost | 10% |
| Autonomy ceiling | 5% |
