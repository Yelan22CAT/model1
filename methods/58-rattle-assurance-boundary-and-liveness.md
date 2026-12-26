# 58 — Assurance Boundary and Operational Liveness

**Status:** Public-safe method projection of a private Full-Push; engineering and production validation remain open.

A proof or contract applies only within its modeled assumptions. Crossing a foreign-function, library, tool, operating-system, driver, hardware, evidence-store, or real-world-effect boundary must explicitly change the assurance claim. Keep a manifest of what is trusted, what is checked, which version was assessed, and where the evidence stops. Record operational progress and resource failure separately from safety: a program can satisfy a narrow contract while aborting or making no useful progress.

For an adversarial source audit, track five distinct levels: source observation, plausible operational impact, reproduced impact, measured benchmark, and evidence of intent. A technical omission can motivate a test; it cannot establish why the author made it. Preserve conditional failure cases and do not generalize a workload-specific finding to every workload.

**Use:** An assessor can ask whether an unmodeled API or device transition invalidates an end-to-end claim, or whether a reported slowdown has a pinned build, workload, hardware setup, and independent reproduction.

**Origin and limits:** This is a project adaptation following an audit of [Anthropic's public Rattle research preview](https://github.com/anthropics/rattle) and an [external adversarial report](https://macintog.github.io/rattle-ml-audit/). It does not import Rattle code, confirm intentional anti-ML design, reproduce the report's performance figures, certify a proof system, or grant execution authority. Private candidate tests and trust internals remain private. Human Final and existing production holds remain in force.
