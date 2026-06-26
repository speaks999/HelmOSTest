# ADR-001 — Two-region data residency

<span class="pill draft">Proposed (as-built) — awaiting ratification</span>

## Context

Athlete Arena serves users in **Canada and the United States**, whose privacy regimes
(PIPEDA / Law 25 vs. state laws) impose different data-residency expectations. Storing all
users in one database makes the region of any given record ambiguous and couples legal
exposure across borders.

## Decision

Isolate user data by **region**, with **separate Supabase projects per region**
(`helm-mma-can`, `helm-mma-us`), **identical schema** applied in lockstep. The region is
the **unit of legal data residency**. A person who is both CA and US is two separate
accounts in two projects. The only data permitted to cross a regional boundary is the
**anonymized aggregate layer** — never PII.

## Consequences

=== "Easier"

    - Clean legal story: a region's data physically lives in that region.
    - Blast radius of any data issue is bounded to one region.

=== "Harder"

    - Schema changes must be applied to every regional project in lockstep (drift risk → see ADR-012).
    - Province/state granularity is **not** captured — region is country-only (the R2 retrofit).

## Alternatives considered

- **Single database with a `tenant_id`/`region` predicate** — rejected: a bug in one
  predicate could leak across borders; isolation by project is stronger.

## References

[Architecture Map](../architecture.md) · [Data Model](../data-model.md) · [Regulatory Frame](../regulatory-frame.md)
