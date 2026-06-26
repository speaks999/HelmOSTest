# Design

The **specs** — what to build and the decisions it rests on. These are the
authoritative "source of truth" documents; the build is held honest to them.

| Document | What it answers | Status |
| --- | --- | --- |
| [Product Requirements](prd.md) | What is the app, who is it for, what's in scope | <span class="pill draft">Draft</span> |
| [Architecture Map](architecture.md) | What runs where, how it connects, hard boundaries | <span class="pill draft">Draft</span> |
| [Data Model](data-model.md) | Every entity & field; what's sensitive | <span class="pill draft">Draft</span> |
| [Regulatory Frame](regulatory-frame.md) | Which laws apply and what they require | <span class="pill draft">Draft</span> |
| [Decisions (ADRs)](adr/index.md) | Significant decisions, made once | <span class="pill draft">Draft</span> |

!!! note "Reading order"
    **STORY → ROLES → PRD scope + ADRs → the build.** Define who the app is for,
    then who can do what, then lock scope and decisions, then build.
