# The Hidden Privacy Risks of Open Data in the Age of AI

## Official submission form

**Official submission:** [Open Data Week 2027 proposal form (Airtable)](https://airtable.com/appzJ520CN5fBEv3o/pag000OdYWZoLdTO8/form)

**Deadline:** Sunday, December 6, 2026, at 11:59 PM ET. **Festival:** March 27–April 11, 2027.

[Official FAQ](https://opendataweek.nyc/faq/) · [Proposal review guidelines](https://opendataweek.nyc/2026/09/24/how-we-review-open-data-week-proposals/)

## Event description

Open data helps residents, journalists, researchers and community organizations understand their cities. But what happens when AI makes it much easier to extract information from public documents, combine datasets and infer facts that were never intended to be disclosed? Conventional anonymization can remove explicit identifiers without adequately addressing sensitive context or the cumulative effects of multiple releases.

This interactive session introduces OpenDataShield, a research initiative investigating how public data publishers can defend against LLM-powered information extraction and privacy inference before publication. We will explore how AI itself can assist defenders: identifying privacy-sensitive contextual information, assessing cross-source disclosure risks and proposing protective transformations that preserve legitimate uses of data. A separate, validated transformation and review layer controls release decisions.

Using fictional records informed by NYC Open Data schemas and aggregate characteristics, we plan to compare conventional identifier removal, generalization and AI-assisted semantic protection. Participants will use an interactive privacy lab to explore trade-offs between privacy and utility, including how much useful information remains available for civic analytics and legitimate information extraction. We will discuss what the experimental results do and do not establish, and share practical guidance for responsible publication.

The objective is to keep open data useful and accessible while reducing unintended disclosure in an era of increasingly capable AI. All experiments involving personal information will use synthetic identities, not attempts to identify actual residents.

## Session details

- Format: 60-minute interactive presentation and guided demonstration.
- Audience: data publishers, civic technologists, government staff, journalists, researchers, students and interested residents.
- Prerequisites: none; programming is not required. Participants may follow the live demonstration without installing software.
- Presenter: Mohamed E. Khalefa, Associate Professor of Computer Science, SUNY Old Westbury. Research interests include database systems, data management and AI-assisted privacy-aware analytics.

| Time | Activity |
|---|---|
| 0–8 min | Why AI changes the privacy implications of open data |
| 8–18 min | Controlled synthetic illustration of unintended disclosure |
| 18–30 min | Publisher-side defense and evidence-grounded information extraction |
| 30–45 min | Guided comparison of publication strategies |
| 45–55 min | Interpret privacy and utility measurements and limitations |
| 55–60 min | Publisher recommendations and discussion |

## NYC relevance

NYC public service and infrastructure data provide realistic schemas and aggregate examples for evaluating geographic precision, free-text fields, and the trade-offs of publishing detailed data. Candidate resources include [NYC 311 service requests](https://data.cityofnewyork.us/d/erm2-nwe9), [PLUTO](https://data.cityofnewyork.us/d/64uk-42ks), and [Building Footprints](https://data.cityofnewyork.us/d/5zhs-2jue). These are design inputs, not allegations of existing vulnerabilities. Dataset versions, coverage, licensing and suitability will be checked before use.

## Project status and timeline

Research design and proposed prototype; no completed experiments are claimed. December–January: synthetic benchmark and defensive extraction. February: protection mechanisms, comparative experiments and review. March: reproducible demonstration, public educational materials and dashboard. If advanced optimization is not ready, the session will demonstrate conventional versus semantic defenses with a smaller validated benchmark and discuss open questions.

## Takeaway

Participants leave with a practical publisher-side checklist, an understanding of privacy–utility trade-offs and links to project materials and any validated synthetic experiments that are ready for public release.
