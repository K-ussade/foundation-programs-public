# Public Private Boundary Map

## Purpose

This graph separates public program documentation from private, sealed, and blocked material.

## Mermaid Diagram

```mermaid
flowchart TB
  subgraph public["Allowed Public Documentation"]
    standards["Program standards"]:::public
    summaries["High-level program summaries"]:::public
    templates["Templates"]:::public
    synthetic["Synthetic examples"]:::public
    status["Status tables"]:::public
  end

  subgraph private["Private / Not Public"]
    operations["Private Foundation operations"]:::private
    donor["Donor data"]:::private
    student["Student and school private data"]:::private
    volunteer["Volunteer private data"]:::private
    telemetry["Private telemetry"]:::private
    partners["Private partner notes"]:::private
  end

  subgraph sealed["Sealed Or Blocked"]
    ip["Sealed YOSO-YAi LLC IP"]:::sealed
    corpora["Private training corpora"]:::sealed
    weights["Unreleased model weights"]:::sealed
    neurona["Security-sensitive NEURONA operational details"]:::sealed
    locations["Exact sensitive locations"]:::sealed
  end

  operations -. blocked .-> public
  donor -. blocked .-> public
  student -. blocked .-> public
  volunteer -. blocked .-> public
  telemetry -. blocked .-> public
  partners -. blocked .-> public
  ip -. blocked .-> public
  corpora -. blocked .-> public
  weights -. blocked .-> public
  neurona -. blocked .-> public
  locations -. blocked .-> public

  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef private fill:#fff7ed,stroke:#c2410c,color:#431407;
  classDef sealed fill:#fff1f2,stroke:#be123c,stroke-width:2px,color:#5f0715;
```

## Interpretation Notes

- Public material is limited to documentation structure, safe summaries, templates, synthetic examples, and status language.
- Private and sealed material cannot be transformed into public examples, screenshots, logs, generated outputs, or summaries without review.

## Boundary Notes

- Donor data, student data, school private data, volunteer data, customer data, private operations, private telemetry, exact sensitive locations, sealed YOSO-YAi LLC IP, and security-sensitive NEURONA operational details are forbidden.
- Mixed material must be split or withheld.

## Follow-Up Actions

- Update this map if a path-level public/private split is introduced.
- Require boundary review before adding real reports or release links.
