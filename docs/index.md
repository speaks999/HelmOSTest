---
hide:
  - navigation
  - toc
---

# Athlete Arena — Foundation

**The operating system for combat sports.** This site is the single, human-readable
home for everything that decides what Athlete Arena is, the rules it's built by, and
the laws it touches — published straight from the Git repository, so what you read
here is always the latest ratified truth.

> :material-information-outline: **What this is.** A clean read of the foundation
> documents. The *master* lives in version control; this page is generated from it
> automatically on every change. Nothing here is edited by hand.

<div class="grid cards" markdown>

-   :material-clipboard-text-outline:{ .lg .middle } &nbsp;**Product Requirements**

    ---

    What the app is, who it serves, what we're building and explicitly not building.

    [:octicons-arrow-right-24: Read the PRD](design/prd.md)

-   :material-sitemap-outline:{ .lg .middle } &nbsp;**Architecture**

    ---

    The system in one picture: two repos, two regions, and the anonymized AI path.

    [:octicons-arrow-right-24: Architecture map](design/architecture.md)

-   :material-database-outline:{ .lg .middle } &nbsp;**Data Model**

    ---

    Every entity and field, what's sensitive, and how athlete-sovereign access works.

    [:octicons-arrow-right-24: Data model](design/data-model.md)

-   :material-gavel:{ .lg .middle } &nbsp;**Regulatory Frame**

    ---

    Which laws apply, what each obligation requires, and where the build must gate.

    [:octicons-arrow-right-24: Regulatory frame](design/regulatory-frame.md)

-   :material-file-document-edit-outline:{ .lg .middle } &nbsp;**Decisions (ADRs)**

    ---

    The significant architectural decisions — made once, never silently reversed.

    [:octicons-arrow-right-24: Decision records](design/adr/index.md)

-   :material-book-open-variant:{ .lg .middle } &nbsp;**Handbook**

    ---

    How this foundation works, how a change ships, and what the terms mean.

    [:octicons-arrow-right-24: How this works](handbook/how-this-works.md)

</div>

---

## The chain that keeps the build honest

Every requirement traces through to enforced code. Nothing decides itself in someone's head.

``` mermaid
flowchart LR
  A[Requirement / Obligation<br/>PRD · STORY · REG] --> B[Spec<br/>how a feature delivers it]
  B --> C[Decision<br/>ADR — chosen + why]
  C --> D[Enforcement<br/>code · rules.yaml · schema]
  D --> E[Verified<br/>CI gate]
  E -. learning .-> A
```

!!! tip "For reviewers"
    You don't need to read everything. Start with the **PRD** for the *what & why*,
    skim the **Regulatory Frame** for the constraints, and check the **Decisions**
    for anything that locks the architecture in place.
