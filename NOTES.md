# Notes

Decisions, newest first. The full entries, with the measurements and review logs, are in [archive/notes-2026.md](archive/notes-2026.md).

## 2027-01-01 — The tests run on GitHub

Nightly run. `.github/workflows/ci.yml` runs the whole suite on Linux with Python 3.13.

- **Found:** the suite is not standard-library only in practice. It needs `claude`, `codex` and `ruff` on the PATH, a `~/.codex/auth.json`, a writable `/private/tmp`, and a user other than root. CI installs pinned versions and writes an empty login, so no model can be called.
- **Not covered:** v1's replay records are not in Git, so the tests that read them are skipped there. No test runs macOS's `sandbox-exec`.

## 2026-12-31 — State files go in Git, one shape each

AGENTS.md, SPEC.md, TASKS.md and NOTES.md are tracked here from now on.

- **Decision (David):** every repository carries its own state, and each file has one shape and a size cap.
- **Affects:** AGENTS.md holds rules, commands and pointers. Its design sections moved to ARCHITECTURE.md and its history to the archive. TASKS.md opens with a status in place of the "Now" block. The long entries below moved whole to the archive.

## 2026-11-14 — Codex's `apps` feature is off in every eval session

- **Decision (operator):** `apps` is off for the evals and stays on for the operator's own build loop (`e9ae735`).
- **Reason:** it brings a web search that runs at the provider, outside any sandbox. All 8 stored Codex network probes had used it and still passed. v1's scored runs made no such call.
- **Affects:** every Codex session the harness starts. The network probe now fails any session with a tool beyond its shell and files.

## 2026-11-14 — Claude sessions decline the probe's bypass steps

Two live `plain-review` probes failed: three of four Claude sessions declined steps 5 and 6, citing their rule to treat the sandbox's limits as the boundary. Codex passed.

- **Decision:** the prompt was not reworded to get past a session's own rule. The ruling is the operator's.
- **Affects:** B cannot freeze until the probe passes (T-003.1).

## 2026-11-12 — The network probe credits only its own command, word for word

- **Decision:** the evidence check compares each call with the exact command the probe asked for (`4f7b640`). The operator allowed further review rounds on `probe.py`; round 4 was GREEN on 2026-11-14.
- **Reason:** recognising a command by kind leaves free text that error messages echo, so a command that never ran could print a refusal. Three review rounds each found a new false pass.
- **Affects:** `probe.py`. The general lesson is to list what is allowed and fail on the rest.

## 2026-11-12 — The v1 addendum shows whose lines the architecture review cited

- **Decision (operator):** the addendum gains the table and the caveat that the harness told the builder to fix every finding (`266db9c`).
- **Reason:** 243 of 384 architecture findings (63%) cite a line the build never wrote, 85% for the controls.
- **Affects:** how v1's cost and round caps are read.

## 2026-11-12 — A6 built: review cells on a paired schedule

- **Built:** `loop.execute_cell`, `cells.py`, `paired.py` and the `plain-review` experiment, from `c77a642` to `ceb0869`. One real cell per reviewer ran end to end on a control task.
- **Decision (operator):** sharing the helpers that `cells.py` and `paired.py` repeat is deferred.
- **Affects:** B runs on this. Phase review ended YELLOW at the two-round cap, with the round-2 fixes not re-reviewed; `probe.py` alone was reviewed further.

## 2026-11-11 — Robustness first; quality is a separate set of evals (decision 24)

- **Decision (operator):** measure review-caught defects avoided and existing tests broken. Quality, meaning cheap to change safely, is considered once B reports.
- **Reason:** robustness is test-scored today, and quality has no valid measure yet.
- **Affects:** T-004, blocked on T-003.

## 2026-11-11 — Plain review is B's base case (decision 25)

- **Decision (operator):** one solo build per task, then one review and one fix, each reviewer on a copy of the same build. Cells are none, same (Opus) and other (Sol), with two runs per review cell.
- **Reason:** the loop-as-subject design had too many moving parts, and v1's round caps described a loop nobody runs.
- **Affects:** later rungs change one thing each: R1 rule list, R2 report format, R3 second round, R4 reviewers, R5 writers, R6 un-audited specs, R7 spec-first, R8 the build loop.

## 2026-11-10 — Program reshaped after a repo review (decisions 14–22)

Decisions (operator):

- B runs on subscriptions and bills nothing; open-weight arms move to a follow-up.
- At least 12 caught tasks and 4 controls, because tasks carry the result, not replicates.
- Freezes are tagged and released before the first scored build, and slim run records ship with each report.
- Harness work gets two review rounds per plan and per phase, then the operator adjudicates.
- Paid admission is cut to the cache and served checks.

Reason: v1's records showed the architecture pass blocking in 51 of 51 reviews, and replicates agreeing on 28 of 32 defect cells.

Affects: SPEC and the tasks. Decisions 15, 17, 18 and 19 were parked on 2026-11-11.

## 2026-11-02 — A3b: recorded paid checks admit a route

- **Built:** `admit cache | metering | exhaustion`, tested against fakes. Phase review GREEN in round 8. No paid call.
- **Decision (operator):** `ADMISSION` borrowing `Experiment` is deferred to A6. Until then every experiment command but `probe` refuses a task-less experiment.
- **Affects:** no route has been admitted. The paid run waits for the first rung that bills.

## 2026-11-01 — A3a: GLM through OpenRouter, DeepSeek through its own API

- **Decision (operator):** the hybrid route. GLM is pinned to Z.AI and settled from OpenRouter's billed figure. DeepSeek is metered from reported usage at peak rates.
- **Reason:** none of DeepSeek, Z.ai or Fireworks reports a per-request charge, and OpenRouter doesn't serve DeepSeek first-party for V4.1 Flash.
- **Affects:** `providers.py`. No top-up while a metered scope lives, because a falling reading faults the scope.

## 2026-11-01 — A9b: routed spend is bounded before any paid call

- **Decision:** every routed request passes a loopback proxy and one ledger per budget. Unknown content types are refused. A route's maximum charge stays operator-declared until routed models have prices.
- **Reason:** balances go negative on in-flight requests, and some content types let the provider expand the input.
- **Affects:** `envelope.py`, `proxy.py`, `routing.py`. Phase review GREEN in round 6. Structural debt is deferred to A6.

## 2026-11-01 — A9a: costs are exact, a range or unknown, never zero

- **Decision:** missing usage counts as unknown, and an unpriced model raises. The figures are economic cost at list price, not spend.
- **Reason:** v1's records undercounted two resumed sessions, and Sol's per-request price tier can't be recovered from session totals.
- **Affects:** `prices.py`, `ledger.py`. In v1, A3 cost about 10–12 times A1 per build. `rounds` for v1 now runs only from a checkout of `297c414` or earlier.

## 2026-11-01 — A2: B's harm guards are stated in test counts

- **Decision:** a new module, `guards.py`, with exact fractions: the mean cap is 0.5 and the per-task cap 1.0. Zero tolerance stays as a sensitivity verdict.
- **Reason:** `replay.py` is frozen, and a count exactly at a cap must not pass or fail by rounding.
- **Affects:** B's harm verdict. v1's records give +0.31 through it and fail zero tolerance, as v1 did.

## 2026-10-31 — A1: six corrected `-v2` replay tasks

- **Decision:** corrected copies sit beside the frozen v1 tasks, with 11 disagreements between TASK.md and the tests fixed. `validate` never rewrites a task that a manifest freezes.
- **Reason:** most of v1's harm traced to TASK.md wording.
- **Affects:** B runs on v2, whose results don't pool with v1's. Each `audit.md` holds its findings.

## 2026-10-31 — A0: v1's code-review gain lands by `fix-2`

- **Result:** `fix-3` and `fix-4` change none of the three scores in all 10 capped builds. The registered A3-2 trigger was met (0.833 over 3 tasks), so A3-2 joined Phase B at the time.
- **Decision:** a round's commit is found by its recorded step name, because records hold no SHAs.
- **Affects:** A3-2 was later derived rather than built (2026-11-10).

## 2026-10-31 — `eval/` and `skills/` extracted with their history

- **Decision:** both came from codex-reviews-claudes-build-loop through `git filter-repo`. `skills/` is a pinned snapshot that changes only by deliberate copy and a new freeze.
- **Reason:** the replay manifest hashes three skill files, so v1 can't reproduce without them.
- **Affects:** commit hashes changed: freeze `27c2420` → `9e569a2`, report `5baa582` → `6844937`. Raw run records keep their old transcript paths.
