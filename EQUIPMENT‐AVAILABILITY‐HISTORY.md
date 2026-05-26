# Equipment Availability History — Data Contract

## Purpose

Time-series snapshot of per-equipment-type availability, used by routine recommendation features (e.g., "what's the best time to use the Power rack?"). Snapshots are taken every 30 minutes by an internal pg_cron job.

## Schema

### Table: `equipment_availability_history`

| Column | Type | Notes |
|---|---|---|
| `id` | bigint | Primary key |
| `gym_id` | uuid | References `gyms(id)` |
| `equipment_name` | text | Equipment type name (matches `gym_equipment.name`) |
| `category` | text | Equipment category (e.g. "Power Rack", "Cardio") |
| `available_count` | int | Currently free units at sample time (≥ 0) |
| `total_count` | int | Total units of this type at the gym (> 0) |
| `sampled_at` | timestamptz | When the snapshot was taken |
| `created_at` | timestamptz | When the row was inserted (usually equals `sampled_at`) |

### Granularity

Per equipment **type**, not per individual unit. A row represents the aggregate state of all units of one equipment type. Example: Power rack with `quantity = 9` produces one row per snapshot with `total_count = 9`.

### Indexes

- `idx_equipment_availability_sampled_at` — `(sampled_at DESC)`. For time-range queries.
- `idx_equipment_availability_name_sampled` — `(equipment_name, sampled_at DESC)`. For per-equipment history queries.

### Row Level Security

- **SELECT**: open to all authenticated users (recommendation features run client-side).
- **INSERT / UPDATE / DELETE**: no policies — writes happen only through `snapshot_equipment_availability()` (SECURITY DEFINER) or via service role.

## Sampling

| Item | Value |
|---|---|
| Frequency | Every 30 minutes |
| Schedule | `11,41 * * * *` (UTC) |
| Mechanism | `pg_cron` calling `snapshot_equipment_availability()` |
| Rows per snapshot | ~46 (one per equipment type) |
| Expected rows / day | ~2,200 |
| Expected rows / month | ~66,000 |

### Important Caveat

`available_count` reflects usage by **SlugGym app users only**, not gym-wide occupancy. The count is updated by the trigger on `workout_exercises` whenever an app user starts/ends an exercise. For total gym headcount, use `gym_headcount_history`.

## Common Queries

### Popular Times — Average usage by day-of-week and hour

```sql
SELECT 
  EXTRACT(DOW FROM sampled_at) AS day_of_week,
  EXTRACT(HOUR FROM sampled_at) AS hour,
  AVG(total_count - available_count) AS avg_in_use,
  AVG(total_count) AS avg_total
FROM equipment_availability_history
WHERE equipment_name = 'Power rack (squat rack)'
  AND sampled_at > NOW() - INTERVAL '4 weeks'
GROUP BY day_of_week, hour
ORDER BY day_of_week, hour;
```

### Optimal-time recommendation — Find quietest hours for a piece of equipment today

```sql
SELECT 
  EXTRACT(HOUR FROM sampled_at) AS hour,
  AVG(available_count::float / total_count) AS avg_availability_ratio
FROM equipment_availability_history
WHERE equipment_name = 'Power rack (squat rack)'
  AND EXTRACT(DOW FROM sampled_at) = EXTRACT(DOW FROM NOW())
GROUP BY hour
ORDER BY avg_availability_ratio DESC
LIMIT 3;
```

### Current vs. typical usage — Detect anomalies

```sql
WITH typical AS (
  SELECT 
    equipment_name,
    AVG(total_count - available_count) AS typical_in_use
  FROM equipment_availability_history
  WHERE EXTRACT(DOW FROM sampled_at) = EXTRACT(DOW FROM NOW())
    AND EXTRACT(HOUR FROM sampled_at) = EXTRACT(HOUR FROM NOW())
  GROUP BY equipment_name
),
current AS (
  SELECT name AS equipment_name, total_count - available_count AS current_in_use
  FROM gym_equipment
)
SELECT t.equipment_name, t.typical_in_use, c.current_in_use,
       (c.current_in_use - t.typical_in_use) AS busier_than_usual
FROM typical t
JOIN current c USING (equipment_name)
ORDER BY busier_than_usual ASC;  -- quietest-than-usual first
```

## TypeScript Interface

```typescript
export interface EquipmentAvailabilitySnapshot {
  id: number;
  gym_id: string;
  equipment_name: string;
  category: string;
  available_count: number;
  total_count: number;
  sampled_at: string;   // ISO 8601 timestamp
  created_at: string;
}
```

## Retention

Unlimited for now. The expected ~66K rows/month is well within Supabase free-tier disk limits for a one-semester project. A retention policy (e.g., drop rows older than 6 months) can be added later via pg_cron if disk usage grows.

## Migration

`backend/supabase/migrations/20260523000000_create_equipment_availability_history.sql`

## Open Questions

- Optimal recommendation algorithm and required additional indexes — to be determined when the recommendation feature is implemented.
- Whether to snapshot more frequently (15 min) for finer-grained patterns — current 30-min interval is a compromise between data volume and pattern fidelity.
- Multi-gym support — schema already supports it via `gym_id`, but no UI/logic in place yet.
