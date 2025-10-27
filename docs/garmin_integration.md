# Garmin Integration

Garmin connectivity enables TriSync to ingest real-world training data, evaluate compliance, and inform weekly adaptations.

## Authentication Flow
1. Athlete initiates connect from Settings → Integrations → Garmin.
2. Frontend redirects to Garmin OAuth 2.0 authorisation endpoint using client ID, redirect URI, and PKCE challenge.
3. Upon authorisation, Garmin redirects back with an authorization code.
4. Backend exchanges code for access + refresh tokens via Garmin Connect Activity API.
5. Tokens are encrypted and stored in the Garmin Integration Service (PostgreSQL) alongside athlete ID and expiry metadata.
6. Service subscribes to Garmin activity webhooks per athlete (`/user/activities`).

## Webhook Handling
- Garmin sends POST notifications when new activities are available.
- Verify signature using Garmin-provided secret before processing.
- Queue ingestion job with activity IDs to fetch detailed metrics via REST API.
- Respond 200 OK within SLA; heavy processing occurs asynchronously.

## Activity Fetch & Normalisation
For each activity:
- Retrieve summary and detail streams (distance, duration, pace, HR, zones, splits, intervals).
- Normalise units (metres, seconds) and map into TriSync’s canonical schema.
- Attach discipline via mapping table (e.g., `SWIMMING`, `RUNNING`, `STRENGTH_TRAINING`).
- Store raw payload for debugging/audit in S3 with encryption.

## Smart Matching Logic
1. Identify candidate planned workouts on the same day for the same discipline.
2. Score candidates based on:
   - Distance variance (% difference from planned distance).
   - Duration variance.
   - Pace deviation vs target interval pace.
   - HR zone time alignment (minutes per zone).
   - Interval structure similarity (number of intervals, rest durations).
3. Choose the best-scoring plan; if below confidence threshold, mark as unmatched for manual review.
4. Persist comparison metrics and status (`MATCHED`, `PARTIAL`, `UNMATCHED`).

## AI Feedback Loop
- Comparison metrics feed into the AI Orchestrator’s insight engine.
- Generate commentary (e.g., “Nailed aerobic endurance swim – pace within 3% of target”).
- Aggregate weekly stats for dashboard trends and adaptation triggers.

## Error Handling & Resilience
- Refresh tokens proactively when access tokens near expiry.
- Retry failed webhook fetches with exponential backoff.
- Alert on sustained failures (e.g., athlete revoked access, API limits exceeded).
- Provide UI prompts for athletes to reconnect when necessary.

## Security
- Store tokens encrypted using KMS-backed master key.
- Limit scopes to read-only activity access.
- Log access events without storing sensitive payloads in plaintext logs.

## Future Enhancements
- Extend to ingest training status metrics (HRV, Body Battery) for readiness scoring.
- Support backfill of historical activities upon initial connection.
- Allow athletes to toggle which disciplines sync to TriSync.
