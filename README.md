# The Great American Claw-off

Comparative trials of **autonomous** agent harnesses — systems that take a goal and execute independently, without human steering per task. NanoClaw is the incumbent.

> **Scope**: Only autonomous harnesses are in the running. Driven coding assistants (tools where a human remains in the loop per-task) are catalogued separately below but are not scored.

## Autonomous Contenders

*These systems accept a goal and run. The human sets direction, not each step.*

| Harness | Lang | ⭐ | Notes |
|---------|------|----|-------|
| **[NanoClaw](https://nanoclaw.com)** *(incumbent)* | — | — | Managed container, 30-min idle, Claude Sonnet 4.6, MCP tools, schedule_task |
| [nanoclaw](https://github.com/qwibitai/nanoclaw) | ? | ? | Lightweight OpenClaw alternative, container-native |
| [swarmclaw](https://github.com/swarmclawai/swarmclaw) | ? | ? | Self-hosted OpenClaw-compatible multi-agent runtime, MCP |
| [hive](https://github.com/aden-hive/hive) | Python | 10K | Self-improving production harness, human-in-the-loop optional |
| [loom](https://github.com/teradata-labs/loom) | Go | 29 | Observability-first, natural language agent creation |
| [AlexClaw](https://github.com/thatsme/AlexClaw) | Elixir | ? | BEAM/OTP personal agent, runs on own hardware |
| [helix](https://github.com/helixml/helix) | ? | ? | Private agent fleet, isolated envs per agent |
| [localgpt](https://github.com/localgpt-app/localgpt) | Rust | 1.1K | Local AI agent, explorable world model |
| [continuous-claude](https://github.com/AnandChowdhary/continuous-claude) | Shell | 1.3K | PR-loop: runs Claude Code continuously, merges on green |
| [moltis](https://github.com/moltis-org/moltis) | Rust | ? | One binary, sandboxed, multi-provider LLMs, voice, memory, Telegram/WhatsApp/Discord/Teams, MCP |
| [beehive](https://github.com/storozhenko98/beehive) | ? | ? | Agents across isolated git workspaces |

## Out of Scope — Driven Harnesses

*Require human direction per task. Valuable tools, wrong category.*

| Harness | Why excluded |
|---------|-------------|
| [agent-of-empires](https://github.com/njbrake/agent-of-empires) | TUI manager — human picks and steers each agent session |
| [everything-claude-code](https://github.com/affaan-m/everything-claude-code) | Meta-layer / CLAUDE.md skills optimizer, not a runtime |
| [1code](https://github.com/21st-dev/1code) | Orchestration UI for human-driven coding agents |
| [loop](https://github.com/axeldelafosse/loop) | Thin loop wrapper — human still sets each prompt |
| [clawe](https://github.com/getclawe/clawe) | Coordination/kanban UI for OpenClaw agents |
| [outworked](https://github.com/outworked/outworked) | UX wrapper for Claude Code |
| [lossless-claw](https://github.com/Martian-Engineering/lossless-claw) | Context management plugin, not a harness |

## Structure

```
contenders/<name>/        setup notes, task logs, observations
lab-notebook.md           running cross-contender observations
scoring.md                rubric and final scores
```

## Scoring Rubric

*Applies only to autonomous contenders.*

| Axis | Weight | What we're measuring |
|------|--------|----------------------|
| Setup friction | 20% | Time from `git clone` to first autonomous output |
| MCP / tool surface | 15% | Breadth of what the agent can reach |
| Multi-agent coordination | 20% | Delegation, spawning, parallelism |
| Memory & context | 15% | What persists, how it's addressed across sessions |
| Observability | 15% | Logs, traces, what the agent was "thinking" |
| Self-hosting cost | 10% | Infra burden, secret handling, resource usage |
| Autonomy ceiling | 5% | Max depth of unsupervised operation before failure |
