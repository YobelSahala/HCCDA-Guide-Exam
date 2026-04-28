# HCCDA Exam Study Guide: True/False Questions

> 70 questions with enriched explanations, grouped by topic.

## Table of Contents

- [Infrastructure and Regions](#infrastructure-and-regions)
- [Compute Services](#compute-services)
- [Storage Services](#storage-services)
- [Networking](#networking)
- [Database Services](#database-services)
- [Security and Monitoring](#security-and-monitoring)
- [Architecture and Best Practices](#architecture-and-best-practices)

---

## Infrastructure and Regions

### Question 1
**Statement:** In Huawei Cloud, an availability zone (AZ) shares the same power source with other zones in the region.
**Answer:** False
**Explanation:** Each AZ has its own independent power supply, cooling, and network infrastructure. This physical isolation ensures that a failure in one AZ (such as a power outage) does not cascade to other AZs in the same region. This is a fundamental design principle for high availability in cloud computing.

### Question 8
**Statement:** The number of availability zones (AZs) in a region can vary from 1 to 6.
**Answer:** True
**Explanation:** Huawei Cloud regions contain varying numbers of AZs depending on the region's scale and demand. Some smaller or newer regions may have just 1 AZ, while major regions like Beijing or Shanghai can have up to 6 AZs. Each AZ consists of one or more physical data centers.

### Question 9
**Statement:** In cloud computing, the "Disaster Recovery (DR)" strategy can only be implemented in local data centers.
**Answer:** False
**Explanation:** DR strategies are specifically designed to be implemented across geographically dispersed data centers. The whole point of DR is to protect against regional disasters — if DR were only local, a single event could destroy both the primary and backup systems. Huawei Cloud supports cross-region DR for this reason.

### Question 65
**Statement:** If an availability zone (AZ) is paralyzed by a fault, the other AZ in the same region will not be affected.
**Answer:** True
**Explanation:** AZs are designed with independent power, cooling, and networking. A fault in one AZ is isolated and does not propagate to others. This is why deploying resources across multiple AZs is a best practice for high availability on Huawei Cloud.

---

## Compute Services

### Question 2
**Statement:** In cloud computing, "FunctionGraph" is a service that supports serverless architecture.
**Answer:** True
**Explanation:** FunctionGraph is Huawei Cloud's serverless compute service. Developers upload code functions that are triggered by events (HTTP requests, OBS uploads, timers, etc.) without managing any servers. You pay only per execution, and it auto-scales to zero when idle.

### Question 4
**Statement:** An ECS server can exist in different regions at the same time.
**Answer:** False
**Explanation:** An ECS instance is bound to a single region and a single AZ within that region. You cannot have the same ECS running in multiple regions simultaneously. However, you can create backups or images and use them to deploy new ECS instances in other regions.

### Question 5
**Statement:** Bare Metal Server (BMS) is a completely virtual server and does not have access to physical resources.
**Answer:** False
**Explanation:** BMS is the exact opposite — it's a dedicated physical server with no virtualization layer. You get direct access to all physical hardware resources (CPU, memory, storage, network). BMS is ideal for workloads that cannot tolerate virtualization overhead, such as high-performance databases or HPC.

### Question 6
**Statement:** Auto Scaling can only be started manually, automatic scaling cannot be done.
**Answer:** False
**Explanation:** Auto Scaling (AS) supports multiple trigger types: alarm-based policies (triggered by CPU/memory thresholds via Cloud Eye), scheduled policies (at specific times), and periodic policies. The entire point of AS is to automatically add or remove ECS instances without manual intervention.

### Question 10
**Statement:** There is no cost difference between Elastic Cloud Server (ECS) and Bare Metal Server (BMS).
**Answer:** False
**Explanation:** BMS is generally more expensive than ECS because it provides dedicated physical hardware with no resource sharing. ECS uses virtualization to share physical resources among multiple tenants, making it more cost-effective. Choose BMS only when you need raw physical performance or compliance requirements demand it.

### Question 35
**Statement:** Bare Metal Server (BMS) provides full physical hardware control.
**Answer:** True
**Explanation:** BMS gives you complete control over the physical server — there's no hypervisor between your OS and the hardware. You can install any OS, configure BIOS settings, and access hardware features directly. This is critical for workloads like Oracle RAC that require direct hardware access.

### Question 36
**Statement:** Auto Scaling can only be triggered manually.
**Answer:** False
**Explanation:** Auto Scaling supports automatic triggers based on Cloud Eye alarm rules (e.g., CPU > 80%), scheduled triggers (e.g., scale out every weekday at 9 AM), and manual triggers. The automatic modes are the primary use case.

### Question 39
**Statement:** FunctionGraph supports serverless architecture.
**Answer:** True
**Explanation:** FunctionGraph is Huawei Cloud's Function-as-a-Service (FaaS) offering. It supports event-driven, serverless execution with automatic scaling, pay-per-invocation billing, and supports multiple runtimes including Node.js, Python, Java, and Go.

### Question 53
**Statement:** It supports Dedicated Host (DeH) virtualization in Huawei Cloud.
**Answer:** True
**Explanation:** DeH provides a dedicated physical server with a virtualization layer, allowing you to create and manage multiple ECS instances on hardware that is exclusively yours. This is useful for BYOL (Bring Your Own License) scenarios and compliance requirements.

### Question 55
**Statement:** FunctionGraph in Huawei Cloud is suitable for operations that require physical hardware.
**Answer:** False
**Explanation:** FunctionGraph is a serverless service — you have zero access to or control over the underlying hardware. It's designed for lightweight, event-driven functions. For workloads requiring physical hardware, use BMS instead.

### Question 56
**Statement:** Elastic Cloud Server (ECS) enables flexible configurations on virtual servers.
**Answer:** True
**Explanation:** ECS allows you to choose and change instance types, adjust vCPU/memory ratios, attach/detach EVS disks, and modify network configurations. You can also change the instance type (resize) after creation to match changing workload requirements.

### Question 58
**Statement:** Dedicated Host (DeH) should only be preferred when low-cost server solutions are required.
**Answer:** False
**Explanation:** DeH is actually a premium service, not a low-cost option. It's preferred when you need physical isolation for compliance, want to use existing software licenses (BYOL), or need to control ECS placement on specific hardware. For cost savings, standard ECS is the better choice.

### Question 66
**Statement:** You can purchase yearly/monthly ECSs to save money. If this billing mode is not suitable for your business requirements, the total costs may be even higher.
**Answer:** True
**Explanation:** Yearly/monthly billing offers discounts compared to pay-per-use, but only if you actually use the resources for the committed period. If your workload is temporary or unpredictable, you may end up paying for idle resources, making pay-per-use cheaper overall.

### Question 68
**Statement:** You can deploy both containerized applications and server-based applications using Application Orchestration Service (AOS).
**Answer:** True
**Explanation:** AOS is a resource orchestration service that uses templates to automate the deployment and management of cloud resources. It supports deploying both traditional server-based applications on ECS and containerized applications on CCE, providing infrastructure-as-code capabilities.

### Question 70
**Statement:** If there are not enough servers, you can increase server quotas or upgrade the specifications of existing servers.
**Answer:** True
**Explanation:** Huawei Cloud allows you to request quota increases through the console or support tickets. You can also scale up existing ECS instances by changing their specifications (vCPUs, memory) — this is vertical scaling. Combined with Auto Scaling for horizontal scaling, you have flexible options.

---

## Storage Services

### Question 11
**Statement:** EVS disks can be used alone without being connected to servers.
**Answer:** False
**Explanation:** EVS is a block storage service — disks must be attached to an ECS or BMS to be accessed. Unlike OBS which can be accessed via APIs independently, EVS disks function like physical hard drives that need to be mounted to a server.

### Question 12
**Statement:** EVS disks can be increased in capacity, but not decreased in capacity.
**Answer:** True
**Explanation:** EVS supports online capacity expansion — you can increase disk size without stopping the server. However, capacity reduction is not supported because shrinking a disk risks data loss if the existing data exceeds the new smaller size. This is a common limitation across cloud providers.

### Question 13
**Statement:** OBS is optimized for downloading and sharing data.
**Answer:** True
**Explanation:** OBS (Object Storage Service) is designed for storing and distributing large amounts of unstructured data. It supports public URLs for sharing, CDN integration for fast downloads, and cross-region replication. It's ideal for media distribution, backup, and data lakes.

### Question 14
**Statement:** SFS provides simultaneous file access to multiple users.
**Answer:** True
**Explanation:** SFS (Scalable File Service) is a shared file storage service using NFS/CIFS protocols. Multiple ECS instances can mount the same file system simultaneously, making it ideal for shared workloads like web content, HPC, and media processing.

### Question 15
**Statement:** EVS disks offer data protection features such as encryption and snapshot creation.
**Answer:** True
**Explanation:** EVS supports AES-256 encryption for data at rest (integrated with DEW/KMS) and snapshot creation for point-in-time backups. Snapshots can be used to restore data or create new disks, providing robust data protection.

### Question 16
**Statement:** OBS is generally suitable for small data storage needs.
**Answer:** False
**Explanation:** OBS is optimized for large-scale data storage — it supports unlimited storage capacity with individual objects up to 48 TB. While you can store small amounts of data, OBS's strengths (12 nines durability, lifecycle management, storage classes) are designed for massive data volumes.

### Question 17
**Statement:** SFS can only be used by a single server.
**Answer:** False
**Explanation:** SFS is specifically designed as a shared file system. Multiple ECS instances within the same VPC can mount and access the same SFS file system concurrently. This is what distinguishes it from EVS, which is typically attached to a single server.

### Question 18
**Statement:** EVS disks can be monitored in real time with Cloud Eye.
**Answer:** True
**Explanation:** Cloud Eye collects EVS metrics such as disk read/write IOPS, throughput, and latency in real time. You can set alarm rules to be notified when disk performance degrades or approaches capacity limits.

### Question 19
**Statement:** OBS service can only be accessed through APIs.
**Answer:** False
**Explanation:** OBS can be accessed through multiple methods: the OBS Console (web UI), OBS Browser+ (desktop client), obsutil (CLI tool), REST APIs, and various SDKs (Java, Python, Go, etc.). This flexibility makes it accessible to both developers and non-technical users.

### Question 20
**Statement:** SFS provides a suitable storage solution for distributed applications.
**Answer:** True
**Explanation:** SFS provides shared file access with high throughput and linear performance scaling, making it well-suited for distributed applications like HPC clusters, container workloads, and media processing pipelines that need concurrent access to the same data.

### Question 37
**Statement:** In Huawei Cloud, Elastic Volume Service (EVS) capacity can be increased, but capacity cannot be reduced.
**Answer:** True
**Explanation:** This is a safety design — allowing disk shrinkage could cause data loss if existing data exceeds the new capacity. EVS supports online expansion (no downtime needed), but you must plan your initial disk size carefully since you cannot reduce it later.

### Question 46
**Statement:** EVS disks can be used alone without connecting to ECS or BMS servers.
**Answer:** False
**Explanation:** EVS provides block-level storage that must be attached to a compute instance (ECS or BMS) to be used. It cannot function independently — think of it like a hard drive that needs a computer to read/write data.

### Question 47
**Statement:** OBS is optimized for data downloading and sharing.
**Answer:** True
**Explanation:** OBS provides public URL access, CDN integration, cross-region replication, and multiple access methods, making it ideal for data distribution and sharing scenarios.

### Question 57
**Statement:** Object Storage Service (OBS) in Huawei Cloud is suitable for large-scale data storage and backup operations.
**Answer:** True
**Explanation:** OBS offers unlimited storage capacity, 12 nines of durability, multiple storage classes (Standard, IA, Archive, Deep Archive), and lifecycle management — all designed for large-scale storage and long-term backup retention.

### Question 69
**Statement:** Both OBS and EVS are storage services. When using OBS, you pay only for what you use, but when using EVS, you need to pay for all the disk space allocated to you.
**Answer:** True
**Explanation:** OBS uses a pure pay-per-use model — you're billed for actual stored data, API calls, and traffic. EVS bills based on allocated capacity regardless of how much you actually use. If you allocate a 500 GB EVS disk but only use 10 GB, you still pay for 500 GB.

---

## Networking

### Question 7
**Statement:** In Huawei Cloud, "Security Group" settings are used only for data backup.
**Answer:** False
**Explanation:** Security Groups are virtual firewalls that control inbound and outbound network traffic for ECS instances. They define rules based on protocol, port, and source/destination IP. They have nothing to do with data backup — they are purely a network security mechanism.

### Question 38
**Statement:** Security Group settings enhance security by filtering network traffic.
**Answer:** True
**Explanation:** Security Groups act as stateful firewalls at the instance level. They filter traffic based on rules you define (allow/deny by protocol, port, IP range). By default, all inbound traffic is denied and all outbound traffic is allowed, following the principle of least privilege.

### Question 40
**Statement:** Elastic Load Balancer (ELB) only works at Layer 7 (HTTP/HTTPS).
**Answer:** False
**Explanation:** ELB supports both Layer 4 (TCP/UDP) and Layer 7 (HTTP/HTTPS) load balancing. Layer 4 is used for non-HTTP traffic like database connections or gaming servers, while Layer 7 provides content-based routing with features like URL path matching and HTTP header inspection.

### Question 41
**Statement:** Network ACLs control network traffic within subnets.
**Answer:** True
**Explanation:** Network ACLs (Access Control Lists) are stateless firewalls that operate at the subnet level within a VPC. They control both inbound and outbound traffic for all resources in a subnet, complementing Security Groups which operate at the instance level.

### Question 42
**Statement:** VPC peering connection (VPC Peering) can be established between two VPCs in different regions.
**Answer:** False
**Explanation:** VPC Peering on Huawei Cloud can only be established between two VPCs in the same region. For cross-region VPC connectivity, you would need to use Cloud Connect or VPN instead. The peered VPCs must also have non-overlapping CIDR blocks.

### Question 44
**Statement:** In Huawei Cloud, Security Group is only used for data backup.
**Answer:** False
**Explanation:** Security Groups are network security controls, not backup tools. They filter inbound and outbound traffic to ECS instances based on rules you configure. For data backup, you would use CBR (Cloud Backup and Recovery) or OBS.

### Question 45
**Statement:** SFS (Scalable File Service) is suitable for large data processing and distributed applications.
**Answer:** True
**Explanation:** SFS provides high-throughput shared file storage with NFS protocol support, making it ideal for distributed workloads like big data analytics, HPC, media processing, and container storage that require concurrent access from multiple compute nodes.

### Question 49
**Statement:** VPN creates an Internet-based encrypted communication tunnel between a VPC and an on-premises data center.
**Answer:** True
**Explanation:** Huawei Cloud VPN uses IPsec/IKE protocols to create encrypted tunnels over the public Internet, connecting your VPC to on-premises networks. This enables hybrid cloud architectures where cloud and on-premises resources communicate securely without dedicated physical connections.

### Question 54
**Statement:** Network ACLs are used to protect subnets within a VPC.
**Answer:** True
**Explanation:** Network ACLs provide subnet-level traffic filtering within a VPC. Unlike Security Groups (which protect individual instances), ACLs protect entire subnets by defining allow/deny rules for inbound and outbound traffic based on protocol, port, and IP address.

### Question 59
**Statement:** Elastic Load Balancer (ELB) only works at Layer 4 when performing load balancing.
**Answer:** False
**Explanation:** ELB supports both Layer 4 (TCP/UDP) and Layer 7 (HTTP/HTTPS). Layer 7 load balancing enables advanced features like URL-based routing, HTTP header inspection, cookie-based session persistence, and SSL termination.

### Question 62
**Statement:** Virtual Private Network (VPN) provides an encrypted communication tunnel between the on-premises data center and the VPC.
**Answer:** True
**Explanation:** Huawei Cloud VPN establishes IPsec-encrypted tunnels between your on-premises network and your VPC, enabling secure hybrid cloud connectivity. It's a cost-effective alternative to Direct Connect for workloads that don't require dedicated bandwidth.

### Question 64
**Statement:** A customer needs to use different CIDR blocks for the VPC and on-premises data center to avoid address conflicts when using Direct Connect or VPN.
**Answer:** True
**Explanation:** When connecting a VPC to an on-premises network via VPN or Direct Connect, the IP address ranges (CIDR blocks) must not overlap. Overlapping addresses would cause routing conflicts, making it impossible to correctly route traffic between the two networks.

---

## Database Services

### Question 21
**Statement:** Non-relational databases are fully compliant with ACID specifications.
**Answer:** False
**Explanation:** Non-relational (NoSQL) databases typically sacrifice strict ACID compliance in favor of scalability and performance. They often follow the BASE model (Basically Available, Soft state, Eventually consistent). This trade-off allows them to handle massive data volumes and high concurrent requests.

### Question 22
**Statement:** RDS MySQL provides a single read/write partition address for applications and does not require application reconfiguration.
**Answer:** True
**Explanation:** RDS MySQL's read/write splitting feature provides a unified proxy address. Applications connect to this single address, and the proxy automatically routes write requests to the primary instance and read requests to read replicas. No application code changes needed.

### Question 24
**Statement:** GaussDB supports inter-AZ distribution with zero data loss, thus providing high data security.
**Answer:** True
**Explanation:** GaussDB uses synchronous replication across AZs to achieve zero RPO (Recovery Point Objective). When data is written to the primary node, it's simultaneously replicated to standby nodes in other AZs before the write is confirmed, ensuring no data loss even if an entire AZ fails.

### Question 25
**Statement:** In RDS MySQL, read replicas can only be created for the primary database.
**Answer:** True
**Explanation:** Read replicas replicate data from the primary instance using MySQL's native replication mechanism. You cannot create a replica of a replica (cascading replication is not supported in RDS). Each read replica connects directly to the primary instance.

### Question 26
**Statement:** Consistency is not guaranteed in non-relational databases.
**Answer:** True
**Explanation:** Most NoSQL databases use eventual consistency by default rather than strong consistency. This means that after a write, reads may temporarily return stale data until the change propagates to all nodes. Some NoSQL databases offer tunable consistency levels, but strict consistency is not the default.

### Question 28
**Statement:** Cross-AZ HA ensures uninterrupted database operation in the event of a data center failure.
**Answer:** True
**Explanation:** Cross-AZ HA deploys primary and standby database instances in different AZs. If the primary AZ fails, the standby automatically takes over within seconds, ensuring continuous database availability. This is a key feature of RDS and GaussDB on Huawei Cloud.

### Question 29
**Statement:** Huawei's MySQL kernel (HWSQL) provides increased performance in low-concurrency scenarios.
**Answer:** False
**Explanation:** HWSQL is optimized specifically for high-concurrency scenarios, delivering up to 3x performance improvement over standard MySQL. The optimizations focus on lock contention, thread scheduling, and buffer pool management — areas that matter most under heavy concurrent load.

### Question 30
**Statement:** RDS PostgreSQL is a suitable database for geospatial application systems.
**Answer:** True
**Explanation:** PostgreSQL has built-in support for geospatial data through the PostGIS extension, which provides spatial data types, indexing, and functions. RDS for PostgreSQL on Huawei Cloud includes PostGIS support, making it ideal for GIS applications, location-based services, and mapping systems.

### Question 31
**Statement:** GaussDB supports only SQL-based applications.
**Answer:** False
**Explanation:** While GaussDB is a relational database that supports SQL, it also supports large-scale data analytics, distributed storage, and can handle both OLTP and OLAP workloads. GaussDB's distributed architecture with 1,000+ nodes and petabyte-scale storage goes well beyond simple SQL applications.

### Question 52
**Statement:** In RDS MySQL, read replicas can only be created for the primary database.
**Answer:** True
**Explanation:** Read replicas in RDS MySQL replicate directly from the primary instance. Cascading replication (replica of a replica) is not supported. A single RDS MySQL instance can have up to 10 read replicas to distribute read traffic.

### Question 63
**Statement:** An RDS for MySQL primary/standby DB instance can be deployed only in one region.
**Answer:** True
**Explanation:** RDS primary/standby instances are deployed within a single region, though they can span multiple AZs within that region for high availability. Cross-region deployment requires using DRS (Data Replication Service) for disaster recovery replication.

---

## Security and Monitoring

### Question 23
**Statement:** O&M services in Huawei Cloud only provide management of cloud servers.
**Answer:** False
**Explanation:** Huawei Cloud O&M services encompass much more than server management. They include network monitoring, database management, application performance monitoring, log analysis (LTS), resource monitoring (Cloud Eye), and operation auditing (CTS) — covering the full stack.

### Question 27
**Statement:** LTS (Log Tank Service) only provides log management in small-scale systems.
**Answer:** False
**Explanation:** LTS is designed for centralized log collection, processing, and analysis at any scale. It can handle massive log volumes from hundreds of cloud services and applications simultaneously. It supports real-time log streaming, structured queries, and integration with Cloud Eye for alerting.

### Question 32
**Statement:** Cloud Eye uses metrics to monitor the status of a resource at a specific point in time.
**Answer:** True
**Explanation:** Cloud Eye collects metrics (CPU usage, memory, disk I/O, network traffic, etc.) from cloud resources in real time. Each metric represents the state of a resource at a specific timestamp. You can view historical trends, set alarm thresholds, and trigger Auto Scaling actions based on these metrics.

### Question 33
**Statement:** In Huawei Cloud, CTS manually records operations on cloud resources.
**Answer:** False
**Explanation:** CTS (Cloud Trace Service) automatically records all API operations performed on your cloud resources — there's no manual recording involved. It captures who did what, when, and from where. These traces are essential for security auditing, compliance, and troubleshooting.

### Question 43
**Statement:** In Huawei Cloud, CTS (Cloud Trace Service) manually records operations on cloud resources.
**Answer:** False
**Explanation:** CTS automatically records operations — this is the same concept as Q33. All API calls to Huawei Cloud services are automatically logged by CTS. You can query traces from the last 7 days for free, or transfer them to OBS for long-term retention.

### Question 48
**Statement:** LTS (Log Tank Service) only provides log management in small-scale systems.
**Answer:** False
**Explanation:** LTS handles log management at any scale — from small applications to enterprise-wide deployments with thousands of servers. It provides centralized collection, real-time analysis, keyword search, and visualization dashboards.

### Question 50
**Statement:** The performance of virtual servers can be monitored with Cloud Eye in Huawei Cloud.
**Answer:** True
**Explanation:** Cloud Eye monitors ECS performance metrics including CPU utilization, memory usage, disk I/O, and network bandwidth in real time. It also supports custom metrics, alarm rules, and dashboards for comprehensive monitoring.

### Question 60
**Statement:** Cloud Eye helps in performance monitoring by monitoring resource dimensions such as ECS CPU usage.
**Answer:** True
**Explanation:** Cloud Eye monitors multiple dimensions of ECS performance: CPU utilization, memory usage, disk read/write rates, network inbound/outbound traffic, and more. These metrics help identify performance bottlenecks and trigger automated responses via Auto Scaling.

### Question 61
**Statement:** LTS (Log Tank Service) is used for centralized management of system logs.
**Answer:** True
**Explanation:** LTS provides a centralized platform for collecting, storing, searching, and analyzing logs from ECS instances, containers, and cloud services. It supports structured log queries, real-time streaming, and integration with Cloud Eye for log-based alerting.

---

## Architecture and Best Practices

### Question 3
**Statement:** The "Cross-AZ Active-Active" architecture is used only for data backup.
**Answer:** False
**Explanation:** Cross-AZ Active-Active architecture is primarily used for high availability, not just backup. Both AZs actively serve traffic simultaneously. If one AZ fails, the other continues serving all requests without interruption. Backup is a side benefit, not the primary purpose.

### Question 34
**Statement:** The Cross-AZ Active-Active architecture is used only for data backup.
**Answer:** False
**Explanation:** Same as Q3 — this architecture provides high availability and uninterrupted service by running active workloads in multiple AZs simultaneously. It ensures zero downtime during AZ failures, which is fundamentally different from backup (which is about data recovery, not service continuity).

### Question 51
**Statement:** GaussDB supports high data security by ensuring zero data loss between intra-city AZs.
**Answer:** True
**Explanation:** GaussDB's synchronous replication between AZs within the same city ensures zero RPO. Every write is confirmed only after it's replicated to the standby AZ, guaranteeing that no committed data is lost even during a complete AZ failure.

### Question 67
**Statement:** In addition to saving costs and maintaining the desired performance, elastic design improves reliability.
**Answer:** True
**Explanation:** Elastic design (using Auto Scaling + ELB) improves reliability by automatically replacing unhealthy instances, distributing traffic across multiple servers, and scaling across AZs. If one instance or AZ fails, the system automatically compensates — this is reliability through redundancy.

---

## Acronyms Reference

| Acronym | Full Name |
|---------|-----------|
| AZ | Availability Zone |
| ECS | Elastic Cloud Server |
| BMS | Bare Metal Server |
| DeH | Dedicated Host |
| EVS | Elastic Volume Service |
| OBS | Object Storage Service |
| SFS | Scalable File Service |
| VPC | Virtual Private Cloud |
| ELB | Elastic Load Balance |
| EIP | Elastic IP |
| VPN | Virtual Private Network |
| ACL | Access Control List |
| RDS | Relational Database Service |
| DRS | Data Replication Service |
| DAS | Data Admin Service |
| IAM | Identity and Access Management |
| CTS | Cloud Trace Service |
| LTS | Log Tank Service |
| AS | Auto Scaling |
| DR | Disaster Recovery |
| HWSQL | Huawei MySQL Kernel |
| AOS | Application Orchestration Service |
| CBR | Cloud Backup and Recovery |
