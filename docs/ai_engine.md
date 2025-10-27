# AI Engine & Adaptation Logic

The AI Orchestrator is responsible for translating athlete data into actionable training plans and delivering weekly adjustments. It consists of prompt templates, retrieval layers, and evaluation routines that close the loop between prescribed and completed work.

## Components
- **Profile Aggregator** – Consolidates questionnaire responses, equipment availability, time budget, injury flags, and historical performance metrics into a structured athlete profile payload.
- **Content Retriever** – Pulls relevant drills/exercises from the Content Service using embeddings (discipline, focus area, difficulty, equipment).
- **Prompt Builder** – Constructs domain-specific prompts for swim, run, and strength sessions. Includes context on athlete goals, current training phase, fatigue markers, and time availability. Ensures colour coding and naming conventions are consistent.
- **Generation Pipeline** – Calls OpenAI with temperature and frequency penalties tuned per discipline. Outputs structured JSON representing weekly plans with metadata (session type, duration, intensity targets, focus notes).
- **Validation Layer** – Schema-validates AI output, enforces guardrails (max volume ramp rate, intensity distribution), and falls back to template plans if constraints fail.
- **Adaptation Scheduler** – Triggered weekly (and on-demand) to re-run generation with updated data: completion rates, Garmin comparisons, RPE trends, and coach feedback.
- **Insight Engine** – Summarises notable findings (e.g., “Run intervals executed 10% slower than target – consider adjusting pace or rest”) using completion analytics and Garmin data. Stores insights for the Progress Dashboard.

## Prompt Outline
1. **System Prompt** – Defines the role (“expert triathlon coach”), enumerates guardrails (max ramp, taper logic), and specifies output schema.
2. **Athlete Context** – Age, training age, disciplines, goals, available days/times, equipment, injury considerations, recent compliance.
3. **Knowledge Inserts** – Summaries of relevant drills/exercises, intensity guidelines, and pacing heuristics pulled from the Content Service.
4. **Plan Constraints** – Weekly volume caps, target frequency per discipline, rest day requirements, zone distribution targets.
5. **Output Schema** – JSON with `week_start`, `sessions[]`, each with `id`, `discipline`, `focus`, `duration`, `intensity`, `structure` (intervals/sets), `equipment`, and `notes`.

## Adaptation Signals
- **Completion Rate** – Percentage of planned sessions completed; used to adjust overall volume.
- **Variance Metrics** – Distance, pace, HR zone deviations between prescribed and actual from Garmin smart matching.
- **RPE Trends** – Persistent high RPE at moderate loads triggers volume reduction or additional recovery.
- **Injury Flags** – Reopen onboarding items to confirm readiness before reintroducing stressors.
- **Performance PRs** – Recognise improvements and suggest progressive overload where appropriate.

## Weekly Cadence
1. Pull prior week’s plan and actuals.
2. Generate summary of discrepancies and athlete notes.
3. Call OpenAI with summary + constraints to produce next week’s plan.
4. Write plan to Programme Service and log insights to Progress Dashboard.
5. Notify athlete via email/in-app message.

## Data Privacy
- Send only necessary context to OpenAI; redact personal identifiers.
- Persist prompts/responses with token hashes and timestamps for reproducibility.

## Future Enhancements
- Incorporate HRV and sleep metrics to dynamically adjust intensity.
- Support coach-in-the-loop editing via human review queue before publishing plans.
- Implement reinforcement loop by collecting explicit athlete satisfaction feedback after each week.
