# Databricks SDP Dataset Types: Gotchas, Limitations & Industry-Standard Use Cases

**SDP (Spark Declarative Pipelines)** dataset types refer to the core output objects you declare in Apache Spark Declarative Pipelines (the open-source framework) and Databricks Lakeflow Spark Declarative Pipelines (the managed product built on it, formerly related to Delta Live Tables / DLT).

You declare *what* the datasets should be (and the queries that produce them); the engine infers the dependency graph, handles ordering, incremental processing, checkpoints, retries, and parallelism.

---

## Main Dataset Types

| Type                  | Description                                                                 | How it processes data                                                                 | Typical creation (Python / SQL)                          |
|-----------------------|-----------------------------------------------------------------------------|---------------------------------------------------------------------------------------|----------------------------------------------------------|
| **Streaming Table**   | Persistent Unity Catalog managed table that is the target of one or more *streaming* flows. Supports incremental/append processing with checkpoints. | Each record processed once (assumes append-only source). Maintains state across runs. | `@dp.table` (with streaming read) / `CREATE STREAMING TABLE` |
| **Materialized View** | Persistent table that is the result of exactly one *batch* flow. Precomputed and stored. | Recomputes (or incrementally refreshes when possible) to reflect the current state of sources. | `@dp.materialized_view` / `CREATE MATERIALIZED VIEW`     |
| **Temporary View**    | Non-persistent, pipeline-scoped logical view. Not cataloged or stored.     | Computed on demand during pipeline execution for intermediate results.                | `@dp.temporary_view` / `CREATE TEMPORARY VIEW`           |

There are also sinks (e.g., external Delta, Kafka) and special flows such as AUTO CDC (Databricks-only), but the three above are the primary *dataset* types.

### Medallion Architecture Mapping (Industry Standard Pattern)

- **Bronze** (raw landing) → Streaming tables  
- **Silver** (cleaned/conformed) → Streaming tables (or Materialized Views for heavier cleansing)  
- **Gold** (aggregated/business-ready) → Materialized Views  

---

## When to Use Each (Industry-Standard Use Cases)

### Streaming Tables
- Incremental ingestion from growing/append-only sources (Auto Loader / cloudFiles, Kafka, Event Hubs, Kinesis, Delta Change Data Feed, etc.)
- CDC / SCD Type 1 or 2 via AUTO CDC flows
- Multiple feeder flows into one table (e.g., continuous + one-time backfill with `once=True`)
- Low-latency event/IoT processing
- Bronze/Silver layers where you want exactly-once incremental processing without full recomputes

### Materialized Views
- Aggregations, joins across the full dataset
- Dimensional modeling (star schemas)
- Summary analytics and BI-ready Gold tables
- Any query that must reflect updates/deletes in sources
- Frequently used queries that benefit from precomputation
- When you need the “current correct result” rather than cumulative appends

### Temporary Views
- Intermediate transformations
- Modular code structure
- Reusable logic shared by multiple downstream datasets
- Complex prep steps before AUTO CDC
- Zero storage cost; helps the engine build a better dependency graph

### Common Production Patterns
- End-to-end medallion pipelines with quality expectations
- Declarative CDC/SCD (especially Type 2) without hand-written MERGE logic
- Metadata-driven Bronze/Silver (e.g., via SDP-META / DLT-META frameworks)
- Feature engineering / AI-agent-ready structured data (standardized tables + lineage)
- Dimensional modeling with AUTO CDC for dimensions and streaming facts

---

## Key Gotchas & Limitations

### Choosing the Wrong Type
- Using a **Streaming Table** for aggregations or sources that update/delete existing rows → incorrect or stale results (Streaming Tables process each record once by default and do not automatically reprocess historical changes).
- Using a **Materialized View** for pure high-volume append-only ingestion → unnecessary recomputes and higher cost.
- The engine validates the choice at runtime and can catch mismatches early.

### Processing & Refresh Behavior
- **Streaming Tables**: Full refresh clears data *and* checkpoints, then reprocesses everything. Changing transformation logic does *not* rewrite historical rows until a full refresh.
- **Materialized Views**: Can do incremental refresh (especially on serverless) when the query is eligible; otherwise full recompute. Non-deterministic functions (`current_date()`, `current_timestamp()`), certain window functions, `DISTINCT`, `OFFSET`, etc., often force full recompute.
- **Joins**: Streaming Tables do not automatically recompute when a dimension changes; Materialized Views do.

### Ownership & Mutability
- Both Streaming Tables and Materialized Views are owned/managed by their defining pipeline. Other pipelines generally cannot write to them.
- Limited external DML support (some GDPR-style deletes possible on Streaming Tables; Materialized Views are more restricted).
- Schema evolution via DML (`INSERT`, `MERGE`) is limited/not supported in the usual way — prefer altering the definition.

### Other Practical Limitations
- **Concurrency**: A single pipeline typically updates a limited number of datasets in parallel (historically ~16); large graphs can queue.
- **Sinks** (including `foreachBatch`) are “fire-and-forget” — downstream datasets in the *same* pipeline cannot depend on them.
- Temporary Views cannot be clustered, cataloged, or referenced outside the pipeline.
- Standalone (SQL-warehouse or notebook) Streaming Tables / Materialized Views always run triggered and are single-dataset pipelines managed by Databricks.
- Continuous mode has higher ongoing cost; use only when low latency is required.
- Some features (AUTO CDC, expectations dashboards, full serverless incremental, Unity Catalog first-class objects) are stronger or exclusive to Databricks Lakeflow vs pure open-source SDP.
- Checkpoint / state retention and source retention (e.g., Kafka) limit how far you can rewind or recover.
- Python dataset functions are evaluated multiple times during planning — avoid side effects, `collect()`, heavy computation, or non-deterministic logic inside them.

### Cost & Operational Gotchas
- Accidental full recomputes on large history are a common cost spike.
- Mixing imperative `spark.read` / `.write` inside dataset definitions bypasses incremental management.
- Expectation failures behave differently in triggered vs continuous mode.
- Legacy publishing modes or Hive Metastore have reduced feature support compared with Unity Catalog + default publishing mode.

---

## Best-Practice Summary

- Prefer **Streaming Tables** for Bronze/Silver ingestion and CDC; **Materialized Views** for Gold aggregations and current-state truth.
- Put data-quality expectations (`@dp.expect`, `expect_or_drop`, `expect_or_fail`) on Silver (and critical Gold) tables.
- Use **AUTO CDC** for SCD patterns instead of hand-rolled MERGE.
- Favor **serverless + triggered** mode unless continuous low latency is proven necessary.
- Keep intermediate logic in **Temporary Views** rather than materializing everything.
- Monitor the pipeline event log for expectation metrics, lineage, and update history.
- Design for the concurrency limit and keep pipelines reasonably focused.

---

**SDP / Lakeflow** is the modern recommended path on Databricks for production ETL because it dramatically reduces boilerplate around orchestration, incremental state, quality, and recovery while remaining portable (core code works on open-source Spark Declarative Pipelines).
