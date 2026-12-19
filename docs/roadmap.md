# Roadmap

Nothing here is promised. The order follows what the first real studies need.

## Next

- Use instruments from installed RareLink models in a study.
- A first instrument with a real Phenopacket mapping fragment, and the answer
  to the fragment questions in [concept.md](concept.md).
- A home for shared enums and code systems.
- `phenocap new instrument` and `phenocap new study` to create the files.
- Discovery of instrument packs installed as Python packages.

## Later

- Events and arms for longitudinal studies.
- Instrument versioning rules and a migration report between two versions.
- A registry of published instruments.
- A graphical builder on top of `phenocap compose`.
- FHIR mapping fragments next to the Phenopacket ones.

## Out of scope for this repository

- Hosting or administering REDCap.
- Terminologies that require a license to redistribute, such as MedDRA. A
  connector can read files the user has licensed; the content is not shipped.
- Regulatory validation documentation for specific trials.
