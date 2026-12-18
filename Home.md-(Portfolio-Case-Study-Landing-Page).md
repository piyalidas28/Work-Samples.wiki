# NoraNest - Fourth Trimester Chief of Staff

> **Role:** Product Strategy, Systems Design & Rapid Prototyping
> **Focus:** Decision Intelligence, Deterministic Rules Engines & Privacy-First Consumer AI
> **Live Prototype:** https://noranest.lovable.app/
> **Status:** Live V1 MVP (California Active; Multi-State Ready)

## Executive Summary
NoraNest is a 0-to-1, browser-only web application that eliminates the administrative overload of the first 90 days postpartum—turning fragmented state disability laws, newborn health insurance deadlines, care-team vetting, and household delegation into a single deterministic action plan.

Built as an applied **Data & AI Product Strategy** work sample, it demonstrates how to ship a high-trust workflow in a regulated, high-stakes domain by **separating deterministic code math from generative ambiguity** and enforcing zero-storage privacy by design[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span).

## What This Work Sample Demonstrates
| Capability | How It Shows Up in NoraNest |
| --- | --- |
| **0→1 Problem Framing & White Space** | Identified the unserved operational gap between enterprise leave portals (B2B-only) and baby trackers (high-input, baby-centric)[span_6](start_span)[span_6](end_span). |
| **Deterministic vs. AI Guardrails** | All regulatory dates (CA SDI, PFL, Covered CA) are computed from explicit rule tables (`STATE_RULES`), eliminating LLM date hallucinations[span_7](start_span)[span_7](end_span). |
| **Modular Multi-State Architecture** | Rules live in a config layer so adding NY, WA, or TX requires a single table row rather than rebuilding application logic[span_8](start_span)[span_8](end_span). |
| **Privacy & Liability by Design** | Browser-only execution (no login, no database) with explicit non-medical-advice scope boundaries and official 2026 source links[span_9](start_span)[span_9](end_span). |
| **Commercial & GTM Rigor** | Structured as a one-time **Fourth Trimester Pass ($39 Early-Bird / $59 regular)** with built-in demand-segmentation testing (consumer vs. gift vs. doula/B2B2C)[span_10](start_span)[span_10](end_span). |

## Navigate This Wiki
- [[Market Opportunity & Competitive White Space]] — Sizing, target wedge, and adjacent competitor matrix
- [[Architecture & AI Guardrails]] — Why deterministic rules beat open-ended LLMs here
- [[Product Flows & Rules Engine]] — 2026 CA EDD rules table & end-to-end Mermaid workflow
- [[Monetization & 90-Day Validation Plan]] — Pricing logic, unit wedge, and 30/60/90-day KPIs
- [[Lessons Learned & Roadmap]] — V1 UX trade-offs and upcoming iterations

---
*Disclaimer: NoraNest organizes administrative logistics and does not provide medical, legal, or financial advice. Users should confirm official dates directly with CA EDD, their insurer, and their care team.*
