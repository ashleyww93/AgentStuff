---
name: prod-triage
description: >-
  Check production logs, traces, and errors for real issues, agree the cause
  and fix with a peer model, and open one PR per issue. Built for repeat
  (scheduled) runs: keeps a triage log so it never reworks an issue that
  already has a PR. Use when asked to check production, triage prod errors,
  or "check Axiom for issues".
---

# Prod Triage

Find what is really broken in production, fix it with a peer model, and leave
everything else alone. Most runs should end with no PR. That is a good run,
not a failed one.

## Configuration

Before you start, read the `prod-triage` section of these files, if they exist:

1. `.agentstuff.yml` at the root of the repo, as it is on the base branch:
   the PR's base if the work has a PR, otherwise the repo's default branch.
   Fetch first, then read it with `git show origin/<branch>:.agentstuff.yml`.
   Never read it from the branch you are working on: a branch must not
   change its own settings.
2. `~/.config/agentstuff/config.yml`, the user's own defaults.

| Key | Meaning |
|---|---|
| `peer` | The peer model. |
| `log` | The triage log: a file path, or the name of a memory. |

For each key, what the user says in their request wins, then the repo's file,
then the user's file, then the default in this skill. Ignore other sections
and keys you do not know.

## 1. Read before you query

1. **The triage log.** Use the log the user names, or the `log` in the
   configuration. Otherwise use your persistent memory, and create the log
   there on the first run. If you have none of these, ask. The log says
   what earlier runs found, which PRs cover what,
   which errors are known noise, and when each item should be raised again.
2. **Open and recently merged PRs**, with `gh pr list`. An issue with an open
   PR is not new work.
3. **What is deployed.** A merged PR is not in production until a release
   ships it. Compare the version production reports with the release that
   contains the fix before you call a fixed issue a recurrence.

## 2. Query

- Use dataset and field names from the tool's schema (for example Axiom's
  `listDatasets` and `getDatasetFields`) or from the log's field notes.
  Never guess a field name. A query on a guessed field returns nothing and
  looks like a quiet day.
- Cover every place errors live. Spans, application log levels, and client
  logs often use different fields. The log's field notes should list them.
- Start from the previous run in the log, and cover at least the last 24
  hours. Widen the window only to check whether something recurs. Queries
  cost money, so keep them narrow.
- Group errors by service, operation, and message, with counts, first and
  last seen, and how they spread across customers or devices.

## 3. Sort

Put every error group into one of these:

- **Covered:** an open PR, or a merged fix not yet released. Note it and move
  on. Do not rework it.
- **Known noise:** listed in the log as benign. Re-raise it only if it meets
  the condition the log recorded, such as a burst across many devices.
- **Upstream or infrastructure:** a third-party outage, a database failover,
  or offline client networks. Record it. Do not open a code PR.
- **Configuration:** a customer or environment set up wrong. Record it and
  list it in your report as an action for a person. Do not paper over it in
  code.
- **Real and new:** a bug in our code that customers hit. Investigate it.

A single hit, or one device retrying, is usually not worth a PR. Record it,
with the condition that would make it worth one.

## 4. Investigate with a peer

For each real issue, bring in one peer model from a different provider, at
high reasoning effort. Use the one the user names, or the `peer` in the
configuration. In T3 Code, start it with
`delegate_task`.

- Give the peer the evidence, not your conclusion: the queries, counts, sample
  events, and the code paths involved.
- **Agree on the cause first.** If you cannot prove it, say how likely it is
  and what evidence is missing, and record it as unconfirmed.
- **Then agree on the fix.** Keep it to the smallest change that fixes the
  cause. Write down what you are leaving alone on purpose.
- Check the peer's claims against the code and data yourself. Agreement is
  not proof.

If you and the peer cannot agree, open no PR. Record both positions and raise
it in your report.

## 5. Fix and open the PR

- One issue per PR, on its own branch from the latest default branch.
- Add a test that fails without the fix.
- **Both review the finished diff.** Open the PR only once you and the peer
  agree it is right. Fix what either of you finds, then review again.
- Write the description from the evidence: the symptom with counts and
  times, the cause and how sure you are, the fix, and what you left alone.
  Follow the repo's PR template if it has one.
- Then use the `babysit-pr` skill to take the PR through CI and review.

## 6. Log the run

Add one entry to the triage log, even when nothing was wrong:

- the date, and whether you consulted the peer or opened a PR;
- open PRs and their state, and what production is running;
- each issue: its counts and time window, how you sorted it, the PR or the
  reason for no PR, and the condition for raising it again;
- causes you could not confirm, and actions for people;
- field notes and query shortcuts you learned, so the next run does not have
  to work them out again.

Keep entries short. When an older entry's issue is fixed and released, say so
in the new entry instead of rewriting history.

## Report

Lead with the outcome: a PR opened (with its link), or nothing needing a fix.
Then list the covered issues with their PRs, anything new that is not fixed
yet and why, actions for people, and a one-line summary of the noise.
