
---

### 5. `Product-Flows-&-Rules-Engine.md`
```markdown
# Product Flows & Rules Engine

## 2026 California Deterministic Rules Table
| Milestone | Deterministic Formula | Regulatory Source / Notes |
| --- | --- | --- |
| **CA SDI Disability Claim** | Day 1–49 (pay opens Day 9)[span_43](start_span)[span_43](end_span) | Form DE 2501 via myEDD; 70%–90% wage replacement up to **$1,765/wk (2026)**[span_44](start_span)[span_44](end_span). |
| **Pediatrician & Birth Cert** | Day 14 | 2-week checkup + request certified copies from County Recorder. |
| **Newborn Health Insurance** | Day 30 (Employer) / Day 60 (Covered CA)[span_45](start_span)[span_45](end_span) | Hard Special Enrollment deadline[span_46](start_span)[span_46](end_span). |
| **SDI End → PFL Start** | Day 42 (Vaginal) / Day 56 (C-Section)[span_47](start_span)[span_47](end_span) | Transition to up to 8 weeks bonding (no waiting period)[span_48](start_span)[span_48](end_span). |
| **CA PFL Bonding Cutoff** | SDI End Date + 41 Days[span_49](start_span)[span_49](end_span) | Form DE 2501FP via myEDD (Day 83 Vaginal / Day 97 C-Section)[span_50](start_span)[span_50](end_span). |
| **Maternal 6-Week Checkup** | Day 42 | Postpartum checkup & Pelvic Floor PT referral window. |

## Core User Workflows
1. **5-Input Onboarding:** Supports both expecting (`Not sure yet` planning mode showing Vaginal vs. C-section ranges side by side) and postpartum parents[span_51](start_span)[span_51](end_span).
2. **1-Click `.ics` Export:** Downloads all exact dates directly into Apple/Google Calendar[span_52](start_span)[span_52](end_span).
3. **Village Delegation Modal:** Pre-fills SMS/WhatsApp scripts with task, deadline, and required docs for a named support contact[span_53](start_span)[span_53](end_span).
4. **Phase 0 Support Village Hub:** Six care-team categories (Doula, IBCLC, Pelvic Floor PT/Therapist, Meal Train, Daycare/Nanny, Cleaner/Mother's Helper) with local-only status filters and vetting scripts[span_54](start_span)[span_54](end_span).
5. **3 AM Brain-Dump Triage:** Client-side keyword sorting splits unstructured worries into *Urgent Admin*, *Delegate*, and *Can Wait*[span_55](start_span)[span_55](end_span).

## End-to-End Postpartum Flowchart
```mermaid
flowchart TD
    START([Baby Is Born — Day 0]) --> D1{Delivery Type?}
    D1 -->|Vaginal Birth| H1["Baseline Recovery: 6 Wks (42 Days)"]
    D1 -->|C-Section| H2["Baseline Recovery: 8 Wks (56 Days)"]
    H1 --> P2["Days 4–14: File CA SDI (DE 2501)<br/>Hard Cutoff: Day 49"]
    H2 --> P2
    P2 --> D2{Health Insurance Type?}
    D2 -->|Employer Plan| INS1["HARD DEADLINE: Day 30"]
    D2 -->|Covered California| INS2["HARD DEADLINE: Day 60"]
    INS1 --> P3["SDI Ends: Day 42 / 56<br/>File CA PFL (DE 2501FP) +41 Days"]
    INS2 --> P3
