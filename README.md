# Awesome-Multi-Region-Distributed-Database

<p align="center">
  <a href="assets/banner.svg">
    <img src="assets/banner.svg" alt="Awesome Multi-Region Distributed Database" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Multi-Region-Distributed-Database?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Multi-Region-Distributed-Database?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Multi-Region-Distributed-Database?style=flat-square&logo=github&color=orange" alt="Issues"/>
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Multi-Region-Distributed-Database?style=flat-square&logo=github&color=green" alt="Last Commit"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Multi-Region-Distributed-Database?style=flat-square&logo=github&color=brightgreen" alt="License"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **multi-region distributed database market** is estimated at **$15–20B ARR (2026)**, growing at ~25% CAGR driven by global application deployments, data sovereignty regulations (GDPR, DPDP, CCPA), and edge computing adoption. The sector is **moderately concentrated** — the top 5 vendors (MongoDB, Google, Microsoft, Amazon, Cockroach Labs) capture ~60% of managed-service revenue, while a vibrant open-source ecosystem (TiDB, YugabyteDB, Vitess, etcd, Redis, Cassandra) ensures healthy competition and prevents winner-take-all dynamics.

---

## ☁️ SaaS/Hosted Platforms

*Sorted by company valuation/revenue (descending). Pricing reflects starting tier for multi-region configuration. Free tier limits are specific to forever-free plans; trial-only offerings are noted.*

| Product | Company (Valuation/Revenue) | Starting Price (Multi-Region) | Free Tier Limits |
|---------|----------------------------|-------------------------------|------------------|
| [Amazon DynamoDB Global Tables](https://aws.amazon.com/dynamodb/global-tables/) | Amazon (NASDAQ: AMZN) — $574B revenue, $1.8T market cap | $1.25M write RU + $0.25M read RU + cross-region replication ~$0.02/GB | **Forever free:** 25 GB storage, 25 WCU, 25 RCU, 2.5M read requests/month (AWS Free Tier) |
| [Google Cloud Spanner](https://cloud.google.com/spanner) | Alphabet (NASDAQ: GOOGL) — $307B revenue, $2T market cap | $0.90/hour/node × 3 nodes = **~$1,971/month** (min 3 nodes for multi-region) | **Trial only:** 90-day free trial with $300 credit; no forever-free tier |
| [Azure Cosmos DB](https://azure.microsoft.com/products/cosmos-db) | Microsoft (NASDAQ: MSFT) — $211B revenue, $3T market cap | $0.008/hour per 100 RU/s = **~$5.84/month per 100 RU/s** | **Forever free:** 400 RU/s, 5 GB storage, 1 GB egress/month (always free tier) |
| [MongoDB Atlas Global Clusters](https://www.mongodb.com/atlas/global-clusters) | MongoDB (NASDAQ: MDB) — $1.68B revenue, $28B market cap | $0.08/hour (M10) = **~$57/month** for 3-node replica set | **Forever free (M0):** 512 MB storage, shared vCPU, 100 connections, no multi-region on free tier |
| [CockroachDB Multi-Region](https://www.cockroachlabs.com/product/cockroachdb-cloud/) | Cockroach Labs — $5B valuation (2021), $100M+ ARR | $0.045/hour/node × 3 nodes = **~$99/month** (min 3 nodes) | **Forever free (Serverless):** 5M RU, 10 GiB storage, 1 GiB egress/month |
| [PlanetScale](https://planetscale.com) | PlanetScale — $1.5B valuation (2022), $30M+ ARR | **$39/month** (Scaler plan): 1B rows read, 10M rows written, 10 GB storage | **Forever free (Hobby):** 1B rows read, 10M rows written, 5 GB storage, 1 database |
| [TiDB Cloud](https://www.pingcap.com/tidb-cloud/) | PingCAP — $1B+ valuation (2021), $50M+ ARR | $0.43/hour/node × 3 nodes = **~$939/month** (min 3 nodes) | **Forever free (Serverless):** 25 GiB storage, 50M RU, 10 GiB egress/month |
| [YugabyteDB Managed](https://www.yugabyte.com/yugabytedb-managed/) | Yugabyte — $1.3B valuation (2021), $50M+ ARR | $0.18/hour/node × 3 nodes = **~$393/month** (min 3 nodes) | **Forever free (Serverless):** 1 vCPU, 2 GiB RAM, 10 GiB storage |
| [Fauna](https://fauna.com) | Fauna Inc. — $1.2B valuation (2021), $20M+ ARR | **$25/month** (Starter): 1M reads, 100K writes, 1 GB storage | **Forever free:** 100K reads, 50K writes, 1 GB storage, 1 GB egress/month |
| [Turso](https://turso.tech) | ChiselStrike/Turso — $500M valuation (2023), $5M+ ARR | **$29/month** (Scaler): 10 databases, 1B rows read, 5 GB storage | **Forever free:** 500 databases, 1B rows read, 1 GB storage, 1 GB egress/month |

> 💡 **Note:** Multi-region deployments typically require minimum 3 nodes/replicas for quorum. Prices above reflect the smallest viable multi-region configuration. Always verify current pricing on vendor pages.

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Each badge links to the repo's stargazers page.*

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| [redis/redis](https://github.com/redis/redis) | <a href="https://github.com/redis/redis/stargazers"><img src="https://img.shields.io/github/stars/redis/redis?style=social&color=white" alt="Stars"/></a> | In-memory data structure store with Redis Cluster for horizontal sharding and active-active geo-replication via Redis Enterprise / CRDB. |
| [etcd-io/etcd](https://github.com/etcd-io/etcd) | <a href="https://github.com/etcd-io/etcd/stargazers"><img src="https://img.shields.io/github/stars/etcd-io/etcd?style=social&color=white" alt="Stars"/></a> | CNCF graduated distributed key-value store powered by Raft; foundation for Kubernetes, service discovery, and multi-region metadata. |
| [pingcap/tidb](https://github.com/pingcap/tidb) | <a href="https://github.com/pingcap/tidb/stargazers"><img src="https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white" alt="Stars"/></a> | Distributed NewSQL/HTAP database using Multi-Raft (TiKV) with SQL placement rules for geo-partitioning and data sovereignty. |
| [seaweedfs/seaweedfs](https://github.com/seaweedfs/seaweedfs) | <a href="https://github.com/seaweedfs/seaweedfs/stargazers"><img src="https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=social&color=white" alt="Stars"/></a> | Distributed object store and file system with multi-region replication, S3 API, and Kubernetes CSI driver. |
| [surrealdb/surrealdb](https://github.com/surrealdb/surrealdb) | <a href="https://github.com/surrealdb/surrealdb/stargazers"><img src="https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white" alt="Stars"/></a> | Multi-model (document, graph, relational, vector) database with distributed ACID transactions over TiKV/FoundationDB. |
| [cockroachdb/cockroach](https://github.com/cockroachdb/cockroach) | <a href="https://github.com/cockroachdb/cockroach/stargazers"><img src="https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white" alt="Stars"/></a> | Distributed SQL with serializable ACID, declarative geo-partitioning, Raft consensus, and automatic node recovery. |
| [dragonflydb/dragonfly](https://github.com/dragonflydb/dragonfly) | <a href="https://github.com/dragonflydb/dragonfly/stargazers"><img src="https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white" alt="Stars"/></a> | Multi-threaded, Redis-compatible in-memory store with cluster mode for horizontal scaling and geo-replication. |
| [vitessio/vitess](https://github.com/vitessio/vitess) | <a href="https://github.com/vitessio/vitess/stargazers"><img src="https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white" alt="Stars"/></a> | CNCF graduated MySQL clustering system for horizontal sharding, multi-region topology management, and query routing. |
| [rqlite/rqlite](https://github.com/rqlite/rqlite) | <a href="https://github.com/rqlite/rqlite/stargazers"><img src="https://img.shields.io/github/stars/rqlite/rqlite?style=social&color=white" alt="Stars"/></a> | Lightweight distributed SQLite using HashiCorp Raft for fault-tolerant multi-region clusters. |
| [tursodatabase/libsql](https://github.com/tursodatabase/libsql) | <a href="https://github.com/tursodatabase/libsql/stargazers"><img src="https://img.shields.io/github/stars/tursodatabase/libsql?style=social&color=white" alt="Stars"/></a> | Open-source SQLite fork with embedded replicas, HTTP/WebSocket remote access, and multi-region edge sync. |
| [tikv/tikv](https://github.com/tikv/tikv) | <a href="https://github.com/tikv/tikv/stargazers"><img src="https://img.shields.io/github/stars/tikv/tikv?style=social&color=white" alt="Stars"/></a> | CNCF graduated distributed transactional KV in Rust with ACID guarantees and Multi-Raft geo-replication. |
| [apple/foundationdb](https://github.com/apple/foundationdb) | <a href="https://github.com/apple/foundationdb/stargazers"><img src="https://img.shields.io/github/stars/apple/foundationdb?style=social&color=white" alt="Stars"/></a> | Distributed multi-model transactional KV store with strict serializability across multi-region topologies. |
| [electric-sql/pglite](https://github.com/electric-sql/pglite) | <a href="https://github.com/electric-sql/pglite/stargazers"><img src="https://img.shields.io/github/stars/electric-sql/pglite?style=social&color=white" alt="Stars"/></a> | WASM PostgreSQL for edge/local-first apps with reactive multi-region sync via ElectricSQL. |
| [apache/doris](https://github.com/apache/doris) | <a href="https://github.com/apache/doris/stargazers"><img src="https://img.shields.io/github/stars/apache/doris?style=social&color=white" alt="Stars"/></a> | Real-time analytical DB with MPP architecture, multi-region replication, and MySQL protocol compatibility. |
| [scylladb/scylladb](https://github.com/scylladb/scylladb) | <a href="https://github.com/scylladb/scylladb/stargazers"><img src="https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white" alt="Stars"/></a> | C++ shard-per-core Cassandra-compatible wide-column store with sub-ms latency across multi-region clusters. |
| [citusdata/citus](https://github.com/citusdata/citus) | <a href="https://github.com/citusdata/citus/stargazers"><img src="https://img.shields.io/github/stars/citusdata/citus?style=social&color=white" alt="Stars"/></a> | PostgreSQL extension for horizontal sharding and multi-region read replicas with distributed query engine. |
| [FerretDB/FerretDB](https://github.com/FerretDB/FerretDB) | <a href="https://github.com/FerretDB/FerretDB/stargazers"><img src="https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white" alt="Stars"/></a> | Open-source MongoDB wire-protocol compatible layer backed by PostgreSQL/TiKV for distributed deployments. |
| [yugabyte/yugabyte-db](https://github.com/yugabyte/yugabyte-db) | <a href="https://github.com/yugabyte/yugabyte-db/stargazers"><img src="https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white" alt="Stars"/></a> | PostgreSQL-compatible distributed SQL with Raft-replicated DocDB, synchronous multi-region, and xCluster async replication. |
| [electric-sql/electric](https://github.com/electric-sql/electric) | <a href="https://github.com/electric-sql/electric/stargazers"><img src="https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white" alt="Stars"/></a> | Postgres sync engine for local-first, active-active SQLite/PGlite replication to global edge applications. |
| [apache/cassandra](https://github.com/apache/cassandra) | <a href="https://github.com/apache/cassandra/stargazers"><img src="https://img.shields.io/github/stars/apache/cassandra?style=social&color=white" alt="Stars"/></a> | Masterless ring-architecture wide-column NoSQL purpose-built for active-active multi-datacenter replication. |
| [apache/couchdb](https://github.com/apache/couchdb) | <a href="https://github.com/apache/couchdb/stargazers"><img src="https://img.shields.io/github/stars/apache/couchdb?style=social&color=white" alt="Stars"/></a> | Multi-master document database with HTTP/JSON API and peer-to-peer replication for disconnected/multi-region sync. |
| [superfly/litefs](https://github.com/superfly/litefs) | <a href="https://github.com/superfly/litefs/stargazers"><img src="https://img.shields.io/github/stars/superfly/litefs?style=social&color=white" alt="Stars"/></a> | FUSE-based distributed filesystem by Fly.io replicating SQLite across globally distributed application nodes. |
| [canonical/dqlite](https://github.com/canonical/dqlite) | <a href="https://github.com/canonical/dqlite/stargazers"><img src="https://img.shields.io/github/stars/canonical/dqlite?style=social&color=white" alt="Stars"/></a> | Embeddable C-Raft replicated SQLite engine for HA edge and multi-region Kubernetes deployments. |
| [ravendb/ravendb](https://github.com/ravendb/ravendb) | <a href="https://github.com/ravendb/ravendb/stargazers"><img src="https://img.shields.io/github/stars/ravendb/ravendb?style=social&color=white" alt="Stars"/></a> | ACID document database with built-in multi-master cross-region replication and automatic conflict resolution. |
| [corrosion-rs/corrosion](https://github.com/corrosion-rs/corrosion) | <a href="https://github.com/corrosion-rs/corrosion/stargazers"><img src="https://img.shields.io/github/stars/corrosion-rs/corrosion?style=social&color=white" alt="Stars"/></a> | CRDT-based, gossip-replicated SQLite state synchronization across global edge networks. |

---

### 🌱 Additional Strong Open-Source Options

- **[PGlite](https://github.com/electric-sql/pglite)** — WASM PostgreSQL at the edge with reactive multi-region sync ⭐ <a href="https://github.com/electric-sql/pglite/stargazers"><img src="https://img.shields.io/github/stars/electric-sql/pglite?style=social&color=white" alt="Stars"/></a>
- **[SurrealDB](https://github.com/surrealdb/surrealdb)** — Multi-model (document, graph, relational, vector) over TiKV/FoundationDB ⭐ <a href="https://github.com/surrealdb/surrealdb/stargazers"><img src="https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white" alt="Stars"/></a>
- **[RavenDB Community](https://github.com/ravendb/ravendb)** — ACID document storage with built-in multi-master cross-region replication ⭐ <a href="https://github.com/ravendb/ravendb/stargazers"><img src="https://img.shields.io/github/stars/ravendb/ravendb?style=social&color=white" alt="Stars"/></a>
- **[FerretDB](https://github.com/FerretDB/FerretDB)** — MongoDB wire-protocol compatibility backed by distributed PostgreSQL/TiKV ⭐ <a href="https://github.com/FerretDB/FerretDB/stargazers"><img src="https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white" alt="Stars"/></a>
- **[Corrosion](https://github.com/corrosion-rs/corrosion)** — CRDT-based, gossip-replicated SQLite for global edge networks ⭐ <a href="https://github.com/corrosion-rs/corrosion/stargazers"><img src="https://img.shields.io/github/stars/corrosion-rs/corrosion?style=social&color=white" alt="Stars"/></a>
- **[DragonflyDB](https://github.com/dragonflydb/dragonfly)** — Redis-compatible, multi-threaded in-memory store with cluster mode ⭐ <a href="https://github.com/dragonflydb/dragonfly/stargazers"><img src="https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white" alt="Stars"/></a>
- **[SeaweedFS](https://github.com/seaweedfs/seaweedfs)** — Distributed object store/file system with multi-region replication ⭐ <a href="https://github.com/seaweedfs/seaweedfs/stargazers"><img src="https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=social&color=white" alt="Stars"/></a>
- **[Apache Doris](https://github.com/apache/doris)** — Real-time analytical DB with MPP and multi-region replication ⭐ <a href="https://github.com/apache/doris/stargazers"><img src="https://img.shields.io/github/stars/apache/doris?style=social&color=white" alt="Stars"/></a>

---

### 🛠️ Frameworks for Building Custom Systems

Combine **YugabyteDB / CockroachDB** or **Vitess** with **libSQL / ElectricSQL** at the edge, **CloudNativePG**, and **Submariner / Cilium ClusterMesh** for resilient, multi-region active-active database topologies.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit entries** in `README.md` (follow existing format).
3. **Include:** name, link, 1–2 sentence description, pricing (SaaS), free tier limits, company size, and whether it's SaaS or open-source.
4. **Submit PR** with a short explanation.

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-region databases storing personal or regulated data must comply with regional data sovereignty laws (GDPR, CCPA, India DPDP Act, HIPAA).
- Self-hosted multi-region deployments require careful tuning of cross-region network RTT, quorum placement, split-brain protections, and mTLS encryption.

---

## 💖 Support

If this list helped you, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing back
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Thank you for supporting open-source! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Multi-Region-Distributed-Database&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Multi-Region-Distributed-Database&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Multi-Region-Distributed-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Multi-Region-Distributed-Database&type=date&legend=top-left)

---

<p align="center">
  <strong>Made for distributed systems engineers, database reliability architects, backend developers, and open-source builders.</strong><br>
  Let's make globally distributed database infrastructure more open, resilient, and vendor-independent. 🌍
</p>
