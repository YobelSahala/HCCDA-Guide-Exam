## Section 5: Database Services

---

### Key Concepts

#### Data Types and Storage Mapping

| Data Type | Description | Storage Service |
|-----------|-------------|-----------------|
| Unstructured | Documents, images, audio/video | OBS |
| Fully structured | Rows and columns, fixed schema | RDS, GaussDB, TaurusDB |
| Semi-structured | JSON, key-value pairs, time-series | GeminiDB, DDS |

---

#### Relational vs. Non-Relational Databases

| Aspect | Relational | Non-Relational |
|--------|-----------|----------------|
| Use case | Traditional apps, transactions, complex queries | Massive data, high concurrent requests |
| Access performance | ~10 ms (query-dependent) | ~ms (largely independent of data volume) |
| Data types | Fully structured | Semi-structured (key-value, document, time-series) |
| Consistency | Strong consistency | Configurable (strong or eventual) |
| Horizontal scaling | Primary + read replicas | Cluster + read replicas |
| ACID compliance | Yes | Typically no (BASE model) |

---

#### Huawei Cloud Database Portfolio

**Relational:**

| Service | Engine | Notes |
|---------|--------|-------|
| RDS for MySQL | MySQL | Most popular open-source RDBMS |
| RDS for PostgreSQL | PostgreSQL | Advanced open-source; supports PostGIS for geospatial |
| RDS for MariaDB | MariaDB | Community-driven MySQL fork |
| RDS for SQL Server | SQL Server | Microsoft SQL Server managed |
| TaurusDB | Huawei-developed | MySQL-compatible, decoupled storage/compute, up to 128 TB |
| GaussDB | Huawei-developed | Distributed, 1000+ nodes, petabyte-scale, Shared-Nothing |

**Non-Relational (GeminiDB):**

| API | Compatible With | Use Case |
|-----|----------------|----------|
| Cassandra API | Apache Cassandra | Wide-column, high write throughput |
| Mongo API | MongoDB | Document store |
| Influx API | InfluxDB | Time-series data |
| Redis API | Redis | In-memory key-value |
| HBase API | Apache HBase | Wide-column, big data |

DDS (Document Database Service) = standalone MongoDB-compatible document database.

---

#### RDS Key Features

- Fully managed: no need to install or maintain database software
- Engines: MySQL, PostgreSQL, SQL Server, MariaDB
- Automated backups (full + binlog every 5 minutes) stored in OBS
- Point-in-Time Recovery (PITR) via binlog backups
- Primary/standby HA: failover within seconds
- Cross-AZ deployment for AZ-level fault tolerance
- Read/write splitting proxy: unified address, no app code changes needed
- Up to 10 read replicas per instance

**RDS Backup Strategy:**
```
Full backup + Binlog backup (every 5 min) → stored in OBS → enables PITR
```

**HA Deployment:**
- Single AZ: protects against instance-level failures
- Cross-AZ: protects against both instance and AZ-level failures

**Read/Write Splitting:**
- Unified proxy address routes writes to primary, reads to replicas
- Configurable read weights per node
- Health checks auto-remove failed replicas from rotation

---

#### TaurusDB

Huawei's cloud-native MySQL-compatible database engine.

- Decoupled storage and compute — independent scaling
- RDMA for database transmission (eliminates I/O bottlenecks)
- DFV distributed storage: up to 128 TB per instance
- Up to 1 primary + 15 read replicas
- Cross-AZ HA with zero RPO (read replica auto-promoted on primary failure)
- Three data copies for storage fault tolerance
- Pay-per-use storage billing; scale up with no downtime

---

#### GaussDB

Huawei's independently developed distributed relational database.

- Shared-Nothing (sharding) architecture — each node has its own CPU, memory, disk
- Scales to 1,000+ nodes
- Supports petabytes of storage
- Intra-city cross-AZ deployment
- Zero data loss between AZs (synchronous replication)
- Designed for enterprise-grade OLTP and OLAP workloads

**Architecture comparison:**

| Architecture | Shared Resources | Example |
|-------------|-----------------|---------|
| Shared-Everything | CPU + memory + disk | SQL Server |
| Shared-Disk | Disk only | Oracle RAC |
| Shared-Nothing | Nothing (all independent) | Hadoop, GaussDB |

---

#### GeminiDB (Non-Relational)

Huawei's cloud-native distributed multi-model NoSQL service.

- One platform, multiple APIs (Cassandra, Mongo, Influx, Redis, HBase)
- Decoupled storage and compute
- Compute scales in minutes; storage scales in seconds
- Stateless compute nodes — scale out without data migration
- Three data copies; failover within seconds on node failure

**Non-relational database characteristics:**
1. Document-based records (JSON/BSON), not fixed-schema rows
2. No enforced logical relationships (no foreign keys, no joins)
3. Key-based access — millisecond lookups regardless of data volume

**Best practices for NoSQL:**
- Define keys and indexes to avoid full collection scans
- Avoid hot keys — distribute access evenly
- Use optimistic locks for application-layer transactions
- Use clusters and appropriate sharding for high traffic

---

#### Cloud-Native Database Advantages

With cloud-native databases, the customer is only responsible for:
- Database optimization
- Database development

Everything else (backups, HA, patching, OS, physical infrastructure) is managed by Huawei Cloud.

---

#### DAS (Data Admin Service)

One-stop web-based database management platform — no client software needed.

- For developers: visual DB/table creation, online SQL execution
- For DBAs: slow SQL analysis, real-time performance diagnosis, historical trend monitoring
- Supports RDS, GaussDB, TaurusDB, GeminiDB, DDS

---

### Exam Questions

#### True/False Questions

**Q21** — Non-relational databases are fully compliant with ACID specifications.
**Answer: False**
NoSQL databases typically follow the BASE model (Basically Available, Soft state, Eventually consistent) rather than strict ACID. They sacrifice consistency for scalability and performance.

---

**Q22** — RDS MySQL provides a single read/write partition address for applications and does not require application reconfiguration.
**Answer: True**
RDS MySQL's read/write splitting proxy provides a unified address. Applications connect to this single address; the proxy automatically routes writes to primary and reads to replicas. No code changes needed.

---

**Q24** — GaussDB supports inter-AZ distribution with zero data loss, thus providing high data security.
**Answer: True**
GaussDB uses synchronous replication across AZs. Writes are confirmed only after replication to standby nodes, ensuring zero RPO even if an entire AZ fails.

---

**Q25** — In RDS MySQL, read replicas can only be created for the primary database.
**Answer: True**
Read replicas replicate directly from the primary instance. Cascading replication (replica of a replica) is not supported in RDS. A single instance supports up to 10 read replicas.

---

**Q26** — Consistency is not guaranteed in non-relational databases.
**Answer: True**
Most NoSQL databases use eventual consistency by default. After a write, reads may temporarily return stale data until the change propagates to all nodes.

---

**Q28** — Cross-AZ HA ensures uninterrupted database operation in the event of a data center failure.
**Answer: True**
Cross-AZ HA deploys primary and standby instances in different AZs. If the primary AZ fails, the standby automatically takes over within seconds.

---

**Q29** — Huawei's MySQL kernel (HWSQL) provides increased performance in low-concurrency scenarios.
**Answer: False**
HWSQL is optimized for high-concurrency scenarios, delivering up to 3x performance improvement over standard MySQL. The optimizations target lock contention, thread scheduling, and buffer pool management.

---

**Q30** — RDS PostgreSQL is a suitable database for geospatial application systems.
**Answer: True**
PostgreSQL has built-in geospatial support through the PostGIS extension. RDS for PostgreSQL on Huawei Cloud includes PostGIS, making it ideal for GIS applications and location-based services.

---

**Q31** — GaussDB supports only SQL-based applications.
**Answer: False**
While GaussDB supports SQL, it also handles large-scale analytics, distributed storage, and both OLTP and OLAP workloads. Its distributed architecture with 1,000+ nodes goes well beyond simple SQL applications.

---

**Q52** — In RDS MySQL, read replicas can only be created for the primary database.
**Answer: True**
Same as Q25. Cascading replication is not supported. Each read replica connects directly to the primary instance.

---

**Q63** — An RDS for MySQL primary/standby DB instance can be deployed only in one region.
**Answer: True**
RDS primary/standby instances are deployed within a single region (though they can span multiple AZs). Cross-region deployment requires DRS (Data Replication Service).

---

**Q51** — GaussDB supports high data security by ensuring zero data loss between intra-city AZs.
**Answer: True**
GaussDB's synchronous replication between AZs within the same city ensures zero RPO. Every write is confirmed only after replication to the standby AZ.

---

#### Single Choice — Database

**Q21** — Relational database features?
**Answer: D) All of the above**
Relational databases must be ACID-compliant, store data in two-dimensional tables, and use SQL for queries. All three are defining characteristics.

---

**Q22** — Non-relational database consistency?
**Answer: C) Consistency is not guaranteed**
NoSQL databases typically use eventual consistency rather than strong consistency.

---

**Q23** — GaussDB distributed architecture advantage?
**Answer: B) Provides zero data loss between intra-AZs**
GaussDB's synchronous replication across AZs ensures zero RPO.

---

**Q24** — RDS MySQL Cross-AZ HA critical feature?
**Answer: C) Primary/backup migration in seconds**
Cross-AZ HA enables automatic failover from primary to standby within seconds when the primary fails.

---

**Q25** — RDS MySQL best scenario?
**Answer: C) Fast-growing startups**
RDS MySQL's elastic scaling, managed operations, and pay-per-use billing make it ideal for fast-growing startups.

---

**Q30** — HWSQL best performance scenario?
**Answer: A) High concurrency scenarios**
HWSQL optimizes MySQL for high-concurrency workloads, delivering 3x performance improvement.

---

**Q31** — When to prefer non-relational databases?
**Answer: B) Need to store large amounts of data and process concurrent requests**
NoSQL databases excel at horizontal scaling for massive data volumes and high concurrency.

---

**Q33** — RDS MySQL replica advantage?
**Answer: C) Provides high performance by offloading read traffic**
Read replicas handle read queries, reducing load on the primary instance.

---

**Q34** — GaussDB petabyte storage advantage?
**Answer: B) Large-scale data storage and analysis requirements**
GaussDB's petabyte-scale storage with 1,000+ nodes is designed for enterprise-scale data warehousing and analytics.

---

**Q61** — RDS MySQL Cross-AZ HA critical advantage?
**Answer: B) Ensuring uninterrupted operation during data center failure**
Cross-AZ HA's primary value is business continuity — automatic failover ensures the database keeps running even when an entire AZ goes down.

---

#### Multi-Answer — Database

**MA-4** — Which database engines are supported by RDS?
- A. MySQL
- B. MongoDB
- C. PostgreSQL
- D. Oracle

**Answer: A, C**
RDS supports MySQL, PostgreSQL, SQL Server, and MariaDB. MongoDB (B) is available through DDS/GeminiDB (NoSQL). Oracle (D) is not offered as a managed RDS engine on Huawei Cloud.

---

**MA-7** — Which statements are true about RDS?
- A. Automated backups use database binlogs.
- B. Manual backups use database binlogs.
- C. Manual backups can restore to any point in time, but automated backups cannot.
- D. Backups are stored in OBS to ensure high data reliability.

**Answer: A, D**
Automated backups use full backups + binlog backups to enable PITR (A is true). Backups are stored in OBS for 12-nines durability (D is true). Manual backups are full snapshots, not binlog-based (B is false). It's automated backups (with binlogs) that enable PITR, not manual backups (C is reversed/false).

---

### Practice Questions

**PQ-1** — A company's e-commerce application has 80% read traffic and 20% write traffic. Which RDS feature best addresses this imbalance?

- A. Cross-AZ HA deployment
- B. Read/write splitting with read replicas
- C. Manual backups
- D. Point-in-Time Recovery

**Answer: B**
Read/write splitting routes read traffic to read replicas and write traffic to the primary instance. This offloads 80% of the traffic from the primary, improving overall performance. Up to 10 read replicas can be added per instance.

---

**PQ-2** — Which database service should you choose for storing IoT sensor data that arrives at millions of events per second and needs millisecond query performance?

- A. RDS for MySQL
- B. GaussDB
- C. GeminiDB Influx API
- D. RDS for PostgreSQL

**Answer: C**
GeminiDB Influx API is a time-series database compatible with InfluxDB, designed specifically for high-volume time-series data like IoT sensor readings. It provides millisecond query performance regardless of data volume.

---

**PQ-3** — What is the key architectural difference between TaurusDB and standard RDS for MySQL?

- A. TaurusDB uses a Shared-Nothing architecture; RDS uses Shared-Everything
- B. TaurusDB decouples storage and compute for independent scaling; RDS couples them
- C. TaurusDB only supports read-only workloads; RDS supports read/write
- D. TaurusDB does not support MySQL clients; RDS does

**Answer: B**
TaurusDB's decoupled storage and compute architecture allows each to scale independently. It uses RDMA for transmission and DFV distributed storage (up to 128 TB). Standard RDS couples storage and compute together.

---

**PQ-4** — A developer accidentally deleted 10,000 rows from an RDS MySQL database at 2:00 PM. Automated backups run daily at midnight. How can the data be recovered with minimal loss?

- A. Restore from the midnight full backup (lose 14 hours of data)
- B. Use Point-in-Time Recovery to restore to 1:59 PM
- C. Use three-copy redundancy to recover the deleted rows
- D. Data cannot be recovered once deleted

**Answer: B**
RDS captures binlog backups every 5 minutes. PITR allows restoration to any specific point in time — restoring to 1:59 PM recovers all data up to 1 minute before the accidental deletion. Three-copy redundancy (C) protects against hardware failure, not accidental deletion.

---

**PQ-5** — Which statement correctly describes GaussDB's Shared-Nothing architecture?

- A. All nodes share a common disk pool but have separate CPUs and memory
- B. All nodes share CPU, memory, and disk resources
- C. Each node has its own CPU, memory, and disk; nodes communicate over the network
- D. Nodes share memory but have separate CPUs and disks

**Answer: C**
In Shared-Nothing architecture, each node is completely independent with its own CPU, memory, and disk. Data is distributed (sharded) across nodes. This enables linear horizontal scalability and eliminates single points of resource contention.

---

**PQ-6** — A startup needs a database that is fully compatible with their existing MySQL application code, but requires storage capacity up to 100 TB and needs to scale read replicas quickly. Which service is most appropriate?

- A. RDS for MySQL
- B. TaurusDB
- C. GaussDB
- D. GeminiDB Cassandra API

**Answer: B**
TaurusDB is fully MySQL-compatible (existing apps connect without modification), supports up to 128 TB storage per instance, and supports up to 15 read replicas. RDS for MySQL has lower storage limits and fewer replicas.

---

**PQ-7** — Which of the following is a key precaution when designing data models for non-relational databases?

- A. Always use foreign keys to enforce relationships between collections
- B. Define keys and indexes to avoid full collection scans; avoid hot keys
- C. Use complex JOIN queries to retrieve related data
- D. Store all data in a single large collection for simplicity

**Answer: B**
NoSQL databases achieve millisecond performance through key-based access. Defining proper keys and indexes prevents full collection scans. Hot keys create bottlenecks — distribute access evenly across keys. Foreign keys and JOINs (A, C) are relational database concepts not applicable to NoSQL.

---

**PQ-8** — What is the RPO (Recovery Point Objective) of GaussDB when deployed with cross-AZ synchronous replication?

- A. 5 minutes (one binlog cycle)
- B. 1 hour
- C. Zero (no data loss)
- D. 24 hours (one daily backup cycle)

**Answer: C**
GaussDB uses synchronous replication — a write is only confirmed after it has been replicated to the standby AZ. This means no committed data is ever lost, achieving zero RPO even during a complete AZ failure.

---

**PQ-9** — A company wants to migrate from self-managed MongoDB to a cloud database. They want to keep their existing MongoDB application code unchanged. Which Huawei Cloud service should they choose?

- A. RDS for MySQL
- B. GaussDB
- C. GeminiDB Mongo API or DDS
- D. TaurusDB

**Answer: C**
GeminiDB Mongo API and DDS (Document Database Service) are both MongoDB-compatible. Existing MongoDB application code can connect without modification. RDS and GaussDB are relational databases; TaurusDB is MySQL-compatible.

---

**PQ-10** — In cloud-native database deployment, which responsibilities remain with the customer (not managed by Huawei Cloud)?

- A. OS patching and hardware maintenance
- B. Database backup and high availability
- C. Database optimization and development
- D. Physical data center power and cooling

**Answer: C**
With cloud-native databases, Huawei Cloud manages everything from physical infrastructure up through backups, HA, patching, and the database engine itself. The customer is only responsible for database optimization (query tuning, schema design) and database development (application logic).
