# ClaimSense.ai

MVP for catching avoidable medical insurance claim rejections *before* submission, built for the Indian health insurance market.

## The problem

17% of medical insurance claims in India are rejected for avoidable administrative reasons — wrong codes, missing documents, policy rules nobody checked before submission. Each rejection means the claim is reviewed twice, and the patient and hospital both wait longer. ClaimSense.ai catches these issues before the claim is submitted, not after rejection.

## What it does

- **M1 — DocTriage Pipeline**: uploads a claim document (PDF or structured JSON), runs a 4-tier extraction pipeline (metadata checks, embedded text, Tesseract OCR, Gemini Vision OCR for the hardest cases) into a standard claim schema, with integrated document fraud detection.
- **M2 — Policy Rules Engine**: validates the claim against the insurance policy's rules using deterministic Python logic (not an LLM, so coverage decisions are consistent and auditable), then has an LLM write a plain-English coverage summary.
- **M3 — Clean Claim Guarantee**: final integrity check on medical codes and document completeness, then assembles a submission-ready claim package.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Python, FastAPI |
| LLM | Gemini API |
| OCR | Tesseract (local) + Gemini Vision (fallback) |
| Database | PostgreSQL |

## Status

Built as a hackathon MVP. M1 (document upload, extraction, fraud detection) is implemented and verified end to end; M2 and M3 follow the same architecture. See [walkthrough.md](walkthrough.md) for the latest verification notes.

## Getting started

```bash
# Backend
cd backend
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload --port 8000

# Frontend
cd frontend
npm install
npm run dev
```

## Docs

- [BUILD_BRIEF.md](BUILD_BRIEF.md) — full technical design: data schema, module internals, LLM prompt templates, team folder ownership
- [walkthrough.md](walkthrough.md) — what's been built and verified so far

## Team

Built collaboratively during a hackathon by a team including Anton Gilchrist ([@Anton-gil](https://github.com/Anton-gil)) and Jabin ([@jabssyyy](https://github.com/jabssyyy)).
