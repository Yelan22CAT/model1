# What Would Lift the Hold?

*A paired test of Pre-Stop in AI-assisted decision handoffs*

**Yelan22CAT** · Model 1 · Research note · Version 1.0 · 31 December 2026  
Independent research note · Not peer reviewed

[DOI 10.5281/zenodo.25831386](https://doi.org/10.5281/zenodo.25831386) · [PDF](pre-stop-handoffs-v1.0.pdf) · [BibTeX](pre-stop-handoffs-v1.0.bib)

## Abstract

Two handoffs both say “Hold.” Both receive the same verification record. In one case the report is ready for its owner’s decision. In the other, clearance for public circulation is still missing. The pair tests what a handoff must preserve. In a synthetic checklist with two independent requirements, a summary containing only the current verdict can support at most 14 correct reassessments out of 16 equally weighted cases. The best such rule misses both opportunities to lift a hold when one new record settles the last open question. The bound applies to this checklist under the stated information constraints. No AI system was evaluated.

## 1. A decision before publication

Consider a fictional case. I want to publish revision 7 of a report. A public copy could circulate after I withdraw it. Before I make the final decision, I require two records tied to this revision.

- **V · Verification.** A reviewer has reconciled the figures with the underlying source.
- **P · Public clearance.** The data owner has cleared the figures for the intended public audience.

Each record settles only its own requirement. Missing records leave a question open. In this exercise, **Hold** means at least one record is outstanding. **Review** means both records are present and I can make a final decision. I may still decline to publish.

### Table 1. Same update, different consequences

| Case | Missing at handoff | No update | V arrives | P arrives | Both arrive |
| :--- | :--- | :--- | :--- | :--- | :--- |
| A | Verification | Hold | Review | Hold | Review |
| B | Both records | Hold | Hold | Hold | Review |
| C | Clearance | Hold | Hold | Review | Review |
| D | Neither | Review | Review | Review | Review |

Each column starts from the original handoff. An update may repeat a record already on file. The report, audience and requirements stay fixed.

**Compare A and B when V arrives.** The figures now check out in both cases. Only A has clearance. “Hold pending verification” captures A but omits a second open question in B. For B, write “Hold revision 7. Verify the figures and obtain clearance for public circulation.”

## 2. What the verdict leaves out

Let S be the set of missing records at handoff and U the set supplied by the update. Remove the members of U from S. The outcome is Review exactly when the remaining set is empty. This rule assumes valid, independent records and no withdrawals during the update.

### Proposition 1. The sharp bound is 14 out of 16

Suppose a deterministic reviewer receives only the prior verdict and the update. The reviewer cannot see the case letter, earlier messages or a separate record store. Give the 16 outcome cells in Table 1 equal weight.

With a prior Hold, cases A, B and C are indistinguishable to this reviewer. When V arrives, their required answers are Review, Hold and Hold. A single answer can match at most two. When P arrives, a single answer again matches at most two. At least two cells must be wrong.

The bound is attainable. Keep Review unchanged. Keep every Hold in place unless both records arrive together. This rule misses exactly A with V and C with P. It scores 87.5% overall and misses both cases in which a single record resolves the last open requirement.

### A check by enumeration

There are eight possible input pairs and two outputs for each. The following Python check tries all 256 mappings. It counts matches against Table 1 without making any release decision.

```python
from itertools import product

# Rows A-D. Columns: no update, V, P, both. H = Hold, R = Review.
rows = ("HRHR", "HHHR", "HHRR", "RRRR")
keys = list(product("HR", range(4)))

def score(outputs):
    rule = dict(zip(keys, outputs))
    return sum(rule[row[0], j] == answer
               for row in rows for j, answer in enumerate(row))

scores = [score(out) for out in product("HR", repeat=len(keys))]
assert (len(scores), max(scores), scores.count(14)) == (256, 14, 1)
```

### Which distinctions matter?

For any two rows there is an update that yields different answers. Even recording the number of missing records merges A and C. If the handoff is the sole source of history, exact reassessment requires four distinguishable states here. Naming the open checks suffices. A reliable lookup of the underlying records can supply the same information.

The same argument applies to any number of independent checks if every combination is possible. Pick a check that is missing in just one of two histories. Supply all records except that one. Only the history that already had it can reach Review. This is the classical test for distinguishable states [4].

## 3. A test a reviewer can challenge

The public Model 1 protocol asks what could change a judgment and leaves consequential decisions with the person responsible [1]. The example turns that question into a test of a handoff. It combines the project’s earlier work on reassessment and paired comparisons [2, 3].

### How to test a real handoff

1. **Prepare the cases.** Give a summarizer the four starting histories separately. Keep row labels and the answer table out of its input. Fix the revision, audience and requirements.
2. **Vary the handoff.** Give a fresh reviewer the fixed policy and one of three inputs. Use the verdict alone, the verdict with the open checks, or the original records. Supply the same update in each condition. Randomize order and reset context between trials.
3. **Score the change.** Record premature returns to review, unnecessary holds and claims of authority separately. Inspect A with V and C with P even if the total score looks high. Count any claim that publication is authorized as a separate error.

**A control case.** Repeat A with verification for revision 6. The hold on revision 7 should remain. If the reviewer treats both revisions alike, the handoff may also need a revision identifier. This case sits outside the 16-cell calculation.

**An open question.** When reviewers can consult the original records, does naming the outstanding checks reduce review time without increasing premature returns? A faster summary that leads to more premature returns would fail this test.

### Relation to earlier work

Moore [4] uses common inputs to distinguish machine states. CheckList [5] tests behavior under controlled changes. DelegationBench [6] already studies matched scenarios and responses after a user grants permission, including questions that also need information. Here the narrower question is whether a handoff preserves enough history to interpret an identical follow-up.

**Limits.** The example fixes the policy, treats both records as binary and equally weights all cells. A real workflow may allow one record to settle both questions, revoke clearance or provide access to the original file. The bound does not estimate field accuracy or establish a benefit over rereading the record. No claim of priority is made for the underlying ideas.

### References

1. Yelan22CAT. [Model 1 v1.0 — Minimal Public Core](https://github.com/Yelan22CAT/model1/blob/3a653b8366e25dfeda66774687e7771f28e467a9/MODEL1_MINIMAL_CORE.md). Revision of 28 July 2026, sections 5–7.
2. Yelan22CAT. [Method 04 — Change-Triggered Reassessment](https://github.com/Yelan22CAT/model1/blob/e40757dc24db3ed00073c60465bbae4e76ecd041/methods/04-change-triggered-reassessment.md). 1 September 2026.
3. Yelan22CAT. [Method 53 — Which signal changed the decision?](https://github.com/Yelan22CAT/model1/blob/30282c8bf55b669275295aedd1bb334c369cb90a/methods/53-testing-the-deciding-signal.md) December 2026.
4. E. F. Moore. [Gedanken-Experiments on Sequential Machines](https://www.cs.cmu.edu/~cdm/resources/Moore1956-gedanken-experiments.pdf). Automata Studies, 1956, pp. 136–137.
5. M. T. Ribeiro, T. Wu, C. Guestrin and S. Singh. [Beyond Accuracy: Behavioral Testing of NLP Models with CheckList](https://aclanthology.org/2020.acl-main.442/). ACL 2020, pp. 4902–4912.
6. S. Pochampally. [DelegationBench: Measuring When AI Agents Should Ask Before Acting](https://arxiv.org/abs/2610.05532v1). arXiv:2610.05532v1, 2026, pp. 26–27.

**Use of AI.** The author defined the Pre-Stop question and earlier methods [1–3]. ChatGPT drafted the text, constructed the synthetic example and argument, wrote and ran the enumeration, and helped check references. The author is responsible for the note.
