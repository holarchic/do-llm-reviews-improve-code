# do-llm-reviews-improve-code — do LLM review loops improve code, and where?

**Phase:** building

## Rules

1. Public repo: names David as `David` / `@holarchic` only. Run the identity scan before any push.
2. No scored run without a frozen pre-registration. A freeze is tagged and released on GitHub before its first scored build.
3. No paid route before A9's spend bound passes its tests.
4. v1 artefacts (freeze `9e569a2`) are never edited.
5. Harness work gets two review rounds per plan and per phase; the operator adjudicates what is left.
6. Census rows from private repos are never published; only aggregate counts are tracked.
7. Tasks clone public source repos read-only; never write to a source repo from here.

## Run and test

Python 3, standard library only. Model runs need Claude Code and Codex CLI logged in; scoring, `validate` and `report` make none.

- Tests: `python3 -m unittest discover -s eval/tests -t .` (expect OK, ~6.5 min; run it alone, one admission test is load-sensitive)
- Reproduce v1: `python3 -m eval report --experiment replay`
- Harness commands: `python3 -m eval --help` and SPEC.md
- One unscored review cell: `python3 -m eval calibrate --experiment plain-review --arm same --task ID --reps 1` (or `--arm other`)
- v1 addendum: `python3 -B -m eval.results.replay_addendum`
- Identity scan: `git log --all --format='%an <%ae>%n%cn <%ce>' | sort -u`

## Where things are

- SPEC.md: what the harness must do. ARCHITECTURE.md: code layout and study design.
- TASKS.md: status and open work. NOTES.md: decisions; full entries in `archive/notes-2026.md`.
- `skills/`: the pinned subject under test, not this project's code.
- `eval/data/`: about 650M of run records and source mirrors; gitignored.
- Routed provider keys: 0600 files outside the repo, read at call time; there are no environment variables.
- Plans and private-repo census rows are not in this repository.
