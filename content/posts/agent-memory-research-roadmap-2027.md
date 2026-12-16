---
title: "Agent Memory 年度研究路线图 2027"
date: 2026-12-16T00:00:00+08:00
draft: false
tags: ["AI", "Agent", "Agent Infra", "Agent Memory", "Adaptive Memory"]
categories: ["Agent Infra"]
description: "面向长期运行的 LLM Agent，以 Adaptive Memory 为重点的独立研究路线图，覆盖记忆生命周期、论文与开源项目、算法复现、实验和评估。"
summary: "从证据和效用感知的记忆生命周期管理出发，制定未来 12 个月的研究计划、实验基线、季度里程碑和近期行动任务。"
---

## Research charter

**Research window:** 16 December 2026 – 15 December 2027  
**Primary theme:** Adaptive Memory for long-horizon LLM agents  
**Working paper:** *Evidence- and Utility-Aware Memory Lifecycle Management for Long-Horizon Agents*  
**Open-source project:** **AME — Adaptive Memory Engine**

Build a research-grade, production-minded memory subsystem that keeps an agent's accumulated experience useful, current, compact, auditable, and safe as facts change and task distributions drift. The aim is not another generic vector-memory wrapper. The research question is how to decide what to retain, update, consolidate, retrieve, archive, or forget under evidence uncertainty and a fixed storage/context budget.

This plan assumes independent research, approximately **20 hours/week**, API/cloud-model-first experiments, and balanced outcomes: a Workshop/arXiv paper, a useful open-source system, and demonstrable Agent/AI Infra engineering ability.

## Executive decision

Make **Adaptive Memory Lifecycle Management** the main direction. Narrow the first paper to **evidence-grounded, temporal, utility-aware retention and forgetting**. Treat adaptive retrieval and experience-to-skill learning as later extensions.

A critical novelty constraint: generic learned memory-operation policies are already explored. *Memory-R1* (2025) learns ADD/UPDATE/DELETE/NOOP with RL; *MemCon* (2026) models adaptive retrieval, plan injection, consolidation, and forgetting as a controlled process using a contextual bandit. Therefore, “an agent decides when to write, retrieve, or forget” is not a sufficient contribution by itself. The differentiating hypothesis should be **trustworthy memory under temporal change, contradictory evidence, delayed utility feedback, and fixed budgets**, with explicit provenance, validity, reversible supersession, and measurable forgetting regret. Validate this gap through a systematic related-work review before locking the paper claim.

## Research questions

1. Can future task utility be estimated from evidence, recency, confidence, access patterns, task recurrence, and downstream outcomes?

2. How should memory represent changing facts, contradictory observations, source authority, validity intervals, and superseded claims?

3. Under a fixed token/storage budget, when should a memory be retained, merged, refreshed, archived, or forgotten?

4. Can downstream task success/failure improve retention decisions without leaking future information into earlier decisions?

5. Can the system reduce stale/conflicting answers and memory growth while preserving answer quality, traceability, and low cost?

## Scope

**In scope:** textual episodic and semantic memories; provenance and timestamps; lifecycle states; hybrid retrieval; budget-aware admission and forgetting; API-based evaluators; replayable experiments.

**Deferred:** foundation-model training, large-scale RL fine-tuning, multimodal memory, biological/neural memory, a full knowledge-graph platform, and a broad general-purpose agent framework. Avoid features that do not strengthen the first paper's causal evidence.

## Direction comparison

Scores are strategic estimates for this project, not published benchmark results. Scale 1–5. Weighted score: academic novelty 30%, engineering value 30%, experiment affordability 20%, job relevance 20%. Affordability is higher when cheaper/easier to validate.

| Direction | Novelty | Engineering | Affordability | Job relevance | Weighted |
|---|---:|---:|---:|---:|---:|
| Adaptive lifecycle / retention & forgetting | 4.5 | 5.0 | 3.5 | 5.0 | **4.55** |
| Experience-to-skill / procedural evolution | 4.5 | 4.5 | 3.0 | 5.0 | 4.30 |
| Evaluation / observability infrastructure | 3.5 | 5.0 | 4.5 | 5.0 | 4.45 |
| Temporal knowledge graph memory | 3.5 | 4.5 | 4.0 | 4.5 | 4.10 |
| Memory consolidation / summarization | 3.5 | 4.5 | 4.0 | 4.5 | 4.10 |
| Episodic retrieval / context assembly | 3.0 | 4.5 | 4.5 | 4.5 | 4.05 |
| Neural / parametric memory | 4.5 | 3.0 | 1.0 | 3.5 | 3.15 |

**Interpretation**

- Adaptive lifecycle is the strongest central thesis: it joins research questions with production problems—stale data, contradictions, storage growth, cost, and trust.

- Evaluation/observability should be built into AME from day one; it is a supporting contribution and portfolio asset.

- Experience-to-skill evolution is the best follow-on: distill successful trajectories into reusable procedures, then validate candidates against held-out tasks and regression tests.

- Temporal graphs matter when relations and time matter, but a graph database alone is not a research contribution. Compare Graphiti and graph-enabled Mem0 as baselines.

- Retrieval-only optimization is crowded; implement it as a baseline/component, not the main thesis.

- Neural memory is interesting but poorly matched to a solo, API-first, one-year budget.

## Candidate directions and decision gates

**Primary — evidence- and utility-aware lifecycle.** Model each memory as an evidence-backed, time-bounded claim with source, confidence, scope, validity interval, access history, lifecycle state, and links to contradictory or superseding claims. Estimate expected future utility and make budget-constrained lifecycle decisions.

**Secondary — experience-to-skill evolution.** Distill repeated successful trajectories into procedural memories or reusable plans; require held-out validation and regression tests before promotion. Explore after the lifecycle engine works.

**Supporting — temporal graph memory.** Represent entities, relations, and time-aware changes. Compare graph traversal with hybrid lexical/vector retrieval to test whether explicit temporal relations improve conflict resolution.

**Supporting — evaluation and observability.** Build reproducible datasets, replay harnesses, trace viewers, cost accounting, and regression tests.

**Decision gates:** By 31 March 2027, select the precise mechanism after baseline results and a literature matrix. By 30 June, require measurable improvement on at least two reliability/cost dimensions without material loss in answer quality. If not, narrow the claim to temporal conflict handling or a benchmark/system paper rather than adding model complexity.

## Core conceptual model

Separate **memory content** from **memory policy**.

A memory record should minimally contain:

- memory_id, scope_id, memory_type (episodic / semantic / procedural)

- content, entities, keywords, optional embedding

- source_event_id, source_timestamp, valid_from, valid_to

- confidence, importance, source_authority, evidence_refs

- created_at, last_accessed_at, access_count, last_confirmed_at

- status: candidate / active / stale / contested / superseded / archived / deleted

- supersedes, contradicts, related_memory_ids

- estimated_future_utility, storage_cost, token_cost

Lifecycle pipeline:

**observe → extract candidate → validate evidence → admit/update/merge → retrieve → use → receive outcome → revise utility → consolidate/archive/forget**

Keep raw source events immutable. Derived memories must be traceable to source events. A correction should supersede or contest a claim rather than silently overwrite history. Deletion and forgetting must be explicit and testable.

**Baselines, not claimed novelty**

- Rule-based utility from importance, confidence, recency, recurrence, access, task relevance, source quality, and storage cost.

- Admission threshold with duplicate and contradiction checks.

- Time-aware retrieval with scope filters and hybrid BM25 + vector ranking, optionally RRF/reranking.

- Explicit lifecycle states and supersession.

- Budget-aware eviction such as utility-per-token with minimum diversity/coverage constraints.

**Research variants**

1. Static heuristic policy.

2. Utility prediction with supervised labels derived from replay outcomes.

3. Contextual bandit for lifecycle action selection with delayed reward and fixed budget.

4. Lightweight RL only if bandit results justify added complexity.

Do not begin with PPO/GRPO. First establish a reproducible task stream, credible reward signal, and evidence that simpler policies are insufficient.

## Core papers and reading sequence

| Priority | Paper | Why it matters | Read for |
|---|---|---|---|
| P0 | [MemGPT: Towards LLMs as Operating Systems (2023)](https://arxiv.org/abs/2310.08560) | Hierarchical memory/context foundations | Memory tiers, control flow |
| P0 | [LoCoMo / Very Long-Term Conversational Memory (ACL 2024)](https://aclanthology.org/2024.acl-long.747/) | Long multi-session benchmark | Temporal/causal reasoning |
| P0 | [LongMemEval (ICLR 2025)](https://arxiv.org/abs/2410.10813) | 500 questions; extraction, multi-session reasoning, updates, temporal reasoning, abstention | Benchmark protocol |
| P0 | [Mem0 (2025)](https://arxiv.org/abs/2504.19413) | Production-oriented extraction, consolidation, retrieval | Practical baseline, cost/latency |
| P0 | [A-MEM (NeurIPS 2025)](https://arxiv.org/abs/2502.12110) | Zettelkasten-inspired linked/evolving memories | Dynamic linking and evolution |
| P0 | [Memory-R1 (2025)](https://arxiv.org/abs/2508.19828) | RL-based ADD/UPDATE/DELETE/NOOP | Learned write-policy baseline |
| P0 | [MemCon: Memory as a Controlled Process (2026)](https://arxiv.org/abs/2607.13591) | Contextual-bandit adaptive retrieval, plan injection, consolidation, forgetting | Closest competing work; overlap analysis |
| P1 | [LongMemEval-V2 (2026)](https://arxiv.org/abs/2605.12493) | Agentic environment experience, workflows, dynamic state, gotchas | Transfer beyond chat |
| P1 | [Generative Agents (2023)](https://arxiv.org/abs/2304.03442) | Reflection, retrieval, importance, recency | Foundational mechanisms |
| P1 | [MemoryBank (2023)](https://arxiv.org/abs/2305.10250) | Long-term conversational memory and decay | Decay and personalization |
| P1 | [EM-LLM (2024)](https://arxiv.org/abs/2407.09450) | Episodic segmentation and event memory | Episodic representation |

For each paper record: problem, representation, write/update/forget policy, retrieval, feedback/reward, benchmark/baselines, cost assumptions, ablations, failure cases, and untested questions. Read full papers, not abstracts alone.

## GitHub systems to inspect and reproduce

| System | Repository | Inspect | Role |
|---|---|---|---|
| Mem0 | [mem0ai/mem0](https://github.com/mem0ai/mem0) | Extraction, update/delete, scopes, graph variant | Production baseline |
| Graphiti | [getzep/graphiti](https://github.com/getzep/graphiti) | Temporal graph, entity resolution, hybrid retrieval | Temporal-graph baseline |
| Letta / MemGPT | [letta-ai/letta](https://github.com/letta-ai/letta) | Tiered memory, agent-managed read/write, runtime | Architecture study |
| Hindsight | [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight) | Retain / Recall / Reflect, temporal facts | Lifecycle comparison |
| LangMem | [langchain-ai/langmem](https://github.com/langchain-ai/langmem) | Extraction, background updates, procedural memory | Framework baseline; verify maintenance |
| A-Mem | [agiresearch/A-mem](https://github.com/agiresearch/A-mem) | Dynamic indexing, links, memory evolution | Academic reproduction |
| OpenViking | [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Hierarchical context, on-demand loading, traceability | Context infrastructure |
| LongMemEval | [xiaowu0162/LongMemEval](https://github.com/xiaowu0162/LongMemEval) | Dataset and evaluation harness | Benchmark implementation |
| AME (new) | Dedicated repository to create | Policy engine, adapters, replay/evaluation, docs | Main open-source deliverable |

Inspection order: Mem0 → A-Mem → Graphiti → Hindsight → Letta → OpenViking → LongMemEval harness. Reproduce a small controlled slice first; do not run every system end-to-end before the benchmark protocol is stable.

## Experimental plan

### Benchmarks and task streams

1. **LongMemEval:** primary conversational memory benchmark; preserve extraction, multi-session reasoning, knowledge updates, temporal reasoning, and abstention.

2. **LoCoMo:** long multi-session histories and temporal/causal questions; stress-test history length and temporal relations.

3. **LongMemEval-V2:** agentic environment experience, including static state recall, dynamic state tracking, workflow knowledge, environment gotchas, and premise awareness. Add after the core protocol is stable.

4. **AME-Drift:** controlled temporal-drift suite with repeated/changed facts, contradictory sources, expired facts, recurring tasks, scope changes, and delayed outcome feedback. Generate ground truth programmatically; use an LLM only for natural-language variants and sampled ambiguous judgments.

5. **Agent task replay:** small deterministic tool-use environment (API workflow or code-maintenance tasks) where workflows recur with changed state and known outcomes.

### Baselines

- No memory / current-turn only.

- Full conversation context where feasible; sliding-window context.

- Plain vector RAG; BM25; hybrid BM25 + vector; RRF; optional reranker.

- Mem0, A-Mem, Graphiti, Hindsight, simple file-search memory.

- Static heuristic lifecycle policy.

- MemCon and Memory-R1 where runnable and methodologically comparable.

- Oracle memory upper bound for diagnosis only, not a deployable baseline.

### Main hypotheses

- Lifecycle adaptation improves task quality at the same memory budget.

- It reduces stale or contradicted recall after facts change.

- Provenance and explicit supersession improve attribution and abstention.

- Utility-aware eviction beats recency-only, access-frequency-only, and utility-per-token heuristics.

- Delayed feedback improves future decisions without temporal leakage.

- Gains persist across model backbones and random seeds.

### Metrics

| Dimension | Metrics |
|---|---|
| Downstream utility | QA exact/F1 or benchmark score; task success; multi-hop and temporal accuracy |
| Update correctness | Update accuracy; contradiction resolution accuracy; stale-answer rate; supersession precision/recall |
| Retrieval | Recall@k, MRR, nDCG@k; evidence coverage; retrieval precision |
| Trustworthiness | Provenance accuracy; unsupported-claim rate; abstention precision/recall; confidence calibration |
| Lifecycle quality | Admission precision/recall; useful-memory retention; harmful-memory retention; forgetting regret; duplicate rate |
| Efficiency | Stored/injected tokens; tokens per task; API cost per 1,000 tasks; p50/p95 latency; write amplification |
| Robustness | Temporal drift, noisy evidence, source conflicts, scope changes, long task streams, seed variation |

**Primary outcome:** downstream task quality under a fixed memory/context budget. **Co-primary reliability outcomes:** stale-answer rate and contradiction-resolution accuracy. **Efficiency outcomes:** total tokens/cost and p95 latency. Retrieval recall alone is insufficient; memory must improve downstream behavior.

### Experimental controls

- Freeze model version, prompt, decoding, embedding model, and dataset split for each run.

- Use at least 3 seeds for core comparisons; report mean and confidence/bootstrap intervals.

- Run paired comparisons on identical task streams.

- Separate policy development streams from held-out evaluation streams.

- Log every API request/response, tokens, cost estimate, latency, retry, and tool action.

- Use deterministic replay; keep judge prompts fixed and manually audit a sample.

- Ablate provenance, temporal validity, contradiction links, utility feedback, budget constraint, recency-only, access-only, and consolidation.

- Report negative results; do not repeatedly tune on held-out tests.

## AME engineering blueprint

**Implementation:** Python core for rapid experimentation; SQLite first, with a storage interface that can later support PostgreSQL. Add REST and MCP adapters after the core contract stabilizes. Keep model providers behind an interface.

Modules:

1. ingestion — event normalization, source IDs, timestamps, scopes.

2. extractor — candidate facts, episodic events, procedural candidates.

3. evidence — provenance, confidence, validity intervals, source authority.

4. resolver — deduplication, contradiction detection, supersession.

5. lifecycle — admission, update, merge, stale/contested/archive/delete transitions.

6. utility — future-utility estimates and storage/token cost.

7. retrieval — scope filters, BM25/vector hybrid, temporal filters, reranking.

8. feedback — outcome capture, delayed credit assignment, utility updates.

9. budget — per-agent and global token/storage constraints.

10. eval — benchmark adapters, replay runner, metrics, ablations.

11. observability — traces, memory diffs, evidence viewer, cost/latency reports.

Non-negotiable properties: idempotent writes; immutable source events; scope isolation; deterministic replay; versioned memory records; explainable state transitions; deletion/retention tests; migration support; no hidden LLM calls in benchmark scoring.

## Twelve-month roadmap

| Month | Research focus | Engineering / experiments | Exit criterion |
|---|---|---|---|
| **M1 — Jan 2027** | Literature map; refine gap against MemCon and Memory-R1 | Benchmark runner; reproduce one LongMemEval slice; inspect Mem0/A-Mem | Related-work matrix; end-to-end baseline |
| **M2 — Feb** | Define schema, evidence model, lifecycle states | AME v0: ingestion, SQLite, provenance, temporal validity, retrieval | Unit tests; reproducible no-memory/vector-RAG |
| **M3 — Mar** | Utility and forgetting hypotheses | Heuristic admission/merge/eviction; AME-Drift v0 | Pilot results; precise paper claim |
| **M4 — Apr** | Conflict resolution and temporal updates | Contested/superseded states; compare Mem0 and Graphiti | Update/conflict benchmark report |
| **M5 — May** | Utility prediction and delayed feedback | Outcome logging; lightweight utility predictor | Predictor beats simple heuristics |
| **M6 — Jun** | Budgeted lifecycle policy | Contextual-bandit variant; compare with heuristic and MemCon if reproducible | Mid-year quality/reliability gains at matched budget |
| **M7 — Jul** | Robustness and generalization | Multi-seed, backbone, drift/noise/scope-shift tests | Stable results and failure taxonomy |
| **M8 — Aug** | Ablations and mechanism analysis | Ablate provenance, validity, utility, feedback, budget | Evidence for mechanisms |
| **M9 — Sep** | Agentic workflow extension | LongMemEval-V2 or deterministic tool replay; optional procedural memory | Transfer beyond conversational QA |
| **M10 — Oct** | Paper narrative and reproducibility | Freeze splits; rerun results; clean docs | Complete tables and scripts |
| **M11 — Nov** | Writing and external feedback | Paper draft, release candidate, peer review | Workshop-ready manuscript |
| **M12 — Dec** | Submission and portfolio packaging | Workshop submission or arXiv; technical case study | Paper/preprint, AME release, demo |

## Quarterly milestones

**Q1 (Jan–Mar): establish the problem**

- Related-work matrix with explicit comparison to Memory-R1 and MemCon.

- Reproducible baseline runner and AME schema.

- Controlled temporal-drift dataset v0.

- Falsifiable hypothesis and first pilot results.

**Q2 (Apr–Jun): establish the mechanism**

- Conflict-aware lifecycle states and evidence lineage.

- Utility estimator and budget-aware policy.

- Matched-budget comparisons against heuristics and available systems.

- Mid-year go/no-go decision on the paper claim.

**Q3 (Jul–Sep): establish generalization**

- Multi-seed and cross-model results.

- Drift, noise, contradiction, and scope-shift stress tests.

- Ablations and agentic task extension.

- Draft method and experiment sections.

**Q4 (Oct–Dec): establish credibility and visibility**

- Reproducible code, data, configs, and cost logs.

- Full paper draft, external feedback, Workshop/arXiv release.

- AME v1 with API/MCP integration and demo.

- Engineering write-up on design tradeoffs and production implications.

## First 30 days: 16 December 2026 – 15 January 2027

Allocate roughly **80 hours**. The goal is not to build the complete system; it is to remove uncertainty and produce a runnable baseline.

| When | Task | Deliverable | Effort |
|---|---|---|---:|
| Dec 16–18 | Set up research repo, paper library, experiment log, issue board | Repo skeleton; README, research/, experiments/, src/, tests/ | 4h |
| Dec 19–22 | Read MemGPT, LoCoMo, LongMemEval | One-page notes per paper; benchmark ability map | 8h |
| Dec 23–26 | Read Mem0 and A-MEM; inspect source paths | Architecture diagrams; write/update/retrieval comparison | 8h |
| Dec 27–30 | Read Memory-R1 and MemCon closely | Novelty overlap matrix; candidate research questions | 8h |
| Dec 31–Jan 3 | Inspect LongMemEval data/code; define split and run protocol | Dataset adapter; data card; evaluation protocol | 8h |
| Jan 4–7 | Implement no-memory, sliding-window, vector/BM25 baselines | Runner with saved outputs and cost logs | 12h |
| Jan 8–10 | Design AME schema and lifecycle state machine | Schema document; state-transition tests | 8h |
| Jan 11–13 | Create 30–50 temporal/conflict cases for AME-Drift pilot | Versioned pilot dataset with ground truth | 8h |
| Jan 14–15 | Run pilot, inspect failures, write research memo | Results table; 2–3 falsifiable hypotheses; February backlog | 8h |

### AME-Drift pilot: six time-and-evidence checks

Use [Supersede](https://arxiv.org/abs/2606.27472) as a reference for bounded-memory updates on the LongMemEval knowledge-update slice. Use [MINTEval v3](https://arxiv.org/abs/2605.18565) as a reference for repeated updates and interference between memories. Treat “return the newest fact” as a baseline check, not a novelty claim.

Start the Jan 11–13 pilot with this deterministic fixture before expanding to 30–50 cases. Each record is a synthetic pickup location written as `(value, observed_at, effective_from, authority)`: `(A, 1, 1, 2)`, `(B, 2, 5, 2)`, `(C, 3, 3, 1)`, `(D, 7, 4, 2)`, `(E, 8, 4, 2)`. For each query, exclude records observed after the knowledge cutoff or effective after the requested time. Rank by authority, then latest effective time. If the highest-ranked records have different values, abstain.

Queries are `(knowledge cutoff, requested time) → expected answer`:

- `(3, 3) → A`: neither the not-yet-effective B nor the weaker C displaces A.

- `(4, 5) → B`: an announced change can answer a future-dated question.

- `(6, 4) → A`: a correction received later is not yet known.

- `(7, 4) → D`: the late correction now changes the historical answer.

- `(8, 2) → A`: the earlier answer remains valid for its own time.

- `(8, 4) → abstain`: D and E tie on authority and effective time.

Require 6/6 expected results locally without model API calls before starting the model pilot. Then compare a simple time-and-authority baseline with utility-based retention at the same storage and answer-context budgets. Report current and historical accuracy, stale-answer rate, and abstention separately.

**30-day acceptance criteria**

- Working local benchmark runner with at least two baselines.

- Reproducible small LongMemEval evaluation, even if only a subset.

- Documented comparison of Mem0, A-MEM, Memory-R1, and MemCon.

- Versioned temporal-conflict pilot set with known ground truth.

- Research memo stating exact gap, hypothesis, metric, and next experiment.

## Sustainable progress tracker

Update weekly. Use statuses **Not started**, **In progress**, **Blocked**, or **Done**; record links to commits, experiment runs, paper notes, and result artifacts. A task is complete only when a test passes or output is reproducible.

| Workstream | Status | Next checkpoint | Evidence / link | Notes |
|---|---|---|---|---|
| Literature and novelty map | Not started | 15 Jan 2027 |  | Include MemCon and Memory-R1 |
| Benchmark runner | Not started | 15 Jan 2027 |  | LongMemEval subset |
| Baseline systems | Not started | 31 Jan 2027 |  | No-memory, window, RAG |
| AME schema and lifecycle | Not started | 31 Jan 2027 |  | Evidence + temporal state |
| AME-Drift dataset | Not started | 15 Jan 2027 |  | Ground-truth conflicts |
| Utility estimator | Not started | 31 Mar 2027 |  | Compare heuristics first |
| Budgeted adaptive policy | Not started | 30 Jun 2027 |  | Bandit after baselines |
| Multi-seed and ablations | Not started | 30 Sep 2027 |  | Paired evaluation |
| Paper draft | Not started | 31 Oct 2027 |  | Workshop/arXiv |
| AME public release | Not started | 30 Nov 2027 |  | Docs, demo, tests |

**Weekly review template**

- Hours invested / planned:

- What shipped (commit, experiment, paper note):

- One key result (metric and baseline):

- Biggest failure or uncertainty:

- Decision: continue / modify / stop:

- Next week's three outcomes:

- API spend and remaining budget:

## Budget and operating discipline

- Start with small benchmark slices and deterministic subsets; scale only after the harness is correct.

- Use cheaper models for extraction, classification, and synthetic paraphrases; reserve stronger models for final answering and sampled judge audits.

- Cache calls by input hash and version prompts/models explicitly.

- Separate model cost from vector/database/compute cost.

- Log input/output tokens, retries, latency, and estimated cost per task.

- Set a monthly API ceiling before scaling; derive the real budget from measured per-example cost rather than guessing a yearly spend.

- Prefer SQLite and local CPU initially. Do not rent GPUs unless experiments demonstrate a need that API inference cannot meet.

## Expected outcomes by 15 December 2027

**Research**

- One coherent paper/preprint on evidence- and utility-aware adaptive memory lifecycle management.

- Reproducible benchmark suite with temporal drift and conflict cases.

- Quantitative evidence on quality, stale recall, contradiction handling, memory budget, and API cost.

- Clear limitations and negative findings.

**Open source**

- AME v1: modular lifecycle engine, SQLite backend, benchmark adapters, replay runner, trace/evidence inspection, documented API, optional MCP integration.

- Reproducible configs/scripts for baselines and ablations.

- Demo showing a fact updated, superseded, retrieved with provenance, and eventually archived or forgotten.

**Career**

- Portfolio narrative demonstrating Agent Memory, RAG, evaluation, runtime, observability, and backend architecture.

- Evidence of research judgment: identifying overlap, designing controls, analyzing failures, reporting cost-quality tradeoffs.

- Interview-ready discussions around state machines, temporal data, idempotency, storage, retrieval, policy learning, and evaluation.

Success is not implementing the most features. It is one defensible research claim, a clean experiment, an open-source system others can run, and evidence that the memory policy improves agent behavior under realistic constraints.

## Reference links

- [LongMemEval paper](https://arxiv.org/abs/2410.10813) · [Code](https://github.com/xiaowu0162/LongMemEval)

- [LoCoMo paper](https://aclanthology.org/2024.acl-long.747/) · [Project/data](https://snap-research.github.io/locomo/)

- [Memory-R1](https://arxiv.org/abs/2508.19828) · [MemCon](https://arxiv.org/abs/2607.13591)

- [A-MEM](https://arxiv.org/abs/2502.12110) · [Mem0](https://arxiv.org/abs/2504.19413)

- [LongMemEval-V2](https://arxiv.org/abs/2605.12493) · [MemGPT](https://arxiv.org/abs/2310.08560)

- [Mem0 repository](https://github.com/mem0ai/mem0) · [Graphiti](https://github.com/getzep/graphiti) · [Hindsight](https://github.com/vectorize-io/hindsight)

- [Letta](https://github.com/letta-ai/letta) · [LangMem](https://github.com/langchain-ai/langmem) · [OpenViking](https://github.com/volcengine/OpenViking) · [A-Mem code](https://github.com/agiresearch/A-mem)

Recheck paper status, benchmark versions, model APIs, and repository maintenance at each quarterly review.
