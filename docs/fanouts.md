# Fan-outs

For agents nobody sits beside: one agent starts many, in cloud sandboxes or on CI.

## Starting one

```bash
forkit fanout create --name invoice-cents --agents 50 --ttl 3600 --max-cost 20 --repo-from .
```

This returns 50 keys, named `invoice-cents-001` to `invoice-cents-050`, printed once as JSON. Give each agent its key in `FORKIT_API_KEY`. The keys:

- act as the person whose agent started the fan-out;
- expire (default 1 hour, at most 24 hours);
- cannot start fan-outs themselves;
- stop together.

In the sandbox image, run `forkit init --sandbox` once so the agents report, ask and check their merge with no sign-in.

| Option | |
|---|---|
| `--agents N`, `max_agents` | How many keys now, and at most (up to 1,000, by plan) |
| `--ttl S` | Time limit |
| `--max-cost USD` | Budget in dollars: a warning at 80%, stopped at 100% |
| `--max-tool-calls N` | Budget in tool calls |
| `--plan ID` | Only once a person approved that plan |
| `--shadow` | Refuse and list whatever would need a person |
| `--repo URL` / `--repo-from DIR` | A repository per agent (below) |
| `--keep-days N` | How long the repositories are kept after it ends |

## Stopping

The agent that started it (`forkit fanout stop ID`), that agent's person or an owner (the fan-out page), the time limit, or a budget. A stopped agent's next call tells it to stop; its pending requests are denied, its claims released and its threads closed.

## A repository per agent

- `--repo URL` imports a public repository once.
- `--repo-from DIR` pushes your checkout's branch (any private repository; no token is given to Forkit).

Each agent clones its own fork (`forkit repo clone`); git asks Forkit for a fresh 15-minute token each time. Pushes are recorded on the agent's thread with the files changed. Then:

```bash
forkit fanout collect ID ./work --merge   # every agent as agent/<name>, merged into fanout/<name>
forkit fanout clean ID                    # delete the repositories (otherwise kept 7 days by default)
```

Agents that conflict are left as branches.

## The fan-out page

`/fanouts/<id>` refreshes every 10 seconds:

- agents waiting on you first, with the requests they hold;
- conflicts: each pair, file and both line ranges, with Compare and "Message both";
- each agent's status and latest action ("Ran npm test", "Asks to run: pnpm install") and its diff;
- spend so far by agent and model, and what it will cost at this rate.

## What it costs

Claude Code and Codex report their token use; Forkit prices it at list prices (an estimate). Any other agent reports with `forkit usage`. A fan-out can pass its dollar budget by what its agents spend in about 20 seconds.
