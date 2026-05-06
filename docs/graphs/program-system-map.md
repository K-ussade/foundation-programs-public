# Program System Map

## Purpose

This graph shows how the public program documentation scaffold connects to Foundation review, reporting templates, and future public artifacts without claiming live operations.

## Mermaid Diagram

```mermaid
flowchart LR
  subgraph authority["Foundation Human Authority"]
    governance["Governance review"]:::foundation
    program["Program review"]:::foundation
    privacy["Privacy and safety review"]:::private
  end

  subgraph repo["foundation-programs-public"]
    standard["Program standard"]:::public
    pages["Program pages"]:::public
    templates["Templates"]:::public
    examples["Synthetic examples"]:::public
    validator["Validation script"]:::workflow
  end

  subgraph programs["Program Areas"]
    cleanup["Water-body cleanup"]:::foundation
    neurona["NEURONA mesh"]:::foundation
    schools["Foundation schools"]:::foundation
  end

  subgraph future["Future Reviewed Public Artifacts"]
    reports["Public reports"]:::release
    hf["Planned HF models, datasets, Spaces"]:::release
    web["218.network public pages"]:::release
  end

  governance --> standard
  program --> pages
  privacy --> templates
  standard --> pages
  pages --> cleanup
  pages --> neurona
  pages --> schools
  templates --> examples
  examples --> validator
  validator --> reports
  validator --> web
  reports -. status only after review .-> hf

  classDef foundation fill:#fff3d7,stroke:#9a6b00,color:#463100;
  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef private fill:#fff7ed,stroke:#c2410c,color:#431407;
  classDef release fill:#f4edff,stroke:#6941c6,color:#2f1b63;
  classDef workflow fill:#f8fafc,stroke:#64748b,color:#1f2937;
```

## Interpretation Notes

- The repository supplies public documentation structure only.
- Program areas remain subject to human Foundation review.
- Future reports and Hugging Face artifacts are downstream of review and do not become live by appearing in this map.

## Boundary Notes

- Private operations, donor data, student data, volunteer data, private telemetry, exact sensitive locations, and sealed IP remain outside this repository.
- NEURONA security-sensitive details are blocked from public diagrams.

## Follow-Up Actions

- Add reviewed public URLs only after artifacts exist.
- Keep program pages aligned with status vocabulary.
- Re-run validation after graph or status changes.
