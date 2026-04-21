This is the document of our RULES on "exercise to equipment mapping"

# Exercise–Equipment Mapping Rules

This document describes the rules used to map exercises in the `exercises` table to equipment in the `gym-equipment` table, producing the `exercise_equipment` mapping table.

The source exercise data is derived from the [Free Exercise DB](https://github.com/yuhonas/free-exercise-db) (MIT licensed), filtered and extended for the UCSC fitness facility.

---

## 1. Overview

Each exercise is linked to one or more equipment entries via the `exercise_equipment` table, with two key attributes:

| Column | Meaning |
|---|---|
| `priority` | `1` = primary (recommended) equipment, `2` = alternative |
| `is_optional` | `true` if the equipment can be used but is not required for this exercise |

Examples of each combination:

| Exercise | Equipment | Priority | Optional | Meaning |
|---|---|---|---|---|
| Barbell Bench Press | Flat bench rack | 1 | false | Primary, required |
| Barbell Bench Press | Smith machine | 2 | false | Alternative, required |
| Dumbbell Bicep Curl | Incline bench | 1 | true | Can use bench for support, but not required |
| Barbell Squat | Power rack | 1 | false | Primary station for this exercise |

---

## 2. Filtering — Exercises Excluded from SlugGym

The following categories of exercises are **excluded** because the required equipment is not present at UCSC, or the exercise is unsafe in a crowded gym.

### 2.1 Excluded by Category
| Category | Reason |
|---|---|
| `olympic weightlifting` | No dedicated Olympic lifting platform at UCSC |
| `strongman` | No strongman equipment (yokes, atlas stones, etc.) |

### 2.2 Excluded by Name Pattern
Exercises with these keywords in their name are excluded:

- `sled`, `yoke`, `tire flip`, `farmer's walk`, `sandbag`, `sledgehammer`, `car deadlift`, `atlas stone`, `conan's wheel`, `circus bell`, `crucifix`
- `suspend`, `TRX` (suspension training equipment not confirmed present)
- `axle deadlift`, `chain ` (specialty bars not present)
- `bicycling` (non-stationary), `skating` (outdoor cardio not applicable)

### 2.3 Replaced with Equipment-Specific Versions
The following Fleek exercises are removed and replaced with new, UCSC-specific exercises:

| Removed | Replaced With |
|---|---|
| Leg Press | Seated Leg Press + Linear Leg Press (mapped to different machines) |
| Narrow Stance Leg Press | (covered by above) |

---

## 3. Custom Exercises Added

To ensure every UCSC-specific machine has at least one exercise mapped to it, 8 custom exercises were created. These have no `external_id` (NULL) and no images.

| Exercise | Mapped Equipment | Category |
|---|---|---|
| Machine Lateral Raise | Lateral raise machine | strength |
| Seated Leg Press | Seated leg press | strength |
| Linear Leg Press | Linear leg press machine | strength |
| Adaptive Motion Training | Adaptive motion trainer | cardio |
| Spin Cycling | Spin bike | cardio |
| Upper Body Ergometer | Krank cycle | cardio |
| Machine Hip Extension | Hip & glute machine | strength |
| Machine Hip Thrust | Glute drive machine | strength |

---

## 4. Mapping Rules by Equipment Category

### 4.1 Cable (`equipment_required = 'cable'`)

At UCSC, all functional cable stations are consolidated into a single equipment entry called **Cable** (quantity 11). The **Seated cable row machine** is separate.

| Exercise Name Pattern | Primary | Secondary |
|---|---|---|
| Contains "seated" + "row" | Seated cable row machine | Cable |
| Contains "lat pulldown" | Lat pulldown machine | Cable |
| Contains "pulldown" (not straight-arm, rope, tricep, or push) | Fixed pulldown machine, Fixed pulldown | Cable |
| All other cable exercises | Cable | — |

### 4.2 Barbell (`equipment_required = 'barbell'` or `'e-z curl bar'`)

Bench press variants are mapped to their specific benches, and compound lifts go to the Power rack.

| Exercise Pattern | Primary | Secondary |
|---|---|---|
| Flat bench press | Flat bench rack | Smith machine, Power rack |
| Incline/Decline bench press | Incline bench | Smith machine |
| Squat, deadlift, good morning, hip thrust | Power rack | Smith machine (for squats) |
| Overhead/military press, push press | Power rack | Smith machine |
| Row | Power rack | — |
| Curl, wrist | Incline bench (optional) | — |
| Lying, skull, french press, pullover | Flat bench rack | Incline bench |
| Shrug, upright, clean, snatch, jerk | Power rack | — |
| Landmine | Landmine | — |
| Calf raise | Standing calf raise (optional) | — |
| Everything else | Power rack | — |

### 4.3 Dumbbell (`equipment_required = 'dumbbell'`)

Dumbbells themselves are not tracked as equipment (too many, not a bottleneck). Instead, dumbbell exercises are mapped to a **bench** — either required (for pressing) or optional (for curls, raises, etc. where users often use the bench for space).

| Exercise Pattern | Primary | Optional? |
|---|---|---|
| Lying, bench press, fly, chest press, pullover, skull | Incline bench / Flat bench rack | No |
| One-arm row | Incline bench | No |
| Incline or Decline variant | Incline bench | No |
| Other bench-required patterns (seated, triceps extension, etc.) | Incline bench | No |
| One-arm variants (standing) | Incline bench | Yes |
| All other dumbbell exercises (curl, raise, shrug, standing press, squat, lunge) | Incline bench | **Yes** |

**Important**: The UI should prompt the user "Are you using a bench?" for optional cases. The session is only recorded against the bench if the user confirms.

### 4.4 Machine (`equipment_required = 'machine'`)

Machine exercises are mapped using specific name patterns. The full list:

| Name Pattern | Equipment |
|---|---|
| ab crunch, ab roller | Abdominal crunch machine |
| bicep curl machine, machine curl, preacher curl | Biceps curl machine |
| machine bench press, leverage chest/decline/incline press | Chest press machine |
| leg extension | Leg extension machine |
| lying/seated/standing leg curl | Leg curl machine |
| hack squat, narrow stance hack | Hack squat machine |
| calf press on leg press | Seated leg press |
| dip machine | Assisted pull-up machine |
| reverse machine fly, butterfly | Pectoral fly machine |
| machine shoulder, leverage shoulder press | Shoulder press machine |
| machine triceps extension | Triceps extension machine |
| thigh abductor | Hip abduction machine |
| thigh adductor | Hip adduction machine |
| leverage high/iso row, lying t-bar row | Row machine |
| leverage/machine shrug | Shoulder press machine (P2) |
| leverage deadlift | Power rack |
| glute ham raise, reverse hyperextension | Glute ham / reverse hyper combo |
| seated calf raise | Seated calf raise machine |
| standing calf raise, calf press | Standing calf raise |
| elliptical | Elliptical trainer |
| recumbent bike | Recumbent cycle |
| stairmaster, step mill | Stair climber |
| rowing stationary | Rowing machine |
| running/jogging/walking treadmill | Running machine |
| bicycling stationary | Upright bike |
| Smith machine variants | Smith machine |

Smith machine exercises additionally get a secondary mapping to the equivalent free-weight station:
- Smith bench press variants → Incline bench or Flat bench rack (P2)
- Smith squat/deadlift/clean → Power rack (P2)

### 4.5 Body Only (`equipment_required = 'body only'`)

Bodyweight exercises typically use either the **Power tower** (for pulling/dipping) or the **Yoga Mat Space**.

| Pattern | Primary | Secondary |
|---|---|---|
| Pull-up, chin-up, dip | Power tower | Assisted pull-up machine |
| Hyperextension, back extension | Back extension bench | Back extension machine |
| Sit-up, crunch | Decline situp board (optional), Yoga Mat Space | — |
| Hanging leg raise | Power tower | — |
| Push-up | Yoga Mat Space | Power tower (optional) |
| Everything else | Yoga Mat Space | — |

### 4.6 Stretching

All stretching exercises → **Yoga Mat Space**.

### 4.7 Plyometrics

| Pattern | Equipment |
|---|---|
| Box jump, box skip, depth jump, anything with "box " | Plyometric box |
| Everything else | Yoga Mat Space |

### 4.8 Other Equipment Types

All of these are treated as using shared open space:

| `equipment_required` | Mapped To |
|---|---|
| `bands` | Yoga Mat Space |
| `kettlebells` | Yoga Mat Space |
| `exercise ball` | Yoga Mat Space |
| `foam roll` | Yoga Mat Space |
| `medicine ball` | Yoga Mat Space |

### 4.9 `other` Category (Fleek Catch-all)

| Pattern | Equipment |
|---|---|
| Pull-up, chin-up, weighted pull, dip variants | Power tower (P1), Assisted pull-up machine (P2) |
| Trap bar deadlift | Power rack |
| Calf raise, donkey calf | Standing calf raise |
| Weighted squat | Power rack |
| Weighted sit-ups | Decline situp board (optional), Yoga Mat Space |
| Hyperextension, back extension | Back extension bench (P1), Back extension machine (P2) |
| Muscle up, chin variants | Power tower, Assisted pull-up machine |
| Parallel bar exercises | Power tower |
| Everything else (plate exercises, rope climb, band curl, bodyweight row, etc.) | Yoga Mat Space |

### 4.10 No Equipment Specified (`NULL`)

| Pattern | Equipment |
|---|---|
| Pull-up, chin-up variants | Power tower |
| Running, walking | Running machine (optional) |
| Everything else | Yoga Mat Space |

---

## 5. Equipment Without Coverage

Every equipment entry in the `gym-equipment` table now has at least one exercise mapped to it. See the mapping coverage report for exact counts.

---

## 6. Key Design Decisions

### 6.1 Dumbbells Are Not Tracked as Equipment
Dumbbells exist at UCSC but are not represented in `gym-equipment`. Rationale:
- Dumbbells have very high quantity (not a bottleneck)
- Availability tracking only makes sense for contested resources
- Dumbbell exercises are instead mapped to the bench users typically occupy

### 6.2 Yoga Mat Space as a Shared Resource
A virtual equipment entry represents the open stretching/bodyweight area (2nd floor). Capacity is set to 8 simultaneous users. All band, kettlebell, ball, foam roll, and generic bodyweight exercises map here.

### 6.3 `quantity` as Concurrent-User Capacity
For all equipment, `quantity` is interpreted as the number of people who can use it simultaneously. For discrete machines this is the physical count; for shared spaces it's an estimated capacity.

### 6.4 Session Records One Primary Equipment
When a user logs an exercise that maps to multiple equipment, the UI should prompt the user to select which one they are actually using. The session only occupies that one piece of equipment for availability tracking.

### 6.5 Lat Pulldowns Use the Dedicated Machine
Although Fleek classifies lat pulldowns as `cable` exercises, at UCSC users overwhelmingly use the dedicated Lat pulldown machine. Cable is included only as an alternative.

---

## 7. Maintenance

### Re-running the Mapping Script
The source mapping is generated from a Python script and exported as an SQL file (`exercise_equipment_map.sql`). It uses name-based JOINs and `ON CONFLICT DO NOTHING`, so it is safe to re-run:

```sql
psql [connection_string] -f exercise_equipment_map.sql
```

### Adding a New Exercise
1. Insert into the `exercises` table with a unique `name`
2. Run the mapping SQL — if the exercise name doesn't match any rule, no mapping is created
3. If needed, add a manual INSERT for that exercise in the appropriate section of `exercise_equipment_map.sql`

### Adding a New Equipment
1. Insert into `gym-equipment` with a unique `name`
2. Add INSERT statements in `exercise_equipment_map.sql` for relevant exercises
3. Re-run the script

### Changing an Existing Mapping
1. Find the relevant section in `exercise_equipment_map.sql` (exercises are sorted alphabetically)
2. Edit or add INSERT statements
3. If removing a mapping, manually `DELETE FROM exercise_equipment WHERE ...` in Supabase

---

## 8. Stats Summary

| Metric | Value |
|---|---|
| Source exercises (Fleek JSON) | 873 |
| Kept from Fleek | 801 |
| Custom exercises added | 8 |
| **Total exercises** | **809** |
| Excluded from Fleek | 72 |
| **Total mappings** | **958** |
| Exercises with no mapping | 0 |
| Equipment entries with no mapping | 0 |
