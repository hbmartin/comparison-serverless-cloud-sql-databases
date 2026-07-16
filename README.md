# Comparing hosts for serverless cloud SQL databases

This document provides a comparison between hosted, serverless (no cost or management to spin down to zero) providers of SQL cloud databases.

*Last full review: July 2026 — all pricing and limits below were re-verified against the linked official sources. Corrections welcome!*

Removed providers:

* PlanetScale has been removed due to their [ending of free plans](https://planetscale.com/docs/planetscale-plans) (April 2024). They have since launched [PlanetScale for Postgres](https://planetscale.com/blog/planetscale-for-postgres-is-generally-available) (GA Sept 2025) with [single-node plans from $5/mo](https://planetscale.com/blog/5-dollar-planetscale-is-here), but there is still no free plan and compute is provisioned rather than scale-to-zero.
* Render has been removed since their free plan is disabled after 30 days.
* Tembo has been removed since their free plan is [disabled after 14 days](https://tembo.io/docs/product/cloud/free-trial).
* Nhost has been removed since they sporadically shut down active projects.
* Gel (fka EdgeDB) has been removed: Gel Cloud [shut down on January 31, 2026](https://www.geldata.com/blog/gel-joins-vercel) after the team joined Vercel (Dec 2025). The database itself [remains open source](https://github.com/geldata/gel) (Apache-2.0) for self-hosting.
* LiteFS (Fly.io) has been removed: [LiteFS Cloud was retired on October 15, 2024](https://community.fly.io/t/sunsetting-litefs-cloud/20829), Fly.io [ended free allowances for new customers](https://fly.io/docs/about/pricing/) (Oct 2024), and Fly [does not support LiteFS](https://fly.io/docs/litefs/) ("use with caution").
* Xata has been removed: the original data platform with its 15 GB free tier was deprecated (now "[Xata Lite](https://lite.xata.io/)"), and the new [Postgres branching platform](https://xata.io/blog/serverless-postgres-platform) has [no ongoing free tier](https://xata.io/pricing) (only a $100 / 14-day onboarding credit). Notably, its core was [open-sourced under Apache-2.0](https://xata.io/blog/xata-is-now-open-source) in April 2026 for self-hosting.

Please join our [discussions](https://github.com/hbmartin/comparison-serverless-cloud-sql-databases/discussions) or fix/update information by [editing this doc](https://github.com/hbmartin/comparison-serverless-cloud-sql-databases/edit/main/README.md)!

See also the [Python FaaS Comparison](https://github.com/hbmartin/comparison-hosts-serverless-cloud-function-faas-for-python)

See also the [Authentication Providers Comparison](https://github.com/hbmartin/comparison-web-app-authentication-providers?tab=readme-ov-file)

- [DevEx](#devex)
- [Pricing](#pricing)
- [Runtime Limits](#runtime-limits)
- [Discussions, Community, and Support](#discussions-community-and-support)
- [References and Useful Links](#references-and-useful-links)

## DevEx

|                                 | Dialect                                                      | Status     | Cloud                | Cnxn                 | OSS   | Examples                                                     | Docs |
| ------------------------------- | ------------------------------------------------------------ | ---------- | -------------------- | -------------------- | ----- | ------------------------------------------------------------ | ---- |
| **Aurora DSQL (AWS)**           | [PostgreSQL (subset)](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-postgresql-compatibility.html) ³ | GA ([May 2025](https://aws.amazon.com/blogs/aws/amazon-aurora-dsql-is-now-generally-available/)) | AWS                  | PG wire (IAM token)  | 🚫    | [Link](https://github.com/aws-samples/aurora-dsql-samples)   | 👍    |
| **Aurora Serverless v2 (AWS)²** | PostgreSQL / MySQL                                           | GA         | AWS                  | PG / MySQL wire      | 🚫    |                                                              | 👍    |
| **Azure SQL Serverless**        | T-SQL (SQL Server)                                           | GA         | Azure                | TDS                  | 🚫    |                                                              | 👍    |
| **CockroachDB (Basic)**         | [Postgres compat.](https://www.cockroachlabs.com/docs/stable/postgresql-compatibility) | GA         | AWS / GCP ⁶          | Pool                 | ✅    | [Link](https://www.cockroachlabs.com/docs/stable/example-apps) | 🚀    |
| **D1 (Cloudflare)**             | SQLite                                                       | GA         | Cloudflare           | HTTP                 | 🚫    | [Link](https://developers.cloudflare.com/d1/get-started/)    | 🚀    |
| **MotherDuck**                  | DuckDB                                                       | GA ([June 2024](https://www.prnewswire.com/news-releases/motherduck-announces-general-availability-brings-simplicity-and-power-of-duckdb-in-a-serverless-data-warehouse-302168749.html)) | AWS (US + EU)        | DuckDB clients / WASM | 🚫 ⁷ | [Link](https://motherduck.com/docs/getting-started/)         | 👍    |
| **Neon**                        | PostgreSQL                                                   | GA ⁸       | AWS / Azure          | Pool + HTTP/WS       | ✅    | [Link](https://github.com/neondatabase/examples)             | 🚀    |
| **Nile**                        | PostgreSQL                                                   | [Public preview](https://github.com/niledatabase/niledatabase) | AWS / Azure          | Pool                 |       | [Link](https://github.com/niledatabase/niledatabase/tree/main/examples) | 👍    |
| **Prisma Postgres**             | PostgreSQL ¹                                                 | GA ([Feb 2025](https://www.prisma.io/blog/prisma-postgres-the-future-of-serverless-databases)) | Own metal + CF edge  | Direct + Pool        | ORM only | [Link](https://github.com/prisma/prisma-examples)         | 🚀    |
| **Supabase**                    | PostgreSQL                                                   | GA         | AWS ⁹                | Direct / Pool / HTTP | ✅    | [Link](https://github.com/supabase/supabase/tree/master/examples) | 🚀    |
| **SurrealDB (Surreal Cloud)**   | SurrealQL (PSQL-ish)                                         | Beta ([Dec 2024](https://www.businesswire.com/news/home/20241204443797/en/SurrealDB-Launches-Surreal-Cloud)) | AWS                  | WS / HTTP            | BSL ⁴ | [Link](https://github.com/surrealdb/examples)                | 🚀    |
| **TiDB Cloud Starter**          | [MySQL compat.](https://docs.pingcap.com/tidbcloud/mysql-compatibility/) | GA         | AWS                  | MySQL wire           | ✅    | [Link](https://github.com/pingcap/tidb)                      | 👍    |
| **Turso**                       | SQLite (libSQL) ⁵                                            | GA         | AWS                  | Embed + HTTP/WS      | ✅    | [Link](https://github.com/tursodatabase/examples)            | 🚀    |

1. Prisma Postgres originally required the Prisma client library; [direct TCP connections went GA in October 2025](https://www.prisma.io/blog/orm-v6-17-0-new-usage-metrics-and-direct-connections-in-ga-for-prisma-postgres), so any Postgres tool (psql, Drizzle, Kysely, DBeaver, …) now works.
2. Aurora Serverless v2 [gained scale-to-zero (0 ACU auto-pause) in November 2024](https://aws.amazon.com/blogs/database/introducing-scaling-to-0-capacity-with-amazon-aurora-serverless-v2/) — compute is $0 while paused, storage is still billed.
3. Aurora DSQL speaks the Postgres wire protocol but [omits major features](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-postgresql-compatibility-unsupported-features.html): no foreign keys, triggers, sequences, extensions (no PostGIS/pgvector), or PL/pgSQL. JSON/JSONB types were [added in May–June 2026](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-aurora-dsql-supports-jsonb/).
4. SurrealDB's core is [Business Source License 1.1](https://surrealdb.com/license) (each release converts to Apache-2.0 after 4 years); SDKs are Apache/MIT.
5. Turso Cloud runs on [libSQL](https://github.com/tursodatabase/libsql) (a SQLite fork, production ready). The from-scratch Rust rewrite, [also named Turso](https://turso.tech/blog/introducing-limbo-a-complete-rewrite-of-sqlite-in-rust), is still in beta.
6. CockroachDB Basic clusters run on [AWS or GCP only](https://www.cockroachlabs.com/docs/cockroachcloud/create-a-basic-cluster); Azure requires the Advanced plan.
7. The MotherDuck service is proprietary; the underlying [DuckDB](https://github.com/duckdb/duckdb) is MIT.
8. Neon was [acquired by Databricks (~$1B, May 2025)](https://www.databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems) but continues to operate as a standalone product (Databricks also spun its tech into [Lakebase](https://www.databricks.com/company/newsroom/press-releases/databricks-launches-lakebase-new-class-operational-database-ai-apps)). [Vercel Postgres was folded into Neon's marketplace integration](https://neon.com/docs/guides/vercel-postgres-transition-guide).
9. Supabase [deprecated Fly.io-hosted Postgres in April 2025](https://supabase.com/changelog/33413-deprecation-of-fly-io-postgres-managed-by-supabase-on-april-11-2025) and is currently AWS-only.

## Pricing

Note that the "Free Plan" is intended to represent ongoing free resources i.e. not trials or sign-up credits.

|                                              | **Free Plan**                                                | Bill Limits | **First Paid Tier**                                          |
| -------------------------------------------- | ------------------------------------------------------------ | ----------- | ------------------------------------------------------------ |
| **[Aurora DSQL](https://aws.amazon.com/rds/aurora/dsql/pricing/)** | 100k DPUs + 1 GB-mo storage / mo (always free)               |             | $8 / 1M DPUs + $0.33 / GB-mo (us-east-1)                     |
| **[Aurora Serverless v2](https://aws.amazon.com/rds/aurora/pricing/)** | [Free-plan accounts](https://aws.amazon.com/rds/free/): 1 cluster ≤ 4 ACUs + 1 GiB (PostgreSQL, [since Mar 2026](https://aws.amazon.com/about-aws/whats-new/2026/03/amazon-aurora-postgresql-aws-free-tier/)) |             | $0.12 / ACU-hour (~2 GiB RAM) + $0.10 / GB-mo storage + $0.20 / 1M I/O (Standard tier, us-east-1) |
| **[Azure SQL Serverless](https://azure.microsoft.com/en-us/pricing/details/azure-sql-database/single/)** | [10 DBs × (100k vCore-sec + 32 GB) / mo](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer), for the life of the subscription | Yes ¹       | ~$0.000145 / vCore-sec (≈ $0.52 / vCore-hr) + ~$0.115 / GB-mo (East US); $0 compute while auto-paused |
| **[CockroachDB Basic](https://www.cockroachlabs.com/pricing/)** | [$15 credit / mo](https://www.cockroachlabs.com/docs/cockroachcloud/plan-your-cluster-basic) ≈ 10 GiB + 50M RUs (card on file required) ² | Yes         | $0.20 / 1M RUs + $0.50 / GiB-mo (over credit)                |
| **[D1 (Cloudflare)](https://developers.cloudflare.com/d1/platform/pricing/)** | 5M rows read / day + 100k rows written / day + 5 GB          |             | $5 / mo (Workers Paid) for 25B reads + 50M writes + 5 GB, then $0.001 / M reads + $1.00 / M writes + $0.75 / GB-mo |
| **[MotherDuck](https://motherduck.com/product/pricing/)**   | 10 GB storage + 10 compute-hrs / mo, up to 3 users ³         |             | Business: $250 / mo + compute (Pulse $0.60/hr, per-second) + $0.08 / GB-mo storage |
| **[Neon](https://neon.com/pricing)**         | 100 projects × (0.5 GB + 100 CU-hrs / mo) ⁴                  |             | Launch: usage-based, no minimum — $0.106 / CU-hr + $0.35 / GB-mo |
| **[Nile](https://www.thenile.dev/pricing)**  | 1 GB storage + 50M query tokens / mo, unlimited DBs          |             | Pro: $15 / mo = 5 GB + 150M query tokens, then $1 / GB + $0.05 / 1M tokens |
| **[Prisma Postgres](https://www.prisma.io/pricing)** | 100k ops / mo, 1 GiB storage, 50 DBs                         | Yes (Pro+)  | Starter: $10 / mo = 1M ops + 10 GB, then $8 / M ops + $2 / GB |
| **[Supabase](https://supabase.com/pricing)** | 2 projects × 500 MB DB, 5 GB egress, 50k MAU (projects [pause after 1 week idle](https://supabase.com/docs/guides/platform/free-project-pausing)) | Yes         | Pro: $25 / mo = 8 GB disk + 250 GB egress + 100k MAU, then $0.125 / GB + $0.09 / GB egress |
| **[SurrealDB (Surreal Cloud)](https://surrealdb.com/pricing)** | 1 free instance, 1 GB storage ([read-only beyond 1 GB](https://surrealdb.com/docs/cloud/faqs)) |             | Usage-based (compute + storage + bandwidth); no public flat prices — see calculator |
| **[TiDB Cloud Starter](https://www.pingcap.com/tidb-cloud-starter-pricing-details/)** | 5 GiB row + 5 GiB columnar storage + 50M RUs / mo per cluster, [up to 5 clusters](https://www.pingcap.com/blog/introducing-tidb-cloud-starter-auto-scaling-plan-renamed/) | Yes         | Pay-as-you-go beyond free quota (per-RU + per-GiB)           |
| **[Turso](https://turso.tech/pricing)**      | 100 DBs, 5 GB, 500M rows read + 10M rows written / mo ⁵      |             | Developer: $4.99 / mo = 9 GB, 2.5B reads, 25M writes         |

RUs = request/CPU+IO units, DPU = distributed processing unit, CU = compute unit (~1 vCPU + 4 GB on Neon), ops = Prisma ORM operations, mo = month, M = million, k = thousand, B = billion, MAU = monthly active (auth) users

1. When the Azure free quota is exhausted you choose: auto-pause until next month (default) or continue at standard rates. — [Free offer docs](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer)
2. CockroachDB replaced its always-free Serverless tier with the Basic plan (renamed [late 2024](https://www.cockroachlabs.com/blog/improved-cockroachdb-cloud-pricing/)): the $15/mo credit applies to pay-as-you-go orgs and requires a payment method on file.
3. MotherDuck [replaced its $25/mo Lite plan with a free plan](https://motherduck.com/product/pricing/) around early 2026 ([analysis](https://tasrieit.com/blog/motherduck-pricing-change-2026)); the Business base price rose $100 → $250/mo.
4. Neon moved to [usage-based pricing in August 2025](https://neon.com/blog/new-usage-based-pricing) (post-Databricks-acquisition): storage dropped $1.75 → $0.35/GB-mo, free compute doubled to 100 CU-hrs, and the Launch plan's monthly minimum was removed. Older Free/Launch $19/Scale $69 are now [legacy plans](https://neon.com/docs/introduction/legacy-plans).
5. Turso's free "Developer plan" [changed on March 31, 2025](https://turso.tech/blog/turso-cloud-debuts-the-new-developer-plan) (previously 500 DBs / 9 GB / 1B row reads); free databases no longer cold-start on the new [diskless architecture](https://turso.tech/blog/turso-cloud-goes-diskless).

## Runtime Limits

|                          | DB Size            |                    | # DBs              |                  | Duration            |
| ------------------------ | ------------------ | ------------------ | ------------------ | ---------------- | ------------------- |
|                          | **Default / Free** | **Max / Paid**     | **Default / Free** | **Max / Paid**   |                     |
| **Aurora DSQL**          | 1 GB free / mo     | Usage-based        |                    |                  | 5 min / transaction |
| **Aurora Serverless v2** |                    | 128 TiB (cluster)  |                    |                  |                     |
| **Azure SQL Serverless** | 32 GB (free offer) |                    | 10 (free offer)    |                  |                     |
| **CockroachDB Basic**    | 10 GiB (credit)    | No fixed max ¹     |                    |                  |                     |
| **D1**                   | 500 MB             | 10 GB ²            | 10                 | 50k              | 30 s / query        |
| **MotherDuck**           | 10 GB (free)       | Usage-based        |                    |                  |                     |
| **Neon**                 | 0.5 GB / project   | Usage-based        | 100 projects       | 1,000 projects   | Scale-to-zero at 5 min idle |
| **Nile**                 | 1 GB (free)        | Usage-based        | Unlimited          | Unlimited        |                     |
| **Prisma Postgres**      | 1 GiB (free)       | Usage-based        | 50                 | 1,000            | 10 s query (free) – 60 s (Business) |
| **Supabase**             | 500 MB / project   | Usage-based        | 2 projects         | Per-org billing  | Free projects pause after 1 wk idle |
| **Turso**                | 5 GB total (free)  | 24 GB (Scaler) – 50 GB (Pro) | 100              | 2,500 (Scaler) – 10k (Pro) |                     |

1. CockroachDB Basic storage auto-provisions with no fixed maximum; user-set [resource limits](https://www.cockroachlabs.com/docs/cockroachcloud/plan-your-cluster-basic) cap spend (hitting the storage limit blocks writes).
2. D1's paid per-database cap [rose from 2 GB to 10 GB](https://developers.cloudflare.com/d1/platform/limits/); total storage is 5 GB free / 1 TB paid, and [global read replication is in beta](https://developers.cloudflare.com/d1/best-practices/read-replication/) (April 2025).

## Discussions, Community, and Support

|                          | Forum                                                        | GitHub                                                       | SO                                                           | Reddit                                                 |
| ------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------ |
| **Aurora (AWS)**         | [AWS re:Post](https://repost.aws/)                           | [DSQL samples](https://github.com/aws-samples/aurora-dsql-samples) | [SO](https://stackoverflow.com/questions/tagged/amazon-aurora) | [r/aws](https://www.reddit.com/r/aws/)                 |
| **Azure SQL Serverless** | [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/tags/191/azure-sql-database) | [sql-docs](https://github.com/MicrosoftDocs/sql-docs)        | [SO](https://stackoverflow.com/questions/tagged/azure-sql-database) | [r/AZURE](https://www.reddit.com/r/AZURE/)             |
| **CockroachDB**          | [Forum](https://forum.cockroachlabs.com/) [Slack](https://cockroa.ch/slack) | [GitHub](https://github.com/cockroachdb/cockroach)           | [SO](https://stackoverflow.com/questions/tagged/cockroachdb) | [r/CockroachDB](https://www.reddit.com/r/CockroachDB/) |
| **D1 (Cloudflare)**      | [Forum](https://community.cloudflare.com/) [Discord](https://discord.com/invite/cloudflaredev) | [Projects](https://developers.cloudflare.com/d1/reference/community-projects/) | [SO](https://stackoverflow.com/questions/tagged/cloudflare-workers) | [r/CloudFlare](https://www.reddit.com/r/CloudFlare/)   |
| **MotherDuck**           | [Community](https://community.motherduck.com/) [Slack](https://slack.motherduck.com/) | [DuckDB](https://github.com/duckdb/duckdb)                   |                                                              | [r/DuckDB](https://www.reddit.com/r/DuckDB/)           |
| **Neon**                 | [Discord](https://neon.tech/discord)                         | [GitHub](https://github.com/neondatabase/neon)               |                                                              |                                                        |
| **Nile**                 | [Discord](https://discord.gg/8UuBB84tTy)                     | [GitHub](https://github.com/niledatabase/niledatabase)       |                                                              |                                                        |
| **Prisma**               | [Discord](https://pris.ly/discord)                           | [Discussions](https://github.com/prisma/prisma/discussions)  | [SO](https://stackoverflow.com/questions/tagged/prisma)      |                                                        |
| **Supabase**             | [Discord](https://discord.supabase.com)                      | [Discussions](https://github.com/orgs/supabase/discussions)  | [SO](https://stackoverflow.com/questions/tagged/supabase)    | [r/Supabase](https://www.reddit.com/r/Supabase/)       |
| **SurrealDB**            | [Discord](https://surrealdb.com/discord)                     | [GitHub](https://github.com/surrealdb/surrealdb)             | [SO](https://stackoverflow.com/questions/tagged/surrealdb)   | [r/surrealdb](https://www.reddit.com/r/surrealdb/)     |
| **TiDB Cloud**           | [Forum](https://ask.pingcap.com/)                            | [GitHub](https://github.com/pingcap/tidb)                    | [SO](https://stackoverflow.com/questions/tagged/tidb)        |                                                        |
| **Turso**                | [Discord](https://discord.com/invite/turso)                  | [GitHub](https://github.com/tursodatabase)                   | [SO](https://stackoverflow.com/questions/tagged/turso)       |                                                        |

## References and Useful Links

### Primary sources (per provider, as verified July 2026)

- **Aurora DSQL**: [GA announcement (May 27, 2025)](https://aws.amazon.com/blogs/aws/amazon-aurora-dsql-is-now-generally-available/) · [Pricing](https://aws.amazon.com/rds/aurora/dsql/pricing/) · [Postgres compatibility](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-postgresql-compatibility.html) · [Connecting with SQL clients](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/accessing-sql-clients.html)
- **Aurora Serverless v2**: [Pricing](https://aws.amazon.com/rds/aurora/pricing/) · [Scale-to-zero announcement (Nov 2024)](https://aws.amazon.com/blogs/database/introducing-scaling-to-0-capacity-with-amazon-aurora-serverless-v2/) · [RDS free tier incl. Aurora PostgreSQL (Mar 2026)](https://aws.amazon.com/about-aws/whats-new/2026/03/amazon-aurora-postgresql-aws-free-tier/) · [AWS Free Tier overhaul (Jul 2025)](https://aws.amazon.com/blogs/aws/aws-free-tier-update-new-customers-can-get-started-and-explore-aws-with-up-to-200-in-credits/)
- **Azure SQL**: [Free offer docs](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer) · [Enhanced free offer GA announcement](https://techcommunity.microsoft.com/blog/azuresqlblog/introducing-the-enhanced-azure-sql-database-free-offer-now-generally-available/4372418) · [Serverless tier overview](https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview) · [Pricing](https://azure.microsoft.com/en-us/pricing/details/azure-sql-database/single/) · [15-min auto-pause (Oct 2024)](https://techcommunity.microsoft.com/t5/azure-sql-blog/reduce-costs-by-lowering-the-auto-pause-delay-for-serverless/ba-p/4244978)
- **CockroachDB**: [Pricing](https://www.cockroachlabs.com/pricing/) · [2024 plan renaming & pricing change](https://www.cockroachlabs.com/blog/improved-cockroachdb-cloud-pricing/) · [Basic cluster planning (RU/storage prices, $15 credit)](https://www.cockroachlabs.com/docs/cockroachcloud/plan-your-cluster-basic) · [Costs](https://www.cockroachlabs.com/docs/cockroachcloud/costs)
- **D1**: [Pricing](https://developers.cloudflare.com/d1/platform/pricing/) · [Limits](https://developers.cloudflare.com/d1/platform/limits/) · [Read replication (Apr 2025)](https://developers.cloudflare.com/d1/best-practices/read-replication/) · [Outerbase acquisition (Apr 2025)](https://blog.cloudflare.com/cloudflare-acquires-outerbase-database-dx/)
- **MotherDuck**: [Pricing](https://motherduck.com/product/pricing/) · [Billing docs (Duckling rates, $0.08/GB storage)](https://motherduck.com/docs/about-motherduck/billing/pricing/) · [Feb 2025 pricing update](https://motherduck.com/feb-2025-pricing-update/) · [EU region announcement (Sept 2025)](https://motherduck.com/blog/motherduck-in-europe/) · [Managed DuckLake](https://motherduck.com/blog/announcing-ducklake-support-motherduck-preview/)
- **Neon**: [Pricing](https://neon.com/pricing) · [Plans docs](https://neon.com/docs/introduction/plans) · [Usage-based pricing announcement (Aug 2025)](https://neon.com/blog/new-usage-based-pricing) · [Databricks acquisition (May 2025)](https://www.databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems) · [Scale to zero](https://neon.com/docs/introduction/scale-to-zero) · [Vercel Postgres transition](https://neon.com/docs/guides/vercel-postgres-transition-guide)
- **Nile**: [Pricing](https://www.thenile.dev/pricing) · [Pricing model blog](https://www.thenile.dev/blog/nile-pricing) · [GitHub (status: public preview)](https://github.com/niledatabase/niledatabase) · [MCP server](https://www.thenile.dev/blog/introducing-nile-mcp)
- **Prisma Postgres**: [Pricing](https://www.prisma.io/pricing) · [GA announcement (Feb 2025)](https://www.prisma.io/blog/prisma-postgres-the-future-of-serverless-databases) · [Direct connections GA (Oct 2025)](https://www.prisma.io/blog/orm-v6-17-0-new-usage-metrics-and-direct-connections-in-ga-for-prisma-postgres) · [Operations-based billing](https://www.prisma.io/blog/operations-based-billing) · [Architecture (unikernels + bare metal)](https://www.prisma.io/blog/cloudflare-unikernels-and-bare-metal-life-of-a-prisma-postgres-query)
- **Supabase**: [Pricing](https://supabase.com/pricing) · [Free project pausing](https://supabase.com/docs/guides/platform/free-project-pausing) · [Fly Postgres deprecation (Apr 2025)](https://supabase.com/changelog/33413-deprecation-of-fly-io-postgres-managed-by-supabase-on-april-11-2025) · [Series E, $5B valuation (Oct 2025)](https://supabase.com/blog/supabase-series-e)
- **SurrealDB**: [Pricing calculator](https://surrealdb.com/pricing) · [Cloud FAQs (free tier limits)](https://surrealdb.com/docs/cloud/faqs) · [Surreal Cloud launch (Dec 2024)](https://www.businesswire.com/news/home/20241204443797/en/SurrealDB-Launches-Surreal-Cloud) · [License (BSL 1.1)](https://surrealdb.com/license) · [SurrealDB 3.0 + $23M raise (Feb 2026)](https://surrealdb.com/blog/surrealdb-raises-23m-series-a-extension-to-power-the-ai-native-database-era)
- **TiDB Cloud**: [Starter rename + free quota (Aug 2025)](https://www.pingcap.com/blog/introducing-tidb-cloud-starter-auto-scaling-plan-renamed/) · [Starter pricing details](https://www.pingcap.com/tidb-cloud-starter-pricing-details/) · [Cluster tiers](https://docs.pingcap.com/tidbcloud/select-cluster-tier/)
- **Turso**: [Pricing](https://turso.tech/pricing) · [New Developer plan (Mar 2025)](https://turso.tech/blog/turso-cloud-debuts-the-new-developer-plan) · [Diskless architecture](https://turso.tech/blog/turso-cloud-goes-diskless) · [SQLite rewrite in Rust](https://turso.tech/blog/introducing-limbo-a-complete-rewrite-of-sqlite-in-rust) · [Turso Sync](https://turso.tech/blog/introducing-databases-anywhere-with-turso-sync)
- **Removed providers**: [Gel joins Vercel / cloud shutdown (Dec 2025)](https://www.geldata.com/blog/gel-joins-vercel) · [LiteFS Cloud sunset (Oct 2024)](https://community.fly.io/t/sunsetting-litefs-cloud/20829) · [Xata pricing (no free tier)](https://xata.io/pricing) · [Xata open-sourcing (Apr 2026)](https://xata.io/blog/xata-is-now-open-source) · [PlanetScale plans](https://planetscale.com/docs/planetscale-plans)

### General articles and tools

- [Vercel Data Latency Tester](https://edge-data-latency.vercel.app/)
- [Free database services list (maintained)](https://github.com/DmitryScaletta/free-database-services)
- [Article by Lee Robinson from Jan 28, 2023](https://leerob.substack.com/p/databases-serverless-edge)
- [Article by Alex Patterson from June 6, 2023](https://codingcat.dev/post/2023-databases-for-serverless)
- [Comparison by Pritam Barhate from March 29, 2023](https://mobisoftinfotech.com/resources/blog/serverless-database/)
- [Article by Jignesh Solanki from Dec 12, 2021](https://www.simform.com/blog/serverless-databases/)
- [Article by Alex DeBrie from June 20, 2019](https://www.serverless.com/blog/choosing-a-database-with-serverless)
- [7+ Free PostgreSQL Hosting Platforms by Probir Sarkar from Nov 6, 2024](https://dev.to/probir-sarkar/7-free-postgresql-hosting-platforms-for-developers-in-2024-fi5)
- [Serverless Database Query Performance](https://bejamas.com/compare/neon-vs-supabase-vs-xata)
- [Dedicated SQL Pool vs. Serverless SQL—Comparison and Uses from Feb 10, 2022](https://www.royalcyber.com/blogs/dedicated-sql-pool-vs-serverless-sql/)
