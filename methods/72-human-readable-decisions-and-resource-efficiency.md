# 72 — Human-Readable Decisions and Resource Efficiency

An efficient system should let a person understand a recommendation, challenge its basis and stop an action. Make those requirements part of the design before comparing performance.

## Four design principles

1. **Preserve meaning.** Keep the subject, units, comparison rule, source and uncertainty intact across representations. Missing information must stay distinguishable from a measured zero.
2. **Make the decision understandable.** Show the person responsible what the recommendation depends on, what remains unknown and what would change it. Check whether they can explain the consequences in their own words.
3. **Measure the full cost.** Compare equivalent work on representative small and large inputs. Account for conversion, lookup, verification and recovery. Report memory, time and output quality separately.
4. **Keep people in control.** People set goals, define acceptable consequences and retain the power to decline or stop. A successful check grants no authority. Required approvals and limits still apply.

## When to accept an optimization

Use one authoritative record for the human explanation and the machine representation. Check that both preserve the same decision, its supporting evidence and the limits on action. Retain an inspectable source and a tested way back.

If a shortcut hides a disputed assumption, loses an important condition or changes who can act, stop using it for the affected decision. Restore the readable source and recheck the result before relying on it.

## A regression test for a smaller implementation

Two reports are on hold. You replace two checks with a single `on_hold` flag. Every report still shows the right status. Can the next reviewer tell which report is ready when the figures are verified?

| Report | What is missing now | After the same verification arrives |
| --- | --- | --- |
| A | Verification of the figures | The owner can review the release. |
| B | Verification and permission to publish | Wait for permission to publish. |

Both rows start with a hold. A saved flag alone cannot distinguish them. A reviewer who can retrieve the original requirements can recompute the answer. Keep those requirements or a reliable way to recover them. The owner still decides whether to publish.

**Use as little code as possible while preserving the ability to make the right decisions.** Look for an existing function or a standard library feature first. Compare the same cases before and after the change. Check the decision, the reason shown to the user and what happens after the next update. If a distinction disappears, restore it and keep the example as a regression test.

This example uses [the paired handoff test](../research/pre-stop-handoffs-v1.0.md). The emphasis on minimal code and reuse draws on [Ponytail 5](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail/SKILL.md). No performance gain is assumed.

Related principle · [Choose a review that can catch a different error](71-independent-verification-and-human-judgment.md).
