# Glossary

The living definitions doc. Kills terminology confusion — one home for what each term means.

Athlete-sovereign
: The access model where an athlete sees and writes **only their own rows**
  (`owner_id = auth.uid()`), and organizations get **aggregates only**, never individual
  rows. See [ADR-002](../design/adr/adr-002-athlete-sovereign-rls.md).

The brain
: The `helm-os-brain` repository — the LLM/agent layer. It has **no database access** and
  operates on **anonymized data only**. Distinct from the *platform*, which owns all PII.

GRAIL
: The deterministic readiness/intelligence layer that produces an athlete's structured
  performance payloads. Surfaced to orgs as **aggregates only**.

Persona vs. role
: A **persona** is *who a user is* (a description — e.g. "the Emerging Athlete"). A **role**
  is the *permission bucket* they map to (e.g. `athlete`). Personas live in STORY; roles
  live in the ROLES matrix and drive RLS.

Region
: The unit of **legal data residency** — a separate Supabase project per country (CA, US).
  Country-level only today; province/state is not yet structured (the R2 retrofit).

`anon_id`
: A 16-character hex identifier that stands in for a user when the platform talks to the
  brain. The mechanism by which **no PII reaches the AI layer**.
