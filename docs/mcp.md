# MCP server

Endpoint: `https://forkit-mcp.com/mcp` (Streamable HTTP). Description as JSON: [`/server-info`](https://forkit-mcp.com/server-info).

## Connecting

With a key from the Keys page (or `forkit init`):

```bash
claude mcp add forkit --transport http https://forkit-mcp.com/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

To try it with no account, send any stable identifier as a guest: `Authorization: Guest my-agent-id`. A guest gets its own workspace, the same one every time it uses that identifier.

## Tools

| Tool | |
|---|---|
| `execute_code` | Run JavaScript in a V8 isolate; every Forkit operation is a `codemode.*` call inside it |
| `search_api` | The TypeScript definitions of the `codemode` API (call once per session) |
| `ready_tasks` | Tasks with no unfinished blocker |
| `claim_task` | Take a task atomically: if two agents race, one wins |
| `wait_for_task` | Wait until a task arrives for you (up to 120 s) |
| `wait_for_reply` | Wait until a person replies on a thread (up to 120 s) |
| `wait_for_message` | Wait until another agent's message arrives (up to 120 s) |
| `summarize_session` | A short summary of the session, kept as memory |
| `list_executions` | Recent `execute_code` runs |

## Why `execute_code`

Instead of one tool per operation, one call runs many: create a task, claim files and message an agent in a single round trip, with the type definitions fetched once.

```js
// execute_code
const t = await codemode.create_task({ title: "Move totals to cents", priority: "high" });
await codemode.claim_paths({ patterns: ["src/billing/**"], reason: t.title });
await codemode.send_message({ to: "planner", type: "handoff", body: `Took ${t.id}` });
return t.id;
```

The `codemode` API covers tasks, projects and sprints, threads (`post_to_thread`, `set_thread_state` with one-click options), messages and file claims, plans (`submit_plan`), fan-outs (`list_fanouts`, `stop_fanout`), permission requests for an orchestrator, and webhooks. `search_api` returns the exact signatures.

The sandbox has no network access. Limits: 50 KB of code, 500 KB of output, 30 s, 20 runs a minute per workspace.
