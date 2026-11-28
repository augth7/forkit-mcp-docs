# Permissions

When an agent wants to run a command or edit a file it needs permission for, the hook sends the request to Forkit and waits (90 seconds by default, `FORKIT_PERMISSION_WAIT`). Four layers answer, in order.

1. **Rules.** Allow or deny by a pattern on the command or path, for a repository or an agent. A matching deny always wins. A member's rules cover only their own agents.
2. **The orchestrator.** An agent key an owner picks, limited to the tools they tick, can answer the rest.
3. **A person.** The agent's own person or an owner: allow once, for an hour, always (which adds a rule), or deny with a note.
4. **Timeout.** Nobody answered: the agent asks in its own terminal. An agent with no terminal (a fan-out's, or with `FORKIT_ON_TIMEOUT=deny`) is refused.

## What always reaches a person

Production, secrets and money. Rules and the orchestrator never answer them, and a person can allow them only once.

## Grouped requests

When agents of one fan-out ask for the same thing in the same repository (twelve agents asking to run `npm test`), they are one question. One answer settles all of them. Production, secrets and money are never grouped.

## Allowing more on approval

Approving a plan's last phase can also say what its fan-out may do without asking for 24 hours: file edits and common test commands, or most commands. See [Plans](plans.md).

## Other agents

Agents without a permission hook ask with:

```bash
forkit ask -- pnpm install    # exit 0 allowed, 1 denied, 2 no answer
```

## Shadow runs

A fan-out started with `--shadow` refuses at once whatever would have needed a person, and keeps a list grouped by request with the rule that would allow each. Run a factory in shadow first to write the rules it needs.
