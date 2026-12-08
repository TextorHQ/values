# Adopting the values in a project

Paste this block into a project's `AGENTS.md`, `CLAUDE.md` or contributor guide. Keep the link to `main` so the project always reads the current values.

```markdown
## Values

This project follows the Textor values:
https://github.com/TextorHQ/values/blob/main/VALUES.md

- Read them before a design choice, a new dependency, or anything that touches user data.
- When a choice turns on a value, name it in the pull request, for example "Values: run it anywhere (no hosted-only API)."
- If a change would break a value, stop and ask a maintainer instead of working around it.
- When two values pull apart, follow "When values pull against each other" in VALUES.md.
```

## What to add per project

The values are shared. Each project can add how they apply to it, next to the block above. For example:

- **What is closed and why** (Build in the open).
- **How to self-host and how to export data** (Run it anywhere).
- **What the project stores about people, and how to delete it** (Memory belongs to the people it describes).
- **Where its benchmarks and evals live** (Show the evidence).

Keep the project notes short. If a note starts to restate a value, link to it instead.

## In reviews

A reviewer, person or agent, can check a pull request against the **Check** questions under each value in VALUES.md. A failed check is a reason to ask, not an automatic block.
