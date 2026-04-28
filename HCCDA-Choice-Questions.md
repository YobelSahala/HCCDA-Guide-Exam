# HCCDA Exam Study Guide: Choice Questions

> 10 Multi-Answer + 75 Single-Choice questions with enriched explanations.

## Table of Contents

- [Part 1: Multi-Answer Questions](#part-1-multi-answer-questions)
- [Part 2: Single Choice — Storage](#part-2-single-choice--storage)
- [Part 2: Single Choice — Networking](#part-2-single-choice--networking)
- [Part 2: Single Choice — Database](#part-2-single-choice--database)
- [Part 2: Single Choice — Compute](#part-2-single-choice--compute)
- [Part 2: Single Choice — Security and Monitoring](#part-2-single-choice--security-and-monitoring)
- [Part 2: Single Choice — Architecture](#part-2-single-choice--architecture)

---

## Part 1: Multi-Answer Questions

> These questions have multiple correct answers. Select ALL that apply.

### MA-1
**Question:** Which of the following information can be used by IAM to identify a user?
- A. The password of the root user in Linux
- B. The password of the administrator in Windows
- C. The account name, IAM user name, and password for logging in to the Huawei Cloud console
- D. The AK/SK for accessing Huawei Cloud APIs

**Answer:** C, D
**Explanation:** IAM identifies users through Huawei Cloud credentials, not OS-level passwords. Console login uses account name + IAM username + password. Programmatic access uses AK/SK (Access Key/Secret Key) pairs. Linux root passwords (A) and Windows admin passwords (B) are OS-level credentials managed within the ECS, not by IAM.

### MA-2
**Question:** Which of the following benefits can a distributed system provide?
- A. A huge resource pool using cloud computing
- B. Balanced request pressure for stable performance
- C. Better fault recovery when an error occurs
- D. A loosely coupled system

**Answer:** A, B, C
**Explanation:** Distributed systems pool resources across multiple nodes (A), use load balancing to distribute requests evenly (B), and improve fault tolerance by replacing failed nodes automatically (C). Option D is incorrect — while microservices can be loosely coupled, distributed systems themselves don't inherently provide loose coupling; they require coordination between nodes.

### MA-3
**Question:** Which of the following image types are available on Huawei Cloud?
- A. Public images
- B. User data center images
- C. Private images
- D. Shared images

**Answer:** A, C, D
**Explanation:** Huawei Cloud IMS supports: Public images (provided by Huawei, pre-installed OS), Private images (created from your ECS or imported), Shared images (private images shared between accounts), and KooGallery images (third-party marketplace). "User data center images" (B) is not a Huawei Cloud image type — though you can import on-premises images as private images.

### MA-4
**Question:** Which database engines are supported by RDS?
- A. MySQL
- B. MongoDB
- C. PostgreSQL
- D. Oracle

**Answer:** A, C
**Explanation:** Huawei Cloud RDS supports MySQL, PostgreSQL, SQL Server, and MariaDB as relational database engines. MongoDB (B) is a NoSQL database available through DDS (Document Database Service), not RDS. Oracle (D) is not offered as a managed RDS engine on Huawei Cloud — for Oracle workloads, you'd use BMS or ECS with self-managed Oracle.

### MA-5
**Question:** Which statements about the benefits of cloud computing are FALSE?
- A. There is no need to worry about security attacks.
- B. You can provide services in different geographical locations.
- C. Abundant resources are available for users.
- D. You can quickly obtain resources simply by making a phone call.

**Answer:** A, D
**Explanation:** Cloud computing does NOT eliminate security threats (A) — you still need security groups, WAF, Anti-DDoS, etc. The shared responsibility model means customers must secure their own applications and data. You also don't obtain resources by phone call (D) — resources are provisioned through the console, APIs, or CLI. Options B and C are true benefits of cloud computing.

### MA-6
**Question:** What are the application scenarios of DWS and BI solutions?
- A. Log analysis: Detect security risks from logs
- B. E-commerce: Assist decision making based on statistical analysis
- C. Transportation: Analyze traffic flows to reduce congestion
- D. Transaction data flow analysis: Detect abnormal transactions

**Answer:** A, B, C, D
**Explanation:** DWS (Data Warehouse Service) combined with BI tools supports all these analytical scenarios. DWS is designed for large-scale data analytics — log analysis for security (A), e-commerce analytics for business decisions (B), transportation data for traffic optimization (C), and financial transaction monitoring for fraud detection (D) are all valid use cases.

### MA-7
**Question:** Which statements are true about RDS?
- A. Automated backups use database binlogs.
- B. Manual backups use database binlogs.
- C. Manual backups can restore to any point in time, but automated backups cannot.
- D. Backups are stored in OBS to ensure high data reliability.

**Answer:** A, D
**Explanation:** Automated backups use full backups + binlog backups to enable Point-in-Time Recovery (PITR) (A is true). Backups are stored in OBS for 12-nines durability (D is true). Manual backups are full snapshots, not binlog-based (B is false). It's actually automated backups (with binlogs) that enable PITR, not manual backups (C is reversed/false).

### MA-8
**Question:** Which methods can ELB use to check backend server health?
- A. Ping the backend server
- B. Establish a TCP connection with the specified port
- C. Send an HTTP request to the specified port
- D. Check the power supply and host status

**Answer:** B, C
**Explanation:** ELB health checks work at the network/application level: TCP health checks establish a connection to a specific port (B), and HTTP health checks send a request and verify a 2xx response code (C). ELB cannot ping servers (A) — ICMP ping is not a supported health check method. ELB also has no access to physical hardware status (D).

### MA-9
**Question:** Which components are related to Huawei Cloud VPC?
- A. Subnet
- B. Router
- C. Security group
- D. Switch

**Answer:** A, C
**Explanation:** VPC components include subnets (A) for IP address segmentation and security groups (C) for instance-level traffic filtering. While VPCs use virtual routing internally, "Router" (B) is not a user-facing VPC component — route tables are. "Switch" (D) is a physical network device concept, not a VPC component.

### MA-10
**Question:** Which statements are FALSE about CTS?
- A. It records access to Huawei Cloud APIs.
- B. It is used for security audit to trace operations.
- C. CTS is not free of charge and must be used with caution.
- D. You can transfer traces to OBS for long-term storage free of charge.

**Answer:** C, D
**Explanation:** CTS itself is free — the basic service of recording and querying traces (last 7 days) costs nothing, so C is false. While you can transfer traces to OBS for long-term storage, the OBS storage itself incurs charges, so D's claim of "free of charge" is false. A and B are true statements about CTS functionality.

---

## Part 2: Single Choice — Storage

### Q1. EVS Best Use Cases
**Answer:** B) Distributed file systems, high-performance computing, and data warehousing
**Explanation:** EVS provides high-performance block storage with sub-millisecond latency, making it ideal for HPC, distributed file systems, and data warehousing. It's not limited to archiving (A/D) or small-scale use (C).

### Q2. When Do EVS Disks Become Accessible?
**Answer:** B) When connected to ECS or BMS servers and started
**Explanation:** EVS is block storage that must be attached to a compute instance. It cannot function standalone (A), doesn't need pairing with other disks (C), and doesn't depend on internet connectivity (D).

### Q3. Which Feature Is NOT Valid for EVS?
**Answer:** B) Ability to reduce capacity
**Explanation:** EVS supports monitoring (A), encryption (C), and snapshots (D), but capacity reduction is not supported. You can only expand EVS disks, never shrink them.

### Q4. OBS Cost Model
**Answer:** B) Pay-per-use
**Explanation:** OBS charges based on actual usage — storage consumed, API calls made, and data transferred. There are no fixed fees (A/C/D).

### Q5. Which Tool Is NOT Used for OBS?
**Answer:** D) EVS disk management panel
**Explanation:** OBS is accessed via OBS Browser+ (A), OBS Console (B), and obsutil CLI (C). The EVS management panel is for block storage, not object storage.

### Q6. SFS Ideal Workloads
**Answer:** B) Big data processing and distributed applications
**Explanation:** SFS provides shared file access with high throughput, ideal for distributed workloads. It's not limited to small databases (A), web hosting (C), or email (D).

### Q7. EVS Data Protection Feature
**Answer:** A) Encryption
**Explanation:** EVS provides encryption (AES-256 via KMS) and snapshot creation for data protection. Data compression (B), copying (C), and analysis tools (D) are not EVS features.

### Q8. Most Important OBS Feature
**Answer:** B) High availability
**Explanation:** OBS's 12-nines durability and 99.995% availability are its defining features. While cost-effective (A), it's not primarily about low cost. It doesn't auto-delete data (C) or specialize in small files (D).

### Q9. Simultaneous Multi-Server Access
**Answer:** A) Scalable File Service (SFS)
**Explanation:** SFS uses NFS/CIFS protocols for shared file access across multiple servers. EVS (B) is typically single-server, OBS (C) is object storage accessed via APIs, and ECS (D) is compute, not storage.

### Q10. SFS Service Category
**Answer:** B) Storage Services
**Explanation:** SFS is a storage service providing shared file systems. It's not compute (A), network (C), or security (D).

### Q40. EVS Highest Performance
**Answer:** B) In high-performance computing and distributed file systems
**Explanation:** EVS ultra-high I/O disks deliver maximum performance for HPC and distributed storage workloads, not for backup (A), small databases (C), or archiving (D).

### Q47. Feature NOT Available on EVS
**Answer:** B) Capacity reduction
**Explanation:** EVS supports real-time monitoring (A), encryption (C), and snapshots (D). Capacity can only be increased, never reduced.

### Q48. SFS Ideal Workloads
**Answer:** A) Large data processing and distributed applications
**Explanation:** SFS excels at shared file access for distributed workloads. Not limited to small databases (B), email (C), or web hosting (D).

### Q49. OBS Cost Model
**Answer:** B) Pay-per-use
**Explanation:** OBS bills based on actual storage used, API calls, and traffic. No fixed fees or licenses.

### Q54. EVS Configuration
**Answer:** C) Operated by connecting to ECS or BMS servers
**Explanation:** EVS disks must be attached to compute instances. They can't work alone (A), don't need internet (B), and don't need pairing (D).

### Q56. SFS Advantage
**Answer:** B) Provides simultaneous file access to multiple users
**Explanation:** SFS's key differentiator is shared concurrent access. It's not single-server (A), not primarily for backup (C), and not for small-scale storage (D).

### Q68. Cloud Storage Cost Advantage Basis
**Answer:** B) Flexible usage-based pricing
**Explanation:** Cloud storage's cost advantage comes from pay-per-use pricing — you pay only for what you consume, avoiding upfront hardware investment.

### Q72. EVS Advantage
**Answer:** B) Provides the ability to flexibly increase storage capacity
**Explanation:** EVS supports online capacity expansion without downtime. It works with both ECS and BMS (not just virtual servers — A), doesn't affect CPU (C), and supports block storage not just files (D).

---

## Part 2: Single Choice — Networking

### Q11. Incorrect VPC Statement
**Answer:** C) The CIDR block of subnets can be changed after creation
**Explanation:** Subnet CIDR blocks cannot be modified after creation — you must delete and recreate the subnet. VPC is regional with subnets (A is correct), not internet-connected by default (B is correct), and uses EIP for internet access (D is correct).

### Q12. VPC Traffic Control
**Answer:** B) Route Table
**Explanation:** Route tables direct network traffic within a VPC by defining next-hop destinations. Load Balancers (A) distribute traffic, EIPs (C) provide internet access, and backend server groups (D) are ELB components.

### Q13. VPC Peering
**Answer:** C) Peering can only be done between two VPCs in the same region
**Explanation:** VPC Peering is region-scoped. It connects two VPCs (not subnets — A), cannot cross regions (B), and doesn't require CIDR changes (D) — though CIDRs must not overlap.

### Q14. ELB Traffic Distribution Component
**Answer:** B) Listener
**Explanation:** Listeners define the protocol/port for incoming traffic and route it to backend server groups. NAT Gateway (A), VPC Peering (C), and VPN Gateway (D) serve different networking functions.

### Q15. ELB Operating Layers
**Answer:** C) Layer 4 and Layer 7
**Explanation:** ELB operates at Layer 4 (TCP/UDP) for network-level load balancing and Layer 7 (HTTP/HTTPS) for application-level routing with content-based rules.

### Q16. ELB Health Check Method
**Answer:** A) Health Check
**Explanation:** ELB uses dedicated health check mechanisms (TCP connection or HTTP request) to verify backend server availability. Listener rules (B), NAT (C), and VPN tunnels (D) serve different purposes.

### Q17. L2CG (Layer 2 Cloud Gateway)
**Answer:** C) Creates virtual tunnel between cloud and on-premises networks
**Explanation:** L2CG extends Layer 2 networks between cloud and on-premises environments, creating virtual tunnels for seamless connectivity.

### Q18. Network ACL Protection Scope
**Answer:** B) Specific subnets
**Explanation:** Network ACLs protect at the subnet level, not the entire VPC (A), not cross-region (C), and not individual IPs (D — that's Security Groups).

### Q19. Incorrect NAT Gateway Statement
**Answer:** B) Separate IP assignments are required for all services
**Explanation:** NAT Gateway's purpose is to share EIPs — multiple servers use the same public IP, eliminating the need for separate IP assignments. A, C, and D are correct statements.

### Q20. VPN Use Case
**Answer:** C) Encrypted communication between on-premises data center and VPC
**Explanation:** VPN creates IPsec-encrypted tunnels for hybrid cloud connectivity. It's not for intra-VPC routing (A), cross-region connectivity (B — use Cloud Connect), or intra-VPC communication (D).

### Q42. Correct VPC Statement
**Answer:** D) VPC is not connected to the Internet by default
**Explanation:** VPCs are isolated by default — you must explicitly assign EIPs or configure NAT Gateway for internet access. Resources aren't auto-connected (A), CIDR can't change (B), and subnets can have different security groups (C).

### Q43. Route Table Function
**Answer:** B) Directing network traffic to specific directions
**Explanation:** Route tables define how network packets are forwarded within a VPC — to subnets, VPN gateways, NAT gateways, or peering connections.

### Q44. ELB vs Network ACL Difference
**Answer:** B) ELB performs load balancing; ACL controls traffic within subnets
**Explanation:** ELB distributes traffic across backend servers for availability and performance. Network ACLs filter traffic at the subnet boundary. They serve complementary but distinct purposes.

### Q45. Security Group Purpose
**Answer:** C) Increasing security by filtering network traffic
**Explanation:** Security Groups are virtual firewalls that filter inbound/outbound traffic based on protocol, port, and IP rules. They don't accelerate access (A), share data (B), or automate backups (D).

### Q51. VPN Use Case
**Answer:** B) When secure data transfer is required between different cloud regions
**Explanation:** VPN provides encrypted tunnels for secure communication between your VPC and remote networks (on-premises or other regions).

### Q58. Network ACL Purpose
**Answer:** B) To control network traffic within the subnet
**Explanation:** Network ACLs are stateless firewalls that filter traffic entering and leaving subnets within a VPC.

### Q63. ELB Operating Layers
**Answer:** C) Layer 4 and Layer 7
**Explanation:** Same as Q15 — ELB supports both TCP/UDP (Layer 4) and HTTP/HTTPS (Layer 7) load balancing.

### Q65. VPC Peering Use Case
**Answer:** B) Establishing network connection between two VPCs in the same region
**Explanation:** VPC Peering connects two VPCs within the same region. Cross-region connectivity (A) requires Cloud Connect or VPN.

---

## Part 2: Single Choice — Database

### Q21. Relational Database Features
**Answer:** D) All of the above
**Explanation:** Relational databases must be ACID-compliant (A), store data in two-dimensional tables with rows and columns (B), and use SQL for queries (C). All three are defining characteristics.

### Q22. Non-Relational Database Consistency
**Answer:** C) Consistency is not guaranteed
**Explanation:** NoSQL databases typically use eventual consistency rather than strong consistency. They prioritize availability and partition tolerance (CAP theorem) over strict consistency.

### Q23. GaussDB Distributed Architecture Advantage
**Answer:** B) Provides zero data loss between intra-AZs
**Explanation:** GaussDB's synchronous replication across AZs ensures zero RPO. It doesn't just increase performance (A), doesn't simplify SQL (C), and supports dynamic node scaling (D is false).

### Q24. RDS MySQL Cross-AZ HA Feature
**Answer:** C) Primary/backup migration in seconds
**Explanation:** Cross-AZ HA enables automatic failover from primary to standby within seconds when the primary fails. It's about failover speed, not general performance (A), backup (B), or single-IP management (D).

### Q25. RDS MySQL Best Scenario
**Answer:** C) Fast-growing startups
**Explanation:** RDS MySQL's elastic scaling, managed operations, and pay-per-use billing make it ideal for fast-growing startups that need to scale quickly without heavy DBA overhead.

### Q26. RDS PostgreSQL Multilayer Network Security
**Answer:** C) Controls traffic to and from specific IP addresses
**Explanation:** Multilayer network security in RDS PostgreSQL includes VPC isolation, security groups, and SSL encryption — controlling which IPs can access the database.

### Q27. Database O&M Optimization
**Answer:** C) Ensure high efficiency and quality in database management
**Explanation:** Database O&M services (DAS, Cloud Eye monitoring, automated backups) streamline database management for efficiency and quality.

### Q30. HWSQL Best Performance Scenario
**Answer:** A) High concurrency scenarios
**Explanation:** HWSQL optimizes MySQL for high-concurrency workloads, delivering 3x performance improvement through enhanced thread scheduling and lock management.

### Q31. When to Prefer Non-Relational Databases
**Answer:** B) Need to store large amounts of data and process concurrent requests
**Explanation:** NoSQL databases excel at horizontal scaling for massive data volumes and high concurrency. They sacrifice ACID compliance (A/C) for scalability.

### Q33. RDS MySQL Replica Advantage
**Answer:** C) Provides high performance by offloading read traffic
**Explanation:** Read replicas handle read queries, reducing load on the primary instance. This improves overall read performance without affecting write operations.

### Q34. GaussDB Petabyte Storage Advantage
**Answer:** B) Large-scale data storage and analysis requirements
**Explanation:** GaussDB's petabyte-scale storage with 1,000+ nodes is designed for enterprise-scale data warehousing and analytics, not small-scale needs.

### Q61. RDS MySQL Cross-AZ HA Critical Advantage
**Answer:** B) Ensuring uninterrupted operation during data center failure
**Explanation:** Cross-AZ HA's primary value is business continuity — automatic failover ensures the database keeps running even when an entire AZ goes down.

### Q62. Database O&M Use Case
**Answer:** B) Provide high efficiency and quality in database management
**Explanation:** Database O&M services on Huawei Cloud (DAS, monitoring, automated patching) ensure efficient, high-quality database operations.

---

## Part 2: Single Choice — Compute

### Q37. BMS Main Advantage
**Answer:** A) Full physical hardware control
**Explanation:** BMS provides dedicated physical servers with no virtualization layer — you get direct access to CPU, memory, and I/O. It's not cheaper (B), not faster for backup (C), and is physical not virtual (D).

### Q38. Auto Scaling Trigger Factor
**Answer:** B) Sudden increases in CPU, memory, and network traffic usage
**Explanation:** Auto Scaling triggers based on resource utilization metrics monitored by Cloud Eye. While manual (A) and scheduled (C) triggers exist, the question asks about automatic triggers. Server temperature (D) is not a supported metric.

### Q39. BMS vs DeH Preference
**Answer:** B) When direct access to physical resources is required
**Explanation:** Choose BMS over DeH when you need raw physical hardware access without any virtualization layer. DeH provides virtualization on dedicated hardware, while BMS provides bare metal access.

### Q41. FunctionGraph Use Case
**Answer:** B) Applications that require serverless architecture
**Explanation:** FunctionGraph is for serverless, event-driven workloads. It doesn't provide physical server control (A), isn't for storage-only (C), and isn't for GPU workloads (D).

### Q50. BMS vs ECS Major Difference
**Answer:** A) ECS offers virtual servers; BMS offers physical servers
**Explanation:** This is the fundamental distinction — ECS runs on shared virtualized infrastructure, BMS provides dedicated physical hardware with no hypervisor.

### Q53. When to Prefer DeH
**Answer:** B) When full control over physical hardware is required
**Explanation:** DeH provides dedicated physical hosts where you control ECS placement. It's for compliance, BYOL, and isolation needs — not for cost savings (A), storage (C), or GPU specifically (D).

### Q55. FunctionGraph Best Workloads
**Answer:** B) Workloads with serverless architecture
**Explanation:** FunctionGraph handles event-driven, stateless functions without server management. Not for physical hardware (A), storage-only (C), or GPU tasks (D).

### Q57. ECS Operations
**Answer:** B) Make flexible configurations on virtual servers
**Explanation:** ECS provides virtual servers with flexible vCPU, memory, storage, and network configurations. It doesn't provide physical control (A — that's BMS), isn't primarily for backup (C), or just database queries (D).

### Q67. DeH vs BMS Difference
**Answer:** C) DeH provides machines that can be virtualized; BMS offers fully physical servers
**Explanation:** DeH includes a hypervisor for running multiple VMs on dedicated hardware. BMS has no virtualization layer — you get the raw physical server. DeH is not shared (A is wrong), and the roles in B and D are reversed.

### Q69. Auto Scaling Trigger Criteria
**Answer:** B) Based on resource usage such as processor, memory, and network traffic
**Explanation:** Auto Scaling monitors multiple resource metrics via Cloud Eye to make scaling decisions. It's not limited to CPU only (A), doesn't require manual intervention (C), and isn't time-zone based (D).

### Q70. AZ High Availability Feature
**Answer:** B) Each AZ has its own independent power and cooling systems
**Explanation:** Independent infrastructure per AZ ensures that a failure in one doesn't affect others, enabling high availability through AZ-level isolation.

### Q71. FunctionGraph Ideal Workloads
**Answer:** B) Applications developed with serverless architecture
**Explanation:** FunctionGraph runs event-driven functions without server management — ideal for serverless patterns like API backends, image processing, and scheduled tasks.

### Q75. ECS vs BMS Most Significant Difference
**Answer:** A) ECS offers virtual servers, while BMS offers physical servers
**Explanation:** ECS = virtualized, multi-tenant, flexible. BMS = physical, single-tenant, raw performance. This is the core architectural difference.

---

## Part 2: Single Choice — Security and Monitoring

### Q28. Cloud Eye Monitoring Type
**Answer:** B) Real-time monitoring and setting alarm rules
**Explanation:** Cloud Eye provides comprehensive real-time monitoring across all resource types with configurable alarm rules and dashboards. It's not limited to storage (A), not for manual backup (C), and monitors more than just CPU (D).

### Q29. CTS Function
**Answer:** B) Records operations on cloud resources in your account
**Explanation:** CTS automatically logs all API operations for auditing and compliance. It doesn't improve database performance (A), optimize backups (C), or improve SQL (D).

### Q32. LTS Purpose
**Answer:** C) Collect and process system logs centrally
**Explanation:** LTS provides centralized log management — collection, storage, search, and analysis. Not for database storage (A), backup time (B), or SQL queries (D).

### Q35. Cloud Eye Metric Example
**Answer:** C) ECS CPU utilization
**Explanation:** Cloud Eye monitors infrastructure metrics like CPU utilization, memory usage, disk I/O, and network traffic. SQL execution time (A) and database backup time (B) are application-level metrics, and connection count (D) is a database metric monitored through DAS.

### Q52. CTS Purpose
**Answer:** A) Recording operations on cloud resources in the account
**Explanation:** CTS provides an audit trail of all cloud resource operations for security analysis, compliance, and troubleshooting.

### Q60. Cloud Eye Services
**Answer:** B) Real-time monitoring and setting alarm rules
**Explanation:** Cloud Eye monitors cloud resources in real time and supports alarm rules that can trigger notifications or Auto Scaling actions.

### Q64. LTS Purpose
**Answer:** A) Centralized management of system logs
**Explanation:** LTS collects, processes, and analyzes logs from across your cloud environment in a centralized platform.

### Q74. Security Group Measures
**Answer:** B) User access control and network traffic filtering
**Explanation:** Security Groups control which traffic can reach your instances by defining inbound/outbound rules based on protocol, port, and source/destination.

---

## Part 2: Single Choice — Architecture

### Q36. Cross-AZ Active-Active Data Loss Prevention
**Answer:** C) When cross-AZ data replication is performed
**Explanation:** Data loss is prevented when data is synchronously replicated across AZs. A single-AZ failure (A) alone doesn't prevent loss without replication. Same-AZ servers (B) don't help, and no replication (D) means data loss risk.

### Q46. Geo-Redundant DR Critical Scenario
**Answer:** C) When data needs to be backed up in another region in case of disaster
**Explanation:** Geo-Redundant DR protects against regional disasters by maintaining backups in geographically separate regions. It's not about cost (A), speed (B), or physical server transfers (D).

### Q59. When to Prefer OBS
**Answer:** B) For large-scale data storage and backup operations
**Explanation:** OBS is designed for massive-scale storage with unlimited capacity, multiple storage classes, and 12-nines durability — ideal for large data and backup.

### Q66. Cross-AZ Active-Active Architecture Preference
**Answer:** B) To provide high availability and uninterrupted service
**Explanation:** Active-Active across AZs ensures that if one AZ fails, the other continues serving traffic with zero downtime. It's not just for backup (A), cost (C), or regional storage (D).

### Q73. Geo-Redundant DR Importance
**Answer:** B) In disaster scenarios, backup in different geographic regions
**Explanation:** Geo-Redundant DR is critical when you need to survive regional disasters — earthquakes, floods, or widespread outages that could affect an entire region.

---

## Quick Answer Key

### Multi-Answer
| Q | Answer |
|---|--------|
| 1 | C, D |
| 2 | A, B, C |
| 3 | A, C, D |
| 4 | A, C |
| 5 | A, D |
| 6 | A, B, C, D |
| 7 | A, D |
| 8 | B, C |
| 9 | A, C |
| 10 | C, D |

### Single Choice
| Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|-----|---|-----|---|-----|---|-----|---|-----|
| 1 | B | 16 | A | 31 | B | 46 | C | 61 | B |
| 2 | B | 17 | C | 32 | C | 47 | B | 62 | B |
| 3 | B | 18 | B | 33 | C | 48 | A | 63 | C |
| 4 | B | 19 | B | 34 | B | 49 | B | 64 | A |
| 5 | D | 20 | C | 35 | C | 50 | A | 65 | B |
| 6 | B | 21 | D | 36 | C | 51 | B | 66 | B |
| 7 | A | 22 | C | 37 | A | 52 | A | 67 | C |
| 8 | B | 23 | B | 38 | B | 53 | B | 68 | B |
| 9 | A | 24 | C | 39 | B | 54 | C | 69 | B |
| 10 | B | 25 | C | 40 | B | 55 | B | 70 | B |
| 11 | C | 26 | C | 41 | B | 56 | B | 71 | B |
| 12 | B | 27 | C | 42 | D | 57 | B | 72 | B |
| 13 | C | 28 | B | 43 | B | 58 | B | 73 | B |
| 14 | B | 29 | B | 44 | B | 59 | B | 74 | B |
| 15 | C | 30 | A | 45 | C | 60 | B | 75 | A |
