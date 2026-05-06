# Program Status Map

## Purpose

This graph shows how program material moves from planned or scaffolded documentation toward released public artifacts only after review.

## Mermaid Diagram

```mermaid
flowchart LR
  planned["Planned program area"]:::workflow --> scaffolded["Scaffolded public page"]:::public
  scaffolded --> review["Human program and boundary review"]:::foundation
  review --> evidence["Public evidence check"]:::workflow
  evidence --> released["Released public artifact"]:::release
  review --> paused["Paused pending review"]:::workflow
  evidence --> private["Private / Not public if evidence or boundary fails"]:::private
  released --> deprecated["Deprecated if stale or replaced"]:::workflow

  classDef foundation fill:#fff3d7,stroke:#9a6b00,color:#463100;
  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef private fill:#fff7ed,stroke:#c2410c,color:#431407;
  classDef release fill:#f4edff,stroke:#6941c6,color:#2f1b63;
  classDef workflow fill:#f8fafc,stroke:#64748b,color:#1f2937;
```

## Interpretation Notes

- Planned and scaffolded are not release claims.
- Released status requires evidence and human review.
- Private/not-public is a valid outcome when public release is unsafe or unsupported.

## Boundary Notes

- Program operations, locations, participant records, donor records, school records, telemetry, and sealed IP cannot be promoted by status label alone.
- Paused or deprecated status should explain the public reason without exposing private review details.

## Follow-Up Actions

- Add status rows to every new program page.
- Reconcile program status with the public roadmap before publishing updates.
