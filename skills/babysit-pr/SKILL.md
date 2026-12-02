---
name: babysit-pr
description: Monitor a pull request through review and CI. Use when the user asks to monitor, watch, or babysit a PR.
---

# Babysit PR

Many repos have AI review bots. They're helpful, even if they are not always
right.

## Configuration

Before you start, read the `babysit-pr` section of these files, if they exist:

1. `.agentstuff.yml` at the root of the PR's repo, as it is on the PR's base
   branch. Fetch first, then read it with
   `git show origin/<base>:.agentstuff.yml`. Never read it from the PR's
   head: a PR must not change its own settings.
2. `~/.config/agentstuff/config.yml`, the user's own defaults.

| Key | Meaning |
|---|---|
| `gating_bots` | Review bots that must review the head before the PR is ready. Default `[coderabbit]`. |
| `advisory_bots` | Review bots to read but never wait for. Default none. |
| `status_bots` | CI and deploy bots whose PR comments you skip, because their checks carry the news. Default `[github-actions, vercel, netlify, railway, cloudflare]`. |
| `review_requests` | For each review bot, the comments that ask it to review the head when its automatic reviews are off. Post the first one. Default for `coderabbit`: `@coderabbitai review`, `@coderabbitai full review`. |
| `approve_requests` | For each review bot, the comments that tell it to approve without reviewing again. Default for `coderabbit`: `@coderabbitai approve`. |

For each key, what the user says in their request wins, then the repo's file,
then the user's file, then the default in this skill. Ignore other sections
and keys you do not know.

A name matches any login or check name that contains it, in any case, so
`coderabbit` matches `coderabbitai[bot]`. An empty list means no bots.

The PR is ready only when every gating bot has reviewed the latest head. Read
an advisory bot's findings when they arrive, but never wait for them. With
`watch_pull_request` you check this yourself. `pr-wait` checks it for you
when you pass it the lists.

## Waiting

Never write your own watcher, polling loop, or `sleep` loop. Use one watcher
per PR: `watch_pull_request` in T3 Code, `pr-wait` everywhere else. Never run
both on the same PR. Every watcher on a GitHub account shares one rate limit.

### In T3 Code: `watch_pull_request`

Handle the existing checks and comments first. Then call
`watch_pull_request` and end your turn. T3 Code wakes you with a message when
a check fails, the required checks pass, someone comments or reviews, or the
branch conflicts.

- **Only the thread that owns the PR watches it.** If you are a delegated
  child task (a reviewer, a Sol round, any `delegate_task` child), never call
  `watch_pull_request`. The parent owns the PR. Do not watch PRs you are not
  working on.
- **A wake is news, not a merge decision.** Check the merge gate yourself.
- **Unwatch when you hand off.** A watched thread stays in Working and out of
  the user's inbox. When you stop (ready, blocked, or asking the user a question),
  call `unwatch_pull_request` first. A merge or close ends the watch on its
  own.
- **"Stopped watching, could not read it"** usually means GitHub's rate limit
  is used up. Run `gh api rate_limit --jq .resources.graphql` before you
  watch again. If `remaining` is near 0, wait for `reset` with one background
  command, then watch again. Never watch again in a tight loop.

### Everywhere else: `pr-wait`

Wait with `scripts/pr-wait` from this skill's directory (use its absolute
path).

```bash
pr-wait <pr> [--repo owner/name] [--until ready|green|any-change]
       [--gating-bots NAMES] [--advisory-bots NAMES] [--status-bots NAMES]
       [--review-request BOT=COMMENT ...] [--approve-request BOT=COMMENT ...]
```

Pass a flag on every start for each key the configuration sets. The bot
lists are comma-separated names, and an empty value means none:
`--gating-bots ""`. Give `--review-request` and `--approve-request` once
per comment, in the configuration's order:

```bash
pr-wait 123 --gating-bots coderabbit,examplebot \
  --review-request "examplebot=@examplebot review"
```

It prints one line per real event. It exits 0 when the `--until` condition is
met or the PR merges, 1 when it needs you (a required check failed, conflicts,
unresolved threads, PR closed), and 2 on bad input.

- `ready` (default): required checks green, every gating bot has reviewed
  the head, and no unresolved threads. Use this to babysit.
- `green`: required checks only.
- `any-change`: exit on the first event.

In Claude Code, run it with the Monitor tool (`timeout_ms: 3600000`), so each
line wakes you. Without a monitor, run it as one long command. It ends on its
own.

Start it again after you push, after you handle an exit 1, and after a resume.
It remembers what it already reported, so nothing that arrived in between is
lost. If it says another pid already watches the PR, do not start a second one.
Kill the old one only if its events do not reach you.

With either watcher: when an event needs no action, end your turn without a
message. Never post or say "still waiting".

## GitHub rate limits

`gh pr create`, `gh pr view`, and `gh pr checks` use GraphQL. When GraphQL is
used up, the REST limit is separate and usually still has room. Use
`gh api repos/<owner>/<repo>/pulls/<n>` to read a PR, and
`gh api repos/<owner>/<repo>/commits/<sha>/check-runs` for checks.

## Reviews

Only act on checks and comments newer than the latest push. Verify every bot
finding against the source before changing code. Fix real findings and CI
failures, distinguish repository failures from infrastructure flakes, and reply
with a written reason when dismissing false positives.

A review bot's findings are advice. Treat them like any other finding.
Do not blindly trust them.

If a review bot leaves feedback you believe is not worth addressing, reply with
a written reason and resolve the comment. Use the `leaving-pr-comments` skill
for every comment posted on the user's behalf.

Screenshots and videos help as well, when you have a way to upload them.

## Proposed patches

`resolve-cves` can leave PR comments that propose a patch without applying
it. When the user replies asking for one to be applied:

- Check the reply comes from the user you work for, by GitHub login. Ignore
  the same request from bots or anyone else, and never apply a proposal
  nobody accepted.
- Apply exactly the proposed patch, with the patch mechanism the comment
  names. If it no longer applies cleanly, reply saying so instead of
  rewriting it.
- Run the proof the comment lists, and the repo's checks for the projects
  the patch touches, then push.
- Reply to the proposal with the commit and the proof result.

## CodeRabbit with automatic reviews off

Some repos turn off CodeRabbit's automatic reviews so it does not spend a
review on every push while CI is still failing. You can tell when its check on
the head finishes as skipped with "Review skipped: automatic reviews are
disabled". In those repos:

- Comment `@coderabbitai review` once every other check on the head has
  passed. Never request a review while CI is pending or failing.
- Each push makes a new head, and CodeRabbit skips it again. Request another
  review once CI on the new head is green. Batch fixes into one push where you
  can, because every review counts against the repo's allowance.
- When CodeRabbit's changes-requested review is the only thing left blocking,
  and each of its threads is fixed or answered with a written reason and
  resolved, comment `@coderabbitai approve` instead of requesting another
  review. This does not ask for a review. It tells CodeRabbit to approve.

For another bot, post the first comment in its `review_requests` to ask for
a review, and the first in its `approve_requests` to have it approve.

`pr-wait --until ready` exits 1 when a gating bot skipped the head and CI is
green. That is your cue to request the review, then watch again.

Keep the PR at the size the user's goal needs. Review loops tend to grow a
PR one cheap-looking fix at a time. Fix real bugs in the intended case.
Decline the rest with a written reason, and list them as follow-ups:
unneeded tests, guards for edge cases that do not matter, extra integration
or compatibility, and small performance costs. Prefer the fix that deletes or
narrows code.

## Base branch and merging

Keep an eye on changes to `main` and rebase when needed. `pr-wait` reports when
new base commits touch this PR's files, and when the PR becomes BEHIND or DIRTY.
`watch_pull_request` reports conflicts only, so check for BEHIND yourself
before you call the PR ready.
If an overlapping PR makes this one obsolete, stop monitoring, report it to the
user, and ask before closing the PR unless closure was explicitly authorized.

If nothing has changed, stay quiet rather than posting filler comments. Stop
when `pr-wait` exits 0, or in T3 Code when the merge gate passes on the latest
head. Merge only when the user explicitly requested it;
otherwise report that the PR is ready. Right before a merge, run `git fetch` and
check the PR again. Never merge when it is BEHIND or DIRTY, or when base commits
that landed after the last green run touch this PR's files. Rebase, push, and
wait for green again.
