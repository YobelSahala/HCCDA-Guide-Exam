# Section 3: Storage Services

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
