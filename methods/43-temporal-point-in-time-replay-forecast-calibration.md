# 43 — Temporal Point-in-Time Replay & Forecast Calibration

## Purpose

Evaluate forecasts as they would have been made **before** the outcome was known, rather than rewarding hindsight. Historical replay can accelerate learning, but it must preserve time boundaries, leakage checks, and a separate human authority layer.

## Core rule

`State(t) -> Evidence available at t -> Forecast -> Lock -> Later Outcome -> Score -> Error Attribution -> Update`

Key distinctions:

- **Retrospective match is not an ex-ante forecast.**
- **Replay fidelity is not forecast accuracy.**
- **Forecast accuracy is not causal understanding.**
- **Historical backtesting is not prospective validation.**
- **Prediction is not authorization to act.**

## 1. Define the forecast contract

Before running a replay, record:

- exact target and horizon;
- cutoff time `t0`;
- sources allowed at `t0`;
- prediction and alternatives;
- probability/confidence format when meaningful;
- falsification condition;
- what would count as an invalid or contaminated trial.

Do not score vague narrative resemblance as a successful prediction.

## 2. Build a temporal information firewall

A valid historical replay should:

1. block evidence created after `t0`;
2. preserve the exact evidence snapshot used;
3. prevent ordinary retrieval of the known outcome;
4. lock the forecast before revealing later evidence;
5. where material, align sandbox/clock/package/network context with the historical cutoff.

If the historical boundary cannot be established, mark the case uncertain rather than treating it as clean ex-ante evidence.

## 3. Check leakage before trusting the score

A time-filtered web environment alone is not enough. Review:

- **model-knowledge leakage** — the model may already contain the later outcome in its training data;
- **archive leakage** — edited, mirrored, backdated or missing historical pages;
- **selection and survivorship bias**;
- **regime shift / out-of-distribution conditions**;
- **outcome ambiguity**;
- **benchmark overfitting / Goodhart effects**;
- **feedback effects** where acting on a forecast changes the outcome.

## 4. Score and attribute errors

Use metrics appropriate to the forecast type. For probabilistic forecasts, calibration-oriented measures such as Brier or log loss may be useful.

Maintain an error ledger that separates:

- missing evidence;
- reasoning failure;
- knowledge leakage;
- regime shift;
- ambiguous target/outcome;
- execution or intervention effects;
- scoring or labeling errors.

This prevents one successful prediction from becoming an unsupported universal rule.

## 5. Require prospective validation

Historical replay is an efficient test bed, not the final proof.

Before a high-consequence rule is promoted, test it on genuinely unseen future cases. Report denominators and failures, not only successful examples.

## 6. Keep prediction separate from authority

Even a well-calibrated forecast does not itself authorize:

- financial actions;
- privacy access;
- safety-critical decisions;
- identity decisions;
- external-system changes;
- production release.

Use independent authorization, human review, stop/recovery paths and domain-specific evidence for consequential action.

## External convergence example

Epochal publicly introduced a “Time Portal” in November 2026 to let AI agents operate against point-in-time historical information environments. This is useful prior art for the engineering pattern of time-gated replay.

That external example does **not** establish copying, influence, superior accuracy, causal understanding, or deployment safety.

## Practical checklist

A historical forecast should not be counted as strong evidence unless you can answer:

- Was the information cutoff real?
- Was the prediction locked before outcome reveal?
- Could the model already know the answer from training?
- Is the outcome independently sourced?
- Is the historical regime comparable to the present?
- Has the rule survived prospective unseen cases?
- Is action authority still separately controlled?

## Boundary

This method is a public-safe governance pattern. It is not a prediction engine, trading system, compliance certification, or autonomous decision authority.
