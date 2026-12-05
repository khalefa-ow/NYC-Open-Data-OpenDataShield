# Research questions and hypotheses

## Problem definition

Given a candidate dataset D, prior releases B, a legitimate workload W and a policy P, select a transformation T minimizing evaluated incremental disclosure while satisfying policy and a minimum utility threshold. Compare utility at matched risk levels and report uncertainty. The empirical objective is not equivalent to a formal privacy definition.

## Research questions

| ID | Question | Proposed contribution |
|---|---|---|
| R1 | Does evidence-grounded semantic detection improve identification of privacy-sensitive information over conventional detection? | PrivacyIE |
| R2 | Does considering prior releases improve identification of incremental disclosure risk? | Cross-source risk model |
| R3 | Does workload-aware selection preserve more useful information at comparable evaluated risk? | Adaptive defense optimizer |
| R4 | Do benefits persist on held-out models, data families and release versions? | OpenPrivacyBench evaluation |

## Hypotheses

H1: Hybrid conventional and LLM-based defensive extraction improves recall at a specified precision threshold. H2: Cross-source-aware release protection improves the privacy–utility frontier compared with independent per-dataset protection. H3: LLM-assisted candidate planning improves search efficiency or final utility relative to deterministic search at matched computational budgets. Negative results are informative and will be reported.

## Distinction from related work

Research on LLM privacy inference and LLM anonymization already exists. The proposed focus is joint protection of relational, textual and geographic releases, workload-aware utility and independently evaluated publisher-side defenses. A literature review is needed before claiming novelty.

## Outputs

Synthetic benchmark with reproducibility manifests, evidence-grounded extraction algorithm, risk assessment method, protection optimizer, comparative experiments, and educational publication guidance. Publish only vetted synthetic artifacts and aggregate experimental results. Seek appropriate institutional review for any later human-subject study.
