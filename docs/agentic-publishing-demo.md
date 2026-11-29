# Country Monitoring System — agentic pilot and Netlify demo (2026-11-29)

Status: approved product direction; implementation pending. Full decision record: https://docs.google.com/document/d/1iZTMEKfVHnpg-kmSGoOxsbVmPt0hiN8CAYnKW3ySmMM/edit

## Goal
A non-commercial, open-source Georgia-focused experimental portal demonstrating one complete research-to-publication path, starting with economics. Georgian and English source material; human approval mandatory.

## Five logical stages
1. Research: collect last 24h of developments and provenance.
2. Verification: validate claims, units, dates, primary sources, contradictions.
3. Editorial: neutral summaries, categorization, deduplication.
4. Publication preparation: complete versioned record and preview.
5. Supervisor: quality control and escalation.

The initial scheduled ChatGPT pilot simulates these roles; it is not five independent hosted services. The reported 09:00 Asia/Tbilisi seven-day schedule beginning 2026-11-30 must be independently verified.

## Publishing gate
Private review queue with Publish / Request Revision / Reject. Only authenticated explicit Publish makes a specific approved version public. Preserve evidence, immutable versions, audit history and idempotency. GitHub-to-Netlify code deployments are independent of editorial publication.

## Existing architecture
The earlier HND-0001 local-first concept remains: Python/Ollama/SQLite local ingestion; authenticated sync to cloud PostgreSQL; cloud API and public frontend. Do not silently replace it with ChatGPT scheduled tasks. For demo, choose the smallest safe hosted backend and durable database after technical assessment.

## Demo requirements
Public Economics feed and claim details with citations, dates, status and Experimental label; bilingual/mobile friendly; private preview; approve-to-public workflow; no fabricated live findings. Tests must prove unapproved/rejected records never appear publicly.

## Hosting
Netlify selected for static frontend. The repository is currently a no-build HTML/CSS/JS prototype. Link GitHub repository to Netlify in Netlify UI and authorize access; deployment is not yet verified. Do not place secrets in repository.

## Status
Verified: repo exists, main branch, public, write access; README describes read-only 18-topic prototype without live news. New decisions recorded in Drive and this file. Pending: inspect full codebase, implement live data and secure editorial backend, Netlify site connection, run end-to-end tests.
