# Regulatory Frame

<span class="pill draft">Draft v2</span> &nbsp; Legal landscape verified 2026-06-18

!!! quote "Not legal advice"
    Flag-and-route only; not exhaustive; does not certify compliance.
    **`[IN FORCE]`** binding now · **`[PROPOSED]`** not yet law · **`[GUIDANCE]`** regulator
    guidance. Confirm all with qualified Canadian + US counsel.

## The controlling reality from the repo read

Three confirmed code facts govern almost everything below:

!!! warning "R1 · R2 · R3"
    - **R1 — No structured age.** Age verification is a *control, not a feature*: without
      it, "adults only" is intent, not fact, and minor obligations are live day one.
    - **R2 — No structured jurisdiction.** The app cannot tell Quebec from Ontario. The
      **only data-model retrofit** in the set.
    - **R3 — Strong privacy spine, no gates on top.** Athlete-sovereign RLS, anonymized
      AI, two-region residency are all **built and solid**. The work is adding gates on
      top of a sound foundation — not a rebuild.

## "Minor" is not one age

Each statute sets its own *operative age*. The build implements **two engineering rules**,
not a per-statute conditional:

1. Treat everyone **under 18** as a minor for safeguarding + AI-guardrail purposes.
2. Set the **guardian-consent hard gate at under 14** — which satisfies Quebec-14,
   COPPA-13, and PIPEDA-13 simultaneously.

| Regime | Operative age | Triggers |
| --- | --- | --- |
| COPPA (US fed.) | under 13 | verifiable parental consent |
| Quebec Law 25 §4.1 | under 14 | guardian/tutor consent |
| CCPA/CPRA (CA) | under 16 | data = "sensitive PI" |
| SB 243 / state chatbot | "known minor" < 18 | heightened AI-chatbot duties |

## Cluster A — Privacy, data & onboarding (excerpt)

| # | Obligation | Status | As-built | Gate |
| --- | --- | --- | --- | --- |
| A1 | Compliant **privacy policy** before any collection | `[IN FORCE]` | :material-close-circle:{ style="color:#7a1f1f" } Absent | Invited Test |
| A3 | Notice + **granular consent** at collection | `[IN FORCE]` | :material-close-circle:{ style="color:#7a1f1f" } Absent | Invited Test |
| A4 ★ | **Structured DOB + jurisdiction** on the user record | `[IN FORCE]` | :material-close-circle:{ style="color:#7a1f1f" } Absent | Invited Test |
| A8 | **Automated-decision transparency** (AI advice) | `[IN FORCE]` | :material-close-circle:{ style="color:#7a1f1f" } Absent | Invited Test |

:material-star: **A4 is the one retrofit** — changing it post-launch means re-collecting from every existing user.

## Cluster C — AI coaching safety (excerpt)

| # | Obligation | Status | As-built | Gate |
| --- | --- | --- | --- | --- |
| C1 | **AI disclosure** — no chatbot posing as human | `[IN FORCE]` | :material-close-circle:{ style="color:#7a1f1f" } Absent | Invited Test |
| C2 | **Self-harm / crisis protocol** — refer to 988 / Talk Suicide | `[IN FORCE]` | :material-close-circle:{ style="color:#7a1f1f" } Absent | Invited Test |
| C4 | **Bounded** health/nutrition/weight guidance | `[IN FORCE]` | :material-close-circle:{ style="color:#7a1f1f" } Absent | Invited Test |

!!! danger "The compounding hotspot"
    The highest-severity scenario is **C2 + C4 + B1 together**: an AI giving
    weight/nutrition guidance to a combat athlete who might be a minor, with no crisis
    protocol. AI disclosure (C1) + crisis protocol (C2) are cheap and protect people —
    the single strongest "do before any real user" item.

## The enforcement end-state

Once leadership decides each "Decision Helm OS owns," the resolved positions compile into
the controls the coding tools consume (`CLAUDE.md` / `rules.yaml`). **Every future feature
is then change-managed against this frame before it ships.** Deterministic rules (schema
gates like A4) hard-fail CI; judgment rules run advisory.
