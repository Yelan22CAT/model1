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

Related principle · [Choose a review that can catch a different error](71-independent-verification-and-human-judgment.md).
