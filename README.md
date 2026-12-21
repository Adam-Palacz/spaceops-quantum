# SpaceOps Quantum

**Hybrid Quantum–Classical Optimization for Earth Observation Satellite Task Selection**

> **Research paused · 2026-12-21** — G4 passed. G5 remains open after the [offline emulator benchmark](docs/08-t19-emulator-report.md). No physical QPU job was submitted.

## Findings

Greedy matched the exact optimum on both emulator scenarios (F2: 18, F3: 17). At QAOA depth p=1, the noisy simulator returned an optimum in 14 of 1,200 shots across six runs. The experiment established AQT-compatible execution on CPU. It showed no consistent advantage over the classical baselines.

See the [66-cell comparison](docs/07-confirmatory-report.md), [six-run summary](docs/aggregates/t19-2089-printed-summary.json) and [remaining G5 checks](specs/001-task-selection/tasks.md#pause-record).

## Research question
Can QAOA deliver valid and competitive solutions to constrained Earth-observation mission task-selection problems, and how do penalty encoding, circuit depth, sampling noise, and trapped-ion compilation affect performance relative to classical algorithms?

This is a **benchmark and feasibility study**, not a claim of quantum advantage or a production satellite scheduler.

## MVP boundary
- One synthetic mission-planning scenario with six candidate observation tasks.
- Binary task selection, not task timing or satellite assignment.
- Maximize total priority subject to **energy, storage, and downlink** budgets.
- Ground truth: exhaustive search over `2^6 = 64` subsets; sample optimal objective is **27** with tasks **T1,T2,T5,T6** (37 feasible subsets).
- Translate the original constrained model into an auditable QUBO/Ising formulation.
- Compare exact baseline, at least one classical heuristic, and QAOA (ideal then shot-based/noisy simulation).
- Generate reproducible machine-readable results and a concise technical report.

## Explicit non-goals for MVP
No multi-satellite constellation, orbital dynamics, real ephemerides, observation/downlink time windows, learned AI priority scoring, production control loop, real QPU submission, Jetson, Kubernetes, LLM agents, or spacecraft deployment. Those are subsequent research directions, only after acceptance gates.

## Documentation map
1. [`docs/00-vision.md`](docs/00-vision.md) — purpose, research intent and constraints.
2. [`docs/01-requirements.md`](docs/01-requirements.md) — requirements and definitions of done.
3. [`docs/02-mathematical-model.md`](docs/02-mathematical-model.md) — optimization model, QUBO, qubit count, reference answer.
4. [`docs/03-architecture.md`](docs/03-architecture.md) — domain, interfaces, repository design.
5. [`docs/04-experiment-protocol.md`](docs/04-experiment-protocol.md) — reproducible comparisons and metrics.
6. [`docs/05-roadmap.md`](docs/05-roadmap.md) — delivery phases and gates.
7. [`docs/06-sources-and-assumptions.md`](docs/06-sources-and-assumptions.md) — current sources, assumptions and unknowns.
8. [`specs/001-task-selection/`](specs/001-task-selection/) — executable feature specification, delivery plan and granular tasks.
9. [`AGENTS.md`](AGENTS.md) — rules for Codex and other coding agents.
10. [`.cursor/rules/spaceops-quantum.mdc`](.cursor/rules/spaceops-quantum.mdc) — Cursor project rules.
11. [`prompts/initial-agent-prompt.md`](prompts/initial-agent-prompt.md) — ready-to-paste implementation prompt.
12. [`docs/07-confirmatory-report.md`](docs/07-confirmatory-report.md) — classical, ideal, and sampled comparison from the locked T15 grid.
13. [`docs/08-t19-emulator-report.md`](docs/08-t19-emulator-report.md) — offline results, missing evidence and conditional hardware budget.

## Agent workflow
- Read `AGENTS.md`, the feature spec, the math model, and the task list **before editing code**.
- Implement only the next uncompleted task (tests first, then code, then verification).
- Stop when an acceptance gate fails. Record blockers and decisions in the spec; do not paper over them.
- Never make up numerical results or describe simulations as experiments on actual QPU hardware.

## Classical commands

G1 checks a scenario and solves it with the exhaustive oracle or the greedy baseline. G2 adds the QUBO and Ising summary. G4 writes one archive per run and compares the locked F1–F3 grid in the confirmatory report.

```bash
uv run spaceops-quantum validate configs/six_tasks.yaml
uv run spaceops-quantum solve --method exact --scenario configs/six_tasks.yaml
uv run spaceops-quantum solve --method greedy --scenario configs/six_tasks.yaml --seed 0
uv run spaceops-quantum qubo inspect --scenario configs/six_tasks.yaml --penalty 41
uv run spaceops-quantum experiment run --method exact --scenario configs/six_tasks.yaml --out results --id exact-f0
uv run spaceops-quantum experiment grid --out results/t15
```

`validate` checks the scenario schema. `exact` enumerates every subset and prints the feasible optimum. `greedy` ranks tasks by priority divided by the sum of `cost / budget` ratios, breaks ties by higher priority and then by task id, and adds a task only when the remaining budgets still hold it. `--seed` is stored with the greedy result and does not change that ranking. On the six-task fixture the greedy subset matches the optimum; other instances can be worse, and the result stays feasible. `qubo inspect` prints the 18 logical variables, the QUBO constant, and the Ising image under `s = 2v - 1`. The Ising constant is kept, so the two energies match exactly. `--penalty` applies one penalty to every resource. `experiment run` writes `scenario.json`, `manifest.json`, `samples.jsonl`, `metrics.json`, and `summary.csv` under `--out/--id`. The scenario file is the instance that was solved; the manifest stores its hash, seed, and package versions. `--method sampled` records a fixed `(gamma, beta)` and shot frequency. `--method optimized` records a COBYLA trace and a statevector probability; it is not the same result. Classical rows use `p_optimum_definition: not-a-sample`. `experiment grid` repeats the locked 66-cell manifest and refuses a nonempty output directory. It does not accept a different penalty list or seed list. Generated files in `results/` stay gitignored. The comparison tables are in [`docs/07-confirmatory-report.md`](docs/07-confirmatory-report.md). The sanitized 66-cell aggregate is [`docs/aggregates/t15-v1.json`](docs/aggregates/t15-v1.json).

## Package
Python 3.11+, `src/spaceops_quantum/`, `pytest`, `ruff`, Qiskit + Qiskit Aer, `numpy`, `scipy`. Use `uv` for reproducible local workflows.

## Current access context
EuroHPC / PIAST-Q is **emulator-first** for this project. The offline CPU benchmark is [`docs/08-t19-emulator-report.md`](docs/08-t19-emulator-report.md). It shows AQT-compatible execution, not a quantum advantage, and it does not request a physical QPU run. Access to physical QPU, exact quota, provider endpoint, and a hardware job still have to be verified before any hardware integration. Do not use confidential credentials in commits.
