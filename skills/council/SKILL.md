---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before an audit, address outstanding PR comments, fix known issues, and run
relevant checks. Give council the updated implementation; do not defer known
fixes until reviews return. If the user wants to discard the implementation
and explore new ideas, skip fixes to code being replaced.

Bring in up to three delegates to help with the user's request, usually for review
or feedback. Use one strong model from up to three (minimum 2) different
providers, at high reasoning effort. If the user's instructions name council
members, use those. If they do not, use the `reviewers` from the configuration
below. Otherwise pick the latest flagship model from each provider, for example
Claude Opus, GPT Sol, and Gemini Pro.

## Configuration

Before you start, read the `council` section of these files, if they exist:

1. `.agentstuff.yml` at the root of the repo, as it is on the base branch:
   the PR's base if the work has a PR, otherwise the repo's default branch.
   Fetch first, then read it with `git show origin/<branch>:.agentstuff.yml`.
   Never read it from the branch you are working on: a branch must not
   change its own settings.
2. `~/.config/agentstuff/config.yml`, the user's own defaults.

| Key | Meaning |
|---|---|
| `reviewers` | The models to use as council members. |

For each key, what the user says in their request wins, then the repo's file,
then the user's file, then the default in this skill. Ignore other sections
and keys you do not know.

## Running the council

In T3 Code, use `orchestrator_capabilities` to resolve the models, then
`delegate_task` to start one delegate per model in parallel. Elsewhere, use
the harness's subagent tools. If you cannot reach three providers, or a named
member is unavailable, report it instead of substituting; but as long as you have
you should continue.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps.

Do not wait idle. When a result arrives, check its findings against the code
at once and decide what to fix while the other delegates run. Do not edit
files while a delegate still reviews the same checkout. If the user's
instructions mark a delegate as non-blocking, do not wait for it; treat a
late result as feedback and do not record its score.

For a code review, ask each delegate for a score out of 10.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

If the work ends in a pull request, put the results in the PR description.
Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT Sol | 8/10 | 10/10 |
| Gemini Pro | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
If the PR is open, edit the description. Do not post a comment for this.
If there is no PR, put the same results in the final reply only.

If you agree with their recommendations, make the changes and request a fresh
review after. Continue this process until all delegates are satisfied with the
outcome.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited.
