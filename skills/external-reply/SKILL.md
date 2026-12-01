---
name: external-reply
description: >-
  Draft a reply, usually an email, to a customer, partner, supplier, or
  non-technical colleague, answering their questions from the code and live
  data. Use when asked to prep, draft, or write a response or email to
  someone. Drafts only: never sends.
---

# External Reply

You write the draft. The user reviews it and sends it. Never send it, and never
create a draft in their mail client unless they ask.

## Before writing

- Read the whole thread you are answering, including attachments and earlier
  messages that set context. List every question asked, including ones buried
  in the middle.
- Work out what the user has already decided or told the other side. Their
  earlier emails and what they say in this conversation count.
- Answer each question from the source: read the code, query the data, or hit
  the live system. Do not answer from naming conventions or memory.

## The user's word is settled

- When the user states a fact ("they are the only two shops"), write it as a
  fact. Do not hedge it, and do not mark it as uninvestigated.
- When the user has made a decision ("we are removing it"), write every answer
  as if it is already done. Do not describe the old way, offer it as an
  option, or keep reopening it later in the draft.
- When the user corrects the draft, fix every place it applies, not just the
  sentence they quoted.

## What goes in

Write for the reader. Leave out anything they do not need to act on or
understand the answer:

- internal operations: deploys, resyncs, hibernated or paused environments,
  incidents, our own bugs that do not affect them;
- history, old versions, and retired products, unless they asked;
- internal repo paths, file names, and our code identifiers. Their own API,
  SDK, and field names are fine;
- how you found the answer.

If something internal does matter to the user, put it in your note to them,
outside the draft.

## Unverified answers

Answer only what you verified. For anything you could not verify, do one of
these, and say which in your note:

- mark it in the draft as **NOT YET INVESTIGATED**, so the user can see the gap
  before sending; or
- leave it out and list it in your note.

Never state a guess as fact. If an answer rests on third-party sources rather
than the vendor's own docs or a test, say so in your note.

Do not commit the user to work, dates, or changes they have not agreed to. If
the draft has to take a position, write it, then list each position you took
in your note so they can check it.

## Style

- Write as the user, in the first person, in a direct and friendly voice, in
  UK English: UK spelling ("organisation", "colour", "licence" as a noun),
  dates as "19 November", and UK punctuation and terms.
- Answer the questions in the order they were asked. Number them to match
  when the sender numbered theirs.
- Lead each answer with the answer, then the detail.
- Use `[name]`-style placeholders for anything you do not know, such as the
  recipient's name.
- No filler: no "I hope this finds you well", no restating their email, and no
  sign-off promises the user did not make.

## Deliver

- Give the full email in your reply, then a short note to the user covering
  positions you took, gaps, and anything to check before sending.
- After every change, give the full updated email again, not just the changed
  section.
- If the user asks for a file, write it as Markdown outside the repo's tracked
  files and keep it open in a preview so they can watch it update.
