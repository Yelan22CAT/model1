# 66 — Backend Change and Release Acceptance

**Status:** Public method projection of a private Full-Push. No production validation or deployment is claimed.

Accept a **change**, rather than asking whether generated code looks plausible. Bind its requirement source, accountable owner, commit/build, affected interfaces and data, known risks, and intended environment. Write an acceptance oracle independent of the generated implementation: interface and error semantics, authorization, transaction boundaries, duplicate requests, units, and observable results. AI-authored code, tests, and self-review can share the same mistaken assumption.

Choose checks in proportion to the change: compilation and static checks, business branch tests, database/concurrency and idempotency tests, upstream/downstream contracts, relevant security checks, migration rehearsal, and fault behavior. Record the command, artifact, environment, raw result, and gaps. A green check supports only its tested scope.

Keep **review**, **release authorization**, and **runtime observation** separate. Review standards and requested behavior on distinct axes. An authorized release decision names the exact artifact and environment, the monitoring and stop conditions, and a credible recovery or compensation path. An irreversible data change cannot be made reversible by calling application rollback. Missing evidence, changed commits, unresolved disagreement, or review timeout keeps a consequential release on hold; route disputes to an accountable person. After release, compare observed effects with the approved goal.

**Provenance and boundary:** Adapted from user-provided commentary about AI-assisted backend review and common engineering practices. The original video and its promotional claims were not independently verified. This page is a method, not an executable CI policy, independent audit, or permission for an agent to deploy.
