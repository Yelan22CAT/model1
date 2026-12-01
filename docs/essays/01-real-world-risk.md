# Why Real-World Risk Doesn't Fit Neat Diagrams

*Model 1 public essay series · Educational draft for maintainer review*

A process diagram can be an excellent description of how work is supposed to happen. It is much less reliable as proof that work will happen that way. The distinction matters whenever people rely on a diagram, checklist, or AI-generated plan to make a consequential decision.

The problem is not that diagrams are too simple. Simplification is their purpose. The problem begins when a useful representation is treated as a complete account of reality.

## The gaps between boxes

Imagine a hypothetical workshop where an operator receives a component, verifies its specification, installs it, and records completion. Each step appears reasonable. Each might even be carried out according to its local instruction.

Yet the component could be correct for an earlier revision of the equipment rather than the current one. A required tool might be unavailable. Two teams could use different definitions of completion. A change made after inspection could invalidate the evidence on which the final approval depends.

None of those possibilities means the diagram is wrong. They mean the diagram depends on assumptions that must remain true outside the diagram itself.

A process review should therefore examine not only the individual steps but also what connects them: the state of the object being transferred, the validity of the evidence, the ownership of the next action, and the consequences if an assumption fails.

## Compliance is not the same as effectiveness

A completed checklist establishes that someone recorded the required checks. It does not, by itself, establish that the underlying control still works. An inspection can be accurate at the time it is performed and become stale after a material change.

Consider a hypothetical change to a supplier's delivery process. The supplier may have passed an earlier review. If the change affects a critical dependency, that previous result remains historical evidence, but it is not necessarily sufficient evidence about the new state.

The useful question is not whether every previous approval must be discarded. It is which assumptions the change affects, which evidence remains valid, and who is responsible for deciding whether the revised situation is acceptable.

This approach avoids two extremes: treating any old approval as permanent, and restarting every review from zero whenever something changes.

## The difference between knowing and being able to act

The same distinction applies to AI-assisted work. An answer can be logically coherent while relying on an unavailable resource, an outdated document, or an action the person has no authority to take.

A useful review separates several questions:

- What does the available evidence actually establish?
- Which assumptions have not been checked?
- What would happen if the proposed action were wrong?
- Is there a reversible next step?
- Who owns the decision and the responsibility for it?

These questions do not eliminate uncertainty. They make uncertainty visible before it turns into an unexamined commitment.

## Start with the state, not the diagram

More information is not always the answer. A useful review starts with the minimum information needed to describe the intended outcome and the current state. It then identifies the missing constraint that could change the conclusion. The aim is to ask a question that distinguishes plausible explanations, rather than collecting detail indiscriminately.

For instance, in a fictional document handoff, two teams may disagree about whether a package is complete. The decisive missing fact might be which revision the receiving team is authorized to use, rather than how many pages the package contains. Until that fact is established, a proposed next step remains conditional.

The state also has a time dimension. Evidence that was valid before a change may no longer describe the situation afterward. Record what was observed, what was inferred, and what remains unknown. When feasible, seek an independent observation of the outcome rather than treating the proposed path or a repeated assurance as confirmation.

A closed review loop connects the initial state, the proposed next step, the observed result, and a decision to retain, revise, or withdraw the conclusion. An unsuccessful result is informative, but its cause should not be assumed. A single case can motivate a new hypothesis without establishing a general rule.

## A diagram is a map, not a guarantee

The public Model 1 framework uses evidence direction, consequence, reversibility, and human-owned judgment as separate concepts. A favorable evidence signal is not permission to execute. A missing fact is not evidence that a hazard exists, but neither is it proof that the path is safe.

A diagram remains useful when its assumptions are explicit, its limits are acknowledged, and its conclusions can be reconsidered after material changes. The goal is not to make every process more complicated. It is to avoid mistaking a tidy representation for a verified state of the world.

**Related public reading:** [Operational risk review](../../methods/01-operational-risk-review.md), [change-triggered reassessment](../../methods/04-change-triggered-reassessment.md), and [Model 1 overview](../../README.md).

*This essay uses hypothetical examples. It is educational commentary, not engineering or safety approval, and does not authorize action.*
