# Factories

A factory is a saved fan-out: a prompt template, how many agents, a repository, budgets and a time limit. It runs when asked. Forkit never runs agents itself: a runner your team operates starts them.

## Making one

```bash
forkit factory create --name deps --prompt-file prompt.md --agents 1 --max-cost 5 --push --schedule "daily 06:30"
```

`--push` gives each run's agents a repository you push from your checkout (the runner's `--repo-from DIR`); `--repo URL` imports a public one. `--schedule` is optional. It returns a webhook address, once. The prompt is filled per agent: `{{item}}`, `{{item.field}}`, `{{input.field}}`, `{{agent}}`, `{{n}}`, `{{total}}`.

## Asking for a run

- From the CLI or API: `forkit factory run deps --items-file items.json` (a JSON array)
- From a webhook: `POST` any JSON to the address. A GitHub or Linear issue event becomes one item (title, body, number, url, labels). `forkit factory template github deps` prints a workflow.
- On a schedule: `every 15m`, `hourly`, `daily 06:30`, `weekly mon 09:00` (UTC).
- From the web: the factory's page, "Ask for a run", one item per line.

An input with `items: [...]` gives one agent per item.

## Running

```bash
forkit factory work deps --repo-from . --exec "$PWD/agent.sh"   # one factory
forkit daemon --exec "$PWD/agent.sh"              # every factory's runs
```

The runner starts each agent in its own folder with `FORKIT_API_KEY`, `FORKIT_PROMPT`, `FORKIT_TITLE` and `FORKIT_AGENT` set, and finishes the run when they are done.

## Judging

Mark finished runs good or bad (the factory's page, or `forkit factory verdict`). The Factories page shows each factory's goal, the share of runs judged good against its target, the cost and time of a run, and how many of its agents wait on you.

Templates to start from (dependency updates, flaky test hunter, dead code removal, a migration across packages, a CVE fix) are on the Factories page with their whole prompt.
