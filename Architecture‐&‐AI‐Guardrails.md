# Architecture & AI Guardrails

High-trust domains break when teams put an unverified chat interface over messy rules[span_30](start_span)[span_30](end_span). NoraNest applies three engineering and governance habits[span_31](start_span)[span_31](end_span):

1. **Code Does the Math, Never the Model**[span_32](start_span)[span_32](end_span)
   - All deadline calculations run deterministically in JavaScript/TypeScript against a structured `STATE_RULES` config object[span_33](start_span)[span_33](end_span).
   - Zero LLM calls are used for date arithmetic, eliminating hallucinated filing deadlines[span_34](start_span)[span_34](end_span)[span_35](start_span)[span_35](end_span).
2. **Trace Every Rule to a Live Official Source**[span_36](start_span)[span_36](end_span)
   - Every deadline displays a `Verified 2026 Rule` badge anchored directly to California EDD (SDI/PFL) and Covered California rules[span_37](start_span)[span_37](end_span).
3. **Human-in-the-Loop & Low-Friction Exit**[span_38](start_span)[span_38](end_span)[span_39](start_span)[span_39](end_span)
   - Rather than trapping tired users in a daily-active-use chat loop, NoraNest exports directly to Apple/Google Calendar (`.ics`) and generates copyable SMS/WhatsApp delegation drafts that the user reviews and sends[span_40](start_span)[span_40](end_span)[span_41](start_span)[span_41](end_span).
4. **Zero-Storage Privacy**
   - Core planning and client-side triage (`3 AM Brain-Dump`) execute locally in the browser—no account, no login, and zero third-party data monetization[span_42](start_span)[span_42](end_span).

## Multi-State Config Pattern (Conceptual)
```ts
const STATE_RULES = {
  CA: {
    status: "active",
    vaginal_sdi_weeks: 6,
    csection_sdi_weeks: 8,
    sdi_filing_deadline_days: 49,
    pfl_filing_deadline_days: 41,
    insurance_window_employer_days: 30,
    insurance_window_marketplace_days: 60,
    max_weekly_benefit_2026: 1765,
  },
  // NY, WA, TX configured as "coming_soon"
};
