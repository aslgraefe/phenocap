# PhenoCap

PhenoCap composes clinical studies and registries from versioned,
ontology-coded REDCap instruments. You list the instruments a study needs,
PhenoCap checks that they fit together and writes one data model: the REDCap
data dictionary comes from it, and so do the exports to GA4GH Phenopackets and
HL7 FHIR through [RareLink](https://github.com/BIH-CEI/RareLink).

**Status: pre-alpha.** The formats below are a first version and will change.
"PhenoCap" is a working title.

## What it does today

- Reads an instrument from a directory: a manifest, a LinkML schema and,
  optionally, its part of the Phenopacket mapping.
- Reads a study definition that pins each instrument to a version.
- Composes both into a model directory: a root schema, the merged mapping and
  a lock file with content hashes.
- Refuses to compose when two instruments define the same field or map the
  same Phenopacket element differently. It reports every conflict and writes
  nothing.

It does not run or host REDCap, and it holds no patient data.

## Try it

```bash
pip install -e ".[dev]"
phenocap instruments -i examples/instruments
phenocap compose examples/studies/example_registry.yaml -i examples/instruments
```

The model is written to `build/example_registry/`. With RareLink 2.1 or later
installed, check it and create the data dictionary from there:

```bash
rarelink models check --schema build/example_registry/example_registry.yaml
```

## An instrument

```
study_visit/
  instrument.yaml     id, version, class, record slot, repeating or not
  schema.yaml         the form as a LinkML schema
  phenopackets.yaml   optional mapping fragment
```

## A study

```yaml
id: example_registry
title: Example registry
version: 0.1.0
kind: registry            # registry | observational_study | interventional_trial
instruments:
  - id: study_enrolment
    version: 0.1.0
  - id: study_visit
    version: 0.1.0
```

More on the terms and the open questions is in [docs/concept.md](docs/concept.md);
what may come next is in [docs/roadmap.md](docs/roadmap.md).

## License and names

The code in this repository is licensed under the Apache License 2.0. The
license does not cover the name "PhenoCap" (see [NOTICE](NOTICE)).

REDCap is a trademark of Vanderbilt University. PhenoCap is an independent
project, is not affiliated with or endorsed by Vanderbilt University, and
contains no REDCap code.
