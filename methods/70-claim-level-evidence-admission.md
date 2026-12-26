# 70 — Claim-Level Evidence Admission

**Status:** Public method projection of a private, user-authorized method Full-Push. The associated local code is an unmerged engineering candidate; live retrieval and general factual accuracy remain unverified.

A document appearing in search results does not mean it supports every sentence in an answer. Before releasing a factual answer, separate its claims and check each against the exact source, entity, time and audience. Keep missing evidence and contradictory sources visible.

## A practical review

1. Define the question and the authorized set of sources. Retrieve likely evidence, but treat similarity and citations as leads rather than truth.
2. Break the proposed answer into small claims. For each, record who or what it concerns, the exact field and value, source/version, date and supporting passage.
3. Ask whether the source really entails that claim. Preserve conflicts and identity ambiguity; distinguish a source's statement from an independently checked fact. Do not use later information to score an earlier forecast.
4. Write the answer within its evidence scope. Attribute a quote; qualify a report; label a forecast; say “unknown” when the source is missing. A supported claim does not grant permission to run a tool or publish private information.
5. Track both errors and valid answers held for review. Use real, independently labelled cases before claiming improvement in a deployed system.

**Example (synthetic):** A manual lists a device limit of eight units. Its citation cannot support an added claim that the limit is ten. If two records disagree about the same limit, keep the conflict for review instead of silently choosing the top-ranked hit.

## Attribution and limits

The method draws on [Self-RAG](https://github.com/AkariAsai/self-rag) for adaptive retrieval, [FActScore](https://github.com/shmsw25/FActScore) for atomic factual checks, [Promptflow groundedness](https://github.com/microsoft/promptflow/tree/main/examples/flows/evaluation/eval-groundedness) for answer–context comparison, [Guardrails](https://github.com/guardrails-ai/guardrails) for validation boundaries, and [OpenAI Evals](https://github.com/openai/evals) for task-specific evaluation. These are external methods; their research claims and code are not reproduced here.

A private, hand-labelled synthetic trial tested twenty-one claim scenarios. It does not estimate performance on real searches or change ChatGPT's underlying model. The local adapter reads only registered files when deliberately invoked; it is not a background cross-chat retrieval service. Human review, source authenticity and real-world validation remain separate.
