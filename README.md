# CSR Copilot: MVP prototype

A clickable prototype of AI-assisted Clinical Study Report (CSR) authoring, built for the Tiger Analytics AI Product Manager case study.

**Live demo:** https://lohitamishra.github.io/csr-authoring-tool/

## What it shows

The full CSR authoring flow across 8 stages, with Stages 1–5 interactive:

1. **Source documents:** confidentiality confirmation before upload; files auto-tagged by type and version; duplicates flagged; required-documents checklist with requests for missing items.
2. **CSR shell:** pick from an approved template library; CSR sections mapped to sources and owners; lock the shell as a baseline.
3. **Methods and study information:** Copilot drafts §9.1, §9.3 and §9.7 from protocol and SAP; every sentence tagged to its source passage; numbers checked against the cited source; writer edits; Biostatistician approves or requests changes per section.
4. **Statistical outputs (TFLs and SAR):** locked package from Stage 1, read-only; TFL inventory mapped to CSR sections; Biostatistician releases it for results drafting.
5. **Efficacy and safety results:** available only after release. The AI writes descriptive text but never types a number: every figure is filled from a TFL cell and links to it. Checks flag unlinked numbers, exploratory p-values not marked nominal, p-values without effect estimates, effects below the SAP's relevance threshold, and interpretation language. Writer accepts, edits or rejects each paragraph; every action is logged.

Stages 6–8 are illustrative screens.

## Data

All study data is **synthetic** (fictional study CX-301, fictional drug "Veltarin", hypertension). No real trial data is used.

## Live AI

Live drafting uses Claude and works when the page is opened as a Claude artifact. On GitHub Pages, Stages 3 and 5 show a recorded example of Copilot's output instead, clearly labelled; all checks, linking, review and audit features still work.

## Run locally

Open `index.html` in a browser. No build step or install needed.
