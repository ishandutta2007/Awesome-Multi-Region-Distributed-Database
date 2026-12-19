# Awesome-Multi-Region-Distributed-Database

# Top Multi-Region Distributed Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Geo-Distributed SQL/NoSQL, Active-Active Replication, Raft/Paxos Consensus & Low-Latency Edge Data*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Multi-Region Distributed Databases**. These systems replicate and partition data across geographically dispersed data centers to deliver sub-millisecond local reads, strong or tunable consistency (Raft, Paxos, CRDTs), automated cross-region failover, and strict GDPR/data residency compliance.

**Examples** include MongoDB Atlas Global Clusters, CockroachDB Multi-Region, Google Cloud Spanner, Azure Cosmos DB, YugabyteDB, Fauna, PlanetScale, Turso, TiDB Cloud, and DynamoDB Global Tables (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted geo-distributed SQL, multi-region NoSQL/wide-column stores, edge SQLite replication, active-active PostgreSQL/MySQL clustering, and distributed key-value engines — ideal for distributed systems engineers, site reliability engineers, and global platform architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas Global Clusters](https://mongodb.com)**  
  Managed multi-region document database enabling location-aware zone sharding for low-latency global reads/writes and data residency compliance.

- **[CockroachDB Multi-Region](https://cockroachlabs.com)**  
  Cloud-native distributed SQL database providing declarative row-level geo-partitioning, Raft consensus, and regional survivability.

- **[Google Cloud Spanner](https://google.com)**  
  Globally distributed, strongly consistent relational database powered by TrueTime atomic clocks with 99.999% multi-region availability.

- **[Azure Cosmos DB](https://microsoft.com)**  
  Turnkey globally distributed multi-model database offering active-active multi-region writes and five tunable consistency levels.

- **[YugabyteDB Managed](https://yugabyte.com)**  
  PostgreSQL-compatible distributed SQL DBaaS supporting synchronous multi-region Raft replication and asynchronous xCluster geo-replication.

- **[Fauna](https://fauna.com)**  
  Serverless, globally distributed document-relational database built on the Calvin consensus protocol for strict serializability without clock synchronization.

- **[PlanetScale](https://planetscale.com)**  
  Serverless MySQL-compatible database platform built on Vitess offering multi-region read replicas and global traffic routing.

- **[Turso](https://turso.tech)**  
  Edge-hosted distributed database built on libSQL (open-source SQLite fork) replicating embedded databases to dozens of global edge regions.

- **[TiDB Cloud](https://pingcap.com)**  
  Distributed MySQL-compatible HTAP DBaaS featuring multi-region Raft placement rules for data sovereignty and cross-region disaster recovery.

- **[Amazon DynamoDB Global Tables](https://amazon.com)**  
  Fully managed, multi-region, multi-active serverless key-value and document database with automated cross-region replication.


## Open-Source GitHub Projects

- **[CockroachDB](https://github.com)**  
  Open-source distributed SQL database engineered for multi-region geo-partitioning, serializable ACID transactions, and automatic node recovery.

- **[YugabyteDB](https://github.com)**  
  Open-source high-performance distributed SQL database combining PostgreSQL compatibility with a Raft-replicated DocDB storage engine.

- **[TiDB](https://github.com)**  
  Open-source distributed NewSQL and HTAP database using Multi-Raft (`TiKV`) and SQL placement rules to pin data to specific geographic regions.

- **[Vitess](https://github.com)**  
  CNCF graduated database clustering system for horizontal sharding and multi-region topology management of MySQL/Percona clusters.

- **[libSQL](https://github.com)**  
  Open-source fork of SQLite engineered for embedded replicas, HTTP/WebSocket remote access, and low-latency multi-region edge synchronization.

- **[LiteFS](https://github.com)**  
  FUSE-based distributed file system by Fly.io that transparently replicates SQLite databases across globally distributed application nodes.

- **[rqlite](https://github.com)**  
  Lightweight, open-source distributed relational database built on SQLite and HashiCorp Raft for fault-tolerant multi-region clusters.

- **[Dqlite](https://github.com)**  
  Canonical's embeddable, C-Raft replicated SQLite engine designed for high-availability edge and multi-region Kubernetes deployments.

- **[Apache Cassandra](https://github.com)**  
  Open-source masterless, ring-architecture wide-column NoSQL database purpose-built for active-active multi-datacenter replication.

- **[ScyllaDB](https://github.com)**  
  High-throughput, C++ shard-per-core rewrite of Apache Cassandra delivering sub-millisecond tail latency across multi-region clusters.

- **[Citus](https://github.com)**  
  Open-source PostgreSQL extension transforming Postgres into a horizontally sharded, distributed database with multi-region read replicas.

- **[pgEdge Distributed PostgreSQL](https://github.com)**  
  Open-source multi-master (active-active) logical replication platform enabling geographically distributed PostgreSQL clusters with conflict resolution.

- **[ElectricSQL](https://github.com)**  
  Open-source Postgres sync engine delivering local-first, active-active SQLite/PGlite replication to global edge applications.

- **[Etcd](https://github.com)**  
  CNCF graduated distributed, consistent key-value store powered by Raft for multi-region metadata, service discovery, and configuration state.

- **[TiKV](https://github.com)**  
  CNCF graduated distributed transactional key-value database written in Rust providing ACID guarantees and Multi-Raft geo-replication.

- **[FoundationDB](https://github.com)**  
  Open-source distributed, multi-model transactional key-value store designed for strict serializability across multi-region topologies.

- **[CouchDB](https://github.com)**  
  Open-source multi-master document database utilizing HTTP/JSON APIs and peer-to-peer replication protocols for disconnected and multi-region sync.

### Additional Strong Open-Source Options

- **[Corrosion](https://github.com)** for CRDT-based, gossip-replicated SQLite state synchronization across global edge networks.
- **[PGlite](https://github.com)** for running lightweight WASM PostgreSQL instances at the edge with reactive multi-region sync.
- **[SurrealDB](https://github.com)** for distributed multi-model (document, graph, relational, vector) querying over TiKV/FoundationDB clusters.
- **[RavenDB Community](https://github.com)** for open-source ACID document storage with built-in multi-master cross-region replication.
- **[FerretDB](https://github.com)** for open-source MongoDB wire-protocol compatibility backed by distributed PostgreSQL engines.

**Frameworks for building custom systems**: Combine **YugabyteDB / CockroachDB** or **Vitess** with **libSQL / ElectricSQL** at the edge, **CloudNativePG**, and **Submariner / Cilium ClusterMesh** for resilient, multi-region active-active database topologies.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Multi-region databases storing personal or regulated data must comply with regional data sovereignty laws (GDPR, CCPA, India DPDP Act, HIPAA).
- Self-hosted multi-region deployments require careful tuning of cross-region network RTT, quorum placement, split-brain protections, and mTLS encryption.

---

**Made for distributed systems engineers, database reliability architects, backend developers, and open-source builders.**  
Let's make globally distributed database infrastructure more open, resilient, and vendor-independent.
