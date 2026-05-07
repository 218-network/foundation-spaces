# Demo Release Flow

## Purpose

This graph defines the public Space release path.

## Mermaid Diagram

```mermaid
flowchart LR
    planned["Space name<br/>planned"]:::workflow
    readme["Space README<br/>scaffolded"]:::public
    review["Dependency / safety / secrets review"]:::workflow
    hfSpace["Public HF Space"]:::release
    released["released"]:::release

    planned --> readme --> review --> hfSpace --> released

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- A planned name and README template do not release a Space.
- Public HF Space URL plus review evidence is required.

## Boundary Notes

- No runtime code, secrets, private endpoints, or live service claims are exposed here.
- Demo outputs require input-boundary review.

## Follow-Up Actions

- Store screenshot review before release.
- Cross-link GitHub and HF after release.
