# Ledger Triage

Use this reference for `mode: ledger-triage`: a post-audit maintenance mode
that turns a growing `BLINDSPOT_LEDGER.md` into a small set of owner decisions
and safe cleanup actions. It is not a new blindspot audit. Do not run the
audit interview or its snapshot guard. On a reply, go to Applying Collected
Decisions and, for packaged pages, Collect And Validate in the board guide.

## Purpose

Ledger triage exists because a good ledger can still become too heavy for the
owner to act on. The mode reads existing findings, decision packets, skipped
items, and archives, then groups them by the kind of action needed. It should
reduce cognitive load, not discover more work.

The mode succeeds when the owner can handle many ledger rows in one pass:
approve easy cleanup, make a few bundled decisions, ask for simpler
explanations where needed, and leave only the real unresolved choices open.

## Consent Gate

Ledger triage is a decision collection workflow. It is NOT permission for the
agent to decide outcomes.

Do not interpret requests like "clean up the ledger", "organize the ledger",
"proceed with ledger decisions", or localized equivalents as permission to
mark rows `accepted`, `deferred`, `resolved`, `rejected`, move rows to the
archive, rewrite awareness values, or close decision-packet items.

Inspect, group, run cheap read-only checks, and recommend. Apply only
an explicit owner choice tied to a presented item or a defined bundle.
A typed answer, a native selection and a validated page submission carry
the same meaning. Never turn a recommendation, default, omission, dismissal
or "I submitted" message into a choice. With no decisions, report that
answers are pending; leave the entire ledger, including the log, unchanged.

## Mode Boundary

- Do not run the normal fresh-eyes scan.
- Do not create new blindspot findings unless the ledger itself is broken in a
  way that blocks triage, such as unreadable rows or no stable IDs. Report those
  as triage blockers, not project findings.
- Do not make implementation changes to the target project before the owner
  selects an action that explicitly requires implementation.
- Do not mass-normalize local status language. Preserve the ledger's existing
  style and only update rows the owner selected.
- Do not treat `safe_accept`, `quick_cleanup`, or a cheap verification as
  authorization. They mean "safe to recommend", not "safe to apply."
- Do not delete ledger history. Compress resolved/rejected rows per
  `ledger-lifecycle.md`.

## Inputs To Read

Read the existing ledger once, using sections or bounded excerpts as needed:

- `Project Context`
- `Audit Log`
- open `Findings`
- `Resolved Archive`
- `Skipped For Now`
- `Decision Packet`

When a row looks stale or likely resolved, do only the cheapest repo-local
verification needed to avoid a wrong recommendation. Do not run builds, tests,
network scans, or expensive checks merely for triage; present them as owner
confirmation or next checks.

## Triage Categories

Use these categories internally when grouping items:

- `quick_cleanup`: already resolved, duplicated, rejected, or stale enough to
  archive after a cheap verification.
- `safe_accept`: low-risk tracking or documentation follow-up the owner can
  approve with one action.
- `decision_bundle`: several rows depend on one product, operations, release,
  or positioning decision.
- `needs_owner_detail`: the right action depends on owner preference, audience,
  budget, timing, or appetite for scope.
- `needs_external_confirmation`: legal, tax, security, payment, platform,
  provider, or regulation items that need authoritative confirmation.
- `needs_reexplain`: the item is too unfamiliar or jargon-heavy for the owner
  to classify confidently.

Each group names the recommended action, but the owner must be able to choose a
different option without rewriting prose by hand.

## Plain-Language Requirement

Rows marked `unknown_unknown`, `unconfirmed`, localized equivalents such as
`미확인`, or anything in the owner's weak domain need a self-contained plain
explanation. Include:

- who is affected, when, and under which conditions, in the owner's language.
- what the source establishes versus what the audit assumes.
- why the difference matters; mention any simple exception that changes it.
- what the owner can choose.
- which choice is recommended and why.

Do not use internal labels as visible explanations. "Resolved candidate" means
nothing to a beginner; say "this looks already fixed, but I need one quick
confirmation before archiving it."

Keep metadata out of readable content. Put source position and stable IDs in
small metadata; put only the issue or decision itself in the summary. Every
choice says what will happen and what stays unchanged. Avoid raw enums such as
`accepted`, `resolved_candidate`, `pending`, or `unknown_unknown` as the main
visible text when the owner's language is not English.

Write for a non-specialist owner, roughly middle-school reading level. Avoid
unexplained shorthand and imported terms. Prefer "purchase/contact button" over
"CTA", "send the form without leaving the page" over "AJAX", "screen-reader
description" over "ARIA", and "movement-reduction setting" over
`prefers-reduced-motion`.

## Ask About Decisions, Not Rows

Use Shared Core and Capability Detection in `host-surfaces.md`. Do not
ask what the owner already knew. A triage answer is about what to do next.
Never infer awareness from a status, an option, or a board's copied metadata.

1. Read evidence before asking. Check the simplest alternative explanation.
   If a supposed conflict disappears, correct the premise before asking.
   Distinguish an optional idea from a required fix. Use a sentence, not
   another intake form. If audience, scope or a standing decision
   would change several recommendations, ask about that one fact first
   only if you cannot check it yourself. Reuse earlier answers.
2. Bundle only items sharing an outcome. Name affected items in plain
   language, separate independent actions and allow individual exceptions.
   Give alternatives when useful, including leaving an item unchanged.
   In particular, distinguish "record this in the ledger", "let me check"
   and "change these files now". Neither recording nor deferring starts work.
3. Fit the format to the decisions. A short reply may be enough. For many
   choices, offer compact groups, a native questionnaire or a temporary page.
   For work across turns or notes per item, prefer a resumable page.
   "Leave unanswered" is not "keep this open" or "defer". Respect the current
   tool's limits: ask `now` rows first, then decisions that unblock others.
   List any remaining items briefly with their IDs and plain titles. Never
   silently drop overflow or make the owner repeat an answer.
4. Match each answer to the original row ID and offered action, including
   the exact option if several have the same action. Recheck current rows,
   especially for a delayed reply. Clarify only stale or ambiguous choices.
   Treat notes as constraints; if a note contradicts the intended action,
   hold that action. Do not turn a private note into public documentation.

**Example:** "You can keep the beta date for testers only or publish it
everywhere. I recommend testers only while the date is tentative. Should I
record that choice only, or also change the three public pages?" An answer
to the audience question alone does not authorize changing those pages.

Only when using the packaged board, read `references/ledger-triage-board.md`
and follow its complete lifecycle, including validation before edits. A custom
page must preserve the same choices, notes, binding and cleanup protections.
Otherwise collect answers directly. Never require an owner to install a UI
or translate decisions into JSON.

## Applying Collected Decisions

Regardless of the collection surface:

1. Apply only explicit owner choices. Omitted rows remain unchanged.
   In read-only runs propose the delta inline and stop without writing.
2. If any selected item needs re-explanation, explain those first and preserve
   the other collected choices without applying them yet. Keep the submission
   intact. Link follow-ups by subject and scope to the original displayed
   number, short title and ID, never by group position or reply numbering
   alone. Two numbered comments can both clarify one row. Clarify only
   ambiguity, not settled choices. A factual correction alone changes neither
   status nor awareness. Recheck the ledger version and affected rows on resume.
3. Apply simple ledger-only maintenance after any required cheap verification.
4. For implementation or multi-step work, create a temporary execution plan
   before touching project files. Use the board directory if present, or
   a temporary `ledger-triage-*` directory under `<project-root>/.blindspot-tmp/`.
   Neither location is documentation or commit scope.
5. Record the owner choices, actual work, verification, unresolved blockers,
   and cleanup result concisely in `BLINDSPOT_LEDGER.md`.
6. Delete the temporary plan and directory after completion or after recording
   a durable blocker and re-check trigger.

The temporary plan includes selected IDs, owner choices, work buckets, expected
files/areas, ordered steps, stop conditions, verification, intended ledger
result, and cleanup checklist. Ledger-only choices may appear for context but
must not receive fake file-edit tasks.

After applying decisions, include one `mode: ledger-triage` Audit Log entry with the
collection path, submitted, clarification and omitted counts, then count actual
rows changed (including corrections) and status transitions from the diff.
These counts overlap. Include plan lifecycle and cleanup. Preserve local columns,
status labels and wording.
