# Innovative Ideas — Beyond the Baseline

> Differentiator concepts per track for the N.N. Petrov Oncology + ITMO hackathon. Each idea notes *why it wins* (what a jury rewards) and *effort* in the 10-day window. Pair with `task_analysis.md` (strategy) and `literature_review.md` (artifacts).

---

## Track A — Histotopogram / WSI Reconstruction

1. **FM-feature-driven registration init.** Replace SuperPoint/SIFT keypoints with dense **Virchow2/UNI2** patch tokens for stain-invariant correspondence, then hand off to DeeperHistReg's intensity non-rigid step. *Why it wins:* stain-agnostic, no fine-tuning, robust across heterogeneous oncology stains. *Effort:* medium.
2. **Automatic specimen "jigsaw".** Treat fragment reassembly as graph optimization — nodes = detected tissue pieces (GrandQC/UNI seg), edges = pairwise registration confidence — solve global layout (MST + bundle adjustment) to reconstruct the original gross-specimen map. *Why it wins:* a genuine **topogram deliverable**, beyond pairwise registration; visually striking. *Effort:* medium-high.
3. **Serial-section 3D stack with a neural deformation field.** Stack levels per block, regularize with an implicit/INR deformation field (cf. arXiv 2402.05568; reference-free atlas-coord reconstruction arXiv 2503.09963) to suppress z-banding; render a navigable 3D histotopogram. *Why it wins:* highest scientific novelty + demo wow-factor. *Effort:* high.
4. **Self-supervised quality gate / artifact masking.** Use FM embeddings to auto-detect tears/folds/out-of-focus/pen-marks before registration. *Why it wins:* RegWSI's winning edge was *robustness*, not raw accuracy — judges reward graceful handling of messy clinical scans. *Effort:* low-medium.
5. **Virtual-stain overlay.** Paint an FM-guided H&E→IHC virtual-stain layer (UNIStainNet/PixCell) onto the reconstructed macro map. *Why it wins:* diagnostically richer topogram, high clinical-jury value. *Effort:* medium (add-on).

**Suggested winning combo:** #4 (robustness gate) + #2 (jigsaw layout) + a polished navigable viewer; add #5 if time remains.

---

## Track B — Registry Forecasting & Survival

1. **Foundation-model survival (SurvPFN / TabPFN-survival), zero-to-few-shot** vs a tuned Gradient-Boosting Survival baseline. *Why it wins:* newest 2026 angle; strong when registry n is small per stratum; one FM family spans survival + forecasting (TabPFN-TS). *Effort:* low-medium.
2. **★ Joint forecasting + survival = "registry digital twin."** Feed survival-model hazards (by cohort) into an aggregate caseload simulation to forecast future prevalence / care-burden. *Why it wins:* **combines both sub-problems into one decision-support artifact** few teams attempt; directly useful to an oncology center. *Effort:* medium. **(Flagship differentiator.)**
3. **Competing-risks done right.** Cause-specific death vs other-cause via DeepHit/SurvTRACE/Fine-Gray with per-cause calibration. *Why it wins:* registry data has heavy elderly other-cause mortality; most ML entries wrongly pool it — high correctness payoff. *Effort:* medium.
4. **Calibration-first + uncertainty.** NeuralSurv / MoE heads / conformal survival intervals; submit calibrated absolute-risk with prediction intervals. *Why it wins:* aligns with the "stop chasing C-index" thesis and clinical-judge preferences. *Effort:* low-medium.
5. **Discrete-time survival via gradient boosting.** Person-period reformulation → XGBoost/LightGBM on hazard. *Why it wins:* leakage-resistant, handles non-PH, trains in minutes, often beats deep nets on tabular registry data. *Effort:* low — build this as the strong baseline.
6. **ICD-O code embeddings + landmark/dynamic prediction.** Learned/LLM-derived embeddings for high-cardinality site/histology codes; update risk as follow-up accrues. *Why it wins:* handles sparse codes; dynamic prediction is clinically realistic. *Effort:* medium.

**Suggested winning combo:** #5 (robust baseline) + #3 (competing-risks correctness) + #4 (calibration reporting) + #2 (digital-twin artifact for the pitch).

---

## Track C — AI Research Assistant

1. **Citation-faithfulness as a hard constraint.** Every sentence carries a span-level citation; a verifier agent rejects/regenerates any unsupported claim. Report claim-support rate as a headline metric. *Why it wins:* cheap, immediately credible to clinicians. *Effort:* low-medium.
2. **Multi-agent clinical-safety debate.** Proposer vs skeptic ("red-team") argue a recommendation; a moderator gates on contraindications/drug-interactions before output. *Why it wins:* maps to oncology tumor-board reasoning and to MDAgents. *Effort:* medium.
3. **Structured guideline reasoning.** Convert NCCN/ESMO/RUSSCO guidelines into decision trees/graphs; the agent traverses them and shows the *path*, not just an answer. *Why it wins:* explainable, auditable recommendations. *Effort:* medium-high.
4. **★ Eval-driven design as the pitch.** Ship a live MIRAGE/HealthBench-lite dashboard with ablations (RAG on/off, 1-vs-N agents, judge scores). *Why it wins:* in the most-crowded track, rigorous evaluation — not the chatbot — is the single highest-leverage differentiator; directly answers MedAgentBoard. *Effort:* medium. **(Flagship differentiator.)**
5. **Hybrid GraphRAG over a biomedical KG.** Vector + BM25 + Neo4j KG (genes/drugs/trials), with a router agent choosing retrieval mode per query and quantifying uncertainty (cf. arXiv 2508.05660). *Why it wins:* beats flat vector RAG on multi-hop oncology questions. *Effort:* high.
6. **Patient-record structured extraction → trial-eligibility matching.** Extract staging/biomarkers into a schema, match to clinical-trial criteria. *Why it wins:* concrete, oncology-relevant, measurable. *Effort:* medium.

**Suggested winning combo:** #1 (faithfulness gate) + #2 (safety debate) + #4 (eval dashboard) over an oncology-grounded RAG; #6 as the concrete use-case demo. **Always ablate vs a strong single-LLM baseline.**

---

## Cross-cutting strategic principles

- **Reuse, don't rebuild.** All three tracks have strong open baselines (DeeperHistReg/VALIS; scikit-survival/pycox; PaperQA/LangGraph). Spend the 10 days on the *differentiator*, not the scaffolding.
- **Win on correctness + a clinical artifact, not raw leaderboard score.** Oncology-center judges reward calibrated, auditable, clinically usable outputs — which is also where competitors are weakest.
- **De-risk Day 1.** Track A → solve MRXS reading (`bioformats2raw`→OME-TIFF). Track B → lock a leakage-proof temporal split + censoring handling. Track C → stand up the eval harness *before* polishing the chatbot.
- **One flagship differentiator per track** (★ above) beats three half-finished features.
