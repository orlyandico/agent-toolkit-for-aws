# Aurora PostgreSQL direct querying of Iceberg and Parquet (aurora_analytics)

Launched 30 September 2026. Aurora PostgreSQL embeds DuckDB in the PostgreSQL server and queries Apache Iceberg and Apache Parquet data in S3, S3 Tables, and the AWS Glue Data Catalog through PostgreSQL foreign tables, joined to local Aurora tables in a single query.

The capability is version-gated, so establish the engine version before recommending it.

Sources: [AWS News Blog](https://aws.amazon.com/blogs/aws/amazon-aurora-postgresql-now-supports-direct-querying-of-apache-iceberg-and-parquet-data-in-your-data-lake/), [What's New, 30 Sep 2026](https://aws.amazon.com/about-aws/whats-new/2026/09/aurora-postgresql-query-apache-iceberg-and-parquet/), [Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/query-iceberg-and-parquet-data.html).

## Availability and cost

Aurora PostgreSQL 17.11 or higher, and 18.6 or higher, including Aurora serverless. All commercial Regions and GovCloud (US). No additional charge: you pay the incremental Aurora compute and the S3 requests the queries consume.

The version floor is the first thing to establish. A customer on 15.x or 16.x cannot use this without a major version upgrade, which makes it an upgrade driver and brings the blue/green constraints in `upgrades.md` into scope.

## What it does

The engine is DuckDB, embedded in-process in the PostgreSQL server. Nothing separate to install or run. PostgreSQL parses and plans, then delegates execution to DuckDB.

- Foreign tables hold only schema and location. No data is copied into Aurora.

- `location` accepts an `s3://` URI, a Glue Data Catalog table ARN, or an S3 Tables ARN. With a Glue or S3 Tables ARN the format is detected from catalogue metadata, so `format` can be omitted. Schema is auto-inferred when the column list is empty.

- Joins between foreign tables and local Aurora tables run in one process and see the session's uncommitted writes, participating in the transaction like any other query. Entire plans, including those joins, can be pushed into the analytics engine.

- Predicate pushdown and column pruning use Parquet and Iceberg statistics to skip row groups and files. Frequently read S3 data is cached on the instance's local storage (NVMe or EBS) and shared across sessions.

- Iceberg time travel is supported: latest snapshot, a snapshot ID, or as of a timestamp.

- Materialise with `CREATE TABLE AS SELECT`, `CREATE MATERIALIZED VIEW AS SELECT`, `INSERT INTO ... SELECT`, and `MERGE INTO`. This replaces bulk-load pipelines with one SQL statement.

- Glue Data Catalog federation extends reach to any Iceberg REST Catalog (IRC)-compatible catalogue whose data is Iceberg in S3.

- Queries that exceed their memory budget spill to local storage and still complete.

Monitoring uses the normal tooling. CloudWatch reports cache hit rates, memory, disk spills and S3 activity. `EXPLAIN` and `EXPLAIN ANALYZE` show which parts run in the analytics engine. Time in the engine appears as the `Extension:AuroraAnalyticsExecute` wait event, so analytical queries show up in average active sessions in Database Insights and Performance Insights next to the OLTP workload.

## The four patterns it unlocks

1. **Data tiering.** Keep hot data in Aurora, move cold history to Iceberg or Parquet with the existing pipeline, and keep querying it through a foreign table. This shrinks the operational database, its storage cost and its backup footprint without losing query access to history. For a large time-partitioned table this is usually the highest-value use of the feature, and it is the answer to "our readings table is three billion rows and we only query the last quarter."

2. **Enriching operational queries.** Join live rows to lake history in one statement, with no reverse ETL to build or keep in sync.

3. **Agentic AI over operational plus historical data.** One PostgreSQL endpoint and standard SQL as the tool interface, so an agent reaches both without a second connection or a second credential.

4. **Replacing bulk-load pipelines.** `CREATE TABLE AS SELECT` from a foreign table instead of a loader. The docs recommend materialising into native tables for latency-sensitive paths.

## Best practice: run it on a dedicated reader

AWS documents this directly, and the prescription matches the reader-isolation pattern in `connectivity-and-proxy.md`:

- Run foreign table queries on a dedicated Aurora reader so they do not disturb OLTP on the writer.

- Reduce `shared_buffers` on that reader and raise `query_mem`, because foreign table queries do not use `shared_buffers`.

- Give it promotion tier 15. An analytics-tuned instance makes a poor writer if promoted.

- Connect analytics clients to the reader's instance endpoint or a custom endpoint. The cluster reader endpoint load-balances across all readers and will send foreign table queries to instances tuned for other workloads.

That last point is the familiar trap: the cluster reader endpoint (and RDS Proxy's read-only endpoint) cannot exclude an instance, so isolation comes from an Aurora custom endpoint with an exclusion list.

### Memory and concurrency

`aurora_analytics.query_mem` is the per-query ceiling, not memory reserved up front. Default is derived from instance memory:

```
query_mem = LEAST(48 GiB,
                  DBInstanceClassMemory * 12.5%,
                  DBInstanceClassMemory * 3.125% + 8 GiB)
```

Approximate defaults: ~2 GB on `db.r8gd.large` (16 GB), ~4 GB at xlarge, ~8 GB at 2xlarge, ~12 GB at 4xlarge, ~16 GB at 8xlarge, ~24 GB at 16xlarge.

Settable at parameter group, database, role, or session scope. Use the lowest scope that solves the problem. `ALTER ROLE dashboard_user SET aurora_analytics.query_mem = '8GB'` is the right shape for a mixed workload, and it also avoids the RDS Proxy session pinning that a `SET` in-session causes.

Concurrency guide: with default `shared_buffers`, keep the combined `query_mem` of concurrent queries within about 30% of instance memory. Estimate concurrent capacity as `(instance memory * 0.3) / query_mem`. Rising failure rates, memory above 90%, or latency climbing sharply with concurrency mean you have hit it. Fix by lowering `query_mem`, moving to a larger class, or bounding how many foreign table queries run at once.

On an instance shared with other workloads, keep `query_mem` low so foreign table queries do not starve the rest.

## Limitations that change designs

**Read-only.** `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE` and `COPY FROM` are unsupported on foreign tables. Modify the source files or the Iceberg table instead. Row locking clauses are accepted and have no effect, which is standard FDW behaviour.

**One Region of S3 data per query.** Cross-Region querying is supported, so a cluster in London can read a bucket in New York. What is not supported is two Regions inside one query, which makes this a restriction on cross-Region joins and not on cross-Region access.

**Unsupported types.** `JSONB`, `SERIAL`, arrays, network types, range types, geometric types and `XML` have no mapping. `JSONB` is the one that bites, because semi-structured event payloads are commonly stored that way. Flatten on the way into the lake.

**Naming.** Inferred column names cannot exceed 63 characters (`NAMEDATALEN`). A foreign table cannot hold two columns differing only in ASCII letter case. Fix both in the source data.

**Collation.** Only `C` and `ICU` collations on foreign table columns. libc collations such as `en_US` are not supported on the columns, though they work at expression level, which may reduce pushdown.

**No Lake Formation fine-grained access control.** Column-level, row-level and cell-level filters are not supported, and a table carrying a data filter fails the query outright, including during `IMPORT FOREIGN SCHEMA` (which runs in one transaction, so one filtered table blocks the whole import; exclude with `EXCEPT` or scope with `LIMIT TO`). Only a whole-table Lake Formation `SELECT` with no filter works. If a customer plans to enforce row-level access control in Lake Formation, this breaks the design. The alternatives are a separate Iceberg table containing only the permitted rows and columns, or whole-table access plus PostgreSQL privileges and views.

Related: Aurora reads S3 with the DB cluster's IAM role even for Lake Formation-governed tables, because Lake Formation does not vend credentials to Aurora. The role needs `s3:GetObject` on the data location or queries fail with S3 `AccessDenied` despite a valid Lake Formation grant.

**No S3 Multi-Region Access Points** as a foreign table location. Only `s3://` URIs, Glue table ARNs, and S3 Tables ARNs.

**No Redshift-native tables** through a Redshift federated catalogue in Glue, even with Iceberg-compatible access enabled, because they are not Iceberg or Parquet files in S3. Expose the data as S3-backed Iceberg or Parquet first.

**No PostgreSQL system columns** on foreign tables (`ctid`, `xmin`, `xmax`, `cmin`, `cmax`, `tableoid`).

**`security_barrier` views have no effect** on foreign table queries, though a plain view still limits what a role can select when you grant on the view.

**Cache is not persistent.** The on-disk read cache clears on instance restart or failover, and the first queries afterwards re-read from S3.

**Aurora serverless caveat.** Several resource-intensive analytical queries at once can exceed the rate at which the instance scales up. A high maximum ACU does not make concurrency free, which matters when recommending an Aurora serverless reader for unpredictable or LLM-generated query loads.

## Aurora Global Database

Replicates from primary to each secondary automatically:

- the `aurora_analytics` extension installation

- foreign table definitions (DDL)

Does not replicate, and must be provisioned per Region:

- the IAM role association to the DB cluster (`--feature-name AuroraAnalytics`)

- the IAM policy granting access to S3, Glue or S3 Tables

- VPC networking to reach those services

Required VPC endpoints in every Region: S3 gateway endpoint; Glue interface endpoint (Iceberg via Glue); STS interface endpoint (role credentials). Enable private DNS on the interface endpoints and allow inbound TCP 443 from the VPC CIDR.

**Foreign tables are Region-pinned.** The `location` and Region live in the table definition and replicate to every cluster, so every cluster reads from the same place. A secondary in another Region therefore reads cross-Region, paying transfer and latency, unless the table is repointed. For DR either accept cross-Region reads (only sound for a planned switchover where the original Region is healthy) or pre-stage a Region-local copy with S3 Cross-Region Replication and keep `ALTER FOREIGN TABLE ... OPTIONS (SET ...)` statements ready to repoint after a switchover or failover.

Immediately after a role is attached, or after an instance starts or is promoted, foreign table queries can briefly return `credential to access AWS service is unavailable`. Wait for role status **Active**. The read cache is neither persisted nor transferred across a switchover or failover.

## How to answer common questions

"Can Aurora query our data lake / S3 / Iceberg / S3 Tables?" Yes, on 17.11+ or 18.6+, through `aurora_analytics` foreign tables, joined to local tables in one query. Check the version before promising it.

"Our readings table is huge but we only query recent data." Tier it. Hot window in Aurora, history in Iceberg, one foreign table over the history, and the application keeps one connection. This beats both an unbounded partitioned table and a second analytics engine for the operational read path.

"Does tiering to Iceberg make Aurora a time-series database?" Partly, and be specific about which parts. It fixes storage (Parquet encodings against PostgreSQL heap plus index overhead is an order of magnitude), cold-data aggregation (vectorised columnar execution against a tuple-at-a-time executor), and everything that scales with table size: vacuum, bloat, cache hit ratio, snapshot and restore time, upgrade time. It does not fix three things. There is no continuous-aggregate equivalent, because PostgreSQL materialised views are full-refresh only, so incremental rollups become a pg_cron job appending each closed bucket. There is no time-series syntax, because PostgreSQL parses and plans before delegating to DuckDB, so the SQL must be valid PostgreSQL: `date_bin` covers fixed-width bucketing from PG14, but gap filling is a `LEFT JOIN generate_series` and there is no LOCF. And it does nothing for the hot window, which stays row-store. Ask which time range the painful query covers before recommending it; recent-window aggregation at high concurrency needs a purpose-built engine, not this.

Mechanically, there is no export-partition-to-Iceberg feature and foreign tables are read-only, so do not design an Aurora-to-Iceberg pipeline. Produce the lake copy from whatever stream or CDC feed already exists, then detach and drop the Aurora partition. If rows get corrected after the fact, the lake needs a periodic `MERGE` or the queries need to dedupe to the latest version.

"Do we still need ClickHouse / Athena / Redshift?" Possibly, and do not oversell this feature. DuckDB runs in-process on the Aurora instance and shares its CPU and memory with the OLTP workload, concurrency is bounded by `query_mem` against instance memory, and a dedicated purpose-built engine still wins for large-scale concurrent aggregation and for BI fan-out. The right framing is that Aurora can now serve the operational long-tail query without reverse ETL, which removes a pipeline and not necessarily an engine.

"S3 Tables or plain Iceberg on S3?" Aurora reads both, plus a Glue table ARN, so for Aurora alone S3 Tables is fine and brings managed maintenance. If another engine also has to read the same copy, check that engine first. ClickHouse, for example, documents Glue, Unity, Hive and Iceberg REST catalogues for its `DataLakeCatalog` engine and does not document S3 Tables at all, so an S3 Tables choice can strand a second reader. The safer default for a shared lake copy is Iceberg on a standard S3 bucket registered in the Glue Data Catalog, with the Glue table optimiser enabled for compaction, snapshot retention and orphan file deletion (Parquet only). That keeps managed maintenance without narrowing the reader set.

"Can we write back to the lake from Aurora?" No. Foreign tables are read-only.

"Can we enforce row-level security on the lake data?" Not through Lake Formation. Use a pre-filtered Iceberg table, or PostgreSQL privileges and views over a whole-table grant.
