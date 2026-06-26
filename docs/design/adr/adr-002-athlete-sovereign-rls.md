# ADR-002 — Athlete-sovereign data model

<span class="pill draft">Proposed (as-built) — awaiting ratification</span>

*Documents a decision the deployed schema already embodies (migrations 0001, 0009, 0012).
For ratification, not re-decision.*

## Context

The platform's users are individual athletes, but organizations (clubs, leagues, governing
bodies) also have a legitimate interest in roster-level information. Org access to an
individual athlete's biometric/health/career data would violate privacy expectations and
undermine the athlete's trust that the platform works **for them**.

## Decision

Adopt an **athlete-sovereign** permission model, enforced at the Postgres layer:

- **RLS on every table**; an athlete sees and writes only their own rows (`owner_id = auth.uid()`).
- The athlete controls `memberships.share_level` (`none` default | `summary` | `full`).
- Orgs get **aggregates only**, via `SECURITY DEFINER` functions — never row-level access.
- **No `share_level` value ever unlocks individual biometric/GRAIL data** — a hard invariant.

## Consequences

| Easier | Harder |
| --- | --- |
| Strong, provable privacy posture | Org-facing features must be built entirely on aggregate functions |
| Satisfies large parts of the Regulatory Frame at the architecture layer | Aggregates must avoid re-identification (small-cohort risk) |
| Athlete trust as a product *property*, not a policy promise | Org accounts not yet onboardable — the sovereign *pattern* is built; the org *side* is deferred |

## Alternatives considered

- **Role-based access with org read of member rows** — rejected: exposes individual data.
- **Application-layer permission checks only** — rejected: the standard requires DB-level
  RLS so a bug in app code cannot leak data.

## References

[Data Model](../data-model.md) · Regulatory Frame (org-access + biometric obligations) · migrations 0001 / 0009 / 0012
