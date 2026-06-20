# Task Analysis — N.N. Petrov Oncology + ITMO AI Hackathon

> **Status:** Research & strategy phase. No solution code written yet.
> **Prepared:** 2026-06-20 · Principal research scientist briefing
> **Window:** 10 days to a winning solution.

This document defines the underlying ML problem for each track, scores feasibility, and ranks the three tracks for a 10-day push. Supporting literature, repos, datasets and metrics live in `literature_review.md`; differentiator concepts live in `ideas.md`.

---

## Track A — Virtual Histotopogram Reconstruction from MRXS Scans

### What the data is
`.mrxs` = the **3DHISTECH MIRAX** gigapixel whole-slide-image (WSI) format — a small index file plus a folder of pyramidal JPEG tiles (`Slidedat.ini` + `Index.dat`). A single slide is **1–10 GB**. "Histotopogram" is **not** a standard ML term; in pathology it maps to a low-magnification **macro overview / spatial map** of a specimen (the "read the map before you zoom in" view, ×2–×10), directly analogous to a CT scout/topogram.

### The underlying ML problem
Three plausible interpretations, ordered by likelihood:

1. **(MOST LIKELY) Multi-fragment / serial-section spatial reconstruction = WSI registration + stitching.** Oncology gross specimens are cut into multiple pieces/blocks and several serial levels; reconstructing the "topogram" means detecting tissue fragments, then rigidly + non-rigidly **registering and mosaicking** them into the original specimen layout (optionally a 3D block stack). This is the **ANHIR / ACROBAT** challenge family.
2. **Macro tissue-map synthesis = segmentation + overview generation.** Generate a navigable, semantically segmented low-mag overview (tissue/background, tumor/stroma/necrosis) from the pyramid. Lower bar; the "safe baseline" reading.
3. **Cross-stain / virtual-staining synthesis or super-resolution.** Reconstruct a missing stain or a clean macro view. Least likely as the *primary* intent, strong as an add-on.

**Recommended bet:** build (2) fragment detection + segmentation → (1) registration/stitching into a specimen-level mosaic, with optional 3D serial stacking. **Action item: confirm with organizers** whether inputs are multiple fragments/serial levels (→ registration) or single slides (→ segmentation only).

### Feasibility scorecard
| Dimension | Score | Justification |
|---|---|---|
| Implementation complexity | **4 / 5** | MRXS tooling is the pain point (libvips/pyvips MRXS bugs, Windows OpenSlide install, multi-GB gigapixel I/O). Registration baselines exist (DeeperHistReg/VALIS) but tuning non-rigid alignment + building the mosaic/3D layer + viewer is heavy. Segmentation-only reading drops this to ~3. |
| Competition level | **3 / 5** | Niche medical-imaging track at a regional event, not a global CVPR challenge — fewer expert teams. But strong open SOTA baselines raise the floor. |
| **Win probability (10 days)** | **~30–40%** | Good odds *if* you reuse VALIS/DeeperHistReg + TRIDENT instead of building from scratch, solve MRXS reading on Day 1 (via `bioformats2raw`→OME-TIFF), and ship one clear differentiator + a polished navigable-topogram demo. |

**Win-killer risk:** MRXS data wrangling eating the first 3–4 days.

---

## Track B — Cancer Registry Forecasting and Survival Prediction

### What the data is
Structured **tabular epidemiological** registry data: demographics, ICD-O tumor site/histology/grade, stage, dates of diagnosis/treatment/death, follow-up. Two distinct supervised tasks.

### The underlying ML problem
1. **Survival prediction = right-censored time-to-event regression.** Each patient has covariates `x`, observed time `T = min(event, censoring)`, event indicator `δ`. Target = survival function `S(t|x)` or hazard `h(t|x)`. **Censoring is the core difficulty** (≈40–70% of registry rows are censored) — naive regression/classification is invalid and leaks. Variants: **competing risks** (cancer-specific vs other-cause death → cause-specific / Fine-Gray, never pool), disease-free survival, and dynamic/landmark prediction. Cox PH assumption is frequently violated → flexible/discrete-time models.
2. **Forecasting = aggregate count/incidence time-series.** Registry rolled up to counts per (year × age × sex × site); predict future incidence/caseload. Classic epidemiology uses **age-period-cohort (APC) / BAPC / Joinpoint**; ML framing = Poisson/NB count regression or sequence forecasting (incl. tabular-FM forecasters like TabPFN-TS). Small data → overfitting/structural-break risk dominates.

### Feasibility scorecard
| Dimension | Score | Justification |
|---|---|---|
| Implementation complexity | **2 / 5** | Tabular, mature libraries (scikit-survival + pycox give baselines in hours). Only real traps: censoring handling and temporal-split leakage — both solved patterns. Forecasting sub-track is even simpler. |
| Competition level | **4 / 5** | Survival ML is crowded and well-tooled; many teams will ship a competent DeepSurv/GBSA with a decent C-index, so the median is high and differentiation is required. |
| **Win probability (10 days)** | **~30–40%** | A focused team can build correct, calibrated, competing-risks models + a joint forecast→caseload "digital twin" within budget. Winning hinges less on raw C-index (saturates ~0.7–0.85, converges across teams) and more on **correctness of censoring/competing-risks, calibration, and a clinical-facing decision artifact.** |

**Top risks:** (a) leakage via post-diagnosis features or random (vs temporal) splits; (b) treating censored rows as events/non-events; (c) over-indexing on Harrell's C while ignoring calibration; (d) forecasting overfit on short, strata-sparse series.

---

## Track C — AI Research Assistant (LLMs + Multi-Agent Systems)

### What this is
A **systems-engineering / orchestration track, not a single-model training track.** No GPU training required — everything runs on API or a hosted open medical LLM. Intelligence comes from composition. Subproblems:

1. **Retrieval (RAG) layer** — hybrid dense + BM25 (+ optional GraphRAG) over PubMed/PMC + guidelines (NCCN/ESMO/RUSSCO) + records, citation-anchored. Decides factual grounding.
2. **Agent orchestration** — planner → retriever → reasoner/specialist → critic/verifier → writer, with tool use. LangGraph / AutoGen / CrewAI.
3. **Grounding & safety** — span-level citations on every claim; a verifier agent rejects unsupported/unsafe statements (contraindication/drug-interaction gating).
4. **Structured output** — extract staging/biomarkers/treatment lines into schemas; structured guideline reasoning.
5. **Evaluation harness** — the **true differentiator**. Most teams skip it and ship a "demo chatbot."

The hard content is retrieval quality, orchestration that *demonstrably beats a single-LLM baseline*, citation faithfulness, and a credible eval story — **not** training.

### Feasibility scorecard
| Dimension | Score | Justification |
|---|---|---|
| Implementation complexity (demo) | **2 / 5** | RAG + agent demo stands up in days (LangGraph/PaperQA + vector DB). |
| Rigor complexity (evaluable) | **4 / 5** | Making it faithful and *measurable* (benchmarks, judge harness, ablations, safety gating) is hard — exactly where entries fail. |
| Competition level | **5 / 5** | Historically the **most-entered** track; expect many polished-looking chatbots. Surface demos will not place. |
| **Win probability (10 days)** | **~12–18%** | Above baseline only with oncology-grounded multi-agent RAG **plus** a quantitative eval story. A generic chatbot lands ~2–5%. |

**Strategic note:** cite **MedAgentBoard (arXiv 2505.12371)** proactively and prove multi-agent beats a strong single-LLM baseline — judges will ask, and most teams cannot answer.

---

## Track Rankings

### By probability of winning
| Rank | Track | Win prob (10d) | Rationale |
|---|---|---|---|
| 🥇 **1 (tie)** | **B — Registry/Survival** | ~30–40% | Highest *risk-adjusted* EV: lowest complexity + mature tooling means you reliably ship a strong, correct solution; win comes from calibration/competing-risks rigor. |
| 🥇 **1 (tie)** | **A — Histotopogram** | ~30–40% | Same headline probability but **lower competition** (niche, regional). Higher ceiling, higher variance — MRXS tooling is the gate. |
| 🥉 **3** | **C — AI Assistant** | ~12–18% | Most crowded track; win requires an eval-driven differentiator, not a chatbot. |

### By scientific impact
1. **Track A** — registration / 3D serial reconstruction / virtual staining is the most novel, publishable, clinically rich, and least saturated work.
2. **Track B** — solid, clinically meaningful, but incremental in a crowded science; impact comes from competing-risks correctness + a forecast↔survival "digital twin."
3. **Track C** — mostly integration engineering; impact only if the eval methodology or oncology-grounding contribution is genuinely novel.

### By feasibility (ship a complete working solution in 10 days)
1. **Track B** — tabular, hours-to-baseline, fewest unknowns. **Highest feasibility.**
2. **Track C** — fast to demo, but "complete + evaluable" is much harder than "complete + demo."
3. **Track A** — lowest; gated by MRXS I/O and gigapixel compute.

---

## Recommendation

**Primary pick: Track B (Registry / Survival).** Best risk-adjusted bet — you are almost guaranteed a working, correct solution, and the differentiation path (calibration-first + competing-risks + a forecast→caseload digital twin) is concrete and underused by competitors.

**High-ceiling alternative: Track A (Histotopogram)**, *only if* the team has a Day-1 plan to defeat MRXS I/O and at least one member comfortable with WSI registration. Lower competition makes the upside large.

**Avoid Track C** unless the team commits to an eval-driven, oncology-grounded, safety-gated system and treats the evaluation harness — not the chatbot — as the deliverable.

> **Decisive next step:** ask the organizers two scoping questions — (A) "Are MRXS inputs multiple fragments/serial sections (registration) or single slides (segmentation)?" and (B) "How are Track B's survival and forecasting sub-tasks scored, and is competing-risks in scope?" The answers materially change complexity estimates.

---

### Environment note
The `context-mode` MCP server is currently broken in this environment (`better-sqlite3` NODE_MODULE_VERSION mismatch). Run `/ctx-upgrade` to restore it. Research above was gathered directly via PubMed, Hugging Face, GitHub MCP and web search.
