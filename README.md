# AgentStuff

This repo represents a bunch of agent stuff that I use everyday. They need installing into your agent directories. They all work with [T3 Code](https://t3.codes/) which is my harness of choice.


## Invocable skills

Ask for these by name or with the phrases below.

| Skill | Say | What it does |
|---|---|---|
| `babysit-pr` | "babysit this PR" | Watches a PR through review and CI until it's ready to merge. |
| `council` | "council" | Reviews with up to 3 models from different providers until they agree. |
| `external-reply` | "draft a reply to this" | Drafts an answer to a customer or partner. Never sends it. |
| `modernize` | "modernize this PR" | Rebases an old PR and checks whether it still belongs. |
| `prod-triage` | "check prod for issues" | Finds real production errors and fixes them with a peer model. |
| `review-teammate-pr` | "review <PR>" | Reviews a colleague's PR read-only, then comments or approves. |

Outside T3 Code, `babysit-pr` waits with its bundled `pr-wait` script (see [Requirements](#requirements)).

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

- [T3 Code](https://t3.codes/).
- Git.
- An authenticated [GitHub CLI](https://cli.github.com) (`gh`), used by `babysit-pr`, `modernize`, `prod-triage`, `review-teammate-pr`, and `leaving-pr-comments`.
- For `council`, `review-teammate-pr`, and `prod-triage`: access to models from two or three different providers (for example Claude, OpenAI, and Gemini).
- For `prod-triage`: a connection to your logs and traces, such as the Axiom connector.
- For `babysit-pr` outside T3 Code: Python 3.9 or newer on macOS or Linux, to run `pr-wait`. It uses only the standard library.

## License

[MIT](LICENSE)
