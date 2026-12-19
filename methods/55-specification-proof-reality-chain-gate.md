# Method 55 — Specification–Proof–Reality Chain Gate

## Purpose

Prevent a formally checked implementation from being mistaken for a correctly understood, correctly deployed or reality-valid solution.

This method separates three verification links:

1. `Human intent -> approved specification`
2. `Approved specification -> checked implementation`
3. `Checked implementation -> observed real-world effect`

Each link can fail independently. Passing one link does not imply that the others passed.

## Core distinctions

- `Intent != Specification`
- `Specification != Implementation`
- `Implementation != Proof`
- `Proof != Correct Specification`
- `Proof Checked != Reality Verified`
- `Verified Component != Verified System`
- `Generator != Independent Verifier`
- `Proof != Authority`
- `Authority != Observed Effect`
- `Observed Effect != Goal Satisfaction`

Formal methods can reduce important classes of implementation error. They cannot, by themselves, establish that the wrong requirement was not formalized, that the deployed artifact matches the checked artifact, or that environmental assumptions hold.

## Link A — Intent to specification

Before proof work begins, bind the decision-relevant meaning:

- entities, scope, units, definitions and valid time;
- preconditions, postconditions and prohibited outcomes;
- assumptions, unresolved questions and plausible alternative interpretations;
- risk class, decision owner, authority and revocation path;
- a human-readable rendering of the specification.

If the specification does not faithfully represent the intended outcome, stronger proof only proves the wrong target more confidently.

## Link B — Specification to implementation

For the approved specification, require evidence that the implementation satisfies the stated property within a declared scope:

- explicit contracts and proof obligations;
- deterministic checking independent of the code or proof generator;
- tool identity, version and reproducible verification receipt;
- artifact identity and build provenance;
- a declared trusted base, including unverified frontends, libraries, foreign calls, operating systems or hardware assumptions;
- checks against vacuous proofs or silently weakened specifications.

An AI system may propose code, specifications or proofs. Its own self-approval is not independent acceptance evidence.

## Link C — Implementation to reality

After formal acceptance, separately check the deployed system and its effects:

- deployed artifact hash, configuration, permissions and environment;
- hardware, sensors, actuators, data quality and dependency behavior;
- bounded pilot, fault injection, monitoring and rollback;
- observed effects compared with the original human objective;
- revalidation after material changes to the specification, artifact, dependency, environment or authority.

When observed reality contradicts a formal acceptance claim, hold or stop the deployment and investigate the specification, trusted base and environmental assumptions.

## Proof-carrying handoff

A consequential handoff should carry more than the executable artifact. It should include:

- the approved specification and its version;
- the proof or verification receipt;
- proof scope and declared trusted base;
- unresolved gaps and residual risk;
- artifact identity and dependency lock;
- deployment assumptions, monitoring and rollback;
- authority, revocation and reality-acceptance status.

No downstream consumer should have to infer a stronger guarantee than the evidence supports.

## Risk-proportional use

- **Low consequence:** explicit uncertainty and ordinary tests may be sufficient.
- **Medium consequence:** use contracts, provenance, negative tests and independent review.
- **High consequence:** require independent verification, declared trusted base, bounded deployment, rollback, reality evidence and accountable human authority.

Formal verification should be used where it reduces total risk and review burden. It should not become decorative complexity or replace domain understanding and field validation.

## Admission rule

`Clarify intent -> approve specification -> derive obligations -> independently check -> bind artifact -> test in reality -> authorize within scope -> monitor and revalidate`

Any unmet obligation remains visible and blocks the corresponding status escalation. A proof status never creates execution authority by itself.

## Public boundary

This method is structurally inspired by public work on contracts, proof obligations, scoped verification and trusted-base disclosure, including Anthropic's research-preview Rattle project. It does not import Rattle code, inherit Rattle's guarantees, claim a production proof engine, or claim that formal verification eliminates hallucination or operational failure.

References:

- <https://github.com/anthropics/rattle>
- <https://www.anthropic.com/research/formal-verification>

