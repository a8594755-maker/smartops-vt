# Evaluation Summary

This public summary describes the evaluation boundary without exposing private
task traces, datasets, diagnostics, or provider credentials.

## Paper-Level Evaluation

The SSRN working paper reports a four-layer anti-hallucination architecture:

1. column role detection,
2. sandboxed computation,
3. metric contract and quarantine,
4. fact-grounded synthesis.

The paper reports evaluation across 10 datasets spanning sales, procurement,
supply chain, EMS / ODM manufacturing, and financial statement formats.

## Current Private Implementation Evidence

The private implementation has progressed beyond the paper baseline into a
v2.0 formal-report authority slice.

The strongest current evidence is:

- provider-pure Kimi + DeepSeek E2E on three datasets,
- structured specialist claims,
- structured Reviewer objections,
- deterministic formal report compiler,
- Claim Validation,
- Delivery Gate,
- Customer Readiness Review,
- raw-data spot recompute for important displayed metrics,
- persisted diagnostics for replay and audit.

## What This Supports

This supports:

- a controlled competition demo,
- a technical architecture walkthrough,
- a research demonstration of evidence-grounded analyst agents,
- discussion with potential advisors, reviewers, or collaborators.

## What It Does Not Yet Support

This does not yet support a blanket claim that:

- every workflow is full production-ready,
- every dataset produces a customer-ready report,
- every tool is native typed v2,
- every artifact publisher is complete,
- provider parity is proven for all product surfaces.

## Known Open Work

Remaining work includes:

- native `ToolSpec -> FactPacket` execution for every tool,
- broader provider-parity testing,
- full raw-data verification artifacts persisted into readiness state,
- PDF / PPTX / Excel publishing hardening,
- broader human evaluation of report quality,
- more public reproducibility artifacts that do not expose private data or
  internal diagnostics.
