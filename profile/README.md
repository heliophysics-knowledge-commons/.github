## Heliophysics Knowledge Commons

The **Heliophysics Knowledge Commons** is an international, community-governed effort to steward the meaning, structure, and interoperability of Heliophysics knowledge.

We work at the intersection of science, data, and semantics to ensure that Heliophysics concepts—phenomena, regions, instruments, events, and relationships—are:

* explicit and well-defined,
* interoperable across missions, disciplines, and infrastructures,
* usable by both humans and machines, and
* governed as a shared scientific resource.

The Commons bring together researchers, data scientists, semantic technologists, and students from across the global Heliophysics community.

### How these Commons Work

* **The GitHub _organization_ defines the commons**: its identity, governance principles, and coordination mechanisms.
* **Repositories represent concrete work**: foundations, tools, pipelines, and projects.
* **Projects contribute back** to shared semantic foundations and practices.

This separation allows innovation and experimentation to flourish while protecting shared meaning and long-term stewardship.

### What You Will Find Here

* **Commons-level governance** (how decisions are made) (repository: [```commons-governance```](https://github.com/heliophysics-knowledge-commons/commons-governance)
* **Canonical semantic foundations** (glossaries, ontologies, data models) [```commons-foundations```](https://github.com/heliophysics-knowledge-commons/commons-foundations)
* **Interoperability artifacts** (crosswalks to other domains) [```commons-interop```](https://github.com/heliophysics-knowledge-commons/commons-interop)
* **Project repositories** demonstrating applied value, developing new tools/capabilities (that could be promoted to future foundations)

### How to Get Involved

* Join a working group (glossary harmonization, hybrid curation, interoperability)
* Contribute to a project repository
* Propose improvements to governance or structure

If you are unsure where to start, open a Discussion—we will help you find a path in.

*Heliophysics knowledge is a shared resource. Stewardship is a collective responsibility.*

---

# 2. `commons-governance` Repository Skeleton

## Purpose

The **commons-governance** repository defines how the Heliophysics Knowledge Commons functions as a shared, stewarded system. It contains the rules, processes, and decision records that apply across all repositories in the organization.

This repository changes slowly and transparently.

---

## Proposed Structure

```
commons-governance/
├── README.md
├── charter/
│   └── charter.md
├── contribution-guidelines/
│   └── CONTRIBUTING.md
├── review-processes/
│   └── review-workflows.md
├── structure-evolution/
│   └── structure-evolution.md
├── decision-records/
│   └── adr-template.md
└── code-of-conduct.md
```

---

## Key Files (Intent)

### `charter.md`

* Mission and scope of the Commons
* Relationship to IHDEA
* Steward roles and responsibilities

### `CONTRIBUTING.md`

* Commons-wide contribution norms
* How governance differs from project autonomy

### `structure-evolution.md`

* How new repositories are proposed
* How repositories are promoted (e.g., project → foundation)
* How deprecated structures are retired

### `decision-records/`

* Lightweight Architecture / Governance Decision Records (ADRs)
* Documents rationale for major choices

---

## Governance Philosophy (Summary)

* Clear boundaries, open participation
* Collective choice with stewarded review
* Transparency and documented rationale
* Preference for reversible decisions

This repository encodes Ostrom-aligned commons governance in operational form.

---

# 3. `commons-foundations` Repository Skeleton

## Purpose

The **commons-foundations** repository contains the canonical semantic assets of the Heliophysics Knowledge Commons. These artifacts define shared meaning and structure and are stewarded with heightened care.

Changes here have downstream impact and therefore require explicit review.

---

## Proposed Structure

```
commons-foundations/
├── README.md
├── glossary/
│   ├── source-vocabularies/
│   ├── harmonized-glossary/
│   └── governance.md
├── ontologies/
│   ├── phenomena/
│   ├── regions/
│   ├── instruments/
│   ├── coordinates/
│   └── governance.md
├── data-models/
│   ├── helio-know/
│   ├── spase-extensions/
│   └── governance.md
└── artifact-governance/
    └── foundations-governance.md
```

---

## Governance Model

### Artifact-Level Governance

Each major asset class (glossary, ontologies, data models) includes its own `governance.md` defining:

* scope and intent
* named maintainers
* review thresholds
* versioning and release practices

### Foundations Governance

`artifact-governance/foundations-governance.md` defines:

* shared principles across all foundations
* criteria for accepting new foundational artifacts
* expectations for citation and reuse

---

## Promotion Path (Project → Foundation)

Artifacts may be promoted into `commons-foundations` when they:

* demonstrate sustained use
* have clear scope and documentation
* have identified maintainers
* provide value beyond a single project

Promotion decisions are made jointly by stewards and documented in `commons-governance/decision-records`.

---

## Relationship to Projects

Projects:

* may depend on foundations
* may propose extensions
* may incubate candidate foundational assets

Foundations:

* remain stable
* provide shared semantic ground
* enable interoperability across projects

---

*Foundations exist to stabilize meaning while enabling scientific and technological innovation.*
