---
name: review-teammate-pr
description: >-
  Review a pull request someone else wrote, then post comments or approve.
  Use when the user says "review <PR>", or asks to recheck, check again, or
  re-review a teammate's PR.
---

# Review Teammate PR

The user wants a decision on someone else's PR: comments where it is wrong,
approval where it is right. Post that decision on GitHub yourself unless the
user says otherwise. Never merge, close, or push to the author's branch.

## Review behaviour, not presentation

Never comment on, or withhold approval over, the PR title, description,
template sections, screenshots, or commit messages. This overrides any repo
template, contributing guide, or other skill that asks for them.

Judge the PR on:

- what it changes at the current head, traced through the code it touches;
- the linked ticket's acceptance criteria, when you can read the ticket. If you
  cannot, say so in your report and carry on;
- the conventions of the area it touches.

## Review

1. Record the head SHA, base, checks, mergeability, and existing reviews and
   threads. Read the whole diff at the head.
2. Read the existing threads first. Do not repeat a point a person or bot
   already raised. Do not reopen a point the author answered, unless the
   answer is wrong.
3. Check out the head in a disposable worktree and run the focused tests for
   the touched areas.
4. Reproduce every finding before you post it, with a failing test, a probe,
   or an exact trace through the code. Drop what you cannot reproduce, or post
   it as a question and say it is unverified.
5. Right before posting, check the head has not moved. If it has, review the
   new commits first.

If the user names a second model, get its independent review. Check its
findings against the code yourself, and post or approve only what you both
agree on.

If rounds of bot fixes have grown the PR well past its ticket, say so.

## Post

- **Blocking findings:** one review with inline comments on the exact lines.
  Each says what fails, how you reproduced it, and the smallest fix you see.
  Withhold approval.
- **Only non-blocking findings:** approve, and list them as non-blocking
  follow-ups.
- **No findings:** approve with a short note of what you verified.

Use the `leaving-pr-comments` skill for every comment and review body. Skip
praise, restating the diff, and nits a linter would catch.

## Recheck

"Recheck", "check again", and "same rules" mean a fresh review of the new
head under the original instructions, including any second model.

- Review the whole new head, not only your earlier comments.
- For each earlier finding, rerun its reproduction. Resolve your thread when it
  is fixed. Reply with what is still wrong when it is not.
- Approve once nothing blocking remains.

## Report

Lead with the decision and its link: approved, or comments posted. Then give
the head SHA, the findings, what you ran, and what you could not verify.
