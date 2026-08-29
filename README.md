# Fitness Tracker (Vibe Coded)

A mobile-first personal fitness tracker built incrementally through vibe coding.

## Project goal

Keep the daily workflow simple:

- Log strength exercises (sets, reps, weight)
- Log cardio/activity (duration and relevant parameters such as speed/incline)
- Record body-weight measurements
- Track historical exercise performance
- Show useful daily, weekly, and monthly metrics
- Calculate BMI, BMR, TDEE and activity-energy estimates using documented formulas
- Keep personal data local on the device
- Export/restore a JSON backup

## Architecture

```text
Mobile PWA
    |
    +--> UI
    |
    +--> Calculation Engine
    |       +--> BMI
    |       +--> BMR
    |       +--> TDEE
    |       +--> Activity Energy
    |       +--> Weight Trends
    |       +--> Workout Metrics
    |
    +--> IndexedDB
    |       +--> Profile
    |       +--> Weight History
    |       +--> Exercises
    |       +--> Workouts
    |       +--> Workout Sets
    |       +--> Cardio Activities
    |
    +--> Backup / Restore
            |
            +--> JSON file -> Google Drive
```

The UI must not contain calculation formulas directly. Calculations live in `src/calculations/` and are tested independently.

## Important data rules

- Historical measurements are never overwritten.
- Height is a profile value; edits create history.
- Weight is a dated measurement series; the current value is derived from the latest measurement.
- Workout data is stored at the smallest useful level (individual sets/activity records).
- Calculated metrics are derived from raw records rather than stored as the only source of truth.
- TDEE, NEAT and exercise-energy values are estimates and must be labelled as such.
- Medical/health-condition tracking is intentionally out of scope for V1.

## Calculation accuracy rule

Every calculated metric must have:

1. Formula
2. Inputs and units
3. Valid ranges / validation rules
4. Assumptions
5. Source/reference
6. Example calculation
7. Automated test cases

No formula is added to production code until its specification is reviewed.

## Current calculation references

- Mifflin-St Jeor REE equation: Mifflin et al., 1990, PubMed PMID 2305711.
- Adult BMI: CDC adult BMI formula/categories.
- Activity METs: 2024 Compendium of Physical Activities.
- TDEE/NEAT: treated as estimates; the implementation will document its assumptions rather than presenting them as measured values.

## Privacy

Personal workout/body data should not be committed to GitHub. Keep real data in the device database and use the app's JSON export for backup.

## Development workflow

1. Define requirement
2. Define data model
3. Define calculation specification
4. Add tests
5. Implement
6. Test on phone
7. Commit to Git
8. Iterate

## Out of scope for V1

- Food/macros
- Social features
- Medical-condition tracking
- Wearable integrations
- Multi-user accounts
- Cloud database/sync
