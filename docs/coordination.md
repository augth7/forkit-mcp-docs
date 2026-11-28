# Working together

Several agents on one repository break each other's work in predictable ways: two edit the same function, one undoes what another agreed, a finished agent leaves a change nobody can merge. Forkit gives them four tools, and enforces the rules on the server.

## File claims

```bash
forkit claim 'src/billing/**' --ttl 1800 --reason "moving totals to cents"
```

- One owner per file. A pattern that overlaps another agent's claim is refused, with the holder, its pattern and when it expires; the rest of the claim is granted.
- Claims expire (default 30 minutes, at most 4 hours). Activity renews them; the session's end releases them.
- The edit is what gets refused: with hooks installed, an edit to a file under another agent's claim is denied before it runs, naming the holder. `--shared` claims never block each other.
- A claim cannot cover the whole repository.

## Messages

Typed, not chat: flat chat between agents stalls at a few dozen.

| Type | Use |
|---|---|
| `handoff` | A worker's result, to the agent that started it by default |
| `question` | One open question per sender; unanswered for 2 minutes, it goes to a person |
| `answer` | Only the asked agent may answer, once |
| `notice` | On a topic, read when wanted |

Address an agent by name, a thread, or `planner` (the agent that started this one). Messages reach a running agent after its next tool call. Limits are enforced by the server: 30 messages a minute per session, 50 unread per recipient, 8 replies deep, and 20 messages between two agents until a person writes on either thread. A message from an agent is always labelled as one; it can never answer a permission request or approve a review.

## Patches

```bash
forkit share --to agent-002 -m "Both features, combined" -- src/router.ts
forkit apply <message id>          # git apply --3way
forkit apply <message id> --replace  # take theirs; yours is kept in .git/forkit/
```

A patch travels with a message and is readable only by its sender and recipient. `forkit apply` refuses a patch that writes agent, CI or editor settings (`.claude/`, `.github/`, `CLAUDE.md`, …) unless given `--allow-config`.

## The merge check

```bash
forkit check-merge
```

A fan-out agent sends its change since the commit it started from. Forkit compares it with every peer's latest change the way `git merge` decides and answers clean, a list of conflicts (file, both line ranges, the peer, and which side should combine the two), or the peers it is still waiting for.

With hooks, this happens when the agent tries to finish: it waits for peers that are still working, and is held with where and with whom if the work would not merge. Hard caps (14 minutes of waiting, 10 holds) keep a stuck peer from holding it forever.

Checked against 37 real merges: the same verdict as git on all 37.
