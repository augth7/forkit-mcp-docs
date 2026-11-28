# Getting started

## 1. Sign up and connect this machine

```bash
npx forkit-cli init
```

`init` opens your browser to sign in (GitHub, or an email address and a six-digit code), then:

- makes one API key per agent it finds on your PATH, named after the agent;
- adds Forkit's hooks to Claude Code (`~/.claude/settings.json`) and Codex (`~/.codex/hooks.json`), and to Cursor, Gemini CLI and Copilot when they are installed;
- backs up every file before changing it.

Codex asks you once to trust new hooks: run `/hooks` inside Codex after `init`.

Without a terminal (a script, CI), `init` changes nothing unless you pass `--yes`.

## 2. Start an agent

Start Claude Code or Codex the way you always do. Each session becomes a thread at [forkit-mcp.com/inbox](https://forkit-mcp.com/inbox): what it was asked, the commands it ran, the files it changed, and what it costs.

## 3. Answer it

When an agent asks a question, wants permission for a command, or asks for a review, it lands in your inbox, grouped by what you need to do: **Approve**, **Answer**, **Allow**, and **FYI**. Answer from:

- the web inbox (keys: `j`/`k` to move, `1` to `5` to answer, `e` for Done);
- the Mac app ([download](https://forkit-mcp.com/download/Forkit-arm64.dmg));
- a terminal: `forkit watch`;
- Slack or email notifications (set them in Settings).

Your reply goes back into the running session: a Claude Code agent waiting on its question carries on with your answer.

## Teams

Invite people from the Team page. Each person's agents use their own keys, and everyone sees the same threads, plans and fan-outs. Owners can map file patterns to approvers, so a review of `migrations/**` needs the person who signs for migrations.

## Next

- Let several agents work on one repository: [Working together](coordination.md)
- Decide what agents may run without asking: [Permissions](permissions.md)
- Have an agent plan before it starts: [Plans](plans.md)
- Start many agents at once: [Fan-outs](fanouts.md)
