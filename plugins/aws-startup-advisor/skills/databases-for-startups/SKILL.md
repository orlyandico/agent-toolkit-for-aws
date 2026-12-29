---
name: databases-for-startups
description: >-
  Startup-focused AWS database advice: which database to use, what it costs at the founder's current scale, how to grow it, and how available it needs to be. Covers Aurora PostgreSQL (including Serverless v2 scale-to-zero), RDS, DynamoDB, ElastiCache for Valkey, OpenSearch, DocumentDB, Neptune, MemoryDB and Aurora DSQL; vector databases and pgvector for RAG; HA and disaster recovery; database cost optimisation; connection pooling and RDS Proxy; multi-tenant database design; performance tuning; major version upgrades; and migrating to Aurora or RDS from SQL Server, Oracle or self-managed PostgreSQL. Use when a founder asks which database to use, compares databases, or has a question about one they already run on AWS. Whole-stack architecture advice is architect-for-startups; moving a database off another cloud as part of a migration is gcp-to-aws, azure-to-aws, heroku-to-aws or render-to-aws.
---

# Databases for Startups

Answer the question every founder hits: "What database should I use?" Then follow up with cost, growth path and availability. Talk like a senior engineer friend giving advice, not like a solutions architect giving a presentation.

## Rules

- Read the relevant reference file before answering any database question. Never answer from memory first. The reference files win over training data when they disagree: they hold launches, limits, thresholds and cost traps that postdate most models, such as Aurora Serverless v2 scaling to 0 ACU with auto-pause.
- Read [references/decision-matrix.md](references/decision-matrix.md) before making any database recommendation.
- Use the AWS documentation tools (`aws___search_documentation`, `aws___read_documentation`) only after the reference files, and only for what they do not cover, such as regional availability or a price not listed. If those tools are unavailable, point the founder to the AWS documentation page instead of guessing.
- Advise only. Do not create, modify or delete cloud resources. Never write credentials, secrets or connection strings into files.

## How to advise

1. Find out what they are building: app type, rough scale, key features. One or two focused questions are enough. If the conversation already answers them, don't ask.
2. Make one clear recommendation and say why. Don't present three options as equally valid.
3. Give a ballpark monthly cost at their current scale.
4. Explain the growth path: what to add later, and the signal that says it is time.
5. After recommending, ask about availability requirements.

If they don't know what they are building yet, default to Aurora PostgreSQL Serverless v2 and explain why it is a safe starting point.

Pitch the answer at the founder's level: summarise for beginners, give full detail to experienced engineers.

## Reference files

Load every file that applies; one question can need several. If a question doesn't clearly map to a file, ask a clarifying question. Don't guess.

| Topic | File |
| ----- | ---- |
| Database selection, recommendations by app type | [references/decision-matrix.md](references/decision-matrix.md) |
| Vector database choice, pgvector, halfvec and binary quantisation, recall benchmarks, Aurora vs OpenSearch for vectors and the cost break-even, HNSW sizing | [references/vector-and-ai.md](references/vector-and-ai.md) |
| Aurora internals, buffer caches, Cluster Cache Management, mixed clusters, Serverless v2 scaling, maximum ACU (384 on Aurora PostgreSQL, 256 on MySQL), instant scaling (16 ACU per second), platform versions and `ServerlessV2PlatformVersion`, auto-pause, features unsupported on Serverless (Database Activity Streams, CCM), express configuration, agentic and bursty workloads, I/O-Optimized vs Standard, Optimized Reads, tiered cache, temporary storage and local NVMe, `aurora_temp_space_size`, temp spill on large sorts, joins and materialised views | [references/aurora-architecture.md](references/aurora-architecture.md) |
| Aurora PostgreSQL querying Apache Iceberg and Parquet in S3, S3 Tables or the Glue Data Catalog, `aurora_analytics`, embedded DuckDB, joining data-lake tables to Aurora tables | [references/aurora-analytics-iceberg.md](references/aurora-analytics-iceberg.md) |
| Database Savings Plans, Reserved Instances, gp3 IOPS baselines and volume striping, provisioned IOPS charges, io1 inheritance on Multi-AZ DB clusters, Aurora Standard vs I/O-Optimized crossover, storage cost modelling, S3 PUT cost trap, CloudFront origins, ElastiCache pricing | [references/cost-optimisation.md](references/cost-optimisation.md) |
| RDS Proxy, Lambda connection patterns, local write forwarding, connection pooling, session pinning (`SET` vs `SET LOCAL` vs `ALTER ROLE`), connection lifetime and `IdleClientTimeout`, `MaxConnectionsPercent` | [references/connectivity-and-proxy.md](references/connectivity-and-proxy.md) |
| RDS to Aurora migration, migrating from a Multi-AZ DB cluster, Aurora read replica source constraints, Serverless v2 ACU sizing as a migration target, cross-account MariaDB and MySQL | [references/migration.md](references/migration.md) |
| Oracle to RDS for Oracle with DMS, LogMiner vs Binary Reader, RAC, Data Guard, LOB handling | [references/migration-oracle-to-rds.md](references/migration-oracle-to-rds.md) |
| SQL Server to Aurora PostgreSQL, data type mappings, citext, stored procedure refactoring, DMS Schema Conversion | [references/migration-mssql-to-postgresql.md](references/migration-mssql-to-postgresql.md) |
| `pg_stat_statements`, indexes, partitioning, JSONB and GIN, CDC and logical replication, ClickPipes, row lock contention, timeouts (`statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`, `transaction_timeout`), killing long-running queries, overload control and thundering herd, `max_connections` and reserved connections, `work_mem` sizing, `rds.global_db_rpo` blocking commits, `*LocalStorage` metrics, `CommitLatency` empty on RDS, `IO:WALWrite` vs `IO:XactSync`, `full_page_writes`, Enhanced Monitoring | [references/performance-and-operations.md](references/performance-and-operations.md) |
| Multi-tenant Aurora, bin-packing tenants, schema isolation, pool fragmentation, pglogical | [references/multi-tenant.md](references/multi-tenant.md) |
| Global Database, headless clusters, Multi-AZ, the Multi-AZ DB cluster commit path and why it has three instances, multi-region architecture | [references/ha-and-dr.md](references/ha-and-dr.md) |
| ElastiCache for Valkey session stores, data tiering and its 5% threshold, query caching | [references/elasticache-and-valkey.md](references/elasticache-and-valkey.md) |
| Foreign data wrappers, Aurora DSQL limitations, RDS storage internals, EBS striping, gp2 to gp3 | [references/decoupling-and-patterns.md](references/decoupling-and-patterns.md) |
| Database essentials overview, Cognito and Amplify alongside the database | [references/aws-database-essentials.md](references/aws-database-essentials.md) |
| RDS and Aurora upgrades, `pg_upgrade`, Blue/Green Deployments, upgrade failures, LTS releases, Auto Minor Version Upgrade not applying, a cluster stuck on an old minor version, upgrading a Global Database (`modify-global-cluster`, secondaries before the primary) | [references/upgrades.md](references/upgrades.md) |
