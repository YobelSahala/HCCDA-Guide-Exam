## Section 7: Elastic Cloud Services for Distributed Deployment

---

### Key Concepts

#### Scalability: Scale Up vs. Scale Out

| Aspect | Scale Up (Vertical) | Scale Out (Horizontal) |
|--------|--------------------|-----------------------|
| Approach | Increase single server capacity (e.g., 4 vCPU → 64 vCPU) | Add more servers to distribute load |
| Advantages | Simple, no coordination needed | Unlimited scalability, higher availability |
| Disadvantages | Hardware limits; creates bottlenecks | Requires coordination; only works for stateless apps |
| Best for | Small-scale, predictable load | Large-scale distributed, cloud-native apps |

Scale out (horizontal) is the preferred approach for cloud-native applications. Scalable applications can save more than 70% of daily resources compared to static provisioning during traffic surges.

**Distributed system benefits:**
- Huge resource pool (aggregate resources from multiple servers)
- Robust load balancing (stable performance through even distribution)
- Better fault recovery (system continues if one node fails)

---

#### Building Scalable Applications: 3-Step Process

| Step | Service | Purpose |
|------|---------|---------|
| 1 | ELB (Elastic Load Balance) | Distribute traffic to multiple servers |
| 2 | Cloud Eye | Know when to scale (monitoring + alarms) |
| 3 | Auto Scaling | Scale resources automatically when needed |

These three services form a closed-loop system: **monitor → alert → scale**.

---

#### ELB (Elastic Load Balance)

Automatically distributes incoming traffic across multiple backend servers. Eliminates single points of failure (SPOFs).

**ELB Component Hierarchy:**

```
Load Balancer (1)
    └── Listener (n) — protocol/port + forwarding rules
            └── Backend Server Group (n) — servers + algorithm + health check
```

**Load Balancing Algorithms:**

| Algorithm | How It Works | Best For |
|-----------|-------------|----------|
| Weighted Round Robin | Sequential distribution based on server weights | Servers with similar capabilities, different capacities |
| Weighted Least Connections | Routes to server with fewest active connections (weighted) | Varying request processing times |
| Source IP Hash | Same source IP always routes to same backend server | Session persistence without cookies |

**Health Checks:**
- TCP: ELB connects to a specific port — if connection succeeds, server is healthy
- HTTP: ELB sends request to a specific page — if 2xx response, server is healthy
- Best practice: use a dedicated health check page, not the main application page

**ELB supports Layer 4 (TCP/UDP) and Layer 7 (HTTP/HTTPS) load balancing.**

**ELB Configuration Steps:**
1. Create a Load Balancer (select type, configure network)
2. Add a Listener (set protocol/port, forwarding policies)
3. Add a Backend Server Group (select algorithm, configure health check)

---

#### Cloud Eye

Multi-dimensional resource monitoring service. Collects cloud resource metrics in real time.

- Monitors ECS, EVS, VPC, RDS, and many other services
- Configurable alarm rules — notify via email or SMS when thresholds are crossed
- Dashboards for metric visualization
- Integrates with Auto Scaling to trigger scaling policies automatically
- Cloud Eye APIs can be integrated into third-party applications

**Key point:** Cloud Eye is a monitoring and alerting platform — it does NOT directly control or manage cloud services. It collects data and raises alarms; other services (like Auto Scaling) act on those alarms.

**Monitored ECS metrics:** CPU utilization, memory usage, disk read/write IOPS, network inbound/outbound traffic.

---

#### Auto Scaling (AS)

Automatically adjusts ECS and bandwidth resources based on pre-configured scaling policies.

**Scaling Policy Types:**

| Policy Type | Trigger | Use Case |
|-------------|---------|----------|
| Dynamic (Alarm-based) | Cloud Eye metric crosses threshold (e.g., CPU > 80%) | Unpredictable, reactive scaling |
| Scheduled | Specific date and time | Regular, predictable patterns (e.g., daily peak hours) |

**Auto Scaling Setup (3 steps):**
1. Create a Scaling Template — defines new ECS instance configuration (from scratch or clone existing ECS)
2. Create a Scaling Group — defines min/max instances, VPC/subnet, associated load balancer
3. Create a Scaling Policy — defines when and how to scale (scheduled or alarm-based)

**Auto Scaling capabilities:**
- Creates or deletes ECS instances across AZs
- Automatically identifies and replaces unhealthy instances
- Works with ELB to distribute traffic across healthy instances
- Supports both scale-out (add instances) and scale-in (remove idle instances)

**Application scenarios:**
- Heavy-traffic forums: dynamic scaling based on CPU/memory metrics
- Livestreaming: scheduled scaling during broadcast hours (e.g., 14:00–16:00 daily)
- E-commerce promotions: automatic resource addition within minutes during traffic surges

---

#### Typical Scalable Architecture

```
Internet → ELB → [ECS-1, ECS-2, ECS-3, ...]
                        ↑
              Cloud Eye monitors metrics
                        ↓
              Auto Scaling adds/removes ECS
```

---

### Exam Questions

#### True/False Questions

**Q6** — Auto Scaling can only be started manually; automatic scaling cannot be done.
**Answer: False**
AS supports alarm-based (Cloud Eye thresholds), scheduled, and periodic automatic triggers. Manual is just one option among several.

---

**Q36** — Auto Scaling can only be triggered manually.
**Answer: False**
Same concept. Automatic triggers (alarm, scheduled, periodic) are the primary use case for Auto Scaling.

---

**Q67** — In addition to saving costs and maintaining the desired performance, elastic design improves reliability.
**Answer: True**
Elastic design (Auto Scaling + ELB) improves reliability by automatically replacing unhealthy instances, distributing traffic across multiple servers, and scaling across AZs. If one instance or AZ fails, the system automatically compensates.

---

**Q68** — You can deploy both containerized applications and server-based applications using Application Orchestration Service (AOS).
**Answer: True**
AOS is a resource orchestration service that uses templates to automate deployment and management of cloud resources. It supports both traditional server-based applications on ECS and containerized applications on CCE.

---

**Q70** — If there are not enough servers, you can increase server quotas or upgrade the specifications of existing servers.
**Answer: True**
Quota increases can be requested via console or support tickets. Existing ECS instances can be resized (vertical scaling). Auto Scaling handles horizontal scaling automatically.

---

#### Single Choice — Compute/Scaling

**Q38** — What triggers Auto Scaling automatically?
**Answer: B) Sudden increases in CPU, memory, and network traffic usage**
Auto Scaling triggers based on Cloud Eye resource utilization metrics. Server temperature is not a supported metric.

---

**Q69** — Auto Scaling trigger criteria?
**Answer: B) Based on resource usage such as processor, memory, and network traffic**
AS monitors multiple resource metrics via Cloud Eye. Not limited to CPU only, doesn't require manual intervention.

---

#### Multi-Answer

**MA-2** — Which of the following benefits can a distributed system provide?
- A. A huge resource pool using cloud computing
- B. Balanced request pressure for stable performance
- C. Better fault recovery when an error occurs
- D. A loosely coupled system

**Answer: A, B, C**
Distributed systems pool resources across multiple nodes (A), use load balancing to distribute requests evenly (B), and improve fault tolerance by replacing failed nodes automatically (C). Option D is incorrect — distributed systems don't inherently provide loose coupling; they require coordination between nodes.

---

**MA-8** — Which methods can ELB use to check backend server health?
- A. Ping the backend server
- B. Establish a TCP connection with the specified port
- C. Send an HTTP request to the specified port
- D. Check the power supply and host status

**Answer: B, C**
ELB health checks work at the network/application level: TCP health checks establish a connection to a specific port (B), and HTTP health checks send a request and verify a 2xx response code (C). ELB cannot ping servers (A) — ICMP ping is not supported. ELB has no access to physical hardware status (D).

---

### Practice Questions

**PQ-1** — A livestreaming platform broadcasts popular content every day from 20:00 to 22:00. Traffic outside these hours is minimal. Which Auto Scaling policy type is most appropriate?

- A. Dynamic (alarm-based) scaling
- B. Scheduled scaling
- C. Manual scaling
- D. No scaling needed

**Answer: B**
Scheduled scaling is proactive — it scales resources ahead of time based on known patterns. Since the traffic spike is predictable (daily 20:00–22:00), scheduled scaling is more appropriate than reactive alarm-based scaling, which would only respond after the spike has already begun.

---

**PQ-2** — An ELB listener is configured with Weighted Round Robin. Server A has weight 3 and Server B has weight 1. How will 8 requests be distributed?

- A. 4 requests to A, 4 requests to B
- B. 6 requests to A, 2 requests to B
- C. 8 requests to A, 0 requests to B
- D. 3 requests to A, 1 request to B, then repeat

**Answer: B**
Weighted Round Robin distributes requests proportionally to weights. With weights 3:1, Server A receives 75% of traffic and Server B receives 25%. For 8 requests: 6 to A, 2 to B.

---

**PQ-3** — What is the correct order of the three-step process to build a scalable application on Huawei Cloud?

- A. Auto Scaling → Cloud Eye → ELB
- B. Cloud Eye → ELB → Auto Scaling
- C. ELB → Cloud Eye → Auto Scaling
- D. ELB → Auto Scaling → Cloud Eye

**Answer: C**
Step 1: ELB distributes traffic to multiple servers. Step 2: Cloud Eye monitors metrics and knows when to scale. Step 3: Auto Scaling acts on Cloud Eye alarms to add or remove resources.

---

**PQ-4** — An Auto Scaling group has a minimum of 2 instances and a maximum of 10. Currently 4 instances are running with CPU at 90%. An alarm-based policy triggers scale-out by adding 3 instances. How many instances will be running after scaling?

- A. 3
- B. 7
- C. 10
- D. 13

**Answer: B**
4 current + 3 added = 7 instances. This is within the min (2) and max (10) bounds of the scaling group, so the scale-out proceeds normally.

---

**PQ-5** — Which ELB load balancing algorithm should you use for an application that requires users to always be routed to the same backend server (session persistence) without using cookies?

- A. Weighted Round Robin
- B. Weighted Least Connections
- C. Source IP Hash
- D. Random

**Answer: C**
Source IP Hash routes requests from the same source IP address to the same backend server. This provides session persistence without requiring cookie-based sticky sessions.

---

**PQ-6** — Cloud Eye detects that an ECS instance's CPU has been at 95% for 5 minutes. What happens next in a properly configured scalable architecture?

- A. Cloud Eye automatically adds a new ECS instance
- B. Cloud Eye sends an alarm; Auto Scaling responds by adding a new ECS instance
- C. ELB stops routing traffic to the overloaded instance
- D. The ECS instance automatically upgrades its CPU specifications

**Answer: B**
Cloud Eye is a monitoring and alerting platform — it does NOT directly manage resources. It sends an alarm when the threshold is crossed. Auto Scaling receives the alarm and responds by adding a new ECS instance according to the configured scaling policy.

---

**PQ-7** — What is the key difference between dynamic (alarm-based) and scheduled Auto Scaling policies?

- A. Dynamic scaling is more expensive than scheduled scaling
- B. Dynamic scaling is reactive (responds to current metrics); scheduled scaling is proactive (scales ahead of time)
- C. Scheduled scaling can only scale out; dynamic scaling can scale both in and out
- D. Dynamic scaling requires manual approval; scheduled scaling is fully automatic

**Answer: B**
Dynamic scaling reacts to real-time Cloud Eye metrics — it responds after a threshold is crossed. Scheduled scaling is proactive — it scales resources at a predefined time before the load arrives.

---

**PQ-8** — An e-commerce company wants to ensure their checkout service remains available even if one backend server fails. Which combination of services achieves this?

- A. ELB alone
- B. Auto Scaling alone
- C. ELB + Auto Scaling + Cloud Eye
- D. Cloud Eye alone

**Answer: C**
ELB distributes traffic and routes around failed servers via health checks. Cloud Eye monitors metrics and triggers alarms. Auto Scaling replaces unhealthy instances automatically. Together they ensure continuous availability.

---

**PQ-9** — In the ELB component hierarchy, which component defines the protocol, port, and forwarding rules for incoming traffic?

- A. Load Balancer
- B. Listener
- C. Backend Server Group
- D. Health Check

**Answer: B**
The Listener defines the protocol (HTTP/HTTPS/TCP/UDP), port, and forwarding rules (domain name, URL path, HTTP headers). The Load Balancer is the top-level resource; the Backend Server Group contains the actual servers.

---

**PQ-10** — A company's application has unpredictable traffic spikes throughout the day. Which billing mode for ECS instances in an Auto Scaling group minimizes cost while handling spikes?

- A. Yearly/Monthly for all instances
- B. Pay-per-use for Auto Scaling instances; Yearly/Monthly for baseline instances
- C. Spot Pricing for all instances
- D. Reserved Instances for all instances

**Answer: B**
The best practice is to use Yearly/Monthly (or Reserved Instances) for the baseline capacity that always runs, and Pay-per-use for the Auto Scaling instances that are added during spikes and removed when idle.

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
