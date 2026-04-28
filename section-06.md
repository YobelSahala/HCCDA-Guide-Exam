# Section 6: Security Services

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
