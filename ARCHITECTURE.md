# Proposed architecture

![Architecture](docs/architecture.svg)

The trusted publisher environment ingests candidate datasets, computes evidence-grounded findings and evaluates possible transformations. Publication is a separately authorized action. The recipient's model and environment are outside the publisher's control.

```mermaid
flowchart TD
    A[Candidate tables, text and geography] --> B[Ingestion and profiling]
    P[Prior release catalog and policy] --> C[Risk assessment]
    B --> I[Defensive information extraction]
    I --> V[Evidence validation]
    V --> C
    C --> O[Defense optimizer]
    W[Legitimate workloads] --> O
    O --> T[Validated transformations]
    T --> E[Independent privacy and utility evaluation]
    E -->|Refine candidate| O
    E -->|Policy gates pass| H[Human publication review]
    H --> R[Approved release and manifest]
```

## Component contracts

| Module | Input | Output |
|---|---|---|
| Profiler | dataset, version | schema, format, summary and provenance |
| PrivacyIE | approved local record or document, policy | evidence references, category, uncertainty, review flag |
| Risk engine | findings, prior-release catalog, policy | category-specific risk estimates, uncertainty |
| Planner | risk summary, available operators, workload | typed transformation plan |
| Executor | dataset and validated plan | candidate release, operator provenance |
| Evaluator | candidate and synthetic benchmark | measured privacy, utility and cost |
| Review | evaluation and policy results | approve, reject or escalate |

Treat all dataset text as untrusted input. LLM output is untrusted until validated. Restrict filesystem and network access, validate typed outputs, and never allow model instructions embedded in documents to override policies. Fail closed when a required check cannot be completed. Raw sensitive source material must not leave the trusted environment. No automatic public publishing.

For repeated differentially private releases, account for the privacy unit, contribution limits and composed budget; distinguish such mechanisms from empirical anonymization.
