In Databricks Spark Declarative Pipelines (SDP), datasets are the queryable outputs defined in your pipeline. SDP produces three primary dataset types: **Streaming Tables**, **Materialized Views**, and **Temporary Views** (with persistent Views also available in SQL). Their behavior under schema evolution differs sharply because of how they process data—streaming tables process incrementally, while materialized views and views recompute from the full dataset. The table below summarizes how each dataset type reacts to common schema changes.

### 🔄 Schema Evolution Behavior by SDP Dataset Type

| Dataset Type | Add New Column | Rename Column | Widen Data Type (e.g., INT→DOUBLE) | Other Type Change (e.g., INT→STRING) | Drop Column |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Streaming Table** | Supported; query auto-restarts to resolve mismatch. | Supported; treated as a new column by default. With column mapping, `ALTER TABLE ... RENAME COLUMN` can rename in-place as a metadata-only change (beta). | Supported if type widening is enabled at pipeline or table level. | Not supported; requires a full refresh. | Supported; soft-deleted (new rows for the dropped column are set to NULL). |
| **Materialized View** | **Full recompute** of the view is triggered. | **Full recompute** triggered. | **Full recompute** triggered. | **Full recompute** triggered. | **Full recompute** triggered. |
| **View (Persistent / Temporary)** | Supported if the view is defined with `WITH SCHEMA EVOLUTION`; otherwise, the view may become invalid if its column list or query can no longer be parsed. | Same as above—adapts automatically under `SCHEMA EVOLUTION` if no explicit column list interferes. | Supported under `SCHEMA TYPE EVOLUTION` or `SCHEMA EVOLUTION`. | Supported under `SCHEMA EVOLUTION` (superset of type evolution). | Supported under `SCHEMA EVOLUTION`. |

### 📝 Key Takeaways for Pipeline Design

- **Streaming Tables** are the most flexible for schema evolution: they can absorb new columns and widened types without reprocessing historical data, and even column renames can be metadata-only if you use column mapping. However, incompatible type changes (like `INT → STRING`) still force a full refresh.
- **Materialized Views** are schema-strict. Any change to the output schema—whether adding a column, renaming one, or changing a type—invalidates the view and requires a **full recompute** on the next refresh. This makes them less suitable for rapidly evolving schemas.
- **Views (including Temporary Views)** are not persisted, so “schema evolution” means whether the view’s query can still resolve against upstream changes. Using `WITH SCHEMA EVOLUTION` (or `SCHEMA TYPE EVOLUTION`) allows the view to adapt automatically to added, dropped, renamed, or type-changed columns, provided the view is not pinned to a fixed column list.

> **Note:** Schema evolution behavior also depends on the source connector (e.g., Auto Loader, Kafka) and the processing engine. The table above focuses specifically on the dataset-type layer within SDP.

If you are designing a pipeline that must tolerate frequent schema drift, **Streaming Tables** generally offer the smoothest path, while **Materialized Views** should be reserved for stable, analytics-ready outputs where occasional full recomputes are acceptable.
