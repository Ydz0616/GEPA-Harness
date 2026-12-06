# GEPA × Hidden Layer — Experiment Record

Research record of the **GEPA × Hidden Layer** experimental line (2026-10 → 2026-12):
testing whether GEPA-style reflection/improvement, fed with agent execution traces and
judge feedback, can write worker instructions that generalize to unseen tasks — measuring
both task performance and system behavior (cost, latency, tool calls, failure modes).

This README is an **objective record of what was run and how**. No analysis or
interpretation is included here; raw data is in `experiments/` for independent analysis.

```
instruction version → HL automation run (real execution path) → trace + judge feedback
  → reflector (system-ASI) / judge scores (answer-ASI) → improver → candidate instruction
  → candidate re-runs on held-out tasks → comparison on quality / cost / latency / tool calls
```

## Where things live

| what | where |
|---|---|
| This record + all public experiment data | `Ydz0616/GEPA-Harness` (this repo) |
| Harness code (HL improve pipeline) | `SeekMi-Technologies/Hidden_Layer_Internal`, branch `devin/1793790000-improve-on-main` (never PR'd to main; earlier iteration on `devin/1792547019-improve-s1-mem0-versions` @ `90d8855a`) |
| GEPA-TAP course project | `Ydz0616/GYS-GEPA-TAP` (separate repo) |
| Benchmark data | `bench-survey/pro.jsonl` (SWE-QA-Pro, MIT); MCP-Atlas dataset (`mcp_atlas.parquet`, Scale AI) |
| Report (phase 1) | `report/improve-with-ola-v1.html` |
| Slide decks | phase 3: `gepa_mcp_atlas_final.pptx` (12p); phase 4–6: `swqa_six_final.pptx` / `swqa_six_eff_e1.pptx` (6p) — decks live in session artifacts, see session index |

## Timeline

| phase | dates | bench | design | spend |
|---|---|---|---|---|
| 0. GEPA-TAP | 2026-10-22 → 10-27 | AdvBench subset (TAP) | GEPA optimizes attacker system prompt only | – |
| 1. Improve-with-Ola v1 | 2026-10-21 → 10-28 | SWE-QA-Pro sub-bench (60 Q) | `gepa` package proper, Pareto val selection | see phase-1 table |
| 2. Design consolidation | 2026-11-04 → 11-12 | – | trace-exposure levels R0–R4, strict LOOCV/LORO design fixed | – |
| 3. MCP-Atlas LOOCV | 2026-11-18 → 11-20 | MCP-Atlas hard tasks (12) | 12-fold LOOCV × full I×R matrix (144 cells) | **$84.04** |
| 4. SWE-QA-Pro LORO (arm A) | 2026-12-01 → 12-02 | SWE-QA-Pro bench (60 Q / 6 repos) | 6-fold LORO × {IQ, IS-R2, IQS-R2}, all-qwen meta-layer | $3.49 (measured) |
| 5. Four-arm factorial | 2026-12-02 | same | reflector × improver ∈ {qwen3.5-9b, gemini-3.8-flash} | part of ≈$25 OpenRouter total |
| 6. Efficiency arms E1/E2 | 2026-12-02 → 12-06 | same | reflector waste-diagnosis injection, single-variable vs arm D | (E2 incomplete, credits exhausted) |

## Models and roles

- **Phase 1**: agent + judge DeepSeek flash; reflector via `gepa` package.
- **Phase 3** (per user decision): *every* role — worker, reflector, improver, judge — ran the same model, `gemini-3.8-flash`.
- **Phases 4–6**: worker always `qwen3.5-9b` (open-weights, via OpenRouter); judge always `gemini-3.8-flash` (official SWE-QA-Pro judge prompt verbatim, 5 × 1–10, total/50); reflector/improver varied by arm.
  - Worker selection: `qwen3.7-flash` was tried first and **saturated the bench** (sanity scores: pint 1.0, sanic 1.0, docker-py 1.0, dwave 0.98, tox 0.98) — no headroom, so the weaker `qwen3.5-9b` was substituted. DeepSeek was excluded as too strong (saturation) and too expensive for the design; self-hosting was excluded (no GPU on the VM; OpenRouter free tier insufficient).

---

## Phase 0 — GEPA-TAP (2026-10-22 → 10-27)

UCSD course project (with Gavin Cartier and Sam Lau). GEPA optimizes only the TAP attacker
system prompt; the TAP loop itself is untouched. Built on RICommunity/TAP
(`main_TAP.py`, `data/advbench_subset.csv`) and the `gepa` pip package
(`gepa.optimize` + `GEPAAdapter.evaluate` / `make_reflective_dataset`).
All model roles go through one OpenAI-compatible client on Gemini
(`https://generativelanguage.googleapis.com/v1beta/openai/`); every role's model and every
TAP/GEPA knob (depth, branching, width, streams, budget) is configurable; attacker = target
model is supported. Code: `Ydz0616/GYS-GEPA-TAP` (public, all-English). Only smoke tests
were run in this phase.

## Phase 1 — Improve-with-Ola v1 (2026-10-21 → 10-28)

First end-to-end run of the harness on a SWE-QA-Pro sub-bench (scenario `qa`), using the
`gepa` package itself as the optimizer. Agent and judge: DeepSeek flash. Judge = official
SWE-QA-Pro prompt, quality = total/50.
Splits by repository: train `hgrecco/pint`, `getsentry/responses` · val `sanic-org/sanic`,
`dwavesystems/dwave-cloud-client` (GEPA val = 10 Qs, 5 per repo) · heldout `tox-dev/tox`, `docker/docker-py`.

| version | id | parent | instr. chars | val quality | turns | tool calls | $/run | latency s |
|---|---|---|---|---|---|---|---|---|
| v0 (baseline) | `001a42091bad` | – | 292 | 0.897 | 12.3 | 15.3 | 0.107 | 91 |
| c1 | `5605704e4879` | v0 | 6,799 | 0.936 | 13.1 | 16.3 | 0.072 | 118 |
| **c2** | `3120b6f2f46c` | c1 | 17,854 | **0.956** | 11.6 | 16.0 | 0.055 | 124 |
| c3 | `bcfe503b0b1a` | c2 | – | 0.948 | 17.4 | 21.5 | 0.086 | 159 |
| c4 | `b2987d5883ec` | c1 | – | 0.914 | 13.1 | 16.2 | 0.058 | 108 |
| c5 | `2efa85c19843` | c1 | – | *incomplete* (3/10 Qs; provider 402) | | | | |

GEPA stopped at its 100 metric-call budget after 8 iterations. Recorded caveats at the time:
val is the selection set (optimistic); the held-out exam (c2 vs v0, 20 Qs × k=3) was **not** run;
~83% of c2's text is train-repo-specific knowledge (pint/responses).

Artifacts: `experiments/c1/`, `experiments/qa-baseline/`, `experiments/qa-gepa/` (incl.
`gepa_state.bin` resumable state, `reflection_calls.jsonl` with full reflector prompts+outputs,
`judge-calls.jsonl`, `candidate_tree.html`), `data/db/` (502 improve_runs rows), `data/prompts/`,
`report/improve-with-ola-v1.html`. Environment restore: [HANDOUT.md](HANDOUT.md).
First GEPA attempt (`v15-qa-gepa-1-aborted`) failed because reflection output hit the 4k cap
and produced empty proposals; fixed in `339f1b82` on the harness branch.

## Phase 2 — Design consolidation (2026-11-04 → 11-12)

No runs; the experimental framework for everything after was fixed here:

- **Trace-exposure levels** (additive, harness-injected Trace Lab export, no responses):
  R0 none · R1 tool sequence · R2 +arguments · R3 +timing · R4 +tokens.
  The reflector never sees gold answers or question-ASI.
- **Feedback cells**: IQ = answer-level only (judge score + feedback) · IS = system-level only
  (reflector trace analysis) · IQS = both.
- **Held-out design**: strict leave-one-out. Reflector reflects on each v0 run alone; fold *i*
  gives the improver the other n−1 runs' feedback → candidate instruction v1_i is run only on
  the held-out item i. v0 runs once and is reused across all folds.
- Later refined to **LORO** (leave-one-repo-out) for SWE-QA-Pro: generalization across repos,
  deduplicating correlated same-repo questions.

## Phase 3 — MCP-Atlas LOOCV (2026-11-18 → 11-20)

**Bench**: MCP-Atlas (Scale AI) — 500-task dataset; hard-first screening (claims count, then
ground-truth tool calls, then server count, with early stop) → pool of 107 hard tasks
(`experiments/mcp-atlas-loocv/mcp_atlas_pool107.jsonl`); 12 tasks where v0 coverage < 1 were
used as the 12 LOOCV folds (sanity requirement: tasks must be ones v0 actually fails).

**Setup**: local HL instance (:8085, db `hl_atlas`) with the mcp-atlas container's MCP servers
proxied stdio→streamable-HTTP (supergateway) through cloudflared quick tunnels (HL custom MCP
accepts only remote HTTPS). Judge = mcp-atlas `services/scoring/score_claims.py` (claim
coverage) through a local LiteLLM shim (:9009) onto `gemini-3.8-flash`. All roles
`gemini-3.8-flash`. Trace export at R2 granularity unless cell says otherwise.

**Design**: 12-fold strict LOOCV × full I×R matrix: rows I0 (baseline), IQ, IS-R0…R4,
IQS-R0…R4 = 12 cells per fold, **144 cells total**.

**Results** (`experiments/mcp-atlas-loocv/fold_matrix.csv`, mean coverage over 12 folds):

| cell | mean coverage | | cell | mean coverage |
|---|---|---|---|---|
| I0 (baseline) | 0.330 | | IQS-R0 | 0.503 |
| IQ | 0.474 | | IQS-R1 | 0.433 |
| IS-R0 | 0.421 | | IQS-R2 | **0.519** |
| IS-R1 | 0.414 | | IQS-R3 | 0.506 |
| IS-R2 | 0.445 | | IQS-R4 | 0.466 |
| IS-R3 | 0.493 | | | |
| IS-R4 | **0.553** (best cell) | | | |

**Cost**: $84.04 total (`experiments/mcp-atlas-loocv/usage_ledger.jsonl`, 151 rows; per-run
worker cost on hard tasks $0.12–2.15, mean ~$0.7). Token/cost data from Trace Lab
(`totals.cost` real-$ ledger).

**Infra notes recorded at the time**: concurrent judge calls hit Gemini 429 and log fake MISS
zeros — affected claims were re-judged serially; local `billing_plan` token allowance had to be
raised mid-run (QuotaExceeded silently nulls scores).

## Phase 4 — SWE-QA-Pro LORO, arm A (2026-12-01 → 12-02, overnight)

Decision (2026-12-01): drop MCP-Atlas, run all further experiments on SWE-QA-Pro with the
LOOCV framework; judge `gemini-3.8-flash`, worker a small open-weights model so that
performance differences are visible and cost/latency changes can be measured at fixed quality.

**Bench**: 60 questions × 6 repos (`src/hidden_layer/improve/bench/qa/examples.jsonl` on the
harness branch), each with repo+commit pin. Train repos `hgrecco/pint`, `getsentry/responses`;
val `sanic-org/sanic`, `dwavesystems/dwave-cloud-client`; heldout `tox-dev/tox`, `docker/docker-py`
(split inheritance from phase 1; the LORO design rotates over all 6).

**Design**: LORO × 6 folds — each fold holds out one repo's 10 questions; the improver sees
only the other 5 repos' (50 questions') feedback; candidate instructions are tested on the
held-out repo. Cells: I0 / IQ / IS-R2 / IQS-R2 (Atlas had shown R2 is the informative trace
level). **Arm A: worker = reflector = improver = qwen3.5-9b** (single-model framework test).

**Results** (18/18 cells complete; "cop-out" = run exits early without real tool use;
`experiments/sweqa-loro/state.json`, `behavior_decomp_final.json`):

| cell | n | overall | cop-out rate | non-cop-out quality | non-cop-out latency |
|---|---|---|---|---|---|
| I0 baseline | 58 | 0.554 | 17.2% | 0.623 | 397 s |
| IQ | 59 | 0.426 | 47.5% | 0.631 | 110 s |
| IS-R2 | 58 | 0.540 | 20.7% | 0.640 | 116 s |
| IQS-R2 | 56 | 0.458 | 30.4% | 0.571 | 149 s |

Fold-level w/t/l vs I0: IQ 2/0/4 · IS-R2 2/1/3 · IQS-R2 1/1/4.
Iterative sub-experiment (tox, apply improver twice): v0 0.54 → v1 0.26 → v2 0.34 (`iter_state.json`).
Cost: $3.49 measured for the overnight run (worker marginal ≈ $0.011/run); tool calls per run
flat across cells (8.5–10).

**Recorded failure-mode catalog for the weak improver** (verbatim evidence in `qual_examples.json`):
hallucinated system diagnosis (misreading cop-outs as "GitHub integration not connected");
codifying cop-out instructions (writing "If GitHub is not connected, do not attempt to answer"
into candidate instructions); empty replies / system-block-only refusals; context-overflow
suspected and later confirmed as a cause of improver failures (two consecutive failures
pre-truncation vs first-try success post-truncation on identical input — with the caveat that
the truncated instruction scored only 0.33).

**Caveats recorded at the time**: latency windows include queue contention (I0's 60-way wave
was the most congested — the 3× latency gap is likely real but not strictly attributable);
k=1 single-run per question; n=6 repos exploratory, no significance testing; pretraining
contamination uncontrollable (public repos); no handwritten-instruction control; HL `tasks`
rows were observed being reaped by an unknown mechanism, so cost attribution was rebuilt from
message time windows.

## Phase 5 — Four-arm factorial (2026-12-02)

**Design**: reflector ∈ {qwen3.5-9b, gemini-3.8-flash} × improver ∈ {qwen3.5-9b,
gemini-3.8-flash}; worker always qwen3.5-9b; judge always gemini-3.8-flash. Same LORO × 6
folds and same cells as phase 4 (IQ column not run for arms B/D because the reflector does
not affect the IQ cell). Arm A = phase 4 data reused.

| arm | reflector | improver |
|---|---|---|
| A | qwen3.5-9b | qwen3.5-9b |
| B | gemini-3.8-flash | qwen3.5-9b |
| C | qwen3.5-9b | gemini-3.8-flash |
| D | gemini-3.8-flash | gemini-3.8-flash |

**Results** (`arms_final.json`, 235/240 runs judged; 108 heldout runs had to be re-fired after
the GitHub API rate limit was exhausted mid-wave, and OpenRouter credits ran out once — the
account's in-flight budget — requiring a recharge):

| cell | I0 baseline | A | B | C | D |
|---|---|---|---|---|---|
| IS-R2 overall | 0.554 | 0.540 | 0.517 | 0.776 | 0.660 |
| IQS-R2 overall | 0.554 | 0.458 | 0.525 | 0.691 | **0.777** |
| IQ overall | 0.554 | 0.426 | – | 0.575 | – |
| IS-R2 cop-out | 17.2% | 20.7% | 11.9% | **0%** | 15.3% |
| IQS-R2 cop-out | 17.2% | 30.4% | 23.7% | 3.4% | **3.3%** |
| IQ cop-out | 17.2% | 47.5% | – | 10.7% | – |

Non-cop-out quality and tool calls: arm C IQS-R2 non-cop-out 0.702 with 13.6 tool calls/run
(vs baseline ~9); non-cop-out latency 412–484 s vs baseline ~397 s. B/D latency numbers
(760–950 s) were recorded as inflated by queue congestion during the 108-run re-fire wave and
were excluded from plots.

Factorial decomposition recorded at the time (overall quality): improver main effect
+0.19 (IS-R2) / +0.24 (IQS-R2); reflector main effect −0.07 (IS-R2) / +0.08 (IQS-R2).

**Qualitative material collected** (verbatim traces/instructions in `contrast_case.json`,
`qual_examples.json`, `qual_reflect_compare.json`):
- Same-question contrast case `qa-dwave-cloud-client-04` (IQ cell): arm A score 0.12 with zero
  tool calls vs arm C score 1.00 with a 15-step investigation.
- Cop-out mechanism evidence: the baseline worker already exhibits a 17% zero-instruction
  early-exit rate; weak-improver instructions containing "If GitHub is not connected, do not
  attempt…" produce 79% cop-out in their cells vs 27% without; arm C's gemini improver writes
  explicit anti-cop-out constraints ("Never assume integrations are unavailable, and never ask
  the user to connect or authorize integrations").
- Reflection quality comparison on the same trace: gemini reflection identifies a step-cited
  death loop ("Steps 15–29 death loop, identical consecutive connect_mcp calls") where the
  qwen reflection produces generic prose.

## Phase 6 — Efficiency arms E1/E2 (2026-12-02 → 12-06)

Motivation recorded: the improver input contains no cost/latency/tool-call data, so efficiency
cannot be optimized; the first injection point chosen was the reflector prompt only
(single-variable change vs arm D).

**Arm E1**: reflector = gemini-3.8-flash with the original prompt plus an added mandatory
waste-diagnosis paragraph (name redundant/duplicate tool calls, death loops, over-broad
searches, exploration beyond the question, early exits — with step numbers and cheaper correct
alternatives); improver = gemini-3.8-flash; IQS-R2 only; same 6-fold LORO.

Results as run (50/60 judged; 9/10 tox-fold runs died to credit exhaustion):
overall 0.698 · cop-out 8% · non-cop-out quality 0.742 · tool calls 12.5/run — vs arm D
0.777 / 3.4% / 0.798 / 11.2.

**Truncation artifact discovered post-hoc**: reflections are truncated to 500 characters when
assembled into the improver input (same constant as arm D). The waste-diagnosis content was
present in 60/60 E1 reflections, but only 9/60 reflections contain any waste keyword within
their first 500 characters — i.e., the intervention largely never reached the improver, and E1
is recorded as an invalid test of the waste-diagnosis injection (the truncation constant itself
was held fixed, so E1 vs D is still a controlled comparison — of an intervention that was
mostly truncated away).

**Arm E2**: identical to E1 except reflection truncation raised 500 → 2000 characters, reusing
the cached E1 reflections (no reflector re-runs). Status at the end of the experimental line:
6/6 improver instructions generated, 60/60 heldout runs fired, **6/60 judged** — remaining runs
unfinished when OpenRouter credits were exhausted (`eff2_state.json`).

## Harness changes (branch `devin/1793790000-improve-on-main`)

Diff vs main, plus working-tree modifications (never PR'd; experiment-only branch):

- `src/hidden_layer/improve/` — the improve pipeline: `runner.py` (247 lines), `gepa_adapter.py`
  (265), `cli.py` (254), `reflection.py` (80), `reviewer.py` (85), `ledger.py` (64),
  `evaluators/{c1,qa}.py` (74/126), `bench/qa/` (60-question bench, judge/reflector/improver/
  reviewer instruction files, official SWE-QA-Pro judge prompt).
- `src/hidden_layer/models/catalog.py` + `rates.py` — OpenRouter vendor added
  (OpenAI-compatible `/chat/completions`, no Files API) with cards `qwen3.7-flash` and
  `qwen3.5-9b` marked experiment-bench-only.
- `src/hidden_layer/mcp/{oauth,transport}.py`, `runtime/dispatch.py`, `tasks.py` — small
  supporting changes (instruction-version application, task control).
- `tests/` — `tests/improve/test_c1_evaluator.py`, `tests/test_instruction_versions.py`.
- Earlier iteration on branch `devin/1792547019-improve-s1-mem0-versions` @ `90d8855a` (phase 1).

## Experiment infrastructure (as built)

- Local HL instances: `hl_atlas` (:8085, phase 3), `hl_sweqa` (:8090, phases 4–6), both on
  venv-bundled pgserver (socket `/home/ubuntu/pgdata_atlas`), tenant `devinlive`, auth off,
  memory off. `person(id='anonymous', role='owner')` inserted; `automations.rate_limit` raised
  before batch fires (default 20/hr silently drops fires); `billing_plan.included_tokens`
  raised (QuotaExceeded silently nulls scores).
- GitHub access for workers: official GitHub MCP (read-only toolset) as HL custom MCP resource;
  device-flow OAuth token.
- Judges: SWE-QA-Pro — `evaluators/qa.py` binding to gemini-3.8-flash, official prompt verbatim;
  MCP-Atlas — `score_claims.py` via LiteLLM shim (:9009) stripping the `gemini/` prefix.
- Cost/token ledger: Trace Lab `get_run` per-turn tokens and `totals.cost`.
- Worker traces: `agent_messages` keyed by `session_id = devinlive:task:<task_id>`; tool calls
  counted from `function_call`/`function_call_output` items (arguments may be `_truncated`);
  `tasks` rows were observed being reaped — metrics reconstruction relies on message tables.
- Driver scripts (on experiment VMs, not this repo): `atlas_loocv.py`, `sweqa_run.py`,
  `sweqa_driver.py`, `sweqa_arms_bd.py`, `sweqa_eff.py`, `sweqa_eff2.py`, `sweqa_harvest.py` —
  with retry/validation logic for weak-improver outputs (length/refusal/generality checks) and
  straggler-tolerant collection.

## Data index (`experiments/`)

| path | content |
|---|---|
| `mcp-atlas-loocv/fold_matrix.csv` | 12 folds × 12 cells, per-fold coverage (phase 3) |
| `mcp-atlas-loocv/usage_ledger.jsonl` | 151 rows of per-run cost, total $84.04 |
| `mcp-atlas-loocv/mcp_atlas_pool107.jsonl` | screened hard-task pool |
| `sweqa-loro/state.json` | arm A full raw data: baseline/reflect/improve/heldout per fold (phases 4–5) |
| `sweqa-loro/hybrid_state.json` | arm C full raw data |
| `sweqa-loro/arms_bd_state.json` | arms B/D raw data + gemini reflections |
| `sweqa-loro/arms_final.json` | final 4-arm matrix + baseline, per-cell aggregates |
| `sweqa-loro/behavior_decomp_final.json` | cop-out decomposition per cell |
| `sweqa-loro/latency_decomp.json` | latency decomposition |
| `sweqa-loro/iter_state.json` | iterative-improvement sub-experiment (v0/v1/v2 on tox) |
| `sweqa-loro/eff_state.json` / `eff2_state.json` | efficiency arms E1/E2 raw data |
| `sweqa-loro/eff_results.json` | E1 vs D vs A aggregate metrics |
| `sweqa-loro/contrast_case.json` | same-question contrast case material (qa-dwave-cloud-client-04) |
| `sweqa-loro/qual_examples.json` | cop-out trace examples |
| `sweqa-loro/qual_reflect_compare.json` | qwen vs gemini reflection comparison on identical traces |
| `sweqa-loro/baseline_results.json` | v0 baseline per-question scores |
| `c1/`, `qa-baseline/`, `qa-gepa/` | phase-1 artifacts (see phase 1) |
| `data/db/` | phase-1 DB export (`improve_runs` 502 rows, instruction versions; no webhook secrets) |

## Session index (Devin sessions where the work happened)

| session | what |
|---|---|
| `dfa9b050df1143f795f4db7f5f7fb905` | phase 0 TAP design discussion |
| `73f82c4a5b3b44ae92936ee7e8df7507` | phase 0 TAP build |
| `9a3ad6b720c8479fa345f2fd39e1576b` | phase 1 improve-with-ola main experiment |
| `c77043cb7f7a440eba2a7fa3d545225e` | phase 1 harness findings → GitHub issues |
| `afa85baeae524a5984ebfbcd2848207a` | phase 2 design consolidation (trace levels, LOOCV) |
| `1e6229878a99481496412fe658b71a82` | phases 3–6 main session (atlas LOOCV, sweqa LORO, factorial, efficiency) |
| `ddf0cda28c9249afa1011692d4eb0dfc` | phase 3 LOOCV execution handoff |
| `1993fbee1c634608a6755b5ec2186219` | phase 3 support (session lookup, HL setup) |
| `97615f3383674b568c03d98d1fafae42` | slide-deck child session (phases 3–6 decks) |
| `7ea8e1b7344b4bd384719115ac781833` | final deck production session (phases 4–6) |
| `c80031758d1141548e27d7184b44adfd` | reporting session (atlas final deck) |

Session URLs: `https://app.devin.ai/sessions/<id>`.

## Recorded caveats (verbatim from the experiment logs, no analysis added)

- Phase 1: val is the selection set; held-out exam not run; candidate text largely train-repo-specific.
- Phase 3: judge 429s can produce fake zeros — re-judge serially; sanity tasks must be v0-failures.
- Phase 4: latency windows include queue contention; k=1 per question; n=6 exploratory; no
  handwritten-instruction control; pretraining contamination uncontrollable.
- Phase 5: 108/240 heldout runs re-fired after GitHub API rate-limit exhaustion; B/D latency
  excluded as queue artifacts; 5/240 cells unjudged.
- Phase 6: E1 invalid as intervention test (truncation artifact); E2 incomplete (credits).
