# RDS & Aurora — Startup-Specific Guidance

This file covers the default relational pick. For database questions beyond it (choosing between engines, HA and DR, Serverless v2 scaling and auto-pause, vector search, connection pooling, migrations, upgrades, performance tuning), load the [`databases-for-startups`](../../databases-for-startups/SKILL.md) skill.

## The Startup Database Decision

**PostgreSQL is the default database for startups: Aurora PostgreSQL Serverless v2, or Aurora DSQL.** Choose between the two with the test in `databases-for-startups` (its decision matrix, "Aurora PostgreSQL serverless or Aurora DSQL"), which weighs stated requirements, then the founder's preference, then the team's PostgreSQL experience. Aurora PostgreSQL Serverless v2 gives you:

- Familiar SQL with full query flexibility (critical when access patterns are unknown)
- Scale to zero: with a 0 ACU minimum, an idle instance auto-pauses and you pay only for storage. While it runs, the 0.5 ACU floor costs ~$44/month
- Auto-scaling during traffic spikes without capacity planning
- No DBA required until Series B

**Use Aurora DSQL when:**

- There must be no single writer, or no engine version upgrades to schedule
- Writes must be active in more than one Region
- The team wants no instances, no VPC and no failover to manage, and can write idempotent writes that retry on conflict (DSQL uses optimistic concurrency)
- The stack is serverless (Lambda, IAM auth) with spiky traffic, where instant scale-to-zero with no resume delay matters

**Stay on Aurora PostgreSQL when** the app needs an extension such as pgvector or PostGIS, a consumer of PostgreSQL logical replication (Debezium, pglogical, Zero-ETL), transactions that modify more than 3,000 rows, or standard PostgreSQL tooling unchanged. DSQL now supports foreign keys, PL/pgSQL functions and procedures, and triggers, so those are no longer reasons to avoid it.

**Use plain RDS (not Aurora) when:**

- The database is always connected, so it never pauses, and budget is extremely tight: `db.t4g.micro` RDS PostgreSQL costs ~$12/month vs ~$44/month for Aurora Serverless v2 running at 0.5 ACU
- You need Oracle or SQL Server (Aurora doesn't support these)
- Your database will stay small (<50GB) with low connection counts

## Startup Cost Traps

1. **Paying the 0.5 ACU floor on databases that sit idle**: a 0.5 ACU minimum bills ~$44/month whether or not anyone connects. Set the minimum to 0 ACU and each instance auto-pauses after 5 idle minutes (configurable up to a day), with no instance-capacity charge while paused; storage is still billed. Auto-pause needs Aurora PostgreSQL 16.3, 15.7, 14.12 or 13.15 or later, or Aurora MySQL 3.08.0 or later. Any open user connection keeps the instance awake, and so does RDS Proxy, logical replication or being a Global Database primary. That makes 0 ACU the right floor for dev, staging, preview and internal-tool databases. A production database behind an app server with a connection pool never pauses, so it pays the 0.5 ACU floor, and there RDS `db.t4g.micro` at ~$12/month is cheaper. Resume takes up to about 15 seconds (budget 15-30), so set client connect timeouts above 15 seconds with retries. See [Aurora Serverless v2 auto-pause](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html).

2. **Multi-AZ on day one**: Multi-AZ doubles your database cost. At pre-PMF with no revenue, single-AZ + automated daily snapshots is an acceptable risk. Your "HA plan" is: restore from snapshot (10-30 min downtime). Add Multi-AZ when you have paying customers with uptime expectations.

3. **RDS Proxy when you don't need it**: $18/month minimum per proxy. Only needed for Lambda→RDS connections (Lambda's connection storm problem). If your app uses containers with connection pooling (HikariCP, pgBouncer), skip RDS Proxy entirely.

4. **Oversized instances "for headroom"**: Startups provision `db.r6g.large` ($140/month) when `db.t4g.medium` ($48/month) with 2 vCPU/4GB handles their workload fine. Start with the smallest `t4g` class that has enough memory for your working set. Upsize takes <10 minutes with minimal downtime.

5. **Read replicas before you need them**: Each Aurora Serverless v2 reader adds ~$44/month while it runs at the 0.5 ACU floor. Don't add replicas until: (a) you've confirmed reads are the bottleneck via Performance Insights, and (b) your read traffic exceeds what the writer can handle. Most startups need 0 read replicas until post-Series A.

6. **Snapshot retention at 35 days**: Default is 7 days, but teams set 35 days "for safety." At 100GB database, that's ~$23/month in backup storage vs ~$5/month for 7 days. Right-size retention to your actual compliance needs.

## Stage-Specific Recommendations

### Pre-PMF (minimal spend, maximum flexibility)

- **RDS PostgreSQL `db.t4g.micro`** (~$12/month) for an always-connected production database, OR **Aurora Serverless v2** with a 0 ACU minimum (storage only while paused, ~$44/month for each month it runs continuously at 0.5 ACU)
- Non-production databases (dev, staging, preview branches): Aurora Serverless v2 at a 0 ACU minimum, so they cost storage only while idle
- Single-AZ, automated daily snapshots
- `gp3` storage (20GB minimum, auto-extends)
- No read replicas, no RDS Proxy
- Password in Secrets Manager with `--manage-master-user-password`
- Total cost: $12-50/month
- **Or Aurora DSQL**, when the test above picks it: the first 100,000 DPUs and 1 GB of storage each month are free, and an idle cluster consumes no DPUs. Beyond the free tier it bills bytes read and written, so estimate it from real row sizes and index counts, not request counts

### Post-PMF / Series A (real users, need reliability)

- **Aurora Serverless v2** with 0.5-8 ACU range (handles spikes without pre-provisioning)
- Enable Multi-AZ (add one reader in a second AZ — doubles as HA AND read scaling)
- Enable Performance Insights (free tier covers 7 days retention)
- Add RDS Proxy only if using Lambda for API handlers
- Enable deletion protection
- Total cost: $100-300/month

### Scale (Series B+, >$500/month database)

- Evaluate Aurora Provisioned vs Serverless v2 — provisioned is cheaper for sustained high load
- Aurora Global Database if you need multi-region reads or DR
- Blue/Green deployments for zero-downtime major version upgrades
- Consider Reserved Instances for Aurora provisioned (1-year, up to 30% savings)

## Counterintuitive Startup Advice

- **Match the floor to whether the database ever goes idle.** At pre-PMF you might have 5 services each needing a database. If all 5 stay connected around the clock, 5 × Aurora at 0.5 ACU = $220/month vs 5 × RDS `db.t4g.micro` = $60/month, so start with RDS and move a database to Aurora when it needs auto-scaling or high availability. If most of them are dev, staging or internal tools that sit idle, Aurora Serverless v2 at a 0 ACU minimum costs storage only while paused and undercuts RDS, which bills every hour it runs.

- **PostgreSQL, always PostgreSQL.** Aurora DSQL is PostgreSQL-compatible, so it counts. Even if your team knows MySQL better. PostgreSQL has: better JSON support (replace MongoDB), full-text search (replace Elasticsearch for simple cases), PostGIS (location queries), and a richer extension ecosystem. This flexibility reduces the number of databases you need.

- **Single-AZ is fine until you have SLAs.** The "always use Multi-AZ in production" guidance assumes production means "paying customers with contractual uptime." If your production means "100 beta users who'll understand 10 minutes of downtime," save the money.

- **Connection pooling in your app, not RDS Proxy.** PgBouncer sidecar or built-in pooling (HikariCP for Java, Prisma for Node.js) is free and runs co-located with your app. RDS Proxy's value is specifically for Lambda's thousands-of-ephemeral-connections problem.

## When to Evaluate Alternatives

| Signal                                                     | Direction                                              |
| ---------------------------------------------------------- | ------------------------------------------------------ |
| Single table with >10K writes/sec, simple key-value access | DynamoDB for that table                                |
| Multi-Region writes, or no single writer                   | Aurora DSQL                                            |
| Need sub-10ms reads on hot data                            | DynamoDB or ElastiCache in front of Aurora             |
| Full-text search beyond PostgreSQL's capabilities          | OpenSearch for search, keep Aurora as source of truth  |
| Time-series data (metrics, IoT) growing unbounded          | Timestream or InfluxDB                                 |
| Monthly database cost > $2K, mostly reads                  | Consider read replicas + Aurora Global if multi-region |

## Credits-Specific Guidance

- RDS/Aurora instance hours are covered by credits. During credits: use Aurora Serverless v2 with a generous ACU range — let it auto-scale without worrying about cost.
- **Critical warning**: when credits expire, Aurora Serverless v2 with a 0.5-64 ACU range can surprise you with a $500+ first bill if it scaled up during a traffic spike. Set `max ACU` conservatively (4-8 ACU) unless you know your peak load.
- Multi-AZ costs double — enable during credits to test failover behavior, but be aware it doubles your post-credits cost.
- Snapshot storage accumulates outside of instance costs. Clean up manual snapshots before credits expire.
