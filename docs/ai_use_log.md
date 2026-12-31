# AI-use log

Tool: Claude Code (Anthropic), December 2026. Used for critique, code, charts and draft text.

| Critique | Accept / Reject | One-line reason |
|---|---|---|
| Ignore the promotion code, because it can be blank, and find discounts from price only | Reject | A filled code is still reliable, so only blank rows are checked by price. |
| Count a blank row as discounted from 10% below the regular price | Reject | No evidence for 10%; a test on rows with a code showed 10% finds 76% of them and 5% finds 87%, so 5% is used. |
| Merge barcodes of the same product, and count the row as discounted if any of them has a code | Accept | Rows that mix discounted and regular barcodes hold only 0.50% of sales value. |
| The average over all years hides that 1989 to 1991 differ from later years | Accept | A year-by-year chart was added to show it. |
| The regular price can include later weeks, so it would leak into the model | Accept | The model will use past weeks only. |
| Use average past volume as the naive baseline | Reject | The baseline should be the current business practice. |
| Advertising or displays in the same weeks could also explain the lower profit | Accept | They are not in the data, so this is stated as a limit; I added competitor prices from my variable map. |
| The $100 target has no basis in the data | Accept | It is now labelled as a proposed threshold. |
| "Raises profit" is unclear, because no discount rule has been tried yet | Accept | The decision rule now says "is predicted to raise". |
