# Comparing hosts for serverless cloud SQL databases

This document provides a comparison between hosted, serverless (no cost or management to spin down to zero) providers of SQL cloud databases.

**Last verified: July 2, 2026.** Prices are US-region (us-east-1 or equivalent) and vary by region. Each provider's sources are listed in [Provider Sources](#provider-sources).

Removed providers:

* PlanetScale has been removed due to their [ending of free plans](https://planetscale.com/docs/planetscale-plans) (April 2024). Still no free tier as of mid-2026, though [PlanetScale for Postgres](https://planetscale.com/blog/planetscale-for-postgres-is-generally-available) (GA Sept 2025) now starts at [$5/mo for a single-node database](https://planetscale.com/blog/5-dollar-planetscale).
* Render has been removed since their free Postgres [expires after 30 days](https://render.com/docs/free).
* Tembo has been removed since their free plan is disabled after 14 days.
* Nhost has been removed since they sporadically shut down active projects.
* **Gel (fka EdgeDB)** has been removed: Gel Cloud [shut down on January 31, 2026](https://www.geldata.com/blog/gel-joins-vercel) and the team joined Vercel. The [open-source project](https://github.com/geldata/gel) can still be self-hosted but has seen no commits since December 2025.
* **Xata** has been removed: the classic serverless product ("Xata Lite") [was retired on February 28, 2026](https://lite.xata.io/), and the relaunched [Xata Postgres platform](https://xata.io/blog/xata-is-now-open-source) is usage-based with [no ongoing free tier](https://xata.io/blog/postgres-free-tier) (self-hosting the Apache-2.0 core is free).
* **LiteFS (Fly.io)** has been removed: [LiteFS Cloud was sunset on October 15, 2024](https://community.fly.io/t/sunsetting-litefs-cloud/20829), Fly.io [dropped free allowances for new organizations](https://fly.io/docs/about/billing/) (October 2024), and the [LiteFS repo](https://github.com/superfly/litefs) has been dormant since April 2025 — Fly's focus has [shifted back to Litestream](https://fly.io/blog/litestream-v050-is-here/).

Please join our [discussions](https://github.com/hbmartin/comparison-serverless-cloud-sql-databases/discussions) or fix/update information by [editing this doc](https://github.com/hbmartin/comparison-serverless-cloud-sql-databases/edit/main/README.md)!

See also the [Python FaaS Comparison](https://github.com/hbmartin/comparison-hosts-serverless-cloud-function-faas-for-python)

See also the [Authentication Providers Comparison](https://github.com/hbmartin/comparison-web-app-authentication-providers?tab=readme-ov-file)

- [DevEx](#devex)
- [Pricing](#pricing)
- [Runtime Limits](#runtime-limits)
- [Discussions, Community, and Support](#discussions-community-and-support)
- [Provider Sources](#provider-sources)
- [References and Useful Links](#references-and-useful-links)

## DevEx

|                                 | Dialect                                                      | Status              | Cloud              | Cnxn                | OSS  | Examples                                                     | Docs |
| ------------------------------- | ------------------------------------------------------------ | ------------------- | ------------------ | ------------------- | ---- | ------------------------------------------------------------ | ---- |
| **Aurora DSQL (AWS)**           | [Postgres compat.](https://aws.amazon.com/rds/aurora/dsql/faqs/) | GA (May 2025)       | AWS (multi-region) | TCP                 | 🚫    | [Link](https://github.com/aws-samples/aurora-dsql-samples)   |      |
| **Aurora Serverless v2 (AWS)²** | PostgreSQL / MySQL                                           | GA                  | AWS                | TCP                 | 🚫    |                                                              |      |
| **Azure SQL Serverless**        | T-SQL                                                        | GA                  | Azure              | TDS                 | 🚫    |                                                              |      |
| **CockroachDB (Basic)**         | [Postgres compat.](https://www.cockroachlabs.com/docs/stable/postgresql-compatibility) | GA                  | AWS / GCP          | Pool                | ✅    | [Link](https://www.cockroachlabs.com/docs/stable/example-apps) | 🚀    |
| **D1 (Cloudflare)**             | SQLite                                                       | GA                  | Cloudflare         | HTTP / Binding      | 🚫    | [Link](https://developers.cloudflare.com/d1/get-started/)    | 🚀    |
| **MotherDuck**                  | DuckDB                                                       | GA (June 2024)      | AWS                | `md:` driver / WASM | 🚫    | [Link](https://motherduck.com/docs/getting-started/)         |      |
| **Neon**                        | PostgreSQL 14–18                                             | GA                  | AWS ³              | TCP + Pool + HTTP/WS | ✅    | [Link](https://neon.com/docs/get-started-with-neon/frameworks) | 🚀    |
| **Nile**                        | PostgreSQL 15 ⁴                                              | Public preview      | AWS                | Pool                |      | [Link](https://github.com/niledatabase/niledatabase/tree/main/examples) | 👍    |
| **Prisma Postgres**             | PostgreSQL 17 ¹                                              | GA (Feb 2025)       | Unikraft bare metal + Cloudflare | TCP + Pool + HTTP | ✅    | [Link](https://github.com/prisma/prisma-examples)            | 🚀    |
| **SQLite AI (fka SQLite Cloud)** | SQLite                                                      | Available           |                    | Drivers + sync      | ✅    | [Link](https://github.com/sqlitecloud/examples)              |      |
| **Supabase**                    | PostgreSQL                                                   | GA (April 2024)     | AWS                | TCP + Pool + HTTP   | ✅    | [Link](https://github.com/supabase/supabase/tree/master/examples) | 🚀    |
| **SurrealDB (Surreal Cloud)**   | SurrealQL (SQL-ish) ⁵                                        | Cloud beta / engine 3.0 GA | AWS         | HTTP / WS           | ✅    | [Link](https://github.com/surrealdb/examples)                | 🚀    |
| **Turso**                       | SQLite (libSQL) ⁶                                            | GA                  | AWS                | Embed + HTTP        | ✅    | [Link](https://github.com/tursodatabase/awesome-turso)       | 🚀    |

1. Prisma Postgres originally required the Prisma client over HTTP; [direct TCP connections became GA ~October 2025](https://www.prisma.io/blog/orm-v6-17-0-new-usage-metrics-and-direct-connections-in-ga-for-prisma-postgres), so any Postgres tool now works. It scales to zero with [millisecond resumes via unikernel snapshots](https://www.prisma.io/blog/cloudflare-unikernels-and-bare-metal-life-of-a-prisma-postgres-query).
2. Aurora Serverless v2 [now scales to 0 ACUs](https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-aurora-serverless-v2-scaling-zero-capacity/) (November 2024): auto-pause after ≥5 min idle, resume in ~15 s, [no compute charges while paused](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html) (storage still billed).
3. Neon was [acquired by Databricks](https://www.databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems) (May 2025); the product continues standalone (and powers Databricks Lakebase). Neon's [Azure regions are deprecated](https://neon.com/docs/import/azure-regions-deprecation) for new projects.
4. Nile is Postgres protocol-compatible but [does not support](https://www.thenile.dev/docs/postgres/postgres-compatibility) user-defined functions/triggers, sequences on tenant tables, or RLS policies.
5. SurrealQL is SQL-inspired (SELECT/WHERE/GROUP BY) but a [distinct multi-model language](https://surrealdb.com/docs/surrealql), not wire- or syntax-compatible with any SQL standard.
6. Turso Cloud runs on libSQL (their C fork of SQLite); their [ground-up Rust rewrite](https://turso.tech/blog/turso-the-next-evolution-of-sqlite) of SQLite is in beta and being rolled in gradually. New accounts run on AWS; Fly.io was the [legacy infrastructure](https://turso.tech/blog/turso-cloud-debuts-the-new-developer-plan).

## Pricing

Note that the "Free Plan" is intended to represent ongoing free resources i.e. not trials or sign-up credits.

|                                              | **Free Plan**                                                | Bill Limits | **First Paid Tier**                                          |
| -------------------------------------------- | ------------------------------------------------------------ | ----------- | ------------------------------------------------------------ |
| **[Aurora DSQL (AWS)](https://aws.amazon.com/rds/aurora/dsql/pricing/)** | 100k DPUs + 1 GB storage / mo (ongoing, no expiry)           |             | $8 / 1M DPUs + $0.33 / GB-mo                                 |
| **[Aurora Serverless v2 (AWS)](https://aws.amazon.com/rds/aurora/pricing/)** | None ongoing ⁷                                               |             | $0.12 / ACU (~2 GiB RAM) hour + $0.10 / GB-mo storage + $0.20 / 1M I/O (Standard tier; I/O-Optimized: $0.156 / ACU-hr, no I/O charge) |
| **[Azure SQL Serverless](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer)** | 10 DBs × 100k vCore-seconds / mo + 32 GB each (lifetime of subscription) | Yes ⁸       | ~$0.000145 / vCore-second (≈$0.52 / vCore-hr) + ~$0.115 / GB-mo |
| **[CockroachDB Basic](https://www.cockroachlabs.com/pricing/)** | $15 / mo in credits ≈ 50M RUs + 10 GiB (payment method required) | Yes         | $0.20 / 1M RUs + $0.50 / GiB-mo (over credits)               |
| **[D1 (Cloudflare)](https://developers.cloudflare.com/d1/platform/pricing/)** | 5M RR / day + 100k RW / day + 5 GB                           |             | $5 / mo for 25B RR + 50M RW / mo + 5 GB, after $0.001 / M RR + $1.00 / M RW + $0.75 / GB-mo |
| **[MotherDuck](https://motherduck.com/product/pricing/)**  | Lite: 10 GB storage + 10 CU-hrs compute / mo, 3 users ⁹      |             | Usage-based: compute from $0.60 / CU-hr (Pulse) + ~$0.04 / GB-mo storage; Business plan $250 / mo |
| **[Neon](https://neon.com/pricing)**         | 100 projects × 0.5 GB + 100 CU-hrs / mo each, 5 GB egress    |             | Launch: usage-based, no minimum (since Dec 2025) — $0.106 / CU-hr + $0.35 / GB-mo |
| **[Nile](https://www.thenile.dev/pricing)**  | 1 GB storage, 50M query tokens, 500 connections              |             | $15 / mo = 5 GB storage (+ $1.00 / GB), 150M query tokens (+ $0.05 / M) |
| **[Prisma Postgres](https://www.prisma.io/pricing)** | 1 GiB storage, 100k ops / mo, 10 databases                   | Yes         | $10 / mo = 10 GB storage (+ $2.00 / GB), 1M ops (+ $0.008 / 1k), 1,000 databases |
| **[SQLite AI](https://www.sqlite.ai/pricing)** | 512 MB storage ¹⁰                                            |             | Dev $19 / mo = 3 GB; Pro $79 / mo = 30 GB                    |
| **[Supabase](https://supabase.com/pricing)** | 500 MB DB, 5 GB egress, 50k MAU, 2 active projects (paused after 1 week inactivity) | Yes         | $25 / mo = 8 GB disk (+ $0.125 / GB), 100k MAU, 250 GB egress (+ $0.09 / GB), incl. $10 compute credits |
| **[SurrealDB (Surreal Cloud)](https://surrealdb.com/pricing)** | 1 free instance (0.25 vCPU / 1 GB RAM), 1 GB storage (read-only if exceeded) |             | Usage-based: Burstable from ~$0.021 / hr (0.5 vCPU / 1 GB); General Purpose from ~$0.135 / hr |
| **[Turso](https://turso.tech/pricing)**      | 100 DBs (100 active), 5 GB total, 500M RR + 10M RW / mo      |             | Developer $4.99 / mo = 9 GB, 2.5B RR / mo; Scaler $24.92 / mo = 24 GB |

RUs = CPU + IOPs, DPU = Distributed Processing Unit, CU = compute unit, ACU = Aurora Capacity Unit, mo = month, M = million, k = thousand, RR = rows read, RW = rows written, B = billion, ops = operations, MAU = monthly active (auth) users

7. AWS [replaced its legacy 12-month free tier with up to $200 in signup credits](https://aws.amazon.com/blogs/aws/aws-free-tier-update-new-customers-can-get-started-and-explore-aws-with-up-to-200-in-credits/) (July 2025). A [free-plan Aurora PostgreSQL offer](https://aws.amazon.com/about-aws/whats-new/2026/03/amazon-aurora-postgresql-aws-free-tier/) (up to 4 ACUs + 1 GiB, max 6 months) launched March 2026 — a trial, not ongoing.
8. On the Azure free offer, when the monthly vCore-second allowance is exhausted you choose between auto-pause-until-next-month or continuing at standard rates ([docs](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer)).
9. MotherDuck [restructured pricing between Dec 2025 and Feb 2026](https://motherduck.com/product/pricing/): the former $25/mo Lite minimum became a free starter tier. Storage rate reported as $0.04/GB-mo in 2026 sources vs $0.08 earlier — verify on the pricing page.
10. SQLite AI (rebranded from SQLite Cloud / sqlitecloud.io) plan figures are from the [official pricing page](https://www.sqlite.ai/pricing).

## Runtime Limits

|                                | DB Size            |                     | # DBs              |                | Duration        |
| ------------------------------ | ------------------ | ------------------- | ------------------ | -------------- | --------------- |
|                                | **Default / Free** | **Max / Paid**      | **Default / Free** | **Max / Paid** |                 |
| **Aurora DSQL (AWS)**          | 1 GB free          |                     |                    |                |                 |
| **Aurora Serverless v2 (AWS)** |                    | 128 TiB (cluster)   |                    |                |                 |
| **Azure SQL Serverless**       | 32 GB (free offer) | 4 TB (GP serverless) | 10 (free offer)    |                |                 |
| **CockroachDB (Basic)**        | 10 GiB (credits)   | 3 TiB               |                    |                |                 |
| **D1**                         | 500 MB / DB        | 10 GB / DB          | 10                 | 50k            | 30 s (REST/batch) |
| **MotherDuck**                 | 10 GB              |                     |                    |                |                 |
| **Neon**                       | 0.5 GB / project   |                     | 100 projects       |                |                 |
| **Prisma Postgres**            | 1 GiB              |                     | 10                 | 1,000          |                 |
| **SQLite AI**                  | 512 MB             | 30 GB (Pro)         |                    |                |                 |
| **Supabase**                   | 500 MB             | Expandable disk     | 2 active           |                |                 |
| **SurrealDB (Surreal Cloud)**  | 1 GB               |                     | 1 instance         |                |                 |
| **Turso**                      | 5 GB total         | 9–24 GB total       | 100                | 1,000+         |                 |

Sources: [Aurora DSQL pricing](https://aws.amazon.com/rds/aurora/dsql/pricing/), [Aurora storage limits](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_Limits.html), [Azure resource limits](https://learn.microsoft.com/en-us/azure/azure-sql/database/resource-limits-vcore-single-databases), [CockroachDB Basic cluster planning](https://www.cockroachlabs.com/docs/cockroachcloud/plan-your-cluster-basic), [D1 limits](https://developers.cloudflare.com/d1/platform/limits/), [MotherDuck pricing](https://motherduck.com/product/pricing/), [Neon plans](https://neon.com/docs/introduction/plans), [Prisma pricing](https://www.prisma.io/pricing), [SQLite AI pricing](https://www.sqlite.ai/pricing), [Supabase pricing](https://supabase.com/pricing), [Surreal Cloud FAQs](https://surrealdb.com/docs/cloud/faqs), [Turso pricing](https://turso.tech/pricing)

## Discussions, Community, and Support

|                                | Ours | Forum                                                        | GitHub                                                       | SO                                                           | Reddit                                                 |
| ------------------------------ | ---- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------ |
| **Aurora (AWS, v2 & DSQL)**    |      | [AWS re:Post](https://repost.aws/)                           | [DSQL samples](https://github.com/aws-samples/aurora-dsql-samples) | [SO](https://stackoverflow.com/questions/tagged/amazon-aurora) | [r/aws](https://www.reddit.com/r/aws/)                 |
| **Azure SQL Serverless**       |      | [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/) [Tech Community](https://techcommunity.microsoft.com/category/azuresql) | [sql-docs](https://github.com/MicrosoftDocs/sql-docs)        | [SO](https://stackoverflow.com/questions/tagged/azure-sql-database) | [r/AZURE](https://www.reddit.com/r/AZURE/)             |
| **CockroachDB**                |      | [Forum](https://forum.cockroachlabs.com/) [Slack](https://cockroa.ch/slack) | [GitHub](https://github.com/cockroachdb/cockroach)           | [SO](https://stackoverflow.com/questions/tagged/cockroachdb) | [r/CockroachDB](https://www.reddit.com/r/CockroachDB/) |
| **D1 (Cloudflare)**            |      | [Forum](https://community.cloudflare.com/) [Discord](https://discord.com/invite/cloudflaredev) | [Projects](https://developers.cloudflare.com/d1/reference/community-projects/) | [SO](https://stackoverflow.com/questions/tagged/cloudflare-workers) | [r/CloudFlare](https://www.reddit.com/r/CloudFlare/)   |
| **MotherDuck**                 |      | [Forum](https://community.motherduck.com/) [Slack](https://slack.motherduck.com/) |                                                              |                                                              |                                                        |
| **Neon**                       |      | [Discord](https://neon.com/blog/neon-is-now-on-discord)      | [GitHub](https://github.com/neondatabase/neon)               |                                                              | [r/Neon_Postgres](https://www.reddit.com/r/Neon_Postgres/) |
| **Nile**                       |      |                                                              | [GitHub](https://github.com/niledatabase/niledatabase)       |                                                              |                                                        |
| **Prisma Postgres**            |      | [Discussions](https://github.com/prisma/prisma/discussions)  | [GitHub](https://github.com/prisma/prisma)                   | [SO](https://stackoverflow.com/questions/tagged/prisma)      |                                                        |
| **SQLite AI**                  |      |                                                              | [GitHub](https://github.com/sqlitecloud)                     |                                                              |                                                        |
| **Supabase**                   |      | [Discussions](https://github.com/orgs/supabase/discussions)  | [GitHub](https://github.com/supabase/supabase)               | [SO](https://stackoverflow.com/questions/tagged/supabase)    | [r/Supabase](https://www.reddit.com/r/Supabase/)       |
| **SurrealDB**                  |      | [Discussions](https://github.com/orgs/surrealdb/discussions) [Support](https://support.surrealdb.com/) | [GitHub](https://github.com/surrealdb/surrealdb)             |                                                              | [r/surrealdb](https://www.reddit.com/r/surrealdb/)     |
| **Turso**                      |      | [Discord](https://discord.com/invite/turso)                  | [GitHub](https://github.com/tursodatabase)                   | [SO](https://stackoverflow.com/questions/tagged/turso)       |                                                        |

## Provider Sources

Primary sources used for the figures above (all official pages, verified July 2, 2026):

- **Aurora DSQL**: [pricing](https://aws.amazon.com/rds/aurora/dsql/pricing/) · [FAQs](https://aws.amazon.com/rds/aurora/dsql/faqs/) · [GA announcement, May 2025](https://aws.amazon.com/about-aws/whats-new/2025/05/amazon-aurora-dsql-generally-available/)
- **Aurora Serverless v2**: [pricing](https://aws.amazon.com/rds/aurora/pricing/) · [scaling to zero announcement, Nov 2024](https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-aurora-serverless-v2-scaling-zero-capacity/) · [auto-pause docs](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html) · [capacity docs (0–256 ACUs)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html)
- **Azure SQL Serverless**: [serverless tier overview](https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview) · [free offer](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-offer) · [free offer GA announcement](https://techcommunity.microsoft.com/blog/azuresqlblog/introducing-the-enhanced-azure-sql-database-free-offer-now-generally-available/4372418) · [pricing](https://azure.microsoft.com/en-us/pricing/details/azure-sql-database/single/)
- **CockroachDB**: [pricing](https://www.cockroachlabs.com/pricing/) · [pricing rebalance blog](https://www.cockroachlabs.com/blog/improved-cockroachdb-cloud-pricing/) · [costs docs](https://www.cockroachlabs.com/docs/cockroachcloud/costs) · [Basic cluster planning](https://www.cockroachlabs.com/docs/cockroachcloud/plan-your-cluster-basic)
- **D1**: [pricing](https://developers.cloudflare.com/d1/platform/pricing/) · [limits](https://developers.cloudflare.com/d1/platform/limits/) · [read replication (beta, Apr 2025)](https://developers.cloudflare.com/d1/best-practices/read-replication/)
- **MotherDuck**: [pricing](https://motherduck.com/product/pricing/) · [billing docs](https://motherduck.com/docs/about-motherduck/billing/pricing/) · [GA announcement, June 2024](https://motherduck.com/blog/announcing-motherduck-general-availability-data-warehousing-with-duckdb/) · [EU region](https://motherduck.com/product/eu-region/)
- **Neon**: [pricing](https://neon.com/pricing) · [plans docs](https://neon.com/docs/introduction/plans) · [usage-based pricing (minimums removed), Dec 2025](https://neon.com/blog/new-usage-based-pricing) · [Databricks acquisition, May 2025](https://www.databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems) · [serverless driver docs](https://neon.com/docs/serverless/serverless-driver)
- **Nile**: [pricing](https://www.thenile.dev/pricing) · [pricing blog](https://www.thenile.dev/blog/nile-pricing) · [public preview announcement, Sept 2024](https://www.thenile.dev/blog/nile-public-launch) · [Postgres compatibility](https://www.thenile.dev/docs/postgres/postgres-compatibility)
- **Prisma Postgres**: [pricing](https://www.prisma.io/pricing) · [GA changelog, Feb 2025](https://www.prisma.io/changelog/2025-02-20) · [direct TCP GA](https://www.prisma.io/blog/orm-v6-17-0-new-usage-metrics-and-direct-connections-in-ga-for-prisma-postgres) · [architecture](https://www.prisma.io/blog/cloudflare-unikernels-and-bare-metal-life-of-a-prisma-postgres-query) · [operations-based billing](https://www.prisma.io/blog/operations-based-billing)
- **SQLite AI**: [pricing](https://www.sqlite.ai/pricing) · [cloud product](https://www.sqlite.ai/cloud) · [docs](https://docs.sqlitecloud.io/docs/overview)
- **Supabase**: [pricing](https://supabase.com/pricing) · [GA announcement, Apr 2024](https://supabase.com/ga) · [connection docs](https://supabase.com/docs/guides/database/connecting-to-postgres) · [compute docs](https://supabase.com/docs/guides/platform/compute-and-disk)
- **SurrealDB**: [pricing](https://surrealdb.com/pricing) · [Surreal Cloud FAQs](https://surrealdb.com/docs/cloud/faqs) · [3.0 announcement, Feb 2026](https://surrealdb.com/blog/introducing-surrealdb-3-0--the-future-of-ai-agent-memory) · [3.1 release notes](https://surrealdb.com/blog/surrealdb-3-1-stability-diskann-and-a-new-release-process)
- **Turso**: [pricing](https://turso.tech/pricing) · [new plans blog, Mar 2025](https://turso.tech/blog/turso-cloud-debuts-the-new-developer-plan) · [SQLite rewrite](https://turso.tech/blog/turso-the-next-evolution-of-sqlite) · [embedded replicas docs](https://docs.turso.tech/features/embedded-replicas/introduction) · [offline sync beta](https://turso.tech/blog/turso-offline-sync-public-beta)

Providers evaluated but not included (no ongoing free serverless SQL tier): [PlanetScale](https://planetscale.com/docs/planetscale-plans) (no free plan), [Railway](https://docs.railway.com/pricing/free-trial) (30-day trial credit), [Render](https://render.com/docs/free) (30-day expiry), [Koyeb](https://www.koyeb.com/pricing) (free tier closed to new signups after the Mistral AI acquisition, Feb 2026), Genezio (databases discontinued after the [DeployApps rebrand](https://deployapps.dev/docs/)), [StarbaseDB](https://github.com/outerbase/starbasedb) (unmaintained after the Outerbase → Cloudflare acquisition), [Netlify Database](https://docs.netlify.com/build/data-and-storage/netlify-database/) (Neon-powered, GA Apr 2026 — effectively Neon; storage billing began July 1, 2026).

## References and Useful Links

- [Vercel Data Latency Tester](https://edge-data-latency.vercel.app/)
- [Neon's new pricing analyzed by Vantage from June 2025](https://www.vantage.sh/blog/neon-acquisition-new-pricing)
- [7+ Free PostgreSQL Hosting Platforms by Probir Sarkar from Nov 6, 2024](https://dev.to/probir-sarkar/7-free-postgresql-hosting-platforms-for-developers-in-2024-fi5)
- [Serverless Database Query Performance](https://bejamas.com/compare/neon-vs-supabase-vs-xata)
- [Free database services list (maintained) by Dmitry Scaletta](https://github.com/DmitryScaletta/free-database-services)
- [Article by Lee Robinson from Jan 28, 2023](https://leerob.substack.com/p/databases-serverless-edge)
- [Article by Alex Patterson from June 6, 2023](https://codingcat.dev/post/2023-databases-for-serverless)
- [Comparison by Pritam Barhate from March 29, 2023](https://mobisoftinfotech.com/resources/blog/serverless-database/)
- [Article by Jignesh Solanki from Dec 12, 2021](https://www.simform.com/blog/serverless-databases/)
- [Article by Alex DeBrie from June 20, 2019](https://www.serverless.com/blog/choosing-a-database-with-serverless)
- [Dedicated SQL Pool vs. Serverless SQL—Comparison and Uses from Feb 10, 2022](https://www.royalcyber.com/blogs/dedicated-sql-pool-vs-serverless-sql/)
