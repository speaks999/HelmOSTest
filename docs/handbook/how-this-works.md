# How This Works

This site is the **read-only render**. The documents themselves live in version control,
where they are reviewed, approved, and turned into the rules the build obeys. You're
reading a published copy that updates itself whenever a change is approved.

## One master, no drift

!!! success "The rule"
    Every document has **one home**: the Git repository. This website is generated from
    it. Slack and email only ever *link* here — they never hold a copy. No duplication
    means no drift.

## How a change ships

``` mermaid
flowchart LR
  A[Propose a change<br/>open a Pull Request] --> B[Review<br/>the right people are required]
  B --> C{Approved?}
  C -- yes --> D[Merge to main]
  C -- no --> A
  D --> E[Site rebuilds automatically]
  E --> F[You read the latest here]
```

1. **Propose** — anyone (or an agent) opens a pull request with the change.
2. **Review** — the document's owners are automatically required as reviewers.
3. **Approve = ratify** — approving the pull request *is* the sign-off.
4. **Merge** — the change becomes the new truth; the build tools recompile.
5. **Publish** — this site rebuilds within a minute. No manual step.

## Who decides what

The same machinery lets **agents make low-risk decisions** while humans keep the
high-stakes ones — scoped by which files a change touches:

| Change touches… | Who decides | How |
| --- | --- | --- |
| Glossary, cross-references, formatting | Agent | Auto-merge once checks pass — reversible |
| ADRs, regulatory positions, data model, access rules | Human | Pull request + required approval |
| Vision, scope, legal positions | Leadership | Agent may draft; only a human merges |

!!! tip "For Tommy & non-technical reviewers"
    You never have to touch a code editor. You read here, and you approve in the
    review screen (or leave a comment). Approving is the ratification — that's the
    whole job.
