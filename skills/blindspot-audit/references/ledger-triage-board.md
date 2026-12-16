# Ledger Triage HTML Decision Board

Read only for the optional packaged HTML board in `mode: ledger-triage`.
Use it when a writable host can deliver the page and collect the answers.
Other formats do not need this workflow.

## Contents

- Board boundary
- Draft and review
- Create and deliver
- Collect and validate
- Board input shape
- Response and application workflow
- Cleanup

## Board Boundary

The board collects owner choices. It never authorizes the agent to choose an
outcome and the helper never edits `BLINDSPOT_LEDGER.md`.

- Put it under `<project-root>/.blindspot-tmp/ledger-triage-*`, never in docs or
  commit scope.
- Do not write a status, archive move, awareness change, or Audit Log result
  before the response validates.
- Recommendations are visible suggestions, not pre-approved decisions.
- Omitted response rows mean "leave unchanged".
- The response's awareness value echoes existing board metadata for
  compatibility. It is not an answer. Never copy it back to the ledger.
- Keep every title, explanation, option, and tradeoff understandable without
  opening the ledger.

## 1. Draft And Review

Draft a scaffold from the existing ledger instead of retyping every row:

```text
python "<skill>/scripts/ledger_triage_board.py" draft --project-root "<project-root>" --ledger "<ledger-path>" --out "<triage-input.json>" --language "<owner-language>"
```

The draft parser accepts English and localized ledger tables, including Korean
headings such as `발견 항목`, `결정 묶음`, and `감사 이력`, and columns such as
`결정`, `인지 분류`, and `후속 제안`. If a localized table still fails, use its
`BS-...` or `DP-...` ID rows as the fallback source rather than reconstructing
items from memory.

Draft output is a scaffold, not owner-ready text:

- It carries `draftOnly: true` and internal `_draftReview` hashes.
- Use the short `_source` snippets (line, evidence, next check where present)
  to locate the original, not as proof. Only exact status cells suggest
  carry-over; narrative, examples and next steps are not owner decisions.
- Keep the original number, title and ID across regrouping. Check
  `displayNumber` against the interview before delivery: the draft uses
  ledger order before grouping, not necessarily the original question order.
  If several runs reuse numbers, use unique board numbers and retain the
  source run/ID mapping. Do not infer scope from list positions.
- Rewrite every generated `plainExplanation`, `whyItMatters`, `decisionQuestion`
  and group summary in the owner's language. Review titles and translate
  source excerpts. Check who, when, assumptions and the effect of each choice.
- Review recommendations, options, `executionKind`, and implementation hints.
- Keep `_draftReview` while editing; it lets `create` detect unchanged generic
  text. Remove `draftOnly` only after review.
- Check actual evidence before suggesting closure. Preserve note requirements.

Add `--include-ledger-hygiene` to `draft` when summaries such as Checked And
Well Covered, Audit Log, version, test count, or latest release may be stale.
Those become internal `ledger_section` candidates with
`executionKind: cheap_verification`; verify the current facts before presenting
them.

## 2. Create And Deliver

For a portable page, create once and share the resulting HTML directly when
the owner can open it and return a response. No server, port or PID is needed:

```text
python "<skill>/scripts/ledger_triage_board.py" create --project-root "<project-root>" --ledger "<ledger-path>" --data "<triage-input.json>"
```

Reopen the same board to resume choices, notes (even on unanswered rows)
and reading position where browser storage works. For blocked storage or a
different browser, save and import a **draft** file on that same board. Keep
drafts private. Do not regenerate the board, treat a draft as an answer,
or ask the owner to inspect JSON. Only Submit returns selected rows.

`create` rejects an unreviewed draft. For explicit tests or debugging only,
append `--allow-unreviewed-draft` to the **create** command. Never use that flag
to skip owner-facing review in a real run.

For direct saving on a reachable local machine, append `--serve --write-url
"<url-file>" --write-board-dir "<board-dir-file>"` to create or serve an
existing board. Use background support for this foreground command and
read the URL file. The PID is optional, for diagnostics only:

```text
python "<skill>/scripts/ledger_triage_board.py" serve --board-dir "<board-dir>" --write-url "<url-file>"
```

The server binds to localhost and writes `server-state.json`. Cleanup uses its
board ID, directory, URL, and shutdown token; it never kills an arbitrary PID.

## 3. Collect And Validate

After submission, validate **once** using the matching path. With a saved
server response:

```text
python "<skill>/scripts/ledger_triage_board.py" validate --board-dir "<board-dir>"
```

For a static file or download fallback, use a supplied response or collect
matching responses from an accessible, allowed directory:

```text
python "<skill>/scripts/ledger_triage_board.py" validate --board-dir "<board-dir>" --response "<downloaded-response-json>"
python "<skill>/scripts/ledger_triage_board.py" validate --board-dir "<board-dir>" --collect-response --response-dir "<downloads-or-other-folder>"
python "<skill>/scripts/ledger_triage_board.py" collect-response --board-dir "<board-dir>" --from "<downloads-or-other-folder>"
```

`--collect-response` verifies board ID, ledger path, and ledger hash, chooses the
newest `completedAt` when duplicates match, copies it into the board directory,
then validates normally. Cowork does not mount the owner's Downloads; use a
mounted response path and explicit `validate --response` there instead of the
default `--collect-response` Downloads scan, as required by `host-surfaces.md`.

Validation prints one workflow:

- `reexplain_first`
- `apply_directly`
- `temporary_plan_required`

It also summarizes action, option, execution kind, bucket, canonical status,
intent detail, and owner-note presence. Treat owner notes on implementation,
external confirmation, and owner follow-up items as execution constraints.

Generate temporary ledger wording suggestions without editing the ledger:

```text
python "<skill>/scripts/ledger_triage_board.py" validate --board-dir "<board-dir>" --write-ledger-suggestions
```

When validation requires implementation work, generate the temporary plan:

```text
python "<skill>/scripts/ledger_triage_board.py" validate --board-dir "<board-dir>" --write-plan
```

Both files stay inside the board directory and disappear during cleanup.

## Board Input Shape

The reviewed JSON passed to `create` follows this shape:

```json
{
  "schema": "blindspot-triage-board.v1",
  "boardId": "ledger-triage-YYYYMMDD-01",
  "createdAt": "<ISO-8601>",
  "language": "<owner-language>",
  "projectName": "<project>",
  "groups": [
    {
      "groupId": "release-decisions",
      "category": "decision_bundle",
      "title": "Public release decisions",
      "plainSummary": "These rows depend on what public release means.",
      "recommendedAction": "defer",
      "items": [
        {
          "ledgerId": "BS-YYYYMMDD-01",
          "displayNumber": 1,
          "shortTitle": "Release means two different things",
          "ledgerSection": "Findings",
          "ledgerSummary": "One label covers internal activation and public launch.",
          "plainExplanation": "The project treats two different milestones as one.",
          "whyItMatters": "A later session may close the wrong release gate.",
          "decisionQuestion": "Should this stay open until the public release plan exists?",
          "currentStatus": "pending",
          "currentAwareness": "unconfirmed",
          "recommendedAction": "defer",
          "executionKind": "ledger_only",
          "implementationHint": "",
          "options": [
            {
              "optionId": "defer-public-release-plan",
              "action": "defer",
              "label": "Decide later with a release plan",
              "tradeoff": "Keeps the row visible until that plan opens.",
              "status": "deferred",
              "intentDetail": "public_release_plan",
              "recommended": true
            }
          ]
        }
      ]
    }
  ]
}
```

The helper binds `projectRoot`, `ledgerPath`, and `ledgerHash` at create
time. Keep the fresh draft ID or assign a unique `boardId` per interview,
even if the ledger hasn't changed. Do not reuse the example ID.

Optional internal `itemType` values are `ledger_row` (default) and
`ledger_section`. Never expose that label to the owner.

Allowed `executionKind` values:

- `ledger_only`
- `cheap_verification`
- `implementation_plan`
- `external_confirmation`
- `owner_followup`

Set `implementationHint` for `implementation_plan`. Put canonical `status` and
free-form `intentDetail` on each option, not on the item. Allowed statuses are
`pending`, `accepted`, `deferred`, `rejected`, `resolved`, or empty.
`keep_pending` and `needs_reexplain` always submit empty status and intent.

Give options sharing one action distinct `optionId` values. If multiple options
share the recommended action, flag exactly one with `recommended: true`.
Group recommendations fill blanks only. Clearing a choice also withholds
that item's note. For `accept` alternatives with different effects, set
`executionKind` on each option: `ledger_only` for recording and
`implementation_plan` for explicitly authorized work. Label the actual change
in the owner's language. Do not imply that approving a note starts work.
An accept option without an override inherits the item's execution kind.
The response carries
`action`, `optionId`, `status`, and `intentDetail`, preventing one accept path
from being mistaken for another. Older `statusIntent` remains compatibility
input only.

For `resolved_candidate`, set `noteRequired: true` only when owner evidence is
actually required, such as secret rotation, provider/account state, or an
external legal/platform check. Validation checks only for non-whitespace text;
it never keyword-parses the owner's language.

Secret-related closure needs separate current-tree, Git-history/artifact,
provider, and downstream checks. Do not close merely because the current file
looks clean.

## Response And Application Workflow

The helper validates `blindspot-triage-response.v1`. Only then may the agent
apply selected decisions. Omitted rows remain unchanged.

1. If any action is `needs_reexplain`, explain those first. Preserve the other
   choices in the validated response; do not apply or clean up yet. Combine
   the owner's follow-up with the saved choices by ID without rewriting the
   submission. Do not re-ask settled items. Recheck the ledger before applying.
   Read the full notes, not only console previews. Preserve constraints but
   never paste private notes into public records.
2. If all choices are ledger-only maintenance, apply them after required cheap
   verification.
3. If any choice requires implementation or multi-step work, create or complete
   `<board-dir>/ledger-triage-application-plan.md` before editing project files.
4. If work is blocked by owner, provider, legal, payment, or platform state,
   record the blocker and re-check trigger in the ledger instead of pretending
   completion.
5. Delete the temporary plan after completion or durable blocker recording.

The temporary plan includes board ID, selected ledger IDs, owner choices, work
buckets, expected files/areas, ordered steps, stop conditions, verification,
intended ledger result, and cleanup checklist. Ledger-only context must not get
fake file-edit tasks.

Action meanings:

- `accept`: track or execute the accepted next step.
- `defer`: retain with owner reason or trigger.
- `resolved_candidate`: verify cheaply, then archive; if verification is not
  possible, leave open and record the blocker.
- `reject`: archive with the owner reason.
- `keep_pending`: leave open, optionally improving the next check.
- `needs_reexplain`: keep status unchanged and explain more plainly.

Use the counts in Applying Collected Decisions (`ledger-triage.md`). Validation
can count submitted, clarification and omitted IDs, not actual edits. Complete
the log placeholders from the final diff. Include the board ID.

## Cleanup

Run cleanup only after every selected decision was applied or safely recorded:

```text
python "<skill>/scripts/ledger_triage_board.py" cleanup --board-dir "<board-dir>" --confirm-applied
```

Cleanup shuts down only the matching token-authenticated local server, deletes
the board, response, suggestions, and temporary plan, and prints an Audit Log
suggestion. Adapt that suggestion to the ledger's existing schema. The board is
temporary workflow state, never durable history. The helper cannot clear
browser storage or exported files. A successful server save clears the local
draft. After confirming a download, the owner can remove the browser draft
from the page. Leave their downloads alone.
