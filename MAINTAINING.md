# Maintaining token-economy-delegation

Plain-Python (standard library only) router and workers. `SKILL.md` is what the agent reads; `README.md` is the
public description. This file is for the person changing the code.

## Where to look first

- `route.py`: decides who should do a job and prints the command and fallback chain. Costs no model tokens.
- `run.py`: local Ollama. Discovery, ranking, running, verification, the escalate-on-failure cascade, ledger,
  bench, stats. Its section comments (`# ---- discovery`, `# ---- routing`, `# ---- verification`,
  `# ---- the cascade`) are the map.
- `codex_run.py`: read-only Codex task and audit, model tier from Codex's own list, usage-limit cool-down.
- `refs.py`: checks that every `path:line` a delegated reply cites really holds that text.
- `detached.py`: long runs outside the agent session (`start`, `status`, `watch`, `stop`, `tail`).
- `ollama_review.py`, `codex_audit.py`: small helpers; `codex_audit.py` is only kept for old prompts.
- `test_route.py`: the only tests.
- Local state, outside the repo: `~/.token-economy/` (`ledger.jsonl`, `models.json`, `codex.json`) and
  `<project>/.runs/` for detached runs.

## Run the gate

From this folder, in order:

1. `python -m unittest test_route` (about 1 second, 3 tests; run here, passes). `python -m pytest -q test_route.py`
   does the same.
2. `pwsh -File S:\ai\skills\skills-hub\hub.ps1 doctor` (a few seconds): this skill must not be flagged as
   mislinked or misnamed.

No test covers `run.py`, `codex_run.py`, `refs.py` or `detached.py`. They need a live Ollama or Codex, or a real
process, so check a change there by running it by hand, for example
`python run.py --task list --verify quotes --prompt "..." < some-file`. Not run in this docs pass for that reason.

## Large-file debt

Regenerate with:
`git ls-files '*.py' '*.md' | ForEach-Object { $n = (Get-Content $_).Count; if ($n -gt 600) { "$n $_" } }`

| File | Lines |
|---|---|
| `run.py` | 643 |

**Next cut for `run.py`:** move the discovery block (`gpu`, cache load and save, `server_up`, `ensure_server`,
`server_info`, `discover`; roughly lines 101 to 247) into `discover.py`. It takes a refresh flag and returns one
state dict, so its output is narrower than its input. Trigger: a second tool needs to find or start the Ollama
server without importing the verifier and cascade (today `route.py` and `ollama_review.py` import all of `run`),
or a routine discovery change forces you to read the cascade. Do not split the verification block out on its own:
it needs the task kinds, the arguments object and the ledger, so it would be a hub, not a job.

## Known rough edges

- `codex_audit.py` duplicates `codex_run.py audit`. Kept because old prompts still call it by name; remove it
  once no saved prompt does.
- `routing.json` (override of which model families suit code, prose and Chinese) is optional and not in the repo;
  the built-in table in `run.py` applies without it.
- The ledger and model cache live in `~/.token-economy/`, so pass rates are per machine and do not travel with a
  clone. That is intended: a model that passes on one GPU may not on another.

## Decisions

> Doc scope decided 2026-12-02 (owner: "easy for human coding without reliant on ai"). Fable (decider) and
> Codex (second opinion) voted. Data/fixture/asset folders: one provenance README at the parent, no per-file
> map — Fable (b), Codex (a: per-file map); Fable's call taken. Third-party code: one parent entry with upstream
> and version — Fable (b), Codex (a). vendor/ copies: documented in the consumer, maps stay at the source —
> both (b). Large-file debt: every file listed, written next cuts for the top files, the rest grouped by
> reason — Fable (b), Codex (a: a cut per file). Docs added only as new files where someone else's
> uncommitted work is in the tree — both (a).
