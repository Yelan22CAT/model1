# Method 48 — Consequence-Bearing AI Work Acceptance Gates

## Purpose

Treat AI-generated work as a candidate output, not as completed work, until consequence-bearing parts pass the checks appropriate to the task.

## Core distinctions

- `Generated != Verified != Approved != Reality-valid`
- `Fluent Language != Executable Semantics`
- `Model Arithmetic != Deterministic Arithmetic Verification`
- `AI Self-Review != Independent Review`
- `Human Presence != Meaningful Human Review`
- `Brand Reputation != Acceptance Evidence`
- `Premium Model != Automatic Production Readiness`

## Three common failure classes

### 1. Semantic completeness failure

A document may read well while leaving consequential fields vague or missing.

Check, where applicable:

- exact dates and start triggers;
- parties and owners;
- amounts, units, taxes, totals;
- warranty, remedy, termination and exception conditions;
- approval and signature authority;
- conflicts across clauses or fields.

Hold the output when a consequence-bearing field is ambiguous.

### 2. Deterministic verification failure

Do not leave deterministic invariants to probabilistic generation alone.

Use calculators, spreadsheet formulas, code, rule engines or other deterministic systems to independently verify:

- arithmetic;
- totals and subtotals;
- date arithmetic;
- unit conversion;
- formula propagation;
- reconciliation;
- rule-table checks.

> **Use deterministic tools for deterministic invariants.**

### 3. Review-chain failure

For consequential work, this is not a valid production path:

`AI draft -> no independent check -> no consequence-aware human review -> use / sign / submit`

A meaningful reviewer should understand the parts that can materially change cost, obligation, authority, safety, exposure, or recoverability.

## Minimum-sufficient toolchain

> **Compute follows uncertainty and consequence.**

> **Tool strength follows unresolved difficulty; verification strength follows consequence.**

Therefore:

1. Low-consequence, reversible commodity work may use a low-cost adequate model.
2. Difficult residual reasoning may justify stronger models.
3. Deterministic invariants should be verified by deterministic systems rather than simply choosing a larger LLM.
4. High-consequence semantic decisions require appropriate human or domain review.
5. Stronger models may reduce some error probability, but they do not remove acceptance gates.

## Vendor / model selection

> **Brand is a prior; verification is evidence.**

Evaluate the concrete stack rather than assuming production readiness from origin, price, or brand:

- task difficulty;
- model quality;
- source grounding;
- tool use;
- deterministic checks;
- domain review;
- auditability;
- rollback / recovery;
- cost / latency;
- real-world acceptance results.

## Acceptance pipeline

`Define consequence -> AI candidate -> semantic completeness -> deterministic checks -> consistency -> human/domain comprehension -> authorized sign-off -> reality feedback`

## Public boundary

This method does not claim that any country, vendor, or model family is categorically enterprise-ready or enterprise-unready. A bounded low-cost model can be useful if it passes the required acceptance tests; a premium model is not production-safe merely because of brand.
