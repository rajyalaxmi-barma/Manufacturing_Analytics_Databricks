# Data Cleaning & Validation Rules

These rules are applied in the Silver layer. Bronze keeps the raw data unchanged.

## How the Silver layer works

For each source file the pipeline creates three tables:

1. `silver_<name>_validated`: all records, cleaned, with `validation_reason` and `record_status`
2. `silver_<name>`: records with `record_status = VALID`
3. `silver_<name>_rejected`: records with `record_status = REJECTED`, plus `rejected_timestamp`

A record fails if it breaks any rule. All failed rules are listed in `validation_reason`, separated by `; `.

**Reconciliation rule:** Bronze records = Valid records + Rejected records.

## 1. Standardization rules

| Field | Rule |
|---|---|
| All text fields | Trim leading and trailing spaces |
| Machine name | Title case |
| Factory name | Title case |
| Product name | Title case |
| Product category | Title case |
| Shift name | Uppercase |
| Defect type | Title case |
| Downtime reason | Title case |
| Maintenance required | Convert to Boolean (`yes`, `true`, `1` → True; `no`, `false`, `0` → False; anything else → null and rejected) |

## 2. Data type conversions

| Type | Columns | Format |
|---|---|---|
| Date | `installation_date`, `production_date`, `inspection_date` | `yyyy-MM-dd` |
| Timestamp | `production_start`, `production_end`, `downtime_start`, `downtime_end` | `yyyy-MM-dd HH:mm:ss` |
| Double | `ideal_units_per_hour`, `planned_minutes`, `run_minutes`, `downtime_minutes` | |
| Long | `ideal_units`, `units_produced`, `inspected_units`, `defective_units`, `good_units` | |

If a value cannot be converted, it becomes null and the record is rejected.

## 3. Validation rules and rejection codes

### Machines
| Rule | Rejection code |
|---|---|
| `machine_id` must not be empty | `MISSING_MACHINE_ID` |
| `machine_name` must not be empty | `MISSING_MACHINE_NAME` |
| `factory_id` must not be empty | `MISSING_FACTORY_ID` |
| `installation_date` must be a valid date | `INVALID_INSTALLATION_DATE` |
| `ideal_units_per_hour` must be a number ≥ 0 | `INVALID_IDEAL_CAPACITY` |
| `machine_id` must be unique | `DUPLICATE_MACHINE_ID` |

### Production
| Rule | Rejection code |
|---|---|
| `production_id` must not be empty | `MISSING_PRODUCTION_ID` |
| `machine_id` must not be empty | `MISSING_MACHINE_ID` |
| `production_date` must be a valid date | `INVALID_PRODUCTION_DATE` |
| `units_produced` must be ≥ 0 | `INVALID_UNITS_PRODUCED` |
| `ideal_units` must be ≥ 0 | `INVALID_IDEAL_UNITS` |
| `planned_minutes`, `run_minutes`, `downtime_minutes` must be ≥ 0 | `INVALID_PRODUCTION_MINUTES` |
| `production_start` and `production_end` must be valid timestamps | `INVALID_PRODUCTION_TIMESTAMP` |
| `production_end` must be later than `production_start` | `INVALID_PRODUCTION_DURATION` |
| `production_id` must be unique | `DUPLICATE_PRODUCTION_ID` |

### Quality Inspections
| Rule | Rejection code |
|---|---|
| `inspection_id` must not be empty | `MISSING_INSPECTION_ID` |
| `production_id` must not be empty | `MISSING_PRODUCTION_ID` |
| `inspection_date` must be a valid date | `INVALID_INSPECTION_DATE` |
| `inspected_units` must be greater than 0 | `INVALID_INSPECTED_UNITS` |
| `defective_units` and `good_units` must be ≥ 0 | `INVALID_QUALITY_UNITS` |
| `defective_units` must not exceed `inspected_units` | `DEFECTIVE_UNITS_EXCEED_INSPECTED` |
| `inspected_units` must equal `defective_units` + `good_units` | `QUALITY_UNITS_MISMATCH` |
| `inspection_id` must be unique | `DUPLICATE_INSPECTION_ID` |

### Machine Downtime
| Rule | Rejection code |
|---|---|
| `downtime_id` must not be empty | `MISSING_DOWNTIME_ID` |
| `machine_id` must not be empty | `MISSING_MACHINE_ID` |
| `downtime_start` and `downtime_end` must be valid timestamps | `INVALID_DOWNTIME_TIMESTAMP` |
| `downtime_end` must be later than `downtime_start` | `INVALID_DOWNTIME_DURATION` |
| `downtime_minutes` must be ≥ 0 | `INVALID_DOWNTIME_MINUTES` |
| `maintenance_required` must be a recognized Boolean value | `INVALID_MAINTENANCE_FLAG` |
| `downtime_id` must be unique | `DUPLICATE_DOWNTIME_ID` |

## 4. Duplicate handling

Duplicates are found by counting records that share the same business key (`machine_id`, `production_id`, `inspection_id` or `downtime_id`). **Every record** whose key appears more than once is rejected, not only the extra copies. This avoids guessing which copy is correct.

## 5. Gold layer calculation rules

| Metric | Formula |
|---|---|
| Output vs ideal % | `total_units_produced / total_ideal_units × 100` |
| Machine performance % | `total_units_produced / total_ideal_units × 100` |
| Defect rate % | `total_defective_units / total_inspected_units × 100` |

If the denominator is 0, the result is set to 0 to avoid division errors. Gold tables use only valid Silver records.

## 6. Data quality results for this dataset

| Source | Bronze rows | Rejected | Valid | Reason |
|---|---|---|---|---|
| machines | 12 | 0 | 12 | |
| production | 1,000 | 0 | 1,000 | |
| quality_inspections | 1,000 | 0 | 1,000 | |
| machine_downtime | 1,266 | 2 | 1,264 | `INVALID_DOWNTIME_DURATION` (`DT00054`, `DT00766`: start time equals end time, 0 minutes) |

The two rejected downtime records have 0 minutes, so total downtime minutes are unchanged (18,097).

> Verify these counts in Databricks with the reconciliation query (Bronze = Valid + Rejected) and update the table if your numbers differ.

## 7. Assumptions

- Dates use `yyyy-MM-dd` and timestamps use `yyyy-MM-dd HH:mm:ss`. If the source format changes, update the parsing patterns.
- Business keys (`machine_id`, `production_id`, `inspection_id`, `downtime_id`) are expected to be unique.
- Files are appended to the landing volume. Replacing existing files needs a different refresh strategy.
