# Data Model / Data Dictionary

<span class="pill draft">Draft v1</span> &nbsp; Reconstructed from migrations 0001–0020 · **Mark to review & approve**

!!! info "Reconstruction note"
    This documents **what exists in the code**, not what was intended. Where the
    deployed schema diverges from apparent intent, the divergence is flagged as a
    **`?? TEAM`** question rather than silently corrected.

## Architecture in one paragraph

The schema is **athlete-sovereign by construction**. Identity lives in three relational
tables (`profiles`, `organizations`, `memberships`). Almost all athlete content lives in
a **generic entity layer** (`entity_def` defines a type as JSONB schema; `entity_record`
holds the rows) — **24 entity types** registered, all owned by an athlete via `owner_id`.
**Row-Level Security is enabled on every table**, and the universal pattern is
`owner_id = auth.uid()`. Organizations never get individual rows — only **aggregates**,
through `SECURITY DEFINER` functions gated on athlete opt-in.

## Sensitivity legend

`[PII]` personal identifiers · `[HEALTH]` health/fitness/nutrition/weight · `[BIOMETRIC]`
biometric · `[MINOR-REL]` age-derivable · `[AI-MEM]` AI-coach memory

## Core identity — `profiles`

One row per logged-in user; PK = `auth.users.id`.

| Field | Type | Meaning | Sensitivity |
| --- | --- | --- | --- |
| `id` | uuid PK | User identity | `[PII]` |
| `user_type` | enum (12) | `athlete` default; others gated server-side | — |
| `name` | text | Display name | `[PII]` |
| `email` | text | Contact email | `[PII]` |
| `date_of_birth` | date | DOB | `[PII]` `[MINOR-REL]` |
| `region` | enum (CA·US·EU\*) | Data-residency stamp | `[LOCATION]` |

!!! danger "Two cross-cutting flags carried into the Regulatory Frame"
    - **R1 — no structured age.** `date_of_birth` is optional, free-text, and unread by
      any logic. The app cannot know any user's age.
    - **R2 — no structured jurisdiction.** `region` is country-only. Province/state lives
      only as free-text. The data model cannot distinguish Quebec from Ontario.
      **This is the only data-model retrofit in the set.**

## The 24 registered entity types (excerpt)

All rows are athlete-owned and inherit the athlete-only RLS above.

| # | `key` | Represents | Sensitivity |
| --- | --- | --- | --- |
| 1 | `weight_entry` | A body-weight reading | `[HEALTH]` |
| 3 | `meal` | A logged meal | `[HEALTH]` |
| 5 | `sleep_log` | A sleep record | `[HEALTH]` |
| 11 | `grail_score` | GRAIL score (athlete-only) | `[HEALTH]` |
| 17 | `fight` | A scheduled bout | `[LOCATION]` commercial |
| 21 | `message` | A message in a thread | `[PII]` free-text |

## Access posture (RLS summary)

| Pattern | Tables | Rule |
| --- | --- | --- |
| **Athlete-sovereign (owner-only)** | `entity_record`, `metric_value`, `biometric_reading`, `coach_state`, `file_object` | `owner_id = auth.uid()` |
| **Self-only identity** | `profiles`, `memberships` | `id / athlete_id = auth.uid()` |
| **Readable by all authenticated** | `organizations`, `entity_def`, `metric_def` | `using(true)` |
| **Org aggregates only (never rows)** | via `SECURITY DEFINER` functions | requires governance **and** athlete opt-in |

??? note "Key invariants confirmed in code"
    1. No individual biometric/GRAIL row ever reaches an org, at any `share_level`.
    2. Org access is aggregate-only through definer functions.
    3. `region` is stamped server-side; no cross-region writes.
    4. The brain receives anonymized data only.
