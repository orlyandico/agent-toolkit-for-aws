# Database Migration Paths

RDS to Aurora migration, cross-account MariaDB/MySQL migration, PostgreSQL version upgrades.

## 8. RDS to Aurora migration paths

### Option A: Snapshot migration (fastest)

1. Create snapshot of RDS PostgreSQL
2. Migrate snapshot directly to Aurora PostgreSQL (can upgrade version in same operation)
3. Update application connection string
4. Keep original RDS as backup for 24-48 hours

When restoring from snapshot, you can upgrade the version in a single operation. The restore process runs upgrade prechecks automatically.

Downtime: 30-60 minutes (snapshot creation + Aurora restore).

### Option B: Aurora read replica (minimal downtime)

1. Upgrade RDS to target PostgreSQL version first
2. Create Aurora read replica from upgraded RDS
3. Wait for replication lag = 0
4. Promote Aurora read replica

Constraint: Aurora read replicas must be the same major version as the source RDS instance. For cross-version migration, upgrade RDS first.

Downtime: 1-2 minutes (promotion).

### Important considerations

- Unlogged tables are not replicated to Aurora read replica; must be manually recreated after promotion
- Check for unlogged tables: `SELECT schemaname, tablename FROM pg_tables WHERE relpersistence = 'u';`
- Keep source RDS running until Aurora validated
- Take snapshot of Aurora immediately after promotion

References:

- [Migrating data to Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Migrating.html)
- [Migration using Aurora read replica](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Migrating.RDSPostgreSQL.Replica.html)
- [Migration using snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Migrating.RDSPostgreSQL.Import.Console.html)
- [Restoring from a DB cluster snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-restore-snapshot.html)

### Migrating from a Multi-AZ DB cluster (not a DB instance)

**You cannot create an Aurora read replica directly from a Multi-AZ DB
cluster**, so Option B above does not apply to one. The distinction is which API
call you use, and it is easy to miss:

| Call | Creates | Accepts a Multi-AZ DB cluster as source? |
|---|---|---|
| `create-db-instance-read-replica --source-db-cluster-identifier` | an RDS **DB instance** replica | **Yes.** Up to 15, same-Region only, cluster must have backups enabled |
| `create-db-cluster --replication-source-identifier` | an **Aurora** cluster replica | Not documented. Every authoritative source specifies a DB *instance* |

There is no explicit prohibition to quote, only the consistent absence of a
Multi-AZ DB cluster from every list of valid Aurora-replica sources. Treat it as
unsupported and confirm in the console before planning around it: the "Create
Aurora read replica" action should simply not appear on a Multi-AZ DB cluster.

Routes that do work, in order of preference:

1. **Snapshot restore.** Restore a Multi-AZ DB cluster snapshot straight into an
   Aurora PostgreSQL cluster, upgrading minor version in the same operation if
   wanted. For a small dataset this is the right answer and everything below is
   overkill.
2. **Two-hop replica chain**, if a maintenance window genuinely cannot be had:
   cluster to RDS DB instance read replica (supported, no production downtime),
   then Aurora read replica of that instance, then promote. Prove it on
   non-production first, because cascading into an Aurora read replica is not
   documented as supported.
3. **Logical replication.** RDS documents both "Setting up PostgreSQL logical
   replication with Multi-AZ DB clusters" and external replication from
   clusters, so replicating into a new Aurora cluster sidesteps the
   replica-source question entirely. More moving parts than a snapshot restore.
4. **DMS.** The heaviest option. No reason to reach for it at small data sizes.

Two cluster limitations that constrain planning:

- **You cannot copy a snapshot of a Multi-AZ DB cluster**, so you cannot seed a
  cross-Region target from one by snapshot copy either.
- A cluster snapshot **can** be restored to a Single-AZ or Multi-AZ DB
  *instance* deployment, which is the documented escape hatch back into the
  ordinary instance-based toolchain.

**The instance class changes family, and that is not a downgrade.** Multi-AZ DB
clusters only support NVMe `d`-suffix classes because the local NVMe *is* the
commit path. Aurora has no equivalent use for local NVMe in its commit path,
since durability comes from the storage-layer quorum, so Aurora classes are
plain `db.r7g` / `db.r8g` / `db.serverless` with no `d` variant. Losing the `d`
suffix is moving to a different durability mechanism rather than losing a
capability. Practically, class selection is part of the migration rather than a
separate modernisation step, and `db.r8g` and `db.serverless` both clear the
Database Savings Plan generation bar that `db.m5d` fails.

**Sizing warning on serverless as the target.** One ACU is approximately
2 GiB of memory. Sizing SV2 from a cost model rather than from the source's
memory in use is a common and expensive mistake: check `FreeableMemory` on the
source first, and note that `max_connections` on SV2 derives from the *maximum*
ACU and is held constant, so a generous ceiling costs nothing while idle. On a
flat, predictable workload with a held connection pool there is no variability
for serverless to harvest, and a provisioned Graviton class is usually both
cheaper and safer. Compare against provisioned before recommending SV2.

**The ceiling is no longer the constraint, but two capabilities are.** Aurora
Aurora serverless now reaches 384 ACU on both engines, roughly 768 GiB of memory, on
platform version 4 with a qualifying engine version: PostgreSQL 18.4, 17.10,
16.14, 15.18 or 14.23, and since 23 November 2026 MySQL 3.14.0 or 8.4.10. So
"the source is too big for serverless" is rarely true, including for a MySQL
target. What does rule SV2 out
as a migration target is capability: **Database Activity Streams and Cluster
Cache Management are unsupported on Aurora Serverless.** For a regulated
customer who needs a tamper-proof audit stream, that forces provisioned
instances regardless of the sizing arithmetic, and it is worth establishing
before any SV2 target is modelled.

References:

- [Limitations of Multi-AZ DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts.Limitations.html)
- [Replication with Multi-AZ DB clusters](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-replica.html)

## 9. Cross-account RDS MariaDB/MySQL migration

### Recommended approach: snapshot + binlog replication

This is the official AWS-recommended method for cross-account RDS migration. It avoids DMS limitations with MyISAM tables, LOB columns without primary keys, generated columns, and partitioned tables.

### Why DMS is problematic for MyISAM workloads

- DMS CDC requires primary keys or unique constraints to track changes
- Adding primary keys to live MyISAM tables takes exclusive write locks (table-level locking)
- DMS full load uses mydumper with `FLUSH TABLES WITH READ LOCK`, blocking writes during dump
- DMS cannot replicate generated columns directly
- DMS won't recreate partition structures

### Binlog replication advantages

- No primary keys required
- No schema modifications needed
- Generated columns auto-calculated from base column changes
- Partition structures included in snapshot
- LOB/BLOB columns replicate normally

### Implementation steps

Note: MySQL 8.0.23+ uses SOURCE/REPLICA terminology. For older versions, use the legacy commands shown in parentheses. RDS procedure names (`mysql.rds_set_external_master`, `mysql.rds_start_replication`) are fixed API names and cannot be renamed.

1. Enable binlog retention on source: `CALL mysql.rds_set_configuration('binlog retention hours', 72);`
2. Create replication user with `REPLICATION REPLICA` privileges (or `REPLICATION SLAVE` on MySQL < 8.0.23)
3. Capture binlog position: `SHOW BINARY LOG STATUS;` (or `SHOW MASTER STATUS;` on MySQL < 8.0.23)
4. Take snapshot immediately after capturing position
5. Share snapshot cross-account (share KMS key if encrypted)
6. Restore snapshot in target account
7. Configure replication on target:

   ```sql
   CALL mysql.rds_set_external_master(
     '<source_endpoint>', 3306, 'repl_user', '<password>',
     '<binlog_file>', <position>, 0
   );
   CALL mysql.rds_start_replication();
   ```

8. Monitor: `SHOW REPLICA STATUS\G` (or `SHOW SLAVE STATUS\G` on MySQL < 8.0.23). Check the `Seconds_Behind_Source` (or `Seconds_Behind_Master`) replication lag column.
9. Cutover: Stop writes, wait for sync, stop replication, switch application

### GTID note

GTID-based replication is not supported with MyISAM tables. Use binary log position-based replication.

### Network connectivity

Requires VPC Peering or Transit Gateway between accounts. Security groups must allow MySQL/MariaDB traffic (port 3306). Enable SSL for the replication connection after configuring external replication:

```sql
CALL mysql.rds_stop_replication;
CALL mysql.rds_set_external_master_with_auto_position(
  '<source_endpoint>', 3306, 'repl_user', '<password>', 1
);
CALL mysql.rds_start_replication;
```

Alternatively, if using binlog position-based replication, add SSL after step 7:

```sql
-- MySQL 8.0.23+ (recommended):
STOP REPLICA;
CHANGE REPLICATION SOURCE TO SOURCE_SSL=1;
START REPLICA;

-- MySQL < 8.0.23 (legacy):
STOP SLAVE;
CHANGE MASTER TO MASTER_SSL=1;
START SLAVE;
```

References:

- [AWS Support Knowledge Center - Cross-Account RDS MySQL Migration](https://aws.amazon.com/premiumsupport/knowledge-center/rds-mysql-cross-region-replica/)
- [MySQL GTID Restrictions](https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/replication-gtids-restrictions.html)

## 10. PostgreSQL version upgrade considerations

### 13 to 14 (safe)

- Django 5.1 supports PostgreSQL 13+; Django 4.2 LTS supports PostgreSQL 12+
- No breaking changes affecting Django applications
- Recommended to avoid extended support costs

### 13 to 17 (not recommended without thorough testing)

Breaking changes in PostgreSQL 17:

- `search_path` changes: Functions in expression indexes and materialised views must explicitly specify search paths
- Interval parsing: `ago` keyword only allowed at end of interval values
- `old_snapshot_threshold` removed
- System catalogue renames: pg_stat views have renamed columns (raw SQL queries against these views will break)
- Maintenance function behaviour changes for ANALYZE, CLUSTER, CREATE INDEX, REINDEX, VACUUM

Testing requirements: All custom SQL queries, expression indexes with custom functions, third-party package compatibility.

References:

- [PostgreSQL 17 Release Notes](https://www.postgresql.org/docs/current/release-17.html)
- [Django Databases](https://docs.djangoproject.com/en/5.1/ref/databases/)
