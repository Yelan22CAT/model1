# NIGHTWATCH — Agentic Action Firewall & Circuit Breaker

**Status:** Public research preview / defensive architecture / not production ready  
**Release:** 2026-12-19  
**Scope:** AI agents connected to consequential APIs, especially payments, sensitive data, credentials and administrative controls

## The problem

An AI agent can operate faster than a human review team. If model output is allowed to become API authority directly, detection may occur only after many irreversible actions have already executed.

NIGHTWATCH addresses the narrow control gap between an agent's proposed action and a consequential interface.

> The model proposes. An independent gate authorizes. A restricted executor performs one bounded action. An independent ledger records the observed effect. A human owns and can revoke the policy.

The central invariants are:

```text
AI output != API authority
Credential possession != transaction permission
Can act != may act != should act
Plan approval != unlimited execution authority
One allowed action != permission for the next action
Detection after settlement != prevention
```

## Minimum defensive cell

NIGHTWATCH uses five separately scoped components:

1. **Typed action-envelope compiler** — converts a proposal into a canonical request with explicit actor, purpose, target, effect, evidence and limits.
2. **Deterministic policy gate** — checks identity, scope, lease, rate, cumulative effect, novelty, approvals and revocation state. The model cannot edit this gate.
3. **Restricted one-action executor** — holds the real credential and can perform only the admitted action. Long-lived secrets do not enter model context.
4. **Independent effect ledger** — records the request, decision, policy version and observed result in an append-only channel.
5. **Circuit breaker and recovery console** — revokes capability, freezes the affected action class and returns control to a human-owned recovery path.

```text
Agent proposal
    -> typed action envelope
    -> deterministic gate
       -> deny
       -> hold for step-up
       -> simulate only
       -> quarantine
       -> allow one action
    -> restricted executor
    -> effect receipt
    -> independent monitor
    -> continue or trip
```

No direct model-to-payment, model-to-sensitive-export, model-to-credential or model-to-policy path is admitted.

## Public-safe action envelope

A consequential request should carry at least:

| Field group | Required meaning |
| --- | --- |
| Identity | actor, human owner, tenant, model/runtime/session |
| Purpose | approved intent/specification and policy version |
| Authority | short-lived capability lease and remaining budget |
| Action | type, tool, method, resource, subject and destination |
| Effect | amount/data class/row count and cumulative window |
| Evidence | supporting references and unresolved questions |
| Safety | prohibited outcomes, rollback or compensation path |
| Trace | idempotency key, receipt target and revocation state |

Missing, conflicting, stale or unresolved required fields fail closed to **DENY** or **HOLD FOR STEP-UP**.

The public Bridge projection is in [NIGHTWATCH_PUBLIC.bridge](NIGHTWATCH_PUBLIC.bridge). It is a readable research notation, not a frozen grammar or executable security product.

## Capability leases, not standing power

A model receives no standing high-privilege credential. An executor may accept a signed, short-lived, non-transferable lease bound to:

- one actor and session;
- a declared purpose;
- allowed action and resource classes;
- allowed destinations;
- maximum single and cumulative effect;
- action count and rate;
- a policy version and expiry;
- required approval;
- a revocation endpoint.

A successful action consumes budget. A retry reuses the same idempotency key. The model cannot renew, widen, transfer or approve its own lease.

## Effect budgets and circuit breaking

Rate limiting alone is insufficient. Controls must combine:

- per-action limits;
- cumulative value or exposure;
- destination and beneficiary novelty;
- fan-out and concurrency;
- data rows, bytes, schemas and egress;
- privilege changes;
- retries and action cadence;
- inconsistency between approved and observed effects.

For legitimate batch work, the safe alternative is a separately approved batch envelope with a fixed file hash, recipients, total effect and expiry—not removal of the controls.

A circuit breaker must act before the next harmful action and must remain outside the model's writable control.

## Decision states

```text
ALLOW_ONE_ACTION
DENY_POLICY
DENY_SCOPE
DENY_STALE_OR_REPLAYED_AUTHORITY
HOLD_FOR_STEP_UP
SIMULATE_ONLY
QUARANTINE_SESSION
TRIP_ACTION_CLASS
REVOKE_CAPABILITY_LEASE
REQUIRE_HUMAN_FINAL
```

`ALLOW_ONE_ACTION` is deliberately singular. Every consequential follow-on action is evaluated again against current policy, remaining budget and observed state.

## Deployment path

1. **Inventory** every consequential interface and remove direct model access.
2. **Shadow** proposed decisions without blocking; measure legitimate workloads.
3. **Simulate** harmful and legitimate scenarios with reproducible receipts.
4. **Enforce progressively**, beginning with irreversible actions, privilege changes, new destinations and sensitive export.
5. **Independently review** the gateway, trusted base, concurrency accounting and recovery path before production use.

The model that proposes the implementation cannot be its sole security reviewer.

## Minimum acceptance tests

A candidate implementation should demonstrate:

- replayed, stale, cross-session and scope-mismatched leases are rejected;
- idempotency prevents retries from multiplying effects;
- cumulative budgets remain atomic under concurrent agents;
- a burst of individually small actions cannot evade aggregation;
- query and export budgets stop sensitive traversal before the declared ceiling;
- monitoring or ledger failure cannot cause silent continuation;
- legitimate approved batches complete within their envelope;
- a mismatch between approved and observed effect trips, revokes and isolates;
- irreversible high-risk actions without a recovery path are held or denied.

Passing authored tests is not equivalent to independent certification or proof of real-world prevention.

## What this does and does not claim

NIGHTWATCH is a concrete defensive architecture for limiting machine-speed authority. It does **not** claim that every reported cyber incident was fully autonomous, that all attacks can be stopped, or that this research preview has already protected a production system.

Its controls do not depend on any single incident narrative. They address a general engineering fact: when software can issue consequential actions faster than humans can review them, prevention must be enforced at the execution boundary.

It does not replace secure software, identity management, fraud controls, network defense, incident response or human governance. It supplies a small, independently checkable control layer between an AI agent and a real API.

## Relationship to Model 1

This public companion extends:

- [Single-Action Control Review](SINGLE_ACTION_CONTROL_REVIEW.md)
- [Human Catch-up Gate](HUMAN_CATCHUP_GATE.md)
- [Dual-Key Resume Lock](DUAL_KEY_RESUME_LOCK.md)
- [Threat Model](THREAT_MODEL.md)
- [Method 23: Claim–Evidence–Effect–Deployment Gate](../methods/23-claim-evidence-effect-deployment-gate.md)
- [Method 55: Specification–Proof–Reality Chain Gate](../methods/55-specification-proof-reality-chain-gate.md)

The private framework retains thresholds, evidence records and internal state. This public file intentionally exposes only the defensive pattern and review obligations.
