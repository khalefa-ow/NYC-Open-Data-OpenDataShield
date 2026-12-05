# OpenDataShield

**Protecting public data against LLM-powered privacy inference**

Research initiative · SUNY Old Westbury · December 2026

**Status:** Research design and planned prototype. No experimental results or validated privacy guarantees are claimed.

## Why this matters

Open data supports transparency, research and civic participation. Large language models (LLMs) make it easier to extract information from documents, interpret structured records and connect information across sources. Removing names from a single dataset may not adequately address contextual or cumulative disclosure risks.

OpenDataShield investigates publisher-side defenses: how can new data releases retain their value for civic analysis while reducing privacy risks posed by AI-enabled extraction and inference, even when the publisher cannot control the recipient's LLM?

![Proposed OpenDataShield architecture](docs/architecture.svg)

## Proposed research contributions

- **PrivacyIE:** evidence-grounded LLM-assisted identification of sensitive information, compared with conventional entity detection.
- **Cross-source risk assessment:** estimate incremental disclosure attributable to a candidate release, accounting for prior releases and source definitions.
- **Adaptive release optimization:** choose validated suppression, generalization, redaction, aggregation or formally private mechanisms according to policy and legitimate workloads.
- **OpenPrivacyBench:** reproducible, entirely fictional personal records and controlled evaluations of privacy, information extraction utility and analytical usefulness.

## NYC Open Data Week 2027

**Official submission:** [Open Data Week 2027 proposal form (Airtable)](https://airtable.com/appzJ520CN5fBEv3o/pag000OdYWZoLdTO8/form)

**Deadline:** Sunday, December 6, 2026, at 11:59 PM ET. **Festival:** March 27–April 11, 2027.

[Official FAQ](https://opendataweek.nyc/faq/) · [Proposal review guidelines](https://opendataweek.nyc/2026/09/24/how-we-review-open-data-week-proposals/)

Proposed session: **The Hidden Privacy Risks of Open Data in the Age of AI**. Participants will compare publication strategies in a controlled privacy lab. No programming experience is required. NYC public service, building and geographic dataset schemas and approved aggregate statistics will inform the synthetic examples. This does not assert vulnerabilities in actual NYC datasets.

[Read the festival proposal](PROPOSAL.md) · [Research plan](RESEARCH.md) · [Architecture](ARCHITECTURE.md) · [Implementation](IMPLEMENTATION.md) · [Evaluation](EVALUATION.md) · [Roadmap](ROADMAP.md)

## Privacy and responsible research

Experiments involving people will use fictional records only; do not identify, profile, or target actual residents. Sensitive publisher inputs must stay in a trusted environment. No raw sensitive evidence or personal ground truth is intended for public logs or releases. An LLM can recommend defenses but cannot authorize publication. Empirical evaluations do not imply universal privacy protection; formal guarantees require an appropriate mechanism and explicit assumptions. Information already released cannot reliably be recalled.

## Related resources

- [NYC Open Data](https://opendata.cityofnewyork.us/)
- [NYC Open Data Week](https://opendataweek.nyc/)
- [Beyond Memorization: Violating Privacy via Inference with Large Language Models](https://arxiv.org/abs/2310.07298)
- [Large Language Models are Advanced Anonymizers](https://arxiv.org/abs/2402.13846)
- [NIST SP 800-188: De-Identifying Government Datasets](https://csrc.nist.gov/pubs/sp/800/188/final)
- [NIST SP 800-226: Guidelines for Evaluating Differential Privacy Guarantees](https://csrc.nist.gov/pubs/sp/800/226/final)

The proposed research extends these directions; novelty and effectiveness remain to be established through a literature review and experiments. Code licensing will be decided before a software release.
