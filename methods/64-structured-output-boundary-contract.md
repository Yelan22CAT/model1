# 64 — Structured Output, Authority, and Recovery

**Status:** Method Full-Push; design contract only, no tested production agent.

Schema-constrained output can make a proposal parseable, but syntax is only the first gate. Keep three records apart: a **model proposal** with typed candidate parameters and uncertainty; an **independent controller grant** or denial bound to current tool, scope, state and permission; and an **execution result** with observed effects and acceptance. A model cannot fill in its own authority or fabricate an effect receipt.

Review each transition: format valid → semantics valid → policy allowed → invoked → effect verified → complete. Use bounded retries for format errors; revisit the source or state for semantic errors; stop when permission is absent or revoked. After a timeout with uncertain side effects, check the external effect and idempotency record before retrying. Checkpoints preserve versions, grants, revocations, errors and receipts; a compressed summary is not evidence or a renewed grant.

A smaller tool menu may reduce mistakes, but it cannot replace permission, and a missing correct option requires abstention or replanning. Multiple agents are optional and need explicit interface contracts only if justified. The general patterns are established elsewhere; this project's increment is the three-record authority boundary. No comparative performance or production safety claim is made.
