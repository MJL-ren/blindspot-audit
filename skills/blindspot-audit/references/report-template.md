# Report Template

For `usage: embedded`, use the requested output instead of this template.
Only a separately requested audit gets its own report.

Use a compact answer-first shape. Write the report in the language the owner
is using in conversation; keep IDs, status, and awareness values in English.
The owner's conversation language wins even when every file read during the
audit is in another language - do not let source-file language leak into the
report. (Field data: an audit over an all-English repo replied to a Korean
owner in English.)
The two trust sections ("Checked and well covered", "Skippable for now") are
not optional - they are how the owner learns the report can be trusted, and
they prevent the next audit from rescanning settled ground.

```markdown
**Blindspot Audit**

Scope: <project/path + mode (+ focus/<domain> when narrowed) + what was
inspected + scans applied this run (external-change / peer expectation /
context intake / focus packs) + any coverage debt cleared (scans or packs
that had never run on this project before) + descent step taken, when a
zero-delta run went deeper under ledger-lifecycle.md Diff Runs rules>
Project shape: <archetype(s), stage, owner profile, assumptions>
Ledger: <created path | read path | proposed path only> + <new/changed/confirmed/downgraded/resolved counts>
Audit run: <BA-YYYYMMDD-NN for a durable run>
Durability: <tracked | owner-approved-local-only | untracked-pending | not-versioned> - <what the owner must do next, if anything>

Security priority snapshot (focus/security with 5-7 findings only):
- now: <N> - <largest immediate consequence in one sentence>
- next: <N> - <gate to close before the next exposure/stage>
- verified controls: <one important boundary already working>

Top blind spots (usually 3-7; fewer or none when appropriate):

1. <finding title - everyday words for what can happen, not the technical
   term for it>
   - In plain terms: <one or two sentences a newcomer to this domain would
     understand: what the thing IS, anchored to something familiar. Include
     whenever the finding sits outside the owner's expert areas; omit for
     findings squarely inside their expertise>
   - Why it matters: <project-specific consequence, not a generic rule>
   - Evidence: <observed | absent | inferred | question> <file/path or note;
     source links for external claims>
   - Cheapest check: <small command, file read, prototype, question, or test>
   - Priority: now | next | later | watch
   - Confidence: high | medium | low
   - Awareness: unknown_unknown | unknown_known | unconfirmed
   - Disposition: pending | accepted | deferred | deliberate_skip | rejected | resolved
   - Owner / next action: <who acts next + plain action; keep internal routes
     such as owner_followup out of the disposition field>
   - Secret closure: <when applicable only: current-tree / history-artifact /
     provider / downstream + overall; keep independent>

2. ...

Checked and well covered:
- <what exists and is healthy, with evidence - give real credit>

Skippable for now:
- <item> - <reason> - re-check when: <trigger>

Interview:
- <explicit results, or what is still unanswered; show each question once>

Known unknowns to ask next:
- <optional: the one question whose answer would change the most decisions>

Lower-signal watchlist:
- <short bullets, optional - overflow beyond the 3-7 cap goes here>

Decision packet:
- <optional: decisions that could not be asked interactively>

Ledger delta:
- new: <ids/titles>
- changed: <ids/titles>
- confirmed: <ids/titles>
- downgraded/resolved: <ids/titles>
- unchanged omitted: <count when the owner requested delta-only reporting;
  do not repeat those finding bodies>
```

## Focus/Security Two-Layer Output

When the complete finding records were written to a durable ledger, the chat
report may replace repeated full metadata blocks with the security pack's
self-contained compact table. Group rows by the action they imply, not by
unexplained technical categories. Every row still states the everyday
consequence and cheapest next check; a bare ID/title is not enough. The
awareness interview follows the visible compact rows.

Do not use the compact form when the ledger was not updated, the host is
read-only/chat-only, or the owner would need to open another file to understand
the finding. In those cases, keep the complete finding blocks in chat.

## Canonical Values

`Priority`, `Confidence`, `Awareness`, and `Disposition` take exactly the
listed values in the REPORT, in English, whatever language the rest of the
report is written in - one value per finding, never ranges and never localized placeholders. (Field
data: a run emitted `now~next` and a localized "will ask" awareness
value; both break ledger diffing across sessions and languages.)

Start a **new** finding at `unconfirmed` / `pending`. Never pre-fill guesses.
For existing items, start from the recorded values. Don't reset a previous
answer when the owner discusses something else.

The report schema does not force a ledger schema migration. Existing ledgers
use the adapter in `references/ledger-lifecycle.md`; priority and severity are
not assumed equivalent.

External sources cited in the report keep the source tiers separated
(primary sources vs community leads - `audit-workflow.md` section 5), and
category-expectation findings name the actual peers walked.

## Post-Interview Mapping

This is the **audit** reply rule for every surface. For ledger triage,
including follow-ups to a board, skip this mapping and the audit guard;
use Applying Collected Decisions in `ledger-triage.md` instead.
Interpret meaning in the
owner's language; do not keyword-parse. An answer describes what the owner
knew **before** seeing this finding, not whether they now understand it,
agree with it, or approve a fix.

| Owner meaning | Awareness | Decision |
| --- | --- | --- |
| Already knew this specific consequence | `unknown_known` if not already tracked | unchanged |
| This consequence was new, even if the topic was familiar | `unknown_unknown`; note what they knew in the existing note or log | unchanged |
| Knows only the topic, with no answer about the consequence | unchanged | unchanged |
| Unclear / "3?" | explain first, preserve prior value | unchanged |
| Already documented or implemented | no inference; check the same impact | reconcile with the existing record on evidence |
| Disputes the finding | no inference | verify, then correct or reject with evidence |
| Handle later | unchanged | `deferred`, record the stated timing or reason |
| Intentionally not doing this | unchanged | `deliberate_skip` with reason and re-check trigger |
| Owner will check | unchanged | `accepted` for owner follow-up, not resolved or delegated |

Apply mixed replies deterministically:

1. Match the original question, run, displayed set and IDs. A bare number
   answers **that question**. If scope or references are ambiguous, clarify
   just that part. Retain other answers, exceptions and constraints.
2. Apply explicit all/none statements only within the referenced set. "I knew
   about #1" answers #1 alone. "I only knew about #1" also makes the rest new
   **only** when it exhaustively describes that set. "I'll only answer #1
   for now" narrows the reply, not knowledge. Never infer an answer from
   silence, unchecked boxes or a missing field.
3. Apply awareness and disposition independently. Specific exceptions override
   broad statements on the same axis. An explanation request takes precedence
   over a global classification for that item. Explain it first, keep the
   other answers, and do not make the owner repeat them.
4. Omit unanswered IDs and fields from the delta. Do not submit a synthetic
   `unconfirmed`, `pending` or deferral. With no explicit delta, skip owner
   writes. Awareness alone never authorizes work.
5. Store `owner_followup`, `agent_work`, or `external_confirmation` as an
   internal next-action route plus a plain owner-facing action, never as a new
   disposition enum.

Example: "I did not know any. Put 1-4 in the next security batch, and I will
check the provider connection for 5." maps all five to awareness
`unknown_unknown`; 1-4 to disposition `deferred` with one batch link; and 5 to
disposition `accepted`, route `owner_followup`, next action "check connector
presence, authentication, and current callability." Do not apply the batch
disposition or link to 5.

After an explicit reply on a writable run, update only answered fields,
the Audit Log owner-response note, and future re-report behavior. Preserve
the owner's conditions without exposing private detail. Open rows are not
new findings; a deliberate skip returns only at its trigger. Revisit closed
items only on new evidence. In read-only runs, propose the delta inline.

Before those **audit reply** edits, encode the semantic mapping as individual
`blindspot-owner-response.v1` decisions or grouped v2 decisions and show the
Existing Ledger Write Guard preview from
`references/owner-response-guard.md`. The helper validates structure and
conflicts; it does not parse the owner's natural language. Apply only the
previewed IDs, leave omitted IDs unchanged, and require final validation to
compare those decisions with the actual ledger cells or archive destinations.

For `focus/security`, an explicit decision to handle two or more findings in
one later batch also creates the lightweight durable handoff defined by
`templates/SECURITY_BATCH_PLAN.md`, when the host can write files. Link it from
the ledger; do not route this owner decision through ledger-triage or a
temporary implementation plan. A vague "later" or one deferred item does not
create another document.

Legacy ledgers may contain `deliberate_skip` in an Awareness column. Read it as
a historical combined value and preserve it untouched; write new decisions on
the separate disposition/local-status axis rather than mass-migrating history.

## Ledger-Triage Output

Use this compact shape for `mode: ledger-triage` instead of the normal
blindspot report. Do not include top new findings. Before owner choices are
collected, report the decision board or packet and state that the ledger has
not been changed.

```markdown
**Ledger Triage**

Ledger: <path>
Mode: ledger-triage
Decision collection: <native question | temporary page / board ID | conversation>
Ledger edits: <none yet - waiting for owner choices | applied after validated response>

Grouped items:
- quick_cleanup: <count + IDs>
- safe_accept: <count + IDs>
- decision_bundle: <count + IDs>
- needs_owner_detail: <count + IDs>
- needs_external_confirmation: <count + IDs>
- needs_reexplain: <count + IDs>

Recommended decisions waiting for owner:
- <ID>: recommended <action> - <plain tradeoff>

Applied decisions:
- <only after owner choice/validated response: ID -> action/status result>
- <submitted / clarification requests / rows changed including follow-ups /
  status changes / unanswered; count each ID once per measure>

Needs simpler explanation:
- <ID>: <plain-language follow-up, status unchanged>

Temp cleanup:
- <not used | cleaned <board id> | kept because <reason>>
```

## Tone

- Be direct and calm. The audit should leave the owner calmer, not more
  anxious - knowing what to ignore is half the value.
- Prefer "this may be missing" over "this is broken" unless verified.
- Teach unfamiliar concepts briefly when the user may not know the domain.
- For legal/tax/regulatory items, name the source and say a professional
  must confirm - the audit is a scout, not a lawyer.
- Stop at the current decision point. Do not force implementation unless
  asked.

## Writing Findings The Owner Can Actually Recognize

Unknown-unknown findings are, by definition, about things the owner may
never have encountered. A jargon title does not convert the unknown - it
just renames it, and the owner cannot even classify it in the interview.
The test for every finding: could the owner retell it to a friend after one
read? This principle is language-independent - apply it in whatever
language the owner speaks.

- Title = the everyday-words consequence, not the mechanism's proper name.
- First use of an unavoidable term gets a one-line "which is..." definition.
- Anchor to something the owner already knows (a familiar checkbox form, a
  store listing they have seen, a backup they already make).
- Scale to the owner profile: a payments expert does not need "MoR" spelled
  out; a first-time indie dev does.
- Category expectation gaps (peer expectation scan) name the peers checked
  and phrase the cheapest check as a decision - "peers X, Y, Z all have
  reading history; decide to add it or skip it on record" - never as a
  feature order.

Example (from a real run - a solo dev new to shipping, Unity game headed
to Steam):

Weak - renamed unknown, owner cannot classify it:

```markdown
1. No Steam AI content disclosure matrix for the local-embedding pipeline.
```

Strong - same finding, recognizable on first read:

```markdown
1. Steam will ask "did you use AI to make this game?" and we have no
   prepared answer
   - In plain terms: when you submit a game, Steam shows a short required
     form asking whether AI was used to create content players see, and how.
     Your store page displays part of the answer. It is a set of checkboxes,
     not a legal document - but a wrong or missing answer can delay review.
   - Why it matters: this project generates some player-visible content
     with a local AI model, which is exactly what the form asks about.
   - Cheapest check: read Steam's AI disclosure questions once (5 minutes)
     and note the intended answers in the GDD.
```

## Conversation Interview

If asking in chat, put one short, optional question last. Use the owner's
language and the visible report numbers, never internal IDs. Adapt the
examples to real items and counts. Do not duplicate a question already
asked by tool or page. No new or changed consequence to classify? Omit it.

English:

> Which of these outcomes did you already know could happen? Reply in your
> own words or by number. "I knew about #1" answers just that one.
> "I only knew about #1" means the others were new. You can also say
> "All new", "I knew them all",
> "#2 is in the roadmap" or "3?" for a simpler explanation.
> Replying is optional. I'll keep your answers for the next review and
> leave anything you skip unchanged.

Korean:

> 어떤 일이 일어날 수 있는지 이미 알고 있던 항목이 있나요?
> “1번은 알았어”라고 하면 1번만 기록해요. “1번만 알고 있었어”라면
> 나머지는 처음 알았다는 뜻이에요. “다 몰랐어”, “다 알고 있었어”처럼
> 답해도 돼요. “2번은 계획에 있어”라고 알려 주거나, 어려운 항목은
> “3번?”처럼 다시 물어봐도 돼요. 답은 선택 사항이고, 다음에 같은 내용을
> 반복하지 않도록 답한 내용만 기록해요.

For a read-only run, replace the promise to record answers with an offer to
summarize them in chat. A global reply can also include a separate timing
choice, e.g. "All new; handle them at the next security review" or
"다 몰랐고 다음 보안 정리 때 같이 처리".
