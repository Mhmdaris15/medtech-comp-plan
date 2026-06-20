# Literature Review — N.N. Petrov Oncology + ITMO AI Hackathon

> Recent-paper bias (2023–2026). Every artifact below is a real, locatable paper / repo / dataset with an ID or URL. Strategy and rankings live in `task_analysis.md`; novel concepts in `ideas.md`.

---

## Top 10 Papers Across All Tracks (cross-track shortlist)

The single most useful read per area, for fast onboarding:

| # | Track | Title | Year/Venue | ID |
|---|---|---|---|---|
| 1 | A | From Traditional to Deep Learning Approaches in WSI Registration: A Methodological Review | 2025, J. Pathology Informatics | arXiv 2502.19123 · PMC12539322 |
| 2 | A | RegWSI: WSI Registration via Combined Deep-Feature + Intensity Methods (ACROBAT 2023 winner) | 2024, CMPB 250:108187 | arXiv 2404.13108 |
| 3 | A | DeeperHistReg: Robust WSI Registration Framework | 2024 | arXiv 2404.14434 |
| 4 | A | UNI: A General-Purpose Self-Supervised Model for Computational Pathology | 2023, Nat. Med. | arXiv 2308.15474 |
| 5 | B | SurvTRACE: Transformers for Survival Analysis with Competing Events | 2022, ACM-BCB | arXiv 2110.00855 |
| 6 | B | Stop Chasing the C-index: How We Should Evaluate Survival Models | 2025 | arXiv 2506.02075 |
| 7 | B | Deep Learning for Survival Analysis: A Review | 2023/24, Artif. Intell. Rev. | arXiv 2305.14961 |
| 8 | C | MDAgents: Adaptive Collaboration of LLMs for Medical Decision-Making | 2024, NeurIPS | arXiv 2404.15155 |
| 9 | C | Benchmarking RAG for Medicine (MIRAGE + MedRAG) | 2024, ACL Findings | arXiv 2402.13178 |
| 10 | C | MedAgentBoard: Benchmarking Multi-Agent Collaboration vs Conventional Methods | 2025 | arXiv 2505.12371 |

---

## Track A — Histotopogram / WSI Reconstruction

### Papers
| Title | Year/Venue | Why it matters | ID |
|---|---|---|---|
| From Traditional to DL Approaches in WSI Registration (review) | 2025, J. Path. Informatics | Best map of the whole problem space; read first | arXiv 2502.19123 · PMC12539322 |
| RegWSI (ACROBAT 2023 winner) | 2024, CMPB 250:108187 | SOTA + reproducible; DL feature init → intensity non-rigid; no per-dataset tuning | arXiv 2404.13108 · DOI 10.1016/j.cmpb.2024.108187 |
| DeeperHistReg framework | 2024 | Packaged, pip-installable RegWSI; runs end-to-end on gigapixel WSIs | arXiv 2404.14434 |
| ACROBAT 2022 Challenge (breast-cancer multi-stain registration) | 2023 | Defines multi-stain registration task + rTRE eval on real clinical slides | arXiv 2305.18033 |
| ANHIR Challenge | 2020, IEEE TMI | Canonical benchmark; landmark-based rTRE protocol | DOI 10.1109/TMI.2020.2986331 |
| Unsupervised Non-Rigid Registration via Keypoint Correspondences | 2024, IEEE TMI | Unsupervised, no landmark labels (the hackathon case) | PMID 39167523 |
| Deep Registration of Serial WSIs in Different Stains (CGNReg) | 2023 | Translation-based coarse-to-fine deformable serial alignment | PMC10193019 |
| Virchow2: Scaling SSL Mixed-Magnification Models in Pathology | 2024 | Top tile encoder; mixed-magnification ideal for macro/low-mag features | arXiv 2408.00738 |
| UNI: General-Purpose SSL Model for Computational Pathology | 2023, Nat. Med. | Default pathology backbone; strong frozen features for seg/QC | arXiv 2308.15474 |
| LazySlide: accessible & interoperable WSI analysis | 2026, Nat. Methods | Newest end-to-end WSI tooling; fastest path to a pipeline | s41592-026-03044-7 |

*Synthesis add-on differentiators:* UNIStainNet (FM-guided H&E→IHC virtual staining, arXiv 2603.12716); PixCell generative FM (arXiv 2506.05127).

### GitHub repos
- **mahmoodlab/TRIDENT** — github.com/mahmoodlab/trident — WSI processing: reads MRXS via OpenSlide, tissue seg, patching, FM features (UNI/UNI2/Virchow2/GigaPath). One-stop pipeline backbone.
- **MWod/DeeperHistReg** — github.com/MWod/DeeperHistReg — packaged ACROBAT-2023-winning registration. Primary baseline.
- **MathOnco/VALIS** (`valis-wsi`) — github.com/MathOnco/valis — multi-slide registration + serial-section stacking + warped OME-TIFF export; reads MRXS via Bio-Formats/OpenSlide. Strongest stitching/3D-stack tool.
- **openslide/openslide-python** — github.com/openslide/openslide-python — canonical MRXS/MIRAX reader (~5k/~500★); `openslide-bin` ships prebuilt Windows binaries.
- **mrxs-reader** (PyPI) — pure-Python MRXS parser, no compiled deps; Windows fallback.
- **glencoesoftware/bioformats2raw** + **raw2ometiff** — MRXS → OME-TIFF/Zarr; reliable route around the libvips MRXS "only first tile" bug (libvips#1862).
- **LazySlide**, **mahmoodlab/CLAM**, **HEST**, **GrandQC** — tissue seg + QC (GrandQC is CPU-friendly).
- **open-pathology/awesome-pathology** — curated index of the above.

### Datasets
| Name | Access | Size / notes |
|---|---|---|
| **ACROBAT** (acrobat.grand-challenge.org) | free, registration | ~4,200+ breast-cancer WSIs, multi-stain (H&E+IHC), landmarks. Closest oncology analog. |
| **ANHIR** (anhir.grand-challenge.org) | free | ~480 pairs, 8 tissue/stain types, expert landmarks for rTRE. Standard benchmark. |
| **HyReCo** | free | restained-slide pairs, cell-level GT (used in RegWSI eval). |
| **CAMELYON16/17** | free | ~1,000 breast lymph-node WSIs, lesion masks. Tissue-seg practice. |
| **TCGA** (portal.gdc.cancer.gov) | free | tens of thousands of diagnostic H&E WSIs, many cancer types. |
| **HISTAI** (arXiv 2505.12120) | free (HF) | open large-scale WSI dataset incl. MRXS-era scanners. |
| **HEST-1k** (MahmoodLab, HF) | free | WSI + spatial transcriptomics. |
| FM weights (HF) | gated/free | `MahmoodLab/UNI`, `MahmoodLab/UNI2-h` (681M), `paige-ai/Virchow2` (632M), `prov-gigapath/prov-gigapath`, `MahmoodLab/CONCH`. |

### Evaluation metrics
- **Registration (primary): rTRE** = landmark TRE / image diagonal; report Median-of-Medians + Average-of-Averages (ACROBAT/ANHIR). SOTA ACROBAT'23 ≈ MMrTRE 0.0017, AArTRE 0.0044. Plus robustness/success rate, runtime.
- **Stitching/mosaic:** overlap SSIM/NCC, seam error, fraction of fragments correctly placed.
- **Tissue segmentation:** Dice / IoU, pixel accuracy, boundary F-score.
- **Synthesis (virtual staining/super-res):** SSIM, PSNR, FID/KID, FM-feature distance, pathologist preference.
- **3D reconstruction:** inter-slice rTRE/consistency, z-coherence, volume smoothness.

---

## Track B — Registry Forecasting & Survival

### Papers
| # | Title | Year/Venue | Why it matters | ID |
|---|---|---|---|---|
| 1 | SurvTRACE: Transformers for Survival w/ Competing Events | 2022, ACM-BCB | Transformer for tabular survival; validated on **SEER (470k)** — the registry setting; interpretable | arXiv 2110.00855 |
| 2 | SurvPFN: Foundation Models for Survival Predictions | 2026 | Tabular FM (TabPFN-style) for survival; zero-tuning; newest SOTA direction | arXiv 2606.04564 |
| 3 | Deep Learning for Survival Analysis: A Review | 2023/24, AIR | Canonical taxonomy; frame the problem, pick baselines | arXiv 2305.14961 |
| 4 | Stop Chasing the C-index | 2025 | C alone is misleading; use calibration + IBS + D-calibration | arXiv 2506.02075 |
| 5 | Let the Experts Speak: MoE Survival Heads | 2025 | MoE heads improve discrimination + calibration jointly | arXiv 2511.09567 |
| 6 | NeuralSurv: Bayesian Uncertainty for Deep Survival | 2025 | Calibrated uncertainty — a differentiator for clinical judges | arXiv 2505.11054 |
| 7 | DeepSurv: Cox PH Deep NN | 2018, BMC MRM | Foundational deep-Cox; still top-3 on small/medium data. Mandatory baseline | arXiv 1606.00931 |
| 8 | DeepHit: DL for Survival w/ Competing Risks | 2018, AAAI | Discrete-time, native competing-risks. Caveat: weak calibration at small n | github.com/chl8856/DeepHit |
| 9 | From Tables to Time: TabPFN-v2 > Specialized Forecasters | 2025 | Tabular FM tops GIFT-Eval; lets forecasting use FM + feature eng. | arXiv 2501.02945 |
| 10 | Beyond Cox: ML under non-PH and non-linear survival | 2025, CMPB | Where ML beats Cox (non-PH/non-linear) and where it doesn't (heavy censoring) | S001048252501529X |

*Registry-applied exemplars:* SEER colorectal prognosis (PMID 40545536); TNBC DL survival (PMID 40826162); explainable ML SEER bladder mortality (PMID 40119324). *Forecasting:* lung cancer incidence to 2035, 40 countries (PMID 36800235, APC); liver cancer trend+forecast (PMID 39939576).

### GitHub repos
- **sebp/scikit-survival** — ~1.2k★ — sklearn-compatible CoxPH/CoxNet/RSF/**Gradient Boosting Survival**, C-index/IBS. Fastest strong baselines.
- **havakv/pycox** — ~850★ — PyTorch **DeepSurv, DeepHit, Cox-Time, PC-Hazard, MTLR** + bundled dataset loaders. Deep-learning workhorse.
- **CamDavidsonPilon/lifelines** — ~2.4k★ — classical KM/Cox/AFT + calibration diagnostics. Best for EDA.
- **autonlab/auton-survival** — ~360★ — Deep Survival Machines / Deep Cox Mixtures, counterfactuals, phenotyping. Non-PH mixtures.
- **RyanWangZf/SurvTRACE** — ~200★ — reference transformer + SEER/competing-events pipelines. Near drop-in.
- **Novartis/torchsurv** — ~100★ — lightweight PyTorch loss/metric lib (Cox, Weibull, C-index, AUC, Brier).
- **PriorLabs/TabPFN** (TabPFN-2.5 arXiv 2511.08667; TabPFN-TS arXiv 2501.02945) — tabular FMs for both survival features and forecasting.

### Datasets
| Name | Access | Size / notes |
|---|---|---|
| **SEER** | free w/ DUA | On-point registry analogue; ~470k+ patients; ICD-O site/histology/stage. |
| **METABRIC** | open (cBioPortal) | ~1,980 breast-cancer; clinical + expression. Bundled in pycox. |
| **SUPPORT** | public (pycox) | ~8,873 critically-ill; OS. |
| **GBSG/Rotterdam** | public (pycox) | ~2,232; recurrence-free + OS. |
| **FLCHAIN** | public (pycox) | ~7,874; all-cause mortality. |
| **TCGA clinical** | open (GDC/cBioPortal) | pan-cancer clinical + OS/PFS; multimodal option. |
| **SurvSet** (PyPI) | public | meta-collection of 70+ standardized survival datasets (used by SurvPFN). |
| **GBD 2021 / CI5 (IARC)** | public | incidence time-series for the forecasting sub-track. |

### Evaluation metrics
- **Harrell's C-index** — rank concordance; inflated under censoring, ignores calibration.
- **Uno's C-index (IPCW)** — censoring-adjusted; preferred for registries.
- **Time-dependent / cumulative-dynamic AUC(t)** — discrimination at 1/3/5-yr horizons.
- **Integrated Brier Score (IBS)** — proper scoring of calibrated probability; penalizes overconfidence (DeepHit weak here).
- **D-calibration / calibration curves** — 2025 literature insists on this, not C alone.
- **IPCW-weighted NLL** — censoring-aware training objective.
- **Competing risks:** cause-specific C-index, cumulative incidence function (CIF) / Fine-Gray metrics.
- **Forecasting:** MAPE/sMAPE, RMSE on held-out future years, APC fit + prediction intervals.

> **Winning recipe:** report Uno-C **and** IBS **and** calibration together — an oncology-center jury cares about calibrated absolute risk, not just ranking.

---

## Track C — AI Research Assistant (LLMs + Multi-Agent)

### Papers
| Title | Year/Venue | Why it matters | ID |
|---|---|---|---|
| MDAgents: Adaptive Collaboration for Medical Decision-Making | 2024, NeurIPS | Canonical medical multi-agent; adaptive solo-vs-multi; +up to 11.8%. Reference to beat | arXiv 2404.15155 |
| MedAgents: LLMs as Collaborators for Zero-shot Medical Reasoning | 2023, ACL Findings | Founding role-play multi-agent framework; baseline | arXiv 2311.10537 |
| Benchmarking RAG for Medicine (MIRAGE + MedRAG) | 2024, ACL Findings | MIRAGE (7,663 Qs, 5 datasets) + MedRAG (+up to 18%). Eval backbone | arXiv 2402.13178 |
| HealthBench: Evaluating LLMs Towards Improved Human Health | 2025, OpenAI | 5,000 physician convos, 48,562 rubric criteria; rubric LLM-judge. SOTA eval method | openai.com/index/healthbench · PMC12547120 |
| PaperQA / PaperQA2: Retrieval-Augmented Generative Agent | 2023→24, FutureHouse | Agentic RAG over full-text w/ citations; superhuman lit-search. "Research assistant" reference | arXiv 2312.07559 · 2409.13740 |
| STORM / Co-STORM: Writing Wikipedia-like Articles from Scratch | 2024, NAACL/EMNLP | Multi-perspective Q + outline-driven cited synthesis. Report-generation template | arXiv 2402.14207 |
| A Survey on Agentic RAG | 2025 | Taxonomy of reflection/planning/tool-use/multi-agent RAG | arXiv 2501.09136 |
| MedAgentBoard: Multi-Agent vs Conventional Methods | 2025 | **Multi-agent does NOT consistently beat a strong single LLM** — must ablate. Protects your design | arXiv 2505.12371 |
| AgentClinic: Multimodal Agent Benchmark in Simulated Clinics | 2024 | Interactive diagnostic eval; cognitive-bias effects | arXiv 2405.07960 |
| Expert-Guided LLMs for CDS in Precision Oncology | 2024, JCO Prec. Onc. | Directly on-topic for Petrov; molecular-tumor-board decision support | PMID 39475661 · DOI 10.1200/PO-24-00478 |

*Supporting:* LLM-CDSS medication safety, 16 specialties (PMID 40997804); RAG on guidelines (PMID 41161918, 40619525); KG-RAG for portal messages (PMID 40220286); medical RAG scoping review (PMID 41118646).

### GitHub repos
- **Future-House/paper-qa** — ~7k★ — agentic RAG over PDFs w/ grounded citations. Closest off-the-shelf base.
- **stanford-oval/storm** — ~10k★+ — knowledge curation → cited long-form reports.
- **langchain-ai/langgraph** — stateful graph orchestration (planner/critic/writer, checkpoints, human-in-loop). Best for auditable medical workflows.
- **microsoft/autogen** — conversational multi-agent; fast for debate/critic patterns.
- **crewAIInc/crewAI** — role-based agents; fastest to demo.
- **run-llama/llama_index** — indexing/retrieval + agent workflows.
- **explodinggradients/ragas** — RAG eval (faithfulness, relevancy, context precision/recall). Drop-in harness.
- **Teddy-XiongGZ/MedRAG** + **/MIRAGE** — medical RAG toolkit + MIRAGE runner. Medical-eval backbone.
- **mitmedialab/MDAgents** — official NeurIPS'24 impl to fork.
- **epfLLM/meditron** — ~2.1k★ — open medical LLM suite + eval.
- **stanfordnlp/dspy** — programmatic prompt/pipeline optimization; "eval-driven design" edge.
- Curated: **AI-in-Health/MedLLMsPracticalGuide**, **AIM-Research-Lab/Awesome-AI-Agents-Medicine**.

*Open medical LLMs (HF, if avoiding APIs):* `aaditya/Llama3-OpenBioLLM-70B`, `epfl-llm/meditron-70b`, `BioMistral/BioMistral-7B`.

### Datasets / benchmarks
| Name | Access | Notes |
|---|---|---|
| **MIRAGE** | free (GitHub) | medical RAG benchmark, 7,663 Qs / 5 datasets, zero-shot. |
| **MedQA (USMLE)** | free (HF `bigbio/med_qa`) | 4-option exam QA. |
| **PubMedQA** | free (HF `qiaojin/PubMedQA`) | yes/no/maybe over abstracts. |
| **MedMCQA** | free (HF `openlifescienceai/medmcqa`) | ~194k MCQ. |
| **MMLU-Med** | free | medical subset of MMLU. |
| **BioASQ** | free for research | biomedical semantic QA + IR. |
| **HealthBench** | free (openai/simple-evals) | 5,000 physician convos + rubrics. |
| **AgentClinic / AI Hospital / MedAgentBoard** | free | interactive/agentic eval environments. |
| Corpora | free | PubMed/PMC (NCBI E-utilities), StatPearls, Textbooks (MedRAG); guidelines NCCN/ESMO/RUSSCO. |

### Evaluation metrics
- **Retrieval:** recall@k, precision@k, MRR, nDCG, context precision/recall (RAGAS).
- **Groundedness/faithfulness:** RAGAS faithfulness, claim-level citation-support rate, hallucination rate.
- **Answer quality:** accuracy on MedQA/PubMedQA/MMLU-Med/MIRAGE; answer relevancy.
- **LLM-as-judge / rubric:** HealthBench-style physician rubric; pairwise win-rate vs single-LLM.
- **Safety:** contraindication/drug-interaction error rate, refusal appropriateness, calibration.
- **System:** latency, token cost/query, ablation deltas (multi-agent vs single vs no-RAG — answers MedAgentBoard's critique).
