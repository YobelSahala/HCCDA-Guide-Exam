# Section 2: Compute Services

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
