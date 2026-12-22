# Dandiset validation status

[Open the dashboard](./reports/linkml_translation/dandi/summary.md)

Start with **migrated metadata** to compare validators against the current DANDI schema.
Check **raw metadata** for compatibility with archived records and **normalized metadata** to see whether the conversion accepts what the original Pydantic model produces.

The **Original Pydantic** column shows which records the original DANDI model accepts.
**Original JSON Schema** shows which differences already exist when DANDI exports that model.
Compare **Direct JSON Schema** with **JSON Schema from generated Pydantic** to see whether going through Pydantic changes which records pass.
All three JSON Schemas use the same format checks.
**Generated Pydantic** shows whether converting back to Pydantic changes the result.
Open **Comparison** for the errors behind each disagreement.

## Which JSON Schema export should we maintain?

In the migrated table, find the row that pairs **Direct JSON Schema** with **JSON Schema from generated Pydantic**.
**Only A accepts** counts records accepted by the direct export alone in this pair.
**Only B accepts** counts the reverse.
Follow the disagreement count to the affected versions and compare both original validators before attributing a difference to LinkML.
A skipped check or execution error gives no verdict.

When comparing runs for [issue #18](https://github.com/dandi/dandisets-linkml-status/issues/18), check the metadata digest in `summary.json` first.
If it changed, replay the same saved metadata against both conversions to isolate the effect of the schema change.

## What runs each day?

The daily workflow checks drafts and the latest published version of each public Dandiset.
It uses the original Pydantic models from the second parent of the [generated conversion](https://github.com/dandi/dandi-schema/tree/linkml-auto-converted).
It reads the LinkML schema, both converted JSON Schemas and generated Python from that checkout.
The job that runs generated Python has read-only repository access.
A separate job publishes the reports, run logs and tools revision together.
A failed comparison leaves the previous dashboard in place.

## What can I check locally?

The [reporting tools](./tools/README.md) can replay saved metadata or include older published releases.
Use a [versioned Asset manifest](https://github.com/dandi/dandisets-linkml-status/issues/19) to check Asset metadata.
Use [simulated publication](https://github.com/dandi/dandisets-linkml-status/issues/20) to check how supplying publication fields changes the results for saved drafts.
Both are optional and run separately from the daily dashboard.
See the [replay commands](https://github.com/dandi/dandisets-linkml-status-tools/blob/60c40a3d3f65b192730e0b562ff09988e8e9610a/README.md#replay-saved-metadata-locally) in [tools PR #68](https://github.com/dandi/dandisets-linkml-status-tools/pull/68).
