# Databricks AUTO CDC – Use Cases, Limitations, Cost & Logging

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
