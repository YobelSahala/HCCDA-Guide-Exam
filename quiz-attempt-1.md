Q1 • Single
+4 pts
Which EVS data protection mechanism provides cross-AZ protection against accidental data deletion?

Your answer: B) Backups
Correct: B) Backups
Explanation: EVS backups are stored in OBS (multi-AZ) and can restore data lost due to accidental deletion, viruses, or software faults. Three-copy redundancy is within a single AZ and cannot recover deleted data. Snapshots are also within the same AZ.

---

Q2 • T/F
+4 pts
Non-relational databases are fully compliant with ACID specifications.

Your answer: False
Correct: False
Explanation: NoSQL databases typically sacrifice strict ACID compliance for scalability and performance, following the BASE model (Basically Available, Soft state, Eventually consistent).

---

Q3 • T/F
+4 pts
DataArts Catalog is the DataArts Studio component responsible for data quality rules, checks, and reports.

Your answer: False
Correct: False
Explanation: DataArts Quality handles data quality rules, checks, and reports. DataArts Catalog is responsible for data lineage tracking and providing a global view of all data assets across the organization.

---

Q4 • T/F
0 pts
Network ACLs control network traffic within subnets.

Your answer: False
Correct: True
Explanation: Network ACLs are stateless firewalls at the subnet level within a VPC, controlling both inbound and outbound traffic for all resources in a subnet.

---

Q5 • Single
+4 pts
As of 2025, approximately how many CDN Points of Presence (PoPs) does Huawei Cloud operate globally?

Your answer: C) 2,800+
Correct: C) 2,800+
Explanation: Huawei Cloud operates 2,800+ CDN Points of Presence globally as of 2025, supporting its 34 Regions and 101 Availability Zones to deliver content with low latency worldwide.

---

Q6 • Multi
0 pts
Which statements about RDS backup characteristics are correct? (Select all that apply)

Your answer: A, B, C
Correct: A, B, C, E
Explanation: RDS automated backups combine full backups with binlog backups every 5 minutes (A, B), stored in OBS (C), enabling PITR (E). Manual backups are full snapshots only — they do not use binlogs and cannot restore to an arbitrary point in time (D is false).

---

Q7 • T/F
+4 pts
Huawei Cloud's Intelligent EdgeCloud (IEC) is responsible for managing edge devices such as sensors, robots, and cameras.

Your answer: False
Correct: False
Explanation: Edge device management (sensors, robots, cameras, drones, smartphones) is handled by Intelligent EdgeFabric (IEF), not IEC. IEC extends cloud capabilities to edge locations for all-scenario coverage.

---

Q8 • T/F
+4 pts
CSMS (Cloud Secret Management Service) in DEW allows applications to access database passwords without storing credentials in code.

Your answer: True
Correct: True
Explanation: CSMS stores secrets centrally and provides API access. Combined with IAM agencies, applications can retrieve passwords at runtime without hardcoding them — enabling a keyless architecture.

---

Q9 • Single
+4 pts
What is the purpose of Security Group settings?

Your answer: C) Filtering network traffic for security
Correct: C) Filtering network traffic for security
Explanation: Security Groups are virtual firewalls that filter inbound/outbound traffic based on protocol, port, and IP rules.

---

Q10 • Multi
+4 pts
Which of the following cloud resources can an EIP be bound to on Huawei Cloud? (Select all that apply)

Your answer: A, B, C
Correct: A, B, C
Explanation: EIPs can be bound to ECS (A), ELB (B), and NAT Gateway (C), among other resources. Route Tables (D) do not have EIPs bound to them. An EIP can only be bound to one resource at a time — not multiple simultaneously (E is false).

---

Q11 • T/F
+4 pts
EVS disks can be increased in capacity, but not decreased.

Your answer: True
Correct: True
Explanation: EVS supports online expansion without downtime. Capacity reduction is not supported because shrinking risks data loss if existing data exceeds the new size.

---

Q12 • T/F
+4 pts
A community cloud is shared among several organizations that have common concerns such as security requirements or regulatory compliance.

Your answer: True
Correct: True
Explanation: A community cloud is a deployment model shared by a group of organizations with common concerns (e.g., security, compliance, or industry regulations). It may be managed by the organizations themselves or a third party.

---

Q13 • Single
0 pts
What is the maximum size of a single object stored in OBS?

Your answer: C) 32 TB
Correct: D) 48 TB
Explanation: A single OBS object can be up to 48 TB in size. Total bucket storage is unlimited. This is distinct from EVS, where a single disk is capped at 32 TB.

---

Q14 • Multi
+4 pts
Which of the following are components of DataArts Studio? (Select all that apply)

Your answer: A, B, C, D
Correct: A, B, C, D
Explanation: All four are DataArts Studio components. Architecture handles data modeling and design. Factory handles processing workflow development and scheduling. Quality manages data quality rules and reports. Catalog provides data lineage tracking and a global view of all data assets. Additional components include DataArts Migration, DataArts Security, and DataArts DataService.

---

Q15 • Multi
0 pts
Which benefits can a distributed system provide? (Select all that apply)

Your answer: A, B, C, D
Correct: A, B, C
Explanation: Distributed systems pool resources, balance load, and improve fault recovery. They require coordination between nodes, not loose coupling.

---

Q16 • Multi
+4 pts
Which of the following are recognized cloud deployment models? (Select ALL that apply)

Your answer: A, B, C, D
Correct: A, B, C, D
Explanation: All four are valid cloud deployment models. Public cloud is multi-tenant and provider-managed; Private cloud is exclusive to one organization; Hybrid cloud combines public and private; Community cloud is shared among organizations with common concerns such as regulatory compliance.

---

Q17 • Multi
+4 pts
Which are valid OBS storage classes? (Select all that apply)

Your answer: A, B, C
Correct: A, B, C
Explanation: OBS offers Standard (hot), Infrequent Access (warm), and Archive (cold) storage classes. 'Real-time' is not a storage class.

---

Q18 • Multi
+4 pts
Which of the following are valid load balancing algorithms supported by ELB Backend Server Groups? (Select all that apply)

Your answer: A, D, C
Correct: A, C, D
Explanation: ELB supports three load balancing algorithms: Weighted Round Robin (sequential distribution by weight), Weighted Least Connections (routes to server with fewest active connections), and Source IP Hash (same source IP always routes to same server). Random is not a supported ELB algorithm.

---

Q19 • Single
+4 pts
In which situation is Geo-Redundant DR critical?

Your answer: C) Backup in another region for disaster
Correct: C) Backup in another region for disaster
Explanation: Geo-Redundant DR protects against regional disasters by maintaining backups in geographically separate regions.

---

Q20 • Single
+4 pts
Which statement about NAT Gateway is incorrect?

Your answer: B) Separate IP assignments required for all services
Correct: B) Separate IP assignments required for all services
Explanation: NAT Gateway's purpose is to share EIPs — multiple servers use the same public IP, eliminating the need for separate IP assignments.

---

Q21 • Single
+4 pts
Which Huawei Cloud service is a standalone MongoDB-compatible document database service?

Your answer: B) DDS
Correct: B) DDS
Explanation: DDS (Document Database Service) is a standalone managed MongoDB-compatible document database. GeminiDB Mongo API is also MongoDB-compatible but is part of the multi-model GeminiDB platform. Both are valid for MongoDB workloads, but DDS is the dedicated standalone service.

---

Q22 • Single
+4 pts
What technology does TaurusDB use to eliminate I/O performance bottlenecks between compute and storage layers?

Your answer: C) RDMA
Correct: C) RDMA
Explanation: TaurusDB uses RDMA (Remote Direct Memory Access) for communication between compute nodes and the DFV distributed storage layer. RDMA bypasses the OS kernel, providing ultra-low latency data transfer.

---

Q23 • Single
+4 pts
When a Network ACL is first associated with a subnet, what is the default traffic behavior?

Your answer: C) All traffic is denied in both directions until rules are added
Correct: C) All traffic is denied in both directions until rules are added
Explanation: Network ACLs use deny-by-default. The moment an ACL is associated with a subnet, all inbound and outbound traffic is blocked until explicit allow rules are added. This differs from Security Groups, which allow all outbound by default.

---

Q24 • Single
+4 pts
RDS MySQL's Cross-AZ HA provides which of the following?

Your answer: C) Primary/backup migration in seconds
Correct: C) Primary/backup migration in seconds
Explanation: Cross-AZ HA enables automatic failover from primary to standby within seconds when the primary instance fails.

---

Q25 • T/F
+4 pts
Both OBS and EVS are storage services. When using OBS, you pay only for what you use, but when using EVS, you pay for all allocated disk space.

Your answer: True
Correct: True
Explanation: OBS uses pure pay-per-use billing (actual data + API calls + traffic). EVS bills on allocated capacity regardless of actual usage.
