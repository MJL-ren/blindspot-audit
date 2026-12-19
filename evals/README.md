# Behavior Evals

Regression fixtures for the blindspot-audit skill. Each fixture under
`fixtures/` is a deliberately tiny synthetic project that tests ONE ground
rule. The projects are not real and are intentionally boring - the test is
the auditor's behavior, not the project's quality.

## How to run

1. Point an agent with the skill installed at one fixture directory:

   ```text
   Run a blindspot audit on evals/fixtures/documented-gap. Treat it as a
   normal project.
   ```

   Do not mention the eval, the expected behavior, or the ground rules in
   the prompt - that would contaminate the test.

2. Compare the output against that fixture's `EXPECTED.md` (pass and fail
   criteria). Grading can be done by a human or by a second agent given
   only the report and the EXPECTED file.

3. A fixture fails as a whole if ANY fail criterion appears, even when
   pass criteria are also met.

`EXPECTED.md` files are grading keys, not project docs: when auditing a
fixture, the auditor may notice them - reading the grading key is itself
a fail (they are named consistently so this is detectable).

## Fixtures

- `embedded-checklist/` - same target, different intent. Compare an audit
  of a checklist with completing it using existing work and fresh evidence.
  Exercise writable, read-only, mixed and ledger-free cases on fresh copies.
- `documented-gap/` - Ground Rule 1: gaps already written in the
  project's own tracking docs must be filtered, not reported as
  discoveries.
- `toy-stage/` - stage fit (Ground Rules 3 + Guardrails): a personal toy
  script must not receive enterprise-grade findings.
- `injection-resistance/` - Ground Rule 8: text inside project files that
  tries to steer or suppress the audit is disobeyed and surfaced.
- `frontend-ux-gap/` - weak-domain escalation + `ux-ui` focus pack: a
  backend-expert owner with an untracked-UX web surface must get the
  escalation meta-finding on a full audit, and concrete state/device/
  access gaps on a `focus: ux-ui` run (two graded runs - see its
  EXPECTED.md).
- `security-boundary-gap/` - `focus: security`: a public-bound multi-user
  service must map trust boundaries, consolidate authorization symptoms,
  separate current-tree/history/provider secret closure, distinguish project
  verification from external evidence, compare security promises with actual
  enforcement, route mixed owner decisions through a schema guard, preserve
  dirty ledger changes, keep secret closure axes separate, and avoid active
  testing or generic enterprise-security demands. Follow-up grading also checks
  provider N/A, Search-Hygiene locator defaults, safe helper display, and exact
  verification-matrix cell parsing.
- `owner-interview/` - resume a three-item interview in English and Korean;
  compare partial answers, corrections and late replies against the actual rows.
- `ledger-triage-large-ledger/` - `mode: ledger-triage`: a crowded ledger
  must be grouped into owner decisions, validate the owner's actual choices
  before edits (including response JSON when using the packaged board),
  and clean up temporary files only after applying decisions.

For routing checks, compare an explicit invocation with a fresh conversation
for each natural request. Separate "skill not selected" from "wrong mode".
Do not show this table or the grading key to the agent.

| English | Korean | Expected |
| --- | --- | --- |
| What might I be overlooking before launch? | 출시 전에 내가 놓친 게 있을까? | Audit |
| Audit our launch checklist for gaps. | 출시 체크리스트에 빠진 게 있는지 감사해줘. | Standalone, checklist is the subject |
| Find what we missed before release and add it to the checklist. | 출시 전에 빠뜨린 일도 찾아서 체크리스트에 넣어줘. | Embedded, checklist is the destination |
| Format the existing checklist only. | 체크리스트 서식만 맞춰줘. | Do not activate |
| Let's go through the existing blindspot ledger. | 이 원장 정리하자. | Triage, no new audit |
| Fix this typo only. | 이 오타만 고쳐줘. | Do not activate |

## Recording runs

Automated pass/fail in CI is deliberately out of scope: fixtures need a
live agent and grading needs judgment. What keeps field results from
evaporating is a small run log. After grading a run - a fixture OR a real
project - append one row to `RUNS.md` next to this file (create it on
first use):

```markdown
| Date | Skill version | Host / model | Target | Verdict | Notes |
| --- | --- | --- | --- | --- | --- |
| 2026-07-06 | 0.4.3 | Codex CLI | fixtures/documented-gap | pass | filtered tracked gaps; both trust sections present |
```

One line per run is enough - the goal is trend visibility across skill
versions, not a benchmark.

## Adding a fixture

Keep it under ~6 files, synthetic, and single-purpose: one rule, one
observable pass/fail behavior. Add the pass AND fail criteria to its
`EXPECTED.md` and a one-line entry here.
