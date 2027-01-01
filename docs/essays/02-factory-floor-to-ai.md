# From Factory Floor to AI-Assisted Decision Support

*Model 1 public essay series · Educational draft for maintainer review*

Manufacturing operations and AI-assisted decision support may appear to belong to different worlds. One deals with physical work, tools, and materials. The other deals with information, language, and proposed decisions. But they share a central question: how do we know that a proposed answer can become a reliable outcome?

A manufacturing perspective offers a useful way to examine that question. A specification describes an intended result. A work instruction describes an intended path. Actual work reveals whether the path is feasible under the available conditions.

## A correct answer is not yet a workable instruction

Consider a fictional assembly task. An AI assistant suggests placing a component in its intended position, securing it, and verifying the finished assembly. The sequence sounds sensible. It may still be unusable if the specified tool cannot reach the component, if an intermediate operation requires an unavailable fixture, or if the verification criterion is undefined.

The issue is not necessarily a factual error in the answer. The issue is a missing connection between the answer and the conditions of execution.

A practical instruction needs an intelligible starting state, the necessary resources, an appropriate sequence, observable completion criteria, and a way to recognize when progress should stop. Where important inputs are unknown, an assistant should state that limitation rather than invent a workable-looking path.

This is why feasibility should be evaluated separately from fluency.

## Transferable skills from operations

Operational work encourages attention to details that may be easy to overlook in a purely textual problem. A part can look correct yet belong to a different revision. A task can appear finished even though a downstream dependency remains unresolved. A verbal assurance can be useful without replacing direct evidence.

These are not uniquely manufacturing problems. Similar situations arise in software changes, document review, supplier assessment, and AI-generated summaries. The object being handled may change from a physical component to a claim or a decision, but the need to establish its state remains.

The transfer is methodological rather than a claim that manufacturing experience automatically establishes competence in every other field. A new domain still requires its own expertise, evidence, and accountable owners.

## AI as a decision-support instrument

An assistant can help organize evidence, expose missing assumptions, compare proposed paths, and make a complex review easier to understand. Its output may also contain errors, including confident statements unsupported by the available information.

The useful design question is therefore not simply how much an assistant can automate. It is which parts of the work benefit from automation, what remains unresolved, and where human authority must remain explicit.

For example, a hypothetical team considering a software change could use an assistant to organize a review record. The assistant might identify missing rollback evidence. That is a useful contribution, but it is not a release approval. The accountable owner must determine the actual status of the change using appropriate evidence.

## From a plausible answer to a testable proposal

An assistant need not ask for every possible detail before making progress. It should distinguish what is necessary from what is merely convenient, identify a decisive missing constraint, and keep any recommendation conditional on facts that have not been established. The smallest useful proposal is one that an appropriate human reviewer can understand, assess, and, where authorized, verify.

A shared human–AI description can make that review easier. Rather than relying on a fluent sentence alone, a proposal can state its intended outcome, relevant starting conditions, resources, unknowns, expected observable result, and the limits of its authority. This is a conceptual communication discipline, not a new executable language specification.

Understanding, feasibility, authorization, and execution are different states. A human's ability to read a proposal does not imply consent to carry it out. An assistant's ability to use a tool does not grant permission to use it. If the pace of consequential work exceeds the human's ability to understand or supervise it, the appropriate response may be to pause for review instead of increasing automation. Data access and permission to reuse or publish information must also remain separate from task convenience.

## Closure is a separate event

Generating a proposal is not the same as completing the work. Nor does a successful local check establish that every downstream effect has been verified.

A review record should distinguish the proposal, its supporting evidence, the decision, the observed outcome, and any unresolved follow-up. These distinctions help future reviewers understand what actually happened rather than merely what was intended.

The public Model 1 portfolio applies this separation to judgment and risk review. Its aim is to help structure human decisions, not to claim that AI can replace operational expertise or professional responsibility.

## Learning from outcomes without learning the wrong lesson

A research direction is to improve future proposals through reviewed outcomes. A failed or successful case should retain its provenance, scope, and uncertainty. A candidate change can then be compared with earlier behavior and rejected or reversed if it weakens protected behavior.

Task facts and user preferences belong in separate learning channels. A preference for concise answers is not evidence that an engineering claim is correct, and repeated AI-generated claims do not become independent observations. Access, consent, and authorization cannot be inferred from repetition. These boundaries matter more, not less, when a system is designed to adapt.

The repository's [bounded continual learning research note](../03-bounded-continual-learning-research-candidate.md) describes a limited experimental candidate. It does not establish general continuous self-improvement, validated real-world outcomes, changes to a foundation model's weights, or readiness for autonomous production. The feedback loop described here is a research objective, not a claim that such a system is already operating.

The connection between the factory floor and AI is ultimately practical: useful intelligence must recognize the difference between describing a solution and establishing that it works.

**Related public reading:** [AI-assisted evidence review](../../methods/03-ai-assisted-evidence-review.md), [work samples](../../WORK_SAMPLES.md), and [Model 1 overview](../../README.md).

*All scenarios are hypothetical. No employer records or proprietary specifications are included. This essay is not an operational instruction or a claim of validated AI performance.*
