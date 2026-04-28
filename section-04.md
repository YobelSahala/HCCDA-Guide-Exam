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
