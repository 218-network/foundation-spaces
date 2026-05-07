# Public Private Boundary Map

## Purpose

This graph maps what can enter the public repository and what remains private/not-public.

## Mermaid Diagram

```mermaid
flowchart LR
    publicRepo["Public scaffold<br/>published / scaffolded"]:::public
    standards["Standards, templates, checklists"]:::public
    synthetic["Synthetic examples"]:::public
    reviewedRelease["Reviewed release artifact<br/>released only after approval"]:::release
    donor["Donor data"]:::private
    student["Student data"]:::private
    operations["Private Foundation operations"]:::private
    neurona["Security-sensitive NEURONA details"]:::sealed
    sealedIp["Sealed YOSO-YAi LLC IP"]:::sealed
    weights["Weights, datasets, Space runtime, private corpora"]:::sealed

    standards --> publicRepo
    synthetic --> publicRepo
    reviewedRelease --> publicRepo
    donor -. blocked .-> publicRepo
    student -. blocked .-> publicRepo
    operations -. blocked .-> publicRepo
    neurona -. blocked .-> publicRepo
    sealedIp -. blocked .-> publicRepo
    weights -. blocked .-> publicRepo

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- Public repositories may carry standards, templates, checklists, and synthetic examples.
- Reviewed released artifacts need their own approval evidence before release status.

## Boundary Notes

- Private data, sealed IP, sensitive NEURONA details, and release artifacts cannot enter by implication.
- Hugging Face is release-only, not a private development home.

## Follow-Up Actions

- Re-run validation before every push.
- Add review records before any real artifact is introduced.
