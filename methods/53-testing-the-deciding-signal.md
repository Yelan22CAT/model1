# 53 — Which signal changed the decision?

A mailroom sorts envelopes into two trays. Routing labels determine the tray. Envelope colour has no bearing on delivery. A trial ends with two envelopes in each tray, just as expected. Did the sorter follow the labels?

## Change one thing at a time

Use test envelopes with legible labels. Write down the expected tray before running the trial. The two fictional sorters below produce exactly the same tray totals.

| Envelope | Label | Paper | Sorter A | Sorter B |
| --- | --- | --- | --- | --- |
| 1 | North | White | North | North |
| 2 | South | White | South | North |
| 3 | North | Blue | North | South |
| 4 | South | Blue | South | South |

Compare envelopes 1 and 2. The label changes, so the tray should change. Now compare 1 and 3. Only the paper changes, so the tray should stay the same. Sorter A gets all four right. Sorter B gets two right, with decisions that track paper colour in this sample.

Before attributing the failure to colour, check whether the ink is harder to read on blue paper. Repeat with equally clear labels and shuffled order. A poor scan would call for a different fix.

## Separate judging a result from producing it

1. Show a reviewer one fixed recording of an envelope reaching North. Change the expected destination from North to South. The reviewer should change the verdict.
2. Start two new trials with the same setup. Use each destination once, in random order, and label each envelope before the run. Observe the tray each envelope actually reaches.

The first test checks the reviewer. The second checks the sorter. A pass on one leaves the other open.

Compare the printed label, the scanner reading, the routing decision and the observed tray for each envelope. If the scanner reading is unavailable, record that gap. The first visible mismatch gives you a place to investigate. Test a proposed fix against the same cases and then try fresh envelopes.

[Next exercise on checking the reference](54-when-matching-totals-hide-mistakes.md) · [Methods index](README.md)
