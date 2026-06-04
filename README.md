# SmartOps

Evidence-grounded AI analyst architecture for business data analysis.

SmartOps is a public showcase for a private research and engineering project:
an AI digital worker that analyzes business datasets without letting free-form
LLM prose become the authority for numbers.

The core idea is simple:

> Tools compute. LLMs judge. Reports cite verified facts.

This repository summarizes the architecture described in the SSRN working paper:

> Hsu, Weijin (April 2026). *LLM-Guided Data Analysis with Deterministic Safety
> Nets: An Anti-Hallucination Framework for Supply Chain Decision Support.*
> SSRN Working Paper. DOI: [10.2139/ssrn.6538460](https://doi.org/10.2139/ssrn.6538460)

The full implementation is private. This public repository is intentionally
sanitized: it contains the architecture, demo narrative, evaluation summary,
and reproducibility boundaries, but not customer data, provider credentials,
internal diagnostics, or proprietary runtime code.

## Status

Current private implementation status:

```text
v2.0 - formal-report authority slice
```

This means the tested formal-report path is structured and evidence-governed:

- tools produce artifacts and facts,
- facts are normalized into FactPackets,
- specialists propose StructuredClaims,
- the Reviewer emits structured objections,
- Lead Analyst ranks and prioritizes rather than writing authoritative numbers,
- a deterministic compiler renders the customer-facing report,
- Claim Validation, Delivery Gate, and Customer Readiness Review block unsafe output.

This does **not** mean the whole product is production-ready or fully native v2.
Legacy tool emitters still exist in the private implementation and are isolated
behind FactPacket normalization and fail-closed gates.

## Why This Matters

LLMs are useful at understanding messy schemas and writing explanations, but
they are unreliable at business arithmetic. Common failure modes include:

- calling revenue "margin" or "profit",
- treating an aggregate row as a single transaction,
- describing a delta as a current level,
- summing dates, IDs, or category codes,
- inventing benchmarks or causal explanations,
- citing correct numbers with the wrong business meaning.

SmartOps is designed to make those failures visible and blockable.

## Architecture

![SmartOps architecture](docs/assets/smartops-architecture.svg)

```text
Raw data
-> typed tool execution
-> artifacts and FactPackets
-> StructuredClaims / DecisionBriefIR
-> deterministic report compiler
-> Claim Validation / Delivery Gate
-> Customer Readiness Review
-> manager-readable report, workbook, chart, or diagnostic output
```

The product boundary is:

- **Tools may compute:** profiling, cleaning, joins, aggregates, forecasting,
  anomaly detection, charts, and raw-data recompute.
- **LLMs may judge:** interpret evidence, prioritize findings, propose caveats,
  and write qualitative recommendations.
- **LLMs must not compute:** KPIs, variances, percentages, forecasts, or
  unsupported causal claims in prose.

## What A Demo Shows

A controlled demo should show the analyst workflow, not claim full autonomy:

1. Upload or select a business dataset.
2. The agent selects tools and computes evidence.
3. Specialists read the same evidence dossier and propose structured claims.
4. Reviewer objections are resolved or quarantined.
5. The formal report is compiled from approved facts.
6. Unsupported conclusions are separated from supported findings.
7. Gate status and readiness status remain visible.

See [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md).

## Current Demonstration Slice

The strongest current private evidence is a scoped formal-report slice:

- Kimi + DeepSeek provider-pure E2E on three datasets.
- Deterministic report authority rather than raw LLM Markdown authority.
- Claim Validation, Delivery Gate, and Customer Readiness Review all participate.
- Raw-data spot recompute was used for displayed critical metrics.
- Diagnostics are persisted privately for replay and audit.

This supports a **competition demo** or **technical walkthrough**. It should not
be described as a fully customer-ready production system.

## Example Domains

The private implementation has been exercised on:

- sales and profitability diagnostics,
- EMS / ODM manufacturing operations,
- procurement and supplier performance,
- inventory and demand planning,
- forecast readiness and chart-ready artifacts.

The initial product wedge is supply-chain operations for manufacturing,
including EMS / ODM companies.

## Repository Contents

```text
README.md                         public positioning
CITATION.cff                      citation metadata
LICENSE                           MIT license for this showcase content
SECURITY.md                       public repo safety policy
docs/ARCHITECTURE.md              architecture overview
docs/DEMO_SCRIPT.md               suggested competition/demo narrative
docs/EVALUATION_SUMMARY.md        scoped evidence and caveats
docs/REPRODUCIBILITY.md           what is public vs private
docs/assets/smartops-architecture.svg
```

## What Is Not Included

This public showcase does not include:

- private production source code,
- provider API keys or routing configuration,
- customer or proprietary datasets,
- local task databases,
- internal Codex / Claude diagnostics,
- prompt traces or long-running repair logs,
- full replay fixtures,
- private competition strategy.

Those materials stay in the private development repository.

## Reproducibility Boundary

The paper and this repository document the method and system boundary. The
private implementation, evaluation specifications, and supplementary artifacts
may be shared selectively upon reasonable request when appropriate.

For details, see [docs/REPRODUCIBILITY.md](docs/REPRODUCIBILITY.md).

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Demo script](docs/DEMO_SCRIPT.md)
- [Evaluation summary](docs/EVALUATION_SUMMARY.md)
- [Reproducibility boundary](docs/REPRODUCIBILITY.md)

## Citation

If you reference this work, cite the SSRN paper:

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

## License

The content in this showcase repository is released under the MIT License.
The SSRN working paper retains its own copyright as posted.
