# Product Requirements — Athlete Arena

<span class="pill draft">Draft v1</span> &nbsp; **Owner:** Tommy Guildford (CEO) · **Date:** 2026-06-18

!!! abstract "Section maturity key"
    **`[KNOWN]`** grounded in the repo + regulatory analysis ·
    **`[PROPOSED]`** stated intent, not yet ratified ·
    **`[OPEN]`** a leadership decision not yet made.
    Nothing here is invented — open items are marked, not filled.

## 1. Vision `[PROPOSED]`

> Athlete Arena is the operating system for combat sports. Every athlete is the CEO
> of their career without a roadmap; Athlete Arena gives them the tools and
> information to make the next best decision and build an effective commercial network.

## 2. The problem `[PROPOSED]`

An athlete is the CEO of their own career but has no roadmap. They do the right things
in the gym and on social media, yet have no structured way to know the next best
decision, land sponsorship, or run their career as a business.

!!! example "The representative user — \"Hunter Lee\""
    An up-and-coming MMA fighter with a solid Instagram presence and a pro record.
    Doing the right things, but with no corporate sponsorship and no clear plan to
    reach the UFC. **After six months on Athlete Arena:** working with a sponsor that
    covers travel and training, executing a concrete plan toward the title.

## 3. Users & personas `[KNOWN]` + `[PROPOSED]`

=== "Built today (as-built)"

    The application serves **one real user type — the athlete.** Sign-up hardcodes
    `user_type: 'athlete'`; no other role can currently create or use an account.

=== "Owner's stated persona set"

    | Persona | Role | Notes |
    | --- | --- | --- |
    | **Athlete** | `athlete` | The central user — pre-pro (15+), pro (21+), post-pro (30+) |
    | **Coach** | `coach` | Manages multiple athletes; readiness/stage view |
    | **Sponsor** | `sponsor` | Matched on fit (GRAIL data), not follower counts |
    | **Promoter** | `promoter` | Manages event cards; cares about athlete dropout |
    | **Fan** | `fan` | Follows the journey; a commercial participant |

## 4. Non-goals `[OPEN]`

!!! danger "Decision required — owner: Tommy"
    Not yet decided. What is Athlete Arena explicitly **not** trying to be in this
    launch? (training-content platform? payments/banking tool? general social network?
    medical/clinical tool?) Several carry regulatory weight — see the
    [Regulatory Frame](regulatory-frame.md).

## 5. Differentiators `[PROPOSED]`

1. **"No-Dashboard" guided navigation** — always present the *next required step*, not a menu. *"A GPS for a career, not a library for data."*
2. **Fight Ready Matrix** — an industry credibility score for an athlete.
3. **GRAIL + fit-based sponsor matching** — match on values/audience fit, not follower counts.

## 8. Launch state `[OPEN]`

!!! danger "Decision required — owner: Tommy (gates the most)"
    - Is the first launch a **limited/invited test** or a **full production release**?
    - **Timeline** — when does this need to be in front of users?
    - **Will the first cohort include minors (15–17)?** This single answer determines
      whether the regulatory launch-blocking cluster must ship before testing.

## 12. Governing decisions

- [ADR-001 — Two-region data residency](adr/adr-001-two-region-residency.md)
- [ADR-002 — Athlete-sovereign data model](adr/adr-002-athlete-sovereign-rls.md)
- [Regulatory Frame](regulatory-frame.md) · [Data Model](data-model.md) · [Architecture](architecture.md)
