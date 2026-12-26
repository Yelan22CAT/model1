# Openness, Capability Boundaries, and the Anthropic Self-Exemption

**Project position date:** 2026-12-21; addendum 2026-12-25  
**Repository:** `Yelan22CAT/model1`  
**Scope:** publication, licensing, and capability-risk boundary

## Position in one sentence

This project explicitly criticizes Anthropic's self-exemption in AI-research capability controls and the capability-monopolization pressure it creates, while declining to adopt the retaliatory `MIT + NO CLAUDE` license and retaining this repository's existing licensing and public/private boundary.

## 1. What is being criticized

On December 18, 2026, Anthropic announced that its next Opus model would block assistance with LLM pretraining research and that publicly released models would be deliberately limited in parts of AI research and development. Anthropic also stated that its internal research models do not have those limits.

That structure is a self-exemption:

```text
public research assistance → restricted
Anthropic internal research assistance → unrestricted
risk definition + exception + enforcement → controlled by Anthropic
```

The safety concern is not dismissed. Discoveries that reduce the compute needed to train powerful models can create real diffusion and misuse risks. The governance objection is that the same private actor defines the danger, retains the exempt capability, and relies substantially on voluntary internal controls as justification.

This concentrates frontier research leverage inside one company. It creates capability-monopolization pressure and a legitimacy problem: a company that benefits from a broad public research commons should not treat internal access as presumptively safer merely because the access is internal.

External evaluation is useful, but employee-like evaluator access is not equivalent to symmetrical, independent, enforceable governance. Safety controls should be judged by their evidence, scope, independent oversight, failure handling, and applicability to the controlling institution—not by the institution's identity.

## 2. Precision: public code is not automatically open source

This statement does not claim that Anthropic has closed every artifact.

- The Claude Code repository is publicly visible, but its license says that all rights are reserved and use is governed by Anthropic's commercial terms. Public visibility is not the same as OSI open source.
- Anthropic's Rattle research repository is published under Apache-2.0.
- The December 18 controversy concerns asymmetric access to model-assisted LLM research, not a simple event in which every Anthropic repository changed from open to closed.

The criticism is therefore about capability enclosure and institutional self-exemption, not an inaccurate claim that every Anthropic project is proprietary.

## 3. Why this project will not adopt MIT + NO CLAUDE

The protest behind `MITNC-1.0` is understandable. Its authors object to public builders contributing code, research, benchmarks, and prose to a company that limits public AI research while retaining unrestricted internal models.

This project nevertheless will not adopt MITNC.

MITNC grants MIT-style permissions to most recipients while excluding Anthropic and related parties. Its own documentation correctly describes it as source-available rather than OSI Open Source, because the Open Source Definition does not permit discrimination against a person or group.

Encoding a named institutional opponent into a software license creates a wider structural risk:

```text
selective corporate restriction
→ organization-specific counter-license
→ reciprocal vendor blacklists
→ incompatible derivatives and compliance burden
→ fragmentation of the shared technical commons
```

A protest license can be a political signal. It is not the licensing architecture chosen here.

## 4. Existing license remains unchanged

This repository does **not** replace or amend `COPYRIGHT_AND_LICENSE.md` through this statement.

It remains publicly visible and source-available under its existing non-commercial permission. It is not being relabeled as OSI Open Source, and no company-specific exclusion is being added.

No part of this statement grants additional commercial, training, redistribution, patent, or private-access rights beyond the existing terms.

## 5. Author's purpose: publish to help, withhold to prevent harm

The purpose of publishing the public-safe parts of this work is affirmative: to make bounded tools and methods available where they may improve judgment, preserve human control, reduce avoidable harm, protect life, support responsible social progress, and contribute to human and ecological well-being.

The purpose of keeping other parts private is protective rather than exclusionary. High-risk capability is withheld so that this work is less likely to become an instrument for killing, coercion, oppression, manipulation, exploitation, environmental damage, or uncontrolled execution.

The maintainer's enduring intent can be stated plainly:

> I do not want my work to take life. Within the limits of my ability, I want it to help preserve life, improve human judgment, advance society responsibly, and protect the living world we share.

The maintainer may remain publicly pseudonymous. A legal-name disclosure is not required for the purpose to be sincere or for the public artifacts to be reviewed. Accountability should come from dated records, source traceability, explicit boundaries, reproducible evidence, correction, and observed effects—not from public celebrity or identity claims.

This section records purpose and release intent. It does **not** claim that the project has already saved lives, influenced any specific unnamed project, guaranteed social progress, or produced environmental benefit. Reports that others may have borrowed or independently used similar ideas remain unverified unless supported by public, traceable evidence.

## 6. Publication is determined by capability risk, not identity

The governing rule is:

> Publish according to the risk of the artifact, not the identity of the potential user.

The same publication boundary applies to Anthropic, OpenAI, Meta, independent researchers, companies, governments, and individual developers.

| Layer | Public position |
| --- | --- |
| Public-safe methods | Publish review structures, interfaces, diagrams, synthetic examples, bounded tests, and non-executing safety concepts under the existing repository terms. |
| Security-sensitive implementation | Do not publish credentials, private thresholds, bypass conditions, attestation internals, anti-forgery details, private evidence chains, or production execution logic. |
| Private collaboration | Public availability creates no entitlement to private repositories, support, partnership, unpublished evidence, commercial rights, or sensitive implementation access. |

This is not unconditional disclosure. If an artifact is too dangerous to release universally, the correct default is not to publish it and then maintain a list of disfavored users. The correct default is to keep the dangerous capability private until a risk-appropriate release path exists.

## 7. PRE-STOP example

The PRE-STOP / Human Catch-up design illustrates the boundary.

Public-safe material may include:

- the pause/freeze/review state model;
- human-authority and dual-key-resume principles;
- interface contracts;
- threat-model questions;
- synthetic negative tests;
- rollback and trace requirements.

Private material may include:

- deployment credentials and trust anchors;
- operational thresholds and calibration chains;
- bypass and recovery secrets;
- forged-witness defenses;
- live incident evidence;
- unrestricted action execution paths.

The public layer can be inspected and discussed by everyone. The dangerous layer is not selectively withheld from one disliked company; it is withheld because releasing it would expand harmful capability.

## 8. Three separate decisions

Licensing, publication, and collaboration must not be collapsed into one emotional decision.

```text
Rights layer:
What do the existing public terms permit?

Risk layer:
What is safe enough to publish at all?

Trust layer:
Who receives private access, support, partnership, or unpublished material?
```

The public terms should remain stable and non-retaliatory. The risk boundary should be evidence-based and actor-neutral. Private trust and collaboration may remain selective without being encoded as a company blacklist in the public license.

## 9. Risk parity, independent review, and public cost

A useful analogy comes from the Seventh Circuit's [2016 taxi and transportation-network-provider decision](https://www.govinfo.gov/content/pkg/USCOURTS-ca7-16-02980/pdf/USCOURTS-ca7-16-02980-0.pdf). The court rejected a claimed entitlement to protection from new competition and explained why two services can face different rules when their risks and operating conditions differ. This is a narrow U.S. constitutional decision about Chicago transportation. It does **not** decide AI law, prescribe Shanghai transport rules, or establish that app ratings eliminate passenger-safety risks.

The transferable question is: **which control addresses which demonstrated harm, and who bears the cost of an exception?** A universal baseline should apply to materially comparable risks, including when the actor is the developer itself. Additional restrictions may be justified for capabilities with materially different misuse, irreversibility, scale, or monitoring limits, but the reason, evidence, and review path should be stated.

| Governance test | Public expectation |
| --- | --- |
| Same-risk baseline | Comparable dangerous capabilities face comparable safety obligations whether held internally, published openly, or offered through a closed API. Internal ownership is not itself a safety exemption. |
| Differential rule | Explain the specific risk mechanism and why a narrower control is insufficient. Reassess as evidence and deployment conditions change. |
| Independent check | Allow meaningful outside evaluation, incident reporting, appeal or challenge, and correction without making the controlling company its sole judge. |
| Public-cost check | Account for researcher access, competition, user benefit, safety externalities, access delays and concentration; do not count only the incumbent's costs. |
| Release choice | Publish bounded, reviewable methods; restrict dangerous capability when necessary; protect private trust anchors and operational details for everyone. |

This is a proposed governance principle, **not** a claim that all actors should receive identical model weights or unrestricted assistance. A closed deployment can be appropriate; so can a public method. Both require evidence that their respective controls work. Selective restrictions should have a documented scope, sunset or reassessment trigger, and a route to contest the evidence and exceptions. Anticipated benefit or safety cannot be established by company assertion alone.

The [Shanghai transport authority's early post-rule observations](https://jtw.sh.gov.cn/xwfb2/20261224/9c90c86e63df419196cb609b75e24fdc.html) are a reminder to measure access and price effects as well as formal compliance. Those first days do not establish permanent causation or a universal policy answer. For AI, the [European Commission's general-purpose AI model guidance](https://digital-strategy.ec.europa.eu/en/faqs/general-purpose-ai-models-ai-act-questions-answers) provides a different example of obligations that are sensitive to systemic risk, including for otherwise open releases. It is a regulatory reference, not a claim that this repository is legally classified under that regime.

The present criticism of Anthropic is therefore specific: its announced external restrictions coupled with an internal exception warrant evidence, independent scrutiny, and a credible path for review. This statement does not assert that a named executive intended monopoly or that the technical limits in an unrelated language project were deliberately designed to obstruct external researchers.

## 10. Final position

This project therefore holds both positions at once:

1. Anthropic's public restriction combined with unrestricted internal research models is a self-exemption that concentrates frontier capability and deserves explicit criticism.
2. Retaliatory organization-specific licensing is not the remedy adopted here.

The project will continue to publish bounded, public-safe material and keep dangerous or security-sensitive capability private. The existing license remains in force. MITNC is not adopted.

## Primary references

- [Anthropic — Expanding our safeguards on AI research (2026-12-18)](https://www.anthropic.com/news/expanding-safeguards-ai-research)
- [Anthropic Claude Code license](https://github.com/anthropics/claude-code/blob/main/LICENSE.md)
- [Anthropic Rattle repository and Apache-2.0 license](https://github.com/anthropics/rattle)
- [MIT + NO CLAUDE license](https://github.com/the-shop/mitnc)
- [Open Source Initiative — The Open Source Definition](https://opensource.org/osd)

This is a project publication and licensing position, not legal advice.
