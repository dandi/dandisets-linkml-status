# Dandiset validation status

[Open the dashboard](./reports/linkml_translation/dandi/summary.md)

Start with direct JSON Schema on migrated metadata.
The **Only source accepts** column identifies records that might stop validating after conversion.
**Only candidate accepts** identifies records where the candidate may have lost a constraint.
Open a disagreement list to compare all four validators for each Dandiset version, then follow **Comparison** for error paths and messages.

The daily workflow checks drafts and the latest published version of each public Dandiset.
It uses the original Pydantic models from the second parent of the [generated conversion](https://github.com/dandi/dandi-schema/tree/linkml-auto-converted).
It downloads the LinkML schema, direct JSON Schema and generated Python from the same conversion commit.
The job that runs generated Python has read-only repository access.
A separate job publishes the reports, run logs and tools revision together.
A failed comparison leaves the previous dashboard in place.

See the [reporting tools](./tools/README.md) for instructions on replaying saved metadata or including older published releases.
