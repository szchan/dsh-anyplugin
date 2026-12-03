# AUDIT.md — auditing the agent process, not just the product

`npm run verify` answers "is the code what it claims?". This file answers a
different question: **is the process that produces the code learning from its
own mistakes?**

The repository is built by agents. Agents repeat mistakes unless the
environment makes the mistake hard: a hook that refuses the command, a gate
that fails the PR, a skill line that names the trap, or a reviewer who asks for
the missing evidence. An error that is only discussed is an error that returns.

This audit exists because that loop had no owner. It is deliberately small: one
daily pass over evidence, one ledger, independent reviewers, and a gate so the
audit itself cannot rot. It does not replace review; it looks for the *pattern*
behind review comments.

## 1. What is audited

Five surfaces, in this order of value:

1. **Prevention mechanisms** — hooks, lint, CI gates, skills, reviewer briefs.
   Does each one exist, fire, and teach? Is it installed on this machine?
2. **Roles** — is any role too broad or over-permissioned? The master plans,
   integrates, reviews and merges; a worker owns one ticket; a reviewer is
   read-only. The audit asks whether a session exceeds its role, not whether
   the role sounds reasonable.
3. **Commands** — what agents actually type. Repeated commands are either
   missing tooling (turn them into a script), missing skill lines (turn them
   into instructions), or waste (`cd <dir> &&` prefixed to 86 % of bash calls
   in the 2026-11-22 baseline: the harness already has `workdir`).
4. **Work quality** — claims stronger than their proof, docs promising more
   than the code does, silently dropped inputs. These are the errors review
   finds one PR at a time; the audit looks for the recurring shape.
5. **The audit itself** — if a finding's mechanism never fires, or the audit
   only produces prose, it is a finding too. §9 is the gate; §10 is the limit.

## 2. Cadence

| When | What | Where |
| --- | --- | --- |
| daily, 09:00 America/Los_Angeles | the full pass in §4, one report and its PR | `docs/audits/YYYY-MM-DD.md` |
| weekly (the Monday pass) | mechanism effectiveness: mutate one enforced rule and confirm the gate fails | same report, `## Actions` |
| on demand | after an incident (a bad merge, a regression, a review that found a pattern), or when a human asks | same |
| monthly | retire/refresh ledger entries; split the schedule if §8 says so | `docs/AUDIT.md` |

A missed day is not backfilled with a fabricated report. The next pass uses the
window since the last report and says so in `## Evidence` (the digest prints
the window; the auditor passes `--days N` and records `N`). The schedule lives
outside the repository (`~/.dsh/storages/schedule.json`); the digest prints its
rrule, target and last delivery. A fresh checkout recreates it with
`schedule_create` (daily 09:00 `America/Los_Angeles`, `new_once`, main
checkout; the prompt carries the full step list from the audit skill §2,
including "always write the report and open a PR" and the Monday mutation
check), then confirms the task appears in the next digest.

Every pass publishes its report as a pull request. There is no side branch or
comment-only channel for a daily report: the PR is what the review and merge
process sees, and a finding that is not in that PR did not enter the process.
The report-only PR goes through the same review and merge path as any other
change; "report-only" changes what the PR contains, not whether it is reviewed.

## 3. Evidence

```bash
npm run audit:evidence -- --days 1 --github
```

`scripts/audit-evidence.mjs` is deterministic and read-only. It writes
`.audit/evidence-<date>.json` (gitignored) and prints a digest. It reads:

- git: branch, head, recent commits, worktrees;
- decisions, feature rows, TODO open items, gates and test entry points;
- session transcripts under `~/.dsh/sessions/--<repo>--/`, streamed (never
  buffered: one session can exceed 1 MB);
- guard status (`scripts/guard-status.mjs`), schedules, and — with `--github` —
  the PR/issue queue through `scripts/gh-bot.mjs`.

The JSON is the record; the report quotes it. A claim in the report must be
traceable to a field or a transcript sample. "Felt slow" is not evidence.

Transcripts are local machine state. They are never committed. A report may
quote a command, a rule name, or a count; it may not paste a transcript line
that contains a token, an email, or a customer path.

## 4. The daily pass

1. **Read the previous report's `## Open`** and the ledger's `open`, `dormant`
   and `accepted` entries. The first job of a pass is to check whether last
   pass's actions happened. An `accepted` risk whose `reviewBy` date has arrived
   is re-decided in this pass (renew the date, retire it, or move it to a lever);
   the rest are checked for the date, not re-argued.
2. Run the evidence script for the window since the previous report.
3. Check the three recurring shapes against the window:
   - **claim > proof** — a PR body or comment asserting behavior its test does
     not observe;
   - **doc > code** — a doc saying "refuses", "never", "zero-write" where the
     code falls through;
   - **silent drop** — a field, matcher, result, or error that is accepted and
     not forwarded.
4. Check mechanisms: did any gate fail? Did a hook fire? Is the guard still
   installed? Is the schedule still running? A mechanism that is installed but
   never fires is either unnecessary or broken; say which.
5. Check roles: the eight largest sessions ordered by independent **window**
   work (the role-cap unit, D73), their `cwd`, the root/child ratio, and whether
   a session wrote outside its role. Each row prints `window`, `lifetime` and
   `inherited`: a seeded fork's inherited prefix is another session's work and
   is excluded, and a seeded session whose cut cannot be read is named rather
   than counted as independent (F21). Flag every root session above the ~1,500
   window cap and name the split (a scheduled audit, an integrator, a narrower
   ticket). F18 is the recorded miss.
6. Write the report (§5), add or update ledger entries, run `npm run
   check:audit`, and open the PR in the same pass. A report-only PR is docs; a
   PR that changes a mechanism also carries the code and its test. Every
   finding gets an action in this pass: the fix in the PR, a tracking issue, or
   an accepted risk — status `accepted`, with an `owner` and a `reviewBy` date.
   A finding with no action is a plan, not a finding; it does not become next
   pass's backlog.
7. Open the PR and hand it to the master. The review path in §6 belongs to the
   master; the auditor's part ends at the PR.

The daily pass may write `docs/AUDIT.md`, `docs/audits/`, the audit skill,
audit tooling (`scripts/audit-*`, `scripts/check-audit*`), and a gate or test
that is the finding's fix. It does not push to a ticket branch, does not
approve or merge its own PR, and does not edit a feature file. A finding that
needs product code gets an issue or a separate worker.

## 5. The report

`docs/audits/YYYY-MM-DD.md`, with exactly these headings (the gate checks them):

```markdown
# Audit YYYY-MM-DD

## Evidence
window, commands run, what was read; numbers from the evidence JSON.

## Findings
F<n> — one line, then what was observed, with a path or a count.

## Actions
what changed in this pass, with the finding id. An issue or PR opened in the
same pass is an action; "investigate later" is not.

## Open
only findings that are genuinely blocked or deferred — `open`, `dormant` or
`accepted` in the ledger — each with its status, an owner, and the condition
that reopens it. An `open` finding names its tracking issue; an `accepted` one
names its `reviewBy` date. Every `open`, `dormant` and `accepted` entry in the
ledger appears here: this section is the next pass's checklist, and `Open` is
not a backlog.
```

A report is not a diary. If nothing new was found, the report says which
mechanisms were re-checked and which numbers moved; "no findings" is only
credible with evidence.

## 6. Independent reviewers

The audit author is also an agent, and an agent reviewing its own mechanism is
the failure mode this repository already knows (`docs/WORKFLOW.md`: the master
may not review its own feature code). For any change to a **mechanism** — a
hook, a gate, a skill that changes behavior, this file's ledger schema — run two
reviewers before the PR:

```text
subagent { agent_preset: "readonly", description: "review audit mechanism", prompt: <brief> }
```

If the tool instance rejects `agent_preset` ("selection is disabled for this
tool instance"), run two plain subagents whose brief says **read-only**: do not
edit, do not push, do not install. Record in the report which form was used; a
reviewer that *could* write is a weaker independence claim, not the same one.

The brief is the same for both, and it is adversarial:

- Give the diff and the repository rules (`AGENTS.md` §3, `docs/WORKFLOW.md`
  review rubric), **not** the author's conclusion.
- Ask for a table: `Claim | Proof | Verdict` where `Verdict` is `proven`,
  `weaker`, or `not proven`.
- Ask specifically: where does this mechanism fail open? What does it claim to
  prevent that it cannot see? Which test would still pass if the behavior were
  removed?
- Require `file:line` citations. A reviewer that returns "looks good" has not
  reviewed.

At least one reviewer must not have worked on the change. The reviewers are
read-only; their output is a comment on the PR, not an edit. The author
addresses each `weaker`/`not proven` verdict in the PR body: either the proof
improves or the claim shrinks.

### Reviewer brief: claims (`#reviewer-brief-claims`)

Use this for a normal PR, not only a mechanism change. Paste it into the
reviewer's prompt with the diff:

```text
You are reviewing a PR in dsh-anyplugin. Do not edit files.
Read AGENTS.md §3 (non-negotiables) and docs/WORKFLOW.md (review rubric).
For each behavioral claim in the PR body, commit messages, and changed docs:
1. Find the assertion that would fail if the claim were false.
2. If there is none, verdict "not proven"; if the assertion tests a weaker
   property than the claim, verdict "weaker".
3. Check whether a doc now promises more than the code does ("refuses",
   "never", "always", "zero-write", "atomic").
4. Check for silently dropped inputs: an accepted field, matcher, result, or
   error that is not forwarded.
Return a table Claim | Proof file:line | Verdict | Why, then a short list of
the highest-risk gaps. Cite file:line for every row.
```

### Reviewer independence (`#independent-reviewers`)

- Two reviewers for a mechanism change, one for a normal PR.
- Neither reviewer is the author. At least one has not touched the change.
- The reviewers get the same brief; disagreement is signal, not noise.
- A reviewer verdict is a PR comment from the bot account, with the
  `<!-- dsh-anyplugin-agent -->` marker; it is not a GitHub review. F12's
  guard rule requires `--match-head-commit <40-hex>` on every modelled merge
  (`--help` and `--disable-auto` perform none); that is omission prevention, not review verification; the rule is
  enforced on the modelled merge paths since the guard install on 2026-11-23
  (#221, F12).

## 7. Roles, and what "too broad" means

`docs/WORKFLOW.md` already says the master may not write feature code. The audit
adds measurable caps:

| Role | May write | May not | Alarm |
| --- | --- | --- | --- |
| master | docs, integration fixes, `docs/DECISIONS.md`, merges after the §6 verdicts with a pinned head (guard-enforced since the 2026-11-23 install, F12) | feature code; merging with unresolved `weaker`/`not proven` verdicts | a root session over ~1,500 window tool calls, or one that both authors and approves the same change |
| integration runner | one dispatched PR, as written in `docs/WORKFLOW.md` §The integration runner: merging `origin/main` into a ticket branch, pushing that branch, polling CI by sha, assembling the PR body, cleaning worktrees | merge, approve, push `main`, author feature code, edit another ticket | a runner that merges or approves, touches `main`, or grows into a second master session (it exists to keep the root's window small, D73) |
| worker | one ticket's `Touches`, its worktree | merge, push `main`, edit another ticket | a worker touching files outside `Touches`, or two tickets in one session |
| reviewer | nothing (read-only) | edit, merge, approve its own work | a reviewer that returns no `file:line` |
| architecture reviewer | one daily pass reading the design against the tree; finding issues and docs-only PRs | merge, approve or close its own issue/PR, push `main`, feature code, ticket branches, `docs/DECISIONS.md`, `docs/FEATURES.md` coverage rows or totals, a contract change in `docs/ARCHITECTURE.md` §0/§2/§7 without a decision | an issue without file:line at a commit; a run that edits code, merges, or moves coverage/contract |
| auditor | audit tooling, process docs, the audit skill, and a gate/test that is the finding's fix; issues and PRs | feature code, ticket branches, `docs/DECISIONS.md`, approve, merge, close an issue or PR; it proposes a decision and the master writes it | an audit PR the auditor approved, merged, or closed itself |

The auditor's "no approve, no merge, no close" rule is a convention first: the
auditor opens the issue or PR, comments with evidence, and hands it to the
master's review and merge path. It does not close the issue it filed, approve
its own PR, or merge the PR it authored, even after the fix lands.
Permission-layer enforcement (branch protection, the `gh-bot` allowlist, and a
separate merger identity) is deliberately deferred; until it lands this is
conventional behavior, not a guard check, and a report must say so if it relied
on the convention.

The caps are heuristics, not gates. The evidence script reports the eight
largest sessions with their `cwd`, ordered by independent **window** work; a
seeded fork's inherited prefix is excluded from the per-session counts and
counted separately in the digest, because a copied prefix was never work that
session did (F21). A pass that sees a root session above the cap says so in
`## Findings` and proposes a split (a scheduled audit session, a narrower
ticket, or an integration runner that polls CI and updates branches — never a
session that merges; merge authority with the pinned head stays in the master,
D73; the written role is `docs/WORKFLOW.md` §The integration runner).
The master alarm is evaluated on the independent window work the pass reports
(one day for the daily pass); the `lifetime` count stays printed but is context,
not the verdict: a lead that runs for a month always exceeds a lifetime cap, and
a seeded session whose cut cannot be read is excluded and named, never counted.

## 8. Splitting the audit

One daily pass is enough while a report fits in ~10 findings and the evidence
script runs in under a minute. Split when one of these is true:

- the pass cannot finish reading the previous `## Open` plus the new window;
- two consecutive reports have findings in disjoint areas (e.g. rig vs.
  process) and each needs a different evidence source;
- the audit starts editing code to make its own findings true.

A split is a new scheduled task with a narrow brief and its own report prefix
(`docs/audits/rig-YYYY-MM-DD.md`); the ledger stays single so a finding cannot
hide in a second schedule. This is a decision to record in `docs/DECISIONS.md`
if it changes who may merge.

## 9. The audit's own gate

`npm run check:audit` (wired into `verify`) checks:

- the ledger block parses, has version 1, and every entry has the required
  fields and a known mechanism/status;
- every `artifact`/`proof` path is a **file** (an anchored path checks the
  file, not the anchor), `proof` is not the artifact itself, and a
  `enforced`/`dormant` proof is a `.test.mjs` file;
- `enforced` has a machine mechanism (hook/ci/lint); `dormant` has the same
  proof but says it is not installed; `open` has a tracking issue; `accepted`
  has an `owner` and a `reviewBy` ISO date; ids are unique and `F<number>`;
  docs cannot be `enforced`; `documented` is refused with the §11 reason — it is
  not a status, so prose alone is `open` with a tracking issue or `accepted`
  with an owner and a date;
- the identity fields (`id`, `title`, `mechanism`, `artifact`) are pinned in
  `docs/audit.lock.json`: a new finding needs `--update`, and a locked finding
  cannot be deleted or renamed in place (retire it and add a new one);
- at least one report exists (`YYYY-MM-DD.md` or `rig-YYYY-MM-DD.md`), each
  required heading is a real heading with a body (not inside a fence), every
  finding id in a report is in the ledger, no report is dated in the future, and
  the ledger's `updated` date is not older than the latest report;
- a report's `## Open` lists every `open`, `dormant` and `accepted` entry and
  nothing else, so a deferred finding cannot fall out of the next pass's
  checklist and a closed one cannot linger in it.

It does **not** check that the mechanism works. That is the reviewer's job and
the weekly mutation check. A green `check:audit` means the ledger is honest
about its own shape, not that the process is fixed.

## 10. Limits

- Transcripts are this machine's. A CI-only agent cannot reproduce them.
- GitHub evidence needs the bot token; without it the pass uses git only and
  says so.
- The audit cannot see a human's intent. A finding that depends on one is
  `open` with a `maintainer-question` issue, not a silent assumption.
- The audit does not enforce itself: the daily schedule is a task, not a hook.
  If it stops, the ledger's `open` entries are what a human reads first.
- A mechanism can be green and useless. The weekly mutation check is the only
  defense; a pass that skips it says so.

## 11. Ledger

Append-only history: an entry is never deleted. A mechanism that is replaced
gets `status: "retired"` and a new entry; a finding that is no longer true is
retired with the reason in `rationale`, not removed. A finding is exactly one
of `enforced`, `reviewed`, `dormant`, `open`, `retired` or `accepted`.
`reviewed` means a recorded check exists; a mechanism change needs two
independent verdicts, while a schedule that only reports status is reviewed by
the daily pass. `accepted` means the pass decided not to act on a finding that
is still true: the entry carries `owner` (who owns the risk) and `reviewBy`
(the ISO date on which the next pass re-decides it), both required by the gate,
and the finding appears in the report's `## Open` so the checklist and the
ledger agree. `dormant` means the mechanism is implemented and tested but not
active on this machine; F1 was the last entry to hold it, until the guard
install on 2026-11-23. It is not a synonym for `enforced`. `documented`
is retired (D88): prose is not an action, so a finding whose only mechanism is
documentation is `open` with a tracking issue until a lever exists, or
`accepted` with an owner and a review date. The `updated` date moves on every
edit.

<!-- audit-ledger:start -->
```json
{
  "version": 1,
  "updated": "2026-12-02",
  "entries": [
    {
      "id": "F1",
      "title": "A push to main is refused by the guard's push whitelist",
      "mechanism": "hook",
      "status": "enforced",
      "artifact": "packages/dsh-anyplugin-guard/src/policy.ts",
      "rationale": "The most expensive single mistake is a direct push to main. The rule is tested against nine push shapes, including force and multi-refspec, and applies to root and worker sessions. Installed on 2026-11-23 (#221): the installed worktrees are `/tmp/anyplugin-wt/ticket-*` and `.git/hooks/pre-push` is current, so the whitelist runs on every push from this checkout; `npm run guard:status` reported `status current` at install, and the 2026-11-23 probe reports `stale` on a folded YAML scalar (a false stale, F20); the checkout's `.audit/guard-denials.jsonl` records live refusals under rule `git-push-shape`. Territory is D80's: this checkout and its ticket worktrees only.",
      "evidence": [
        "D47 authority table",
        "guard.test.mjs push matrix",
        "2026-11-23 install evidence (#221): guard:status `status current`, installed worktrees /tmp/anyplugin-wt/ticket-*, hook current",
        "2026-11-23 live evidence: .audit/guard-denials.jsonl records push-shape refusals from the installed hook"
      ],
      "proof": "packages/dsh-anyplugin-guard/test/guard.test.mjs"
    },
    {
      "id": "F2",
      "title": "The guard can be dormant without anyone noticing",
      "mechanism": "schedule",
      "status": "reviewed",
      "artifact": "scripts/audit-evidence.mjs",
      "rationale": "On 2026-11-22 the guard reported not-installed, its pre-push hook was missing, and 23 worktrees were stale. The daily digest reports the guard's install state as one line that distinguishes the six states current, not-installed, installed-with-stale-paths, stale, refused and unavailable, and derives duplicate when a second guard id sits outside the managed block (a probe that cannot report says why, and never fails the digest); installing it remains an operator action, so this is reviewed, not enforced.",
      "evidence": [
        "2026-11-22 evidence: guard not-installed, pre-push missing, 23 worktrees",
        "docs/audits/2026-11-22.md",
        "2026-11-23 digest line: `- guard: **stale**; source present; worktree entries 1 desired / 1 installed; the installed block differs from the tree at line 4; hooks pre-push current`",
        "2026-11-23: the stale line is the status tool's false stale (F20); the hook is current and `.audit/guard-denials.jsonl` holds live rows in the last day (its aggregation is covered by `scripts/audit-evidence.test.mjs`)",
        "scripts/audit-evidence.test.mjs: current, not-installed on exit 1, installed-with-stale-paths, stale+difference line, duplicate, refused with its reason, unavailable on spawn failure, unavailable on timeout, unavailable on unparsable output"
      ],
      "proof": ".dsh/skills/dsh-anyplugin-audit/SKILL.md"
    },
    {
      "id": "F3",
      "title": "A ratified decision is edited in place",
      "mechanism": "ci",
      "status": "enforced",
      "artifact": "scripts/check-decisions.mjs",
      "rationale": "Each entry is hashed into docs/decisions.lock.json; a changed hash fails verify and the only accepted move is a new superseding entry.",
      "evidence": [
        "docs/decisions.lock.json",
        "WORKFLOW review rubric: decisions are append-only",
        "check-decisions.test.mjs edited/duplicate/new cases"
      ],
      "proof": "scripts/check-decisions.test.mjs"
    },
    {
      "id": "F4",
      "title": "Two decisions share an id",
      "mechanism": "ci",
      "status": "enforced",
      "artifact": "scripts/check-decisions.mjs",
      "rationale": "Parallel workers picked the same next number for D51/D52/D53 and again for D59/D60. The append-only hash does not catch an id collision, so the gate now rejects duplicate ids before the report is written.",
      "evidence": [
        "2026-11-22 baseline: 62 ids, 0 duplicates",
        "PR #89/#120 decision renumbering comments",
        "check-decisions.test.mjs duplicate case"
      ],
      "proof": "scripts/check-decisions.test.mjs"
    },
    {
      "id": "F5",
      "title": "A claim is stronger than the test that proves it",
      "mechanism": "reviewer",
      "status": "reviewed",
      "artifact": "docs/AUDIT.md#reviewer-brief-claims",
      "rationale": "A test can execute the happy path while the PR promises a contract (accepted callable, refused before apply, atomic). The reviewer brief asks for the assertion that would fail if the claim were false, and for the claim to shrink when the proof is weaker.",
      "evidence": [
        "PR #89 review: callable accepted but promise not tested",
        "S19 verdict 'too strong'",
        "2026-11-22 PR comment scan"
      ]
    },
    {
      "id": "F6",
      "title": "A doc promises behavior the code does not have, or an input is silently dropped",
      "mechanism": "reviewer",
      "status": "reviewed",
      "artifact": "docs/AUDIT.md#reviewer-brief-claims",
      "rationale": "The recurring shapes are 'refuses before apply' where the code falls through, and accepted fields (updatedInput, toolResults, matcher, next(e)) that are not forwarded. Both are cheap to see in review and expensive to find in production, so the brief names them explicitly.",
      "evidence": [
        "2026-11-22 evidence: 36 tool errors across 121 sessions",
        "PR #120 mods install",
        "2026-11-22 evidence: 33 tool errors across 118 sessions"
      ]
    },
    {
      "id": "F7",
      "title": "A count claim is bound to an owner that does not own it",
      "mechanism": "ci",
      "status": "enforced",
      "artifact": "scripts/check-features.mjs",
      "rationale": "A coverage row can name the right number and the wrong owner family. R15 requires the count claim to be bound to its owner, so the row cannot drift while the gate stays green.",
      "evidence": [
        "check-features R15",
        "PR #154",
        "gate-rules.test.mjs R15 counter-examples",
        "features-rules.test.mjs gate call-site"
      ],
      "proof": "packages/dsh-anyplugin-conformance/test/gate-rules.test.mjs"
    },
    {
      "id": "F8",
      "title": "A fixture row or fixture directory disappears from the ratchet",
      "mechanism": "ci",
      "status": "enforced",
      "artifact": "scripts/check-architecture.mjs",
      "rationale": "R14 rejects an orphan fixture directory and a fixture row whose directory is missing. It does not count fixtures, so deleting a fixture and its row together would pass; F8 covers the orphan/missing-row half and does not claim a full count ratchet.",
      "evidence": [
        "check-architecture R14",
        "fixture-ratchet.mjs counter-examples",
        "architecture-rules.test.mjs orphan-fixture case"
      ],
      "proof": "scripts/architecture-rules.test.mjs"
    },
    {
      "id": "F9",
      "title": "A fidelity claim does not name a pin",
      "mechanism": "ci",
      "status": "enforced",
      "artifact": "scripts/check-architecture.mjs",
      "rationale": "R12 requires the literal claude-code.d.ts:<line> (pin <version>) label on the cited line. It checks that the pin is named, not that the line resolves or that the fetched type surface contains it, so an invented line with a real pin still passes; F9 records the naming half.",
      "evidence": [
        "check-architecture R12",
        "architecture-pin-labels.test.mjs pin cases"
      ],
      "proof": "packages/dsh-anyplugin-conformance/test/architecture-pin-labels.test.mjs"
    },
    {
      "id": "F10",
      "title": "Emission grows a code-generation path",
      "mechanism": "ci",
      "status": "enforced",
      "artifact": "scripts/check-architecture.mjs",
      "rationale": "R3 forbids eval/new Function/loaded generated JS. Emission is pure data (AGENTS.md §3.3); a generated loader would bypass the trust and scan story, so the gate rejects the shape rather than reviewing it case by case.",
      "evidence": [
        "check-architecture R3",
        "AGENTS.md §3.3",
        "architecture-rules.test.mjs eval case"
      ],
      "proof": "scripts/architecture-rules.test.mjs"
    },
    {
      "id": "F11",
      "title": "A skip hides a missing environment instead of naming it",
      "mechanism": "ci",
      "status": "enforced",
      "artifact": "scripts/check-architecture.mjs",
      "rationale": "A skip without a reason is a silent loss of coverage; in CI a skip is a failure (D22/D24). R13 requires the reason, including the script that would fix the environment.",
      "evidence": [
        "check-architecture R13",
        "D22/D24",
        "architecture-rules.test.mjs literal-skip case"
      ],
      "proof": "scripts/architecture-rules.test.mjs"
    },
    {
      "id": "F12",
      "title": "The master merges a head that was not the head reviewed",
      "mechanism": "hook",
      "status": "enforced",
      "artifact": "packages/dsh-anyplugin-guard/src/policy.ts",
      "tracking": "#163",
      "rationale": "The guard refused gh pr merge only for workers; a master could merge an unpinned head. The rule now requires --match-head-commit <40-hex> for every role, including --auto, and refuses a malformed sha, a pin swallowed by a value flag, a merge hidden behind -R/--repo or a line continuation, and any-method gh api .../merge. --disable-auto is allowed because it performs no merge. Installed on 2026-11-23 (#221): the installed worktrees are `/tmp/anyplugin-wt/ticket-*` and `.git/hooks/pre-push` is current; `npm run guard:status` reported `status current` at install, and the 2026-11-23 probe reports `stale` on a folded YAML scalar (a false stale, F20); the same policy judged 123/123 payloads when the profile was recomposed. Enforced on the modelled gh merge paths, proven by guard.test.mjs. Territory is D80's: this checkout and its ticket worktrees only. A merge through an unmodelled client remains a residual outside the guard, including a pre-existing git/client-side alias, which root may run.",
      "evidence": [
        "2026-11-22 evidence: 100 PRs, 99 merged; #89 11 comments",
        "2026-11-23 install evidence (#221): guard:status reported `status current` at install (the 2026-11-23 probe reports a false stale, F20), installed worktrees /tmp/anyplugin-wt/ticket-*, hook current, 123/123 dry-run payloads",
        "guard.test.mjs merge-pin matrix and installed-mount test; 123-row dry-run table"
      ],
      "proof": "packages/dsh-anyplugin-guard/test/guard.test.mjs"
    },
    {
      "id": "F13",
      "title": "Every bash call repeats a leading cd into the worktree",
      "mechanism": "skill",
      "status": "accepted",
      "artifact": ".dsh/skills/dsh-anyplugin-audit/SKILL.md",
      "rationale": "86 % of 25,772 bash calls in the baseline prefix cd <dir> && although the harness has workdir. The isolation example in docs/WORKFLOW.md ended in a cd and now passes workdir as the per-call directory instead; the audit skill states the mapping. This is accepted, not enforced: a hook sees the literal cd but not the intent behind it — a deliberate cwd change (a subdirectory, or a guard-rail cd before a destructive command) and a redundant prefix look identical to a policy, so refusing the shape would fail legitimate calls. The daily digest counts the ratio and the next pass re-decides the risk on reviewBy.",
      "owner": "the master",
      "reviewBy": "2026-12-07",
      "evidence": [
        "2026-11-22 evidence: 22,111/25,772 cd prefixes; 1,272 workdir",
        "2026-11-23 evidence: 12,415/14,180 cd prefixes (88%), 501 workdir (4%)",
        "2026-11-23 #240/D88: docs/WORKFLOW.md isolation example passes workdir; accepted risk, review 2026-11-30",
        "2026-11-28: 32% cd, 28% workdir (audit-only)",
        "2026-11-29: 320/782 cd prefixes (41%), 231 workdir (30%); audit-only",
        "2026-12-02: 332/893 cd prefixes (37%), 291 workdir (33%); audit-only"
      ]
    },
    {
      "id": "F14",
      "title": "verify is run many times per session where one gate would do",
      "mechanism": "skill",
      "status": "accepted",
      "artifact": ".dsh/skills/dsh-anyplugin-audit/SKILL.md",
      "rationale": "950 npm run verify vs 325 narrow check runs in the window. The skill gives the narrow-first order (check:decisions, check:arch, a single test file) and keeps verify for the pre-push gate. Accepted, not enforced: a script cannot know whether the edit touched a gate or whether this is the one run that belongs before a push, so a rule on top of verify would either duplicate the gate or count a legitimate first run as waste. The digest re-reads the ratio and the next pass re-decides the risk on reviewBy.",
      "owner": "the master",
      "reviewBy": "2026-12-07",
      "evidence": [
        "2026-11-22 evidence: 950 verify, 325 check:*",
        "2026-11-23 evidence: 239 verify, 137 check:*",
        "AGENTS.md §5 verify is the gate",
        "2026-11-23 #240/D88: accepted risk, review 2026-11-30; no check can see the edit's scope",
        "2026-11-29: 7 verify / 26 check:*; audit-only",
        "2026-12-02: 10 verify / 30 check:*; audit-only"
      ]
    },
    {
      "id": "F15",
      "title": "Agents use sed/grep/cat on files instead of read/grep tools",
      "mechanism": "skill",
      "status": "accepted",
      "artifact": ".dsh/skills/dsh-anyplugin-audit/SKILL.md",
      "rationale": "sed 5,966 and grep 4,951 calls against read 1,148. The shell forms evade the file-access sandbox and the read tool line discipline, and they cost more tokens for the same context. The skill states the tool mapping. Accepted, not enforced: the guard sees sed/grep/cat in a command string but not whether it reads a file (the mapping applies) or filters a pipe or log (the shell form is the right one), so a deny rule would refuse legitimate pipelines. The digest re-reads the counts and the next pass re-decides the risk on reviewBy.",
      "owner": "the master",
      "reviewBy": "2026-12-07",
      "evidence": [
        "2026-11-22 evidence: sed 5,966, grep 4,951, read 1,148",
        "2026-11-23 evidence: sed 2,126 + grep 2,153 vs read 607",
        "2026-11-23 #240/D88: accepted risk, review 2026-11-30; no check can tell a file read from a pipe filter",
        "2026-11-29: sed 48 + grep 114 vs read 70; audit-only",
        "2026-12-02: sed 51 + grep 114 vs read 72; audit-only"
      ]
    },
    {
      "id": "F16",
      "title": "Guard denials are not observable",
      "mechanism": "hook",
      "status": "enforced",
      "artifact": "packages/dsh-anyplugin-guard/src/policy.ts",
      "proof": "packages/dsh-anyplugin-guard/test/denials.test.mjs",
      "rationale": "Denials used to exist only as DENY text in a tool result, indistinguishable from the guard's own test matrix. Every denial now appends one redacted JSONL record to <checkout>/.audit/guard-denials.jsonl and audit:evidence aggregates it; nothing fails on the log's absence (D68). The code and its test exist (#181, #164), and the rule is enforced since the install on 2026-11-23 (#221): the installed worktrees are `/tmp/anyplugin-wt/ticket-*`, the pre-push hook is current, and the log holds live rows; `npm run guard:status` reported `status current` at install, and the 2026-11-23 probe reports `stale` on a folded YAML scalar (a false stale, F20). The first observed live refusal this session was a `shell-unmodelled` deny whose message names a double-quoted expansion; the log's first row is 2026-11-23T08:19:56.412Z under the same rule. Territory is D80's: this checkout and its ticket worktrees only.",
      "evidence": [
        "2026-11-23 install evidence (#221): guard:status reported `status current` at install (the 2026-11-23 probe reports a false stale, F20), installed worktrees /tmp/anyplugin-wt/ticket-*, hook current; live log rows from 2026-11-23T08:19:56.412Z",
        "2026-11-23 live evidence: .audit/guard-denials.jsonl holds rows for shell-unmodelled, write-outside-worktree, decisions-append-only, git-push-shape, git-unknown-subcommand and interpreter-write, aggregated by npm run audit:evidence; the first row is shell-unmodelled on a double-quoted expansion",
        "2026-11-22 D68: structured log merged in #181; digest counts total/by-rule/by-role and last five",
        "denials.test.mjs: one record per denial, dedupe by session+callId, four checkout layouts"
      ]
    },
    {
      "id": "F17",
      "title": "The audit grades its own homework",
      "mechanism": "reviewer",
      "status": "reviewed",
      "artifact": "docs/AUDIT.md#independent-reviewers",
      "rationale": "One agent writing the audit, the mechanism, and the verdict is the same self-review failure the workflow forbids for feature code. Mechanism changes get two independent reviewers with an adversarial brief; at least one has not touched the change. The sandboxed `readonly` preset was unavailable in this instance, so the two reviews were read-only by brief, not by sandbox; F17 records that weaker form.",
      "evidence": [
        "2026-11-22 review threads: audit-reviewer-a and audit-reviewer-b",
        "docs/audits/2026-11-22.md F17",
        "AUDIT.md #independent-reviewers"
      ]
    },
    {
      "id": "F18",
      "title": "A root session runs far past the role cap and nothing proposes a split",
      "mechanism": "reviewer",
      "status": "reviewed",
      "artifact": "docs/AUDIT.md",
      "rationale": "The largest root session in the 14-day window ran 2,470 tool calls and the 2026-11-22 pass did not flag it; the cap existed only as prose. The audit role step now compares every largest session against the ~1,500 cap, names the split (a scheduled audit, an integrator, a narrower ticket), and F18 records the miss. The next daily pass found the same root at 2,991 calls (1,112 inside the 1-day window) with the next child at 1,073, so the check fired again and the split is now named in #199 and written down in D73: an integration runner child (`integrator-*`) owns CI polling, `origin/main` merges into the ticket branch, the push of that branch, PR-body assembly and worktree cleanup; the root keeps dispatch, decisions, verdicts and the one pinned merge call. The role is written in docs/WORKFLOW.md §Roles and §The integration runner, and the role table above names it. The 2026-11-23 pass found the root at 1,931 tool calls in the 1-day window (4,922 lifetime) against the ~1,500 cap; #199 was closed on 2026-11-22T19:03Z and the split is implemented in #264 (open), so the check fired again and the remaining action is the master's merge path, not a new issue.",
      "evidence": [
        "2026-11-22 00:20 evidence: root session-522222a9 2,470 tools, next child 1,073",
        "2026-11-22 09:00 evidence: same root 2,991 lifetime (1,112 in window), next child 1,073; split proposal #199",
        "2026-11-23 evidence: the written role — docs/WORKFLOW.md §Roles (row) and §The integration runner (input, steps, output, stops), named in docs/AUDIT.md §7",
        "2026-11-23 09:00 evidence: root 4,922 lifetime / 1,931 in the 1-day window; #199 closed 2026-11-22T19:03Z; #264 open implements the split"
      ]
    },
    {
      "id": "F19",
      "title": "A maintainer's reply waits a day because a receipt reads as an answer",
      "mechanism": "ci",
      "status": "enforced",
      "artifact": "scripts/triage-rules.mjs",
      "proof": "scripts/triage-rules.test.mjs",
      "rationale": "On 2026-11-22 the maintainer answered #170 at 10:19 UTC (receipt 10:26) and #175/#177 between 12:25 and 12:31 UTC (receipts at 12:45), and every later read treated the thread as answered because the receipt was the last comment — one round reported an empty queue from docs/TODO.md instead of the tracker. Three rules hold now: a Seen. receipt is not an agent reply (isReceipt in the artifact, pinned by the proof); a round starts with npm run inbox, which exits 1 while a substantive maintainer comment is unanswered (scripts/triage.mjs --waiting); and .github/workflows/inbox.yml runs that command daily with MAINTAINER_LOGINS=szchan, so a waiting reply becomes a failing run instead of a silent wait (D79).",
      "evidence": [
        "2026-11-22 #170 szchan 10:19Z, receipt 10:26Z; #177 szchan 12:31Z, receipt 12:45Z; #175 szchan 12:25Z, receipt 12:45Z",
        "scripts/triage-rules.test.mjs: a receipt after a maintainer reply is a resume row",
        "AGENTS.md §5 and docs/TRIAGE.md §6"
      ]
    },
    {
      "id": "F20",
      "title": "Guard status reports a current install as stale",
      "mechanism": "hook",
      "status": "enforced",
      "artifact": "scripts/guard-status.mjs",
      "rationale": "On 2026-11-23 `npm run guard:status` exited 1 with status `stale` and `the installed block differs from the tree at line 4`. The installed profile block is a folded double-quoted YAML scalar (the path is split as `.../src/ind` + `ex.ts` across two lines); the status tool compared raw lines while the parsed value is `.../src/index.ts`, the same mount the current block names. Fixed the same day in #274 (`8157507`): `packages/dsh-anyplugin-guard/src/block.ts` now reads the managed block (JSON-schema subset, folded/quoted scalars, JSON plain scalars) and `scripts/guard-status.mjs` compares parsed values on both sides, so a folded scalar or a reseated comment no longer reads as drift while a changed value still does. Fail-closed: any side the reader cannot account for is `stale` with a reason, never `current`. D90 records the contract (`false stale, never false current`). 2026-11-23 verification: on the real profile the status is `current` with `reserialised: true` and the pre-push hook current.",
      "evidence": [
        "2026-11-23 before: status stale, first difference line 4; profile /home/szchan/.dsh/profiles/desktop/cordis.patch.yml",
        "installed block is folded: name: \"/home/.../packages/dsh-anyplugin-guard/src/ind\" + newline + ex.ts\"",
        "2026-11-23 after #274: status current, reserialised true, hook current; folded/quoted fold corpus and JSON plain-scalar typing agree with js-yaml JSON_SCHEMA; refused inputs include anchors/aliases/tags, flow collections, block scalars, ambiguous plains and non-finite numbers",
        "review rounds: #274 comment 7112074975 (fold and plain-scalar fail-open), 7112790643, and 7113416525 (CHECKED at 999f4515); verify run 45260542060, 1,204 tests / 0 skipped on both pins"
      ],
      "proof": "packages/dsh-anyplugin-guard/test/guard.test.mjs"
    },
    {
      "id": "F21",
      "title": "The evidence digest counts inherited seeded-session history as independent work",
      "mechanism": "reviewer",
      "status": "retired",
      "artifact": "scripts/audit-evidence.mjs",
      "rationale": "Retired on 2026-11-23: the behaviour was fixed and merged (#275, `626ac82`), but this entry was recorded with the `reviewer` mechanism, which cannot enforce a status (D88 and docs/AUDIT.md section 11: only hook/ci/lint can). The ledger's identity rule forbids re-mechanising an existing id, so the fix is recorded as F22 with the CI mechanism and this finding is retired. The original text: the 2026-11-23 digest lists two children at 3,685 tool calls each, but both are seeded forks of the root prefix (each session's projection record says `isSeeded: true`, and its end-seed marker is seq 25,690); their counts are inherited, not independent work, and the eight-largest table double-counts 7,370 calls. The same digest prints `decisions.last: D84` while the file order ends at D84 and the highest id is D88.",
      "evidence": [
        "2026-11-23 digest: a5d42890 and ca312f93 each 3,685 lifetime tool calls; the session projections say isSeeded true, with end-seed markers at seq 25,690",
        "2026-11-23 digest: decisions 88 entries, last \"D84\" while the highest id was D88",
        "fix landed as #275 / 626ac82; behaviour and enforcement recorded in F22"
      ]
    },
    {
      "id": "F22",
      "title": "The evidence digest separates inherited seeded-session history from independent work",
      "mechanism": "ci",
      "status": "enforced",
      "artifact": "scripts/audit-evidence.mjs",
      "rationale": "2026-11-23: the digest counted seeded-session history as independent work (two forks of the root prefix at 3,685 tool calls each, so the eight-largest table double-counted 7,370 calls) and printed `decisions.last` in file order (D84) rather than by numeric maximum (D88). Fixed the same day in #275 (`626ac82`): `scripts/audit-evidence.mjs` reads each projection's `isSeeded` flag and the last `session/end-seed` marker (`data.inherited === true`, the last marker for a fork of a fork) to cut the inherited prefix, prints `lifetime | window | inherited` per session, sorts the eight-largest table by the independent window (D73's cap unit), and takes the numeric maximum decision id. 2026-11-23 verification: the live digest excludes two seeded sessions and 7,370 calls, the two 3,685-call children leave the table, and a shuffled decision fixture (D85, D88, D84, D86) reports `last D88` where the old code reported D86.",
      "evidence": [
        "2026-11-23 before: digest double-counted 7,370 inherited calls; decisions last D84 while the highest id was D88",
        "2026-11-23 after #275: digest excludes the two seeded forks (7,370 calls) and prints lifetime/window/inherited; shuffled fixture reports last D88",
        "review: #275 rounds, including reviewer-275's ordering-evidence MUST and the CHECKED verdict; verify runs 45249807653 and 45242932892",
        "D73 (the cap is the window) and D88 (the ledger vocabulary)"
      ],
      "proof": "scripts/audit-evidence.test.mjs"
    },
    {
      "id": "F23",
      "title": "A failed verify is reported as a skipped test",
      "mechanism": "ci",
      "status": "open",
      "artifact": ".github/workflows/verify.yml",
      "tracking": "#292",
      "rationale": "The workflow treats the absence of the test runner's `ℹ skipped 0` line as proof that a test was skipped. When `npm run verify` exits non-zero before the suite (for example `check:pack`), that line is absent for a different reason, and the workflow adds `verify skipped at least one test` as a second error. The claim is false and it points a reader at a missing environment variable instead of the real failure. Fix: emit the skip error only when verify exited 0 but the line is absent, or grep for an actual `ℹ skipped [1-9]` count; a failed run should keep its real first error.",
      "evidence": [
        "2026-11-24 run 45383959106 (head 85b5040): check:pack failed at 212,994 bytes against the then-204,800 ceiling; the log then printed `verify skipped at least one test` for both pins",
        "2026-11-24 run 45376277941 (head 06cab40): install smoke failed with `child anyplugin.claude-code~3askill-smoke#hook is not active`; the same skip sentence followed",
        "`.github/workflows/verify.yml:187-192` runs verify, prints the log, then greps for `^ℹ skipped 0$` regardless of the exit status",
        "2026-11-27: still open; #292 unchanged; no fix in the window and no new failed run to add",
        "2026-11-28: still open; #292 unchanged; 0 failed CI runs in the 1-day window; the workflow still greps `^ℹ skipped 0$` regardless of the verify exit status",
        "2026-11-29: still open; #292 unchanged; 0 failed CI runs in the 1-day window; the workflow is unchanged",
        "2026-11-30: still open; #292 unchanged; 0 failed CI runs in the 1-day window; the workflow is unchanged",
        "2026-12-02: still open; #292 unchanged; 0 failed CI runs in the window; the workflow is unchanged"
      ],
      "owner": "the master",
      "reviewBy": "2026-12-07"
    },
    {
      "id": "F24",
      "title": "check:pack fails a local verify when the live profile writes a plugin cache log",
      "mechanism": "ci",
      "status": "open",
      "artifact": "scripts/profile-boot.mjs",
      "tracking": "#295",
      "rationale": "The profile-boot fingerprint compares the real `$DSH_HOME` and `$DSH_PROFILE_DIR` before and after the boot, excluding only the live host's top-level `sessions` and `storages` under the home. A live plugin now writes `profiles/desktop/.dsh-mattskillsdeck-cache/logs/2026-11-24.log` while the boot runs, so the invariant reports a change the boot did not make and a local `npm run verify` stops at `check:pack` before the suite. CI has no live profile and is green, but the audit's required local verify cannot complete. Fix the exclusion or fingerprint an isolated profile; keep the guard against writes the packed boot could make.",
      "evidence": [
        "2026-11-24 local verify attempts at ~17:14Z: `the real DSH_HOME /home/szchan/.dsh changed during the boot: 2 path(s), e.g. profiles/desktop/.dsh-mattskillsdeck-cache/logs, .../2026-11-24.log`; two consecutive attempts failed on the same path",
        "`scripts/profile-boot.mjs:67` excludes only `sessions` and `storages` under the home; the profile fingerprint excludes nothing",
        "same tree: check:arch 21 packages/74 files, check:features 6 tables/72 paths, check:decisions 94, check:audit 23 entries/3 reports; main CI run 45420314557 green",
        "2026-11-27: still open; #295 unchanged; `npm run verify` failed at the same gate on `.../logs/2026-11-27.log`; the suite alone passed with 0 skipped",
        "2026-11-28: still open; #295 unchanged; `npm run verify` failed at the same gate on `.../logs/2026-11-28.log`; the suite alone passed 1,297 tests, 0 skipped",
        "2026-11-29: still open; #295 unchanged; `npm run verify` failed at the same gate on `.../logs/2026-11-29.log`; the suite alone passed 1,297 tests, 0 skipped",
        "2026-11-30: still open; #295 unchanged; `npm run verify` failed at the same gate on `.../logs/2026-11-30.log` plus dsh-market state; the suite alone passed 1,297 tests, 0 skipped after the stale worktrees were pruned",
        "2026-12-02: still open; full `npm run verify` passed 1,297 tests, 0 failed, 0 skipped; F24 did not recur because the live profile was quiet during the boot, and the exclusion is unchanged"
      ],
      "owner": "the master",
      "reviewBy": "2026-12-07"
    },
    {
      "id": "F25",
      "title": "The audit report chain is stacking because the merge path is stalled",
      "mechanism": "reviewer",
      "status": "open",
      "artifact": "docs/AUDIT.md",
      "tracking": "#300",
      "rationale": "main has not moved since 2026-11-24: eight PRs are open, including five green audit report PRs #296, #298, #302, #304 and #308, while the latest audit report on main is 2026-11-23. The F23/F24 ledger entries therefore exist only on those PRs. Each daily pass now carries the prior unmerged passes; this pass carries all five and opens a sixth report PR. The audit cannot approve, merge or close, so only the master's merge path can drain the queue. Proposed, not written: when a report PR is open, the next pass appends its report to that PR instead of opening another, or the audit pauses until the queue clears; the master decides.",
      "evidence": [
        "2026-11-28: `git log origin/main -1` is `a9eb5b8`; main has 0 commits since 2026-11-24",
        "open: #296 (2026-11-24, head `eba4e9a`, green, open 4 days), #298 (2026-11-27, head `7965566`, green, open 1 day), #291 (product, head `27bf420`, green), #299 (arch docs, head `7e30f58`)",
        "main's latest report is `docs/audits/2026-11-23.md`; F23/F24 are only on #296/#298; this pass's branch carries both as `a5e2ce4` and `1e8fcb0`",
        "#300 is the tracking issue; the audit does not approve, merge or close it or any of the PRs",
        "proposed decision, not written: at most one open audit report PR at a time",
        "2026-11-29: six PRs open (#303/#302/#299/#298/#296/#291); main still 0 commits since 2026-11-24; three report PRs open, this pass is the fourth",
        "2026-11-30: seven PRs open (#304/#303/#302/#299/#298/#296/#291); main still 0 commits since 2026-11-24; four report PRs open, this pass is the fifth",
        "2026-12-02: eight PRs open (#308/#304/#303/#302/#299/#298/#296/#291); main still 0 commits since 2026-11-24; five report PRs open, this pass is the sixth"
      ],
      "owner": "the master",
      "reviewBy": "2026-12-05"
    },
    {
      "id": "F26",
      "title": "Guard status is unavailable when a registered worktree path is missing",
      "mechanism": "hook",
      "status": "open",
      "artifact": "scripts/guard-status.mjs",
      "tracking": "#306",
      "rationale": "`npm run guard:status` walks every registered worktree and calls `git -C <path> rev-parse --path-format=absolute --git-path hooks` from `scripts/guard-hooks.mjs:22`. When a registered path has been removed from disk (here `/tmp/anyplugin-wt/check-52`), the child process exits 128 and `guard-status.mjs:166` throws, so the status tool prints no report and the digest says `guard: unavailable ... install state unknown`. The next pass found the same failure at a larger scale: 176 registered worktrees, 142 prunable, with the first removed path aborting the probe. The audit pruned those 142 stale registrations as an operator cleanup; the status is current again and the guard test passes, but the probe still crashes on the next missing registered path. This is the second consecutive pass where the status tool needed operator pruning. The guard is firing (the structured log records live denials). Fix: treat a missing registered path as stale/prunable, skip its hook probe, and still report the managed block and hook; add a fixture for a registered-but-missing path.",
      "evidence": [
        "2026-11-30 guard:status exit 1: `fatal: cannot change to '/tmp/anyplugin-wt/check-52': No such file or directory`, thrown from `scripts/guard-hooks.mjs:22` via `guard-status.mjs:166`",
        "`git worktree list` has 192 entries, 16 prunable; the first missing path aborts the whole probe",
        "2026-11-30 digest: `guard: **unavailable**: unparsable guard-status output (exit 1) ... install state unknown`; structured log still has a live denial at 2026-12-01T02:39:15",
        "2026-11-30 after `git worktree prune -v`: 16 stale registrations removed (check-52 first); `guard:status` current and the hook current; the probe still has the crash for the next missing path, so F26 stays open",
        "2026-12-02: 176 registered / 142 prunable; `git worktree prune -v` removed 142; 34 worktrees and 0 prunable remain; `guard:status` current again",
        "#306 is the tracking issue; the audit does not fix or merge it"
      ],
      "owner": "the master",
      "reviewBy": "2026-12-07"
    }
  ]
}
```
<!-- audit-ledger:end -->
