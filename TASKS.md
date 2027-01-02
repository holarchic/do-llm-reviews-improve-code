## Status — 2027-01-01

The harness, the v1 replay and the plain-review cells (A6) are built, v1's verdict is no effect, and the tests run on GitHub for every pull request. In progress is Phase A: more tasks (A5), then the freeze (A8) and the plain-review run (B), which bills nothing. The freeze is blocked because the network probe passes for Codex but fails for Claude, whose sessions decline its two bypass steps, and that needs the operator's ruling.

## Tasks

### T-003 — Eval program: does a second model's review make AI-written code more robust? · P1
for: user · src: you · done: Phase B's report complete under its frozen prereg, committed here
- [ ] .1 A6: rule on Claude sessions declining the probe's bypass steps · ~10m
- [ ] .2 A5: tasks to 12 caught + 4 controls, a typed basis per defect · ~6 sessions
- [ ] .3 A8: calibrate, pre-register, tag + Release, freeze; then run B (~5 h) and its report · ~1 session

### T-004 — Decide on a quality eval: cheap to change safely · P3 · blocked: do-llm-reviews-improve-code:T-003
for: user · src: you · done: a written go or no-go with its measure, tasks and cost
- [ ] .1 Sketch it: a later real change on top of each build, scored on its tests and regressions · ~1h
