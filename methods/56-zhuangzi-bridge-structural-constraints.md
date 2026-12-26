# Zhuangzi-Inspired Structural Constraints for AI Reasoning

Status: `Public Method Interface / Research Preview / Not Production Ready`

This method turns a set of Zhuangzi-inspired reasoning cautions into explicit, reviewable constraints. It does **not** claim that a classical text has been converted into software, that one interpretation is authoritative, or that a model has absorbed a whole book.

## Why this exists

Reasoning systems often fail by treating a temporary frame as the whole situation, a label as the thing itself, or an apparent capability as permission to act. Natural-language reminders are easy to forget. A typed record can make the reminder visible at the point where a claim is reviewed.

## Twelve structural checks

1. **Frame is not the whole.** Every observation is bounded by a viewpoint, time and scope.
2. **Name is not referent.** A label must not silently replace the thing it names.
3. **State at time _t_ is not essence.** A snapshot must not become a permanent identity claim.
4. **Usefulness is contextual.** Use and non-use vary with purpose, time and side effects.
5. **Known, inferred and unknown stay separate.** Missing evidence must remain visible.
6. **Fluent explanation is not demonstrated capability or correctness.**
7. **Check structure before adding compute, agents or intervention.**
8. **Can act is not may act, and may act is not should act.**
9. **Tool is not goal.** Optimizing a proxy can defeat the underlying purpose.
10. **Use the smallest sufficient governance structure.**
11. **Multiple viewpoints do not erase evidence, causality or protection duties.**
12. **Non-action must be distinguished from neglect, delay and abandonment.**

## Six tensions that must remain visible

- Multiple perspectives vs. independent evidence.
- Minimal intervention vs. protection of life, rights, property and safety.
- Humility about language vs. the need for an audit trail.
- Contextual usefulness vs. measurable harm and resource limits.
- Philosophical reflection on life and death vs. real-world life safety.
- Resistance to institutional capture vs. reliable standards and independent verification.

These are not contradictions to be erased. They are review pairs. A decision that invokes one side must show why it has not silently discarded the other.

## Minimal typed form

The private research implementation uses versioned records with explicit fields for:

- semantic dependencies;
- limiting constraints;
- review priority;
- a hard action-authority bit.

The public invariant is simple:

```text
claim -> dependencies -> constraints -> review
MAY_ACT = false
```

A method record can organize reasoning. It cannot grant itself real-world authority.

## Review workflow

1. State the source scope and interpretation boundary.
2. Separate observation, interpretation, authorization and method status.
3. Map the applicable structural checks and counter-tensions.
4. Resolve dependency closure before accepting a promoted method status.
5. Run counterexamples and migration checks.
6. Leave consequential action to an independently authorized gate and human final judgment.

## Stage 2 — bounded operational review

A later method-level Full-Push specifies a non-executing audit record. A review packet names the goal, frame, referent, known/inferred/unknown evidence, context, constraints, candidate action, authorization and safety state, rollback, reality acceptance, active structural checks and tensions, and the human final decision. Missing evidence or authorization stays visible.

The audit has only two outcomes: `ADMIT_FOR_HUMAN_REVIEW` and `REJECT`. Admission permits human review; it is never `EXECUTE`. If a consequential packet lacks an identified referent, independent acceptance, a credible recovery path or a safety gate, the local rule rejects it. All method projections keep `MAY_ACT = false`.

Recorded local baseline and Stage 2 tests passed in their defined cases, including negative and ablation checks. Those results do not establish field performance, scholarly interpretation, security certification or production admission. The private Python reference implementation and Bridge 0.2 records remain engineering candidates. The existing forged-witness blocker and training/production holds remain active.

## What this method does not establish

- no whole-book ingestion claim;
- no model-weight update;
- no formal mathematical proof of the interpretation;
- no production-safety certification;
- no permission for autonomous action;
- no replacement for domain evidence or independent validation.

The complete parser, migration fixtures, regression tests and internal receipts remain in the private research repository. The public version exposes only the reviewable method interface.
