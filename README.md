# CSR Copilot: MVP prototype

A clickable prototype of AI-assisted Clinical Study Report (CSR) authoring, built for the Tiger Analytics AI Product Manager case study.

**Live demo:** https://lohitamishra.github.io/csr-authoring-tool/

## What it shows

- **All 8 stages** of the CSR authoring flow as clickable screens, each showing what CSR Copilot does and doesn't do there.
- **Stage 5 (efficacy and safety results)** in depth:
  - The AI writes descriptive text but never types a number. Every figure is filled from a TFL cell and highlighted; click it to see its source cell.
  - Rule-based checks flag numbers not linked to a TFL, exploratory p-values not labelled "nominal", p-values without an effect estimate, effects below the SAP's clinical-relevance threshold, and interpretation language.
  - The writer accepts, edits or rejects each paragraph; every action is logged in an audit trail; sending to Biostatistician review stays locked while red flags remain.
  - "Check a writer's draft" verifies every number in a human draft against the TFLs, with no AI.

## Data

All study data is **synthetic** (fictional study CX-301, fictional drug "Veltarin", hypertension). No real trial data is used.

## Live AI

Live drafting uses Claude and works when the page is opened as a Claude artifact. On GitHub Pages, the page shows a recorded example of Copilot's output instead, clearly labelled as such; all checks, linking, review and audit features still work.

## Run locally

Open `index.html` in a browser. No build step or install needed.
