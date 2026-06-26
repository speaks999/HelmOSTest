# Architecture Decision Records

An **ADR** records *one decision with alternatives and consequences* — not a description.
Made once, never silently reversed. An ADR is **immutable once accepted**; a changed
decision gets a *new* ADR that supersedes the old one.

| ID | Decision | Status |
| --- | --- | --- |
| [ADR-001](adr-001-two-region-residency.md) | Two-region data residency (separate CA/US Supabase projects) | <span class="pill draft">Drafted — ratify</span> |
| [ADR-002](adr-002-athlete-sovereign-rls.md) | Athlete-sovereign data model (RLS; orgs get aggregates only) | <span class="pill draft">Drafted — ratify</span> |
| ADR-003 | Two-repo boundary (platform never imports brain) | <span class="pill draft">Drafted — ratify</span> |
| ADR-004 | Anonymized AI (no PII to the brain) | <span class="pill draft">Drafted — ratify</span> |

!!! note "Why so few?"
    Four is light for a built system. A triage list (ADR-005…021) captures the
    already-built decisions worth locking (generic entity layer, event-sourced process
    engine, derived-metrics pattern…) and the not-yet-made ones (role-based access model,
    age-gate tiers, consent architecture). Each becomes an ADR when ratified or decided.
