# Architecture

SmartOps is an evidence-grounded analyst-agent architecture.

The design goal is not to make an LLM "act confident." The goal is to make the
system produce manager-readable analysis only when the underlying evidence is
typed, cited, and validated.

## Core Principle

```text
Tools compute.
LLMs judge.
Compilers publish.
Gates decide readiness.
```

## Target Flow

```text
Raw data
-> deterministic profiling / cleaning / analysis tools
-> artifacts
-> FactPackets
-> StructuredClaims
-> Reviewer objections
-> DecisionBriefIR
-> deterministic report compiler
-> Claim Validation
-> Delivery Gate
-> Customer Readiness Review
```

## Why Not Let The LLM Write The Report Directly?

Free-form report writing creates two risks:

1. The LLM may invent numbers.
2. The LLM may cite a correct number with the wrong meaning.

The second failure is more dangerous because it can pass a simple citation
check. Examples:

- a revenue value described as margin,
- a baseline share described as a current share,
- a change in percentage points described as an absolute level,
- an anomalous-subset concentration described as a global concentration.

SmartOps avoids this by separating evidence, claim construction, review, and
publishing.

## FactPacket

A FactPacket is a validated factual unit. It carries the number, source,
method, unit, semantic role, and citation identity needed for downstream claims.

Examples of semantic roles:

- level
- count
- share
- rate
- delta
- prior level
- current level
- diagnostic warning

The report compiler uses those roles to choose safe wording. For example, a
delta should be rendered as "changed by X percentage points," not "is X
percentage points."

## StructuredClaims

Specialist agents do not get to publish the final report directly. They propose
structured claims that cite FactPackets and include limitations.

A claim can be promoted only if it survives review, validation, and compilation.

## Reviewer Objections

Reviewer output is structured, not only prose. Objections can be:

- unresolved blocker,
- resolved correction,
- advisory,
- quarantined unsupported claim.

This prevents the final report from ignoring a Reviewer objection that was
already detected.

## Deterministic Compiler

The compiler owns customer-facing formal output. It should:

- render only approved claims,
- choose wording from semantic roles,
- separate unsupported conclusions,
- keep internal diagnostics out of the formal report,
- preserve fact tags or evidence references,
- fail closed if required inputs are missing.

## Readiness Gates

SmartOps distinguishes lifecycle completion from report readiness.

A task can finish execution while the report remains blocked, draft-only, or
pending raw-data verification.

Important readiness checks include:

- claim validation,
- formal report contract,
- delivery quality gate,
- customer readiness review,
- fallback audit,
- raw-data recompute for critical displayed numbers.

## Current Implementation Boundary

The private implementation has a v2.0 formal-report authority slice. That means
the formal report path is structured and compiler-owned for the tested demo
scope.

It is not yet whole-native v2. Some tools still emit legacy artifacts that are
normalized into FactPackets. Those bridge paths are allowed only when visible,
auditable, and fail-closed.
