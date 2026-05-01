# SmartOps — LLM-Guided Data Analysis with Deterministic Safety Nets

An anti-hallucination framework for LLM-driven supply chain analytics. Public showcase of the architecture described in the SSRN working paper.

> **Hsu, Weijin (April 2026).** *LLM-Guided Data Analysis with Deterministic Safety Nets: An Anti-Hallucination Framework for Supply Chain Decision Support.* SSRN Working Paper.
> DOI: [10.2139/ssrn.6538460](https://doi.org/10.2139/ssrn.6538460) · [Read on SSRN](https://ssrn.com/abstract=6538460) · 14 pages, 17 references.

---

## What this is

Large Language Models are increasingly used as autonomous data analysts. They are unreliable for business-critical decisions because they fabricate numbers — a failure mode I call **numerical hallucination**. A misread "Gross Sales" column versus "Net Sales" in a margin calculation can produce a 6.17 percentage-point error that cascades through every downstream conclusion.

SmartOps is a hybrid architecture that uses LLMs for **schema understanding** and **natural-language generation**, while routing every numerical computation through **deterministic code paths**. The premise is simple: **LLMs should understand, not compute**.

This repository is a public showcase of the architecture documented in the SSRN paper. The full production implementation lives in a private repository; source code, evaluation specifications, and supplementary experimental artifacts are available from the author upon reasonable request, per the paper's reproducibility statement.

---

## Four-layer anti-hallucination architecture

```
┌─────────────────────────────────────────────────────┐
│  Layer 1 — Multi-Strategy Column Role Detection     │
│  Company Rules > User Corrections > LLM Auto-Detect │
│  + deterministic safety nets (dtype, priority, %)   │
└──────────────────────┬──────────────────────────────┘
                       │ column roles
┌──────────────────────▼──────────────────────────────┐
│  Layer 2 — Sandboxed LLM Code Execution             │
│  LLM generates pandas → pre-/post-execution checks  │
│  Deterministic fallback if code fails               │
└──────────────────────┬──────────────────────────────┘
                       │ raw metrics
┌──────────────────────▼──────────────────────────────┐
│  Layer 3 — Metric Contract & Quarantine             │
│  Block date-sums, ID-sums, NaN/inf                  │
│  Priority ranking · role-based briefing             │
└──────────────────────┬──────────────────────────────┘
                       │ validated metrics
┌──────────────────────▼──────────────────────────────┐
│  Layer 4 — FACT-Based Synthesis                     │
│  3 specialists (parallel) → reviewer → synthesizer  │
│  All numbers pre-computed; LLM rephrases only       │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
              Verified analytical report
```

### Layer 1 — Column Role Detection
Identifies revenue, cost, quantity, and time columns through a 3-tier priority system: persistent company rules override per-session user corrections, which override LLM auto-detection. Deterministic safety nets prevent string-typed columns from being assigned numeric roles, enforce priority resolution (`net revenue > plain revenue > gross revenue`), and exclude columns with under 30% numeric density.

### Layer 2 — Sandboxed Code Execution
The LLM generates pandas computation code. The sandbox auto-strips `import` statements, rejects file I/O and network calls, and auto-coerces string columns with greater than 30% numeric content to float. Deterministic pre-processing handles Excel serial dates, whitespace, and data-domain detection. Post-execution sanity checks reject results outside plausible bounds (revenue must be positive; margin must lie in [-100%, 100%]; gross margin must not equal revenue). If LLM code fails, a deterministic calculator computes standard KPIs from identified column roles.

### Layer 3 — Metric Contract & Quarantine
Every computed metric receives a canonical ID (`total_revenue`, `margin_pct:Furniture`) with source-column attribution. Quarantine rules use deterministic pattern matching to block aggregations of date columns (`date`, `ship_date`, `order_date`), ID columns (`_id`, `postal`, `order_id`), and invalid values (NaN, infinity). A safelist exempts legitimate date math (`lead_time`, `cycle_time`, `days_of_supply`). In testing, quarantine removed 15-30% of raw metrics per dataset, all of which were demonstrably meaningless.

### Layer 4 — FACT-Based Synthesis
A deterministic function pre-computes factual statements from validated metrics, each prefixed with `[FACT]`. The LLM synthesis prompt enforces: *"Your insight MUST use numbers from `[FACT]` lines. Do NOT round differently, substitute values, or guess numbers. If no `[FACT]` is provided, write a generic structural observation — do NOT invent numbers."* A multi-agent stage runs three specialist agents (Financial, Operations, Risk) in parallel, each receiving only role-relevant facts (~300-2,000 tokens vs 3,500+ in a naive single-prompt approach). A Reviewer cross-checks specialist outputs against the metric contract before a Synthesizer produces the final report.

---

## Evaluation

### Datasets
Ten datasets across four business domains, English and Traditional Chinese column-name conventions:

| # | Dataset | Source | Rows | Cols | Domain |
|---|---|---|---|---|---|
| 1 | eval_golden (6-sheet) | Synthetic | 353 | 12 | Sales+BOM+Inventory |
| 2 | eval_golden (std) | Synthetic | 353 | 12 | Sales |
| 3 | Financial Sample | Microsoft | 700 | 16 | Sales |
| 4 | Sales Records | eforexcel | 100 | 14 | Sales |
| 5 | Superstore | Tableau | 9,994 | 21 | Retail Sales |
| 6 | SC Analytics | GitHub | 35,000 | 18 | Supply Chain |
| 7 | DataCo Supply Chain | Kaggle | 5,000 | 53 | Supply Chain |
| 8 | USAID Procurement | USAID | 5,000 | 33 | Procurement |
| 9 | EMS/ODM Sample | Synthetic | ~500 | var. | Manufacturing (ZH) |
| 10 | Chinese Income Stmt | GitHub | 45 | 17 | Financial Stmt (ZH) |

### KPI computation accuracy (vs hand calculation)
- **Exact match on 8 of 10** datasets.
- DataCo (53 columns): residual error of **0.01 percentage points**, attributable to floating-point precision in the two-step column-detection path.
- USAID and EMS/ODM correctly identified as non-sales domains and analyzed with domain-appropriate KPIs.
- Chinese Income Statement correctly rejected as an unsupported transposed format, with an explanation generated in the user's language.

### Synthesis quality across system versions

```
Score
 9 │                                          * v16 (8.7)
   │       * v4    * v5 (8.4)        * v15
 8 │   * v3                  * v13
   │ * v2              * v10 * v12
 7 │ * v1
   │            * v8
 6 │            * v7
   │      * v9
 5 │
   │             * v14 (crash)
 3 │
   └────────────────────────────────────────> Time
```

Synthesis quality rose from **6.0/10** (naive LLM-computes-everything baseline) to **8.7/10** (final hybrid architecture) across **16 system versions and 33 documented experiments**, including **3 failed architectures reported as negative results** (`[[Reference]]` placeholders, JSON enum constraints, micro-call synthesis).

### Ablation study — every layer matters

| Layer removed | Datasets affected | Typical error |
|---|---|---|
| Column priority (L1) | 3 of 10 | Revenue off by 7.7%-99.97% |
| Sandbox pre-proc (L2) | 2 of 10 | Lead time = 0.00; dtype errors |
| Metric quarantine (L3) | All 10 | 15-30% metrics meaningless |
| FACT synthesis (L4) | All 10 | Fabricated benchmarks, wrong claims |

### End-to-end pipeline performance
On the `eval_golden` dataset (353 rows, 7 tools chained: cleaning, forecast, BOM explosion, anomaly detection, KPI computation, supply plan, risk scoring):
- Wall-clock time: **41.7 seconds**
- LLM calls: **8-11**
- Deterministic overhead: **<1 second**
- Artifacts produced: **7** (one per tool)

The pipeline is dominated by LLM API latency. Deterministic steps add less than one second total.

---

## Three principles

The empirical work supports three transferable principles for hybrid LLM systems:

1. **LLMs should understand, not compute.** Column role detection and domain classification leverage LLM strengths; KPI arithmetic must be deterministic.
2. **Constrain the input, not the output.** Limiting the information available to each LLM call (300-2,000 tokens of validated facts) is more effective than imposing output-format constraints. Three failed experiments (v7-v9) demonstrate that output-format constraints regressed quality below the simpler v5 architecture.
3. **Every free-text channel leaks fabricated numbers.** If an LLM has a string field where it can write prose, it will eventually embed fabricated statistics. The only reliable defense is pre-computing all numbers and restricting the LLM to rephrasing.

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 7, Tailwind CSS, Recharts |
| Backend | FastAPI, Python 3.11, Pydantic, async/await |
| Persistence | SQLite (local) or PostgreSQL via Supabase (cloud), single-env-var switch |
| LLM providers | DeepSeek, Kimi K2, OpenAI, Google Gemini, Anthropic Claude (via single abstraction) |
| Forecasting | LightGBM, XGBoost, Prophet, ETS (statsmodels), Chronos foundation model |
| Patterns | Agentic orchestration · Tool-use / function calling · Multi-agent specialist + reviewer + synthesizer · Eval-driven development with golden datasets |

---

## Limitations (acknowledged in the paper)

1. **LLM dependency for column detection.** Novel data formats with entirely non-standard column names would require user intervention.
2. **Evaluation scale.** Ten datasets, while spanning diverse domains, are insufficient for statistical significance claims.
3. **Language coverage.** Column detection relies on English and Chinese keyword sets. Other languages would require additional synonym dictionaries.
4. **Synthesis quality ceiling.** The 8.7/10 score indicates room for improvement, particularly in causal reasoning.
5. **Evaluation methodology.** Quality scores are based on structured self-evaluation rather than blinded multi-rater human evaluation. Future work should incorporate independent raters.

---

## Repository scope

This is a **public showcase**. It mirrors the architecture documented in the paper but does not include:

- Production data-cleaning pipelines tuned for specific customer schemas
- Customer datasets, internal benchmarks, or proprietary metric definitions
- The broader product surface built around the core architecture (manager workspace, task queue, general-purpose agentic interface)

Per the paper's reproducibility statement, source code, evaluation specifications, and supplementary experimental artifacts are available **upon reasonable request**.

---

## Citation

If you reference this work, please cite the SSRN paper:

```bibtex
@misc{hsu2026llmguided,
  title  = {LLM-Guided Data Analysis with Deterministic Safety Nets:
            An Anti-Hallucination Framework for Supply Chain Decision Support},
  author = {Hsu, Weijin},
  year   = {2026},
  month  = {April},
  note   = {SSRN Working Paper},
  doi    = {10.2139/ssrn.6538460},
  url    = {https://ssrn.com/abstract=6538460}
}
```

---

## Author

**Weijin Hsu**
Department of Business Information Technology
Virginia Polytechnic Institute and State University
weijin@vt.edu

---

## License

The code in this showcase repository is released under the **MIT License**. The accompanying SSRN working paper retains its own copyright as posted.
