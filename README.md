# CSR Copilot: MVP prototype

A clickable prototype of AI-assisted Clinical Study Report (CSR) authoring, built for the Tiger Analytics AI Product Manager case study.

**Live demo:** https://lohitamishra.github.io/csr-authoring-tool/

## What it shows

The full CSR authoring flow across 8 interactive stages:

1. **Source documents:** upload files or use dummy data, after a confidentiality confirmation pop-up; type and version are auto-tagged, duplicates and missing documents flagged.
2. **CSR shell:** pick an approved template and review section mapping; Next locks the shell.
3. **Methods and study information:** Draft with AI from the protocol and SAP, every sentence source-tagged; edit; Biostatistician approves.
4. **Statistical outputs (TFLs and SAR):** read-only tables; "Release and next" releases them for results drafting.
5. **Efficacy and safety results:** Draft with AI, every number linked to a TFL cell; edit; Biostatistician approves.
6. **Synopsis and conclusions:** Draft with AI with an AI-generated disclaimer; edit; Clinical Development approves. Unlocks Stage 7.
7. **Review & Quality Check:** consistency check across the whole CSR (broken table references, uncited tables, abbreviations, synopsis figures); download the CSR as .docx. Unlocks Stage 8.
8. **Sign-off and handover:** sign-off by all four reviewers (Biostatistician mandatory), then handover to Regulatory Affairs.

Every stage has a Next button that unlocks when the stage is done, and "Preview CSR" shows the document built so far.

## Data

All study data is **synthetic** (fictional study CX-301, fictional drug "Veltarin", hypertension). No real trial data is used.

## Live AI

Live drafting uses Claude and works when the page is opened as a Claude artifact. On GitHub Pages, Stages 3, 5 and 6 show a recorded example of the AI draft instead, clearly labelled; all checks, linking, review and audit features still work.

## Run locally

Open `index.html` in a browser. No build step or install needed.
