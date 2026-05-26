# Routines — Data Contract

## Purpose

Saved workout templates that group related workouts for reuse and personalized recommendations. A routine is a "label" — its actual content (exercises, sets, weights, reps) lives in the most recent linked workout.

## Design Philosophy: Single Source of Truth

Routine content is **not duplicated**. The most recent completed workout for a given routine_id IS the current definition of that routine. This means:

- The latest weights and reps automatically reflect actual usage — no triggers, no syncing.
- Routine "history" is naturally the workout history.
- A new routine starts empty until the first workout is logged.

## Schema

### Table: `routines`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid | Primary key |
| `user_id` | uuid | References `auth.users(id)`, cascade on delete |
| `name` | text | User-provided name, unique per user |
| `target_muscles` | text[] | Same convention as `workouts.target_muscles` |
| `created_at` | timestamptz | When the routine was created |

**Constraints:**
- `UNIQUE (user_id, name)` — a user cannot have two routines with the same name

### Change to `workouts`

```sql
ALTER TABLE workouts
  ADD COLUMN routine_id uuid REFERENCES routines(id) ON DELETE SET NULL;
```

- Nullable on purpose — deleting a routine preserves workout history.
- UX convention: all new workouts start from a routine (routine-first flow).
- Recommendation queries filter `WHERE routine_id IS NOT NULL`.

### Indexes

- `idx_routines_user_id` on `routines(user_id)`
- `idx_workouts_routine_id` on `workouts(routine_id) WHERE routine_id IS NOT NULL` (partial)

### Row Level Security

- **`routines`**: users can SELECT/INSERT/UPDATE/DELETE their own rows only (`auth.uid() = user_id`).
- **Workout access**: existing `workouts` RLS policies apply unchanged. No additional policy needed for `routine_id`.

## UX Flow

### Routine-first workout start

```
Workout tab
  → List of user's routines + [+ New routine]
  → Tap routine → [Edit] or [Start workout]
  → Start workout
    → Create new workouts row with routine_id set
    → If a prior completed workout exists for this routine,
      copy its workout_exercises and exercise_sets into the new
      workout (as the starting template)
    → User adjusts/completes sets, ends workout
```

### First-time routine

A newly created routine has no completed workouts yet, so starting it produces an empty workout. The user adds exercises and sets manually for the first session. Subsequent starts automatically populate from the previous session.

## Common Queries

### List user's routines with last-used timestamp

```sql
SELECT r.id, r.name, r.target_muscles, MAX(w.ended_at) AS last_used_at
FROM routines r
LEFT JOIN workouts w 
  ON w.routine_id = r.id AND w.ended_at IS NOT NULL
WHERE r.user_id = auth.uid()
GROUP BY r.id
ORDER BY last_used_at DESC NULLS LAST;
```

### Get current routine content (most recent completed workout)

```sql
WITH latest AS (
  SELECT id FROM workouts
  WHERE routine_id = $1 AND ended_at IS NOT NULL
  ORDER BY ended_at DESC
  LIMIT 1
)
SELECT we.id, we.exercise_id, we.equipment_id, we.order_index,
       es.set_number, es.weight, es.reps
FROM workout_exercises we
JOIN exercise_sets es ON es.workout_exercise_id = we.id
WHERE we.workout_id = (SELECT id FROM latest)
ORDER BY we.order_index, es.set_number;
```

### Estimated duration (rolling average of last 5 completed workouts)

```sql
SELECT AVG(EXTRACT(EPOCH FROM (ended_at - started_at)) / 60)::int AS avg_duration_min
FROM (
  SELECT started_at, ended_at FROM workouts
  WHERE routine_id = $1 AND ended_at IS NOT NULL
  ORDER BY ended_at DESC
  LIMIT 5
) recent;
```

If no rows return, frontend defaults to 60 minutes.

### Routines available for recommendation (has at least one completed workout)

```sql
SELECT r.id, r.name
FROM routines r
WHERE r.user_id = auth.uid()
  AND EXISTS (
    SELECT 1 FROM workouts w
    WHERE w.routine_id = r.id AND w.ended_at IS NOT NULL
  );
```

## TypeScript Interface

```typescript
export interface Routine {
  id: string;                    // uuid
  user_id: string;
  name: string;
  target_muscles: string[];
  created_at: string;            // ISO 8601
}

// For frontend display, joined with workout data:
export interface RoutineWithSummary extends Routine {
  last_used_at: string | null;
  estimated_duration_min: number;  // computed; defaults to 60
  has_history: boolean;            // false → first-time, no recommendation possible
}
```

## Recommendation Inputs (US-4.2)

The recommendation feature ("when is the best time to do this routine?") consumes:

1. The most recent completed workout for the routine (via the query above) → list of `equipment_id` values used.
2. `equipment_availability_history` filtered to those equipment names → usage patterns by day-of-week and hour.
3. `estimated_duration_min` for the routine → recommendation considers a time window of that length.

The specific algorithm (which equipment to prioritize, how to aggregate availability, output format) is being determined by the recommendation team. This schema provides the inputs they need.

## Out of Scope

- Pre-built routine templates (e.g., "Push/Pull/Legs starter pack") — separate ticket.
- Routine sharing between users — separate ticket.
- Routine archiving (soft delete) — separate ticket.

## Migration

`backend/supabase/migrations/20260525000000_create_routines.sql`
