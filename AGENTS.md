Public repo: names David as `David` / `@holarchic` only. Run the identity scan below before any push. AGENTS, NOTES, TASKS and SPEC are in Git; plans and private-repo census rows stay out of it, so notes that mention a plan point to a file that is not here.
No scored run without a frozen pre-registration; no paid route before A9's spend bound passes its tests. v1 artefacts (freeze `9e569a2`) are never edited.
A freeze is tagged and released on GitHub before its first scored build. Harness work gets two review rounds per plan and per phase; the operator adjudicates what is left.

# do-llm-reviews-improve-code — do LLM review loops improve code, and where?

The question is what an LLM reviewer adds to an LLM builder's code: bugs avoided, design, or production-readiness. It also asks whether the answer depends on builder and reviewer strength, model family, and the method used (plain review, a rule list, spec-first, Spec Kit). The deliverable is a measured, pre-registered result and a write-up (GitHub + HN), not a tool.

**Phase:** building | **Harness:** L0

## Quick Reference

| Action | Command |
|--------|---------|
| Tests | `python3 -m unittest discover -s eval/tests -t .` (expect OK, ~6.5 min; run it alone, one admission test is load-sensitive) |
| Reproduce v1 | `python3 -m eval report --experiment replay` |
| Harness CLI | `python3 -m eval validate \| probe \| calibrate \| freeze \| run \| judge \| report \| rounds \| cost \| spend \| admit [--experiment NAME]` |
| Identity scan | `git log --all --format='%an <%ae>%n%cn <%ce>' \| sort -u` |
| Program status | Phase A: A6 built and reviewed; the network probe passes for Codex and fails for Claude, whose sessions decline its two bypass steps, which awaits the operator; A5 tasks to 12 caught + 4 controls; A8 freeze. B is plain review and bills nothing |
| Plain review (B) | `python3 -m eval run \| report --experiment plain-review` (paired: one build per task, then each review cell on it; needs the freeze). `calibrate --arm same \| other --task ID --reps 1` runs one unscored cell end to end |
| v1 addendum | `python3 -B -m eval.results.replay_addendum` (post hoc; writes `eval/results/replay-addendum.md`) |

## Environment

- Python 3, standard library only. Claude Code and Codex CLI logged in for model runs; scoring, `validate` and `report` make no model calls.
- `eval/data/` (≈650M of run records, source mirrors and reports) is gitignored.
- Routed provider keys live in 0600 files outside the repo, read at call time; there are no environment variables.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md). `skills/` is the pinned subject under test, not this project's code.

## Verification

```bash
python3 -m unittest discover -s eval/tests -t .
```

## Origin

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

## Seed design (from the 2026-10-23 discussion)

- **E1 — who reviews whom.** Weak and strong builders, each solo, self-reviewed, and reviewed by the weak and the strong model of the other family. Tier pairs are Fable↔Astra, Opus↔Sol, Sonnet↔Terra and Haiku↔Luna.
- **E2 — does the method matter.** The best pair from E1 under plain review, a rule list, spec-first plus rules (the build loop), and Spec Kit.
- **E3 — compute control.** A solo builder with the same budget, so that "review helps" can be told apart from "more tokens help".
- **Production-readiness, measured as separate properties, never one score:** survives hostile inputs; survives failure; cheap to change safely (the lead candidate); tests that catch regressions; matches its spec; mergeable as-is (calibrated judges); static hygiene (reported only).

The current program (the operator's decisions 24–25 of 2026-11-11, not Astra-reviewed) supersedes the seed's ordering and the loop-based design. It measures robustness first: review-caught defects avoided and existing tests broken. B is plain review: a solo build, one review of the change and one fix, with each reviewer (none, the same model, the other family) applied to a copy of the same build. Techniques, other reviewers and writers, and the build loop itself are later rungs of one change each. Quality is a separate set of evals (T-004).

## Prior work

The only direct competitor, arXiv 2607.21656, found Codex reviewing Claude *harmful* on LiveCodeBench.

## Boundaries

- Never push without the identity scan.
- Census rows from private repos are never published; only aggregate counts are tracked.
- Tasks clone public source repos read-only; never write to a source repo from here.

## Open questions

- Corpus widening beyond the current source repos: which ones?
