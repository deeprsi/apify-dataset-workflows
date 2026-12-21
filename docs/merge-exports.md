# Merge overlapping exports without losing distinct rows

Use these self-contained examples to test a match key before trusting it with a full export. The sample records are fictional. You can inspect them without an account. Each linked **Run example** opens the paid Apify Actor we maintain. Each sample produces three output rows for $0.0015 at $0.50 per thousand. Check the current price before running a larger job.

## Use a finished Apify dataset

1. Open the [four-row place example](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/deduplicate-google-maps-by-place-id) to see how two overlapping exports become three places. Compare the [expected rows](#place-id-across-overlapping-areas) with your own export's columns.
2. For a real export, open the [Actor in Apify Console](https://console.apify.com/actors/GeC5XKcBOjhf1NbHO). Start with a fresh input and turn off **Try sample data**. Choose a completed run's output under **Current Apify datasets**. Leave **JSON rows or CSV text** and both previous-data fields empty. You can include other finished datasets that share the same key.
3. Set **Match by** to the exact column name or names. The default `id` would reject all four place rows because those rows use `placeId`. Review the charge limit before running. A batch of 2,000 distinct locations costs $1 at the listed rate, even if all are unchanged.
4. Check **SUMMARY** for rejected rows and **ISSUES** for disagreements. Only use **CLEAN.csv** after verifying the result. Original datasets are read-only.

| Export | Match by | Common mistake |
| --- | --- | --- |
| Overlapping map searches | `placeId` | The same business name can appear at multiple addresses. |
| Review exports | `placeId`, `reviewId` | Matching by place alone collapses distinct reviews. |
| Inventory | `sku` within one catalog | Two stores can assign the same SKU to different items. Add a store key when needed. |
| One job board | `companyName`, `id`, `location` | Matching on title loses jobs in other cities. Use the general preset for these exact column names. |

### Input for an Apify integration

Apify can pass the output of a successful source run to another Actor. The integration form for our Actor starts with the source dataset variable and `demo` off. Change the default key to fit the source. For the place example, the input should look like this.

```json
{
  "datasetIds": ["{{resource.defaultDatasetId}}"],
  "keys": ["placeId"],
  "demo": false
}
```

The variable only works in the [Apify integration form](https://docs.apify.com/integrations/actors). For a one-time run, use the dataset picker. Each trigger processes the current dataset independently and can incur a new charge. Check the event and budget before enabling an integration. The $0.01 cap in this repository's n8n files does not apply here. For a cumulative list of known locations, see the [two-pass example](unseen-map-places.md).

We checked the input locally by substituting a fictional dataset ID. No live trigger was used.

## SKU across inventory files

[Input JSON](../samples/merge-inventory-csv-by-sku.json) · [Run example](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/merge-inventory-csv-by-sku)

One file has a product identifier named `sku`. The second uses `code`. Map the second source with `{"code":"sku"}`, then match by `sku`. Put the authoritative catalog first.

| SKU | Catalog | Warehouse | Result |
| --- | --- | --- | --- |
| A1 | Desk at 99 | Price 109 and stock 4 | Keep 99, add stock 4 and flag the conflicting price. |
| B2 | Lamp at 25 | — | Keep B2. |
| C3 | — | Price 60 and stock 2 | Add C3. |

The audit flag on A1 should be true. In **ISSUES**, look for both 99 and 109. If stores can reuse a SKU, add your store identifier to the keys. Keep zero-padded identifiers as strings.

## Place ID across overlapping areas

[Input JSON](../samples/deduplicate-google-maps-by-place-id.json) · [Run example](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/deduplicate-google-maps-by-place-id)

A name alone would merge both Harbor Bakery branches. In the sample, `sample-n1` and `sample-n2` represent different locations. The same `sample-n1` appears in two area exports. Matching by `placeId` gives three places from four rows.

| ID | Result |
| --- | --- |
| sample-n1 | Keep rating 4.6, add Bakery and flag 4.7 for review. |
| sample-n2 | Keep the other Harbor Bakery branch at a different street. |
| sample-c1 | Keep Juniper Books. |

Check the source schema first. The [Compass](https://apify.com/compass/crawler-google-places) and [Kaix](https://apify.com/kaix/google-maps-places-scraper) examples show a placeId field. A file with `place_id` would need a mapping. Rows with missing IDs go to **ISSUES**. Do not guess their identity from a shared brand or phone number.

## Check owner replies in Google Maps reviews

[Inspect the fictional input](../samples/compare-google-maps-reviews-owner-replies.json) · [Run example](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/compare-google-maps-reviews-owner-replies) · [Check keys offline](../README.md#find-duplicate-keys-across-csv-files)

Imagine a business reviewing two overlapping exports against yesterday's list. The [Compass review data example](https://apify.com/compass/google-maps-reviews-scraper) includes `placeId`, `reviewId` and `responseFromOwnerDate`. Our five fictional rows use just these fields and a star rating. No reviewer names or review text are needed.

| Record | Appears in | Expected result |
| --- | --- | --- |
| north / r1 | A1 and B1 | **Changed**. The second file supplies an owner reply date that was absent in the baseline. |
| north / r2 | A2 | **Unchanged**. It has the same rating as before. |
| north / r3 | B2 | **Added**. This ID was absent from the supplied baseline. |
| west / blank | A3 | **ISSUES**. The missing review ID prevents a reliable match. |

The offline checker groups the two current CSVs. To inspect reply dates, run the Apify example with its two-row previous snapshot. It writes three rows at a listed total of $0.0015, including the unchanged one. In **Audit trail**, check the change to `responseFromOwnerDate`. **ISSUES** identifies the incomplete third row of window A.

For real exports, compare the same fields and value types over time. An omitted date column can make an existing reply look new. A later export can also add data the earlier export missed. If two current files contain different nonempty dates, inspect the conflict before deciding which is newer. Keep the original data for review. Nothing here fetches reviews or sends replies.

## Job postings with the same title

[Input JSON](../samples/deduplicate-job-postings-by-company-id-location.json) · [Run example](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/deduplicate-job-postings-by-company-id-location)

The example uses three matching fields from two exports from the same job board.

```json
{
  "keys": ["companyName", "id", "location"],
  "urlFields": ["url", "applyUrl"]
}
```

Two input rows for Fable Orchard, 07, Boston combine into one. The listing URL keeps its language parameter, while the application link loses its tracking parameter. Fable Orchard in Austin stays separate. Mica Harbor in Boston also stays separate, even with the same job ID and title.

Use the general preset when both `url` and `applyUrl` exist. Mapping both fields into one would create a duplicate column and reject the row. The jobs preset is useful for a feed with `jobId`, `jobTitle` and `applyUrl` when the canonical names are absent. Across platforms, include a stable board identifier because different boards can reuse the same ID.

## Check your first output

In the run results, inspect **SUMMARY** for rejected rows, **ISSUES** for conflicts, and **Audit trail** for source positions. **CLEAN.csv** omits audit metadata. Keep the original run when investigating mismatches. Start with a small redacted input you have permission to process. Share only invented rows in public questions.
