# Mining Operational Evidence Lab

> **Backup branch update — 4 November 2026:** The observational SQL/Power BI study has progressed beyond the original synthetic roadmap below. See [current study and backup status](docs/observational-study/status.md), [saved analytics specification](specs/rolleston_analytics_spec_v1.json), and [report quality controls](specs/report-quality-controls.json). The latest reviewed PDF has unresolved data-load defects. Current local PBIP files and a complete database export are not yet backed up here.

> The sections below preserve the original synthetic-lab scope. Personal-experience backups on this branch are a separate, explicitly identified workstream; they must not be labelled synthetic or employer-verified.

A learning and portfolio repository that turns mining shutdown experience into reproducible, synthetic data and system-design case studies.

## Purpose

This repository translates field learning from Queensland mining and shutdown environments into inspectable system-design artifacts. Its first analytical question is:

> Can a shutdown handover preserve work-front state, interruptions, ownership, evidence gaps, and next actions without claiming safety, permit, or operational authority?

The repository uses named sites only as public professional context. It does not publish real operational records.

## Practical question

The project explores whether structured information can complement existing shutdown controls without replacing operational systems or site authority. A developed case should help examine whether it can:

- reduce ambiguity when a work front changes hands;
- expose missing, stale, or conflicting evidence before it becomes a decision problem;
- make blockers, ownership, and next actions easier to understand;
- compare recurring information-friction patterns across shutdowns;
- preserve an auditable path from observation to metric and conclusion.

Every artifact must connect to a decision, a user, and an inspectable measure. Technical work without a plausible operational use does not pass the value gate.

## Audience model

This repository serves two deliberately separate audiences:

1. **Portfolio audience:** recruiters, technical readers, and companies interested in Martin's progression across field experience, data science and system design.
2. **Operational persona inside a synthetic case:** an incoming supervisor who must understand a work front in under one minute.

The repository is a portfolio record, not a claim that any mine currently operates this system.

## Evidence model

Every published statement or artifact belongs to one explicit class:

| Class | Meaning |
|---|---|
| `PUBLIC_CONTEXT` | Independently public information with a cited source |
| `PERSONAL_EXPERIENCE` | A limited first-person fact Martin can truthfully claim |
| `SYNTHETIC_DATA` | Deliberately invented operational records used for modelling |
| `DERIVED_ANALYSIS` | Reproducible output calculated from declared inputs |
| `UNKNOWN` | Information not evidenced and therefore not inferred |

## Case register

| Case | Context | Mode | Current state |
|---|---|---|---|
| [Case 001](cases/case-001-hail-creek-chpp/README.md) | Hail Creek CHPP | Retrospective | Documented |
| [Case 002](cases/case-002-rolleston-dl01/README.md) | Rolleston DL01 | Longitudinal; completed swings only | Active longitudinal |

All cases follow the [case-study framework](docs/case-study-framework.md) and the reusable [case template](cases/_template/README.md).

## Operating workflow

The controlled workflow is documented in [Operating Workflow](docs/operating-workflow.md). During active field periods, Martin may complete the [private daily capture template](templates/private-daily-capture.md), but completed forms and raw observations are never committed.

**private capture → end-of-swing triage → sanitization → issue → synthetic model → validation → case brief**

The public repository stays deliberately small: definitions, synthetic inputs, validation code, findings, and limitations. It does not become a storage location for daily notes.

## What this project practises

Through inspectable artifacts, the work is intended to develop and show the ability to:

- recognize recurring operational-information problems from field experience;
- abstract those problems without publishing confidential operational information;
- translate them into contracts, states, evidence rules, tests, and interfaces;
- distinguish reported, evidenced, pending, conflicting, unknown, and synthetic states;
- connect mining context with data science, operational systems, and governed AI;
- sustain a coherent body of work across multiple shutdown cases;
- preserve human and site authority at every boundary.

## Position in the portfolio

| Repository | Role |
|---|---|
| [Operational Systems Design](https://github.com/MartinnCG/operational-systems-design) | Portfolio index and shared design notes |
| [Edge Operational Evidence System](https://github.com/MartinnCG/edge-operational-evidence-system) | Evidence capture, integrity, reliability, and edge patterns |
| [Corredor de Altura](https://github.com/MartinnCG/corredor-altura) | Geospatial data-science application |
| [AI/ML Systems Architecture Labs](https://github.com/MartinnCG/ai-ml-systems-architecture-labs) | AI/ML experiments with explicit controls |
| **Mining Operational Evidence Lab** | Mining-domain translation and synthetic operational cases |

## Current design decisions

- **Case unit:** one bounded shutdown experience and its later synthetic analytical model.
- **Handover unit:** work front, which may contain multiple tasks and dependencies.
- **Operational persona:** incoming supervisor.
- **Initial value problem:** distinguish reported state, evidence-supported state, pending evidence, conflicting evidence, and unknown state.
- **External beneficiary:** the client, recruiter, or company evaluating the body of work.

These are testable design decisions, not claims about one employer's process.

## Public evidence boundary

Named operations or assets may appear only as contextual identifiers when they are independently public, cited, and compatible with Martin's contractual and site-policy obligations.

This repository does **not** publish:

- real rosters, live work status, incidents, permits, isolations, work packs, procedures, photographs, or access details;
- names or identifying details of workers, crews, contractors, or supervisors;
- confidential production, maintenance, workforce, commercial, or safety information;
- instructions that replace site procedures, competent persons, statutory roles, or safety authority;
- claims that an artifact was deployed, approved, or used by an employer unless independently documented.

Field experience defines the questions. Published operational records are synthetic, generalized, openly sourced, or reproducibly derived.

See [Confidentiality and Claims Boundary](docs/confidentiality-and-claims-boundary.md).

## Roadmap

- **M0 — Foundation:** scope, claims boundary, architecture, learning protocol, and contribution rules.
- **M0.1 — Case system:** case definition, reusable template, register, and initial named contexts.
- **M0.2 — Evidence workflow:** private capture template, sanitization gates, value gate, and publication workflow.
- **M1 — Handover contract:** canonical synthetic event/state model and acceptance criteria.
- **M2 — Scenario generator:** reproducible synthetic shifts, work fronts, interruptions, and evidence gaps.
- **M3 — Evidence integration:** export to the Operational Evidence Envelope and cross-repository validation.
- **M4 — Governed decision brief:** consume evidence through an AI/ML lab without allowing unsupported claims.
- **M5 — Longitudinal study:** compare patterns across multiple synthetic shutdown cases.
- **M6 — Power BI synthesis:** build the final executive and analytical layer after the multi-shutdown evidence base is mature.

## Status

Foundation and case definition in progress. No production deployment, employer endorsement, or real operational dataset is claimed.

## License

MIT. Documentation and examples remain subject to the confidentiality and claims boundary above.
