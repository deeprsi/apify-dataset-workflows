# Check CSV duplicates, compare prices by SKU and merge Apify datasets

[中文说明](docs/zh-CN.md) · [CSV key checker](https://github.com/deeprsi/apify-dataset-workflows/releases/latest/download/check-csv-keys.html) · [Price comparison](https://github.com/deeprsi/apify-dataset-workflows/releases/latest/download/compare-prices.html) · [n8n setup](docs/n8n.md)

**[Preview a four-row CSV merge on Apify](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/merge-inventory-csv-by-sku)** · [Inspect the input here](samples/merge-inventory-csv-by-sku.json)

A catalog lists SKU A1 at 99. A warehouse calls it code A1, lists a price of 109 and has four units in stock. The merged row keeps the catalog price, fills in stock and flags both prices in **ISSUES**. Three distinct SKUs come out of four rows.

Opening the example is free. Running it on our paid Actor costs $0.0015 at the listed rate. You can inspect the fictional data without downloading a tool or setting up n8n.

| Task | Start here | Actor charge for one sample run |
| --- | --- | ---: |
| See which Google Maps place IDs appear only in the second CSV | [Compare two exports by place ID](#compare-two-google-maps-csv-exports-by-place-id) | Free |
| Find duplicate and incomplete keys in one or two CSVs | [Offline key checker](#find-duplicate-keys-across-csv-files) | Free |
| Compare two CSV files on your device | [Offline browser tool](#compare-two-csv-files-offline) | Free |
| Clean a finished Apify dataset without n8n | [Pick a dataset and match key](docs/merge-exports.md#use-a-finished-apify-dataset) | $0.0015 for 3 places |
| Find new owner reply dates in overlapping review exports | [Google Maps reviews example](docs/merge-exports.md#check-owner-replies-in-google-maps-reviews) | $0.0015 |
| Keep only changed prices in n8n | [SKU workflow](docs/n8n.md) | $0.0015 |
| Separate price drops from currency and variant changes | [Amazon offer workflow](docs/amazon-price-drops.md) | $0.005 |
| Find new places without forgetting older locations | [Google Maps export workflow](docs/unseen-map-places.md) | $0.002 |

The dataset guide and three n8n workflows use the [paid Apify Actor we maintain](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff). The files are free to inspect. All three n8n workflows start manually and cap the Actor at $0.01 per execution. Direct runs on Apify have their own spending limit.

## Compare two Google Maps CSV exports by place ID

Open the [offline CSV checker](https://github.com/deeprsi/apify-dataset-workflows/releases/latest/download/check-csv-keys.html) and select **Places**. Two searches return four rows. Matching by name would combine two branches of Harbor Bakery. Keep `placeId` selected and try the three filters.

| Filter | Place ID | What to check |
| --- | --- | --- |
| In both | sample-n1 | The same bakery appears in row 1 of each export. |
| A only | sample-n2 | A second branch shares the bakery name but has a different ID. |
| B only | sample-c1 | Juniper Books appears in row 2 of the second export. |

For your files, put the earlier export in A and the later one in B. Choose **Read columns**, select `placeId` and check **Missing keys** first. **B only** means absent from the complete keys in A. A business may have been left out of an earlier export. A key repeated twice within B can appear under both **Duplicates** and **B only**.

To merge the rows and review a rating conflict, [preview the extended example on Apify](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/deduplicate-google-maps-by-place-id). Previewing is free. Running it on our paid Actor costs $0.0015 for all three output rows, even if you only care about one. For more than two exports, [compare against a cumulative history in n8n](docs/unseen-map-places.md).

## Find duplicate keys across CSV files

1. [Download check-csv-keys.html](https://github.com/deeprsi/apify-dataset-workflows/releases/latest/download/check-csv-keys.html) and open it in your browser. You can [inspect the source](tools/check-csv-keys.html) first. No account or connection is needed after download.
2. Select **Reviews**. Five rows contain three distinct reviews, one extra match and one row missing its ID. Choose **Try placeId** to see how three reviews of one store would collapse into a single group. Switch back to `placeId` and `reviewId` together.
3. For your own files, choose **Clear files**, then open or paste one or two CSVs. Select **Read columns** and choose one or more shared columns. **Duplicates** shows matching rows and **Missing keys** shows incomplete ones. Check the original values before deciding what to merge.
4. **Download row numbers** saves every page of the current view. It lists group numbers, status, file letters and data row positions. Row 1 follows the header. No source values or filenames are exported.

Use UTF-8, comma separators and a header row. Each file can have 10,000 data rows, 100 columns and 1 MB. Trimmed keys are case-sensitive. Leading zeroes count. No files leave the browser. The optional cost estimate assumes the same input rows and keys on Apify, with the general preset and no extra rules. Opening the checker never runs the Actor.

<details>
<summary>Preview the review example</summary>

![A five-row review export with three distinct review keys, one extra match and one missing review ID](docs/csv-key-check.png)

</details>

## Compare two CSV files offline

| SKU | Previous | Current | Result | Sent by the n8n filter |
| --- | ---: | ---: | --- | --- |
| A1 | 105 | 99 | Changed | Yes |
| B2 | 25 | 25 | Unchanged | No |
| C3 | — | 60 | New | No |

1. [Download compare-prices.html](https://github.com/deeprsi/apify-dataset-workflows/releases/latest/download/compare-prices.html) and open the saved file in a browser. You can [inspect the source](tools/compare-prices.html) first.
2. Check the built-in sample, then choose **Clear**. Open or paste the previous and current UTF-8 CSV files. Both need a header row.
3. Enter the matching and comparison column names. Choose **Compare files**, filter to **Changed** and select **Download view** to save all matching rows.

This tool works without an account, uploads, cookies or a network connection. It compares up to 10,000 data rows, 100 columns and 1 MB per file. Each ID must be unique within its file. Repeated IDs stop the comparison. Values are trimmed and compared as text, so 9 and 9.00 differ. Match the currency, units and variant first. An absent item may come from a partial export.

Try [previous.csv](samples/previous.csv) and [current.csv](samples/current.csv). The two files should produce the table above.

<details>
<summary>Preview the local tool</summary>

![Offline price comparison showing one changed SKU, one unchanged SKU and one new SKU](docs/price-diff.png)

</details>

## Filter price changes in n8n

[Workflow JSON](workflows/compare-sku-prices.json) · [Setup and troubleshooting](docs/n8n.md) · [Run the same sample on Apify](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/compare-product-prices-by-sku)

In n8n, choose **Import from URL** and paste the following URL.

```text
https://raw.githubusercontent.com/deeprsi/apify-dataset-workflows/main/workflows/compare-sku-prices.json
```

The workflow uses a manual trigger, an Edit Fields node, one HTTP Request and a Filter. Select a saved **Bearer Auth** credential in **Compare on Apify** before running. Use your own Apify API token in the credential only. The file contains no token or credential ID. The final node keeps price changes with two known values and no merge conflict. Connect your next step after that node.

**Cost and data flow** — We maintain the [paid Apify Actor](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff) used by this workflow. Running the workflow sends the input to Apify. The Actor charges $0.50 per 1,000 unique output rows, including unchanged rows. The sample writes three rows for $0.0015 before n8n filters them down to one. The template sets an Actor budget of $0.01 per execution. Confirm current pricing and any separate n8n hosting costs before running. The offline HTML tool does not call the Actor.

## Review Amazon price drops by ASIN

For exports with a nested price such as `{"value":99,"currency":"USD"}`, use the [Amazon offer workflow](workflows/compare-amazon-offers.json) and [step-by-step guide](docs/amazon-price-drops.md). It separates lower prices from changed currencies, changed variants, missing amounts and conflicting rows. The manual sample sends ten output rows through the paid Actor for $0.005 at the listed rate. Expect one drop and six rows for review.

## Find new places across Google Maps exports

Use the [cumulative place ID workflow](workflows/unseen-map-places.json) to tell a previously unseen branch from a location that was missing in the last export. It preserves known IDs, combines overlapping areas and separates conflicting rows for review. The [two-pass walkthrough](docs/unseen-map-places.md) uses fictional data and costs $0.002 per pass at the listed Actor rate.

## More Apify input examples

[Choose a match key, handle conflicting values and check the output](docs/merge-exports.md).

| Task | Input file | Expected result |
| --- | --- | --- |
| [Merge inventory CSVs by SKU](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/merge-inventory-csv-by-sku) | [JSON](samples/merge-inventory-csv-by-sku.json) | Four rows become three. A1 keeps price 99, gains stock 4 and flags a competing price of 109. |
| [Compare product prices](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/compare-product-prices-by-sku) | [JSON](samples/compare-product-prices-by-sku.json) | A1 drops from 105 to 99. |
| [Compare Google Maps reviews and owner replies](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/compare-google-maps-reviews-owner-replies) | [JSON](samples/compare-google-maps-reviews-owner-replies.json) | Three valid reviews. One gains a reply date, one stays the same and one is new. The row without an ID goes to ISSUES. |
| [Deduplicate Google Maps exports by place ID](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/deduplicate-google-maps-by-place-id) | [JSON](samples/deduplicate-google-maps-by-place-id.json) | Overlapping results merge. Two branches with the same name and different IDs remain separate. |
| [Deduplicate job postings](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/deduplicate-job-postings-by-company-id-location) | [JSON](samples/deduplicate-job-postings-by-company-id-location.json) | Keep the same job ID in different cities or at different companies. The matching rows combine listing and application links. |

Use only data you have permission to process. When asking for help in [Issues](https://github.com/deeprsi/apify-dataset-workflows/issues), include the tool or n8n version, the expected result and a minimal fictional example. Keep real exports, tokens, private dataset IDs and execution logs out of public issues.
