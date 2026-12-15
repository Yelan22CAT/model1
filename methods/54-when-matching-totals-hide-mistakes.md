# 54 — When matching totals hide mistakes

A library sends 30 books to three branches. A new dispatch list survives a file conversion exactly and still totals 30. Can the driver rely on it?

In this fictional exercise, each branch has a dated request. Match the list to those requests by branch identifier.

| Branch | Books requested | Dispatch list | Difference |
| --- | ---: | ---: | ---: |
| Cedar | 6 | 9 | +3 |
| Lake | 9 | 6 | −3 |
| Park | 15 | 15 | 0 |
| **Total** | **30** | **30** | **0** |

Cedar gets three extra books while Lake falls three short. The conversion faithfully preserved a mistake that was already in the list.

## Check the reference too

Suppose the reviewer copied the dispatch list into a spreadsheet labelled “expected.” Every row would pass. Ask the branches for their original requests and check the request dates. A second copy of the dispatch list provides no independent confirmation.

Try two controls before trusting the comparison.

- **Reorder complete rows.** The result should still pass when every quantity travels with its branch identifier.
- **Swap only two different quantities.** The comparison should flag the two affected branches even though the total still matches.

There are six ways to assign the three distinct quantities to these branches. All six preserve the total. Just one matches all three requests. Those six arrangements illustrate the weakness of a total check. They tell us nothing about how often a real dispatch team makes mistakes.

## Correct the right record

If a clerk copied the original request incorrectly, keep the earlier entry and link its correction to the request. If Lake later changes its order, keep the original request valid for its own date and record when the change took effect.

Finally, check what arrived. A corrected list can establish the planned allocation. The receiving branches can confirm the actual deliveries.

[Related exercise on one reported outcome](51-what-one-successful-trial-can-tell-you.md) · [Methods index](README.md)
