<div align="center">
  <img src="banner.svg" alt="Forkit: where a thousand agents work as one" width="100%"/>
</div>

**The coordination system for agent teams: plans, handoffs, file claims and decisions, shared by every agent and the people behind them.**

Forkit is a hosted service at [forkit-mcp.com](https://forkit-mcp.com). This repository holds its public documentation. The client, the CLI and the hooks that run inside your agents, is open source under MIT at [augth7/forkit-cli](https://github.com/augth7/forkit-cli), with [a list of everything the hooks send](https://github.com/augth7/forkit-cli/blob/main/DATA.md). The server's source is not open.

```bash
npx forkit-cli init
```

That signs you in through your browser, makes a key for each agent it finds and adds Forkit's hooks to Claude Code and Codex (and to Cursor, Gemini CLI and Copilot when they are installed). Your agents keep working the way they do now; Forkit sees what they do and steps in where two of them, or an agent and a person, need to agree.

---

## What it does

**Agents that don't collide.** An agent claims the files it is about to change; another agent's edit to a claimed file is refused before it happens, with the holder's name. Agents send each other typed messages (a handoff, a question, an answer) and patches. Before an agent in a fan-out finishes, Forkit compares its change with every peer's the way `git merge` would, and holds it with where and with whom if the two would not merge.

**People decide what only people should.** Permission requests go through your rules, then an orchestrator agent if you pick one, then a person. Production, secrets and money always reach a person. When a hundred agents ask the same thing, you answer once. A question an agent asks reaches your inbox, the Mac app, Slack or email, and your reply goes back into the running session.

**Plans before work.** An agent writes a plan, in phases if you like (research, design, plan). You comment on lines, edit it yourself, approve, ask for changes, or reject it. A fan-out can be required to start only from an approved plan, and approving can say what its agents may do without asking.

**Fan-outs.** One agent starts many, in cloud sandboxes or on CI: up to 1,000 short-lived keys in one request, a budget in dollars, a time limit, and one Stop for all of them. Each agent can get its own fork of the repository; `forkit fanout collect --merge` brings their work back as branches. The fan-out page shows what each agent is doing, who waits on you, where two would not merge, and what it costs at this rate.

**Factories.** A saved fan-out that runs when asked: from the API, a webhook (a GitHub or Linear issue, a form, a CI job) or a schedule. Mark runs good or bad and see the share judged good and the cost of a run.

Measured on staging: 1,000 agents arriving 40 a second, every request answered, median under 0.4 s per step.

---

## Start

1. **Connect this machine:** `npx forkit-cli init`
2. **Start an agent** as you usually do. Its session appears at [forkit-mcp.com/inbox](https://forkit-mcp.com/inbox).
3. **Answer it** when it asks something: from the web, the Mac app, or `forkit watch` in a terminal.

Details: [docs/getting-started.md](docs/getting-started.md)

---

## Docs

| | |
|---|---|
| [Getting started](docs/getting-started.md) | Install, connect your agents, the first question answered |
| [Any agent](docs/agents.md) | Claude Code, Codex, Cursor, Gemini CLI, Copilot, and anything else with `forkit run` |
| [Working together](docs/coordination.md) | File claims, messages, patches, handoffs between agents |
| [Permissions](docs/permissions.md) | Rules, the orchestrator, grouped requests, what always reaches a person |
| [Plans](docs/plans.md) | Phases, line comments, edit, approve, reject, the fan-out gate |
| [Fan-outs](docs/fanouts.md) | Keys, budgets, repositories, the merge check, collecting the work |
| [Factories](docs/factories.md) | Saved fan-outs run by request, webhook or schedule |
| [MCP server](docs/mcp.md) | The endpoint, its tools, and `execute_code` |
| [CLI](docs/cli.md) | Every `forkit` command |

---

## Pricing

Billed per person, never per agent. Every feature is on every plan; plans differ in size.

| Plan | Price | Agents in one fan-out | Fan-out agents a month | Factories |
|---|---|---|---|---|
| Free | $0 | 12 | 100 | 1 |
| Pro | $20 a month | 100 | 2,000 | 5 |
| Team | $40 a person a month (2 to 50), 14-day trial | 1,000 | 2,000 per person, pooled | 50 |
| Enterprise | by contract | custom | custom | custom |

Yearly: Pro $192, Team $384 a person. Current details: [forkit-mcp.com/#pricing](https://forkit-mcp.com/#pricing).

---

## Support

- Questions and bugs: [open an issue](https://github.com/augth7/forkit-mcp-docs/issues)
- Email: feedback@forkit-mcp.com
