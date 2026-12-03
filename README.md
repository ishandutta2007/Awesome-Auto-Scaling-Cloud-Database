<p align="center">
  <img src="assets/banner.svg" alt="Awesome Auto-Scaling Cloud Database Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Auto-Scaling Cloud Database

> **Top Auto-Scaling Cloud Databases (Open-Source & SaaS)** 🌟 *Star this repository if you find it useful!* 🌟

A curated, SEO-friendly directory of the best **open-source auto-scaling cloud databases**, **distributed SQL & NewSQL elastic databases** (CockroachDB, TiDB, YugabyteDB, OceanBase), **serverless Postgres & scale-to-zero compute-storage separated engines** (Supabase, Neon, TimescaleDB, OrioleDB), **MySQL horizontal sharding & Vitess proxies**, **distributed edge SQLite** (libSQL/Turso, rqlite, LiteFS, Litestream), **elastic NoSQL & analytical engines** (ClickHouse, SurrealDB, Dragonfly, Valkey, ScyllaDB), **Kubernetes cloud-native database operators**, and **commercial SaaS auto-scaling databases**.

---

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [🌐 Distributed SQL & Elastic Scale-Out Databases](#-distributed-sql--elastic-scale-out-databases)
  - [🐘 Serverless Postgres, Scale-to-Zero & Compute-Storage Separated Engines](#-serverless-postgres-scale-to-zero--compute-storage-separated-engines)
  - [🐬 MySQL Horizontal Sharding & Elastic Proxy Engines](#-mysql-horizontal-sharding--elastic-proxy-engines)
  - [🪶 Distributed Edge SQLite & Embedded Serverless Engines](#-distributed-edge-sqlite--embedded-serverless-engines)
  - [⚡ Elastic NoSQL, Key-Value & Analytical Databases](#-elastic-nosql-key-value--analytical-databases)
  - [☸️ Kubernetes Cloud-Native Database Operators & Connection Poolers](#️-kubernetes-cloud-native-database-operators--connection-poolers)
- [☁️ SaaS / Hosted Platforms](#-saas--hosted-platforms)
  - [📊 Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 🛠️ Open-Source Software

### 🌐 Distributed SQL & Elastic Scale-Out Databases

* [TiDB](https://pingcap.com) [![GitHub_Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers) - Open-source, cloud-native distributed SQL database supporting Hybrid Transactional and Analytical Processing (HTAP) with independent horizontal compute and storage scaling. ([Source Code](https://github.com/pingcap/tidb))
* [CockroachDB (Core)](https://cockroachlabs.com) [![GitHub_Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers) - Distributed SQL database engineered for elastic scale, automated shard rebalancing, and survivable multi-region cloud deployments. ([Source Code](https://github.com/cockroachdb/cockroach))
* [Apache Doris](https://doris.apache.org) [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers) - Easy-to-use, high-performance open-source real-time analytical database with elastic compute-storage separation. ([Source Code](https://github.com/apache/doris))
* [Citus (Microsoft)](https://citusdata.com) [![GitHub_Stars](https://img.shields.io/github/stars/citusdata/citus?style=social&color=white)](https://github.com/citusdata/citus/stargazers) - Open-source PostgreSQL extension transforming Postgres into a distributed database capable of horizontal sharding and elastic worker scaling. ([Source Code](https://github.com/citusdata/citus))
* [StarRocks](https://www.starrocks.io) [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers) - Next-generation, high-performance sub-second analytical database with elastic compute-storage separation and vectorized execution. ([Source Code](https://github.com/StarRocks/starrocks))
* [YugabyteDB](https://yugabyte.com) [![GitHub_Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers) - High-performance, cloud-native distributed SQL database built on PostgreSQL with elastic horizontal scaling, multi-region resilience, and zero-downtime rebalancing. ([Source Code](https://github.com/yugabyte/yugabyte-db))
* [OceanBase](https://www.oceanbase.com) [![GitHub_Stars](https://img.shields.io/github/stars/oceanbase/oceanbase?style=social&color=white)](https://github.com/oceanbase/oceanbase/stargazers) - Enterprise-grade, open-source distributed relational database supporting MySQL and Oracle compatibility with native multi-tenancy and elastic scaling. ([Source Code](https://github.com/oceanbase/oceanbase))

### 🐘 Serverless Postgres, Scale-to-Zero & Compute-Storage Separated Engines

* [Supabase (Self-Hosted Stack)](https://supabase.com) [![GitHub_Stars](https://img.shields.io/github/stars/supabase/supabase?style=social&color=white)](https://github.com/supabase/supabase/stargazers) - Open-source Firebase alternative built around PostgreSQL, Supavisor connection pooling, PostgREST, and storage for scalable cloud backends. ([Source Code](https://github.com/supabase/supabase))
* [TimescaleDB](https://www.timescale.com) [![GitHub_Stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers) - Open-source time-series and analytical SQL database built on PostgreSQL with automatic chunking, compression, and elastic cloud scaling. ([Source Code](https://github.com/timescale/timescaledb))
* [Neon (Open-Source Serverless Postgres)](https://neon.tech) [![GitHub_Stars](https://img.shields.io/github/stars/neondatabase/neon?style=social&color=white)](https://github.com/neondatabase/neon/stargazers) - Open-source architecture separating PostgreSQL storage and compute with copy-on-write branching, bottomless S3 storage, and instant autoscaling/scale-to-zero. ([Source Code](https://github.com/neondatabase/neon))
* [ElectricSQL](https://electric-sql.com) [![GitHub_Stars](https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white)](https://github.com/electric-sql/electric/stargazers) - Open-source Postgres sync engine enabling reactive, local-first, and edge-cached read scaling for cloud applications. ([Source Code](https://github.com/electric-sql/electric))
* [OrioleDB](https://orioledb.com) [![GitHub_Stars](https://img.shields.io/github/stars/orioledb/orioledb?style=social&color=white)](https://github.com/orioledb/orioledb/stargazers) - Modern cloud-native storage engine for PostgreSQL designed for decoupled compute/storage, S3 object storage tiering, and high-concurrency scaling. ([Source Code](https://github.com/orioledb/orioledb))

### 🐬 MySQL Horizontal Sharding & Elastic Proxy Engines

* [Dolt](https://www.dolthub.com) [![GitHub_Stars](https://img.shields.io/github/stars/dolthub/dolt?style=social&color=white)](https://github.com/dolthub/dolt/stargazers) - Git-for-data SQL database (MySQL-compatible) supporting instant branching, merging, diffing, and distributed replication. ([Source Code](https://github.com/dolthub/dolt))
* [Vitess (CNCF)](https://vitess.io) [![GitHub_Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers) - CNCF graduated open-source database clustering system for horizontal sharding of MySQL at massive scale (originally created at YouTube and powering PlanetScale). ([Source Code](https://github.com/vitessio/vitess))
* [Apache ShardingSphere](https://shardingsphere.apache.org) [![GitHub_Stars](https://img.shields.io/github/stars/apache/shardingsphere?style=social&color=white)](https://github.com/apache/shardingsphere/stargazers) - Open-source distributed database ecosystem transforming any database into a distributed, elastically scalable system with read/write splitting and sharding. ([Source Code](https://github.com/apache/shardingsphere))
* [ProxySQL](https://proxysql.com) [![GitHub_Stars](https://img.shields.io/github/stars/sysown/proxysql?style=social&color=white)](https://github.com/sysown/proxysql/stargazers) - High-performance, high-availability protocol-aware proxy for MySQL enabling dynamic connection multiplexing, read/write routing, and auto-failover. ([Source Code](https://github.com/sysown/proxysql))

### 🪶 Distributed Edge SQLite & Embedded Serverless Engines

* [rqlite](https://rqlite.io) [![GitHub_Stars](https://img.shields.io/github/stars/rqlite/rqlite?style=social&color=white)](https://github.com/rqlite/rqlite/stargazers) - Lightweight, open-source distributed relational database built on SQLite and Raft consensus for fault-tolerant, self-clustering deployments. ([Source Code](https://github.com/rqlite/rqlite))
* [libSQL (Turso)](https://turso.tech) [![GitHub_Stars](https://img.shields.io/github/stars/tursodatabase/libsql?style=social&color=white)](https://github.com/tursodatabase/libsql/stargazers) - Open-source, open-contribution fork of SQLite engineered for serverless environments, HTTP/WebSocket access, embedded replicas, and edge scaling. ([Source Code](https://github.com/tursodatabase/libsql))
* [Litestream](https://litestream.io) [![GitHub_Stars](https://img.shields.io/github/stars/benbjohnson/litestream?style=social&color=white)](https://github.com/benbjohnson/litestream/stargazers) - Standalone streaming replication tool for SQLite that continuously replicates databases to S3-compatible object storage for serverless durability. ([Source Code](https://github.com/benbjohnson/litestream))
* [LiteFS (Fly.io)](https://fly.io/docs/litefs/) [![GitHub_Stars](https://img.shields.io/github/stars/superfly/litefs?style=social&color=white)](https://github.com/superfly/litefs/stargazers) - Open-source FUSE-based distributed file system that transparently replicates SQLite databases across globally distributed nodes. ([Source Code](https://github.com/superfly/litefs))

### ⚡ Elastic NoSQL, Key-Value & Analytical Databases

* [ClickHouse](https://clickhouse.com) [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) - Blazing-fast, open-source column-oriented DBMS for real-time analytics with elastic distributed clustering and object storage tiering. ([Source Code](https://github.com/ClickHouse/ClickHouse))
* [SurrealDB](https://surrealdb.com) [![GitHub_Stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers) - Cloud-native multi-model database (document, graph, relational, vector) built in Rust with separated storage and compute layers for elastic scaling. ([Source Code](https://github.com/surrealdb/surrealdb))
* [Dragonfly](https://dragonflydb.io) [![GitHub_Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers) - Modern, multi-threaded in-memory datastore drop-in compatible with Redis and Memcached, scaling vertically and horizontally on cloud instances. ([Source Code](https://github.com/dragonflydb/dragonfly))
* [Valkey](https://valkey.io) [![GitHub_Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers) - Linux Foundation open-source high-performance key-value datastore (Redis fork) supporting clustered horizontal sharding and serverless caching. ([Source Code](https://github.com/valkey-io/valkey))
* [ScyllaDB (Open Source)](https://scylladb.com) [![GitHub_Stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white)](https://github.com/scylladb/scylladb/stargazers) - Monstrously fast, low-latency open-source NoSQL wide-column database (DynamoDB / Cassandra compatible) engineered in C++ for linear horizontal scaling. ([Source Code](https://github.com/scylladb/scylladb))
* [FerretDB](https://ferretdb.com) [![GitHub_Stars](https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white)](https://github.com/FerretDB/FerretDB/stargazers) - Open-source MongoDB-compatible document database proxy backed by PostgreSQL and DocumentDB engines. ([Source Code](https://github.com/FerretDB/FerretDB))
* [Apache Cassandra](https://cassandra.apache.org) [![GitHub_Stars](https://img.shields.io/github/stars/apache/cassandra?style=social&color=white)](https://github.com/apache/cassandra/stargazers) - Proven open-source distributed NoSQL database delivering linear elastic scalability and continuous availability across multi-cloud clusters. ([Source Code](https://github.com/apache/cassandra))

### ☸️ Kubernetes Cloud-Native Database Operators & Connection Poolers

* [CloudNativePG](https://cloudnative-pg.io) [![GitHub_Stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers) - CNCF open-source Kubernetes operator managing the full lifecycle of highly available PostgreSQL clusters with declarative scaling and automated failover. ([Source Code](https://github.com/cloudnative-pg/cloudnative-pg))
* [Zalando Postgres Operator](https://github.com/zalando/postgres-operator) [![GitHub_Stars](https://img.shields.io/github/stars/zalando/postgres-operator?style=social&color=white)](https://github.com/zalando/postgres-operator/stargazers) - Production-proven Kubernetes operator for deploying, scaling, and managing highly available PostgreSQL clusters with Patroni. ([Source Code](https://github.com/zalando/postgres-operator))
* [PgBouncer](https://pgbouncer.org) [![GitHub_Stars](https://img.shields.io/github/stars/pgbouncer/pgbouncer?style=social&color=white)](https://github.com/pgbouncer/pgbouncer/stargazers) - Lightweight, battle-tested connection pooler for PostgreSQL essential for absorbing bursty serverless traffic spikes. ([Source Code](https://github.com/pgbouncer/pgbouncer))
* [KubeBlocks](https://kubeblocks.io) [![GitHub_Stars](https://img.shields.io/github/stars/apecloud/kubeblocks?style=social&color=white)](https://github.com/apecloud/kubeblocks/stargazers) - Open-source Kubernetes operator providing unified lifecycle management, vertical/horizontal autoscaling, and backups for MySQL, PostgreSQL, Redis, MongoDB, and Qdrant. ([Source Code](https://github.com/apecloud/kubeblocks))
* [Supavisor (Supabase)](https://github.com/supabase/supavisor) [![GitHub_Stars](https://img.shields.io/github/stars/supabase/supavisor?style=social&color=white)](https://github.com/supabase/supavisor/stargazers) - Cloud-native, multi-tenant Postgres connection pooler written in Elixir capable of handling millions of concurrent serverless connections. ([Source Code](https://github.com/supabase/supavisor))



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

The global cloud database and DBaaS market is estimated at **$23.6 billion to $37.4 billion** in 2025 (growing at ~17%–20% CAGR). The sector exhibits a **dual market structure**: it is **highly concentrated** at the hyperscaler infrastructure layer (with the top 5 players—AWS, Microsoft, Snowflake, Google Cloud, and MongoDB—commanding over 82% of core DBaaS share), yet **moderately fragmented** at the specialized workload layer—making it a "best-of-breed ecosystem" rather than a pure winner-take-all market.

| Platform | Description | Starting Tier Pricing | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| [Amazon DynamoDB (On-Demand)](https://amazon.com) | Fully managed, serverless NoSQL key-value and document database scaling automatically to millions of requests per second with single-digit millisecond latency. | $0/month (Always Free); On-Demand bills per million Read/Write Request Units | **Always Free:** 25 GB storage + 25 RCU / 25 WCU (Provisioned mode only; On-Demand requests are billed from $0) | **$128.7B** annual revenue (AWS, 2025) |
| [Amazon Aurora Serverless v2](https://amazon.com) | On-demand, auto-scaling configuration for Amazon Aurora (MySQL & PostgreSQL) that scales capacity instantaneously in fine-grained increments. | ~$0.12/ACU-hour (Standard, 0.5 ACU minimum) / ~$0.16/ACU-hour (I/O-Optimized) | **New Account Credits:** Up to $200 in AWS credits (6–12 months); eligible for up to 4 ACUs & 1 GiB storage while credits last (no permanent free tier) | **$128.7B** annual revenue (AWS, 2025) |
| [MongoDB Atlas (Auto-Scale & Serverless)](https://mongodb.com) | Multi-cloud developer data platform featuring automatic storage and cluster tier auto-scaling, sharding, and Atlas Vector Search. | Flex Tier from $8–$30/month (5 GB storage); Dedicated M10+ from ~$57/month | **Always Free (M0):** 512 MB logical storage, shared RAM & shared vCPU | **$2.01B** annual revenue (FY2025) / ~$34.16B market cap |
| [CockroachDB Serverless & Dedicated](https://cockroachlabs.com) | Cloud-native distributed SQL database offering instant scale-to-zero, automatic request-unit elasticity, and multi-region survivability. | $0/month (Basic); usage-based beyond free tier | **Always Free (Basic):** 50 million Request Units (RUs)/month, 10 GiB storage/month | **$5B** valuation (Series F) / ~$150M+ est. ARR |
| [TiDB Serverless (PingCAP)](https://pingcap.com) | Fully managed, auto-scaling MySQL-compatible HTAP cloud database with instant branching, scale-to-zero, and built-in vector search. | $0/month (TiDB Cloud Starter); $0.10/M RUs, $0.20/GiB-mo row storage beyond free tier | **Always Free:** 50 million RUs/month, 5 GiB row storage, 5 GiB columnar storage per instance (up to 5 instances) | **$3B** valuation / ~$13M–$70M est. ARR |
| [Neon Serverless Postgres](https://neon.tech) | Fully managed serverless PostgreSQL featuring instant database branching, autoscaling compute, scale-to-zero, and `pgvector` support. | Launch Plan from ~$0.106/CU-hour + $0.35/GB-month | **Always Free:** 100 CU-hours/project/month, 1 GB storage/project (up to 20 GB total), 5 GB egress, scales to 2 CU | **$1B** acquisition valuation (Databricks, 2025) / ~$22M–$46M est. ARR |
| [PlanetScale](https://planetscale.com) | MySQL-compatible serverless database platform powered by Vitess offering non-blocking schema changes, horizontal sharding, and high throughput. | $5/month (`PS-5` single-node Postgres: 1/16 vCPU, 512 MB RAM); $39/month (MySQL/Vitess) | **No Free Tier or Trial:** Hobby tier deprecated; billing begins immediately upon provisioning | **$105M** raised ($80M Series A valuation) / ~$10M–$50M est. ARR |
| [Upstash](https://upstash.com) | Serverless data platform offering per-request-priced Redis/Valkey, Vector, and QStash databases engineered for edge and serverless runtimes. | Pay-As-You-Go: $0.20/100K commands + $0.25/GB-month; Fixed plans from $10/month (250 MB) | **Always Free:** 500,000 commands/month, 250 MB storage, 10 GB bandwidth/month (1 database) | **$12M–$13M** raised (Series A) / >$1M ARR |


---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Auto-Scaling-Cloud-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Auto-Scaling-Cloud-Database&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Auto-Scaling Cloud Database**! 🙏

If this curated list helped you discover a great database engine or cloud platform, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new projects
- 📢 **Sharing** it with your team and developer community

You can also support my open-source work by buying me a coffee via my Sponsor Dashboard:
☕ **[Sponsor @ishandutta2007 on GitHub](https://github.com/sponsors/ishandutta2007)**
