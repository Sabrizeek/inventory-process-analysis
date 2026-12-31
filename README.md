# Inventory Management & Process Improvement

**Sabri Mazahim · Business analysis · Independent simulation · November 2026, revised December 2026**

A stock figure is useful only if sales can tell whether the latest receipt has been posted. Move entry to receiving, then make the ledger and the visible balance change together.

[Read the eight-page report](Case-Study.pdf) · [Portfolio page](https://sabrizeek.github.io/projects/inventory.html)

## How the proposal works

![Current and proposed process](assets/workflow.svg)

The [business requirements](docs/01_BRD.md) include both workflows in text, the problem, objectives, stakeholders, scope, gaps, business rules and risks.

## Follow one requirement

A clerk records 25 units against a known SKU. INV-FR-01 defines the fields, INV-US-01 describes the clerk’s goal and INV-UAT-01 expects an increase of 25. A retry with the same reference needs a separate duplicate check.

| Evidence | What to inspect |
|---|---|
| [Software specification](docs/02_SRS.md) | 8 functional and 6 non-functional requirements |
| [Stories](docs/03_Stories_and_AC.md) | 6 user stories and acceptance criteria |
| [Validation](docs/04_Traceability_and_UAT.md) | 8 scenarios, coverage and proposed KPIs |
| [Analysis](docs/05_Analysis.md) | Method, tools, design decisions, open questions and proposed checks |
| [Traceability CSV](validation/Traceability.csv) · [UAT log](validation/UAT.csv) | Record actual results only after execution |
| [Page screenshot](assets/portfolio-preview.png) | Local portfolio preview, not an operational product |

## Limits and revision history

This fictional exercise covers documentation only. No primary research, deployment, business impact or completed UAT is claimed. Targets are illustrative. The December review aligned direct tests with the matrix, clarified acceptance criteria and added proposed checks. [Source material](https://github.com/Sabrizeek/Sabrizeek.github.io/tree/main/documents/inventory) may differ from this revision.
