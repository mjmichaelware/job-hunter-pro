# Job Hunter Pro

I built this because I'm lazy as hell and in today's world we get little robots to do everything for us.

Job Hunter Pro is an AI-orchestrated local intelligence platform for job searching. It discovers, scores, and tracks opportunities with budget guards, geospatial filtering, and an auditable trail. It is not a scraper and not a generic board. It is a structured pipeline that keeps its own receipts.

Federated providers (SerpAPI, Adzuna, Jooble) feed a reasoning layer (OpenAI, Gemini, Claude). Firestore holds the state. Cloud Run runs the ingestion. A cockpit dashboard shows what actually happened.

![Job Hunter Pro](assets/job-hero.jpg)

## What it does

- High-recall discovery with late filtering and explicit rejection logic
- Geospatial scoring (Google Maps + Haversine)
- Industry-specific classification (Food Service, Hospitality, Care, and others)
- Budget guarding so API spend stays intentional
- Firestore-backed jobs, places, batches, rejections, and applications
- OIDC-protected scheduled ingestion
- Cockpit dashboard with no demo data

## Architecture

```
providers → search → pipeline (normalize, score, dedupe) → store → cockpit
```

Built and tested on Android Termux. Deployed to Google Cloud Run. Public URL available in the repo.

Python. No license specified in the original README.
