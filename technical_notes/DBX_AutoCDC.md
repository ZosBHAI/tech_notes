# Databricks AUTO CDC – Use Cases, Limitations, Cost & Logging

**AUTO CDC** (in Databricks Lakeflow Spark Declarative Pipelines / SDP) is a declarative flow that automatically applies change data capture events into a **Streaming Table**. It handles inserts, updates, deletes, out-of-order events, and Slowly Changing Dimensions (SCD) without hand-written `MERGE` logic.
**Note** Auto CDC, refill or reconstruction streaming need separate design (Need further investigation)

It replaces the older `APPLY CHANGES` API (same semantics, preferred name now). There is also **AUTO CDC FROM SNAPSHOT** for sources that only provide full snapshots.

---

## Core Capabilities

- **SCD Type 1**: Overwrite the current row (no history retained).
- **SCD Type 2**: Keep full history with automatically managed `__START_AT` / `__END_AT` columns.
- **Bitemporal** (newer / Beta in some channels): Track both business time and system time independently.
- Handles out-of-order events via a `SEQUENCE BY` column.
- Supports deletes (`APPLY AS DELETE WHEN`), optional truncates (SCD Type 1 only), partial updates / ignore-null-updates, and one-time backfills (`ONCE`).
- Works from change feeds (Delta CDF, Debezium, Kafka CDC topics, etc.) or by comparing consecutive snapshots.

**Target must be a Streaming Table** that you declare first.

---

## Industry-Standard Use Cases

| Use Case | Recommended Pattern | Why AUTO CDC Fits |
|----------|---------------------|-------------------|
| Replicate operational databases / SaaS apps into the lakehouse | SCD Type 1 or Type 2 | Keeps Silver/Gold tables in sync with low latency and minimal custom code |
| Dimensional modeling (Kimball-style) | SCD Type 2 on dimensions | Automatic versioning of customer, product, account, etc. history |
| Current-state “truth” tables | SCD Type 1 | Simple upsert of the latest version of each key |
| Historical analysis / point-in-time queries | SCD Type 2 or Bitemporal | Reconstruct state as of any past date |
| Sources that only deliver full extracts / snapshots | AUTO CDC FROM SNAPSHOT | Infers inserts/updates/deletes by comparing consecutive snapshots |
| High-volume event streams with late/out-of-order data | AUTO CDC + SEQUENCE BY | Correct ordering without watermarks or complex window logic |
| Multiple source systems feeding one target | Multiple AUTO CDC flows (with care) | Fan-in into a single governed table |
| Compliance / audit (e.g., financial recordkeeping) | Bitemporal | Separate business effective time from system processing time |
| Initial load + ongoing CDC | AUTO CDC ONCE + continuous AUTO CDC | Clean backfill without reprocessing history |

Real-world examples include banking (customer/account history), retail (product/price dimensions), healthcare (patient/provider master data), and any medallion architecture where Bronze holds raw CDC and Silver/Gold maintain clean current + historical tables.

---

## Key Limitations & Gotchas

### Requirements
- Pipeline must run on **serverless Lakeflow** or **Pro / Advanced** edition (not available on open-source Apache Spark Declarative Pipelines or Basic edition).
- Target **must** be a Streaming Table.
- Sequencing column (`SEQUENCE BY`) must be a sortable data type; **NULL values are not supported**.
- For Delta sources, Change Data Feed (CDF) is required for regular AUTO CDC (use FROM SNAPSHOT otherwise).

### Behavioral / Functional Limits
- **SCD Type 2 does not support** `APPLY AS TRUNCATE`.
- Combined AUTO CDC + AUTO CDC FROM SNAPSHOT on the same target has restrictions (mainly allowed for SCD Type 1 in triggered pipelines under specific conditions).
- Multiple AUTO CDC flows writing to the **same bitemporal target** are not supported.
- Identity / auto-increment surrogate keys are **not supported** on AUTO CDC targets.
- `TRACK HISTORY ON` / column-level history tracking has limited or no support in some modes (bitemporal tracks everything).
- Expectations are evaluated on the **resulting target row**, not the incoming change record.
- Columns declared `NOT NULL` in the target schema are still created as nullable (unless part of a PRIMARY KEY); enforce with expectations if needed.
- Tombstones for late deletes (SCD Type 2) are retained for a configurable period (`pipelines.cdc.tombstoneGCThresholdInSeconds`, default ~2 days). Set it higher than your maximum expected latency.

### Operational Gotchas
- Changing the transformation logic or keys usually requires a **full refresh** of the target (history is rewritten according to the new rules).
- Partial updates / ignore-null-updates must be configured carefully; otherwise NULLs can overwrite existing values.
- Schema evolution is supported but more constrained than plain Streaming Tables.
- DML (INSERT/UPDATE/DELETE/MERGE) is possible on the target in some cases, but schema-changing DML is not.
- Snapshot CDC can only detect differences between consecutive snapshots — it cannot reconstruct history that was never captured in a snapshot.
- Cost: continuous mode keeps compute running; prefer triggered unless sub-minute latency is required.

### When NOT to use AUTO CDC
- Pure append-only event streams with no updates/deletes → use a normal Append flow / Streaming Table.
- Extremely complex multi-table business rules that go beyond keyed upsert/delete → may still need custom logic or a hybrid approach.
- Open-source Spark only environments (feature is Databricks-specific for now; partial open-sourcing is in progress).

---

## Quick Syntax Examples

**SQL (SCD Type 2)**
```sql
CREATE OR REFRESH STREAMING TABLE dim_customer;

CREATE FLOW customer_cdc AS AUTO CDC INTO dim_customer
FROM STREAM(bronze.customer_changes)
KEYS (customer_id)
APPLY AS DELETE WHEN operation = 'DELETE'
SEQUENCE BY change_ts
COLUMNS * EXCEPT (operation, change_ts)
STORED AS SCD TYPE 2;# Databricks AUTO CDC – Use Cases, Limitations, Cost & Logging
```

**AUTO CDC** (in Databricks Lakeflow Spark Declarative Pipelines / SDP) is a declarative flow that automatically applies change data capture events into a **Streaming Table**. It handles inserts, updates, deletes, out-of-order events, and Slowly Changing Dimensions (SCD) without hand-written `MERGE` logic.

It replaces the older `APPLY CHANGES` API (same semantics, preferred name now). There is also **AUTO CDC FROM SNAPSHOT** for sources that only provide full snapshots.

---

## Core Capabilities

- **SCD Type 1**: Overwrite the current row (no history retained).
- **SCD Type 2**: Keep full history with automatically managed `__START_AT` / `__END_AT` columns.
- **Bitemporal** (newer / Beta in some channels): Track both business time and system time independently.
- Handles out-of-order events via a `SEQUENCE BY` column.
- Supports deletes (`APPLY AS DELETE WHEN`), optional truncates (SCD Type 1 only), partial updates / ignore-null-updates, and one-time backfills (`ONCE`).
- Works from change feeds (Delta CDF, Debezium, Kafka CDC topics, etc.) or by comparing consecutive snapshots.

**Target must be a Streaming Table** that you declare first.

---

## Industry-Standard Use Cases

| Use Case | Recommended Pattern | Why AUTO CDC Fits |
|----------|---------------------|-------------------|
| Replicate operational databases / SaaS apps into the lakehouse | SCD Type 1 or Type 2 | Keeps Silver/Gold tables in sync with low latency and minimal custom code |
| Dimensional modeling (Kimball-style) | SCD Type 2 on dimensions | Automatic versioning of customer, product, account, etc. history |
| Current-state “truth” tables | SCD Type 1 | Simple upsert of the latest version of each key |
| Historical analysis / point-in-time queries | SCD Type 2 or Bitemporal | Reconstruct state as of any past date |
| Sources that only deliver full extracts / snapshots | AUTO CDC FROM SNAPSHOT | Infers inserts/updates/deletes by comparing consecutive snapshots |
| High-volume event streams with late/out-of-order data | AUTO CDC + SEQUENCE BY | Correct ordering without watermarks or complex window logic |
| Multiple source systems feeding one target | Multiple AUTO CDC flows (with care) | Fan-in into a single governed table |
| Compliance / audit (e.g., financial recordkeeping) | Bitemporal | Separate business effective time from system processing time |
| Initial load + ongoing CDC | AUTO CDC ONCE + continuous AUTO CDC | Clean backfill without reprocessing history |

Real-world examples include banking (customer/account history), retail (product/price dimensions), healthcare (patient/provider master data), and any medallion architecture where Bronze holds raw CDC and Silver/Gold maintain clean current + historical tables.

---

## Key Limitations & Gotchas

### Requirements
- Pipeline must run on **serverless Lakeflow** or **Pro / Advanced** edition (not available on open-source Apache Spark Declarative Pipelines or Basic edition).
- Target **must** be a Streaming Table.
- Sequencing column (`SEQUENCE BY`) must be a sortable data type; **NULL values are not supported**.
- For Delta sources, Change Data Feed (CDF) is required for regular AUTO CDC (use FROM SNAPSHOT otherwise).

### Behavioral / Functional Limits
- **SCD Type 2 does not support** `APPLY AS TRUNCATE`.
- Combined AUTO CDC + AUTO CDC FROM SNAPSHOT on the same target has restrictions (mainly allowed for SCD Type 1 in triggered pipelines under specific conditions).
- Multiple AUTO CDC flows writing to the **same bitemporal target** are not supported.
- Identity / auto-increment surrogate keys are **not supported** on AUTO CDC targets.
- `TRACK HISTORY ON` / column-level history tracking has limited or no support in some modes (bitemporal tracks everything).
- Expectations are evaluated on the **resulting target row**, not the incoming change record.
- Columns declared `NOT NULL` in the target schema are still created as nullable (unless part of a PRIMARY KEY); enforce with expectations if needed.
- Tombstones for late deletes (SCD Type 2) are retained for a configurable period (`pipelines.cdc.tombstoneGCThresholdInSeconds`, default ~2 days). Set it higher than your maximum expected latency.

### Operational Gotchas
- Changing the transformation logic or keys usually requires a **full refresh** of the target (history is rewritten according to the new rules).
- Partial updates / ignore-null-updates must be configured carefully; otherwise NULLs can overwrite existing values.
- Schema evolution is supported but more constrained than plain Streaming Tables.
- DML (INSERT/UPDATE/DELETE/MERGE) is possible on the target in some cases, but schema-changing DML is not.
- Snapshot CDC can only detect differences between consecutive snapshots — it cannot reconstruct history that was never captured in a snapshot.
- Cost: continuous mode keeps compute running; prefer triggered unless sub-minute latency is required.

### When NOT to use AUTO CDC
- Pure append-only event streams with no updates/deletes → use a normal Append flow / Streaming Table.
- Extremely complex multi-table business rules that go beyond keyed upsert/delete → may still need custom logic or a hybrid approach.
- Open-source Spark only environments (feature is Databricks-specific for now; partial open-sourcing is in progress).

---

## Quick Syntax Examples

**SQL (SCD Type 2)**
```sql
CREATE OR REFRESH STREAMING TABLE dim_customer;

CREATE FLOW customer_cdc AS AUTO CDC INTO dim_customer
FROM STREAM(bronze.customer_changes)
KEYS (customer_id)
APPLY AS DELETE WHEN operation = 'DELETE'
SEQUENCE BY change_ts
COLUMNS * EXCEPT (operation, change_ts)
STORED AS SCD TYPE 2;

```
## Cost of Enabling AUTO CDC

AUTO CDC itself does **not** carry a separate feature fee or multiplier.

Cost is driven by the underlying Lakeflow pipeline compute (DBUs) 
plus any associated storage and cloud infrastructure.

Enabling it simply requires a higher-tier pipeline edition 
(or serverless), which changes the DBU rate.

## Compute Cost Impact

| Mode / Edition | Approximate DBU Rate (AWS Premium, list prices) | Notes |
| --- | --- | --- |
| **Serverless Lakeflow Pipelines** | ~$0.35–$0.40 / DBU | Recommended default. Infrastructure included. AUTO CDC fully supported. |
| **Classic Core** | ~$0.20 / DBU | AUTO CDC **not** available. |
| **Classic Pro** | ~$0.25 / DBU | AUTO CDC supported. |
| **Classic Advanced** | ~$0.36 / DBU | AUTO CDC + expectations + advanced monitoring. |

- Moving from **Core → Pro** (or using Serverless) is the main "cost of enabling" AUTO CDC on classic compute.
- Serverless is usually the cheapest and simplest option for most CDC workloads (pay only while running in triggered mode).
- Continuous mode keeps compute alive 24/7 and is significantly more expensive — use only when sub-minute latency is required.
- Benchmarks show AUTO CDC is often cheaper than equivalent hand-written Structured Streaming + MERGE pipelines (reported 71–96% better performance-per-dollar for SCD Type 1/2 in recent releases).

### Additional Cost Drivers Specific to AUTO CDC

- **SCD Type 2 / Bitemporal:** More rows written (history versions) → higher storage and more data scanned on full refreshes.
- **Tombstones (for late deletes in SCD Type 2):** Temporary extra storage until garbage-collected.
- **Full Refresh:** Reprocesses the entire history — can be expensive on large tables.
- **Snapshot CDC:** Comparing large consecutive snapshots can consume more compute than a true change feed.
- **Predictive Optimization / Maintenance:** Operations such as `OPTIMIZE` and `VACUUM` run automatically and are billed as normal pipeline or background compute.

### Storage Cost

- Target is a normal Unity Catalog managed Delta (or Iceberg) table.
- SCD Type 2 / Bitemporal increases table size over time.
- Change Data Feed on the *source* (if using Delta CDF) has a small write overhead and retention cost.
- No special **AUTO CDC storage surcharge**.

## Logging & Observability (Event Log)

AUTO CDC integrates with the standard **pipeline event log** 
(queryable Delta table). No extra logging product is required.

### Standard Pipeline Event Log

The standard pipeline event log includes:

- Flow start/end, status, and duration.
- Data quality expectation results (if defined).
- Lineage and dependency information.

### AUTO CDC-Specific Metrics

The following metrics are available for regular AUTO CDC flows, 
but not always for `AUTO CDC FROM SNAPSHOT`:

- `num_upserted_rows`
- `num_deleted_rows`

These metrics appear in the event log and pipeline UI.

### Additional Notes

- Event log is stored in the pipeline's storage location (or Unity Catalog) and incurs normal Delta storage and query costs.
- For production monitoring, query the event log or system tables (`system.lakeflow.*` / billing views) to track DBU consumption.
- No separate **CDC audit log** product — everything lives in the pipeline event log and Delta transaction history of the target table.
- Bitemporal tables add extra system columns, which slightly increase storage and log verbosity.

## Cost Optimization Recommendations

1. Prefer **Serverless + Triggered** mode unless continuous low latency is mandatory.
2. Use **SCD Type 1** when history is not required (cheaper storage and simpler processing).
3. Limit tracked columns in SCD Type 2 to reduce version explosion.
4. Set a realistic tombstone garbage collection (GC) threshold — longer retention means more temporary storage.
5. Avoid frequent full refreshes; design for incremental operation.
6. Monitor the event log and system billing tables to attribute costs to specific pipelines or flows.
7. Combine with Predictive Optimization so maintenance operations such as compaction and vacuum are efficient.

## Conclusion

AUTO CDC is the recommended way to implement production CDC 
and SCD patterns on Databricks.

It eliminates the bulk of fragile MERGE + windowing code, 
correctly handles out-of-order data, and integrates cleanly 
with expectations, Unity Catalog, and the rest of the 
declarative pipeline model.

The primary cost of enabling it is the requirement for 
**Pro/Advanced (Classic) or Serverless**.

Once enabled, the feature itself is usually *more cost-efficient* 
than equivalent custom MERGE pipelines because of optimized 
execution and reduced engineering overhead.

Extra logging does not require a separate logging product 
(standard event log + CDC-specific metrics), although normal 
storage and query costs apply.

Storage grows mainly with the history you choose to retain 
(SCD Type 2 / Bitemporal).- Moving from **Core → Pro** (or using Serverless) is the main "cost of enabling" AUTO CDC on classic compute.
- Serverless is usually the cheapest and simplest option for most CDC workloads (pay only while running in triggered mode).
- Continuous mode keeps compute alive 24/7 and is significantly more expensive — use only when sub-minute latency is required.
- Benchmarks show AUTO CDC is often cheaper than equivalent hand-written Structured Streaming + MERGE pipelines (reported 71–96% better performance-per-dollar for SCD Type 1/2 in recent releases).

### Additional Cost Drivers Specific to AUTO CDC

- **SCD Type 2 / Bitemporal:** More rows written (history versions) → higher storage and more data scanned on full refreshes.
- **Tombstones (for late deletes in SCD Type 2):** Temporary extra storage until garbage-collected.
- **Full Refresh:** Reprocesses the entire history — can be expensive on large tables.
- **Snapshot CDC:** Comparing large consecutive snapshots can consume more compute than a true change feed.
- **Predictive Optimization / Maintenance:** Operations such as `OPTIMIZE` and `VACUUM` run automatically and are billed as normal pipeline or background compute.

### Storage Cost

- Target is a normal Unity Catalog managed Delta (or Iceberg) table.
- SCD Type 2 / Bitemporal increases table size over time.
- Change Data Feed on the *source* (if using Delta CDF) has a small write overhead and retention cost.
- No special **AUTO CDC storage surcharge**.

## Logging & Observability (Event Log)

AUTO CDC integrates with the standard **pipeline event log** 
(queryable Delta table). No extra logging product is required.

### Standard Pipeline Event Log

The standard pipeline event log includes:

- Flow start/end, status, and duration.
- Data quality expectation results (if defined).
- Lineage and dependency information.

### AUTO CDC-Specific Metrics

The following metrics are available for regular AUTO CDC flows, 
but not always for `AUTO CDC FROM SNAPSHOT`:

- `num_upserted_rows`
- `num_deleted_rows`

These metrics appear in the event log and pipeline UI.

### Additional Notes

- Event log is stored in the pipeline's storage location (or Unity Catalog) and incurs normal Delta storage and query costs.
- For production monitoring, query the event log or system tables (`system.lakeflow.*` / billing views) to track DBU consumption.
- No separate **CDC audit log** product — everything lives in the pipeline event log and Delta transaction history of the target table.
- Bitemporal tables add extra system columns, which slightly increase storage and log verbosity.

## Cost Optimization Recommendations

1. Prefer **Serverless + Triggered** mode unless continuous low latency is mandatory.
2. Use **SCD Type 1** when history is not required (cheaper storage and simpler processing).
3. Limit tracked columns in SCD Type 2 to reduce version explosion.
4. Set a realistic tombstone garbage collection (GC) threshold — longer retention means more temporary storage.
5. Avoid frequent full refreshes; design for incremental operation.
6. Monitor the event log and system billing tables to attribute costs to specific pipelines or flows.
7. Combine with Predictive Optimization so maintenance operations such as compaction and vacuum are efficient.

## Conclusion

AUTO CDC is the recommended way to implement production CDC 
and SCD patterns on Databricks.

It eliminates the bulk of fragile MERGE + windowing code, 
correctly handles out-of-order data, and integrates cleanly 
with expectations, Unity Catalog, and the rest of the 
declarative pipeline model.

The primary cost of enabling it is the requirement for 
**Pro/Advanced (Classic) or Serverless**.

Once enabled, the feature itself is usually *more cost-efficient* 
than equivalent custom MERGE pipelines because of optimized 
execution and reduced engineering overhead.

Extra logging does not require a separate logging product 
(standard event log + CDC-specific metrics), although normal 
storage and query costs apply.

Storage grows mainly with the history you choose to retain 
(SCD Type 2 / Bitemporal).
