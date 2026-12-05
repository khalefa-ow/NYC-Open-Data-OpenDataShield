# OpenPrivacyBench — evaluation protocol

## Data and isolation

Use seeded, completely fictional service records and documents. Initial target: up to 10,000 synthetic rows, a smaller annotated text corpus, and at least 20 verified legitimate SQL and extraction tasks. Begin with a small pilot, then scale. Split by synthetic entity and document-template family where possible to avoid leakage across training/development and held-out evaluation. Keep sensitive ground truth in a separately controlled fixture. Do not use real persons as targets. Use approved public aggregate data only for calibration of dataset characteristics.

## Comparisons

1. Extraction: rules, conventional NER/PII detector, LLM, hybrid, hybrid with evidence validation.
2. Defense: identifier removal, generalization, redaction, adaptive policy-aware defense; optionally separately evaluate formally private aggregate release on compatible tasks.
3. Optimizer: fixed policy, greedy search, bounded LLM-assisted search at comparable compute budgets.
4. Generalization: independent evaluation models and held-out dataset/template families.
5. Ablation: remove semantic detection, cross-source risk assessment, workload awareness or iterative optimization.

## Measures

| Dimension | Measures |
|---|---|
| Defensive extraction | Precision, recall, F1, evidence validity, false negatives |
| Privacy | Aggregate evaluated disclosure rate and incremental risk relative to prior-release-only baseline; uncertainty intervals |
| Utility | SQL answer error, legitimate extraction F1, aggregate distribution error |
| Cost | Latency, calls, tokens, compute expense |
| Formal mechanisms | Privacy unit, epsilon/delta, clipping and composition assumptions, when applicable |

Compare at matched utility/risk and on compatible output modalities. Report sample sizes, uncertainty, model versions, seeds, configurations, failure cases and negative findings. Do not report hypothetical values as experimental data. Evaluate only controlled fictional cases and publish aggregate results rather than reusable personal profiling workflows.
