# Data Models

Below are the primary relational entities supporting the TriSync platform. PostgreSQL is the recommended datastore for transactional consistency.

## Athletes
| Column | Type | Notes |
| --- | --- | --- |
| id | UUID (PK) | |
| user_id | UUID | Foreign key to authentication service |
| first_name | text | |
| last_name | text | |
| email | citext | Unique |
| dob | date | Optional |
| timezone | text | |
| training_goal | text | E.g., "70.3 PR" |
| training_phase | text | Base / Build / Peak / Taper |
| created_at | timestamptz | |
| updated_at | timestamptz | |

## OnboardingResponses
| Column | Type | Notes |
| --- | --- | --- |
| id | UUID (PK) | |
| athlete_id | UUID | FK → Athletes |
| question_key | text | Enum (`fitness_level`, `equipment`, `time_availability`, `injury_history`, etc.) |
| response | jsonb | Stores structured answers |
| created_at | timestamptz | |

## Equipment
| Column | Type | Notes |
| --- | --- | --- |
| id | UUID (PK) | |
| athlete_id | UUID | FK → Athletes |
| name | text | E.g., "Pull buoy", "Treadmill" |
| category | text | `SWIM`, `RUN`, `STRENGTH` |
| available | boolean | |
| notes | text | Optional |

## Programmes
| Column | Type | Notes |
| --- | --- | --- |
| id | UUID (PK) | |
| athlete_id | UUID | FK → Athletes |
| week_start | date | Monday start |
| status | text | `PLANNED`, `PUBLISHED`, `LOCKED` |
| generated_by | text | `AI`, `COACH`, `TEMPLATE` |
| created_at | timestamptz | |
| updated_at | timestamptz | |

## Sessions
| Column | Type | Notes |
| --- | --- | --- |
| id | UUID (PK) | |
| programme_id | UUID | FK → Programmes |
| session_date | date | |
| discipline | text | `SWIM`, `RUN`, `STRENGTH` |
| title | text | |
| focus | text | Aerobic endurance, speed, technique |
| planned_duration_min | integer | |
| planned_distance_m | integer | Nullable for strength |
| intensity_target | jsonb | Zone/pace/weight targets |
| structure | jsonb | Interval/set breakdown |
| notes | text | |
| colour | text | Blue/Green/Orange |

## WorkoutLogs
| Column | Type | Notes |
| --- | --- | --- |
| id | UUID (PK) | |
| session_id | UUID | FK → Sessions |
| source | text | `MANUAL`, `GARMIN` |
| actual_duration_sec | integer | |
| actual_distance_m | integer | |
| perceived_effort | integer | 1-10 RPE |
| comments | text | Athlete notes |
| created_at | timestamptz | |

## LogDetails
| Column | Type | Notes |
| --- | --- | --- |
| id | UUID (PK) | |
| workout_log_id | UUID | FK → WorkoutLogs |
| type | text | `SET`, `INTERVAL`, `SPLIT` |
| sequence | integer | Order within workout |
| metrics | jsonb | Reps/weight/pace/rest |

## GarminTokens
| Column | Type | Notes |
| --- | --- | --- |
| id | UUID (PK) | |
| athlete_id | UUID | FK → Athletes |
| access_token | text | Encrypted |
| refresh_token | text | Encrypted |
| expires_at | timestamptz | Access token expiry |
| scope | text | |
| created_at | timestamptz | |
| updated_at | timestamptz | |

## Comparisons
| Column | Type | Notes |
| --- | --- | --- |
| id | UUID (PK) | |
| session_id | UUID | FK → Sessions |
| workout_log_id | UUID | FK → WorkoutLogs |
| distance_variance_pct | numeric | |
| pace_variance_pct | numeric | |
| hr_zone_alignment | jsonb | Minutes per zone |
| split_consistency | numeric | |
| status | text | `MATCHED`, `PARTIAL`, `UNMATCHED` |
| generated_at | timestamptz | |

## Insights
| Column | Type | Notes |
| --- | --- | --- |
| id | UUID (PK) | |
| athlete_id | UUID | FK → Athletes |
| programme_id | UUID | FK → Programmes |
| summary | text | AI-generated takeaway |
| detail | jsonb | Structured feedback |
| created_at | timestamptz | |
| acknowledged_at | timestamptz | Nullable |

These models provide a foundation for the adaptive workflows detailed in the architecture and AI documents. Extend as necessary for future integrations (e.g., Strava, nutrition tracking).
