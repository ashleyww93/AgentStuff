# AgentStuff

This repo represents a bunch of agent stuff that I use everyday. They need installing into your agent directories. They all work with [T3 Code](https://t3.codes/) which is my harness of choice.


## Skills

| Skill | Say | What it does |
|---|---|---|
| `babysit-pr` | "babysit", "watch", or "monitor" a PR | Watches a PR through review and CI, handles bot feedback, and stays rebased on `main`. Ships a `pr-wait` watcher script for harnesses without T3 Code's `watch_pull_request`. |
| `council` | "council" | Gets review from three models from different providers, and loops until they agree. |
| `leaving-pr-comments` | (automatic) | Formats comments that an agent posts on your behalf. |
| `modernize` | "modernize", or "rebase this PR" | Brings an old PR up to date: rebases it, checks for conceptual conflicts with current `main`, and says honestly whether it should stay open. |

## Install

```bash
cp -R AgentStuff/skills/* ~/.claude/skills/   # Claude Code
cp -R AgentStuff/skills/* ~/.codex/skills/    # Codex
```

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- T3 Code

## License

[MIT](LICENSE)
