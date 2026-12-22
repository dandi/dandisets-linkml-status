# Dandiset validation status

[Open the dashboard](./reports/linkml_translation/dandi/summary.md)

Start with **Migrated metadata** to see whether converting the current DANDI schema to LinkML changes which Dandiset versions pass validation.
Follow a number in **Disagreements** to find the affected versions.
Open **Comparison** beside a version to read the validation errors.

**Raw metadata** shows how the validators handle the archived record.
**Normalized metadata** shows whether they accept the JSON that DANDI’s original Pydantic model writes.
This stage skips any migrated record that the model rejects.

## Does the choice of JSON Schema export matter?

In the first table under **Migrated metadata**, find the row that compares **Direct JSON Schema** (A) with **JSON Schema from generated Pydantic** (B).
LinkML generates the first schema directly.
For the second, LinkML generates a Python model and DANDI exports that model’s JSON Schema.
All three JSON Schemas in the table use the same format checks.

[Issue #18](https://github.com/dandi/dandisets-linkml-status/issues/18) gives an example from draft `000362`, which had a 161-character title.
The direct export enforced the 150-character limit, while the export through Pydantic accepted the title.
That draft counted under **Only B accepts**.
**Only A accepts** counts the reverse case.
Skipped checks and execution errors count separately.

Where did the limit stop working?
In this example, **Original Pydantic** and **Original JSON Schema** both rejected the title.
**Generated Pydantic** accepted it.
Changing the JSON export alone would still leave the generated Python model accepting titles over the limit.

When comparing runs, check `provenance.metadata_sha256` in each `summary.json`.
If the checksums differ, replay the same saved metadata against both conversions to isolate the effect of the schema change.

## What runs each day?

The daily workflow checks drafts and the latest published version of each public Dandiset.
It uses the original Pydantic models from the second parent of the [generated conversion](https://github.com/dandi/dandi-schema/tree/linkml-auto-converted).
It reads the LinkML schema, both converted JSON Schemas and generated Python from that checkout.
The job that runs generated Python has read-only repository access.
A separate job publishes the reports, run logs and tools revision together.
A failed comparison leaves the previous dashboard in place.

## What can I check locally?

Use the [reporting tools](./tools/README.md) to replay saved metadata or include older published releases.
Two optional checks run separately from the daily dashboard.

- To check individual Assets, use a [saved manifest](https://github.com/dandi/dandisets-linkml-status/issues/19).
  It lists the metadata for each Asset, so you can compare validators without downloading the files.
- [Simulate publication](https://github.com/dandi/dandisets-linkml-status/issues/20) to see which disagreements appear or disappear when the tools add publication fields to copies of saved drafts.
  The simulation cannot tell you whether the Archive would publish a draft.

See the [replay commands](https://github.com/dandi/dandisets-linkml-status-tools/blob/ae13a9dec8f15ba1a0c139582cb6b49343c4d36c/README.md#replay-saved-metadata-locally) in [tools PR #68](https://github.com/dandi/dandisets-linkml-status-tools/pull/68).
