---
name: fitness-mcp
description: Query and analyze personal fitness, workout, sleep, smart-scale body composition, and wellness data synced from Android (Fitness MCP) into Neon Postgres via Neon's hosted MCP server. Use whenever the user asks about steps, workouts, running pace, heart rate, heart rate recovery (HRR), HRV, sleep stages, body composition, weight trends, recovery, or health correlations.
---

# Fitness MCP Skill

Use this skill to query the user's personal Android fitness & wellness database stored in **Neon Postgres** (connected via `https://mcp.neon.tech/mcp`).

---

## 1. Non-Negotiable Data Rules

1. **Never fuse sources (`source_id`):**
   - Data comes from strictly separate modular collectors (e.g., `health_connect`, `samsung_health`, and future wearable/scale collectors).
   - **Always** filter by a single `source_id` or `GROUP BY source_id`. Never sum steps, calories, distance, or workouts across multiple `source_id` values.
2. **Start with the self-documenting views:**
   - Run `SELECT * FROM health_data.v_agent_readme;` and `SELECT * FROM health_data.v_source_catalog;` first to discover which sources, metrics, units, and date ranges exist.
3. **Prefer digested views for everyday & compound questions (zero JSONB guesswork, local dates):**
   - **`health_data.v_daily_dashboard`** — **1 wide row per `(source_id, local_date)`** containing steps, sleep stages, workouts, resting/background HR, HRV, weight, body fat, lean mass, SpO2, and Energy Score. Use this for multi-metric correlations (e.g., *"How did sleep & HRV affect my workouts this month?"*).
   - **`health_data.v_weekly_trends`** — week-over-week rollups per `source_id`.
   - **`health_data.v_workouts`** — flat typed workout list (local times, duration, kcal, distance, avg/max HR, speed, cadence, VO2 max, `hr_log_samples` count).
   - **`health_data.v_workout_telemetry`** — **per-second** workout HR, speed (`speed_mps`), cadence, and power (`metadata->>'granularity' = 'exercise_log'`). Always check here first for workout splits and exact 60-second Heart Rate Recovery (HRR).
   - **`health_data.v_sleep_sessions`** — local bedtime/wake, total/Deep/REM/Light/Awake minutes, `sleep_score`, and full `stages_json` timeline.
   - **`health_data.v_body_composition`** — pivoted smart-scale & BIA readings (`weight_kg`, `body_fat_pct`, `skeletal_muscle_kg`, `lean_body_mass_kg`, `bone_mass_kg`, `body_water_kg`, `bmr_kcal_day`, `height_cm`, `bmi`).
   - **`health_data.v_heart_rate_clean`** — all HR rows with `granularity` (`exercise_log`, `series_sample`, `sample`, `summary`) and local timestamps.
4. **Respect Heart Rate Granularity:**
   - Never average `exercise_log` (1-second workout telemetry) together with resting/background HR samples (`series_sample` / `sample`). The views `v_daily_dashboard`, `v_daily_metrics_by_source`, `v_hourly_metrics_by_source`, and `v_weekly_metrics_by_source` already exclude `exercise_log` automatically from background HR averages.
5. **Drill into Lossless Raw Data when needed (`health_data.health_records.raw_payload`):**
   - Every row preserves native platform metadata in `raw_payload` (`JSONB`): full sleep stage intervals with exact timestamps, device manufacturer/model/type, Health Connect `recording_method`, workout `segments` & `laps`, and Samsung `DataSource` (`origin_app`, `device_id`).
6. **Read-Only Behavior:**
   - Only run `SELECT` queries. Never run `INSERT`, `UPDATE`, `DELETE`, or DDL.

---

## 2. Schema Reference (`health_data`)

Default database: `neondb` (or user's configured Neon DB), schema: **`health_data`**.

### Core Tables
- **`health_data.health_sources`** — `(source_id PK, display_name, description, is_placeholder, last_synced_at, updated_at)`
- **`health_data.health_records`** — PK `(source_id, metric_type, raw_source_record_id)`:
  - `source_id` (`TEXT`): `'health_connect'`, `'samsung_health'`, etc.
  - `raw_source_record_id` (`TEXT`): Unique native ID / sample ID.
  - `metric_type` (`TEXT`): Canonical metric name (table below).
  - `start_time` / `end_time` (`TIMESTAMPTZ`): UTC boundaries.
  - `zone_offset` (`TEXT`): Local UTC offset at capture time (e.g. `+02:00`, `-05:00`).
  - `numeric_value` (`DOUBLE PRECISION`): Primary value in `unit`.
  - `unit` (`TEXT`): Canonical unit (`count`, `bpm`, `ms`, `mL/kg/min`, `breaths/min`, `minutes`, `kg`, `%`, `cm`, `kcal/day`, `°C`, `score`, `mmHg`, `mmol/L`, `kcal`, `m`, `floors`, `mL`).
  - `secondary_values` (`JSONB`): Typed numeric extras.
  - `metadata` (`JSONB`): Provenance & granularity tags (`granularity`, `exercise_uid`, `exercise_type`, `title`, `origin_package`, `origin_app`, `device_model`, `recording_method`).
  - `raw_payload` (`JSONB`): Lossless native platform record fields (`native_schema`, `record_class`/`data_type`, `device`, `stages`, `segments`, `laps`, `recording_method`).
  - `collected_at` (`TIMESTAMPTZ`): Collection timestamp.

### Supported Metric Types

| `metric_type` | `unit` | Key `secondary_values` | Key `metadata` / `raw_payload` |
| :--- | :--- | :--- | :--- |
| `steps` | `count` | — | `granularity`, `origin_package`, `device` |
| `heart_rate` | `bpm` | `min_bpm`, `max_bpm`, `speed_mps`, `cadence`, `power_w`, `rep_count` | `granularity` (`exercise_log`, `series_sample`, `sample`, `summary`), `exercise_uid`, `exercise_type` |
| `resting_heart_rate` | `bpm` | — | `origin_package`, `device` |
| `heart_rate_variability` | `ms` | — | `origin_package`, `device` |
| `vo2_max` | `mL/kg/min` | — | `measurement_method_code`, `origin_package` |
| `respiratory_rate` | `breaths/min` | — | `origin_package` |
| `exercise_session` | `minutes` | `calories_kcal`, `distance_m`, `mean_hr_bpm`, `max_hr_bpm`, `min_hr_bpm`, `mean_speed_mps`, `max_speed_mps`, `mean_cadence`, `max_cadence`, `vo2_max`, `altitude_gain_m`, `altitude_loss_m`, `mean_power_w`, `max_power_w`, `rep_count`, `log_sample_count`, `segment_count`, `lap_count` | `exercise_type`, `title`, `auto_detected`, `raw_payload.segments`, `raw_payload.laps` |
| `sleep_session` | `minutes` | `sleep_score`, `deep_min`, `rem_min`, `light_min`, `awake_min`, `out_of_bed_min`, `stage_count` | `title`, `notes`, `raw_payload.stages` |
| `weight` | `kg` | `bmi`, `bmr_kcal`, `body_fat_mass_kg`, `muscle_mass_kg`, `skeletal_muscle_pct`, `fat_free_pct` | `origin_package`, `device` |
| `body_fat` | `%` | `body_fat_mass_kg` | `origin_package`, `device` |
| `skeletal_muscle` | `kg` | `skeletal_muscle_pct`, `muscle_mass_kg` | `origin_app` |
| `lean_body_mass` | `kg` | `fat_free_pct` | `origin_package`, `device` |
| `bone_mass` | `kg` | — | `origin_package`, `device` |
| `body_water_mass` | `kg` | — | `origin_package`, `device` |
| `basal_metabolic_rate` | `kcal/day` | — | `origin_package`, `device` |
| `height` | `cm` | — | `origin_package` |
| `blood_oxygen` | `%` | `min_spo2`, `max_spo2` | `origin_package` |
| `skin_temperature` / `body_temperature` | `°C` | — | `measurement_location_code` |
| `energy_score` | `score` | — | `origin_app` |
| `blood_pressure` | `mmHg` | `diastolic_mmhg`, `pulse_bpm` | `body_position_code`, `measurement_location_code` |
| `blood_glucose` | `mmol/L` | — | `relation_to_meal_code`, `specimen_source_code` |
| `active_calories` / `total_calories` | `kcal` | — | `origin_package` |
| `distance` | `m` | — | `origin_package` |
| `floors_climbed` | `floors` | — | `origin_package` |
| `water_intake` | `mL` | — | `origin_package` |
| `nutrition` | `kcal` | `protein_g`, `carbohydrate_g`, `fat_g`, `sugar_g`, `fiber_g` | `title`, `meal_type_code` |

---

## 3. Ready-to-Use SQL Recipes

### A. Discover Available Sources & Coverage
```sql
SELECT * FROM health_data.v_source_catalog;
```

### B. Multi-Metric Compound Query (Last 14 Days — Single Query!)
```sql
SELECT
  source_id, local_date, steps,
  ROUND(sleep_min::numeric, 0) AS sleep_min,
  ROUND(deep_sleep_min::numeric, 0) AS deep_min,
  ROUND(rem_sleep_min::numeric, 0) AS rem_min,
  workout_count, ROUND(workout_min::numeric, 1) AS workout_min,
  ROUND(resting_hr_bpm::numeric, 1) AS rhr,
  ROUND(hrv_rmssd_ms::numeric, 1) AS hrv_ms,
  ROUND(weight_kg::numeric, 2) AS weight_kg,
  ROUND(body_fat_pct::numeric, 1) AS bf_pct
FROM health_data.v_daily_dashboard
WHERE local_date >= CURRENT_DATE - INTERVAL '14 days'
ORDER BY source_id, local_date DESC;
```

### C. Week-over-Week Fitness & Recovery Trends
```sql
SELECT *
FROM health_data.v_weekly_trends
LIMIT 12;
```

### D. Recent Workouts + Per-Second HR Recovery
```sql
-- 1. List recent workouts
SELECT * FROM health_data.v_workouts LIMIT 10;

-- 2. Pull 1-second workout HR, speed, and cadence for a specific workout
SELECT
  sample_local,
  heart_rate_bpm,
  ROUND((speed_mps * 3.6)::numeric, 2) AS speed_kmh,
  cadence,
  power_w
FROM health_data.v_workout_telemetry
WHERE exercise_uid = '<exercise_uid>'
ORDER BY sample_time ASC;
```

### E. Smart-Scale Body Composition Trend
```sql
SELECT *
FROM health_data.v_body_composition
ORDER BY source_id, local_date DESC
LIMIT 30;
```

---

## 4. Quick MCP Registration
- **Claude Code CLI:**
  ```bash
  claude mcp add --transport http fitness-mcp "https://mcp.neon.tech/mcp"
  ```
- **Gemini CLI / Cursor / Antigravity / VS Code (`mcp.json`):**
  ```json
  {
    "mcpServers": {
      "fitness-mcp": {
        "type": "http",
        "url": "https://mcp.neon.tech/mcp"
      }
    }
  }
  ```
- **Claude.ai / ChatGPT:** Add custom remote connector named **`Fitness MCP`** pointing to `https://mcp.neon.tech/mcp` and sign in with Neon via OAuth.
