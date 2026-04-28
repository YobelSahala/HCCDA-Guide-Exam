# Section 8: Cloud Native and Transformation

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
