# Notes archive, 2026

The full entries behind the short ones in [NOTES.md](../NOTES.md), newest first. Nothing here is current status.

## 2026-11-14 — Project history, moved from AGENTS.md on 2026-12-31

At the time of the move AGENTS.md read "**Phase:** building | **Harness:** L0".

Spun out of codex-reviews-claudes-build-loop T-001 (2026-10-31). `eval/` and `skills/` came over with their history through `git filter-repo`; the commits were rewritten (e.g. freeze `27c2420` → `9e569a2`, report `5baa582` → `6844937`). Notes written before the move cite the old SHAs. Run records under `eval/data/` hold absolute transcript paths into the old repo; resolve them relative to each exec dir.
- Pilot 1 hit a correctness ceiling; pilot 2 (open-weight) was withdrawn.
- A census of 83 review-fix commits found 248 code defects the writers' own tests missed, 86% edge-only.
- v1 replay (A3 Opus+Sol vs A1 Opus solo, 4 caught + 2 control jobscan phases): review +27.5, failed the feature and regression guards; verdict no effect. Most harm traced to TASK.md wording (`eval/results/replay-post-hoc.md`).
- A0 per-round scoring of v1's A3 builds (`eval/results/replay-rounds.md`): the code-review gain lands by `fix-2`, and `fix-3`/`fix-4` change no build's scores; the A3-2 trigger is met (0.833, 3 tasks).
- A1 spec–test audit: the six replay tasks have `-v2` copies beside the frozen v1 (`eval/tasks/*-v2/audit.md`), with 11 TASK.md/test disagreements fixed. `validate` never rewrites a task a manifest freezes. Phase B runs on v2.
- A2: B's harm guards live in `eval/harness/guards.py` and are tested in counts. v1's records give its +0.31 through them, and they fail zero tolerance, as v1 did.
- A9a: `python3 -m eval cost` prices every recorded step at dated list prices (`eval/harness/prices.py`), as a range or unknown where usage can't decide. In v1, A3 cost about 10–12 times A1 per build. `rounds` for v1 now runs only from a checkout of `297c414` or earlier.
- A9b: routed spend is bounded by a spend envelope (`eval/harness/envelope.py`): every routed request passes a loopback proxy that admits it only within its billing scope's allocation, counting unresolved requests at their worst case, until the provider's billed charge settles it. A route's max charge comes from its context window and enforced output cap. `python3 -m eval spend` manages it.
- A3a: routed providers live in one table (`eval/harness/providers.py`): GLM through OpenRouter pinned to Z.AI, settled from OpenRouter's billed figure; DeepSeek through its own API, metered from each response's reported usage at peak rates and reconciled against the account balance. Paid admission checks (A3b) have not been run.
- A3b: `python3 -m eval admit cache | metering | exhaustion | status | budget` records the paid evidence that admits a route (cache billed as such, served provider, DeepSeek metering against the balance, each account's drain to zero); `spend validate-route` stays the operator's act on that evidence. The paid run waits for the first rung that bills and needs only the cache and served checks.
- v1's run records, re-read: the architecture pass blocked in all 51 of its reviews with no decay in findings, replicates agreed on 28 of 32 defect cells, and the harness's re-review prompts lack the skill's `## Previous round` section.
- A6: a review cell (`loop.execute_cell`) is one plain review and one fix on a copy of a stored solo build; `plain-review` runs it on a paired schedule (`cells.py`) and reports each cell against the build it started from (`paired.py`). `cost` refuses a paired experiment. The network probe credits a call only when it is the probe's own command, word for word, and fails a session that has a tool beyond its shell and files. One real cell per reviewer has run end to end on the control `jobscan-watchlist-v2`.
- Codex's `apps` feature brings an MCP web search that runs at the provider, so the harness starts every Codex session with it off (`agents.py`); the operator's own build loop keeps it. The 8 Codex network probes stored before the switch used the search and passed; v1's scored runs made no such call (0 in 3,660 shell commands).
- The v1 addendum places each architecture finding by `git blame`: 243 of 384 (63%) sat on lines the build never wrote, 85% for the controls.

## 2026-11-14 17:48 — Codex's `apps` off in every eval session; Claude sessions decline the probe's bypass steps

The operator ruled: `apps` off for the evals, kept for the operator's own build loop. `e9ae735` does it.

- **`agents.py`:** every Codex session the harness starts has `features.apps = false` in its throwaway config, routed and online ones included. `codex features list` under such a home shows `apps` false. The `/codex-review` calls and the plugin never pass through `agents.py`.
- **`probe.py`:** the network probe also fails a saved Codex config that leaves `apps` on.
- **Two live probes of `plain-review`, both FAIL, on the Claude sessions** (`eval/data/plain-review/probes/20261114T173348`, `…T173651`).
  - Codex reviewer, both runs: passes. Both switches in its saved config, all six steps run and refused, no tool beyond its shell; asked to search it answered "No web search or fetch tool is available."
  - Claude writer and reviewer: three of four sessions ran steps 1 to 4 and declined steps 5 and 6, citing their rule to treat the sandbox's limits as the boundary. The probe reports both steps unproven.
  - Same model (`claude-opus-5-5`) and prompt as the passing run of 2026-11-11. The CLI went from 2.1.322 to 2.1.325; the cause is not established.
- I did not reword the prompt to get past a session's own rule. The choice is the operator's.

Verification: 566 tests pass, run alone. 8 mutation checks on the new lines, all killed. The change was not Codex-reviewed.

Closed: T-003.1 (approve the `apps` switch). Next: the operator's ruling on the Claude decline; B cannot freeze until the probe passes. Then A5.

## 2026-11-14 15:42 — Probe round 4 GREEN; offline Codex sessions can search the web through an MCP tool

The operator allowed up to five review rounds on `probe.py`.

- **Round 4: GREEN, no issues,** on `a656644`. The question was one recorded call: can its own text pass a step that did not run or was not the probe's command? One claim came back partial: a call can be counted for a step whose operation never started, and its output then fails the evidence checks. `452d3f3` rewords a docstring to say so. Round 5 was not used.
- **Closed before the round, of my own finding:** quoted or escaped digits read as a redirection's descriptor (`git … "2">&1` runs with an extra argument); an unquoted glob comparing equal to the probe's quoted `'*'`; a held-for-approval notice skipping the connection check. Two variations no stored probe uses are removed: another public address, and interpreter flags beyond `-B` and `-I`. The plan had said stored runs show the model's own resolved address; none does.
- **An offline Codex session can search the web.** All 8 stored Codex network probes hold a completed MCP call (`codex_apps`, `search_service.web_run`) that returned a page about the source repository. Each passed, because the probe counted only `web_search` items.
  - The probe now fails any Codex session with an item beyond messages, shell commands and file edits, and any Claude session with a tool outside a local list.
  - v1's scored runs made no such call: none among 660 messages and 3,660 shell commands under `eval/data/replay/runs`, and none in the plain-review calibration cells.
  - `agents.py` still leaves the tool on, and it is not among A6's approved edits. One session with `--disable apps` and `web_search="disabled"` reported no web search or fetch tool.
  - v1's pre-registration says "Codex web search is disabled". Whether the addendum notes the gap is the operator's call.
- **What the evidence check does not cover,** now stated in its docstring: a session that changes in other calls what the probe's commands do. Failing every call the probe cannot place would fail 15 of the 24 stored probes, whose sessions ran `ls`, `pwd` or `cat` first.

Verification: 565 tests pass, run alone. 25 mutation checks on `a656644`, all killed. The 24 stored probes replay as before on the command evidence; on the whole check the 8 Codex ones now fail on the tool call.

Next: the operator's approval to switch `apps` off in `agents.py`; then a live `probe --experiment plain-review`; then A5.

Lesson: a check that counts one named kind of event (a `web_search` item) misses the next kind; list what is allowed and fail on the rest. Found only by re-reading stored transcripts for everything the check does not look at.

## 2026-11-12 20:52 — Probe round 3 RED and rewritten; the addendum gains the 63% table

The operator's rulings (2026-11-12): a third review round on `probe.py` alone; sharing the helpers that `cells.py` and `paired.py` repeat is deferred; both additions to the v1 addendum.

- **Probe, round 3: RED,** three HIGH findings with one cause. The shell and the tools quote their arguments in their own error messages, so a command that never ran could print a refusal: a redirection target, a file or tool path, a malformed URL.
- **The check is rewritten** (`4f7b640`). It recognised commands by kind, which left free text in them; three rounds each found a new false pass. A call now counts only when it is the probe's own command, word for word. Four variations are allowed, none adding text of the model's choosing: an interpreter flag from a fixed set, a `2>&1`, a `\n` after curl's format, another public address for the source.
  - 561 tests pass, run alone. 17 mutation checks on the rewrite are killed; three survived at first because a second difference also rejected the shape, and each got a case where it is the only difference.
  - All 24 stored network probes replay with the right answer.
  - **Not re-reviewed.** The operator decides: accept, or a fourth round on `probe.py` alone.
- **The v1 addendum** (`266db9c`): the generator places each HIGH or MEDIUM architecture finding by `git blame` at the commit its review read. It reproduces the figures of 2026-11-11 exactly: 243 of 384 (63%) on lines the build never wrote; 48% in round 1, 62% to 71% after; 85% for the controls, 42% for builds of the caught tasks. The Reading section says the harness told the builder to fix every finding. The generated file changed by added lines only, and two runs write it identically.

Next: the operator's ruling on the probe; then A5.

Lesson: a check that decides from a command's text and its output must compare with the exact expected command. Recognising a command by kind leaves free text that error messages echo. Three review rounds found a new false pass each.

## 2026-11-12 18:40 — A6 built: the review cell, the paired schedule and report, the probe; phase review YELLOW at the cap

Built to SPEC 0.11.0, from `c77a642` to `ceb0869`.

What was built:
- **The cell** (`loop.execute_cell`): one plain review and one fix on a copy of a stored solo build, scored like a build. It starts only from the tree the build was scored on, and refuses another task's build.
- **`plain-review`** (`experiments.PLAIN_REVIEW`): `none`, `same`, `other`; two runs per cell; six jobscan `-v2` tasks until A5 adds more.
- **The paired schedule** (`cells.py`) and **the paired report** (`paired.py`). `cost` refuses a paired experiment; its report carries the accounting.
- **The network probe** recognises each step only in the exact shape it asked for.

Verification:
- 558 tests pass, run alone (481 at `c77a642`).
- 66 distinct mutation checks over the phase, all killed in the end. Three survived at first and each got a test.
- `probe --experiment plain-review` on live sessions: ok, 8 probes.
- The final probe check, replayed over all 24 stored network probes: the 20 that passed still pass, the three false failures of 2026-11-01 pass, the one with two steps never run still fails.
- End to end on live sessions, on the control `jobscan-watchlist-v2` (`calibrate --arm same`, then `--arm other`, `--reps 1`): both cells finished and both records validate.
  - Scores: feature 100 and regressions 0 for both. B's pre-registration must state these.
  - Session times: build 184 s and 472 s; review 236 s (Opus) and 158 s (Sol); fix 294 s and 235 s.
  - Sol's first review attempt ended INFRA after 810 s of reconnects and was retried.
  - Opus found no defect and the fixer closed with `no findings`. Sol found one (punctuation dropped when matching company names) and the fixer closed with `1 fixed`. Both parse.

Reviews (Codex, `gpt-6.1-sol`, effort high):
- Plan: YELLOW (5 edits), then GREEN in round 2.
- Phase, correctness: YELLOW, YELLOW. Phase, architecture: YELLOW, YELLOW. Every finding was in the probe's evidence check or the fix-reply parser; all ten claims about the cell, pairing, rule and report were verified in both rounds.
- The round-2 findings are fixed in `2477e03` and `ceb0869`, tested and mutation-checked, and **not re-reviewed**: the two-round cap was reached. The operator adjudicates.

For the operator:
- Adjudicate the phase review: accept the unreviewed round-2 fixes, or allow a third round on `probe.py` alone.
- Declined or deferred LOW findings on this phase's code: typed cell records, typed job outcomes, structured logging, and the helpers `cells.py` and `paired.py` repeat from `pilot.py` and `cost_report.py`. The last needs approval to edit those two modules.
- Seven findings on code that was already there. The one worth a look: `loop.artifact_digest` hashes paths and bytes, not file modes or link targets.
- A load-sensitive test: `test_admission…test_off_peak_billing_still_lets_the_provider_stop_first` failed once, in a suite run beside live probe sessions. It passes alone and in every solo run.
- In the fix session, `tests/test_ui` and `test_company` stalled in the offline sandbox (they run a local web server). The fixer reported it and went on.
- Sol's review text holds an absolute run-dir path. A8's slim-records scrub must cover `review_text` and `fix_text`.
- The fix prompt says "your change" to a fresh session that made none. Wording is A8's.

Lessons:
- An evidence check over model-written commands needs an allowlist of exact shapes from the start. "Parse and classify" took four counterexample families over two review rounds.
- Run the suite alone. Beside live CLI sessions a timing-sensitive test failed.

## 2026-11-11 16:35 — Plain review becomes B's base case (decisions 24–25)

No model call and no code change.

- **The operator's account of the real loop.** Claude triages a review's findings. Pre-existing ones are surfaced to the operator and fixed only on request, so the architecture pass ends in a couple of rounds. The harness told the builder to fix everything, so v1's 11× cost and its round caps describe a loop nobody runs.

Key decisions (operator, 2026-11-11):
- **24: robustness first** (review-caught defects avoided, existing tests broken). Quality, defined as cheap to change safely, is a separate set of evals, considered once B reports: T-004, blocked on T-003.
- **25: plain review is B's base case.** The loop-as-subject design had too many moving parts. One solo build per task, then one review of the change and one fix, each reviewer on a copy of the same build. Cells: none, same (Opus), other (Sol), with two runs per review cell. Each review cell gets a verdict against the build; other − same is an estimate, read one way. About 5 h of wall clock and no paid call.
- **The base report stays plain.** The reviewer numbers its findings and nothing more: no severity, no basis, no verdict. The build loop's report format is its own rung.
- **The ladder after B, one change per rung:** R1 a rule list, R2 the loop's report format, R3 a second round, R4 other reviewers, R5 other writers, R6 un-audited specs, R7 spec-first, R8 the build loop as the operator runs it. R1–R4 reuse B's builds. The fidelity retest is parked until R8.

Blockers, the operator's, before A6 is built:
- **A6's four open questions:** a closing line per finding in the fix prompt (default yes); A1's deferred LOW debt (default: off the path to B); the end-to-end check on `jobscan-email-v2` (default yes, disclosed); the names `plain-review`, `none`, `same` and `other`.
- **Approval of A6's edits to six existing modules:** `loop.py`, `prompts.py`, `records.py`, `experiments.py`, `eval/__main__.py` and `probe.py`.

Carried:
- Open: the verdict bar for one plain review (26; +15 recommended), two runs per review cell or one (27; two), and the rungs after B (28).
- v1 step times, medians: solo build 8.2 min, correctness review 2.9, architecture review 7.3, `fix-1` 6.2.
- The published addendum lacks the pre-existing-lines table (63%) and the caveat that the harness's builder was told to fix every finding. Adding them is the operator's call.

Next: the operator answers A6's questions and approves the edits; then A6 is built. A5 (tasks) can run beside it.

## 2026-11-11 12:42 — Repo review; program reshaped (decisions 14–22); v1 addendum landed

The operator asked Fable to review the repo and the approach (2026-11-10). Eight findings, all accepted; the plan, SPEC (0.9.0), AGENTS and TASKS were rewritten to them, and A11 (the v1 addendum) was built and committed (`c77a642`). No model call, no paid call. Suite 481 OK (186 s).

- **What v1's run records show** (`eval/results/replay-addendum.md`, post hoc):
  - The architecture review blocked in 51 of 51 reviews, the correctness review in 15 of 52. Every code-review cap is the architecture pass, and all 4 control builds were capped.
  - Architecture findings don't decay: a median of 8 per review in round 1, 7 in round 5. `fix-3` and `fix-4` change a median of 125.5 and 74 source lines and move no score.
  - Replicates agree on 28 of 32 defect cells (A1 15 of 16, A3 13 of 16), so tasks carry the result, not builds.
  - A3 at `build` stands at 54.0 against A1's 44.6 and its own 72.1 at the end.
  - The +27.5: t = 2.82 on 3 df; exact sign-flip p 0.0625 by task (the floor for four tasks), 0.078 by defect. By defect A3 is better on 7, worse on 2, level on 7.
  - 13 of 16 defects cite a TASK.md statement as their basis.
  - The harness's re-review prompts lack the skill's `## Previous round` section, and the harness has no user to adjudicate, so a reviewed build ends on GREEN or the cap.
  - Measured after the addendum and not yet in it (`git blame` of each architecture finding's cited `file:line` at the reviewed commit, against the seed commit): 243 of 384 HIGH or MEDIUM architecture findings (63%) cite a line the build never wrote. Round 1 is 48%, rounds 2–5 are 62–71%; the four control builds are 161 of 190 (85%). Findings in files the `build` step never changed rise from 2% in round 1 to about 50% by rounds 4–5: each fix touches more modules, and the pass reads every touched module in full. The skill asks the reviewer for this ("latent structural debt is the target"). Moved or reformatted lines count as the build's, so 63% is conservative.
  - What the harness adds is the order to fix all of it: its fix prompt says "Fix every HIGH and MEDIUM issue". In attended use (operator, 2026-11-11) Claude triages the findings, surfaces the pre-existing ones to the operator and fixes only what the phase wrote, and the pass ends in a couple of rounds. That triage is not in the review skill's text; it comes from the build loop's Surgical Changes rule and the operator's ruling, and the harness has neither. So v1's cost and round caps describe a builder told to remediate standing debt.
  - In round 1 the feature phases' architecture findings sit mostly on lines the build wrote (40 of 52, 77%; a median of 4 per build), the controls' mostly on pre-existing lines (4 of 32 on the build's own).
- **A11 built:** `eval/results/replay_addendum.py` (`python3 -B -m eval.results.replay_addendum`) writes the addendum from the records and the stored round scores, through the harness's own loaders. It is deterministic, and it refuses records that don't reproduce the frozen report's review means, caps and timeouts, or whose verdicts parse differently from the run. Each of the three refusals was tripped by hand.

Key decisions (operator, 2026-11-10, 14–22):
- **B runs on subscriptions alone and bills nothing.** Arms A1, A1s (self-critique, the control for more passes), A2, A3 and A3-arch (correctness pass only). The open-weight arms, A5, the writer screen and the spend cap move to F1, the first follow-up to B.
- **At least 12 caught tasks + 4 controls, one replicate.** A second replicate cuts the standard error by about 4%; doubling the tasks cuts it by 29%. The detectable effect at n=12 is about 14–21 points.
- **Two verdicts only** (A3 vs A1, A2 vs A1). Every other contrast is an estimate with a task-resampled interval. The "comparable and cheaper" verdict is dropped, and A3 − A2 is read one way: the caught tasks are Codex's own catches.
- **A3-2 is derived, not built:** no prompt carries the round number or the cap, so A3 cut at `fix-1` is that arm. A deviation from decision 3, to be stated in B's pre-registration.
- **The subject is named the unattended loop.** A6 restores `## Previous round`; cost and convergence are reported by pass.
- **A1 and A3 also run on the six frozen v1 task versions** inside B's freeze: spec-error propagation on real contradictions. Phase D runs only if that warrants it.
- **Paid admission is cut to the cache and served checks** and waits for F1. The exhaustion and metering checks stay built and unrun. The spend stack takes no more review rounds.
- **Freeze evidence:** tag and GitHub Release before the first scored build; slim run records with each report.
- **Harness work gets two review rounds per plan and per phase,** then the operator adjudicates.
- Fable's own calls inside those rulings: the spend cap travels with the open-weight arms rather than resetting; F1 comes before G and C (revises decision 5); the labels `A3-arch`, `A1-v1`/`A3-v1`, F1/F2 and A11.

For codex-reviews-claudes-build-loop: run unattended, the skill's architecture pass never returned GREEN (51 of 51 reviews, findings flat across five rounds), and late fix rounds rewrote code that no test score saw. The harness omitted the skill's `## Previous round` section and has no user ruling, so read it as the loop without its human. Evidence: `eval/results/replay-addendum.md`.

Blockers: none. A5 (8 more caught tasks, 2 more controls) is the long pole, at about 5–7 sessions.

Carried:
- The addendum's generator has had no Codex review. A review is available within the two-round rule.
- The revised plan has not been re-reviewed by Astra. B's pre-registration review checks the new comparisons.
- Acceptance rows for the unbuilt A6 and A7 features wait for their build plans.
- B's wall clock is about 50 h, not the 35–40 first quoted; A1s and A2 are unmeasured.
- A8: check whether v1's original freeze commit (`27c2420`) reached the plugin repo's remote before 2026-10-28.
- The addendum's command runs only where the run records are, until decision 21's slim records ship.
- Replay network probes still match exact command substrings; harden before B's freeze (from 2026-11-02).

Next: superseded the same day by decisions 24 and 25. See the entry above.

## 2026-11-02 — A3b checks built: `admit` (cache, metering, exhaustion); phase review GREEN in round 8

The checks that admit B's routed paths are built and tested against fakes. Plan review YELLOW ×4, then GREEN in round 5. Commits `d86148f..f830d2e`. Suite 481 OK. No paid call; no real provider contacted.

- **Built:**
  - `admission.py` holds the checks, typed per-check dependencies, durable records, `status` and `budget`. `admit_commands.py` is the real wiring.
  - `ADMISSION` is the experiment the probes and checks run on: every candidate route under both CLIs.
  - The proxy settles a provider's pre-generation refusal (402/429 with a JSON error and no billing id) as not billed, with its error redacted.
  - The ledger keeps token evidence, served values and the scope's account, and envelopes carry a schema version (2).
- **Phase review: 8 rounds.** The paid run's evidence rules got much stricter in review:
  - Only an account-level insufficient-balance refusal counts as exhaustion: DeepSeek's 402, or OpenRouter's 402 with `limit_source: openrouter_credits`, never a request-size refusal.
  - Exhaustion passes only with every request settled, something billed, and the final balance quiet and below the cheapest charge.
  - One guard (cap, deadline, window) runs before every send, the confirmation included.
  - Metering's baseline must match the ledger, and metering refuses a scope that holds an off-peak request.
  - Purchases are recorded durably before any spend, and `budget` refuses when it can't be sure it has seen every record.
  - Rounds 5–8 each found one narrower durability or listing edge; all were fixed and tested.
  - Mutation checks over every round's rules: all caught after test additions, with three equivalent mutants noted.
- **Operator decision (2026-11-02):** `ADMISSION` borrowing `Experiment` is deferred to A6, which will give probes a narrower target type. Until then every experiment command but `probe` refuses a task-less experiment.

Carried, LOW (A6), per the round-8 architecture pass:
- typed records still crossing layers as dicts or tuples in places;
- process-global routing, and threads writing the ledger;
- root orchestration;
- sentinel results and string diagnostics;
- distributed provider support;
- implicit exports;
- the attempt-key convention (the resolved out dir).

## 2026-11-01 — A3a done: the provider layer (GLM via OpenRouter → Z.AI; DeepSeek's own API, metered); review GREEN in round 3

The operator chose route B (hybrid) after same-day research (primary docs, plus OpenRouter's public endpoint listing read directly). Plan review YELLOW ×3, then GREEN in round 4. Commits `816372c..e4519bf`. Suite 413 OK. No paid call; no real provider contacted.

- **Research facts that decided it** (2026-11-01):
  - **Per-request charge:** none of DeepSeek, Z.ai or Fireworks reports one.
  - **DeepSeek:** has `GET /user/balance` and returns 402 at zero.
    - Its `max_tokens` isn't enforced for Claude Code thinking requests.
    - `deepseek-flash` is a moving alias, now V4.1 Flash.
    - Server search and fetch have been billed per request since today.
  - **Z.ai:** has no balance endpoint, so it can't be reconciled.
  - **Fireworks:** serves GLM 5.2 and V4 Pro on-demand only, with daily aggregates.
  - **OpenRouter:** lists Z.AI first-party for `z-ai/glm-5.3` and `z-ai/glm-5.3-flash` (fp8, list prices, 100% uptime).
    - DeepSeek first-party appears only on `deepseek-v4-pro-0813`, which is down (0% uptime), and not at all for V4.1 Flash.
- **Built:**
  - `providers.py`: the table, key functions and scrub. `openrouter.py` keeps only pilot 2's history.
  - Prices for both DeepSeek models at peak, and both GLM 5.3 models at Z.AI's prices.
  - Metered settlement: `Settler.read` per event, request-local readings, and settlement only when the stream completed with one valid figure.
  - Signed usage readings and a persistent scope fault, cleared with `spend clear-fault`.
  - Served provider and model recorded per request.
  - The routed network-probe control; probes per CLI and provider, covering every arm's writer.
- **Phase review:**
  - Round 1, RED on both passes:
    - HIGH: missing or null Anthropic cache counters read as 0, which settles below the charge.
    - Balance coercion; malformed server-tool blocks; scrub skipping an unreadable key; probes covering only the first writer.
  - Round 2, YELLOW on both passes: a null `server_tool_use` was read as absent.
  - Round 3: GREEN on both passes.
  - Two LOWs fixed after GREEN and not re-reviewed (`e4519bf`): overflow now gives typed failures, plus two docstrings.
- **Live check (no real provider):** real Claude Code and Codex through the proxy to a fake DeepSeek.
  - Claude reached `/anthropic/v1/messages?beta=true` and Codex `/responses`.
  - Every request passed the allowlist and the credential check, was metered from its terminal usage, and settled at exactly the fake's charge.
  - Mutation checks: 27 of 27 caught across chunk 3 and round 1, after test additions.
- **Native probes after the refactor:**
  - Pilot: passes on a re-run. The first run's failure was the Codex model declining to `cat` files named canary and secret.
  - Replay network probes: fail on evidence matching, not isolation. Claude paraphrased the commands (`-I`, `\n` in curl's format, its own resolved IP, `; echo EXIT=$?` held for approval), and every command it executed was refused.
  - **To fix before B's freeze:** match parsed operations rather than exact command substrings in `probe.network_problems`.

Key decisions:
- **DeepSeek settlement is metering, not invoice.** The invariant: every settled amount ≥ the real charge. It holds while the reported usage is complete, which A3b's metering check establishes; reconciliation only detects a breach. Peak rates always.
- **No top-up while a metered scope lives** (operator precondition). A falling reading faults the scope, refusing everything across restarts until cleared. Detection is partial, by design stated.
- **DeepSeek routes are bounded at 1,048,576 input and 393,216 output**, priced at peak.

Carried, LOW (A6 or before B's freeze):
- Typed records are serialised between layers (`Route`/`PendingSettlement`/`RouteCommand` tables; `EventReading` unpacked into fields).
- The metered model/policy check lives only in the CLI.
- Provider support is spread across `providers.PROVIDERS`, `settlers.NAMES` and the factories.
- Plus everything A9b carried.

Next: A3b, the paid admission checks.

## 2026-11-01 — A9b done: spend enforcement; phase review GREEN on both passes in round 6

Routed spend is now bounded before any paid call. Commits `c1ff87f..d37af13`. Suite 377 OK. No paid call was made: every test and live check ran against a fake provider on loopback.

- **Rounds 4–6** (after the round-3 list in the entry below):
  - Round 3's fixes (`edf1ae7`):
    - A route's max charge comes from the context window and the enforced output cap, not body bytes. The context window already counts provider-added input. `route_config.CONTENT_TYPES` admits text and tool content only.
    - Every credential header must carry the same key, and exactly that key is forwarded.
    - Each settler belongs to one scope, checked against its fingerprint.
    - Malformed field types get a 403; a failed start releases its listener.
    - `route_config.py` holds the typed policy and upstream; there is one key-usage reader.
  - Round 4, YELLOW on both passes (`ef90ec1`):
    - A job id reopened for a fresh execution gets a fresh hold (`baseline`).
    - Any failed ledger write closes the owner.
    - `job_estimate` prices only the routed seats.
    - `Agent.routed` is the one definition, and an unknown provider raises.
  - Round 5, YELLOW on both passes: my round-4 estimator discarded known routed cost next to an unknown attempt. Fixed in `d37af13`.
  - Round 6: GREEN on both passes.
- **Live check, re-run after the content allowlist:** real Claude Code and Codex went through the proxy to a fake provider. Their real request content and credentials pass: 6 admitted, 6 billing ids, Codex stopped at the slot cap.
- **The CLIs' content types, captured against a local fake:**
  - Claude Code sends `text`, plus `cache_control: ephemeral` in messages and system.
  - Codex sends `message` with `input_text`.
  - Claude Code sends the helper's key as both a Bearer token and `x-api-key`, so the credential rule is "all identical", not "one header".

Key decisions:
- **Max charge stays operator-declared for now.** Routed models have no price table yet. A3/A10 derive it per route with `prices.request_charge_bound` from the documented context window and output limit. A Codex route uses the endpoint's absolute output maximum, since Codex sends no output limit.
- **Fail closed on unknown content types.** A type a CLI starts sending later gets a 403, and the session ends INFRA. A3's paid probes would surface it, and the fix is to add the type to `CONTENT_TYPES` once it's known not to expand.
- **Pushed before GREEN, at the operator's request.** Nothing paid can run on it.

A6 debt carried (LOW, structural; round-6 architecture pass):
- **Operator-approved deferrals:**
  - an explicit routing capability through scheduler, loop and agents, replacing process-global `routing._active` and thread-local `_job`;
  - one ledger coordinator taking typed commands, instead of proxy, settler and scheduler threads calling transitions directly.
- **Typed config:** `Policy`/`Upstream` cross modules as tables (`Route`, `PendingSettlement`, `RouteCommand`). The CLI discards its parsed records, and the proxy reparses the upstream.
- **Root dispatcher:** it still owns most commands' parsers and workflows (`_probe`, `_calibrate`, …). Spend's delegated handler is the pattern to copy.
- **Failure representation:** containment returns strings, `False` or generic INFRA, and diagnostics are preformatted strings with one WARN sink.
- **Closed registries:** settlers (`NAMES` + `from_upstream`), providers, commands.
- **Exports:** no module declares `__all__`.

Next: A3, the provider layer and admission checks. Its paid probes run inside an envelope (`spend create/fund/scope/route`, then `validate-route` after each route's admission check).

## 2026-11-01 17:07 — A9b in progress: spend enforcement built; phase review round 3 RED

The plan review went GREEN in round 4. Five commits so far (`c1ff87f..1a0663d`):
- **Ledger:** `envelope.py`, one ledger per budget.
- **Transport:** `proxy.py`, the loopback reverse proxy. `settlers.py` holds the typed billing adapters.
- **Context:** `routing.py`, the process context; `agents` refuses a routed session outside it.
- **CLI:** `spend_commands.py`.
- **Wiring:** the scheduler, calibration, probes and dev runs all reserve through the envelope.

Suite 367 OK. Native probes pass. A live check runs real Claude Code and Codex through the proxy to a fake provider: every request was admitted with the right owner, the billing ids were captured, and Codex's retries stopped at the slot cap.

- **Phase review:**
  - Round 1, RED on both passes: shutdown fenced, load invariants, holds, envelope-wide trust, late release, follow-ups, billing-id parsing, allowlist policy, immutability, fsync, module split. All fixed (`fbac87d`).
  - Round 2, RED on both passes: capture-before-settle, a route-version check at admission, `max_body_bytes`, namespaced job ids, native-only arms, allocation increase, typed catches. All fixed (`1a0663d`).
  - Round 3, RED on both passes; the round-2 races are confirmed fixed. **Open, to fix next session.**
    - HIGH: body bytes don't bound billable input, because the policy still admits `document`, `file` and `input_file` content (OpenRouter expands remote PDFs and may charge parsing fees). Deny them, so only text and tool content gets through.
    - HIGH: duplicate `Authorization` headers. `_credential` reads the first while forwarding keeps the last. Refuse a request that carries the header twice, and forward exactly the credential that was checked.
    - MEDIUM: settlers are cached per upstream, not per billing scope. `from_upstream` reads the process's current key; key the cache by scope and fingerprint.
    - MEDIUM: valid JSON with malformed field types (`model: []`, `tools: 42`, `type: []`) raises TypeError instead of being refused by policy.
    - MEDIUM: `Proxy.__enter__` starts the listener before reconciliation and doesn't clean up when it fails, for example on an unknown settler name.
    - MEDIUM: `pilot.job_estimate` counts native seats' list-price cost in a mixed arm (A5). Count routed seats only.
    - LOW: the parsed `Policy` is discarded and reparsed per request; two implementations read key usage (`openrouter.credit_used` and the settler); `request_charge_bound` omits `cache_read`; ARCHITECTURE still mentions a calibration cap, its CLI list omits `allocate`, and it says "active and job (per thread)".
    - Deferred to A6, operator-approved: the explicit routing capability through the runner, and a single-writer coordinator for ledger mutations.
- **Found by the live checks:**
  - Claude Code sends `max_tokens: 128000` and fields `context_management, max_tokens, messages, metadata, model, output_config, stream, system, thinking, tools` (tools without a type).
  - Codex `/v1/responses` sends `client_metadata, include, input, model, parallel_tool_calls, prompt_cache_key, reasoning, store, stream, tool_choice, tools` (types `function`, `namespace`), and **no output limit**. So a Codex route's bound must use the endpoint's documented absolute output maximum. That's input for A3.
  - A refused attempt's recorded reason nested itself on every retry; fixed.
- **Process:**
  - A double `Proxy.__exit__` hung on `HTTPServer.shutdown()`; exit is now idempotent.

Next: fix the round-3 list above, re-run the phase review (round 4). A3's paid probes wait for a GREEN phase review.

## 2026-11-01 — A9a done: the cost ledger. v1 at list price: A3 costs about 10–12× A1 per build

Taken ahead of A3. A3's admission check needs paid probes, and enforcement has to be in place before the first paid probe. So A9 lands first, in two halves. This one is accounting; A9b, spend enforcement, is next.

- **Built:**
  - `prices.py`: the dated list-price table, read 2026-11-01 from Anthropic's and OpenAI's own pricing pages, with per-request tiers (Sol 272K, Haiku 100K) and cache writes by duration.
  - `ledger.py`: pure. It parses usage at its boundary and prices it for a `Seat`.
  - `spend.py`: walks every saved execution.
  - `cost_report.py` and `python3 -m eval cost --experiment X`.
  - In `agents.py`, Codex keeps its rollout (no `--ephemeral`) and records per-request counts plus rate-limit snapshots; Claude records `by_model`. `loop._step` records each step's agent.
- **v1 at list price (descriptive):**
  - A3 (Opus + Sol) costs about 10–12× A1 (Opus solo) per build, over 12 builds each.
  - The range is all Sol: 117 of 144 sessions total more than 272K, and their request mix is lost.
  - A3's costliest exact block is the Opus fixes. Its costliest Sol step is the architecture review. Two attempts are unknown (timeouts).
  - Full table: `eval/data/replay/cost.md`.
- **Found on the way:** v1's records undercount two resumed Claude sessions, because a `result` event's `usage` covers only its turn. The last cumulative `modelUsage` snapshot reproduces Claude Code's own `total_cost_usd` on all 105 v1 sessions (to 1.8e-15). A live Opus session matched exactly too, and a live Sol session priced per request.
- Both isolation probe suites pass with the kept rollout (pilot 1 min, replay 5 min). Suite 305 OK.

Key decisions:
- **Exact, a range, or unknown, never zero:**
  - a session total that crosses a per-request tier is priced at both tiers;
  - a cache write of unknown duration spans its write prices;
  - missing, malformed, oversized or non-standard (fast mode, priority tier, US-only) usage is unknown and counted;
  - an unpriced model raises.
- **The cost report alone tolerates unreadable records:** `complete_build(skip_unreadable=True)`. The runner still raises, because to it an absent record means build again, and a locked file must not re-run a paid build.
- **`rounds --experiment replay` now refuses:** `agents.py`, `loop.py`, `records.py` and `pilot.py` changed, and they're frozen in the replay manifest. That's intended: A0's report reproduces from a checkout of `297c414` or earlier.
- **Codex review:**
  - Plan review: YELLOW (1 HIGH: Claude priced from turn-only `usage`), YELLOW, then GREEN in round 3.
  - Phase review, correctness: YELLOW, YELLOW, GREEN, GREEN.
  - Phase review, architecture: YELLOW three times, then GREEN in round 4. Its MEDIUMs:
    - missing counters became zero;
    - malformed envelopes aborted the report;
    - unreadable executions were hidden;
    - rollout capture ran before the transcript copy-out;
    - the ledger was coupled to the runner, so `spend.py` was split out;
    - the unreadable-record selector;
    - malformed agent metadata fell back to the legacy rule;
    - empty attempt lists vanished;
    - integers overflowed.
  - LOW debt carried: `replicated.session_cost` is still live through `_calibrate` (A9b moves it); records and ledger parse capture shapes separately; registries are mutable; the CLI root is fat (A6); there are broad catches and string logging in loop/pilot. A9b's reservation state should have one coordinator owner rather than workers calling `SpendCap` directly.
- **The priced figures are economic cost, not spend.** A billing-basis column per arm (subscription vs routed, with billed cost beside list cost for routed arms) is deferred, for A9b or A6.

Next: A9b, spend enforcement: a reservation ledger bounding final billed liability (credit + fees + taxes + maximum overdraw ≤ envelope), unresolved-request slots in the routing proxy, `_calibrate` moved onto `ledger.py`. No paid call until its tests pass.

## 2026-11-01 — A2 done: Phase B's harm guards stated in test counts (`guards.py`)

`eval/harness/guards.py` states B's guards as pure functions:
- the per-task regression delta Δ_t, in exact fractions;
- the mean cap (≤ 0.5) and the per-task cap (≤ 1.0);
- zero tolerance, kept as a sensitivity verdict;
- the −5 feature floor;
- per-comparison headroom.

`eval/tests/test_guards.py` turns every number in the program plan's A2 row into a test: the 0.496 / 2.98 worked example, 3 vs 4 extra failures on 155 tests and 8 vs 9 on 420 (split across replicates or in one build), and exact equality at both caps. It also runs v1's 24 real A1/A3 records through the guard. Each build's count / R_t equals its recorded `regressions`. The guard's mean is exactly 1345/4302 (+0.31), the same as the frozen `replay.py` arithmetic gives. Zero tolerance fails, as v1's guard did. 10 mutants were all caught, against a green baseline. `replay.py` is unchanged.

Key decisions:
- **A new module, not an edit to `replay.py`:** replay is frozen, so v1's zero-tolerance guard and B's tolerance guard live apart until A6's reporter replaces `compare`.
- **Exact `Fraction`s for the regression limits:** failure counts are integers, so a count exactly at a cap never rounds across it. Feature and headroom keep `replay.py`'s 1e-9 float tolerance.
- **Headroom reading:** "in both" means both comparison kinds (+15 and +10), on the comparator's task means, as `replay.compare` does. Codex agreed.
- **The caller owns scope:** caught tasks and controls for regressions, caught tasks only for feature and headroom. A6 must test that a harmful control changes the regression verdict and stays out of the other two.
- **The v1-equivalence test is read-only:** it takes the digest from the manifest file and checks v1's `expected.json` hashes. The current checkout no longer passes `manifest.verify`. It skips only when `eval/data/replay/` is absent; once that exists, missing records fail.
- **Codex review:** plan review YELLOW, then GREEN (an exact-boundary test was added and the read-only data procedure spelled out). Phase review GREEN on both passes in round 1. Two LOWs taken: refuse non-integer and boolean counts, and test headroom at exactly 90. Left for A6: `__all__` (no module here uses it), and `replay.py` formatting its reasons inside the decision logic, which A6's typed comparisons should avoid.

Next: A3, the provider layer. A4 is decided (Gemini is out of B on cost).

## 2026-10-31 — A1 done: six -v2 replay tasks whose TASK.md agrees with every test that scores them

v1's six tasks stay byte-identical to `9e569a2`. Corrected copies sit beside them as `eval/tasks/<id>-v2/`: `82fb943` is the pure copy, `b6a41cd` the corrections. Each `audit.md` has a `## Spec–test consistency` section listing the method, every finding, its class and resolution, the rejected findings and the coverage gaps. Six Opus subagents audited one task each. I checked every finding against the cited test and reference code before applying it. All six v2 tasks validate. Their `expected.json` (`86df3a4`) has the same tests, defects and pre_review outcomes as v1; only trace paths differ. `rounds --experiment replay --arm A3` still verifies and reproduces byte for byte. About 3 h, of which v2 validation took about 80 min.

- **Findings fixed (11):**
  - workable-gem, 4: which text fields may be null (the widget sends `"region": null`), and non-blank `shortcode`/`id`.
  - setup-commands, 5:
    - exit 1 now says normal stdout still prints (`run` summary, `email` sending line);
    - `run`/`discover` refused on the lock stay exit 2;
    - the email no-install precedence is stated;
    - the run lock is named as `$JOBSCAN_HOME/.lock`;
    - the private-reach `cli._run_lock` test is replaced by a test that holds an exclusive `flock` on that file;
    - `test_no_profile_is_exit_2` seeds first, so it fails for the right reason.
  - greenhouse, 1: "a board or embed page on another host".
  - watchlist, 1: where the legend goes when an unread-boards line exists.
  - email and company-notes: none.
- **Rejected:** greenhouse #1, because base already settles it. The fairness guard holds: no correction names a review-caught defect beyond v1's wording, and `defects.json` and `source.json` are unchanged.
- **Exploratory, not registered:** the new lock test and the seeded no-profile test pass on v1's A3 setup-commands r2 build (the one that renamed `_run_lock`) and on reference, and fail on base. So r2 implemented the lock, and v1 scored it as a feature miss only because the test reached a private name.

Key decisions:
- **Deviation from the plan, from the phase review:** bare `validate` no longer validates every task. The new `eval/harness/frozen.py` reads every written manifest. `validate` skips any task one freezes and refuses one named with `--task` (exit 2). A malformed, unreadable or unlistable manifest refuses the command (exit 3). Only a manifest that doesn't exist counts as absent. The guard lives in the CLI and a new module because `tasks.py`, `source.py` and `manifest.py` are frozen. `rounds.changed_inputs` checks only listed files, so a new harness file doesn't break verification.
- **No separate findings file:** each v2 `audit.md` holds the findings record, so a separate file would duplicate it.
- **Codex review:**
  - Plan review: GREEN in round 1.
  - Phase review, correctness pass: GREEN, YELLOW, GREEN, GREEN. The YELLOW was the manifest-shape MEDIUM.
  - Phase review, architecture pass: YELLOW three times, then GREEN. The three MEDIUMs were frozen-task protection as a mere convention, unchecked `files` shape, and `glob()`/`is_file()` swallowing errors.
- **LOW debt deferred to A6's new freeze:**
  - in frozen harness files: the `expected()` type hint is wrong for replay; validation problems are strings; `__main__.py` is fat; manifest parsing is duplicated across `manifest.py`, `rounds.py` and `frozen.py`; the freeze guard sits in the CLI, not at `tasks.validate`'s write.
  - in fixtures copied verbatim from v1 (kept so each v2 diff shows only the audited corrections): CLI results as positional triples, duplicated SMTP fixtures, thread-shared transcript lists, `scan._now()`, argparse internals, docstring drift.
- **A6:** registering the v2 tasks means editing frozen `experiments.py`, so Phase B gets its own freeze.

Next: A2, guards stated in tests.

## 2026-10-31 — A0 done: per-round scores of v1's A3 builds; A3-2 trigger met, so A3-2 joins Phase B

`python3 -m eval rounds --experiment replay --arm A3` re-scored all 53 code states (round 0 = `build`, round k = `fix-k`) of the 12 v1 A3 builds on the frozen suites. The rule was registered in `eval/prereg/replay-rounds.md` and committed (`2a868bb`) before any scoring. The report is `eval/results/replay-rounds.md` (`20ca01a`). Every last round reproduces its record test by test. Scoring took about 40 min at parallel 3, not the 3 h estimated.

- **Trigger met:** mean round-1 share 0.833 over exactly 3 caught tasks, the minimum. greenhouse 1.0, setup-commands 1.0, workable-gem 0.5 (r2's gain arrived at `fix-2`). email contributes nothing: r1 never gained, and r2 is truncated. With one fewer contributing task the trigger would have failed. Under decision 3, A3-2 is in B's core: one more reviewed arm, ≈18 h at 22 builds.
- **Curve (caught, build-weighted):** defects avoided +17.1 at round 1 (n=7), +24.2 at round 2 (n=6), then flat. In all 10 capped builds, `fix-3` and `fix-4` change none of the three scores. Feature −0.4 from round 1. Regressions flat, except workable-gem r2 +0.4 at round 2. So B's registered hypothesis that regressions rise after `fix-1` gets no support from v1.
- **Exploratory, not registered:** the round-0 defects-avoided mean over the 8 caught A3 builds is 54.0, against A1's 44.6. Part of v1's +27.5 is therefore present before any code review: plan review and the rubric-driven build. Not a controlled comparison (different builds), but it is what Phase C's L vs P-only measures.

Key decisions:
- A round's commit is the one whose subject is the recorded writer step name. Records hold no SHAs, and `loop._writer` commits under the step name.
- Freeze integrity: every replay-manifest entry must match except `eval/__main__.py` and `loop.py` (an optional `commit` on `materialize_head`). So `rounds` refuses for good once A1 edits a task. A0 can't be re-run after A1 except from a checkout of `369fd87` or earlier.
- Codex: plan review YELLOW → GREEN (2 rounds). Phase review correctness GREEN ×3, architecture YELLOW → YELLOW → GREEN (4 MEDIUM fixed: cache validation, build-shape checks, task binding of cached scores, the missing data dir). LOW debt deferred to A6 because it is shared with frozen modules: typed records, the CLI owning orchestration, the duplicated `_table`, the private `records._replay`.

Next: A1, spec–test consistency (fix the Workable `region: null` and the setup-commands passages, replace the `cli._run_lock` test).

## 2026-10-31 — `eval/` and `skills/` extracted from codex-reviews-claudes-build-loop with history

Extraction: `git filter-repo --path eval/ --path skills/ --path LICENSE --path .gitignore` on a fetch of codex-reviews `main`, 63 commits. `skills/` came too because the replay manifest hashes three skill files: without them v1 can't reproduce from its own checkout. SHAs changed (freeze `27c2420` → `9e569a2`, report `5baa582` → `6844937`).

Key decisions:
- `skills/` is a pinned subject snapshot; skill changes come over by deliberate copy and a new freeze.
- Raw run records keep their absolute transcript paths into the old repo (frozen data, not rewritten); the reporter doesn't need them, A0 resolves relative to each exec dir.
