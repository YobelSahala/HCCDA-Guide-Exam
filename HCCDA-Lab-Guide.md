# HCCDA Lab Exam Guide

> Hands-on lab exercises for the HCCDA – Tech Essentials certification exam.
> Duration: 90 minutes | Region: AP-Singapore | Billing: Pay-per-use only

## Table of Contents

- [Exam Instructions](#exam-instructions)
- [Exercise 1: Basic Network Configuration and Cloud Resource Purchase](#exercise-1-basic-network-configuration-and-cloud-resource-purchase)
  - [Task 1: Creating a VPC, Subnet, and Security Group (5 pts)](#task-1-creating-a-vpc-subnet-and-security-group-5-pts)
  - [Task 2: Purchasing and Logging In to an ECS (5 pts)](#task-2-purchasing-and-logging-in-to-an-ecs-5-pts)
  - [Task 3: Installing Apache and Creating an Image (10 pts)](#task-3-installing-apache-and-creating-an-image-10-pts)
- [Exercise 2: Storage Cloud Services](#exercise-2-storage-cloud-services)
  - [Task 1: Purchasing and Mounting an EVS Disk (10 pts)](#task-1-purchasing-and-mounting-an-evs-disk-10-pts)
  - [Task 2: Creating an OBS Bucket and Uploading a File (10 pts)](#task-2-creating-an-obs-bucket-and-uploading-a-file-10-pts)
- [Exercise 3: Elastic Load Balance (ELB)](#exercise-3-elastic-load-balance-elb)
  - [Task 1: Implementing Load Balancing (10 pts)](#task-1-implementing-load-balancing-10-pts)
- [Important Reminders](#important-reminders)

---

## Exam Instructions

### Before You Start

- The platform automatically records your exam desktop for score tracing
- You can hide tutorials by clicking the arrow on the left side
- Use the Full Screen icon in the upper right corner for better visibility

### Login

- The Huawei Cloud console auto-logs in on first browser open
- If auto-login fails, click "IAM User" and enter the lab account/password provided by the system

### Critical Rules

- **DO NOT** use your personal Huawei Cloud account — you won't earn points and resource fees are non-refundable
- **ALL resources** must be purchased in **AP-Singapore**
- **ONLY use pay-per-use** billing mode
- Follow exact resource specifications — wrong specs = automatic deletion
- Do NOT purchase yearly/monthly resources

---

## Exercise 1: Basic Network Configuration and Cloud Resource Purchase

### Task 1: Creating a VPC, Subnet, and Security Group (5 pts)

**Objective:** Create a VPC with a subnet in the specified CIDR block and configure a security group.

**Parameters:**

| Parameter | Value |
|-----------|-------|
| Region | AP-Singapore |
| VPC Name | `vpc-test` |
| IPv4 CIDR Block | `192.168.0.0/16` |
| Subnet Name | `subnet-test` |
| Subnet CIDR Block | `192.168.2.0/24` |
| Security Group | `sg-test` |

**Steps:**

1. Navigate to **VPC Console** > **Virtual Private Clouds** > **Create VPC**
2. Set the VPC name to `vpc-test` and CIDR to `192.168.0.0/16`
3. Configure the default subnet as `subnet-test` with CIDR `192.168.2.0/24`
4. Click **Create Now**
5. Navigate to **Security Groups** > **Create Security Group**
6. Name it `sg-test` and associate it with `vpc-test`
7. Add inbound rules as needed for subsequent tasks (SSH port 22, HTTP port 80, custom port 8889)

**Why this matters:** VPC is the foundation of your cloud network. The `/16` VPC CIDR gives you 65,536 addresses, while the `/24` subnet provides 256 addresses within that range. Security groups act as virtual firewalls controlling traffic to your instances.

---

### Task 2: Purchasing and Logging In to an ECS (5 pts)

**Objective:** Purchase an ECS and successfully log in to it.

**Parameters:**

| Parameter | Value |
|-----------|-------|
| Billing Mode | Pay-per-use |
| Region | AP-Singapore |
| AZ | Random or specified |
| Specifications | `s6.large.2` (if sold out, change AZ) |
| Image | Huawei Cloud EulerOS 2.0 Standard 64 bit |
| System Disk | High I/O, 40 GiB |
| Data Disk | High I/O, 40 GiB |
| Protection | None |
| VPC | `vpc-test` |
| Security Group | `sg-test` |
| EIP | Auto assign |
| EIP Type | Dynamic BGP |
| Billed By | Traffic |
| Bandwidth | 5 Mbit/s |
| ECS Name | `ecs-test` |
| Login Mode | Password |
| Quantity | 1 |

**Steps:**

1. Navigate to **ECS Console** > **Create ECS**
2. Select **Pay-per-use** billing
3. Choose `s6.large.2` instance type (2 vCPUs, 4 GB RAM)
   - `s6` = general-purpose 6th gen, `large` = size, `.2` = memory-to-vCPU ratio of 2
   - If sold out in your AZ, try a different AZ
4. Select **Huawei Cloud EulerOS 2.0 Standard 64 bit** image
5. Add system disk (High I/O, 40 GiB) and data disk (High I/O, 40 GiB)
6. Under Network, select `vpc-test`, `subnet-test`, and `sg-test`
7. Enable **Auto assign** EIP with Dynamic BGP, billed by traffic, 5 Mbit/s
8. Set ECS name to `ecs-test`, choose **Password** login, set a strong password
9. Confirm and create
10. Once running, SSH into the ECS:

```bash
ssh root@<EIP_ADDRESS>
```

**Why this matters:** This tests your ability to provision compute resources with proper networking. The `s6.large.2` naming convention is important for the exam — understand each segment (family.size.ratio).

---

### Task 3: Installing Apache and Creating an Image (10 pts)

**Objective:** Install Apache (httpd) on the ECS and create a private image from it.

**Steps:**

1. SSH into the ECS:

```bash
ssh root@<EIP_ADDRESS>
```

2. Install Apache:

```bash
yum -y install httpd
```

3. Start the Apache service:

```bash
systemctl start httpd
```

4. Enable Apache to start on boot:

```bash
systemctl enable httpd
```

5. Verify Apache is running by visiting `http://<EIP_ADDRESS>` in your browser — you should see the default Apache page

6. Create a private image from the ECS:
   - Navigate to **IMS Console** > **Create Image**
   - Set parameters:

| Parameter | Value |
|-----------|-------|
| Image Type | System disk image |
| Source | ECS |
| ECS | `ecs-test` |
| Image Name | `image-test` |

7. Wait for the image creation to complete

**Why this matters:** Private images capture the entire OS + installed software state. This `image-test` will be reused in Exercise 3 to quickly deploy additional servers with Apache pre-installed — demonstrating the power of image-based provisioning.

---

## Exercise 2: Storage Cloud Services

### Task 1: Purchasing and Mounting an EVS Disk (10 pts)

**Objective:** Purchase an EVS disk, attach it to the ECS, partition it, format it, and mount it.

**EVS Parameters:**

| Parameter | Value |
|-----------|-------|
| Disk Name | `volume-test` |
| Disk Type | High I/O |
| Size | 10 GB |
| AZ | Same as `ecs-test` |

**Steps:**

#### Step 1: Purchase and Attach the EVS Disk

1. Navigate to **EVS Console** > **Create Disk**
2. Create `volume-test` (High I/O, 10 GB) in the same AZ as your ECS
3. Attach the disk to `ecs-test`

#### Step 2: Partition the Disk

SSH into the ECS and verify the new disk is visible:

```bash
fdisk -l
```

You should see three disks:
- `/dev/vda` — system disk (40 GB)
- `/dev/vdb` — data disk from ECS creation (40 GB)
- `/dev/vdc` — the new EVS disk (10 GB)

Start partitioning:

```bash
fdisk /dev/vdc
```

Interactive commands:
1. Type `n` → Enter (create new partition)
2. Type `p` → Enter (primary partition)
3. Type `1` → Enter (partition number 1)
4. Press Enter (accept default first sector: 2048)
5. Press Enter (accept default last sector: 20971519)
6. Type `p` → Enter (verify partition details)
7. Type `w` → Enter (write and exit)

> If you make a mistake, type `q` to quit without saving.

#### Step 3: Sync and Format

Sync the partition table:

```bash
partprobe
```

Format with ext4 filesystem:

```bash
mkfs -t ext4 /dev/vdc1
```

Wait for formatting to complete.

#### Step 4: Mount the Partition

Create a mount point:

```bash
mkdir /mnt/sdc
```

Mount the partition:

```bash
mount /dev/vdc1 /mnt/sdc
```

#### Step 5: Verify (Scoring Point)

```bash
df -TH
```

You should see `/dev/vdc1` mounted on `/mnt/sdc` with ext4 filesystem and ~10 GB capacity.

**Why this matters:** This exercise tests the full EVS lifecycle — purchase, attach, partition, format, mount. In production, you'd also add the mount to `/etc/fstab` for persistence across reboots, but the exam doesn't require that.

---

### Task 2: Creating an OBS Bucket and Uploading a File (10 pts)

**Objective:** Create an OBS bucket and upload a test file.

**Steps:**

1. On your local PC, create a text file named `obs-test.txt` (any content)

2. Navigate to **OBS Console** > **Create Bucket** with these parameters:

| Parameter | Value |
|-----------|-------|
| Region | AP-Singapore |
| Bucket Name | `hw-<your-custom-name>` (must start with `hw-`) |
| Data Redundancy | Multi-AZ storage |
| Default Storage Class | Standard |
| Bucket Policy | Private |

3. Open the created bucket
4. Click **Upload Object** > select `obs-test.txt` > **Upload**
5. Verify the file appears in the bucket's object list

**Why this matters:** OBS bucket naming is globally unique and must follow naming rules (lowercase, start with a letter/number). Multi-AZ redundancy stores data across multiple AZs for 12-nines durability. The Private policy means only the bucket owner can access objects by default.

---

## Exercise 3: Elastic Load Balance (ELB)

### Task 1: Implementing Load Balancing (10 pts)

**Objective:** Set up ELB to distribute traffic across three ECS instances running Apache, so refreshing the browser shows responses from SERVER1, SERVER2, and SERVER3 in rotation.

**Steps:**

#### Step 1: Create Two Additional ECS Instances

1. Navigate to **IMS Console**, find `image-test`
2. Click **Create ECS** from the image
3. Create **2 new ECS instances** with the same specs as `ecs-test`:
   - Same VPC (`vpc-test`), security group (`sg-test`)
   - No additional data disks needed
   - Auto-assign EIPs
   - Name them `ecs-test2` and `ecs-test3` (or similar)

#### Step 2: Configure Apache on All Three Servers

SSH into each ECS and verify Apache is running:

```bash
ps -ef | grep httpd
```

If not running, start it:

```bash
systemctl start httpd
```

Create unique index pages on each server. On **ecs-test** (SERVER1):

```bash
echo "SERVER1" > /var/www/html/index.html
```

On **ecs-test2** (SERVER2):

```bash
echo "SERVER2" > /var/www/html/index.html
```

On **ecs-test3** (SERVER3):

```bash
echo "SERVER3" > /var/www/html/index.html
```

#### Step 3: Enable Port 8889

On each ECS, configure Apache to also listen on port 8889. Edit the config:

```bash
echo "Listen 8889" >> /etc/httpd/conf/httpd.conf
systemctl restart httpd
```

Also ensure the security group `sg-test` allows inbound TCP on ports **8881** and **8889**.

#### Step 4: Create the ELB Load Balancer

Navigate to **ELB Console** > **Create Load Balancer**:

| Parameter | Value |
|-----------|-------|
| Type | Shared |
| Region | AP-Singapore |
| Network Type | Public IPv4 network |
| VPC | `vpc-test` |
| EIP | New EIP |
| EIP Type | Dynamic BGP |
| Billed By | Bandwidth |
| Bandwidth | 1 Mbit/s |
| Name | `elb-test` |

#### Step 5: Add a Listener

| Parameter | Value |
|-----------|-------|
| Name | Any name |
| Frontend Protocol/Port | TCP / 8881 |
| Redirect | Default |

#### Step 6: Configure Backend Server Group

| Parameter | Value |
|-----------|-------|
| Backend Server Group | Create new |
| Name | `server_group-test` |
| Load Balancing Algorithm | Weighted round robin |
| Health Check | Enabled |
| Health Check Protocol | TCP |
| Health Check Port | 8889 |

Add all three ECS instances as backend servers.

#### Step 7: Test Load Balancing (Scoring Point)

1. Find the ELB's EIP in the load balancer list
2. Open your browser and visit:

```
http://<ELB_EIP>:8881
```

3. Refresh the page multiple times — you should see the response cycle through:
   - `SERVER1`
   - `SERVER2`
   - `SERVER3`

This confirms weighted round robin is distributing traffic evenly across all three backend servers.

**Why this matters:** This exercise demonstrates the complete ELB workflow — creating a load balancer, configuring listeners with frontend ports, setting up backend server groups with health checks, and verifying traffic distribution. The weighted round robin algorithm ensures each server gets an equal share of requests.

---

## Important Reminders

- All exam behaviors are recorded — any violations will disqualify you
- If you have platform issues, send a private message to the exam supervisor
- After clicking **Submit**, all configurations are final — double-check everything first
- **48 hours** after passing, check **Personal Center > My Developer Certification** for your certificate

---

## Scoring Summary

| Exercise | Task | Points |
|----------|------|--------|
| 1 - Network & Compute | Task 1: VPC + Subnet + Security Group | 5 |
| 1 - Network & Compute | Task 2: Purchase & Login ECS | 5 |
| 1 - Network & Compute | Task 3: Install Apache + Create Image | 10 |
| 2 - Storage | Task 1: EVS Disk (partition, format, mount) | 10 |
| 2 - Storage | Task 2: OBS Bucket + Upload File | 10 |
| 3 - ELB | Task 1: Load Balancing Across 3 Servers | 10 |
| **Total** | | **50** |

---

## Quick Command Reference

```bash
# SSH into ECS
ssh root@<EIP>

# Install Apache
yum -y install httpd
systemctl start httpd
systemctl enable httpd

# Check Apache status
ps -ef | grep httpd

# Disk operations
fdisk -l                    # List disks
fdisk /dev/vdc              # Partition disk
partprobe                   # Sync partition table
mkfs -t ext4 /dev/vdc1      # Format partition
mkdir /mnt/sdc              # Create mount point
mount /dev/vdc1 /mnt/sdc    # Mount partition
df -TH                      # Verify mount

# Apache config
echo "SERVER1" > /var/www/html/index.html
echo "Listen 8889" >> /etc/httpd/conf/httpd.conf
systemctl restart httpd
```
