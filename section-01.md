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
