# CLI

```bash
npm i -g forkit-cli    # or: npx forkit-cli <command>
```

The output of `forkit help`:

```
forkit: the coordination system for agent teams

  forkit init [--url URL] [--yes]       sign in, create agent keys, connect Claude Code and Codex
  forkit login | logout | whoami        sign this terminal in as you
  forkit watch                          live inbox: answer, allow or deny with one key
  forkit inbox [--json]                 what needs you, once
  forkit ask [--tool T] [--run] -- cmd  ask permission for a command (exit 0 allowed, 1 denied, 2 no answer)
  forkit run [--title T] [--on-conflict CMD] -- <command>
                                        run any agent under Forkit: reports its changes, keeps it off files others claimed
                                        (read-only; a change made anyway is set aside), writes messages to .forkit/inbox.md,
                                        ends it if its fan-out stops, and checks its work merges with its peers' when it exits
  forkit claim PATTERN… [--ttl S] [--shared] [--reason T]  claim files before changing them (exit 1 if one is taken)
  forkit release                        release this session's claims
  forkit message --to AGENT -m TEXT [--question]  a message to another agent
  forkit messages [--wait S]            messages for this session from people's agents and other agents
  forkit handoff --to codex|claude|<command> [--thread ID] [-m NOTE] [--dry-run]
                                        hand this checkout's session to another agent: a brief in .forkit/handoff.md
                                        (what was asked, where it got to, files, the change, your note), then starts it
  forkit notify '<json>'                Codex hook: notify = ["forkit", "notify"]
  forkit init --sandbox [--project]     hooks only, nothing asked: for a sandbox image or CI (--project: into this repo's .claude/)
  forkit fanout create --name N --agents N [--ttl S] [--parent THREAD] [--max-tool-calls N] [--max-cost USD] [--keep-days N]
                                        keys for agents this agent starts elsewhere, printed once as JSON
  forkit fanout list | add ID --agents N | stop ID
  forkit usage --model M [--input N --output N | --cost USD]  report what a session used, for any model or tool
  forkit share --to AGENT [-m TEXT] [-- PATHS]  send another agent your change itself, as a patch on a message
  forkit apply MESSAGE_ID [--check] [--replace] [--allow-config]  apply a patch another agent sent you; --replace: theirs over your own change (kept as a backup)
  forkit check-merge [--exclude PATH]   would your change merge with the other agents' of your fan-out?
  forkit factory create | list | show | run | work | verdict | asks | delete
                                        a saved fan-out, run on request, by webhook or on a schedule; work is the runner
  forkit fanout create ... --shadow     a shadow run: what would need a person is refused and listed
  forkit fanout create ... --plan ID    only once a person approved that plan's current version
  forkit plan submit FILE [--title T] [--plan ID] [--thread ID] [--phases a,b,c] [--conflict LINE:PHASE:WHY]... [--wait [S]]  a plan people review and approve first; --plan sends a new version; --phases names approval steps (research,design,plan); --conflict marks a line that changes an earlier phase; --wait exits 0 approved, 1 changes, 2 waiting, 3 rejected, 4 a person edited it
  forkit plan show ID                   a plan's state, version, phases and comments
  forkit import humanlayer [DIR] [--dry-run]  HumanLayer task files (.humanlayer/tasks/*) as Forkit plans
  forkit daemon --exec CMD              run every factory's agents on this machine as runs are asked for
  forkit fanout create ... --repo URL [--branch B]  each agent works in its own fork of URL (public repositories)
  forkit repo clone [DIR] | info        (a fan-out's agent) clone your fork; git asks Forkit for a fresh token each time
  forkit fanout collect ID [DIR] [--merge]  every agent's pushed work as branches agent/<name>; --merge into fanout/<name>
  forkit fanout clean ID                delete the fan-out's repositories now (kept 7 days after it ends otherwise)
  forkit fanout create ... --repo-from DIR [--branch B]  any private repository: pushed from your checkout, no token given to Forkit

Environment: FORKIT_API_KEY, FORKIT_URL, FORKIT_CAPTURE=full|minimal|off, FORKIT_PERMISSION_WAIT, FORKIT_REPLY_WAIT (seconds, max 840), FORKIT_PARENT_THREAD (the planner thread that started this session), FORKIT_ON_TIMEOUT=deny (no terminal: refuse what nobody answered), FORKIT_THINKING=0 (send subagent calls but not the agent's thinking; FORKIT_CAPTURE=minimal or off sends neither), FORKIT_TRACE=1|0 (thinking and subagent calls at all; off by default for fan-out agents)

```

Exit codes worth knowing: `forkit ask` 0 allowed, 1 denied, 2 no answer; `forkit check-merge` 0 clean, 1 conflict, 2 could not check; `forkit plan submit --wait` 0 approved, 1 changes asked, 2 waiting, 3 rejected, 4 edited by a person; `forkit run` 3 when a merge conflict was left unresolved.
