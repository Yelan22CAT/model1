# 46 — Outcome-Weighted AI Use & Minimum-Sufficient Compute

## Purpose

Do not treat visible AI consumption as a proxy for competence.

Token volume, number of agents, tool-call count, model price tier, context size and runtime are **resource-consumption variables**. They may be necessary for a difficult task, but by themselves they do not establish better judgment, better output, higher productivity or greater business value.

This method uses **minimum-sufficient compute**: start with the simplest architecture that can meet the task's quality and risk requirements, then increase model capability, context, tools, agents or human review only when the added complexity has a defensible marginal benefit.

## Core position

```text
AI consumption != AI capability
AI capability != useful outcome
More agents != better orchestration
More tokens != better judgment
Premium model != best task fit
Higher utilization != higher productivity
```

The opposite extreme is also wrong:

```text
Lower token use != automatically better
Cheaper model != automatically sufficient
Fewer agents != automatically safer
```

The target is **fit-for-purpose value**, not maximum or minimum consumption.

## Minimum-sufficient architecture

```text
Define the task and consequence
→ establish a simple baseline
→ use deterministic/rule-based handling where sufficient
→ use one suitable model where sufficient
→ add tools or specialist models only for missing capability/evidence
→ add agentic coordination only when dynamic delegation is actually useful
→ increase human/specialist review as consequence and uncertainty rise
→ verify the real outcome
→ de-escalate complexity when it no longer earns its cost
```

A task count does not imply an agent count. A long context does not imply a better decision. A frontier model is not automatically the right default for routine work.

## Compute follows uncertainty and consequence

A practical escalation rule is:

> **Compute follows uncertainty and consequence.**

Increase effort when one or more of these rise:

- ambiguity or missing evidence;
- domain novelty or distribution shift;
- irreversible external effects;
- financial, safety, privacy or permission impact;
- disagreement between credible sources or models;
- weak recovery/rollback paths;
- need for independent technical or human verification.

Keep the path lightweight when the task is routine, reversible, well-specified and easily checked.

## Measure outcomes, not consumption theater

For comparable tasks, review at least:

- validity/correctness of the result;
- decision usefulness;
- independently verified outcome where available;
- error and rework rate;
- latency;
- total model/tool cost;
- human review burden;
- orchestration complexity;
- recoverability and rollback cost;
- residual uncertainty.

A useful shorthand is:

```text
Outcome efficiency
= useful, verified result
  / (compute + time + orchestration + review + rework)
```

This is a framing device, not a universal numerical KPI. Different tasks require different quality floors and risk controls.

## Tokenmaxxing boundary

"Tokenmaxxing" can describe a culture in which heavy model usage is treated as evidence of AI fluency. This method rejects that inference.

High token or agent usage can be justified when it buys measurable quality, coverage, evidence or risk reduction. It becomes waste when additional calls mainly create duplicated research, self-referential review, coordination overhead, retry loops or outputs that no accountable person uses.

The goal is not to look AI-native. The goal is to produce a better, verifiable outcome with proportionate resources.

## Relationship to autonomy

Autonomy should scale only when the task benefits from it.

```text
Can add an agent != need an agent
Can use a larger model != should use a larger model
Can spend more tokens != value was created
```

For consequential boundaries, retain explicit authority, evidence, rollback and Human Final requirements. Minimum-sufficient compute does not weaken safety or review obligations.

## Public-safe example

A recurring low-risk classification task may be handled by a deterministic rule or compact model if measured quality is sufficient. A novel, ambiguous and high-consequence case may justify a stronger model, retrieval, multiple tools, specialist review and a human approval boundary.

The difference is driven by **task need**, not by a cultural preference for visibly high AI consumption.

## Boundary

This is a public design principle and portfolio method, not a benchmark claim, vendor ranking, cost forecast, production deployment rule or recommendation to minimize compute at the expense of quality. Exact internal thresholds, private workflows and case histories remain outside the public repository.
