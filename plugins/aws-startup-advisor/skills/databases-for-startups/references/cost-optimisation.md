# Cost Optimisation for AWS Databases

Database Savings Plans, Reserved Instances, ElastiCache pricing, S3 PUT cost trap, CloudFront origins.

**Note:** Pricing examples are shown in USD for the us-east-1 region. Costs vary by region and currency. Use the [AWS Pricing Calculator](https://calculator.aws) for region-specific estimates.

**Aurora DSQL costing is in `decoupling-and-patterns.md`, section 29,** under "Billing: DPU and storage". It is kept with the rest of the DSQL material because the cost model and the feature constraints are the same conversation: DSQL meters bytes read and written, so index design and row size are cost levers, not just performance ones. Go there for the DPU formulas, the rounding floors, the rates, and what to ask a customer for before quoting.

**Pull rates from the API, not from memory.** `aws pricing get-products --service-code <code> --filters Type=TERM_MATCH,Field=regionCode,Value=<region>` returns current on-demand rates; the Savings Plans API returns the measured discount. Useful service codes: `AmazonRDS` (covers Aurora), `AuroraDSQL`, `AmazonDynamoDB`, `AmazonElastiCache`. Region differences routinely exceed generational differences: Aurora r8g per vCPU-hour runs $0.19750 in eu-west-1, $0.21000 in eu-west-2 and $0.21650 in eu-central-1, a 9.6% spread, against about 1% for an instance generation step. Check the region before optimising the instance family.

## 6. Database Savings Plans

**Stage gate.** Not at pre-revenue or seed: the usage baseline is unknown and credits cover on-demand. From Series A, buy after 3+ months of stable usage and cover 50-70% of the baseline, matching `architect-for-startups`. See the stage gates in `decision-matrix.md`.

- Discount: Up to 35% vs On-Demand
- Term: 1 year
- Payment: No Upfront only (monthly billing)
- Commitment: $/hour usage commitment

Coverage: Aurora (provisioned and Serverless v2), Aurora DSQL, RDS (all engines), DynamoDB, ElastiCache (Valkey only, Redis OSS excluded), DocumentDB, Neptune, Keyspaces, Timestream, DMS, OpenSearch.

**Measured rates, not the headline range.** The "up to 35%" figure is the ceiling. For eu-west-1 on a 1-year No Upfront plan, measured November 2026: Aurora PostgreSQL provisioned instances 20.0%, flat across every size from `large` to `48xlarge`; Aurora Serverless v2 I/O-Optimised 35.0% ($0.12350 against $0.19000 per ACU-hour). Aurora storage gets no coverage at all, which is why a mostly-storage workload sees a blended discount well under 20%. Pull the actual rates from the Savings Plans API for the region in question before quoting a number.

The asymmetry between the provisioned and Serverless v2 rates moves the crossover between them. Serverless v2's deeper discount raises the break-even CPU utilisation, so a workload that looked marginal at On-Demand can favour Serverless v2 under a plan.

### Instance generation restriction

Database Savings Plans cover Generation 7 and newer provisioned instances only (e.g. db.r7g, db.r8g, cache.r7g). Older generations (db.r5, db.r6g, db.r6i, cache.r6g, cache.r6gd, etc.) are not eligible.

Serverless usage is covered regardless of generation: Aurora Serverless v2, ElastiCache Serverless for Valkey, DocumentDB Serverless, Neptune Serverless, OpenSearch Serverless.

DynamoDB and Keyspaces: on-demand and provisioned throughput covered (no instance generation concept).

ElastiCache: Valkey instances only. Redis OSS instances are excluded even on gen 7+ hardware.

Timestream: InfluxDB instances only.

### Flexibility

Change instance families/sizes within gen 7+, move between regions, switch between provisioned and serverless, migrate between database engines — all while retaining the discount.

### Interaction with Reserved Instances

Cannot combine with Reserved Instances on the same workload. Can use RIs for one workload and Savings Plans for another. RIs still cover older generations (r5, r6g, etc.) that Savings Plans do not. As RIs expire, migrate to gen 7+ and switch to Savings Plans.

References:

- [Database Savings Plans pricing](https://aws.amazon.com/savingsplans/database-pricing/)
- [Savings Plans FAQs](https://aws.amazon.com/savingsplans/faqs/)
- [Savings Plans types](https://docs.aws.amazon.com/savingsplans/latest/userguide/plan-types.html)

## 21. Cheapest Aurora configuration (scale-to-zero)

Aurora Serverless v2 supports a minimum ACU of 0, which enables auto-pause. When paused:

- Compute cost: $0 (no ACU charges)
- Storage cost: continues at $0.10/GB-month (Standard) or $0.225/GB-month (I/O-Optimised)
- Resume time: ~15 seconds (up to 30 seconds if paused >24 hours)
- On resume: scales to 0.5 ACU minimum (~$0.06/hour Standard, ~$0.08/hour I/O-Optimised)

This is the cheapest possible Aurora deployment for intermittent workloads. Total cost for a 10 GB database used 2 hours/day: ~$1/month storage + ~$3.60/month compute = ~$4.60/month.

Constraints that prevent auto-pause: RDS Proxy connections, logical replication, binlog replication, global database primary clusters. If any of these are active, the instance remains at minimum 0.5 ACU.

For the absolute cheapest relational database on AWS regardless of engine, compare: Aurora Serverless v2 (0 ACU) vs RDS db.t4g.micro ($0.016/hour = ~$11.52/month always-on, no scale-to-zero). Aurora wins for workloads active <6 hours/day; RDS db.t4g.micro wins for always-on light workloads. A production database behind an app server with a connection pool counts as always-on even at low traffic, because the open connections stop the pause: there it pays the 0.5 ACU floor (about $44/month) and RDS `db.t4g.micro` is cheaper.

## 21a. The gp3 baseline trap: do not assume 3,000 IOPS

**For RDS gp3 volumes the free baseline depends on volume size, and the larger baseline is easy to mistake for provisioned capacity you are paying for.**

| Engine | Storage size | Free baseline | Provisionable range |
|---|---|---|---|
| Db2, MariaDB, MySQL, PostgreSQL | 20–399 GiB | 3,000 IOPS / 125 MiB/s | not adjustable |
| Db2, MariaDB, MySQL, PostgreSQL | 400–65,536 GiB | **12,000 IOPS / 500 MiB/s** | 12,000–64,000 IOPS, 500–4,000 MiB/s |

At 400 GiB and above, RDS stripes across four volumes and the baseline jumps to 12,000 IOPS. **The baseline is included in the storage price**; the per-IOPS rate applies only to capacity provisioned *above* it. RDS for SQL Server does not support striping and has no threshold.

An inventory row showing `iops: 12000` on a 2 TB PostgreSQL instance is therefore almost certainly the free baseline, not a charge. Check each volume's IOPS against the baseline for its size before costing a provisioned-IOPS line. Costing large gp3 volumes against a 3,000 baseline invents $0.022 per phantom IOPS-month — on ten 2 TB volumes that is roughly $2,000/month of cost that does not exist, and it inflates any Aurora migration saving by the same amount.

**gp3 IOPS is a combined read+write ceiling, not per-direction.** `ReadIOPS` and `WriteIOPS` draw on the same number, so 7,500 read plus 4,000 write consumes 11,500 of a 12,000 limit — 96% of the ceiling. Sum the two before judging headroom. Two other limits may bind first: the instance class's own EBS IOPS and throughput maximum, and the 500–4,000 MiB/s throughput range. Provisioning beyond what the instance class supports raises cost without raising performance.

**Get the instance ceiling from the EC2 API, because it is frequently below the
volume baseline.** RDS publishes storage ranges per class through
`describe-orderable-db-instance-options`, but those are volume-level and do not
tell you what the instance can actually sustain. The binding number is the EC2
EBS-optimised figure:

```bash
env -u AWS_PROFILE aws ec2 describe-instance-types --region eu-west-2 \
  --instance-types m5d.large \
  --query 'InstanceTypes[].EbsInfo.EbsOptimizedInfo'
```

Worked example, `db.m5d.large`, verified November 2026. RDS reports a gp3 range
of 125 to 4,000 MB/s and up to 64,000 IOPS for the class. The instance sustains
**650 Mbps (81.25 MB/s) and 3,600 IOPS at baseline**, bursting to 4,750 Mbps and
18,750 IOPS. So gp3's free 125 MiB/s baseline is already higher than the
instance can hold sustained, and gp3's free 3,000 IOPS baseline is 83% of the
instance's sustained IOPS. On this class, provisioning IOPS or throughput above
the gp3 baseline buys nothing at all. The ceiling rises with instance size:
`m5d.xlarge` is 1,150 Mbps and 6,000 IOPS, nearly double.

Two uses for this. It tells you when a provisioned-IOPS line is not merely
oversized but structurally unusable, which is a stronger argument than "they are
not using it". And it is the real mechanism behind any claim of a few-hundred-
Mbps storage bandwidth cap: that is an instance-class property applying to all
volume types, not a gp3 or Multi-AZ-cluster property. See `ha-and-dr.md`.

Note also that the io1 floor is lower than people assume. For PostgreSQL at 100
to 399 GiB the provisionable io1 range starts at **1,000 IOPS**, so 3,000 is not
an engine minimum and dropping to 1,000 is a valid fallback when a storage-type
change is blocked.

The inverse error, a real io1 charge on a small Multi-AZ DB cluster volume mistaken for a sizing decision, is section 25.

A volume pinned near its ceiling during bursts is an Aurora argument that has nothing to do with cost: Aurora has no provisioned-IOPS setting and no per-volume ceiling to raise, because the cluster volume scales with the data.

## 21b. Aurora Standard vs I/O-Optimized: the crossover calculation

I/O-Optimized removes I/O charges and raises storage and compute rates. The decision is arithmetic. Verified eu-west-1 list rates, Price List API, October 2026:

| Item | Standard | I/O-Optimized |
|---|---|---|
| Storage | $0.110/GB-mo | $0.248/GB-mo (2.25×) |
| Backup beyond free allocation | $0.021/GB-mo | $0.021/GB-mo (same) |
| I/O | $0.22 per million requests | none |
| Serverless v2 | $0.14/ACU-hr | $0.19/ACU-hr (+36%) |

Method: the premium is `billed_GB × $0.138`. Divide by $0.22 per million for the monthly I/O volume at which the two cost the same, then divide by 2,628,000 seconds to get an average IOPS figure comparable to CloudWatch.

Worked example: 13,020 GB billed gives a premium of $1,797/month, a crossover of 8.2 billion I/O per month, about **3,100 IOPS sustained**. For a single 2 TB cluster the crossover is about **477 IOPS average**.

**Compare against the 30-day Average statistic, never the Maximum.** Aurora bills total I/O consumed, the area under the curve rather than its height. A workload peaking at 11,500 IOPS but idling between bursts can average in the low hundreds, and Standard wins. The peak is the right input for sizing a gp3 volume and the wrong input for this decision.

Two adjustments when using RDS metrics as a proxy. Aurora charges read I/O only on buffer cache misses, so RDS `ReadIOPS` overstates Aurora read I/O and the proxy is conservative. And because read I/O is a cache-miss function, more RAM on the Aurora instance directly reduces the I/O bill — monitor `BufferCacheHitRatio`, target above 99%. Storage configuration is per cluster, so a mixed fleet does not need a single answer.

Cross-check against the rule of thumb: I/O-Optimized wins once I/O exceeds roughly 25% of total Aurora spend (storage + I/O + compute).

## 22. S3 PUT cost trap for high-write workloads

S3 + CloudFront is a common pattern for serving static content at scale. It does not work for workloads that rewrite millions of objects frequently.

S3 PUT pricing is $5 per million requests. For a workload that rewrites 10M objects hourly:

- 10M PUTs/hour × 24 × 30 = 7,200M PUTs/month × $0.005 per 1,000 = $36,000/month in PUTs alone

This makes S3 uneconomical compared to DynamoDB or Valkey for profile stores, session stores, or any pattern where objects are rewritten on a schedule across millions of keys.

S3 + CloudFront works well when:

- Write volume is low (content published once, read many times)
- Objects are large (amortises the per-request cost)
- TTL-based freshness is acceptable

It does not work when:

- Millions of objects are rewritten hourly or more frequently
- The workload is write-heavy relative to reads

## 23. CloudFront origins for database-backed content

CloudFront cannot query DynamoDB, ElastiCache, or any database directly. Serving database-backed content through CloudFront requires a compute origin:

- Lambda function URLs
- Lambda@Edge
- EKS/ECS service behind an ALB
- API Gateway

This compute layer adds cost and latency to the serving path.

S3 is the only AWS storage service that CloudFront can use as a native origin without a compute layer. For S3 origins, data transfer from S3 to CloudFront is free.

When comparing profile store options behind CloudFront, the compute origin cost applies equally to all database-backed options (DynamoDB, Valkey, Aurora, etc.) and is not a differentiator between them.

## 24. Database Savings Plans vs Reserved Instances for ElastiCache

### Pricing API limitation

The AWS Price List API (and pricing MCP tools) returns on-demand and Reserved Instance pricing only. Database Savings Plan rates are published on a separate index and are not available through the Price List API. Use calculator.aws or the Savings Plans pricing page for Savings Plan rates.

### Discount comparison for ElastiCache Valkey r7g

Database Savings Plans advertise "up to 35%" discount, but the actual discount varies by service and instance family.

For ElastiCache Valkey r7g instances:

- Database Savings Plan (1-year, no upfront): ~20% discount off on-demand
- Reserved Instance (1-year, no upfront): ~32% discount off on-demand
- Reserved Instance (1-year, all upfront): ~36% discount off on-demand

Database Savings Plans offer less discount but more flexibility — they apply across instance families, sizes, regions, and even across different database services (Aurora, RDS, DynamoDB, ElastiCache, DocumentDB, Neptune, etc.).

Reserved Instances offer deeper discounts but lock you to a specific instance type and region.

Do not use the "up to 35%" headline figure in customer-facing cost estimates. Use the actual rate from calculator.aws for the specific instance type.

## 25. The io1 inheritance trap on Multi-AZ DB clusters

Section 21a covers inventing phantom IOPS charges on large gp3 volumes. This is
the complementary error in the other direction: a real and easily avoidable
charge on small io1 volumes, read as a deliberate sizing decision because it
looks like one.

**Multi-AZ DB clusters required io1 until 27 February 2024**, when gp3 arrived
for the deployment type (io2 Block Express followed on 6 March 2024). AWS
documentation from the period says clusters "have until recently required Amazon
RDS Provisioned IOPS (io1) volumes". The defaults never caught up:
**CloudFormation and CDK still default cluster `StorageType` to `io1`, with
`Iops` a required parameter.** An IaC module written against the original
constraint emits io1 at a hardcoded IOPS figure, and nobody re-decides when the
module gets reused. Clusters built years after gp3 shipped still arrive on io1.

So io1 at a round number on a Multi-AZ DB cluster is usually inherited rather
than sized. Check it on every cluster, including recently built ones, and
separate the two decisions when you report: the deployment mode is often a
deliberate and correct choice for commit latency, while the storage parameters
inside it are a default nobody revisited.

**Why the swap is usually free.** At 20 to 399 GiB, RDS gp3 for PostgreSQL,
MySQL, MariaDB and Db2 includes a baseline of 3,000 IOPS and 125 MiB/s in the
storage price, and below 400 GiB that baseline **cannot be adjusted**. So if a
cluster provisions 3,000 io1 IOPS or fewer, io1 to gp3 is IOPS-neutral at zero
IOPS charge. No engine change, no version change, no data movement, one API call
per instance, applied online.

A `Multi-AZCluster-GP3-PIOPS` usage type does exist, and its existence is not
evidence that cluster gp3 IOPS is billable. It bills only capacity provisioned
**above** the baseline, and below 400 GiB there is nothing above the baseline to
bill.

**Scale of the charge.** Provisioned IOPS is billed per instance and a cluster
has three, so the cluster pays three times for one dataset. On one real
five-cluster estate (fifteen db.m5d.large, 100 GiB io1 at 3,000 IOPS each)
provisioned IOPS was 66% of the total cluster bill and the largest single line
in the database estate, against a measured median of roughly 4 combined IOPS on
the production writer. The storage-type change alone was 95% of every saving
available on the estate.

**Do not grow the volume to get a larger baseline.** At 400 GiB and above RDS
stripes across four volumes and the baseline jumps to 12,000 IOPS, but the extra
storage costs more than the IOPS charge it avoids. On the estate above, going to
400 GiB cost roughly $7,000/yr more to raise a free baseline the workload used
0.03% of. Where the threshold does matter is as a headroom ceiling: below 400
GiB you cannot provision above 3,000 at all, so the only route up is growing the
volume.

**Fallback if change control blocks a storage-type change on production.** The
io1 provisionable range at 100 to 399 GiB starts at 1,000 IOPS, so 3,000 is not
the engine floor. Dropping to 1,000 io1 IOPS takes roughly two thirds of the
saving with no storage-type change at all.

**Do not lead a Multi-AZ-cluster-to-Aurora case on this money.** Both routes
delete the same provisioned-IOPS line, so gp3 captures nearly all of it for a
fraction of the effort. At equal node count Aurora is typically the more
expensive of the two destinations. Aurora earns its place here on the shared
cluster volume (readers add no storage and no provisioned IOPS, so three billed
copies become one) and on durability at acknowledgement, not on the invoice. See
`ha-and-dr.md`.

For why the storage change is safe on a regulated cluster, see `ha-and-dr.md` on
the EBS volume sitting outside the commit path.
