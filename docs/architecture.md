# Architecture

## Purpose

This document defines the public documentation architecture for `foundation-programs-public`.

## Repository Architecture

| Layer | Paths | Role | Status |
| --- | --- | --- | --- |
| Program standards | `docs/program-standard.md`, `docs/status-language.md` | Defines public program page fields, status rules, and review requirements. | Scaffolded |
| Boundary controls | `docs/public-private-boundaries.md`, `docs/review-before-publishing.md` | Blocks private, sealed, donor, student, volunteer, location, and NEURONA-sensitive material. | Scaffolded |
| Program pages | `docs/programs/*.md` | Public-safe summaries for planned program areas. | Planned / scaffolded |
| Graphs | `docs/graphs/*.md` | Mermaid diagrams for system, status, boundary, and reporting flow. | Scaffolded |
| Templates | `templates/*.md` | Reusable program page, status, review, and public update templates. | Scaffolded |
| Examples | `examples/*.md` | Synthetic examples only. | Scaffolded |
| Validation | `scripts/validate-programs-public.sh` | Checks required files, graph sections, status language, and boundary exclusions. | Scaffolded |

## Authority Model

Human Foundation governance and program review remain upstream of every public program claim. Codex may draft scaffolds and examples, but Codex cannot approve program existence, deployment status, service status, school status, or impact claims.

## Public-Safe Design

The repository separates public documentation structure from private operations. Program pages describe civic purpose, public status, and review path. They do not document field logistics, precise sensitive locations, participant records, donor records, private staffing, school rosters, telemetry, or security-sensitive infrastructure.

## Dependencies

| Dependency | Role |
| --- | --- |
| `foundation-governance` | Governance and publication authority context. |
| `foundation-public-roadmap` | Status vocabulary and planned/scaffolded/released discipline. |
| `foundation-doc-templates` | Template style and review checklist patterns. |
| `foundation-public-reports` | Future reviewed public update and report template alignment. |
| `civic-ai-safety-notes` | Claim review and public reliance boundary. |

## Non-Claims

This architecture does not claim that programs are operating, schools are open, NEURONAs are deployed, cleanup services are active, or reports are released.
