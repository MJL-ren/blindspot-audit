# Host Surface Adapters

Use this reference when the same blindspot audit should run across AI coding
hosts, desktop apps, CLI tools, API-backed agents, or plain chat.

## Progressive Loading

When the host can read selected sections, load only:

1. Shared Core and Capability Detection. Reuse the run's context on a reply.
2. Only the selected format, the current host's adapter if present, and
   relevant OS notes. Read the Decision Packet only when needed.

Do not apply Cowork's sandbox workarounds to an ordinary local CLI.
For `usage: embedded`, respect the parent task's output and permissions on
every host. Use only relevant environment notes or a necessary task question.
Skip the awareness interview, Decision Packet and board even if available.

## Shared Core

The audit decides **what to ask**. The host changes only **how to ask**.
Before asking, show what could happen, the evidence and its limits, and the
smallest useful check. Give each item a stable display number tied to its ID
and original run, not its current position in a file. A file link alone is
not a presentation.

- Ask about the specific consequence in the owner's language.
  Never recommend an awareness answer.
  For action choices, explain the recommendation, alternatives, cost and
  what stays unchanged. Allow corrections, partial answers and notes.
- Sending a question, dismissal, unchecked boxes and untouched defaults
  are not answers, even on submission. If the first option is preselected,
  make it a neutral "Leave unanswered" in the owner's language, not a
  recommendation, deferral or claim of prior knowledge. If the interface
  cannot distinguish intent, choose another format.
- On every surface use Post-Interview Mapping in `report-template.md` for
  audit replies and Applying Collected Decisions in `ledger-triage.md` for
  maintenance. Do not collect an awareness survey during triage. Preserve
  individual exceptions and notes. Never ask twice just to change formats.

## Capability Detection

Only use a tool if it is `callable-now` in this turn and mode.
`advertised` (listed only), `mode-gated` and `unavailable` do not qualify.
Do not make a speculative tool call to test availability. Record a relevant
limitation precisely, not as a permanent claim about the host.

Respect the owner's preferred format and file restrictions first. Choose
the simplest usable format below. No host name implies a particular UI and
no separate plug-in is needed. Keep independent work moving while a reply
is pending; never proceed on an assumed answer. For short decisions, use
chat or a callable question. For reflection, individual notes or a likely
break between turns, prefer a resumable page if it can be delivered and
returned privately. Do not make the owner try a questionnaire first.

### Conversation

Use a short question for one decision, or a numbered set for several.
For audits, finish the report with the optional question in the owner's
language from `report-template.md` (Conversation Interview). For triage,
group by consequence and give a concrete reply example. Put decisions
that cannot be made now in a Decision Packet when useful.

### Native Questions

Use available tools such as `AskUserQuestion`, `question` or
`request_user_input_async` when they help. Use the current schema, not
another host's limits. A multi-select can collect positive answers to one
question. If it cannot represent exceptions, notes or partial replies,
split the group or accept free text. Do not force a second questionnaire.
Labels must stand alone even if descriptions are collapsed.

For asynchronous questions, an immediate tool return is not an answer.
Do not sleep, poll or repeat the report to fill the wait. Finish independent
work and leave unanswered items open. A tool's mode or question limit does
not carry over to a different tool, even on the same host.
Map each later message to the original run and displayed IDs. Re-read the
affected rows before writing. If the list, decision or evidence changed,
retain unrelated answers and clarify only conflicts. Do not map by the
latest report's order or overwrite newer choices.

### Temporary Page

For many independent choices or helpful side-by-side explanations, the
agent may present a temporary page when file writes are permitted and the
owner can actually open it. Respect no-temp requests. Never require a local
server, download, or installed skill to answer. In read-only or chat-only
runs, use in-conversation questions only.

- For triage, reuse the packaged resumable HTML when suitable. A static
  file needs no server if the owner can open it and return the response.
  A saved draft (including notes on unanswered items) is **not** a submission.
  Use only the minimum necessary
  content, local assets and loopback-only serving if needed. Render project
  and owner text as data, not executable markup. Keep temporary files out of
  docs and commit scope. Never expose a remote sandbox port to make it work.
- When collecting answers on a page, bind the submission to this run, the
  relevant ledger version, displayed IDs and offered options. Validate the
  binding, reject duplicate or unknown choices, and preserve notes and
  omissions. A submit message alone is not an answer. Use the packaged
  board's own validation and cleanup if selected for triage.
- If reliable collection or cleanup isn't available, use conversation or
  a native question instead. A display-only page can accompany a chat
  reply. Retain pending replies through clarification, then stop only the
  server you started and remove only this run's disposable files.

### Claude Question Limits

In the tested Claude adapter, `AskUserQuestion` allows
at most 4 questions per call and 4 options per question plus Other.
Follow the actual limits if different.
Keep self-contained labels, split overflow without dropping IDs, and follow
the same-turn sequencing below when using that tool.

## Claude Code CLI Adapter

Claude Code normally has direct filesystem access to personal, project, and
plugin skills. Follow the shared format guidance, with these path and
execution rules:

- Bind `<skill>` to the active entrypoint's resolved `${CLAUDE_SKILL_DIR}`.
  Execute helpers directly from that folder and verify the requested script and
  `safe_output.py` exist beside each other. Never choose among source, plugin,
  or installed copies by grepping for a helper filename.
- Do not apply the Cowork copy/mirror workaround in a normal local CLI session.
  If the current Claude Code environment actually exposes a synchronized or
  remote mirror, classify that observed capability and use the matching
  sandbox rules instead of assuming local access.
- An invocation with no mode arguments uses `normal`. A named path narrows the
  scope; it does not silently change the depth.
- When using `AskUserQuestion`, present the relevant context in normal
  assistant prose and invoke it immediately afterward in the same turn.
  For triage use the grouping rules in `ledger-triage.md`.
- Shell permission prompts do not authorize combining or skipping lifecycle
  phases. Run each documented snapshot, validation, and cleanup phase with its
  matching flag. Do not add broad permission bypasses merely to reduce prompts.
- If serving the packaged board, use the host's background-process support
  and the helper's `--write-url`/`--write-board-dir` outputs rather than
  blocking on a foreground server.

## Cowork (Claude Desktop App) Adapter

Prefer `AskUserQuestion` when callable and suitable. Cowork's shell sandbox
cannot normally serve a localhost the owner's browser can reach. Prefer
conversation over a broken page. If using the packaged static board, present
it through an exposed file view and collect the response in a mounted path:
`validate --board-dir "<board-dir>" --response "<mounted-response-json>"`.
Do not depend on unmounted Downloads.

Narration between calls may be summarized. Before a question, use a verbatim
owner-message tool such as `send_user_message` if exposed, otherwise normal
owner-visible assistant prose. When using `AskUserQuestion`, invoke it
immediately after the summary in the **same turn**. Do not end the turn
with a promise to ask later. Use only a message tool actually exposed in
this session; do not search for or invent one.

Two environment quirks change HOW to gather evidence:

- The installed plugin folder is usually NOT reachable from the shell sandbox.
  First check whether the active helper path itself is shell-readable. A
  project-level skill installation inside the attached workspace may also be
  considered at a host-recognized path such as
  `<workspace>/.claude/skills/<skill-name>/scripts/`. An arbitrary scratch or
  temporary copy is not a project-level mirror and cannot use this exception.
  Execute a recognized mirror directly only when file-tool and shell views
  match the active helper **and `safe_output.py`** by hash or byte-for-byte
  comparison; matching size alone is not enough. Do not select a same-named
  project copy by filename search or trust it without that comparison. When no
  exact readable copy is verified, copy the requested
  helper and `safe_output.py` together into the same session-workspace
  directory with file tools, then run the copies. This applies to
  `project_inventory.py`, `audit_followup_guard.py`,
  `ledger_triage_board.py`, and `secret_presence_scan.py`. For a byte-stable
  shell handoff, write both through Cowork's mounted outputs/session-files area.
  Any mismatch, including a same-sized copy with different content, forbids
  direct execution and requires this copy-both path. Never reconstruct a helper
  by pasting text.
- The shell sandbox works on a synced mirror of the user's folders, while
  the file tools read the real files. On a folder attached mid-session the
  mirror can lag or even truncate file contents. If shell output (`wc`,
  `diff`, `git status`) disagrees with a file-tool read, trust the file
  tools, re-verify, and say which view each claim came from. Never run
  destructive git commands (restore/checkout/clean) from the shell against
  a folder whose mirror freshness has not been verified.
- A mirrored file can end mid-sentence or produce false syntax/test failures.
  Before promoting any shell-observed absence, truncation, corruption, parse
  error, or test failure to a project finding, re-read the exact source with a
  file tool. If the file-tool copy is intact, record a Cowork mirror limitation,
  exclude the shell result from project evidence, and do not report a project
  defect from it.
- Prefer file tools for all writes (ledger, routing edits). Treat the
  mirror's `.git` as read-only and untrusted: `git log/status/diff` are fine
  for evidence (cross-check surprises against file tools), but do not run
  `git add/commit/restore` from the sandbox - a stale mirror can present a
  corrupt index (observed in the field: "bad signature 0x00000000"). Hand
  the user a copy-paste command block to commit on their machine instead -
  or, if a real-machine executor MCP (e.g. Desktop Commander) is connected,
  run the git commands through it: it uses the user's real files and git
  identity. Note that a failed sandbox git write can leave a stale
  `index.lock` that syncs to the user's real repo and blocks their git;
  if that happens, verify no live git process exists, then remove the
  0-byte lock file.
- Sync lag corrupts commits QUIETLY, in both directions (observed in the
  field, twice in one day). Mirror-side: after file-tool edits, the
  sandbox's `git status`/`git diff HEAD` can claim modified files are
  clean while their contents clearly differ from HEAD - never conclude
  "no changes" from mirror git alone; compare actual contents. Owner-side:
  a file just written in the session (especially a rebuilt binary
  artifact, e.g. a packaged `.skill`) may reach the owner's disk late, so
  their `git add -A` commits new sources with a stale artifact - CI caught
  exactly this mismatch once. Therefore owner-facing commit blocks must
  list the EXACT expected files and require `git status --short` to match
  that list before committing; a missing file means stale index or
  unfinished sync - wait a moment, run `git update-index --really-refresh`,
  and re-check rather than committing blind. For DERIVED artifacts
  (packaged skills, synced copies, built bundles) the only reliable cure
  is not to build them in the session at all: a build can snapshot a
  truncated mirror file, and an in-session verify then blesses the
  corrupted artifact by comparing it against the same corrupted view
  (observed: a packaged file cut off mid-word passed in-session
  verification and failed only in CI). Have the owner regenerate derived
  artifacts on their machine with the project's own build scripts and run
  the verify scripts there, immediately before committing.

## Chat-Only Or Read-Only Adapter

For embedded checks return ready-to-use content inline. Otherwise return
a self-contained report or proposed ledger delta inline. Never write
files, create a server or claim changes were applied. If context would
materially change the result, ask one optional question with the current
assumption before the interview, not a full intake form. Without web access
state the limit and leave time-sensitive claims unverified.

## OS And Shell Notes

- Prefer the host's native file tools (Glob/Grep/Read or equivalents) over
  shell commands for discovery: they work identically across OSes and avoid
  quoting pitfalls. Shell commands like `rg` are the fallback, not the
  default.
- Resolve a required host runtime **before** any example command. For example,
  where Codex requires `load_workspace_dependencies`, use the returned absolute
  interpreter path, never a bare launcher as fallback. Where unrestricted, use
  the available Python 3 launcher. Quote paths with spaces.
- Do not assume `bash` fences imply a POSIX shell; the same command may run
  under PowerShell. Keep commands single-line and quote-safe where possible.

## Decision Packet Template

Use this when the host cannot ask interactive choices or when the user
asked for a non-blocking audit.

```markdown
Decision packet:

1. <decision title>
   Recommended: <option>
   Options:
   - <option A>: <tradeoff>
   - <option B>: <tradeoff>
   - <option C>: <tradeoff>
   Why it matters: <what changes if chosen>
```
