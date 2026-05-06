# AGENTS.md

This file governs Codex work inside `foundation-programs-public`.

## Repository Role

`foundation-programs-public` is a public-safe program documentation scaffold for Foundation civic program areas. It is not an operations plan, deployment record, grant file, school record system, donor record system, volunteer coordination system, or NEURONA engineering source.

## Authority

- The 218 Network Foundation owns Foundation program language and public documentation.
- Human Foundation governance, program, privacy, security, and publication authority remains upstream.
- Codex may draft standards, templates, synthetic examples, public-safe Mermaid diagrams, and validation checks.
- Codex is not governance, legal, program, safety, security, donor, school, deployment, or release authority.

## Public Boundary

Allowed:

- public-safe program descriptions;
- status tables;
- program page templates;
- public update templates;
- synthetic examples;
- public-safe Mermaid diagrams;
- links to reviewed public artifacts.

Forbidden:

- donor data;
- student data;
- school private data;
- volunteer private data;
- private Foundation operations;
- private partner notes;
- private telemetry;
- exact sensitive locations;
- security-sensitive NEURONA operational details;
- model weights;
- dataset files;
- private training corpora;
- sealed YOSO-YAi LLC IP;
- customer data;
- secrets, tokens, and API keys;
- unsupported claims about programs, schools, NEURONAs, deployments, services, outcomes, or impact.

## Writing Rules

- Label every program, example, report, artifact, and dependency as planned, scaffolded, released, paused, deprecated, or private/not-public.
- Keep locations general unless the location is already public, reviewed, and safe to repeat.
- Do not write operational playbooks, route plans, exact node locations, school participant details, donor histories, or deployment instructions.
- Do not use Foundation program language to market YOSO-YAi LLC or YOSOR.
- Update graphs when program status, reporting, or boundary behavior changes.

## Validation

Before final response after edits:

1. Run `scripts/validate-programs-public.sh`.
2. Check `git status --short`.
3. State validation result and residual human review needs.
