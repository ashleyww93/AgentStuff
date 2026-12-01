---
name: review-teammate-pr
description: >-
  Review a pull request someone else wrote with independent reviewer models,
  then post one combined review: comments or approval. Read-only: never fixes
  the PR. Use when the user says "review <PR>", or asks to recheck, check
  again, or re-review a teammate's PR.
---

# Review Teammate PR

The user wants a decision on someone else's PR: comments where it is wrong,
approval where it is right. Several reviewer models check it. You decide what
is true and post one review.

## Read-only

You review. You never take over the PR.

- Never push to the author's branch, commit, open a fix PR, or apply your
  suggested fixes, even small ones. Put the fix in your comment instead.
- Never merge, close, rebase, or change the PR's base, title, description, or
  labels.
- Do not invoke skills that change code or push, even when a finding makes it
  tempting.
- Local work is limited to a disposable checkout of the PR head for running
  tests and reproductions. Throw it away when you finish.
- The only things you post on GitHub are review comments, replies to your
  own threads, resolving your own threads, and approval. Post them yourself
  unless the user says otherwise.

The burden of truth is yours. A finding goes in the review only if you verified
it against the code. A finding does not become true because several reviewers
agree, and it is not false because only one reviewer raised it.

## Configuration

Before you start, read the `review-teammate-pr` section of these files, if they exist:

1. `.agentstuff.yml` at the root of the PR's repo, as it is on the PR's base
   branch. Fetch first, then read it with
   `git show origin/<base>:.agentstuff.yml`. Never read it from the PR's
   head: a PR must not choose its own reviewers.
2. `~/.config/agentstuff/config.yml`, the user's own defaults.

| Key | Meaning |
|---|---|
| `reviewers` | The models that review the PR. |

For each key, what the user says in their request wins, then the repo's file,
then the user's file, then the default in this skill. Ignore other sections
and keys you do not know.

## 1. Prepare

1. Record the head SHA, base, checks, mergeability, and existing reviews and
   threads. Read the whole diff at the head.
2. Read the linked ticket's acceptance criteria, if you can. If you cannot,
   say so in your report and carry on.
3. Check the PR template yourself. The reviewers do not judge format.
   - Look on the base branch for `pull_request_template.md` in `.github/`, the
     repo root, or `docs/`, or a `PULL_REQUEST_TEMPLATE/` folder in one of
     those. If the repo has none, check the owner's `.github` repo, which can
     supply an organization-wide default.
   - **Template found:** compare the PR description with it. Each required
     section that is missing, or left as placeholder text, is a finding. Do
     not judge the quality of the writing.
   - **No template:** never comment on, or withhold approval over, the title,
     description, template sections, screenshots, or commit messages.

## 2. Start the reviewers

Start the reviewers in parallel, using one strong model from each of up to
three different providers (at least two), at high reasoning effort. If the
user names reviewers, use those. If they do not, use the `reviewers` from the
configuration above. In T3 Code, use `orchestrator_capabilities` to resolve
the models, then start one `delegate_task` per model. Elsewhere,
use the harness's subagent tools. If you cannot reach two providers, or a
named reviewer is unavailable, tell the user rather than substituting one.

Give each reviewer the same brief:

- the PR URL, head SHA, base, and ticket criteria;
- the existing threads, so they do not repeat points already raised or
  answered;
- the read-only rules above. They also must not post to GitHub, and must not
  edit files in any checkout but their own scratch copy;
- skip PR format, the title, and commit messages, because you handle those;
- for each finding, return the file and line, what fails, how they
  reproduced it, the smallest fix, and whether it blocks merging. Ask them to
  end with an overall verdict;
- before they report, delete every checkout, worktree, and temporary file they
  created for the review, and name any they could not delete.

## 3. Wait for every reviewer

Take no GitHub action until every reviewer has finished. While you wait, do
your own review and start verifying findings as they arrive.

Your own pass is there so you can judge the reviewers' findings. It does not
outrank them. A finding you missed is no weaker for that, and "I found
nothing" is not a reason to reject one. Check it against the code like any
other.

If a reviewer fails, retry it once. If it fails again, tell the user and ask
whether to go ahead without it.

## 4. Decide

Check every finding against the code at the head, whichever reviewer it came
from, and include your own:

- Reproduce it with a failing test, a probe, or an exact trace through the code.
- **Keep** what you reproduced. Merge duplicates into one finding.
- **Reject** what you could not reproduce, or what is wrong. Record why.
- Set each finding's severity yourself. A reviewer's label is only a
  suggestion.
- Drop points that existing threads already cover.
- If rounds of bot fixes have grown the PR well past its ticket, say so.

Right before posting, check that the head has not moved. If it has, review the
new commits and send them to the reviewers again.

## 5. Post one review

- **Blocking findings,** including template gaps: one review, with inline
  comments on the exact lines. Each comment says what fails, how it was
  reproduced, and the smallest fix. Withhold approval.
- **Only non-blocking findings:** approve, and list them as non-blocking
  follow-ups.
- **No findings:** approve with a short note of what was verified.

Write the review in one voice, with no attribution to reviewers. Use the
`leaving-pr-comments` skill for every comment and review body. Skip praise,
restating the diff, and nits a linter would catch.

## Clean up

After posting, delete your disposable checkout. Then check that each reviewer
deleted theirs, and delete any that are left. Only remove checkouts made for
this review. Leave the user's own worktrees alone.

## Recheck

"Recheck", "check again", and "same rules" mean a new round on the new head,
under the original instructions and with the same reviewers.

- Brief the reviewers on the whole new head, together with your earlier
  findings.
- Rerun each earlier finding's reproduction yourself. Resolve your thread
  when it is fixed. Reply with what is still wrong when it is not.
- Approve once nothing blocking remains.

## Report

Lead with the decision and its link: approved, or comments posted. Then give
the head SHA and a table of every finding: which reviewers raised it, whether
you kept or rejected it, and why. End with what you ran, what you could not
verify, and any review checkout you could not delete.
