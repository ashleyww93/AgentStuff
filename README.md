# AgentStuff

This repo represents a bunch of agent stuff that I use everyday. They need installing into your agent directories. They all work with [T3 Code](https://t3.codes/) which is my harness of choice.


## Invocable skills

Ask for these by name or with the phrases below.

| Skill | Say | What it does |
|---|---|---|
| `babysit-pr` | "babysit this PR" | Watches a PR through review and CI until it's ready to merge. |
| `council` | "council" | Reviews with three models from different providers until they agree. |
| `modernize` | "modernize this PR" | Rebases an old PR and checks whether it still belongs. |

Outside T3 Code, `babysit-pr` waits with its bundled `pr-wait` script, which needs Python 3.

## Automatic skills

The agent uses these on its own whenever they apply.

| Skill | When it applies | What it does |
|---|---|---|
| `leaving-pr-comments` | Any GitHub comment | Marks comments the agent posts on your behalf. |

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
