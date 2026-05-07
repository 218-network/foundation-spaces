# Space System Map

## Purpose

This graph maps Space templates to future demo release review.

## Mermaid Diagram

```mermaid
flowchart LR
    spaces["foundation-spaces<br/>published / scaffolded"]:::public
    safety["Demo safety boundary"]:::workflow
    dependencies["Dependency and secrets review"]:::workflow
    hfIndex["foundation-huggingface-index"]:::public
    demo["Future HF Space<br/>planned then released"]:::release

    spaces --> safety
    spaces --> dependencies
    hfIndex --> safety
    dependencies --> demo
    safety --> demo

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- Space templates prepare demo release but do not run apps.
- Demo release requires dependencies and safety review.

## Boundary Notes

- No secrets, private endpoints, raw data, or operational systems are included.
- Planned Spaces remain planned.

## Follow-Up Actions

- Review screenshots and outputs before release.
- Keep Space names synchronized with HF index.
