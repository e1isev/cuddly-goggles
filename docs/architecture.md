# System Architecture

TriSync orchestrates an adaptive multi-sport training experience across several cooperating services and clients. The proposed architecture follows a modular, service-oriented approach centred around three core domains: **planning**, **execution**, and **reflection**.

## High-Level Overview
- **Web Client (Next.js / React)** – Hosts the athlete dashboard, onboarding questionnaire, planner, workout log, and review pages. Integrates with component library documented in `ui_components.md` and communicates with backend services via GraphQL/REST.
- **API Gateway** – A single entry point for the web client and future mobile apps. Provides authentication, request validation, rate limiting, and routing to downstream services.
- **Athlete Service** – Manages user profiles, onboarding questionnaire responses, equipment inventory, injury history, time availability, and preference metadata. Emits events when profiles change.
- **Programme Service** – Owns workout templates, weekly schedules, and the logic to map AI-generated prescriptions into the calendar. Supports CRUD for manual coach overrides.
- **Workout Service** – Stores detailed workout sessions, logs, RPE, and attachments. Receives Garmin activity data and reconciles actual vs prescribed metrics.
- **AI Orchestrator** – Wraps OpenAI calls, prompt templates, and adaptation workflows. Consumes athlete profile, completion data, Garmin insights, and knowledge base content to generate or adjust training plans.
- **Garmin Integration Service** – Handles OAuth token exchange, webhook subscription verification, activity ingestion, and smart matching. Persists tokens encrypted at rest and refreshes automatically.
- **Content Service** – Serves exercise and drill library assets, including descriptions, media, and cues. Supports tagging by discipline, equipment, focus area, and difficulty.
- **Analytics & Events Bus** – Kafka or SNS/SQS used to emit workout completion events, AI adaptation requests, and Garmin ingestion events, enabling asynchronous processing and historical analysis.
- **Data Warehouse** – Aggregates longitudinal training metrics for dashboards and AI training signals.

## Data Flow
1. Athlete completes onboarding questionnaire on the web client.
2. Responses create/update records in the Athlete Service and trigger an `athlete.profile.updated` event.
3. AI Orchestrator consumes the event, calls OpenAI with context from athlete profile, drill library, and available time, generating a week of swim/run/strength sessions.
4. Programme Service receives the plan, stores it, and populates the weekly calendar.
5. Athlete connects Garmin via the integration service; webhook notifications push completed activities into Workout Service.
6. Smart matching compares prescribed workouts with Garmin data (distance, pace, HR zones, splits) and logs discrepancies.
7. Weekly, the AI Orchestrator compiles completion metrics and Garmin comparisons, then updates the following week’s plan and pushes feedback summaries to the Progress Dashboard.

## Deployment Topology
- **Frontend**: Deployed to Vercel or Netlify for fast iteration and built-in CI/CD.
- **Backend Services**: Containerised (Docker) and orchestrated via Kubernetes (EKS/GKE) or serverless functions for smaller workloads.
- **Database**: PostgreSQL for transactional data (athletes, workouts, programmes). Redis for caching plan data and AI session state.
- **File Storage**: S3 bucket for media assets (exercise videos, drill diagrams).
- **Secrets**: Managed with AWS Secrets Manager or HashiCorp Vault. `OPENAI_API_KEY` and Garmin tokens are never stored in plaintext.
- **Observability**: Centralised logging (CloudWatch/ELK), metrics (Prometheus + Grafana), and tracing (AWS X-Ray/OpenTelemetry).

## Security Considerations
- Enforce OAuth 2.0 with PKCE for frontend authentication.
- Encrypt athlete PII at rest and in transit; apply field-level encryption for sensitive metrics (injury notes).
- Rotate Garmin refresh tokens and revoke access on disconnect.
- Store OpenAI request/response payload hashes for auditing without retaining sensitive content.
- Apply RBAC for internal services (e.g., coaches vs athletes vs support).

## Scaling & Future-Proofing
- Event-driven architecture enables swapping AI providers or adding new data sources (e.g., Strava, TrainingPeaks).
- Programme Service supports multi-sport expansions by allowing new activity types with discipline-specific parameters.
- Content Service can integrate CMS tooling for copywriters/physios to manage exercise libraries without developer intervention.

Refer to the complementary documents for API specs, AI prompt structures, and UI flows.
