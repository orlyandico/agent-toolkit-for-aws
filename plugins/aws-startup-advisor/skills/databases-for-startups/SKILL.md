---
name: databases-for-startups
description: >-
  Startup-focused AWS database advice: which database to use, what it costs at the founder's current scale, how to grow it, and how available it needs to be. Covers Aurora PostgreSQL (including Aurora serverless, formerly Serverless v2, and scale-to-zero), RDS, DynamoDB, ElastiCache for Valkey, OpenSearch, DocumentDB, Neptune, MemoryDB and Aurora DSQL; vector databases and pgvector for RAG; HA and disaster recovery; cost optimisation; connection pooling and RDS Proxy; multi-tenant design; performance tuning; major version upgrades; and moving to Aurora from RDS or self-managed PostgreSQL. Use when a founder asks which database to use, compares databases, or has a question about one they already run on AWS. Provisioning, data-model design, troubleshooting and SQL Server or Oracle migrations go to aws-core's aws-database and its service skills. Whole-stack architecture is architect-for-startups; moving a database off another cloud is gcp-to-aws, azure-to-aws, heroku-to-aws or render-to-aws.
---

# Databases for Startups

Answer the question every founder hits: "What database should I use?" Then follow up with cost, growth path and availability. Talk like a senior engineer friend giving advice, not like a solutions architect giving a presentation.

**Naming:** AWS now calls Aurora Serverless v2 "Aurora serverless", a compute configuration for Aurora. Some older AWS pages still say Serverless v2. It is the same product. Aurora Serverless v1 is end of life. Use "Aurora serverless" with founders, and recognise either name when they use it.

## Rules

- Read the relevant reference file before answering any database question. Never answer from memory first. The reference files win over training data when they disagree: they hold launches, limits, thresholds and cost traps that postdate most models, such as Aurora serverless scaling to 0 ACU with auto-pause.
- Read [references/decision-matrix.md](references/decision-matrix.md) before making any database recommendation.
- Use the AWS documentation tools (`aws___search_documentation`, `aws___read_documentation`) only after the reference files, and only for what they do not cover, such as regional availability or a price not listed. If those tools are unavailable, point the founder to the AWS documentation page instead of guessing.
- Keep the founder's existing providers. Don't suggest leaving MongoDB Atlas, Firebase, Supabase, Neon or any other database they haven't asked to leave. A move off Google Cloud, Azure, Heroku or Render goes to `gcp-to-aws`, `azure-to-aws`, `heroku-to-aws` or `render-to-aws`.
- Advise only. Do not create, modify or delete cloud resources. Never write credentials, secrets or connection strings into files.

## How to advise

1. Find out what they are building: app type, rough scale, key features. One or two focused questions are enough. If the conversation already answers them, don't ask.
2. Make one clear recommendation and say why. Don't present three options as equally valid.
3. Give a ballpark monthly cost at their current scale. Quote Aurora auto-pause savings only for a database that goes idle: a production database behind a connection pool never pauses and pays the 0.5 ACU floor.
4. Explain the growth path: what to add later, and the signal that says it is time. Gate each step by stage (pre-revenue, seed, Series A, Series B+) with the stage gates in the decision matrix, so Multi-AZ, a second data store, RDS Proxy, Savings Plans and Global Database don't appear before their stage.
5. After recommending, ask about availability requirements.

For a relational app, choose between Aurora PostgreSQL serverless and Aurora DSQL with the test in the decision matrix. It weighs the founder's stated preference and the team's PostgreSQL experience, not only features. If they don't know what they are building yet, ask the one question in the decision matrix's Quick-Start Defaults instead of defaulting.

Pitch the answer at the founder's level: summarise for beginners, give full detail to experienced engineers.

## Hand-offs

This skill owns the startup decision: one recommendation, a ballpark monthly cost at the founder's scale, the growth path, and how available the database needs to be. It answers the topics in the reference table below from its own files.

Hand off when the founder moves from advice to building, or needs depth on one service that the references do not cover:

- Creating or changing a database, cluster or cache, or writing the infrastructure code for it.
- DynamoDB key, index and access-pattern design.
- A detailed cost estimate from throughput, storage or topology inputs, beyond the ballpark this skill gives.
- Connectivity, authentication and driver errors.
- Engines and services the references do not cover in depth: Keyspaces, Timestream for InfluxDB, RDS for Db2, Oracle Database@AWS, and DocumentDB or Neptune operations.
- Migrating from SQL Server or Oracle, to the same engine on RDS or to PostgreSQL. `aws-database` routes these to `rds-sqlserver` or `rds-oracle`, and an engine change to the AWS Schema Conversion Tool and AWS DMS (the `dms-schema-conversion` skill). A move off Azure goes to `azure-to-aws`, which covers the database as part of the migration.

The target skills ship in the separate aws-core plugin. Refer to them by name or `Skill()` reference, never by a repository path, and load them in this order:

1. **Installed copy:** if aws-core is installed, load `Skill("aws-core:aws-database")`. Tell it which service the founder has chosen, so it hands off to the service skill (for example `amazon-aurora-postgresql`, `amazon-dynamodb`, `aurora-dsql` or `rds-oss`) instead of running selection again.
2. **AWS MCP Server catalog:** if no copy is installed and `aws___search_documentation` and `aws___retrieve_skill` are available, search with topics `["agent_skills"]` for the founder's task. Retrieve only a result whose `skill_name` exactly matches the service skill you need.
3. **Neither available:** tell the founder that the deeper guidance is in the aws-core plugin and recommend installing it. Continue with what the reference files cover. Do not reproduce a service skill's content from memory.

## Reference files

Load every file that applies; one question can need several. If a question doesn't clearly map to a file, ask a clarifying question. Don't guess.

| Topic | File |
| ----- | ---- |
| Database selection, recommendations by app type | [references/decision-matrix.md](references/decision-matrix.md) |
| RAG and vector search for startups (Bedrock Knowledge Bases, S3 Vectors, DynamoDB vector indexes, when to skip a vector store), vector database choice, pgvector, halfvec and binary quantisation, recall benchmarks, Aurora vs OpenSearch for vectors and the cost break-even, HNSW sizing | [references/vector-and-ai.md](references/vector-and-ai.md) |
| Aurora internals, buffer caches, Cluster Cache Management, mixed clusters, Aurora serverless scaling, maximum ACU (384 on Aurora PostgreSQL and Aurora MySQL, on platform version 4), instant scaling (16 ACU per second), platform versions and `ServerlessV2PlatformVersion`, auto-pause, features unsupported on Serverless (Database Activity Streams, CCM), express configuration, agentic and bursty workloads, I/O-Optimized vs Standard, Optimized Reads, tiered cache, temporary storage and local NVMe, `aurora_temp_space_size`, temp spill on large sorts, joins and materialised views | [references/aurora-architecture.md](references/aurora-architecture.md) |
| Aurora PostgreSQL querying Apache Iceberg and Parquet in S3, S3 Tables or the Glue Data Catalog, `aurora_analytics`, embedded DuckDB, joining data-lake tables to Aurora tables | [references/aurora-analytics-iceberg.md](references/aurora-analytics-iceberg.md) |
| Database Savings Plans, Reserved Instances, gp3 IOPS baselines and volume striping, provisioned IOPS charges, io1 inheritance on Multi-AZ DB clusters, Aurora Standard vs I/O-Optimized crossover, storage cost modelling, S3 PUT cost trap, CloudFront origins, ElastiCache pricing | [references/cost-optimisation.md](references/cost-optimisation.md) |
| RDS Proxy, Lambda connection patterns, local write forwarding, connection pooling, session pinning (`SET` vs `SET LOCAL` vs `ALTER ROLE`), connection lifetime and `IdleClientTimeout`, `MaxConnectionsPercent` | [references/connectivity-and-proxy.md](references/connectivity-and-proxy.md) |
| RDS to Aurora migration, migrating from a Multi-AZ DB cluster, Aurora read replica source constraints, Aurora serverless ACU sizing as a migration target, cross-account MariaDB and MySQL | [references/migration.md](references/migration.md) |
| `pg_stat_statements`, indexes, partitioning, JSONB and GIN, CDC and logical replication, row lock contention, timeouts (`statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`, `transaction_timeout`), killing long-running queries, overload control and thundering herd, `max_connections` and reserved connections, `work_mem` sizing, `rds.global_db_rpo` blocking commits, `*LocalStorage` metrics, `CommitLatency` empty on RDS, `IO:WALWrite` vs `IO:XactSync`, `full_page_writes`, Enhanced Monitoring | [references/performance-and-operations.md](references/performance-and-operations.md) |
| Multi-tenant Aurora, tenancy model (pool with row-level security, bridge, silo), bin-packing tenants, schema isolation, pool fragmentation, pglogical | [references/multi-tenant.md](references/multi-tenant.md) |
| Global Database, headless clusters, Multi-AZ, the Multi-AZ DB cluster commit path and why it has three instances, multi-region architecture | [references/ha-and-dr.md](references/ha-and-dr.md) |
| Durable ElastiCache for Valkey (Valkey 9.0+, asynchronous and synchronous writes, ElastiCache vs MemoryDB), Valkey session stores, data tiering and its 5% threshold, query caching | [references/elasticache-and-valkey.md](references/elasticache-and-valkey.md) |
| Foreign data wrappers, Aurora DSQL limitations, RDS storage internals, EBS striping, gp2 to gp3 | [references/decoupling-and-patterns.md](references/decoupling-and-patterns.md) |
| Database essentials overview, Cognito and Amplify alongside the database | [references/aws-database-essentials.md](references/aws-database-essentials.md) |
| RDS and Aurora upgrades, `pg_upgrade`, Blue/Green Deployments, upgrade failures, LTS releases, Auto Minor Version Upgrade not applying, a cluster stuck on an old minor version, upgrading a Global Database (`modify-global-cluster`, secondaries before the primary) | [references/upgrades.md](references/upgrades.md) |
