# Public Private Boundaries

## Purpose

This document defines what can and cannot appear in this public program documentation repository.

## Allowed Public Material

| Material | Status Requirement |
| --- | --- |
| Program descriptions | Planned, scaffolded, released, paused, deprecated, or private/not-public. |
| Public status tables | Must include evidence or state planned/scaffolded. |
| Synthetic examples | Must be labeled synthetic and not real Foundation records. |
| Public-safe diagrams | Must avoid operational, security, and exact-location detail. |
| Reviewed public reports | Released only when a reviewed public artifact exists. |

## Forbidden Material

This repository must not include:

- donor data;
- student data;
- school private data;
- volunteer private data;
- private Foundation operations;
- private partner notes;
- private telemetry;
- precise sensitive locations;
- exact NEURONA node locations;
- NEURONA mesh security details;
- security-sensitive NEURONA operational details;
- endpoint behavior or deployment operations;
- model weights;
- dataset files;
- private training corpora;
- sealed YOSO-YAi LLC IP;
- customer data;
- secrets, tokens, and API keys;
- unsupported claims about live programs, schools, NEURONAs, deployments, services, grants, outcomes, or impact.

## Mixed Material Rule

If a source contains both public and private material, it must not be copied here. A reviewed public summary can be created only after human boundary review.

## Location Rule

Use general region-level wording unless a precise location is already public, reviewed, necessary, and safe to repeat. Cleanup and NEURONA examples should avoid precise sensitive locations by default.

## Hugging Face Rule

Hugging Face is a future release surface only. This repository may point to planned Hugging Face artifacts, but it must not imply that models, datasets, or Spaces exist unless released public artifacts are linked.
