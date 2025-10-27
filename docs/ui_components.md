# UI Components & Experience

The TriSync interface blends a fitness-focused aesthetic with clarity and accountability. Blue is reserved for swim, green for run, and orange for strength. Greyscale neutrals anchor typography, and accent gradients are applied sparingly.

## Design Foundations
- **Typography**: Primary – Inter; Secondary – Roboto Mono for metric highlights.
- **Colour Palette**:
  - Swim Blue `#1D8CF8`
  - Run Green `#2ECC71`
  - Strength Orange `#FF8C42`
  - Slate `#1F2933` for headers
  - Mist `#F5F7FA` for backgrounds
- **Spacing**: 8px grid; key components snap to 16px increments.
- **Iconography**: Outline icons for navigation; discipline icons filled with respective colours.
- **Cards**: Rounded 12px corners, subtle shadow `0 4px 12px rgba(0,0,0,0.08)`.

## Layout
- **Global Nav**: Left-side vertical rail with icons/labels for Planner, Logging, Progress, Library, Settings.
- **Top Bar**: Displays current week selector, notifications, Garmin status pill, and athlete avatar.
- **Content Area**: Utilises responsive grid (1-2 columns) adapting to viewport width; collapses nav on mobile.

## Page Blueprints
### 1. Onboarding Wizard
- Multi-step form capturing fitness level, goals, equipment, time availability, injury history.
- Progress indicator top centre; CTA buttons use discipline-neutral gradient.
- Summary step allows final confirmation before submission.

### 2. Weekly Planner
- Calendar grid Monday–Sunday; each cell contains session cards.
- Card structure: discipline icon, title, duration/distance, primary focus, CTA to view details.
- Drag-and-drop reordering supported for manual adjustments.
- Colour-coded stripes across top edge indicate discipline.

### 3. Workout Detail & Logging
- Split view: left shows prescribed structure; right captures actual metrics.
- Strength logging: dynamic table for sets/reps/weight with quick-add buttons.
- Swim/run logging: distance, pace, intervals, perceived effort slider.
- Garmin status banner indicates if an automatic activity is pending review.

### 4. Progress Dashboard
- Weekly completion ring segmented by discipline colours.
- Trend charts for volume, pace, HR zones; tooltips reveal exact values.
- AI Insights panel summarises successes and adjustments.

### 5. Exercise & Drill Library
- Filter chips by discipline, equipment, focus, difficulty.
- Card layout with thumbnail, name, focus tags, key cues.
- Detail drawer slides in with media player, step-by-step instructions, and coaching cues.

## Component Inventory
- **DisciplineBadge** – Small pill with icon + colour.
- **SessionCard** – Used across planner and dashboard; supports status indicators (planned, completed, missed).
- **MetricChip** – Displays numeric metrics (e.g., “2.4 km”, “RPE 7”).
- **RPESelector** – Horizontal slider with labelled anchors 1–10.
- **ComparisonTable** – Side-by-side view for Prescribed vs Actual metrics.
- **InsightCallout** – Card with AI-generated commentary and optional action button.
- **GarminConnectButton** – OAuth launch button with Garmin brand guidelines.

## Interaction Notes
- Hover states lift cards +4px with intensified shadow.
- Planner drag handles appear on hover for desktop; long-press to drag on mobile.
- Toast notifications confirm successful logs or sync events.

## Accessibility
- Contrast ratios ≥ 4.5:1 for text.
- Keyboard navigable forms and calendar.
- Provide textual descriptions for exercise media and AI insights.

## Future UI Enhancements
- Add coach messaging sidebar for premium tiers.
- Support dark mode with adjusted discipline hues.
- Integrate readiness score widget once physiological metrics are ingested.
