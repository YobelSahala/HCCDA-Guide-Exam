# HCCDA Complete Study Guide

> All 8 sections — Key Concepts, Exam Questions, and Practice Questions.

---

## Section 1: Diving into Huawei Cloud

### Key Concepts

#### Cloud Computing Fundamentals

**Definition:** Cloud computing delivers IT resources (compute, storage, networking, databases, AI) as on-demand services over the Internet via APIs. Users pay only for what they use.

**Five key characteristics:**
1. On-demand self-service — provision resources without human interaction with the provider
2. Broad network access — available over the network via standard mechanisms
3. Resource pooling — resources shared across multiple consumers, dynamically assigned
4. Rapid elasticity — scale up or down instantly with demand
5. Measured service — usage monitored, controlled, and reported

**Six core values:**

| Value | Description |
|---|---|
| Less investment in fixed assets | Convert CapEx to OpEx — no hardware purchase needed |
| Abundant resources | Access vast pools of compute, storage, and networking |
| Quick resource acquisition | Provision in minutes, not weeks |
| New O&M methods | Provider handles infrastructure maintenance and patching |
| No guessing capacity | Scale based on actual demand — no over/under-provisioning |
| Operations across geographies | Deploy globally with a few clicks |

---

#### Traditional IT vs. Cloud

**Problems with traditional IT:**
- Slow service rollout — hardware procurement + deployment takes weeks/months
- Low resource utilization — each app needs dedicated hardware (high TCO)
- Complex scaling — budget approvals and procurement cycles delay expansion
- Challenging O&M — geographically dispersed infrastructure is hard to maintain

**IT architecture evolution:**

| Stage | Architecture | Description |
|---|---|---|
| Stage 1 | Traditional IT | Each app on its own OS and dedicated physical hardware — siloed |
| Stage 2 | Virtualization | Hypervisor layer; multiple VMs share physical hardware |
| Stage 3 | Cloud-based IT | Cloud OS manages all resources; automated provisioning and scaling |

---

#### Cloud Deployment Models

| Model | Owner | Shared? | Best For |
|---|---|---|---|
| Private cloud | Single organization | No | Maximum control, security, compliance |
| Public cloud | Third-party provider (e.g., Huawei Cloud) | Yes (multi-tenant) | Scalability, cost efficiency, pay-as-you-go |
| Hybrid cloud | Combination | Partial | Sensitive workloads on private + scalable workloads on public |
| Community cloud | Group of organizations | Among members | Shared compliance/security requirements |

---

#### Cloud Service Models

| Model | Full Name | Provider Manages | Consumer Manages | Examples |
|---|---|---|---|---|
| IaaS | Infrastructure as a Service | Hardware, virtualization, networking, storage | OS, middleware, runtime, apps | ECS, AWS EC2 |
| PaaS | Platform as a Service | Everything in IaaS + OS, middleware, runtime | Apps and data | GaussDB, Cloud Foundry |
| SaaS | Software as a Service | Everything — full app stack | Just uses the app | Email, CRM, office suites |

---

#### Huawei Cloud Infrastructure

**Global footprint (as of 2025):**
- 34 Regions
- 101 Availability Zones
- 170+ countries and regions served
- 2,800+ CDN Points of Presence

**Region vs. AZ:**

| Concept | Description |
|---|---|
| Region | Geographic area (e.g., CN East-Shanghai1, `cn-east-3`); physically separated; independent network and power; no spillover between regions |
| Availability Zone (AZ) | One or more data centers within a region (e.g., `cn-east-3a`); independent power, cooling, networking; low-latency private network between AZs in same region |

Key design principles:
- Each region contains 1 to n data centers (all active, no standby)
- Long distance between regions ensures disaster isolation
- AZs within a region communicate over private LAN-level network

**Distributed infrastructure layers:**

| Layer | Component | Purpose |
|---|---|---|
| Central Region | Core cloud regions | Full cloud services for core/hotspot areas |
| Distributed Cloud | Intelligent EdgeCloud (IEC) | Edge locations for all-scenario coverage |
| On-premises | Dedicated Region, IES | Cloud in on-premises data centers |
| Edge Devices | Intelligent EdgeFabric (IEF) | Manages sensors, robots, cameras, drones, smartphones |

---

#### Huawei Cloud Service Portfolio

**Traditional component → Huawei Cloud service mapping:**

| Traditional Component | Huawei Cloud Service | Abbreviation |
|---|---|---|
| Servers / Workstations | Elastic Cloud Server | ECS |
| Image management | Image Management Service | IMS |
| File servers / Storage arrays | SFS / EVS | SFS / EVS |
| Database servers | Relational Database Service | RDS |
| Switches / Routers | Virtual Private Cloud | VPC |
| Load balancers | Elastic Load Balance | ELB |
| Firewalls | Security Group | — |
| User access control | Identity and Access Management | IAM |

---

#### Huawei Cloud Ecosystem

**Three pillars:**
1. Marketplace (KooGallery) — diverse business models, B2B/B2D one-stop services
2. Developers — world-class development platform, learning resources, certification
3. Partners — guided transformation, training, commercial incentives

**Developer certification levels:**
1. Associate — foundational cloud knowledge
2. Professional — specialized cloud skills
3. Expert — deep expertise in cloud architecture

**KooGallery delivery methods:** License, SaaS, API, AI asset, Data asset, Container, Image, Professional service, and more (11 total).

**Partner types:** System Integrator (SI), Software Partner, Service Partner, Device Partner, Learning Partner, Distributor.

---

### Exam Questions

#### True/False Questions

**TF-1-1**
**Statement:** In cloud computing, "Disaster Recovery (DR)" strategy can only be implemented in local data centers.
**Answer:** False
**Explanation:** DR strategies are specifically designed to be implemented across geographically dispersed data centers. Cross-region DR protects against regional disasters — if DR were only local, a single event could destroy both primary and backup systems.

**TF-1-2**
**Statement:** If an availability zone (AZ) is paralyzed by a fault, the other AZ in the same region will not be affected.
**Answer:** True
**Explanation:** AZs have independent power, cooling, and networking. A fault in one AZ is isolated and does not propagate to others. This is why deploying across multiple AZs is a best practice for high availability.

**TF-1-3**
**Statement:** In Huawei Cloud, an availability zone (AZ) shares the same power source with other zones in the region.
**Answer:** False
**Explanation:** Each AZ has its own independent power supply, cooling, and network infrastructure. This physical isolation ensures a power outage in one AZ does not cascade to others.

**TF-1-4**
**Statement:** The number of availability zones (AZs) in a region can vary from 1 to 6.
**Answer:** True
**Explanation:** Huawei Cloud regions contain varying numbers of AZs. Smaller or newer regions may have just 1 AZ; major regions like Beijing or Shanghai can have up to 6 AZs.

---

#### Choice Questions

**MA-1-1 (Multi-Answer)**
**Question:** Which statements about the benefits of cloud computing are FALSE?
- A. There is no need to worry about security attacks.
- B. You can provide services in different geographical locations.
- C. Abundant resources are available for users.
- D. You can quickly obtain resources simply by making a phone call.

**Answer:** A, D
**Explanation:** Cloud computing does NOT eliminate security threats (A) — you still need security groups, WAF, Anti-DDoS, etc. Resources are provisioned through the console, APIs, or CLI — not by phone call (D). Options B and C are true benefits.

**MA-1-2 (Multi-Answer)**
**Question:** What are the deployment models of cloud computing?
- A. Public cloud
- B. Private cloud
- C. Hybrid cloud
- D. Community/Industry cloud

**Answer:** A, B, C, D
**Explanation:** All four are recognized cloud deployment models. Public (multi-tenant, provider-managed), Private (single-org, exclusive), Hybrid (combination), and Community (shared among organizations with common concerns) are all valid models.

---

### Practice Questions

**PQ-1**
**Question:** A company's legal team requires that all customer data remain within the country's borders. Which factor should be the FIRST consideration when selecting a Huawei Cloud region?
- A. Pricing differences between regions
- B. Proximity to end users for low latency
- C. Regulatory compliance requirements
- D. Availability of specific cloud services in the region

**Answer:** C — Regulatory compliance requirements
**Explanation:** Compliance is always the first consideration when selecting a region. Some industries and governments mandate that data remain within specific geographic boundaries. Latency (B), service availability (D), and cost (A) are important but secondary to legal requirements.

---

**PQ-2**
**Question:** Which cloud service model gives the consumer the most control over the infrastructure?
- A. SaaS
- B. PaaS
- C. IaaS
- D. All models give equal control

**Answer:** C — IaaS
**Explanation:** With IaaS, the consumer manages the OS, middleware, runtime, and applications — the most control of any service model. PaaS abstracts the OS and runtime. SaaS abstracts everything — the consumer only uses the application.

---

**PQ-3**
**Question:** A startup wants to launch a new web service quickly without purchasing hardware. They need flexibility to scale up or down based on traffic. Which cloud deployment model and service model best fits?
- A. Private cloud + IaaS
- B. Public cloud + IaaS
- C. Private cloud + SaaS
- D. Hybrid cloud + PaaS

**Answer:** B — Public cloud + IaaS
**Explanation:** Public cloud provides immediate access to resources without hardware investment, with pay-per-use pricing. IaaS gives the startup control over their OS and application stack while the provider manages the underlying infrastructure. This combination maximizes flexibility and minimizes upfront cost.

---

**PQ-4**
**Question:** What is the key difference between a Region and an Availability Zone on Huawei Cloud?
- A. Regions are smaller than AZs
- B. A Region is a geographic area containing multiple AZs; each AZ has independent power and cooling
- C. AZs span multiple countries; Regions are within a single data center
- D. Regions and AZs are the same concept with different names

**Answer:** B
**Explanation:** A Region is a geographic area (e.g., CN East-Shanghai) containing multiple AZs. Each AZ consists of one or more physical data centers with independent power, cooling, and networking. AZs within a region communicate over a low-latency private network, enabling HA architectures.

---

**PQ-5**
**Question:** Which of the following correctly describes the IaaS responsibility model?
- A. The provider manages everything including the application
- B. The consumer manages everything including physical hardware
- C. The provider manages hardware, virtualization, networking, and storage; the consumer manages OS, middleware, runtime, and applications
- D. The provider manages the OS; the consumer manages the hardware

**Answer:** C
**Explanation:** In IaaS, the provider handles the physical infrastructure layer (hardware, virtualization, networking, storage). The consumer retains responsibility for everything above that — OS patching, middleware configuration, runtime, and application deployment.

---

**PQ-6**
**Question:** Which of the following is NOT a characteristic of cloud computing?
- A. On-demand self-service
- B. Rapid elasticity
- C. Fixed monthly capacity regardless of usage
- D. Measured service

**Answer:** C — Fixed monthly capacity regardless of usage
**Explanation:** Cloud computing is defined by dynamic resource allocation and measured service — you pay for what you use, not a fixed capacity. The five NIST characteristics are: on-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service. Fixed capacity is a characteristic of traditional IT, not cloud computing.

---

**PQ-7**
**Question:** A company runs sensitive financial workloads that must stay on-premises due to regulations, but also needs to burst to the cloud during peak periods. Which deployment model is most appropriate?
- A. Public cloud only
- B. Private cloud only
- C. Hybrid cloud
- D. Community cloud

**Answer:** C — Hybrid cloud
**Explanation:** Hybrid cloud combines private and public clouds. Sensitive workloads stay on the private cloud (on-premises) to meet regulatory requirements, while the public cloud handles burst capacity during peak periods. This provides both compliance and scalability.

---

**PQ-8**
**Question:** What does Huawei Cloud's Intelligent EdgeFabric (IEF) manage?
- A. Core cloud regions and data centers
- B. On-premises dedicated regions
- C. Edge devices such as sensors, robots, cameras, drones, and smartphones
- D. CDN points of presence

**Answer:** C
**Explanation:** IEF (Intelligent EdgeFabric) manages edge devices at the device layer — sensors, OT devices, robots, cameras, drones, smartphones, and VR devices. IEC (Intelligent EdgeCloud) handles edge locations. Dedicated Region and IES handle on-premises deployments.

---

**PQ-9**
**Question:** Which of the following is a TRUE statement about Huawei Cloud AZs?
- A. All AZs in a region share the same power supply for cost efficiency
- B. AZs in the same region communicate over the public Internet
- C. Each AZ has independent power, cooling, and networking; AZs in the same region communicate over a private low-latency network
- D. A region can only have one AZ

**Answer:** C
**Explanation:** AZs have independent infrastructure (power, cooling, networking) to ensure fault isolation. Within a region, AZs communicate over a private network with LAN-level latency, enabling synchronous replication and HA architectures. Regions can have 1 to 6 AZs.

---

**PQ-10**
**Question:** Which Huawei Cloud developer certification level is designed for deep expertise in cloud architecture and solutions?
- A. Associate
- B. Professional
- C. Expert
- D. Master

**Answer:** C — Expert
**Explanation:** Huawei Cloud Developer Certification has three levels: Associate (foundational), Professional (specialized skills), and Expert (deep expertise in cloud architecture and solutions). There is no "Master" level.

---

## Section 2: Compute Services

---

## Key Concepts

### Compute Services Overview

| Service | Description |
|---|---|
| ECS (Elastic Cloud Server) | Virtual machines on shared infrastructure; flexible scaling |
| BMS (Bare Metal Server) | Dedicated physical server; no virtualization layer |
| DeH (Dedicated Host) | Dedicated physical host with virtualization; single-tenant |
| CCE (Cloud Container Engine) | Managed Kubernetes for containerized workloads |
| CCI (Cloud Container Instance) | Serverless containers; no cluster management |
| FunctionGraph | Event-driven serverless compute |

---

### ECS — Elastic Cloud Server

An ECS is a virtual server that delivers scalable, on-demand compute resources.

**Key capabilities:**
- Use like a physical server with full admin permissions
- Huawei Cloud manages the underlying infrastructure
- Adjust vCPUs, memory, and bandwidth elastically
- Pay only for resources used
- Treat as disposable — create, clone, or terminate as needed

#### ECS Billing Modes

| Mode | Payment | Discount | Best For |
|---|---|---|---|
| Pay-per-use | On-demand, billed by hour/second | None | Elastic/temporary workloads, dev/test, unpredictable traffic |
| Yearly/Monthly | Prepaid subscription | Up to 50%+ for multi-year | Long-term, stable, predictable workloads |
| Reserved Instances | Long-term commitment | Stable discounts, no resource lock-in | Long-term use with discount flexibility |
| Spot Pricing | Dynamic demand-based | Up to 90% off | Fault-tolerant architectures; instances may be reclaimed |

> Exam trap: Yearly/Monthly saves money ONLY if you actually use the resources for the committed period. If workload is temporary, pay-per-use may be cheaper overall.

#### Region Selection Factors (in priority order)

1. Compliance — regulatory requirements for data residency
2. User experience — select region closest to end users (lowest latency)
3. Feature availability — not all services available in every region
4. Cost — pricing varies by region

#### Instance Type Naming Convention

Example: **c6.8xlarge.4**

| Position | Meaning | Example |
|---|---|---|
| Family letter | Workload category | `c` = General Computing-plus |
| Generation | Hardware generation | `6` = 6th gen |
| Size | Relative instance size | `8xlarge` |
| Memory ratio | GiB memory per vCPU | `4` = 4 GiB/vCPU |

**Common instance families:**

| Prefix | Category | Use Cases |
|---|---|---|
| s | General-purpose | Web servers, dev/test, small databases |
| c | General Computing-plus | High-traffic web apps, gaming, enterprise apps |
| m | Memory-optimized | In-memory DBs (Redis, SAP HANA), big data |
| d | Disk-intensive | Hadoop, MapReduce, distributed file systems |
| i | Ultra-high I/O | NoSQL (Cassandra, MongoDB), OLTP |
| g | GPU (Graphics) | Rendering, video transcoding |
| p | GPU (AI/HPC) | Deep learning training and inference |
| h | High-Performance Computing | Fluid dynamics, weather modeling |

#### ECS Lifecycle States

```
Purchase → Creating → Starting → Running → Stopping → Stopped → Deleting → Deleted
```

| State | Type | Description |
|---|---|---|
| Running | Stable (working) | ECS is operational |
| Stopped | Stable (non-working) | Powered off; no compute charges in pay-per-use |
| Creating/Starting/Stopping/Restarting/Deleting | Transition | In-progress operations |

- From **Running**: Stop, Restart, Delete
- From **Stopped**: Start, Delete

---

### DeH — Dedicated Host

A physical server fully dedicated to a single tenant, with a virtualization layer on top.

| Aspect | Standard ECS (Multi-tenant) | DeH (Single-tenant) |
|---|---|---|
| Physical resources | Shared with other tenants | Exclusively yours |
| VM placement | Automatic by Huawei Cloud | You control ECS distribution |
| Isolation | Logical (hypervisor-level) | Physical (dedicated hardware) |

**Use cases:** compliance requirements, BYOL (Bring Your Own License), eliminating "noisy neighbor" effects.

> DeH is NOT a low-cost option — it's a premium service for compliance and license optimization.

---

### BMS — Bare Metal Server

A dedicated physical server with NO virtualization layer.

- Direct hardware access — zero hypervisor overhead
- Maximum performance and lowest latency
- Same cloud networking (VPC, security groups) as ECS
- Best for: Oracle RAC, SAP HANA, HPC, big data, DPDK/SR-IOV workloads

**Key distinction:**
- DeH = dedicated physical host + virtualization (you run ECS VMs on it)
- BMS = dedicated physical server + no virtualization (workload runs directly on hardware)

---

### ECS vs. DeH vs. BMS Comparison

| Feature | ECS | DeH | BMS |
|---|---|---|---|
| Type | Virtual machine | VMs on dedicated hardware | Physical server |
| Tenancy | Multi-tenant | Single-tenant | Single-tenant |
| Virtualization | Yes | Yes | None |
| Performance | Good (minor overhead) | Good (no noisy neighbors) | Maximum (zero overhead) |
| BYOL support | Limited | Yes | Yes |
| Best for | General apps, dev/test | Compliance, BYOL | HPC, databases, latency-critical |
| Cost model | Pay for VMs | Pay for entire host | Pay for entire server |

---

### IMS — Image Management Service

An image is a template of an ECS environment containing a complete OS installation.

**Image types:**

| Type | Provider | Cost | Use Case |
|---|---|---|---|
| Public | Huawei Cloud | Free (ECS charges apply) | Standard OS base for customization |
| KooGallery | Third-party ISVs | May include license fees | Pre-configured app stacks (WordPress, LAMP, etc.) |
| Private | You (from your ECS) | Free | Batch deployment of identical environments |
| Shared | Another Huawei Cloud user | Free | Cross-account collaboration |

> Exam note: Public images, Private images, and Shared images are valid Huawei Cloud image types. "User data center images" is NOT a valid type — though you can import on-premises images as private images.

---

## Exam Questions

### True/False Questions

**TF-1.** Bare Metal Server (BMS) is a completely virtual server and does not have access to physical resources.
**Answer:** False
**Explanation:** BMS is the exact opposite — it's a dedicated physical server with no virtualization layer. You get direct access to all physical hardware resources (CPU, memory, storage, network). BMS is ideal for workloads that cannot tolerate virtualization overhead.

---

**TF-2.** Auto Scaling can only be started manually; automatic scaling cannot be done.
**Answer:** False
**Explanation:** Auto Scaling supports alarm-based policies (triggered by CPU/memory thresholds via Cloud Eye), scheduled policies (at specific times), and periodic policies. The entire point of AS is to automatically add or remove ECS instances without manual intervention.

---

**TF-3.** There is no cost difference between ECS and BMS.
**Answer:** False
**Explanation:** BMS is generally more expensive than ECS because it provides dedicated physical hardware with no resource sharing. ECS uses virtualization to share physical resources among multiple tenants, making it more cost-effective.

---

**TF-4.** Bare Metal Server (BMS) provides full physical hardware control.
**Answer:** True
**Explanation:** BMS gives you complete control over the physical server — there's no hypervisor between your OS and the hardware. You can install any OS, configure BIOS settings, and access hardware features directly.

---

**TF-5.** Auto Scaling can only be triggered manually.
**Answer:** False
**Explanation:** Auto Scaling supports automatic triggers based on Cloud Eye alarm rules (e.g., CPU > 80%), scheduled triggers (e.g., scale out every weekday at 9 AM), and manual triggers.

---

**TF-6.** FunctionGraph supports serverless architecture.
**Answer:** True
**Explanation:** FunctionGraph is Huawei Cloud's FaaS offering. It supports event-driven, serverless execution with automatic scaling, pay-per-invocation billing, and multiple runtimes including Node.js, Python, Java, and Go.

---

**TF-7.** It supports Dedicated Host (DeH) virtualization in Huawei Cloud.
**Answer:** True
**Explanation:** DeH provides a dedicated physical server with a virtualization layer, allowing you to create and manage multiple ECS instances on hardware that is exclusively yours. Useful for BYOL scenarios and compliance requirements.

---

**TF-8.** FunctionGraph in Huawei Cloud is suitable for operations that require physical hardware.
**Answer:** False
**Explanation:** FunctionGraph is a serverless service — you have zero access to or control over the underlying hardware. For workloads requiring physical hardware, use BMS instead.

---

**TF-9.** Elastic Cloud Server (ECS) enables flexible configurations on virtual servers.
**Answer:** True
**Explanation:** ECS allows you to choose and change instance types, adjust vCPU/memory ratios, attach/detach EVS disks, and modify network configurations. You can also resize the instance type after creation.

---

**TF-10.** Dedicated Host (DeH) should only be preferred when low-cost server solutions are required.
**Answer:** False
**Explanation:** DeH is a premium service, not a low-cost option. It's preferred for compliance, BYOL, or physical isolation needs. For cost savings, standard ECS is the better choice.

---

**TF-11.** You can purchase yearly/monthly ECSs to save money. If this billing mode is not suitable for your business requirements, the total costs may be even higher.
**Answer:** True
**Explanation:** Yearly/monthly billing offers discounts only if you use the resources for the committed period. If your workload is temporary or unpredictable, you may end up paying for idle resources, making pay-per-use cheaper overall.

---

**TF-12.** You can deploy both containerized applications and server-based applications using Application Orchestration Service (AOS).
**Answer:** True
**Explanation:** AOS is a resource orchestration service that uses templates to automate deployment of cloud resources. It supports both traditional server-based applications on ECS and containerized applications on CCE.

---

### Single-Choice Questions

**SC-1.** What is the main advantage of BMS?
**Answer:** A) Full physical hardware control
**Explanation:** BMS provides dedicated physical servers with no virtualization layer — you get direct access to CPU, memory, and I/O. It's not cheaper (B), not faster for backup (C), and is physical not virtual (D).

---

**SC-2.** When should you prefer BMS over DeH?
**Answer:** B) When direct access to physical resources is required
**Explanation:** Choose BMS when you need raw physical hardware access without any virtualization layer. DeH provides virtualization on dedicated hardware, while BMS provides bare metal access.

---

**SC-3.** What is the primary use case for FunctionGraph?
**Answer:** B) Applications that require serverless architecture
**Explanation:** FunctionGraph is for serverless, event-driven workloads. It doesn't provide physical server control, isn't for storage-only workloads, and isn't for GPU tasks.

---

**SC-4.** What is the fundamental difference between ECS and BMS?
**Answer:** A) ECS offers virtual servers; BMS offers physical servers
**Explanation:** ECS = virtualized, multi-tenant, flexible. BMS = physical, single-tenant, raw performance.

---

**SC-5.** What is the difference between DeH and BMS?
**Answer:** C) DeH provides machines that can be virtualized; BMS offers fully physical servers
**Explanation:** DeH includes a hypervisor for running multiple VMs on dedicated hardware. BMS has no virtualization layer — you get the raw physical server.

---

**SC-6.** What triggers Auto Scaling automatically?
**Answer:** B) Sudden increases in CPU, memory, and network traffic usage
**Explanation:** Auto Scaling monitors multiple resource metrics via Cloud Eye. Alarm-based policies trigger automatically when thresholds are crossed.

---

### Quiz from Source Material

**Quiz.** Which of the following statements about a c6.2xlarge.4 ECS is false?
- A. This is a general computing-plus ECS, suitable for high-strength and high-stability computing.
- B. The specifications, performance, and price are about half of those of a c6.4xlarge.4 ECS.
- C. This ECS has two vCPUs.
- D. There is 4 GiB of memory for each vCPU.

**Answer:** C is false.
**Explanation:** "2xlarge" does not mean 2 vCPUs. In Huawei Cloud's naming convention, "2xlarge" is a size multiplier — it typically corresponds to 8 vCPUs. The memory ratio of 4 means 4 GiB per vCPU, so this instance has 8 vCPUs and 32 GiB of memory.

---

## Practice Questions

**P1.** A startup needs to run a web application for 3 months during a product launch. Which ECS billing mode is most appropriate?
- A. Yearly/Monthly
- B. Reserved Instances
- C. Pay-per-use
- D. Spot Pricing

**Answer:** C — Pay-per-use
**Explanation:** The workload is temporary (3 months) and the duration is known. Pay-per-use avoids committing to a longer subscription. Yearly/Monthly would waste money after the 3-month period. Spot Pricing risks instance reclamation for a production workload.

---

**P2.** A financial services company needs to run Oracle RAC on Huawei Cloud. The application requires direct hardware access and cannot tolerate any virtualization overhead. Which service should they use?
- A. ECS
- B. DeH
- C. BMS
- D. CCI

**Answer:** C — BMS
**Explanation:** BMS provides a dedicated physical server with no virtualization layer — exactly what Oracle RAC requires. ECS and DeH both use virtualization. CCI is serverless containers.

---

**P3.** A developer wants to deploy multiple ECS instances with identical configurations quickly. Which IMS image type should they create first?
- A. Public image
- B. KooGallery image
- C. Private image
- D. Shared image

**Answer:** C — Private image
**Explanation:** Create a private image from a configured ECS, then use it to launch multiple identical instances. Public images are standard OS images without custom configurations. KooGallery images are from third-party vendors.

---

**P4.** Which of the following is a valid reason to choose DeH over standard ECS?
- A. DeH is cheaper than ECS
- B. DeH provides better internet connectivity
- C. DeH meets compliance requirements for exclusive physical hardware use
- D. DeH supports more instance types than ECS

**Answer:** C — DeH meets compliance requirements for exclusive physical hardware use
**Explanation:** DeH is chosen for compliance (exclusive hardware), BYOL (license tied to physical cores/sockets), and eliminating noisy neighbor effects. It is more expensive than ECS, not cheaper.

---

**P5.** An ECS instance type is named m6.4xlarge.8. What does the "8" at the end indicate?
- A. The instance has 8 vCPUs
- B. There are 8 GiB of memory per vCPU
- C. The instance is 8th generation hardware
- D. The instance supports 8 attached disks

**Answer:** B — There are 8 GiB of memory per vCPU
**Explanation:** In Huawei Cloud's naming convention, the last number is the memory-to-vCPU ratio in GiB. "m" indicates memory-optimized, "6" is the generation, "4xlarge" is the size, and "8" means 8 GiB of memory per vCPU.

---

**P6.** A company has a stable, predictable workload running 24/7 for the next 2 years. Which billing mode offers the best cost savings?
- A. Pay-per-use
- B. Spot Pricing
- C. Yearly/Monthly
- D. Reserved Instances

**Answer:** C — Yearly/Monthly
**Explanation:** For stable, long-term workloads, Yearly/Monthly offers the deepest discounts (up to 50%+ for multi-year). Spot Pricing risks instance reclamation. Pay-per-use has no discount. Reserved Instances also offer discounts but Yearly/Monthly is typically the most straightforward for predictable workloads.

---

**P7.** Which ECS instance family is best suited for deep learning training workloads?
- A. s (General-purpose)
- B. m (Memory-optimized)
- C. p (GPU-accelerated AI/HPC)
- D. d (Disk-intensive)

**Answer:** C — p (GPU-accelerated AI/HPC)
**Explanation:** The "p" family provides GPU acceleration specifically for deep learning training and inference, and scientific computing. The "g" family is for graphics rendering. "m" is for memory-intensive workloads. "s" is for general-purpose workloads.

---

**P8.** What happens to an ECS in "Stopped" state under pay-per-use billing?
- A. Full charges continue as normal
- B. No compute charges, but storage charges still apply
- C. All charges stop completely
- D. The ECS is automatically deleted after 24 hours

**Answer:** B — No compute charges, but storage charges still apply
**Explanation:** In pay-per-use mode, a stopped ECS does not incur compute (vCPU/memory) charges. However, attached EVS disks and EIPs continue to be billed since they are still allocated resources.

---

**P9.** A team in Singapore needs to deploy an application for users in Southeast Asia. Which factor should be the PRIMARY consideration when selecting a region?
- A. Cost — choose the cheapest region
- B. User experience — choose the region closest to end users
- C. Feature availability — choose the region with the most services
- D. Compliance — always check regulatory requirements first

**Answer:** D — Compliance — always check regulatory requirements first
**Explanation:** Compliance is always the first priority in region selection. Some industries and governments require data to remain within specific geographic boundaries. After confirming compliance requirements are met, then optimize for user experience (latency), feature availability, and cost.

---

**P10.** Which image type requires the ECS to be stopped before creation, and makes the creator responsible for image security?
- A. Public image
- B. KooGallery image
- C. Private image
- D. Shared image

**Answer:** C — Private image
**Explanation:** Private images are created from your own ECS instances. The ECS should be stopped when creating the image to ensure data consistency. You are responsible for the security of your private images. Public and KooGallery images are tested and maintained by Huawei Cloud or ISVs.

---

## Section 3: Storage Services

---

## Key Concepts

### Storage Services Overview

Huawei Cloud provides four core storage services:

| Service | Full Name | Description |
|---|---|---|
| OBS | Object Storage Service | Fully managed, unlimited object storage accessible over the Internet |
| EVS | Elastic Volume Service | Block storage providing virtual disks to ECS/BMS instances |
| SFS | Scalable File Service | Shared file storage accessible via NFS/CIFS protocols |
| DSS | Dedicated Distributed Storage Service | Dedicated, physically isolated storage for exclusive use |

---

### Object Storage Service (OBS)

Key highlights:
- Unlimited storage capacity; single object up to 48 TB
- 99.9999999999% durability (12 nines)
- Pay-per-use billing (storage capacity + API calls + traffic)
- Inbound traffic and same-region traffic are free
- Accessible via: OBS Console, OBS Browser+, obsutil CLI, REST APIs, SDKs

#### OBS Key Concepts

- A **bucket** is the top-level management unit. Objects are stored inside buckets.
- An **object** consists of data + metadata, uniquely identified by its name within a bucket.
- Object URL format: `http://<bucket>.obs.<region>.myhuaweicloud.com/<object-name>`

#### OBS Permission Settings

| Mechanism | Scope | Use Case |
|---|---|---|
| ACL (Access Control List) | Bucket or object level | Grant read/write to specific users |
| Bucket Policy | Resource-based, fine-grained | Different permissions per user per resource |

#### OBS Versioning

- Each update creates a new version; previous versions are preserved.
- Deletion inserts a delete marker — data is not permanently removed.
- Enables recovery from accidental deletions and overwrites.

#### OBS Storage Classes

| Class | Price | Access Pattern | Restore Required | Best For |
|---|---|---|---|---|
| Standard | Highest | Frequent, unrestricted | No | Active data, streaming, analytics |
| Infrequent Access | Moderate | Less than once/month | No | Data needing quick retrieval but rarely accessed |
| Archive | Lowest | Rarely accessed | Yes | Long-term archival, compliance, financial records |

Lifecycle rules automatically transition objects between classes based on age or access patterns.

#### OBS Use Cases
- Data storage and backup
- Static website hosting
- Data distribution / CDN origin
- Core storage for data lakes and big data analytics

OBS is NOT optimized for small data — it's designed for massive-scale storage.

---

### Elastic Volume Service (EVS)

Key highlights:
- Block storage — must be attached to ECS or BMS to be used (cannot work standalone)
- 99.9999999% durability (9 nines) via three-copy redundancy within a single AZ
- Single disk up to 32 TB
- Capacity can be INCREASED but NEVER decreased
- Billing: based on allocated capacity (not actual usage)

#### EVS Data Protection

| Mechanism | Purpose | Scope |
|---|---|---|
| Three-copy redundancy | Protects against hardware disk failure | Within a single AZ only |
| Backups | Protects against viruses, accidental deletion, software faults | Cross-AZ (stored in OBS) |
| Snapshots | Point-in-time recovery from misoperations or attacks | Same AZ |

Note: Three-copy redundancy does NOT help recover from accidental deletion — all three copies reflect the same deletion. Use backups or snapshots for that.

#### EVS Disk Lifecycle

Create → Attach to ECS/BMS → Partition & Format → Use → Snapshot → Detach → Delete

#### EVS Use Cases
- System disks (OS and boot volumes)
- High-IOPS databases
- Persistent application storage
- Sensitive data (EVS encryption via KMS)

#### ECS Local Disks (vs EVS)

| Aspect | EVS | Local Disk |
|---|---|---|
| Latency | Sub-millisecond | Super-low (lower than EVS) |
| Persistence | Persistent | Data lost if ECS stops/crashes |
| Cost | Billed separately | Included in instance price |
| Best for | Databases, OS disks | Temporary caches, app-level replicated data |

---

### Scalable File Service (SFS)

Key highlights:
- Shared file storage — multiple ECS instances access the same file system simultaneously
- NFS protocol (full support) and CIFS (partial support)
- 99.99999999% durability (10 nines)
- Elastic capacity scaling; linear performance scaling

#### SFS Network Access

- ECSs must be in the same VPC as the SFS file system to access it directly.
- Cross-VPC access: use VPC Peering or VPN.
- On-premises access: use VPN or Direct Connect.

SFS is NOT suitable for single-server use — its key value is concurrent shared access.

---

### Storage Comparison Table

| Feature | EVS | Local Disk | OBS | SFS |
|---|---|---|---|---|
| Storage Model | Block (virtual disk) | Block (local host) | Object (API access) | File (NFS/CIFS mount) |
| Durability | 9 nines (single AZ) | No HA | 12 nines (multi-AZ) | 10 nines (multi-AZ) |
| Max Size | 32 TB/disk | Instance-dependent | 48 TB/object, unlimited total | Unlimited |
| Internet Access | No (needs server) | No (needs server) | Yes | No (needs VPC) |
| Multi-server Access | No (single server) | No | Yes (via API) | Yes (concurrent) |
| Best For | OS disks, databases | Temp caches | Big data, backup, distribution | HPC, media, file sharing |

---

## Exam Questions

### True/False Questions

**TF-1**
**Statement:** EVS disks can be used alone without being connected to servers.
**Answer:** False
**Explanation:** EVS is block storage — disks must be attached to an ECS or BMS to be accessed. Think of it like a physical hard drive that needs a computer to read/write data.

---

**TF-2**
**Statement:** EVS disks can be increased in capacity, but not decreased in capacity.
**Answer:** True
**Explanation:** EVS supports online capacity expansion without downtime. Capacity reduction is not supported because shrinking a disk risks data loss if existing data exceeds the new size.

---

**TF-3**
**Statement:** OBS is optimized for downloading and sharing data.
**Answer:** True
**Explanation:** OBS supports public URLs, CDN integration, and cross-region replication — all designed for data distribution and sharing at scale.

---

**TF-4**
**Statement:** SFS provides simultaneous file access to multiple users.
**Answer:** True
**Explanation:** SFS uses NFS/CIFS protocols to allow multiple ECS instances to mount and access the same file system concurrently — this is its primary differentiator from EVS.

---

**TF-5**
**Statement:** EVS disks offer data protection features such as encryption and snapshot creation.
**Answer:** True
**Explanation:** EVS supports AES-256 encryption (via KMS) for data at rest and snapshot creation for point-in-time backups.

---

**TF-6**
**Statement:** OBS is generally suitable for small data storage needs.
**Answer:** False
**Explanation:** OBS is optimized for large-scale data — unlimited capacity, objects up to 48 TB, 12-nines durability. Its strengths are designed for massive data volumes, not small-scale use.

---

**TF-7**
**Statement:** SFS can only be used by a single server.
**Answer:** False
**Explanation:** SFS is specifically designed as a shared file system. Multiple ECS instances within the same VPC can mount and access the same SFS file system concurrently.

---

**TF-8**
**Statement:** OBS service can only be accessed through APIs.
**Answer:** False
**Explanation:** OBS can be accessed via: OBS Console (web UI), OBS Browser+ (desktop client), obsutil (CLI), REST APIs, and SDKs. Multiple access methods are supported.

---

**TF-9**
**Statement:** Both OBS and EVS are storage services. When using OBS, you pay only for what you use, but when using EVS, you need to pay for all the disk space allocated to you.
**Answer:** True
**Explanation:** OBS uses pure pay-per-use billing (actual stored data + API calls + traffic). EVS bills based on allocated capacity — if you allocate 500 GB but use only 10 GB, you still pay for 500 GB.

---

### Single Choice Questions

**SC-1**
**Question:** Which of the following is the best use case for EVS?
- A. Long-term archival of rarely accessed data
- B. Distributed file systems, high-performance computing, and data warehousing
- C. Small-scale temporary storage
- D. Internet-accessible object storage

**Answer:** B
**Explanation:** EVS provides high-performance block storage with sub-millisecond latency, ideal for HPC, distributed file systems, and data warehousing workloads.

---

**SC-2**
**Question:** When do EVS disks become accessible?
- A. Immediately after creation, without any additional steps
- B. When connected to ECS or BMS servers and started
- C. Only when paired with another EVS disk
- D. When connected to the Internet

**Answer:** B
**Explanation:** EVS is block storage that must be attached to a compute instance (ECS or BMS). It cannot function standalone and does not require internet connectivity.

---

**SC-3**
**Question:** Which feature is NOT available on EVS?
- A. Real-time monitoring
- B. Capacity reduction
- C. Encryption
- D. Snapshot creation

**Answer:** B
**Explanation:** EVS supports monitoring (A), encryption (C), and snapshots (D), but capacity reduction is not supported. You can only expand EVS disks, never shrink them.

---

**SC-4**
**Question:** What is the OBS billing model?
- A. Fixed monthly fee
- B. Pay-per-use
- C. Annual subscription only
- D. Per-server licensing

**Answer:** B
**Explanation:** OBS charges based on actual usage — storage consumed, API calls made, and data transferred. There are no fixed fees or minimum charges.

---

**SC-5**
**Question:** Which service allows simultaneous file access from multiple servers?
- A. Scalable File Service (SFS)
- B. Elastic Volume Service (EVS)
- C. Object Storage Service (OBS)
- D. Elastic Cloud Server (ECS)

**Answer:** A
**Explanation:** SFS uses NFS/CIFS protocols for shared file access across multiple servers. EVS is typically single-server, OBS is object storage accessed via APIs, and ECS is compute.

---

## Practice Questions

**PQ-1**
**Question:** A company needs to store 10 years of financial records that are rarely accessed but must be retrievable within hours. Which OBS storage class is most appropriate?
- A. Standard
- B. Infrequent Access
- C. Archive
- D. Local Disk

**Answer:** C
**Explanation:** Archive storage has the lowest cost and is designed for rarely accessed data with long retention requirements. A restore operation is required before access, which is acceptable for compliance records that are rarely retrieved.

---

**PQ-2**
**Question:** Which of the following can be used to quickly restore lost data on an EVS disk? (Select all that apply)
- A. Backups
- B. Three-copy redundancy
- C. Snapshots
- D. OBS versioning

**Answer:** A, C
**Explanation:** Backups (A) and snapshots (C) can restore data lost due to accidental deletion, viruses, or misoperations. Three-copy redundancy (B) protects against hardware failure but all three copies reflect the same deletion — it cannot restore deleted data. OBS versioning (D) is an OBS feature, not EVS.

---

**PQ-3**
**Question:** An HPC cluster needs 50 compute nodes to access the same dataset simultaneously. Which storage service should be used?
- A. EVS
- B. Local Disk
- C. SFS
- D. DSS

**Answer:** C
**Explanation:** SFS provides shared file access with NFS protocol support, allowing all 50 nodes to mount and access the same file system concurrently. EVS and Local Disk are single-server storage. DSS is dedicated isolated storage, not shared.

---

**PQ-4**
**Question:** Which statement about OBS versioning is TRUE?
- A. Versioning permanently deletes objects when they are deleted
- B. Versioning is enabled by default on all buckets
- C. When an object is deleted with versioning enabled, a delete marker is inserted and previous versions remain accessible
- D. Versioning only works for objects smaller than 1 GB

**Answer:** C
**Explanation:** With versioning enabled, deleting an object inserts a delete marker rather than permanently removing data. Previous versions remain accessible and can be restored. Versioning must be explicitly enabled — it is not on by default.

---

**PQ-5**
**Question:** A developer needs to host a static website with HTML, CSS, and JavaScript files that must be publicly accessible over the Internet. Which service is most appropriate?
- A. EVS
- B. SFS
- C. OBS
- D. DSS

**Answer:** C
**Explanation:** OBS supports static website hosting and provides public URL access over the Internet. EVS and SFS require VPC network access and cannot be accessed directly from the Internet. DSS is dedicated isolated storage.

---

**PQ-6**
**Question:** What is the durability of OBS compared to EVS?
- A. OBS: 9 nines; EVS: 12 nines
- B. OBS: 12 nines; EVS: 9 nines
- C. Both provide 12 nines of durability
- D. Both provide 9 nines of durability

**Answer:** B
**Explanation:** OBS provides 99.9999999999% (12 nines) durability through multi-AZ replication. EVS provides 99.9999999% (9 nines) durability through three-copy redundancy within a single AZ.

---

**PQ-7**
**Question:** Which of the following is a key difference between EVS backups and EVS snapshots?
- A. Backups are stored in OBS and provide cross-AZ protection; snapshots are point-in-time captures for quick recovery
- B. Snapshots are stored in OBS; backups are stored locally
- C. Backups can only restore to the same AZ; snapshots can restore cross-AZ
- D. There is no difference — backups and snapshots are the same feature

**Answer:** A
**Explanation:** Backups are stored in OBS, providing cross-AZ data protection against viruses, accidental deletion, and hardware faults. Snapshots are point-in-time captures stored locally, used for quick recovery from misoperations or attacks within the same AZ.

---

**PQ-8**
**Question:** An ECS instance with a local disk is stopped due to a hardware failure. What happens to the data on the local disk?
- A. Data is preserved and accessible after the instance restarts
- B. Data is automatically backed up to OBS
- C. Data is lost
- D. Data is migrated to an EVS disk automatically

**Answer:** C
**Explanation:** ECS local disks have no redundancy or persistence guarantees. Data is lost if the ECS is stopped or crashes. Local disks are only suitable for temporary data, caches, and workloads that replicate data at the application level.

---

**PQ-9**
**Question:** A company wants to access their SFS file system from an on-premises data center. What is required?
- A. No special configuration — SFS is accessible over the Internet by default
- B. VPN or Direct Connect connection
- C. The on-premises servers must be converted to ECS instances first
- D. SFS cannot be accessed from on-premises environments

**Answer:** B
**Explanation:** SFS is accessed over VPC networks. On-premises users can access SFS through VPN (encrypted tunnel over Internet) or Direct Connect (dedicated physical connection). SFS is not directly accessible over the public Internet.

---

**PQ-10**
**Question:** Which EVS disk type offers the lowest latency?
- A. Standard EVS disk
- B. High I/O EVS disk
- C. Ultra-high I/O EVS disk
- D. ECS local disk

**Answer:** D
**Explanation:** ECS local disks are physically attached to the host server, providing super-low latency that exceeds even ultra-high I/O EVS disks. However, local disks sacrifice persistence — data is lost if the ECS stops or crashes.

---

## Quick Reference

| Service | Durability | Max Size | Internet Access | Multi-server | Billing |
|---|---|---|---|---|---|
| OBS | 12 nines | 48 TB/object | Yes | Yes (API) | Pay-per-use (actual usage) |
| EVS | 9 nines | 32 TB/disk | No | No | Allocated capacity |
| SFS | 10 nines | Unlimited | No | Yes (NFS/CIFS) | Pay-per-use |
| Local Disk | None | Instance-dependent | No | No | Included in instance |

---

## Section 4: Networking Services

---

### Key Concepts

#### VPC (Virtual Private Cloud)

A logically isolated virtual network — think of it as a "LAN on the cloud." Full control over IP addressing, subnets, and routing.

- Resources within the same VPC communicate by default
- Resources in different VPCs are isolated unless explicitly connected (VPC Peering, VPN, etc.)
- VPC is regional; subnets are AZ-specific

**VPC Components**

| Component | Description |
|-----------|-------------|
| CIDR Block | Private IP address range for the VPC (e.g., `192.168.0.0/16`) |
| Subnets | Subdivisions of the VPC CIDR. All resources must be in a subnet. |
| Route Tables | Routing rules controlling traffic flow in/out of subnets |

Key subnet rules:
- Subnet CIDR block **cannot be changed after creation**
- Each subnet is associated with exactly one route table at a time
- Default route table is auto-created with each VPC; cannot be deleted
- All cloud resources (ECS, RDS, etc.) must be created within a subnet

---

#### Security Groups vs. Network ACLs

| Feature | Security Group | Network ACL |
|---------|---------------|-------------|
| Scope | Instance level (ECS, RDS, etc.) | Subnet level |
| Default behavior | Allow all outbound; deny all inbound | Deny all traffic (both directions) |
| Rule types | Allow only (implicit deny) | Both allow and deny |
| Statefulness | Stateful (return traffic auto-allowed) | Stateless (return traffic must be explicitly allowed) |
| Rule evaluation | All rules evaluated together | Rules evaluated in priority order |
| Association | Instance can belong to multiple SGs | Subnet can only have one ACL |

**Security Group** = virtual firewall at the instance level. Controls which traffic reaches/leaves individual ECS/RDS instances.

**Network ACL** = optional subnet-level firewall. Denies all traffic by default once associated with a subnet until rules are added.

---

#### VPC Peering

Connects two VPCs for private communication — traffic does not traverse the public internet.

- Free of charge
- Same region only (for cross-region: use Cloud Connect or Enterprise Router)
- VPCs must have non-overlapping CIDR blocks
- After creating the peering connection, you must add routes in **both** VPC route tables
- Does not support transitive routing (A↔B and B↔C does not mean A↔C)

---

#### EIP (Elastic IP)

Static public IP address that enables cloud resources to communicate with the internet.

- Can be bound to/unbound from ECS, ELB, NAT Gateway, etc. — but only one resource at a time
- Bandwidth adjustable at any time
- Billing: yearly/monthly, pay-per-use (by bandwidth or traffic), or 95th percentile

---

#### NAT Gateway

Allows multiple private servers to share EIPs — eliminates the need for each server to have its own public IP.

**SNAT (Source NAT):** Private servers access the internet through a shared EIP (up to 20 EIPs per rule). Outbound only.

**DNAT (Destination NAT):** Maps a public EIP:port to a private server's IP:port. Enables internet users to reach internal services.

Example:
- `122.9.73.203:80` → `192.168.1.11:80`
- `122.9.73.203:8080` → `192.168.1.12:80`

NAT Gateway can be shared across subnets and AZs. Specifications: Small, Medium, Large, Extra-Large.

---

#### VPN vs. Direct Connect

| Feature | VPN | Direct Connect |
|---------|-----|----------------|
| Connection type | Encrypted tunnel over public internet | Dedicated physical link |
| Bandwidth | Moderate (internet-dependent) | Up to 100 Gbps |
| Latency | Variable | Low and consistent |
| Cost | Lower | Higher |
| Setup time | Minutes | Longer (physical provisioning) |
| Security | IPsec encrypted | Private link (no internet exposure) |
| Best for | Cost-sensitive hybrid cloud, backup links | Mission-critical, large data transfers |

Both connect on-premises data centers to Huawei Cloud VPCs. VPN uses IPsec over the internet; Direct Connect uses a dedicated physical line.

---

#### Three-Tier Architecture Best Practice

| Tier | Subnet | Resources | Internet Access |
|------|--------|-----------|-----------------|
| Frontend | Frontend subnet | Web servers (ECS) | Via EIP or NAT Gateway |
| Application | App subnet | App servers (ECS) | Via NAT Gateway (outbound only) |
| Database | DB subnet | RDS instances | None (isolated) |

- VPN connects on-premises to VPC
- NAT Gateway handles outbound internet for servers without EIPs
- Security groups + ACLs enforce least-privilege between tiers
- Database subnet has no direct internet access

---

### Exam Questions

#### True/False Questions

**Q7** — Security Group settings are used only for data backup.
**Answer: False**
Security Groups are virtual firewalls controlling inbound/outbound network traffic for ECS instances. They define rules based on protocol, port, and source/destination IP. Nothing to do with data backup.

---

**Q38** — Security Group settings enhance security by filtering network traffic.
**Answer: True**
Security Groups act as stateful firewalls at the instance level. By default, all inbound traffic is denied and all outbound traffic is allowed — following the principle of least privilege.

---

**Q40** — Elastic Load Balancer (ELB) only works at Layer 7 (HTTP/HTTPS).
**Answer: False**
ELB supports both Layer 4 (TCP/UDP) and Layer 7 (HTTP/HTTPS). Layer 4 is used for non-HTTP traffic; Layer 7 provides content-based routing with URL path matching and HTTP header inspection.

---

**Q41** — Network ACLs control network traffic within subnets.
**Answer: True**
Network ACLs are stateless firewalls operating at the subnet level within a VPC. They control both inbound and outbound traffic for all resources in a subnet.

---

**Q42** — VPC Peering can be established between two VPCs in different regions.
**Answer: False**
VPC Peering on Huawei Cloud is region-scoped only. For cross-region VPC connectivity, use Cloud Connect or Enterprise Router. Peered VPCs must also have non-overlapping CIDR blocks.

---

**Q44** — Security Group is only used for data backup.
**Answer: False**
Same as Q7. Security Groups are network security controls, not backup tools. For backup, use CBR or OBS.

---

**Q49** — VPN creates an internet-based encrypted communication tunnel between a VPC and an on-premises data center.
**Answer: True**
Huawei Cloud VPN uses IPsec/IKE protocols to create encrypted tunnels over the public internet, connecting VPCs to on-premises networks for hybrid cloud architectures.

---

**Q54** — Network ACLs are used to protect subnets within a VPC.
**Answer: True**
Network ACLs provide subnet-level traffic filtering. Unlike Security Groups (instance-level), ACLs protect entire subnets by defining allow/deny rules based on protocol, port, and IP.

---

**Q59** — Elastic Load Balancer (ELB) only works at Layer 4.
**Answer: False**
ELB supports both Layer 4 (TCP/UDP) and Layer 7 (HTTP/HTTPS). Layer 7 enables URL-based routing, HTTP header inspection, cookie-based session persistence, and SSL termination.

---

**Q62** — VPN provides an encrypted communication tunnel between the on-premises data center and the VPC.
**Answer: True**
Huawei Cloud VPN establishes IPsec-encrypted tunnels for secure hybrid cloud connectivity. Cost-effective alternative to Direct Connect for workloads that don't require dedicated bandwidth.

---

**Q64** — A customer needs to use different CIDR blocks for the VPC and on-premises data center to avoid address conflicts when using Direct Connect or VPN.
**Answer: True**
When connecting a VPC to an on-premises network via VPN or Direct Connect, IP address ranges must not overlap. Overlapping addresses cause routing conflicts.

---

#### Single Choice — Networking

**Q11** — Incorrect VPC statement?
**Answer: C) The CIDR block of subnets can be changed after creation**
Subnet CIDR blocks cannot be modified after creation — you must delete and recreate the subnet.

---

**Q12** — VPC traffic control component?
**Answer: B) Route Table**
Route tables direct network traffic within a VPC by defining next-hop destinations.

---

**Q13** — VPC Peering characteristic?
**Answer: C) Peering can only be done between two VPCs in the same region**
VPC Peering is region-scoped. Cannot cross regions; CIDRs must not overlap.

---

**Q14** — ELB traffic distribution component?
**Answer: B) Listener**
Listeners define the protocol/port for incoming traffic and route it to backend server groups.

---

**Q15** — ELB operating layers?
**Answer: C) Layer 4 and Layer 7**
ELB operates at Layer 4 (TCP/UDP) and Layer 7 (HTTP/HTTPS).

---

**Q18** — Network ACL protection scope?
**Answer: B) Specific subnets**
Network ACLs protect at the subnet level, not the entire VPC, not cross-region, and not individual IPs.

---

**Q19** — Incorrect NAT Gateway statement?
**Answer: B) Separate IP assignments are required for all services**
NAT Gateway's purpose is to share EIPs — multiple servers use the same public IP.

---

**Q20** — VPN use case?
**Answer: C) Encrypted communication between on-premises data center and VPC**
VPN creates IPsec-encrypted tunnels for hybrid cloud connectivity.

---

**Q42** — Correct VPC statement?
**Answer: D) VPC is not connected to the Internet by default**
VPCs are isolated by default — you must explicitly assign EIPs or configure NAT Gateway for internet access.

---

**Q43** — Route Table function?
**Answer: B) Directing network traffic to specific directions**
Route tables define how network packets are forwarded within a VPC.

---

**Q44** — ELB vs Network ACL difference?
**Answer: B) ELB performs load balancing; ACL controls traffic within subnets**

---

**Q45** — Security Group purpose?
**Answer: C) Increasing security by filtering network traffic**

---

**Q58** — Network ACL purpose?
**Answer: B) To control network traffic within the subnet**

---

**Q63** — ELB operating layers?
**Answer: C) Layer 4 and Layer 7**

---

**Q65** — VPC Peering use case?
**Answer: B) Establishing network connection between two VPCs in the same region**

---

### Practice Questions

**PQ-1** — A company has a production VPC (`10.0.0.0/16`) and wants to connect it to a test VPC (`10.0.0.0/16`) using VPC Peering. Will this work?

- A. Yes, VPC Peering works regardless of CIDR overlap
- B. No, VPC Peering requires non-overlapping CIDR blocks
- C. Yes, but only if both VPCs are in different AZs
- D. No, VPC Peering only works across regions

**Answer: B**
VPC Peering requires non-overlapping CIDR blocks. Both VPCs use `10.0.0.0/16` — identical ranges — which would cause routing conflicts. One VPC's CIDR must be changed before peering can be established.

---

**PQ-2** — You have 50 ECS instances in a private subnet that need outbound internet access to download OS updates, but should NOT be directly reachable from the internet. What is the correct solution?

- A. Assign an EIP to each ECS instance
- B. Configure DNAT rules on a NAT Gateway
- C. Configure SNAT rules on a NAT Gateway
- D. Create a VPC Peering connection

**Answer: C**
SNAT allows private instances to initiate outbound internet connections through a shared EIP without being directly reachable from the internet. DNAT (B) is for exposing internal services to inbound internet traffic.

---

**PQ-3** — What is the key difference between a Security Group and a Network ACL in terms of statefulness?

- A. Security Groups are stateless; Network ACLs are stateful
- B. Security Groups are stateful; Network ACLs are stateless
- C. Both are stateful
- D. Both are stateless

**Answer: B**
Security Groups are stateful — return traffic is automatically allowed. Network ACLs are stateless — you must explicitly create both inbound and outbound rules for bidirectional communication.

---

**PQ-4** — A company needs to connect their on-premises data center to Huawei Cloud with 10 Gbps bandwidth, consistent low latency, and no traffic over the public internet. Which service should they use?

- A. VPN
- B. VPC Peering
- C. Direct Connect
- D. NAT Gateway

**Answer: C**
Direct Connect provides a dedicated physical connection with up to 100 Gbps bandwidth, consistent low latency, and no public internet exposure.

---

**PQ-5** — After creating a VPC Peering connection between VPC-A and VPC-B, instances in VPC-A still cannot reach instances in VPC-B. What is the most likely cause?

- A. VPC Peering only works for HTTP traffic
- B. Routes have not been added to both VPC route tables
- C. The VPCs are in the same region
- D. Security Groups are not needed with VPC Peering

**Answer: B**
Creating a VPC Peering connection alone is not sufficient. You must also add routes in the route tables of **both** VPCs pointing to the peer VPC's CIDR block.

---

**PQ-6** — Which of the following correctly describes the default behavior when a Network ACL is first associated with a subnet?

- A. All inbound traffic is allowed; all outbound traffic is denied
- B. All traffic is allowed in both directions
- C. All traffic is denied in both directions until rules are added
- D. All outbound traffic is allowed; all inbound traffic is denied

**Answer: C**
Network ACLs use deny-by-default. Once associated with a subnet, all traffic (both inbound and outbound) is denied until you explicitly add allow rules.

---

**PQ-7** — An internet user needs to access a web server running on a private ECS at `192.168.1.10:80` through the public IP `122.9.73.203`. Which NAT Gateway feature enables this?

- A. SNAT
- B. VPC Peering
- C. DNAT
- D. Route Table

**Answer: C**
DNAT maps an inbound public IP:port to a private server's IP:port. A DNAT rule maps `122.9.73.203:80` → `192.168.1.10:80`.

---

**PQ-8** — A subnet has a Network ACL that allows inbound TCP on port 443. An ECS in that subnet has a Security Group that denies all inbound traffic. Can HTTPS traffic reach the ECS?

- A. Yes, because the Network ACL allows it
- B. No, because both the ACL and Security Group must allow the traffic
- C. Yes, because Security Groups override Network ACLs
- D. No, because Network ACLs override Security Groups

**Answer: B**
Traffic must pass through both the Network ACL (subnet level) and the Security Group (instance level). Both layers must permit the traffic.

---

**PQ-9** — Which statement about EIP is TRUE?

- A. An EIP can be simultaneously bound to multiple ECS instances
- B. An EIP can only be used with ECS instances, not with ELB or NAT Gateway
- C. An EIP provides a static public IP address that can be rebound to different resources
- D. EIP bandwidth cannot be changed after purchase

**Answer: C**
An EIP is a static public IP that can be unbound from one resource and rebound to another (one resource at a time). It can be bound to ECS, ELB, NAT Gateway, and other resources. Bandwidth can be adjusted at any time.

---

**PQ-10** — In a three-tier web architecture on Huawei Cloud, which tier should have NO direct internet access?

- A. Frontend (web) tier
- B. Application tier
- C. Database tier
- D. All tiers should have direct internet access

**Answer: C**
The database tier should be completely isolated from the internet. It only communicates with the application tier within the VPC. The database should never be directly internet-accessible.

---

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

---

## Section 6: Security Services

---

### Key Concepts

#### Shared Responsibility Model

| Responsibility | Huawei Cloud (Provider) | Tenant (Customer) |
|---------------|------------------------|-------------------|
| Physical infrastructure | Data centers, regions, AZs | N/A |
| Network fabric | Underlying network | Virtual networks, gateways, advanced protection |
| Compute/Storage/DB platform | IaaS platform security | OS patching, application hardening |
| Data security | Server-side encryption | Customer-side encryption, data integrity |
| Identity & Access | IAM infrastructure | IAM configuration, key management |
| Network traffic | N/A | Encryption, integrity, identity verification |

**Key principle:**
- Huawei Cloud = security **of** the cloud (infrastructure, platform, physical)
- Tenant = security **in** the cloud (data, applications, access configs, encryption keys)

---

#### IAM (Identity and Access Management)

Core service for managing identities and controlling access to Huawei Cloud resources.

**Authentication Methods:**

| Method | Use Case | Credential |
|--------|----------|------------|
| Console Login | Web-based management | Username + Password |
| Programmatic Access | API calls, CLI, SDK | AK/SK key pair |

- AK = 20 characters; SK = 40 characters
- Each IAM user can create up to 2 AK/SK pairs
- AK/SK is for API access only — not console login

**IAM User Groups:**
- A collection of IAM users sharing the same permissions
- A user can belong to multiple groups simultaneously
- Assign policies to groups (not individual users) for simplified management

**IAM Policies:**
- Defined in JSON documents with elements: Version, Statement, Effect (Allow/Deny), Action, Resource, Condition
- System policies: predefined by Huawei Cloud, cannot be modified
- Custom policies: created by users for fine-grained control
- Policies are attached to user groups or agencies

**IAM Agencies:**
- Delegate permissions to other entities without static credentials (no AK/SK stored)
- Can delegate to: Huawei Cloud services, other accounts, third-party identity providers
- Provide temporary, automatically rotated credentials
- Best practice: use an agency to allow an ECS application to access OBS — never store AK/SK on the server

**IAM Scope:** Controls access to Huawei Cloud service APIs only. Does NOT manage OS logins, database credentials, or application credentials.

**IAM identifies users via (exam):** Account name + IAM username + password (console), or AK/SK (API). NOT Linux root passwords or Windows admin passwords.

---

#### DEW (Data Encryption Workshop)

Huawei Cloud's service for managing encryption keys and secrets. Contains KMS and CSMS.

**Envelope Encryption (two-tier key hierarchy):**

```
CMK (Customer Master Key) → encrypts → DEK (Data Encryption Key) → encrypts → Data
```

- CMK never leaves DEW — all cryptographic operations happen within the service
- DEK encrypts the actual data; encrypted DEK is stored alongside the encrypted data
- If a DEK is compromised, only data encrypted by that key is affected (controlled blast radius)

**KMS Encryption Workflow:**
1. App requests a data key from KMS
2. KMS returns plaintext DEK + encrypted DEK
3. App encrypts data using plaintext DEK
4. App stores encrypted data + encrypted DEK together
5. App discards plaintext DEK from memory

**CSMS (Cloud Secret Management Service):**
- Centrally stores secrets (DB passwords, API keys, service credentials)
- Eliminates hardcoded secrets in code or config files
- App authenticates via IAM agency → retrieves secrets from CSMS at runtime
- Result: zero secrets in code, config files, or environment variables

---

#### CTS (Cloud Trace Service)

Records all API operations on cloud resources for auditing, querying, and backtracking.

- Automatically records who did what, when, and from where
- Free of charge for the basic service (last 7 days queryable in console)
- Charges apply if traces are transferred to OBS (long-term storage) or LTS (real-time analysis)
- Supported services: ECS, VPC, EVS, OBS, and many others

**CTS is NOT:**
- A performance monitoring tool (that's Cloud Eye)
- A key management service (that's DEW/KMS)
- A log management service (that's LTS — though CTS integrates with LTS)

**Use case:** If a server was deleted and you need to know which IAM user did it → query CTS traces.

---

#### Security Certifications (Key ones for exam)

ISO 27001 (info security), ISO 27017 (cloud security), ISO 27018 (PII protection), PCI DSS (payment card), SOC Audit, CSA STAR Gold, CC EAL3+, Singapore MTCS Level 3.

---

### Exam Questions

#### True/False Questions

**Q23** — O&M services in Huawei Cloud only provide management of cloud servers.
**Answer: False**
Huawei Cloud O&M services encompass network monitoring, database management, application performance monitoring, log analysis (LTS), resource monitoring (Cloud Eye), and operation auditing (CTS) — covering the full stack, not just servers.

---

**Q27** — LTS (Log Tank Service) only provides log management in small-scale systems.
**Answer: False**
LTS is designed for centralized log collection, processing, and analysis at any scale. It handles massive log volumes from hundreds of cloud services simultaneously, supports real-time log streaming, structured queries, and integration with Cloud Eye for alerting.

---

**Q32** — Cloud Eye uses metrics to monitor the status of a resource at a specific point in time.
**Answer: True**
Cloud Eye collects metrics (CPU usage, memory, disk I/O, network traffic, etc.) from cloud resources in real time. Each metric represents the state of a resource at a specific timestamp.

---

**Q33** — In Huawei Cloud, CTS manually records operations on cloud resources.
**Answer: False**
CTS automatically records all API operations performed on cloud resources. There is no manual recording — it captures who did what, when, and from where, automatically.

---

**Q43** — CTS manually records operations on cloud resources.
**Answer: False**
Same as Q33. All API calls to Huawei Cloud services are automatically logged by CTS. You can query traces from the last 7 days for free, or transfer them to OBS for long-term retention.

---

**Q48** — LTS only provides log management in small-scale systems.
**Answer: False**
Same as Q27. LTS handles log management at any scale — from small applications to enterprise-wide deployments with thousands of servers.

---

**Q50** — The performance of virtual servers can be monitored with Cloud Eye in Huawei Cloud.
**Answer: True**
Cloud Eye monitors ECS performance metrics including CPU utilization, memory usage, disk I/O, and network bandwidth in real time. It also supports custom metrics, alarm rules, and dashboards.

---

**Q60** — Cloud Eye helps in performance monitoring by monitoring resource dimensions such as ECS CPU usage.
**Answer: True**
Cloud Eye monitors multiple ECS dimensions: CPU utilization, memory usage, disk read/write rates, network inbound/outbound traffic. These metrics help identify bottlenecks and trigger Auto Scaling.

---

**Q61** — LTS is used for centralized management of system logs.
**Answer: True**
LTS provides a centralized platform for collecting, storing, searching, and analyzing logs from ECS instances, containers, and cloud services.

---

#### Single Choice — Security and Monitoring

**Q28** — Cloud Eye monitoring type?
**Answer: B) Real-time monitoring and setting alarm rules**
Cloud Eye provides comprehensive real-time monitoring across all resource types with configurable alarm rules and dashboards.

---

**Q29** — CTS function?
**Answer: B) Records operations on cloud resources in your account**
CTS automatically logs all API operations for auditing and compliance.

---

**Q32** — LTS purpose?
**Answer: C) Collect and process system logs centrally**
LTS provides centralized log management — collection, storage, search, and analysis.

---

**Q35** — Cloud Eye metric example?
**Answer: C) ECS CPU utilization**
Cloud Eye monitors infrastructure metrics like CPU utilization, memory usage, disk I/O, and network traffic. SQL execution time and database backup time are application-level metrics not monitored by Cloud Eye.

---

**Q52** — CTS purpose?
**Answer: A) Recording operations on cloud resources in the account**
CTS provides an audit trail of all cloud resource operations for security analysis, compliance, and troubleshooting.

---

**Q60** — Cloud Eye services?
**Answer: B) Real-time monitoring and setting alarm rules**
Cloud Eye monitors cloud resources in real time and supports alarm rules that can trigger notifications or Auto Scaling actions.

---

**Q64** — LTS purpose?
**Answer: A) Centralized management of system logs**
LTS collects, processes, and analyzes logs from across your cloud environment in a centralized platform.

---

**Q74** — Security Group measures?
**Answer: B) User access control and network traffic filtering**
Security Groups control which traffic can reach your instances by defining inbound/outbound rules based on protocol, port, and source/destination.

---

#### Multi-Answer — IAM

**MA-1** — Which information can IAM use to identify a user?
- A. The password of the root user in Linux
- B. The password of the administrator in Windows
- C. The account name, IAM user name, and password for logging in to the Huawei Cloud console
- D. The AK/SK for accessing Huawei Cloud APIs

**Answer: C, D**
IAM identifies users through Huawei Cloud credentials only. Console login uses account name + IAM username + password. Programmatic access uses AK/SK pairs. Linux root passwords (A) and Windows admin passwords (B) are OS-level credentials managed within the ECS, not by IAM.

---

**MA-10** — Which statements are FALSE about CTS?
- A. It records access to Huawei Cloud APIs.
- B. It is used for security audit to trace operations.
- C. CTS is not free of charge and must be used with caution.
- D. You can transfer traces to OBS for long-term storage free of charge.

**Answer: C, D**
CTS itself is free — basic recording and querying (last 7 days) costs nothing, so C is false. While you can transfer traces to OBS, the OBS storage itself incurs charges, so D's claim of "free of charge" is false. A and B are true statements.

---

### Practice Questions

**PQ-1** — A company wants to allow their Python application running on ECS to access data in OBS without storing any credentials on the server. What is the recommended approach?

- A. Store the AK/SK in an environment variable on the ECS
- B. Hardcode the AK/SK in the application source code
- C. Create an IAM agency for the ECS and grant OBS access permissions to the agency
- D. Create a shared IAM user account for all applications

**Answer: C**
IAM agencies provide temporary, automatically rotated credentials without storing static AK/SK on the server. The application obtains credentials from the agency at runtime. Storing AK/SK in environment variables (A) or source code (B) is a security risk if the server is compromised.

---

**PQ-2** — In envelope encryption, what is the role of the Customer Master Key (CMK)?

- A. CMK directly encrypts all application data
- B. CMK encrypts the Data Encryption Key (DEK), which in turn encrypts the data
- C. CMK is stored alongside the encrypted data for easy retrieval
- D. CMK is generated fresh for each encryption operation

**Answer: B**
Envelope encryption uses a two-tier hierarchy: CMK encrypts the DEK, and the DEK encrypts the actual data. The CMK never leaves DEW and never directly touches application data. The encrypted DEK is stored with the encrypted data.

---

**PQ-3** — A security audit reveals that a critical ECS instance was deleted at 3:00 AM. Which service helps you identify who performed this action?

- A. Cloud Eye
- B. DEW/KMS
- C. Cloud Trace Service (CTS)
- D. LTS (Log Tank Service)

**Answer: C**
CTS automatically records all API operations on cloud resources, including who performed the operation, when, and from where. Querying CTS traces will show which IAM user issued the delete request. Cloud Eye monitors performance metrics, not user actions.

---

**PQ-4** — Which statement about IAM user groups is TRUE?

- A. An IAM user can only belong to one user group at a time
- B. Policies must be attached directly to individual IAM users
- C. An IAM user can belong to multiple user groups simultaneously, inheriting all group permissions
- D. User groups can only contain up to 10 members

**Answer: C**
IAM users can belong to multiple groups simultaneously and inherit the permissions of all groups they belong to. The recommended practice is to assign policies to groups rather than individual users for easier management.

---

**PQ-5** — How long can CTS traces be queried directly in the console without any additional configuration?

- A. 24 hours
- B. 7 days
- C. 30 days
- D. 1 year

**Answer: B**
CTS retains traces queryable in the console for the last 7 days at no charge. For longer retention, traces must be transferred to OBS (archival) or LTS (real-time analysis), which incur storage charges.

---

**PQ-6** — A developer wants to eliminate hardcoded database passwords from their application. Which DEW component enables this?

- A. KMS (Key Management Service)
- B. CMK (Customer Master Key)
- C. CSMS (Cloud Secret Management Service)
- D. CTS (Cloud Trace Service)

**Answer: C**
CSMS enables a keyless architecture by centrally storing secrets like database passwords. The application authenticates via an IAM agency and retrieves credentials from CSMS at runtime — no secrets in code, config files, or environment variables.

---

**PQ-7** — Which of the following is NOT within IAM's scope of control?

- A. Access to Huawei Cloud console
- B. API access using AK/SK
- C. Linux OS root password for an ECS instance
- D. Permissions to create or delete ECS instances

**Answer: C**
IAM controls access to Huawei Cloud service APIs only. OS-level credentials (Linux root password, Windows admin password) are managed within the ECS itself, not by IAM. IAM does not manage database credentials or application-level authentication either.

---

**PQ-8** — What is the key security advantage of IAM agencies over AK/SK credentials?

- A. Agencies provide higher bandwidth for API calls
- B. Agencies provide temporary, automatically rotated credentials — no static secrets stored
- C. Agencies allow unlimited API calls without rate limiting
- D. Agencies bypass security group rules for faster access

**Answer: B**
IAM agencies provide temporary credentials that are automatically rotated, eliminating the risk of static AK/SK credentials being leaked or compromised. If an agency credential is exposed, it expires quickly and is automatically replaced.

---

**PQ-9** — Which Huawei Cloud security certification specifically addresses protection of personally identifiable information (PII) in public clouds?

- A. ISO 27001
- B. PCI DSS
- C. ISO 27018
- D. CC EAL3+

**Answer: C**
ISO 27018:2014 specifically addresses the protection of personally identifiable information (PII) in public cloud environments. ISO 27001 covers general information security management; PCI DSS covers payment card data; CC EAL3+ is a general security evaluation standard.

---

**PQ-10** — In the KMS decryption workflow, what does the application send to KMS to retrieve the plaintext data key?

- A. The plaintext data key itself
- B. The encrypted data
- C. The encrypted data key (stored alongside the ciphertext)
- D. The CMK identifier and the raw data

**Answer: C**
During decryption, the application retrieves the encrypted DEK that was stored alongside the ciphertext, sends it to KMS, and KMS uses the CMK (which never leaves DEW) to decrypt and return the plaintext DEK. The application then uses the plaintext DEK to decrypt the data.

---

## Section 7: Elastic Cloud Services for Distributed Deployment

---

## Key Concepts

### Why Scalability Matters

Traffic fluctuates — daily, weekly, and seasonally. Static over-provisioning wastes resources and money. During major events (e.g., Double 11), scalable applications can save more than 70% of daily resource costs compared to fixed provisioning.

---

### Scaling Up vs. Scaling Out

| Aspect | Scaling Up (Vertical) | Scaling Out (Horizontal) |
|---|---|---|
| Approach | Increase capacity of a single server | Add more servers to distribute load |
| Advantages | Simple; no coordination needed | Unlimited scalability; higher availability |
| Disadvantages | Hardware limits; creates bottlenecks | Requires coordination; stateless apps only |
| Best For | Small-scale, predictable load | Large-scale distributed cloud deployments |

Scaling out (horizontal) is the preferred approach for cloud-native applications.

---

### Benefits of Distributed Systems

- Huge resource pool — aggregate resources from multiple servers
- Robust load balancing — distribute workloads evenly for stable performance
- Better fault recovery — if one node fails, remaining nodes continue operating

A good scalability design also improves reliability: unhealthy nodes are automatically replaced, and resources adjust as demand changes.

---

### Three Services for Scalable Applications

| Step | Service | Purpose |
|---|---|---|
| 1 | ELB (Elastic Load Balance) | Distribute traffic across multiple backend servers |
| 2 | Cloud Eye | Monitor metrics and trigger alarms when thresholds are crossed |
| 3 | Auto Scaling | Automatically add or remove ECS instances based on demand |

These three form a closed-loop system: monitor → alert → scale.

---

### Elastic Load Balance (ELB)

ELB distributes incoming traffic across multiple backend servers, eliminating single points of failure (SPOFs) and improving application availability.

Key features:
- Supports Layer 4 (TCP/UDP) and Layer 7 (HTTP/HTTPS) load balancing
- Built-in high availability (HA)
- Health checks to route traffic only to healthy servers
- Works with Auto Scaling for handling massive concurrent requests

#### ELB Components (Hierarchical)

```
Load Balancer (1)
  └── Listener (n) — protocol + port + forwarding rules
        └── Backend Server Group (n) — servers + algorithm + health check
```

**Listener** routes requests based on:
- Domain name and URL (regex match)
- HTTP method, HTTP headers, and other advanced rules

Actions: forward to backend group, redirect to another listener, or return a fixed response.

**Backend Server Group** supports:
- Adding/removing servers via API
- Multiple load balancing algorithms
- Sticky sessions and health checks

#### Load Balancing Algorithms

| Algorithm | Description | Best For |
|---|---|---|
| Weighted Round Robin | Sequential distribution based on server weights | Servers with similar capability but different capacities |
| Weighted Least Connections | Routes to server with fewest active connections (weighted) | Varying request processing times |
| Source IP Hash | Same source IP always routes to same backend server | Session persistence without cookies |

#### Health Checks

| Type | Method | Healthy Condition |
|---|---|---|
| TCP | Establish TCP connection to specified port | Connection succeeds |
| HTTP | Send HTTP request to specified page | 2xx status code returned |

Best practice: use a dedicated health check page, not the application's main page.

#### ELB Configuration Steps

1. Create a Load Balancer (select type, configure network)
2. Add a Listener (set protocol/port, configure forwarding rules)
3. Add a Backend Server Group (select algorithm, configure health check)

---

### Cloud Eye

Cloud Eye is a multi-dimensional resource monitoring service — a data collection and alerting platform, NOT a control console.

Key characteristics:
- Collects cloud resource metrics in real time
- Not tightly coupled with other services
- Supports dashboards, alarm rules, and API integration with third-party apps
- Alarm notifications via email or SMS
- Can trigger Auto Scaling policies automatically

Cloud Eye monitors metrics such as: CPU utilization, memory usage, disk I/O, network bandwidth.

---

### Auto Scaling

Auto Scaling automatically adjusts ECS and bandwidth resources based on pre-configured scaling policies.

Key features:
- Creates or deletes ECS instances across AZs
- Automatically identifies and replaces unhealthy instances
- Works with ELB to distribute traffic across healthy instances

#### Scaling Policy Types

| Policy Type | Trigger | Nature | Use Case |
|---|---|---|---|
| Dynamic (Alarm-based) | Cloud Eye metric crosses threshold (e.g., CPU > 80%) | Reactive | Unpredictable workload changes |
| Scheduled | Predefined date and time | Proactive | Regular, predictable patterns (e.g., daily peaks) |

#### Auto Scaling Setup — Three Steps

1. **Create a Scaling Template** — defines new ECS instance configuration (from scratch or cloned from existing ECS)
2. **Create a Scaling Group** — defines min/max instances, VPC/subnet, associated load balancer
3. **Create a Scaling Policy** — defines when and how to scale (scheduled or alarm-based)

---

### Typical Scalable Architecture

```
Users → ELB → ECS instances (Auto Scaling Group)
                    ↑
              Cloud Eye monitors
              → triggers alarm
              → Auto Scaling adds/removes ECS
```

#### Real-World Scenarios

| Scenario | Challenge | Solution |
|---|---|---|
| Heavy-traffic forums | Unpredictable traffic spikes | Alarm-based Auto Scaling on CPU/memory |
| Livestreaming | Predictable daily peak (14:00–16:00) | Scheduled Auto Scaling |
| E-commerce promotions | Sudden massive surges | Auto Scaling adds resources within minutes |

---

## Exam Questions

### True/False Questions

**TF-1**
**Statement:** Auto Scaling can only be started manually; automatic scaling cannot be done.
**Answer:** False
**Explanation:** Auto Scaling supports alarm-based policies (triggered by CPU/memory thresholds via Cloud Eye), scheduled policies (at specific times), and periodic policies. The entire purpose of Auto Scaling is to scale automatically without manual intervention.

---

**TF-2**
**Statement:** Elastic Load Balancer (ELB) only works at Layer 7 (HTTP/HTTPS).
**Answer:** False
**Explanation:** ELB supports both Layer 4 (TCP/UDP) for non-HTTP traffic and Layer 7 (HTTP/HTTPS) for application-level routing with content-based rules.

---

**TF-3**
**Statement:** Elastic Load Balancer (ELB) only works at Layer 4 when performing load balancing.
**Answer:** False
**Explanation:** ELB supports both Layer 4 and Layer 7. Layer 7 enables advanced features like URL-based routing, HTTP header inspection, cookie-based session persistence, and SSL termination.

---

**TF-4**
**Statement:** In addition to saving costs and maintaining the desired performance, elastic design improves reliability.
**Answer:** True
**Explanation:** Elastic design (Auto Scaling + ELB) improves reliability by automatically replacing unhealthy instances, distributing traffic across multiple servers, and scaling across AZs. If one instance or AZ fails, the system automatically compensates.

---

### Single Choice Questions

**SC-1 (Quiz from source)**
**Question:** For a scalable system on Huawei Cloud, which service can be used to create or delete servers?
- A. Elastic Load Balance (ELB)
- B. Cloud Eye
- C. Auto Scaling
- D. Elastic Cloud Server (ECS)

**Answer:** C
**Explanation:** Auto Scaling is responsible for automatically creating or deleting ECS instances based on scaling policies. ELB distributes traffic but does not create servers. Cloud Eye monitors resources but does not manage them. ECS is the server service itself — Auto Scaling manages its lifecycle.

---

**SC-2**
**Question:** Which Auto Scaling policy type is REACTIVE — responding to current performance metrics in real time?
- A. Scheduled scaling
- B. Dynamic (alarm-based) scaling
- C. Manual scaling
- D. Periodic scaling

**Answer:** B
**Explanation:** Dynamic (alarm-based) scaling is reactive — it responds to Cloud Eye metrics crossing thresholds in real time. Scheduled scaling is proactive, triggering at predefined times regardless of current load.

---

**SC-3**
**Question:** Which load balancing algorithm routes requests from the same source IP to the same backend server?
- A. Weighted Round Robin
- B. Weighted Least Connections
- C. Source IP Hash
- D. Random

**Answer:** C
**Explanation:** Source IP Hash uses a hash of the connection ID to ensure requests from the same source IP always route to the same backend server — providing session persistence without requiring cookies.

---

## Practice Questions

**PQ-1**
**Question:** A livestreaming platform broadcasts popular content every day from 14:00 to 16:00. Which Auto Scaling policy is most appropriate?
- A. Dynamic (alarm-based) scaling
- B. Scheduled scaling
- C. Manual scaling
- D. No scaling needed

**Answer:** B
**Explanation:** Scheduled scaling is proactive — it scales resources ahead of time based on known patterns. Since the peak period is predictable (daily 14:00–16:00), scheduled scaling is the right choice. Alarm-based scaling is reactive and may respond too slowly for a known, predictable surge.

---

**PQ-2**
**Question:** Which of the following is NOT a benefit of distributed systems?
- A. Huge resource pool using cloud computing
- B. Balanced request pressure for stable performance
- C. Better fault recovery when an error occurs
- D. A loosely coupled system

**Answer:** D
**Explanation:** Distributed systems provide resource pooling (A), load balancing (B), and fault tolerance (C). Loose coupling (D) is a characteristic of microservices architecture, not an inherent benefit of distributed systems — distributed systems actually require tight coordination between nodes.

---

**PQ-3**
**Question:** What is the correct order of ELB component hierarchy?
- A. Listener → Load Balancer → Backend Server Group
- B. Load Balancer → Backend Server Group → Listener
- C. Load Balancer → Listener → Backend Server Group
- D. Backend Server Group → Listener → Load Balancer

**Answer:** C
**Explanation:** The hierarchy is: Load Balancer (top) → Listener (1:n) → Backend Server Group (1:n). The Load Balancer receives traffic, Listeners define routing rules, and Backend Server Groups contain the actual servers.

---

**PQ-4**
**Question:** An ELB health check sends an HTTP request to a backend server and receives a 404 response. What does ELB do?
- A. Marks the server as healthy and continues routing traffic to it
- B. Marks the server as unhealthy and stops routing traffic to it
- C. Restarts the backend server automatically
- D. Sends an alert to the administrator only

**Answer:** B
**Explanation:** HTTP health checks consider a server healthy only when a 2xx status code is returned. A 404 response is not a 2xx code, so ELB marks the server as unhealthy and stops routing new requests to it until it recovers.

---

**PQ-5**
**Question:** What is the key difference between scaling up and scaling out?
- A. Scaling up adds more servers; scaling out increases a single server's capacity
- B. Scaling up increases a single server's capacity; scaling out adds more servers
- C. Both approaches are identical in cloud environments
- D. Scaling up is preferred for cloud-native applications

**Answer:** B
**Explanation:** Scaling up (vertical) increases the capacity of a single server (e.g., more vCPUs/RAM). Scaling out (horizontal) adds more servers to distribute load. Scaling out is preferred for cloud-native applications due to unlimited scalability and higher availability.

---

**PQ-6**
**Question:** Which Cloud Eye notification methods are supported when an alarm is triggered?
- A. Email and SMS only
- B. Phone call and fax only
- C. Only dashboard alerts with no external notifications
- D. Webhook only

**Answer:** A
**Explanation:** Cloud Eye sends alarm notifications via email and SMS. It can also trigger automated responses like Auto Scaling policies. Phone/fax and webhook are not the primary notification methods described for Cloud Eye.

---

**PQ-7**
**Question:** A company's e-commerce site experiences unpredictable traffic spikes throughout the day. Which combination of services provides the best scalable architecture?
- A. ELB + Cloud Eye + Auto Scaling
- B. ELB only
- C. Auto Scaling only
- D. Cloud Eye + ECS

**Answer:** A
**Explanation:** The complete scalable architecture requires all three: ELB distributes traffic across servers, Cloud Eye monitors metrics and triggers alarms, and Auto Scaling adds/removes ECS instances automatically. Using only one or two services leaves gaps in the closed-loop system.

---

**PQ-8**
**Question:** In the Auto Scaling setup process, what does the Scaling Group define?
- A. The OS image and instance type for new servers
- B. The minimum/maximum instances, VPC/subnet, and associated load balancer
- C. The CPU threshold that triggers scaling
- D. The health check configuration for backend servers

**Answer:** B
**Explanation:** The Scaling Group defines the boundaries and context: min/max instance count, the VPC and subnet where instances are launched, and the associated ELB. The Scaling Template defines instance configuration (A). The Scaling Policy defines triggers (C). Health checks are configured in ELB backend server groups (D).

---

**PQ-9**
**Question:** Which load balancing algorithm is best for an environment where different requests have very different processing times?
- A. Weighted Round Robin
- B. Source IP Hash
- C. Weighted Least Connections
- D. Random

**Answer:** C
**Explanation:** Weighted Least Connections routes new requests to the server with the fewest active connections (factoring in weights). This prevents overloading servers that are still processing long-running requests, making it ideal for environments with varying request processing times.

---

**PQ-10**
**Question:** What is the maximum resource saving percentage that scalable applications can achieve during off-peak periods compared to static provisioning?
- A. 30%
- B. 50%
- C. 70%
- D. 90%

**Answer:** C
**Explanation:** According to Huawei Cloud documentation, scalable applications can save more than 70% of daily resources compared to static over-provisioning during major promotional events like Double 11, by scaling down during off-peak periods.

---

## Quick Reference

| Service | Role | Key Capability |
|---|---|---|
| ELB | Traffic distribution | Layer 4 + Layer 7; health checks; eliminates SPOF |
| Cloud Eye | Monitoring | Real-time metrics; alarm rules; email/SMS notifications |
| Auto Scaling | Resource adjustment | Alarm-based (reactive) + scheduled (proactive) scaling |

| ELB Algorithm | Session Persistence | Best For |
|---|---|---|
| Weighted Round Robin | No | Similar servers, different capacities |
| Weighted Least Connections | No | Varying request processing times |
| Source IP Hash | Yes (by IP) | Apps needing session persistence without cookies |

---

## Section 8: Cloud Native and Transformation

### Key Concepts

#### Digital Transformation Journey

| Stage | Description |
|---|---|
| Function Development | Building basic digital capabilities and core application features |
| Stable Operations | Ensuring reliable, consistent service delivery |
| Data Accumulation | Collecting and organizing data assets for analytics |
| Intelligent Insights | Leveraging AI to derive actionable business intelligence |

Each stage builds on the previous. Full digital maturity enables data-driven decisions and intelligent automation.

**Huawei Cloud's transformation methodology (4 phases):**
1. Follow trial-and-error — experiment with non-critical workloads
2. Focus on core services — migrate the most impactful services
3. Implement capabilities — build the full cloud native stack (DevOps, containers, data, AI)
4. Replicate success — scale proven patterns across the organization

---

#### Cloud Native 2.0 — Four Pillars

| Pillar | Key Capabilities |
|---|---|
| Efficient Resource Use | Higher performance computing; smarter service collaboration; better lifecycle management |
| Agile Applications | Secure, efficient development; flexible microservices governance; co-existence of legacy and new apps |
| Service Intelligence | Intelligent O&M; storage-compute decoupling for lower TCO; one-stop AI platform |
| Security and Trustworthiness | Consistent security across 200+ services; global compliance with regional/industry regulations |

Cloud Native 2.0 does NOT require rebuilding everything from scratch — legacy and cloud native apps co-exist and integrate.

---

#### Cloud Native 2.0 — Four Technology Domains

| Domain | Focus | Key Services |
|---|---|---|
| Agile DevOps | Development and delivery | CodeArts (CI/CD pipeline) |
| Compute | Containers, functions, serverless | CCE, CCI, FunctionGraph, SWR, AOS |
| Data Governance | Data lakes and big data | DataArts Studio, MRS, GaussDB(DWS) |
| AI | Platforms, components, open capabilities | ModelArts, Pangu models |

---

#### Agile DevOps — CodeArts

CodeArts is Huawei Cloud's integrated DevSecOps platform (recognized as a Visionary in the 2025 Gartner Magic Quadrant for DevOps Platforms).

**CodeArts Toolchain (end-to-end CI/CD):**

| Service | Function |
|---|---|
| CodeArts Repo | Git-based distributed source code management |
| IDE Online | Browser-based cloud development environment |
| CodeArts Check | AI-powered static code analysis (quality + security) |
| CodeArts Build | High-speed multi-language compilation and packaging |
| CodeArts TestPlan | Test management (unit, integration, performance) |
| CodeArts Deploy | Rolling updates, blue-green, canary releases for CCE and ECS |
| CodeArts Pipeline | Visualized CI/CD orchestration with GitOps and security gates |

**DevOps best practices:**
- CI: frequent code merges with automated builds and tests on every commit
- CD: code changes automatically prepared for production release at any time
- IaC: infrastructure provisioned via code, not manual processes
- DevSecOps: security integrated into every phase ("shift left")

---

#### Compute: Containers vs. Virtual Machines

**Core principle:** Design services, not servers. Focus on business logic, not infrastructure management.

| Aspect | Virtual Machines (ECS) | Containers (CCE/CCI) |
|---|---|---|
| Startup time | Minutes | Seconds |
| Resource overhead | Full OS per instance | Shared OS kernel |
| Isolation | Hardware-level | Process-level |
| Density | Lower | Higher (many containers per host) |
| O&M burden | Heavy (patches, availability, backup) | Lighter (orchestrated by Kubernetes) |
| Scaling | Slower, coarser-grained | Faster, fine-grained |
| Portability | Limited to hypervisor | Highly portable |

**Container Services on Huawei Cloud:**

| Service | Full Name | Description |
|---|---|---|
| SWR | SoftWare Repository for Container | Container image registry — store, manage, distribute images |
| CCE | Cloud Container Engine | Fully managed enterprise Kubernetes; scales 3,000 pods in 1 minute |
| CCI | Cloud Container Instance | Serverless containers — no infrastructure management; pay-per-use |
| AOS | Application Orchestration Service | Automatic resource scheduling and orchestration for multi-service deployments |

**Advanced CCE products:**
- CCE Turbo — high-performance container engine for accelerated networking
- CCE Autopilot — serverless Kubernetes (manages underlying nodes automatically)
- UCS (Ubiquitous Cloud Native Service) — consistent management across public, private, and edge clouds

Huawei Cloud was named a Leader in the 2025 Gartner Magic Quadrant for Container Management.

---

#### Serverless Architecture — FunctionGraph

In serverless, developers write only code logic. The platform handles all infrastructure.

| Characteristic | Detail |
|---|---|
| Minimum maintenance | No server provisioning, patching, or capacity planning |
| Pay per task | Billed on actual execution time and resource consumption — not reserved capacity |
| Auto scaling | Scales from zero to thousands of concurrent executions automatically |
| Event-driven | Triggered by cloud service events, HTTP requests, or scheduled timers |
| Function flow | Complex workflows built by chaining multiple functions |
| Microservices | Each function can represent a discrete microservice |

**Key exam point:** "Serverless" means developers don't manage servers — physical/virtual servers still exist in the underlying infrastructure, managed transparently by Huawei Cloud. Serverless = abstracted away, not eliminated.

**Example — Image Processing Pipeline (FunctionGraph):**
1. Smartphone uploads image to OBS source bucket
2. SMN (Simple Message Notification) triggers FunctionGraph
3. Image recognition function processes the image
4. Flow orchestration chains to image compression function
5. Compressed thumbnail stored in OBS thumbnail bucket
6. Metadata persisted in GeminiDB

---

#### Data Governance — DataArts Studio

DataArts Studio is Huawei Cloud's one-stop data governance center for end-to-end data lifecycle management.

| Component | Function |
|---|---|
| DataArts Migration | Real-time ingestion, offline migration, third-party tool integration |
| DataArts Architecture | Data modeling and architecture design |
| DataArts Factory | Data processing workflow development, orchestration, and scheduling |
| DataArts Quality | Data quality rules, checks, and reports |
| DataArts Catalog | Data lineage tracking and global asset discovery |
| DataArts Security | Permissions management, privacy controls, audit |
| DataArts DataService | API development and publishing for data-as-a-service |

**Supporting infrastructure:**
- LakeFormation — lakehouse combining data lake + data warehouse benefits
- MRS (MapReduce Service) — cloud native data lake for distributed processing
- GaussDB(DWS) — enterprise data warehouse for analytical queries
- GES (Graph Engine Service) — graph database for relationship-heavy analysis
- CSS (Cloud Search Service) — full-text search and log analytics

**Stream vs. Batch Processing:**

| Type | Services | Use Case |
|---|---|---|
| Stream Processing | DIS, DLI | Real-time responses; live data streams |
| Batch Processing | MRS, GaussDB(DWS), OBS | Delayed responses acceptable; static reports; business insights |

---

#### AI — ModelArts and Pangu

**ModelArts** is Huawei Cloud's full-stack, full-process, full-scenario AI development platform.

| Component | Capabilities |
|---|---|
| Data Management | Datasets, online labeling, auto labeling, team labeling, feature analysis |
| Training Platform | Notebook, ML Studio, algorithm management, training jobs, model evaluation |
| Inference Platform | Model management, compression, edge inference, real-time/batch inference |
| AI Gallery | Community repository of models, datasets, and algorithms |

**ExeML (Automated ML)** — rapid model building for: image classification, object detection, predictive analytics, sound classification, text classification.

**Compute infrastructure:**
- x86 — general-purpose workloads
- GPU — deep learning training
- Kunpeng 920 — Huawei ARM-based processor (energy-efficient)
- Ascend 910 — Huawei AI training processor (large-scale model training)
- Ascend 310 — Huawei AI inference processor (edge and real-time inference)

**Supported AI engines:** TensorFlow, PyTorch, MXNet, Caffe, Keras (open-source) + MindSpore, MoXing (Huawei-developed)

**Key performance metrics:**
- 100+ pre-trained algorithms across 9 categories
- Training speed 10x faster with optimized compute
- Data labeling 5x more efficient with auto-labeling
- Knowledge graphs constructed within seconds

**Pangu Models** — general pre-trained models for inclusive AI:
- CV Backbone — vision models (image/video understanding)
- NLP Backbone — language models (text understanding/generation)
- MM Backbone — multimodal models (vision + language combined)

---

#### Huawei Cloud Business Transformation Value

| Principle | Description |
|---|---|
| Comprehensive | Full-stack services: compute, storage, networking, AI, big data, app development |
| Secure and Trustworthy | Consistent security across 200+ services; global compliance certifications |
| Cost-Effective | Pay-per-use, reserved instances, serverless billing; storage-compute decoupling reduces TCO |
| Easy-to-Use | Intuitive consoles, one-click deployments, integrated toolchains |

---

### Exam Questions

#### True/False Questions

**TF-8-1**
**Statement:** In a serverless architecture, developers do not need to configure or manage servers. This means there are no physical or virtual servers in the serverless environment.
**Answer:** False
**Explanation:** "Serverless" refers to the developer experience — servers are abstracted away, not eliminated. Physical and virtual servers still exist in the underlying infrastructure, managed transparently by Huawei Cloud. Developers simply don't interact with them.

**TF-8-2**
**Statement:** FunctionGraph is a service that supports serverless architecture.
**Answer:** True
**Explanation:** FunctionGraph is Huawei Cloud's Function-as-a-Service (FaaS) offering. Developers upload code triggered by events without managing any servers. It auto-scales to zero when idle and bills per execution.

**TF-8-3**
**Statement:** FunctionGraph in Huawei Cloud is suitable for operations that require physical hardware.
**Answer:** False
**Explanation:** FunctionGraph is serverless — developers have zero access to or control over underlying hardware. For workloads requiring physical hardware, use BMS instead.

**TF-8-4**
**Statement:** FunctionGraph supports serverless architecture.
**Answer:** True
**Explanation:** FunctionGraph is Huawei Cloud's FaaS service. It supports event-driven, serverless execution with automatic scaling, pay-per-invocation billing, and multiple runtimes (Node.js, Python, Java, Go).

**TF-8-5**
**Statement:** You can deploy both containerized applications and server-based applications using Application Orchestration Service (AOS).
**Answer:** True
**Explanation:** AOS is a resource orchestration service that uses templates to automate deployment and management of cloud resources. It supports both traditional server-based applications on ECS and containerized applications on CCE.

---

#### Choice Questions

**SC-8-1 (Q41 / Q55 / Q71)**
**Question:** Which Huawei Cloud service is best suited for applications that require serverless architecture?
- A. BMS (Bare Metal Server)
- B. FunctionGraph
- C. EVS (Elastic Volume Service)
- D. CCE (Cloud Container Engine)

**Answer:** B — FunctionGraph
**Explanation:** FunctionGraph is Huawei Cloud's serverless compute service for event-driven, stateless functions. BMS (A) provides physical hardware. EVS (C) is block storage. CCE (D) is managed Kubernetes — container-based, not serverless.

**SC-8-2**
**Question:** Which of the following correctly describes the difference between CCE and CCI?
- A. CCE is serverless; CCI requires node management
- B. CCE is managed Kubernetes requiring node configuration; CCI is serverless containers with no infrastructure management
- C. Both are identical services with different names
- D. CCI is for virtual machines; CCE is for physical servers

**Answer:** B
**Explanation:** CCE (Cloud Container Engine) is a fully managed Kubernetes service where you still configure and manage worker nodes. CCI (Cloud Container Instance) is serverless — you run containers without managing any underlying infrastructure, paying only per use.

**SC-8-3**
**Question:** In the CodeArts DevOps toolchain, which service handles automated CI/CD pipeline orchestration?
- A. CodeArts Repo
- B. CodeArts Check
- C. CodeArts Pipeline
- D. CodeArts Build

**Answer:** C — CodeArts Pipeline
**Explanation:** CodeArts Pipeline provides visualized CI/CD orchestration with GitOps integration and built-in security/quality gates. Repo (A) manages source code. Check (B) performs static analysis. Build (D) compiles and packages code.

**SC-8-4**
**Question:** Which DataArts Studio component is responsible for tracking data lineage and providing a global view of all data assets?
- A. DataArts Factory
- B. DataArts Quality
- C. DataArts Catalog
- D. DataArts Migration

**Answer:** C — DataArts Catalog
**Explanation:** DataArts Catalog provides data lineage tracking and a global view of all data assets across the organization. Factory (A) handles processing workflows. Quality (B) ensures data accuracy. Migration (D) handles data ingestion.

**SC-8-5**
**Question:** Which Huawei AI processor is designed specifically for large-scale model training?
- A. Kunpeng 920
- B. Ascend 310
- C. Ascend 910
- D. x86

**Answer:** C — Ascend 910
**Explanation:** Ascend 910 is Huawei's AI training processor for large-scale model training. Ascend 310 (B) is for AI inference (edge and real-time). Kunpeng 920 (A) is an ARM-based processor for energy-efficient general computing. x86 (D) is for general-purpose workloads.

---

### Practice Questions

**PQ-1**
**Question:** A developer wants to build an image processing pipeline that automatically triggers when a user uploads a photo to OBS, processes it, and stores the result — without managing any servers. Which service should they use?
- A. CCE (Cloud Container Engine)
- B. BMS (Bare Metal Server)
- C. FunctionGraph
- D. ECS with Auto Scaling

**Answer:** C — FunctionGraph
**Explanation:** FunctionGraph is event-driven and serverless — it can be triggered by OBS upload events, execute the processing logic, and scale automatically. No server management required. CCE (A) requires Kubernetes node management. BMS (B) is physical hardware. ECS with Auto Scaling (D) still requires server management.

---

**PQ-2**
**Question:** A company wants to migrate its monolithic application to the cloud. They want to keep the existing application running while gradually building new microservices alongside it. Which Cloud Native 2.0 principle supports this approach?
- A. You must rebuild everything from scratch before going cloud native
- B. Legacy and cloud native applications can co-exist and integrate seamlessly
- C. Microservices must replace all legacy systems before any cloud native benefits are realized
- D. Cloud Native 2.0 only supports containerized applications

**Answer:** B
**Explanation:** Cloud Native 2.0 explicitly supports co-existence of legacy and new applications. Enterprises don't need to rebuild everything — they can run existing applications alongside new cloud native services, reducing migration risk and accelerating time-to-value.

---

**PQ-3**
**Question:** Which of the following correctly describes the billing model for FunctionGraph?
- A. Fixed monthly fee based on reserved capacity
- B. Billed per execution based on actual function execution time and resource consumption
- C. Billed per server hour, same as ECS
- D. Free of charge for all workloads

**Answer:** B
**Explanation:** FunctionGraph uses pay-per-execution billing — you pay only for actual function invocations and the compute resources consumed during execution. There is no charge when functions are idle (scales to zero). This is fundamentally different from ECS, which bills per server hour regardless of utilization.

---

**PQ-4**
**Question:** What is the key difference between stream processing and batch processing in big data analytics?
- A. Stream processing uses OBS; batch processing uses DIS
- B. Stream processing provides real-time responses to live data; batch processing handles delayed analysis of stored data
- C. Batch processing is faster than stream processing
- D. They are the same — both process data in real time

**Answer:** B
**Explanation:** Stream processing (DIS, DLI) handles live data streams requiring real-time responses — e.g., fraud detection, live dashboards. Batch processing (MRS, GaussDB(DWS)) handles large volumes of stored data where delayed responses are acceptable — e.g., overnight reports, historical analysis.

---

**PQ-5**
**Question:** A team needs to implement "shift left" security in their development pipeline. Which CodeArts service provides automated security scanning during the build process?
- A. CodeArts Repo
- B. CodeArts Check
- C. CodeArts Deploy
- D. CodeArts TestPlan

**Answer:** B — CodeArts Check
**Explanation:** CodeArts Check provides AI-powered static code analysis for both quality and security issues. "Shift left" means catching security vulnerabilities early in development (during code writing/review) rather than at deployment. CodeArts Pipeline also enforces security gates, but Check is the specific scanning service.

---

**PQ-6**
**Question:** Which of the following is TRUE about containers compared to virtual machines?
- A. Containers have longer startup times than VMs
- B. Containers require a full OS per instance
- C. Containers share the host OS kernel, resulting in lower resource overhead
- D. Containers provide hardware-level isolation

**Answer:** C
**Explanation:** Containers share the host OS kernel, which means they have much lower resource overhead than VMs (which each run a full OS). This allows higher density (more containers per host), faster startup (seconds vs. minutes), and more efficient resource utilization. VMs provide hardware-level isolation (D); containers provide process-level isolation.

---

**PQ-7**
**Question:** ModelArts' ExeML feature is designed for which type of user?
- A. Expert data scientists who need full control over model architecture
- B. Users who need to build ML models rapidly without deep ML expertise
- C. Only users with Ascend hardware
- D. Database administrators managing GaussDB

**Answer:** B
**Explanation:** ExeML (Automated Machine Learning) is designed for rapid model building with minimal ML expertise. Users provide labeled data and ExeML automatically selects algorithms, tunes hyperparameters, and trains models. Expert users have access to Notebook, ML Studio, and custom training jobs for full control.

---

**PQ-8**
**Question:** What are the four stages of digital transformation service maturity in order?
- A. AI → Data → Operations → Development
- B. Function Development → Stable Operations → Data Accumulation → Intelligent Insights
- C. Infrastructure → Platform → Application → Intelligence
- D. Migration → Optimization → Innovation → Transformation

**Answer:** B
**Explanation:** The four stages progress from building basic capabilities (Function Development), to reliable delivery (Stable Operations), to building data assets (Data Accumulation), to deriving AI-driven insights (Intelligent Insights). Each stage builds on the previous one.

---

**PQ-9**
**Question:** Which Huawei Cloud service provides consistent management of cloud native applications across public cloud, private cloud, and edge environments?
- A. CCE (Cloud Container Engine)
- B. CCI (Cloud Container Instance)
- C. UCS (Ubiquitous Cloud Native Service)
- D. AOS (Application Orchestration Service)

**Answer:** C — UCS (Ubiquitous Cloud Native Service)
**Explanation:** UCS provides consistent management of cloud native applications across public, private, and edge clouds — a unified control plane for hybrid and multi-cloud container workloads. CCE (A) is managed Kubernetes on Huawei public cloud. CCI (B) is serverless containers. AOS (D) handles resource orchestration for deployments.

---

**PQ-10**
**Question:** A company's data team needs to ensure data quality, track where data came from (lineage), and expose processed data as APIs for other teams. Which DataArts Studio components address these three needs?
- A. DataArts Quality + DataArts Catalog + DataArts DataService
- B. DataArts Migration + DataArts Factory + DataArts Architecture
- C. DataArts Security + DataArts Quality + DataArts Migration
- D. DataArts Factory + DataArts Catalog + DataArts Architecture

**Answer:** A — DataArts Quality + DataArts Catalog + DataArts DataService
**Explanation:** DataArts Quality handles data quality rules and checks. DataArts Catalog provides data lineage tracking and asset discovery. DataArts DataService enables API development and publishing for exposing data as services. Each component maps directly to one of the three requirements.
