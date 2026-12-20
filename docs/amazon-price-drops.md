# Review Amazon price drops across two Apify runs

A lower number can reflect a different size, currency or offer. This manual n8n workflow separates likely drops from rows you should review. It expects an export with one product variant per ASIN, a stable product URL and a nested price object.

[View the workflow](../workflows/compare-amazon-offers.json) · [Inspect the fictional example](../samples/amazon-example.json) · [Actor and pricing](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff)

## Import and test

1. In n8n choose **Import from URL**, then paste the URL below. Review the request and code before running.

```text
https://raw.githubusercontent.com/deeprsi/apify-dataset-workflows/main/workflows/compare-amazon-offers.json
```

2. Select a stored **Bearer Auth** credential in **Compare on Apify**. Store your Apify token only in the credential. No other accounts, webhooks, sheets or schedules are needed.
3. Execute the sample. The workflow sends the fictional data to the paid Actor we maintain. At $0.50 per 1,000 output rows the 10 rows cost $0.005. Both branches run after this charge. The request sets a $0.01 Actor cap per execution, enough for 20 output rows at this price. n8n hosting may have its own costs.
4. Check **Comparable price drops**, **Needs manual review** and **Check offer and currency** before connecting a destination.

| Sample ASIN suffix | Expected result | Why |
| --- | --- | --- |
| 01 | Drop | 105 to 99 USD. Saving 6 USD, 5.71% lower. |
| 02 | Unchanged | 25 in both exports. |
| 03 | Review | Currency changed from USD to CAD. |
| 04 | New | This child ASIN has no prior match. |
| 05 | Review | Current price is unavailable. |
| 06 | Review | Variant size changed. |
| 07 | Review | Two current rows have conflicting prices. |
| 08 | Review | Both show a dollar sign but the product URL changed. |
| 09 | Review | Current amount is text. |
| 10 | Increase | 50 to 55 USD. |

The first branch produces one row. The second produces six. All ten classifications are visible on **Check offer and currency**. The built-in code node reads a single row, checks the fields and returns a small summary. It has no network or filesystem calls.

## Use completed datasets

Replace the whole **Two product exports** input with the following object. Insert your own two 17-character dataset IDs. The earlier dataset must be unique by ASIN.

```json
{
  "datasetIds": ["CURRENT_DATASET_ID"],
  "previousDatasetId": "PREVIOUS_DATASET_ID",
  "keys": ["asin"],
  "urlFields": ["url"]
}
```

The workflow uses the fields below. The structure is based on the documented output of [Amazon Product Scraper by Junglee](https://apify.com/junglee/amazon-crawler) and [Amazon Product Scraper by Alfalfa](https://apify.com/alfalfa/amazon-product-scraper). Verify the actual field names, marketplace and units in your exports. Neither scraper is called by this workflow.

```json
{
  "asin": "DEMO000001",
  "url": "https://shop.example.com/dp/1",
  "price": {"value": 99, "currency": "USD"}
}
```

**Check comparability first.** Use the same marketplace, seller, variant, condition, tax treatment and quantity. A currency symbol alone cannot identify the currency. Compare one offer per child ASIN. The workflow skips nonpositive and missing amounts, numeric strings, missing currency, changed currency, conflicting rows and missing or changed URLs. The Actor removes selected tracking parameters from URLs before checking them. Changes to variantAttributes, variantId, size, color, sellerId, seller, packSize, unit or marketplace also route rows to review when those fields are supplied. It cannot detect an unreported variant switch. A URL change can send an otherwise valid price drop to review.

Rows without an ASIN are rejected by the Actor before filtering. Inspect **SUMMARY** and **ISSUES** for rejected rows. A previous-only product does not appear in this workflow. A missing match is insufficient evidence that a seller removed a product.

**Test scope.** Both inline samples and two simulated dataset IDs were run through n8n 2.49.9 in an isolated container. A local HTTP fixture used the Actor comparison logic and a dummy credential. No live Amazon products were fetched. The workflows send input to Apify only when you execute them with your credential. See [setup and troubleshooting](n8n.md) for caps and timeouts.
