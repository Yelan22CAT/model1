# 62 — Embodied Candidate Handoff and Reality Acceptance

**Status:** Method Full-Push; no joint integration or robot test has been completed.

A predictive or intent-to-action model can propose a candidate transition, while a separate controller owns authorization, physical limits, and stop behavior. A handoff record must identify the observed state and timestamp, target, units and coordinate frame, candidate effect, assumptions, uncertainty, validity window, and explicit refusal or abstention. The recipient must check its own current state and permissions before acting.

Keep separate evidence for the model's prediction quality, the controller's boundary checks, the physical result, and independent acceptance. A better candidate does not remove the controller or turn a simulated result into a field result. Failure should trigger observation, review, and bounded recovery under the responsible operator's authority.

This is a governance interface inspired by prior embodied-model discussions, not a working autonomous robotics stack. No motor, interlock, or safety authority is assigned by this document; implementation details and task-specific controls require separate validation.
