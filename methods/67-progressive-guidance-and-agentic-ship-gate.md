# 67 — Progressive Guidance and Agentic Ship Gate

**Status:** Public method projection of a private Full-Push. Candidate workflow, not an enabled auto-merge policy.

Use a short project entry point as a map to current commands, modules, and decisions. Check that pointers resolve, that architectural decisions have a current or superseded state, and that a proposed change reuses the right component. A particular project's 21-line limit is an example of a local configuration, not a universal standard.

Make each change reviewable: intent, affected module, requirement evidence, reversibility, checks, remaining risk, and cleanup trigger. If an automated shipping controller is appropriate, have it examine the **current** commit, CI receipts, review state, risk, and permissions one step at a time. It returns only the next authorized action or HOLD. A new commit, expired review, missing permission, repeated no-progress action, or timeout requires re-evaluation. Low apparent risk does not itself grant merge or deployment rights.

Collect friction reports after execution: slow tests, broken instructions, unexpected workarounds, and user-visible failures. Treat them as sourced observations and candidate fixes. Each resulting change follows the same acceptance path. Keep production credentials outside agent/test reach; verify backups by recovery across failure domains. A feature flag cannot restore deleted data.

**Attribution:** Adapted from Kent C. Dodds's [Closing the Agentic Loop](https://ai.engineer/talks/Zo4hSRXD1Ww-closing-agentic-loop) and public Kody guidance. The talk's experience is not independent evidence that this project's automation is safe. No automatic merge, production deployment, or new Bridge execution authority is enabled here.
