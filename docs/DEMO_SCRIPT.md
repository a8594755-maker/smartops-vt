# Demo Script

This script is intended for a competition or technical walkthrough.

## Positioning

Open with the product claim:

> SmartOps is an evidence-grounded AI analyst. It computes facts with tools,
> converts them into structured claims, compiles a formal report
> deterministically, and blocks unsupported conclusions.

Avoid saying:

> This is a fully autonomous customer-ready analyst for every dataset.

The accurate claim is:

> This is a controlled demo of the formal-report authority slice.

## Five-Minute Walkthrough

### 1. Show the problem

Explain that normal LLM analytics can fail in subtle ways:

- correct number, wrong meaning,
- unsupported causality,
- weak sample promoted as a top finding,
- internal diagnostics mixed into a customer report.

### 2. Show the pipeline

Walk through the flow:

```text
Upload data
-> tool selection
-> deterministic tools
-> FactPackets
-> StructuredClaims
-> Reviewer objections
-> deterministic compiler
-> gates and readiness
```

### 3. Show a report

Use a prepared dataset, not an untested live surprise.

Recommended demo datasets:

- sales profitability and fulfillment diagnostic,
- EMS / ODM manufacturing quality containment diagnostic,
- forecast-readiness and chart artifact demo.

Show that the report has:

- a clear bottom line,
- cited facts,
- unsupported conclusions separated,
- limitations written as decision caveats,
- gate/readiness status visible.

### 4. Show why the gates matter

Explain that SmartOps does not treat "task done" as "report ready."

If raw-data verification is pending, the system should say so. That is a product
feature, not a weakness.

### 5. Close with the architecture

End with:

> The main contribution is not a prettier chatbot report. The contribution is
> the evidence boundary: tools compute, LLMs judge, compilers publish, and gates
> decide readiness.

## Suggested Demo Language

Use:

> The report is generated from approved evidence, not from raw LLM Markdown.

Use:

> The system can block or downgrade a report when evidence is insufficient.

Do not use:

> The system is always customer-ready.

Do not use:

> The LLM analyzed the spreadsheet by itself.

## Demo Checklist

Before recording or presenting:

- Use a recently verified task.
- Make sure the backend service is online.
- Use English product mode unless localization is intentional.
- Confirm internal diagnostics are separated from the formal report.
- Confirm provider/model routing is honestly labeled.
- Confirm charts and workbooks use approved facts, not new LLM-generated values.
- Confirm readiness wording is not overclaiming.
