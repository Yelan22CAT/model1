# 45 — Time-Series Foundation Models Under Point-in-Time Forecast Assurance

## Purpose
Use time-series foundation models (TSFM) or simpler forecasting engines as replaceable specialists while preserving temporal information boundaries, leakage review, calibration, prospective validation and human authority.

This is a public-safe method. It does not endorse a particular vendor/model, publish private benchmark data, authorize trading, or claim that historical performance guarantees future outcomes.

## Core architecture
Structured temporal data -> specialist forecast engine -> point-in-time information firewall -> forecast lock -> independent later outcome -> calibration and error attribution -> prospective validation -> Human Final / separate authority gate.

## Core principles
- TSFM is a replaceable specialist engine, not the judgment or authority core.
- More parameters != automatically better operational forecast.
- Zero-shot != unseen-world or leakage-free guarantee.
- Historical replay / benchmark != prospective validation.
- Forecast accuracy != causal understanding.
- Prediction != authorization.
- Can predict != may act != should act.

## Model-selection ladder
Use the simplest sufficient competitor set:
naive/reference baseline -> statistical/compact model -> compact TSFM -> larger TSFM/MoE -> ensemble only if measured net benefit justifies added cost and complexity.

Selection should consider target/horizon, data regime, covariates, calibration, OOD robustness, compute cost, latency, licensing/deployment constraints and prospective business performance.

## Point-in-time assurance contract
For each material forecast record:
- engine/model/version;
- target and horizon;
- temporal cutoff;
- allowed evidence and covariates;
- preprocessing/normalization policy;
- context length and temporal resolution;
- point/quantile/probability output;
- simple baseline(s);
- forecast lock timestamp;
- later independent outcome source;
- leakage review;
- score and calibration result;
- error attribution;
- prospective-validation status;
- action_authorization=false by default.

## TSFM-specific error review
Add checks for temporal-scale mismatch, covariate leakage/drift, missingness shift, frequency/resolution mismatch, normalization mismatch, context-window truncation, cross-series transfer failure, benchmark-domain over-specialization, horizon calibration degradation, and deployment constraints that change the effective model.

## Probabilistic forecasts
Where the engine provides distributions, quantiles or probabilities, preserve them rather than collapsing to a single point estimate. Evaluate calibration/coverage and appropriate probabilistic or quantile metrics where relevant.

## Minimum Necessary Input
When a model or pipeline can trade historical span against temporal granularity, preserve decision-relevant resolution and compress irrelevant history instead of defaulting to uniformly high-detail context.

## Evidence boundary
Model existence, architecture, parameter counts and benchmark claims remain source-scoped. Leaderboard position does not establish universal superiority, production reliability, causal understanding, market predictability or authority to act.

## Human Final
Forecasts may inform consequential decisions, but final action remains with the authorized human owner and any required risk/approval gates.