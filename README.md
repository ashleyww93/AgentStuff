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
| `resolve-cves` | "fix the CVEs" | Applies published fixes for vulnerable packages and images, proves them, and opens a PR. Proposes patches where no fix exists. |
| `review-teammate-pr` | "review <PR>" | Reviews a colleague's PR read-only, then comments or approves. |
| `update-agentstuff` | `/update-agentstuff` | Pulls this repo and installs new or changed skills. |

Outside T3 Code, `babysit-pr` waits with its bundled `pr-wait` script (see [Requirements](#requirements)).

`update-agentstuff` never runs on its own. Type `/update-agentstuff` in Claude Code or `$update-agentstuff` in Codex.

## Automatic skills

The agent uses these on its own whenever they apply.

| Skill | When it applies | What it does |
|---|---|---|
| `leaving-pr-comments` | Any GitHub comment | Marks comments the agent posts on your behalf. |
| `unslop` | Any writing | Cuts AI tells from text and adds a human voice. |

## Install

Run this once. It clones the repo into `~/.agentstuff` and installs every skill for Claude Code and Codex, whichever you have. It follows `CLAUDE_CONFIG_DIR` and `CODEX_HOME` if you've moved either agent's home:

```bash
git clone https://github.com/ashleyww93/AgentStuff.git ~/.agentstuff
python3 ~/.agentstuff/skills/update-agentstuff/scripts/update-agentstuff
```

After that, run `update-agentstuff` (above) to pick up new or changed skills. It updates the skills it installed and removes ones that have left the repo. It won't overwrite a different skill with the same name unless you pass `--force <name>`. Use `--dry-run` to see what would change.

## Configuration

Optional. A repo can set defaults for the skills in `.agentstuff.yml` at its root, with one section per skill. Copy [`.agentstuff.example.yml`](.agentstuff.example.yml) to start, and keep only the keys you want to set:

```bash
cp ~/.agentstuff/.agentstuff.example.yml .agentstuff.yml
```

| Section | Key | Meaning |
|---|---|---|
| `babysit-pr` | `gating_bots` | Review bots that must review the head before the PR is ready. Default `[coderabbit]`. |
| `babysit-pr` | `advisory_bots` | Review bots to read but never wait for. Default none. |
| `babysit-pr` | `status_bots` | CI and deploy bots whose PR comments are skipped. Default `[github-actions, vercel, netlify, railway, cloudflare]`. |
| `babysit-pr` | `review_requests` | For each review bot, the comments that ask it to review the head when its automatic reviews are off. The first is the one posted. Default: CodeRabbit's `review` and `full review` commands. |
| `babysit-pr` | `approve_requests` | For each review bot, the comments that tell it to approve without reviewing again. Default: CodeRabbit's `approve` command. |
| `council` | `reviewers` | The models to use as council members. |
| `review-teammate-pr` | `reviewers` | The models that review the PR. |
| `prod-triage` | `peer` | The peer model. |
| `prod-triage` | `log` | The triage log: a file path, or the name of a memory. |
| `resolve-cves` | `scope` | What to scan: `packages`, `images`, or both. Default both. |
| `resolve-cves` | `min_severity` | Lowest severity to fix. Default `low`. |
| `resolve-cves` | `min_release_age` | Days a release must be public before it's used. Default: the package manager's setting, otherwise 7. |
| `resolve-cves` | `split_majors` | Give each major upgrade its own PR. Default `false`. |
| `resolve-cves` | `peer` | The model that reviews major upgrades and proposed patches. Default none. |

Your own defaults go in `~/.config/agentstuff/config.yml`, in the same shape. For each key, what you say in your request wins, then the repo's file, then your own file, then the skill's default.

Every skill reads the repo's file from the base branch: the PR's base if the work has a PR, otherwise the default branch. A branch can't change its own reviewers, and a change to `.agentstuff.yml` takes effect once it is merged.

## Requirements

- [T3 Code](https://t3.codes/).
- Git.
- An authenticated [GitHub CLI](https://cli.github.com) (`gh`), used by `babysit-pr`, `modernize`, `prod-triage`, `resolve-cves`, `review-teammate-pr`, and `leaving-pr-comments`.
- For `council`, `review-teammate-pr`, and `prod-triage`: access to models from two or three different providers (for example Claude, OpenAI, and Gemini).
- For `prod-triage`: a connection to your logs and traces, such as the Axiom connector.
- For `resolve-cves` on images: Docker, and an image scanner such as [Trivy](https://trivy.dev), [Grype](https://github.com/anchore/grype), or Docker Scout.
- Python 3.9 or newer on macOS or Linux, for `update-agentstuff`, and for `pr-wait` when you use `babysit-pr` outside T3 Code. Both scripts use only the standard library.

## License

[MIT](LICENSE)
