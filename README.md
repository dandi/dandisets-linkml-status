# Dandiset validation status

[Open the dashboard](./reports/linkml_translation/dandi/summary.md)

Start with **migrated metadata** to compare validators against the current DANDI schema.
Check **raw metadata** for compatibility with archived records and **normalized metadata** to see whether the conversion accepts what the original Pydantic model produces.

The **Original Pydantic** column shows which records the original DANDI model accepts.
Compare it with **Direct JSON Schema** and **LinkML** to see whether the JSON Schema generated from LinkML and LinkML’s own validator preserve those decisions.
**Generated Pydantic** shows whether converting back to Pydantic changes the result.
Open **Comparison** for the errors behind each disagreement.

The daily workflow checks drafts and the latest published version of each public Dandiset.
It uses the original Pydantic models from the second parent of the [generated conversion](https://github.com/dandi/dandi-schema/tree/linkml-auto-converted).
It reads the LinkML schema, direct JSON Schema and generated Python from that checkout.
The job that runs generated Python has read-only repository access.
A separate job publishes the reports, run logs and tools revision together.
A failed comparison leaves the previous dashboard in place.

See the [reporting tools](./tools/README.md) for instructions on replaying saved metadata or including older published releases.
