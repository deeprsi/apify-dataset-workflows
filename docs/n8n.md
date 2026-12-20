# Compare two Apify datasets in n8n

[Workflow file](../workflows/compare-sku-prices.json) · [Expected input](../samples/compare-product-prices-by-sku.json) · [Actor and current pricing](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff)

This is a manual workflow with four built-in n8n nodes. It makes one request to the Apify Actor we maintain. The sample has been imported and executed on n8n 2.49.9 in an isolated test with a local HTTP fixture running the same comparison logic. The test used synthetic rows and a dummy credential.

## Test the sample

1. Import the JSON with [n8n’s import menu](https://docs.n8n.io/workflows/export-import/). Review all four nodes before execution.
2. Open **Compare on Apify**. Create or select a [Bearer Auth credential](https://docs.n8n.io/integrations/builtin/credentials/httprequest/). Store the token value without adding the word Bearer. Use the minimum permissions needed to run this Actor and read the selected inputs.
3. Leave **Two SKU snapshots** unchanged. Choose **Execute workflow**. At the listed price the three output rows cost $0.0015. The last node returns one item with SKU A1. The change is under `_merge.delta.price`.
4. Connect a destination only after checking the result. No notification, schedule or webhook is included. Re-running the same input can produce the same change again and incur another charge.

## Compare real completed runs

In **Two SKU snapshots**, replace the entire JSON value with the following object. Substitute the two **dataset IDs**, not Actor IDs or run IDs. Each ID is 17 alphanumeric characters. Use a fresh, complete run on each side.

```json
{
  "datasetIds": ["CURRENT_DATASET_ID"],
  "previousDatasetId": "PREVIOUS_DATASET_ID",
  "keys": ["sku"]
}
```

The earlier dataset must have one row per key. If it contains duplicates, merge it first and select the merged dataset as the baseline. For feeds where SKU can repeat, use a composite key such as `["shop", "sku", "currency"]` when those fields are present. If your files use `item_code` and `sale_price`, add `"aliases": {"item_code":"sku","sale_price":"price"}` to apply the same names to both datasets.

Use comparable prices with consistent currency, units and types. Numeric 9 and text "9" are different values. The filter assumes a single price value per SKU. For nested prices, project the desired amount and currency into separate columns before comparing.

## Understand the cap and results

- The [synchronous API request](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post) in this template has a 90-second timeout and `maxTotalChargeUsd=0.01`. At $0.0005 per output row this allows up to 20 rows at the current rate. A 21-row output exceeds this limit even if only one price changed. Split by key or deliberately set a higher cap after estimating the cost. Review the status of a timed-out run in Apify before retrying.
- The Actor counts each unique output row before the n8n Filter. It charges for both unchanged and changed rows, including rows with conflicts. Rejected inputs and merged duplicates add no separate row charge. There is no free trial implied by the sample.
- Only changed prices with both old and new values pass the filter. New products, missing prices, non-price edits, unchanged rows and any row with a merge conflict are excluded. Check **ISSUES** in the Actor run when results look incomplete. Absence of an alert does not prove a product disappeared.
- A 401 or 403 response calls for checking the stored credential, its permissions and dataset ownership. If the result is empty, check the exact field names in the source and compare the reported input, rejected and output counts.
- Sending real data makes it available to your n8n instance and Apify under their storage and retention settings. Do not post execution logs or credentials in public issues.

For two small, unique-key CSV files that must stay on your device, use the [offline tool](../README.md#compare-two-csv-files-offline).
