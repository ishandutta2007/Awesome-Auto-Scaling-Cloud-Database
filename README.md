# Awesome-Auto-Scaling-Cloud-Database

# Awesome Auto-Scaling Cloud Database [![Awesome](https://awesome.re)](https://awesome.re)

Top Auto Scaling Cloud Database (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source auto-scaling cloud database software, distributed SQL & NewSQL elastic databases (CockroachDB / TiDB / YugabyteDB alternatives), serverless Postgres & scale-to-zero compute-storage separated engines (Neon / OrioleDB / Supabase alternatives), distributed edge SQLite & Vitess sharding engines, Kubernetes cloud-native database operators, and commercial SaaS auto-scaling databases.

## Contents

- [Open-Source Software](#open-source-software)
  - [Distributed SQL & Elastic Scale-Out Databases (CockroachDB / TiDB / YugabyteDB)](#distributed-sql--elastic-scale-out-databases-cockroachdb--tidb--yugabytedb)
  - [Serverless Postgres, Scale-to-Zero & Compute-Storage Separated Engines (Neon / Supabase)](#serverless-postgres-scale-to-zero--compute-storage-separated-engines-neon--supabase)
  - [MySQL Horizontal Sharding & Elastic Proxy Engines (PlanetScale / Vitess)](#mysql-horizontal-sharding--elastic-proxy-engines-planetscale--vitess)
  - [Distributed Edge SQLite & Embedded Serverless Engines (Turso / libSQL)](#distributed-edge-sqlite--embedded-serverless-engines-turso--libsql)
  - [Elastic NoSQL, Key-Value & Distributed Document Databases](#elastic-nosql-key-value--distributed-document-databases)
  - [Kubernetes Cloud-Native Database Operators & Connection Poolers](#kubernetes-cloud-native-database-operators--connection-poolers)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Distributed SQL & Elastic Scale-Out Databases (CockroachDB / TiDB / YugabyteDB)

* [TiDB](https://pingcap.com) - Open-source, cloud-native distributed SQL database supporting Hybrid Transactional and Analytical Processing (HTAP) with independent horizontal compute and storage scaling. ([Source Code](https://github.com))
* [YugabyteDB](https://yugabyte.com) - High-performance, cloud-native distributed SQL database built on PostgreSQL with elastic horizontal scaling, multi-region resilience, and zero-downtime rebalancing. ([Source Code](https://github.com))
* [CockroachDB (Core)](https://cockroachlabs.com) - Distributed SQL database engineered for elastic scale, automated shard rebalancing, and survivable multi-region cloud deployments. ([Source Code](https://github.com))
* [Citus (Microsoft)](https://citusdata.com) - Open-source PostgreSQL extension transforming Postgres into a distributed database capable of horizontal sharding and elastic worker scaling. ([Source Code](https://github.com))
* [Apache Doris](https://apache.org) - Easy-to-use, high-performance open-source real-time analytical database with elastic compute-storage separation. ([Source Code](https://github.com))

### Serverless Postgres, Scale-to-Zero & Compute-Storage Separated Engines (Neon / Supabase)

* [Neon (Open-Source Serverless Postgres)](https://neon.tech) - Open-source architecture separating PostgreSQL storage and compute with copy-on-write branching, bottomless S3 storage, and instant autoscaling/scale-to-zero. ([Source Code](https://github.com))
* [Supabase (Self-Hosted Stack)](https://supabase.com) - Open-source Firebase alternative built around PostgreSQL, Supavisor connection pooling, PostgREST, and storage for scalable cloud backends. ([Source Code](https://github.com))
* [OrioleDB](https://orioledb.com) - Modern cloud-native storage engine for PostgreSQL designed for decoupled compute/storage, S3 object storage tiering, and high-concurrency scaling. ([Source Code](https://github.com))
* [pg_ivm / ElectricSQL](https://electric-sql.com) - Open-source Postgres sync engine enabling reactive, local-first, and edge-cached read scaling for cloud applications. ([Source Code](https://github.com))

### MySQL Horizontal Sharding & Elastic Proxy Engines (PlanetScale / Vitess)

* [Vitess (CNCF)](https://vitess.io) - CNCF graduated open-source database clustering system for horizontal sharding of MySQL at massive scale (originally created at YouTube and powering PlanetScale). ([Source Code](https://github.com))
* [Apache ShardingSphere](https://apache.org) - Open-source distributed database ecosystem transforming any database into a distributed, elastically scalable system with read/write splitting and sharding. ([Source Code](https://github.com))
* [ProxySQL](https://proxysql.com) - High-performance, high-availability protocol-aware proxy for MySQL enabling dynamic connection multiplexing, read/write routing, and auto-failover. ([Source Code](https://github.com))

### Distributed Edge SQLite & Embedded Serverless Engines (Turso / libSQL)

* [libSQL (Turso)](https://turso.tech) - Open-source, open-contribution fork of SQLite engineered for serverless environments, HTTP/WebSocket access, embedded replicas, and edge scaling. ([Source Code](https://github.com))
* [LiteFS (Fly.io)](https://fly.io) - Open-source FUSE-based distributed file system that transparently replicates SQLite databases across globally distributed nodes. ([Source Code](https://github.com))
* [rqlite](https://rqlite.io) - Lightweight, open-source distributed relational database built on SQLite and Raft consensus for fault-tolerant, self-clustering deployments. ([Source Code](https://github.com))

### Elastic NoSQL, Key-Value & Distributed Document Databases

* [ScyllaDB (Open Source)](https://scylladb.com) - Monstrously fast, low-latency open-source NoSQL wide-column database (DynamoDB / Cassandra compatible) engineered in C++ for linear horizontal scaling. ([Source Code](https://github.com))
* [Apache Cassandra](https://apache.org) - Proven open-source distributed NoSQL database delivering linear elastic scalability and continuous availability across multi-cloud clusters. ([Source Code](https://github.com))
* [Valkey](https://valkey.io) - Linux Foundation open-source high-performance key-value datastore (Redis fork) supporting clustered horizontal sharding and serverless caching. ([Source Code](https://github.com))
* [Dragonfly](https://dragonflydb.io) - Modern, multi-threaded in-memory datastore drop-in compatible with Redis and Memcached, scaling vertically and horizontally on cloud instances. ([Source Code](https://github.com))
* [SurrealDB](https://surrealdb.com) - Cloud-native multi-model database (document, graph, relational, vector) built in Rust with separated storage and compute layers for elastic scaling. ([Source Code](https://github.com))
* [FerretDB](https://ferretdb.com) - Open-source MongoDB-compatible document database proxy backed by PostgreSQL and DocumentDB engines. ([Source Code](https://github.com))

### Kubernetes Cloud-Native Database Operators & Connection Poolers

* [CloudNativePG](https://cloudnative-pg.io) - CNCF open-source Kubernetes operator managing the full lifecycle of highly available PostgreSQL clusters with declarative scaling and automated failover. ([Source Code](https://github.com))
* [KubeBlocks](https://kubeblocks.io) - Open-source Kubernetes operator providing unified lifecycle management, vertical/horizontal autoscaling, and backups for MySQL, PostgreSQL, Redis, MongoDB, and Qdrant. ([Source Code](https://github.com))
* [Supavisor (Supabase)](https://github.com) - Cloud-native, multi-tenant Postgres connection pooler written in Elixir capable of handling millions of concurrent serverless connections.
* [PgBouncer](https://pgbouncer.org) - Lightweight, battle-tested connection pooler for PostgreSQL essential for absorbing bursty serverless traffic spikes. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [MongoDB Atlas (Auto-Scale & Serverless)](https://mongodb.com) - Multi-cloud developer data platform featuring automatic storage and cluster tier auto-scaling, sharding, and Atlas Vector Search.
* [CockroachDB Serverless & Dedicated](https://cockroachlabs.com) - Cloud-native distributed SQL database offering instant scale-to-zero, automatic request-unit elasticity, and multi-region survivability.
* [Neon Serverless Postgres](https://neon.tech) - Fully managed serverless PostgreSQL featuring instant database branching, autoscaling compute, scale-to-zero, and `pgvector` support.
* [PlanetScale](https://planetscale.com) - MySQL-compatible serverless database platform powered by Vitess offering non-blocking schema changes, horizontal sharding, and high throughput.
* [Amazon DynamoDB (On-Demand)](https://amazon.com) - Fully managed, serverless NoSQL key-value and document database scaling automatically to millions of requests per second with single-digit millisecond latency.
* [Amazon Aurora Serverless v2](https://amazon.com) - On-demand, auto-scaling configuration for Amazon Aurora (MySQL & PostgreSQL) that scales capacity instantaneously in fine-grained increments.
* [Upstash](https://upstash.com) - Serverless data platform offering per-request-priced Redis/Valkey, Vector, and QStash databases engineered for edge and serverless runtimes.
* [TiDB Serverless (PingCAP)](https://pingcap.com) - Fully managed, auto-scaling MySQL-compatible HTAP cloud database with instant branching, scale-to-zero, and built-in vector search.
