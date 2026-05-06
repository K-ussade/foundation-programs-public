# Program To Report Map

## Purpose

This graph shows how public program pages may feed future reviewed public reports without creating unsupported program or impact claims.

## Mermaid Diagram

```mermaid
flowchart LR
  page["Program page"]:::public --> status["Status table"]:::public
  status --> draft["Public update draft"]:::workflow
  draft --> checklist["Review checklist"]:::workflow
  checklist --> privacy["Privacy and boundary review"]:::private
  privacy --> claims["Claim and evidence review"]:::workflow
  claims --> approval["Human publication approval"]:::foundation
  approval --> report["Released public report"]:::release
  draft --> planned["Keep planned/scaffolded wording if evidence is missing"]:::public
  privacy --> blocked["Block private or sealed material"]:::sealed

  classDef foundation fill:#fff3d7,stroke:#9a6b00,color:#463100;
  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef private fill:#fff7ed,stroke:#c2410c,color:#431407;
  classDef sealed fill:#fff1f2,stroke:#be123c,stroke-width:2px,color:#5f0715;
  classDef release fill:#f4edff,stroke:#6941c6,color:#2f1b63;
  classDef workflow fill:#f8fafc,stroke:#64748b,color:#1f2937;
```

## Interpretation Notes

- Program pages can inform reports only after status and evidence review.
- Missing evidence should result in planned or scaffolded wording.
- A report is released only after human approval and public artifact publication.

## Boundary Notes

- Reports must not expose donor data, student data, volunteer data, private operations, exact sensitive locations, private telemetry, or sealed IP.
- NEURONA-related reports require security review before any public status language is used.

## Follow-Up Actions

- Use `foundation-public-reports` templates for future reviewed updates.
- Link report URLs back to program pages only after release.
