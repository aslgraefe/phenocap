# Concept

## Terms

**Instrument.** One REDCap form, described as a LinkML schema. Every field
that carries clinical meaning is bound to an ontology or terminology code. An
instrument has an id and a version and can be reused across studies.

**Study.** A registry, an observational study or a trial, defined as a list of
instruments at pinned versions. A study adds no fields of its own.

**Model.** What composition produces: one root schema that nests or repeats
each instrument in a record, plus the merged Phenopacket mapping. This is the
form RareLink loads.

**Mapping fragment.** The part of a Phenopacket mapping that belongs to one
instrument. Fragments are merged when a study is composed.

**Lock file.** The versions and content hashes of everything that went into a
composed model, so a data set can later be traced to the exact instruments
that produced it.

## How the layers relate

| Layer | Role |
|---|---|
| LinkML | schema language |
| linkml-redcap | LinkML schema to REDCap data dictionary and back |
| RareLink | runs a model: REDCap import and export, validation, Phenopackets, FHIR |
| PhenoCap | builds the model from reusable instruments |

PhenoCap generates files and never talks to a REDCap server.

## Rules of composition

1. A study gets exactly the instrument versions it pins. Any other version is
   an error.
2. A field, class, enum or type name may be defined by one instrument only.
   REDCap variable names are unique within a project.
3. Mapping entries that two instruments declare identically are kept once.
   Entries they declare differently are a conflict.
4. On any conflict nothing is written.

## Open questions

- **Fragments that span instruments.** Some Phenopacket elements draw on
  fields from more than one form (an individual's id and date of birth, for
  example). Which instrument owns such a fragment, and what happens when a
  study uses only one of the forms?
- **Shared enums and code systems.** Two instruments often need the same value
  set. Rule 2 forbids defining it twice, so shared definitions need a home.
- **Instruments from installed models.** A study should be able to use the
  instruments of an installed RareLink model, such as the RareLink-CDM,
  without copying them.
- **Versioning.** What counts as a breaking change of an instrument, and how a
  running study moves from one version to the next.
- **Events and arms.** Longitudinal REDCap projects assign instruments to
  events. The study definition has no place for that yet.
