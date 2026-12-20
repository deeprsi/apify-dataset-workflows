# Find unseen Google Maps places across multiple exports

Comparing just the last two exports can mark a returning location as new. A cumulative list of place IDs avoids that mistake. This manual n8n workflow also merges overlapping areas, keeps separate branches with the same name and sets conflicting records aside.

[Inspect the workflow](../workflows/unseen-map-places.json) · [Fictional sample](../samples/places-example.json) · [Try a smaller merge on Apify](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff/examples/deduplicate-google-maps-by-place-id)

**What “unseen” means.** The place ID was absent from the history you supplied. This says nothing about when the business opened. The workflow processes existing exports. It cannot reduce charges for data already collected.

## Try two passes

In n8n choose **Import from URL** and paste the following URL.

```text
https://raw.githubusercontent.com/deeprsi/apify-dataset-workflows/main/workflows/unseen-map-places.json
```

1. Inspect the workflow. Use a saved Apify Bearer Auth credential on **Compare on Apify**. The template contains no key. We maintain the paid Actor it calls.
2. Run the fictional sample. Six current records describe four locations. **Unseen places** returns one branch. **Review conflicts** returns one unresolved place ID and source references.
3. Open **Prepare next history**. The proposed list of four keys retains a previously seen place missing from both current areas. It excludes the new place with conflicting values.
4. For a second pass, replace **only** the `previous` array in **Current areas and seen IDs** with the `proposedHistory` array from step 3. Execute the same inputs again. Expect zero unseen locations and the same unresolved conflict. No other destination or persistent database is changed.

| Place ID | First pass | Second pass |
| --- | --- | --- |
| sample-n1 | Known branch | Known branch |
| sample-n2 | Unseen branch with the same name, gains the missing category | Known branch |
| sample-returning | Known from an older export | Still known |
| sample-absent | Retained in history despite being absent | Retained in history |
| sample-c1 | Review ratings 4.8 and 4.7 | Still needs review |

**Cost.** Each pass writes four current rows at $0.50 per 1,000 unique output rows. The sample costs $0.002 per pass or $0.004 for both. The Actor bills known and conflicting rows too. The example caps Actor charges at $0.01 per execution, enough for 20 output rows at the listed rate. Review [pricing](https://apify.com/keyed_center_xnz/dataset-merge-validate-diff) and separate n8n costs before using your data.

## Use your own places

The example accepts a JSON array of previously seen identifiers and one or more current sources. To use finished Apify datasets, replace the entire input of **Current areas and seen IDs** with the object below and substitute your actual dataset IDs and known keys.

```json
{
  "keys": ["placeId"],
  "previous": [{"placeId":"known-1"}, {"placeId":"known-2"}],
  "datasetIds": ["FIRST_DATASET_ID", "SECOND_DATASET_ID"]
}
```

- Choose the current datasets only. Each dataset ID is 17 alphanumeric characters. Keep `previous` as a unique list of objects, each containing just the text field `placeId`. Use an empty array only when starting an empty history. Never drop a historical ID just because the latest export missed it.
- Use exports that already contain placeId. If a required key is missing, the Actor skips that row. Review the run's **ISSUES** and **SUMMARY** before replacing history. Missing fields may indicate an incompatible input. The output does not include a contact or marketing action.
- The workflow treats a row as unseen only when it is absent from the submitted history and has no conflicting values. Confirm unresolved rows using their source positions. For the sample, inspect the two values for sample-c1 before adding it to your own list.
- Save a backup and reconcile accepted results before using the proposed history. This is a manual example. Keep one writer for the history. Overlapping runs with the same previous list could report the same record twice. The workflow has no transaction or exactly-once guarantee.
- The Actor allows up to 100,000 input rows or 25 MB across prior and current data combined, with additional artifact limits. Inline input limits also apply. For large batches, group by a stable key so all rows for the same place stay together. Never overwrite a complete history with the output of just one partition.
- Your n8n instance and Apify process and may store your inputs. Only provide data you are authorized to use. Keep credentials, private data and execution logs out of issues.

**Verification.** Both inline rows and simulated dataset IDs were tested in two consecutive passes on n8n 2.49.9. A local fixture used the comparison logic with dummy credentials. No production call or live Google Maps lookup was used in these tests.
