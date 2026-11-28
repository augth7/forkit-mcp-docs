# Plans

An agent writes a plan; a person approves it before the work starts.

## Submitting

```bash
forkit plan submit plan.md --title "Move invoice totals to cents" --phases research,design,plan --wait
```

- `--phases` names up to six approval steps. Each phase is approved in turn; the agent is told which comes next.
- `--plan ID` sends a new version; it goes back to review.
- `--conflict LINE:PHASE:WHY` marks a line that changes what an earlier phase approved. The page shows these above the decision.
- `--wait` exits `0` approved, `1` changes asked (the comments are printed), `2` still waiting, `3` rejected (with the reason), `4` a person edited it (start the next version from theirs).

Agents can also submit with `POST /api/v1/plans` or `codemode.submit_plan`.

## Reviewing

The plan page at `/plans/<id>` shows numbered lines, what changed since the last version, and a sentence saying what is asked ("asks you to approve the design, phase 2 of 3"). Who may decide: the planner's own person or a workspace owner.

- **Comment** on any line. Comments wait for the decision; asking for changes sends the open ones to the agent in one message.
- **Approve** the version you read. If a newer version arrived meanwhile, the approval is refused.
- **Ask for changes**, with a note.
- **Edit it yourself.** Your edit becomes a new version written by you; the agent is sent the changed lines and told to start from your version.
- **Reject**, with a reason. A rejection is final: no new version, comment or fan-out. The agent is told to stop.

The page updates itself when a new version arrives.

## The gate

```bash
forkit fanout create --name invoice-cents --agents 20 --plan pl-abc123
```

A fan-out started from a plan is refused until the plan's last phase is approved. An owner can require a plan for every fan-out in Settings.

Approving the last phase can also grant its agents allow rules for 24 hours: **file edits and tests**, or **most commands**. Production, secrets and money still reach a person. A rejection, a request for changes, or an edit ends those rules.

## From HumanLayer

```bash
forkit import humanlayer .humanlayer --dry-run
```

Submits each `.humanlayer/tasks/<slug>/` plan as a Forkit plan, with its research and design documents attached.
