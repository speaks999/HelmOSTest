# Architecture Map

<span class="pill draft">Draft v1</span> &nbsp; Derived from the as-built system · **Mark to review & approve**

## The system in one paragraph

Athlete Arena is **one vertical** (combat sports) inside the HELM OS platform. It is
**two repositories** — `helm-os-platform` (app + API + database) and `helm-os-brain`
(the LLM/agent layer) — deployed as **three Vercel projects**. User data is isolated
by **region**: two regional Supabase projects with identical schema, the region being
the unit of legal data residency. The browser authenticates against its region's
Supabase Auth, reads and writes through the Platform API under row-level security, and
reaches AI coaching **only** through the Platform, which forwards **anonymized data
only** to the brain. PII never leaves the platform layer; the brain never touches a
database.

## Topology

``` mermaid
flowchart TB
  subgraph Browser["Browser — apps/athlete-arena (React SPA)"]
    AUTH["@helmos/auth"]
    GRAIL["@helmos/grail-client"]
    BRAINC["@helmos/brain-client"]
  end

  subgraph PLATFORM["helm-os-platform"]
    API["FastAPI runtime<br/>JWT validate · region route · RLS · SSE proxy · PII → anon_id"]
  end

  subgraph REGIONS["Regional Supabase projects (data-residency boundary)"]
    CA[("helm-mma-can (CA)<br/>Auth · Postgres+RLS · Storage")]
    US[("helm-mma-us (US)<br/>identical schema")]
  end

  subgraph BRAIN["helm-os-brain"]
    BAPI["FastAPI /v1<br/>coach · ingest · grail<br/>internal-key auth · NO DB · anon only"]
    AGENTS["CoachOrchestrator + agents<br/>LLM router"]
  end

  ANTH["Anthropic API (Claude)"]

  AUTH -->|"signup / token → JWT"| CA
  GRAIL -->|"Bearer JWT + X-Helm-Region"| API
  API -->|"region-routed, under RLS"| CA
  BRAINC -->|"/v1/coach/message"| API
  API -->|"internal key · anon_id + metrics"| BAPI
  BAPI --> AGENTS
  AGENTS -->|"Claude"| ANTH
  BAPI -. "MUST NOT: no Postgres, no PII" .-x CA
```

## The invariants the diagram encodes

!!! warning "Hard boundaries — never crossed"
    - **Platform MUST NOT import brain code.** All platform→brain communication is internal HTTP only.
    - **Brain MUST NOT touch Postgres/Supabase.** Data arrives only as anonymized JSON.
    - **PII MUST NOT reach the brain.** Only a 16-hex `anon_id` + event type + numeric metrics.
    - **LLM API keys live only in the brain repo** — the entire reason for repo-level isolation.
    - **No PII crosses a regional boundary.** Only the anonymized aggregate layer is shared.
    - **Browsers never call the brain directly** — the Platform is the sole caller and SSE proxy.

## Wired vs. aspirational

| Area | State |
| --- | --- |
| Supabase (Postgres, Auth, Storage, RLS) | :material-check-circle:{ style="color:#1b5e20" } Live, per region |
| Anthropic API (Claude) | :material-check-circle:{ style="color:#1b5e20" } Live — only wired LLM provider |
| Stripe / payments | :material-close-circle:{ style="color:#7a1f1f" } Mock connector only |
| Wearable / biometric ingest | :material-alert-circle:{ style="color:#8a6d00" } Schema only — no ingestion path |
| Staging tier (region-correct) | :material-alert-circle:{ style="color:#8a6d00" } Not evidenced — confirm |
