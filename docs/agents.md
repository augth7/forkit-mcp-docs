# Any agent

The hook script and CLI are open source: [augth7/forkit-cli](https://github.com/augth7/forkit-cli). What they send: [DATA.md](https://github.com/augth7/forkit-cli/blob/main/DATA.md).

Forkit works with agents in three ways. Use the first that your agent supports.

## Hooks (Claude Code, Codex, Cursor, Gemini CLI, Copilot)

`npx forkit-cli init` installs Forkit's hook script into each agent's own hook settings. The hook reports what the agent does, holds permission requests for an answer, refuses edits to files another agent has claimed, and hands the agent messages and your replies after its next tool call.

| Agent | Where the hooks go |
|---|---|
| Claude Code | `~/.claude/settings.json` |
| Codex (0.133+) | `~/.codex/hooks.json` (run `/hooks` in Codex once to trust them) |
| Cursor | `~/.cursor/hooks.json` |
| Gemini CLI | `~/.gemini/settings.json` |
| Copilot | `~/.copilot/hooks/forkit.json` |

For a repository everyone clones, or a sandbox image:

```bash
forkit init --sandbox --project --agents all
```

This writes the hooks into the repository (`.claude/`, `.cursor/`, `.gemini/`, `.github/hooks/`) with no sign-in and no questions. The key arrives at run time in `FORKIT_API_KEY`. Copilot's cloud agent reads only `.github/hooks/`.

The Cursor, Gemini CLI and Copilot hooks follow each agent's published hook format and are tested against their documented payloads.

## `forkit run` (anything else)

```bash
forkit run -- aider --yes
```

`forkit run` supervises a checkout for an agent with no hooks at all:

- reports changed files every two seconds;
- makes files another agent has claimed read-only, and sets aside a change made to one anyway;
- writes messages and your replies to `.forkit/inbox.md` (kept out of git);
- ends the agent if its fan-out is stopped;
- when the agent exits, checks that its change merges with its peers' (`--on-conflict CMD` runs a fixer).

## AGENTS.md

`forkit init --project` also adds a short block to the repository's `AGENTS.md` telling any agent to claim files, read `.forkit/inbox.md`, share patches, check the merge, ask, and release. Agents that read `AGENTS.md` follow it with no hooks.

## Commands any agent can run

```bash
forkit claim 'src/billing/**' --reason "totals in cents"
forkit message --to reviewer -m "Ready for a look" 
forkit messages --wait 60
forkit share --to agent-002 -- src/billing/totals.ts
forkit apply <message id>
forkit check-merge
forkit release
forkit usage --model gpt-5 --input 12000 --output 900
```

See [CLI](cli.md) for every option.

## Handing a session to another agent

```bash
forkit handoff --to codex -m "Add a test for the change"
```

Writes a brief to `.forkit/handoff.md` (what was asked, later instructions, where it got to, files, the change so far, your note) and starts Codex, Claude Code or any command with it. The old thread is marked "Handed to codex" and the new one continues from it.
