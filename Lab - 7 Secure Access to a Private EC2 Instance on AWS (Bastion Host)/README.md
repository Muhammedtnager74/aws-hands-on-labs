# 🔐 Secure Access to a Private EC2 Instance on AWS

> Build a custom **VPC** with public and private subnets, then reach an **isolated private instance**, with **no public IP, no key pair, and no internet route**, using **EC2 Instance Connect Endpoint (EICE)**. Along the way, the Bastion Host pattern is tested and its network path is verified with real SSH results.

![AWS](https://img.shields.io/badge/AWS-VPC-FF9900?logo=amazonaws&logoColor=white)
![EC2](https://img.shields.io/badge/EC2-Amazon%20Linux%202023-FF9900?logo=amazonec2&logoColor=white)
![Region](https://img.shields.io/badge/Region-us--east--1-blue)
![Level](https://img.shields.io/badge/Level-Beginner%20→%20Intermediate-green)

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Architecture](#-architecture)
3. [Resources Created](#-resources-created)
4. [Step-by-Step Implementation](#-step-by-step-implementation)
5. [How Security Groups Work (Inbound / Outbound)](#-how-security-groups-work-inbound--outbound)
6. [How EC2 Instance Connect Endpoint Works](#-how-ec2-instance-connect-endpoint-works)
7. [Testing the Bastion Path](#-testing-the-bastion-path)
8. [Troubleshooting Guide](#-troubleshooting-guide)
9. [Key Takeaways](#-key-takeaways)
10. [Cleanup](#-cleanup-avoid-unexpected-charges)
11. [Next Steps](#-next-steps)

---

## 🎯 Project Overview

**The problem:** a private EC2 instance has no public IP and its route table only has a `local` route, so it cannot be reached from the internet. On top of that, the instance was launched **without a key pair**, so classic SSH (even through a Bastion) is not an option.

**The solution:** use an **EC2 Instance Connect Endpoint**, a managed entry point inside the VPC. AWS pushes a temporary SSH key to the instance and tunnels the connection privately, so the instance stays fully isolated.

| Goal | Result |
|---|---|
| Create a VPC with public + private subnets | ✅ Done |
| Launch a Bastion (public) and a private instance | ✅ Done |
| Connect to the private instance without key pair / public IP | ✅ Done via EICE |
| Test private-to-Bastion connectivity on port 22 | ✅ Network path verified |

---

## 🏗 Architecture

The reference design for this lab:

![Architecture scenario](assets/scenario.png)

> The diagram is the reference scenario. In my deployment, both subnets live in **us-east-1a** and use a `10.0.x.x` address space (see [Resources Created](#-resources-created)).

**Connection flow used in this project:**

```mermaid
flowchart LR
    U[👤 User<br/>AWS Console] -->|HTTPS| AWS[AWS Control Plane]
    AWS -->|Temporary SSH key<br/>valid 60s| EICE

    subgraph VPC["VPC (project-vpc)"]
        subgraph PUB["Public Subnet"]
            B[🖥 Bastion Host]
        end
        subgraph PRIV["Private Subnet"]
            EICE[EICE<br/>eice-sg]
            P[🔒 Private Instance]
        end
        EICE -->|SSH 22| P
    end

    IGW[Internet Gateway] --- PUB
    Internet((🌐 Internet)) --- IGW
```

---

## 📦 Resources Created

### Networking

| Resource | Name / Detail |
|---|---|
| **VPC** | `project-vpc` (DNS hostnames + DNS resolution enabled) |
| **Public subnet** | `project-subnet-public1-us-east-1a` |
| **Private subnet** | `project-subnet-private1-us-east-1a` |
| **Internet Gateway** | `project-igw` (attached to the VPC) |
| **Public route table** | `project-rtb-public` → `0.0.0.0/0` via IGW |
| **Private route table** | `project-rtb-private1-us-east-1a` → `local` only |
| **Endpoint** | `eice` (EC2 Instance Connect Endpoint) |

### Compute

| Instance | Subnet | Private IP | Public IP | Key Pair |
|---|---|---|---|---|
| **Bastion** | Public | `10.0.4.8` | ✅ Yes | ❌ None |
| **Private** | Private | `10.0.137.99` | ❌ None | ❌ None |

Both run **Amazon Linux 2023**.

### Route Tables

| Public route table | Private route table |
|---|---|
| `<VPC CIDR> → local` | `<VPC CIDR> → local` |
| `0.0.0.0/0 → igw` | *(no internet route)* |

---

## 🛠 Step-by-Step Implementation

### Step 1: Create the VPC, subnets, and route tables

Used the **"VPC and more"** wizard. It created the VPC, both subnets, the Internet Gateway, and both route tables, and associated them correctly.

![VPC creation workflow](Assets/vpc (AZ-subnets-route table).png)

### Step 2: Verify the topology in the Resource Map

The resource map confirms the structure: the **public subnet** routes through `project-rtb-public` to the Internet Gateway, while the **private subnet** is tied to its own route table with **no internet path**.

![VPC resource map](assets/resource-map.png)

### Step 3: Launch the instances

- **Bastion** in the public subnet with a public IP.
- **Private instance** in the private subnet with **no public IP**.
- Both launched **without a key pair**.

### Step 4: Create the EC2 Instance Connect Endpoint

`VPC Console → Endpoints → Create endpoint`

| Setting | Value |
|---|---|
| Name | `eice` |
| Service category | **EC2 Instance Connect Endpoint** |
| VPC | `project-vpc` |
| Security group | `eice-sg` |
| Subnet | Private subnet |

![EICE creation](Assets/endpoint.png)

> ⏳ The status starts as **Pending**. Wait until it becomes **Available** (a few minutes) before connecting.

### Step 5: Configure the Security Groups

**Endpoint SG (`eice-sg`)**

| Direction | Type | Port | Source / Destination |
|---|---|---|---|
| Inbound | none | none | none |
| Outbound | SSH | 22 | Private instance's SG |

**Private instance SG**: allow SSH **only from the Endpoint's SG**:

![Private instance inbound rule](Assets/Private-seuritygroup.png)

| Direction | Type | Port | Source |
|---|---|---|---|
| Inbound | SSH | 22 | `eice-sg` (Security Group as source) |

### Step 6: Connect to the private instance

`EC2 → Private instance → Connect → EC2 Instance Connect Endpoint → select eice → Connect`

On the **Connect to instance** page, the default option (*Public subnet access*) does not work for a private instance, because it needs a public IP. Choose **EC2 Instance Connect Endpoint** (*Private subnet access*) instead:

![Connect to instance page](Assets/connect.png)

A browser terminal opens **on the private instance** (`ip-10-0-137-99`), with no key pair, no public IP, and no Bastion needed:

![Connected to private instance](assets/connec.png)

---

## 🛡 How Security Groups Work (Inbound / Outbound)

A **Security Group (SG)** is a virtual firewall attached to an instance (or endpoint).

| Concept | Meaning |
|---|---|
| **Inbound rules** | Traffic allowed **into** the resource |
| **Outbound rules** | Traffic allowed **out of** the resource |
| **Stateful** | If a request is allowed in, the response is automatically allowed out (and vice versa) |
| **Allow-only** | SGs have no deny rules; anything not allowed is dropped |

Each rule has three parts:

| Field | Example |
|---|---|
| Type / Protocol / Port | SSH / TCP / 22 |
| Source (inbound) or Destination (outbound) | A CIDR (`1.2.3.4/32`) **or another Security Group** |
| Description | Optional note |

### 💡 Why use a Security Group as the source?

Instead of hard-coding IPs, referencing an SG means *"allow anything that belongs to that SG."* IPs can change; the SG reference stays valid. This is the approach used in the private instance's rule.

### Why both sides must be open

```
EICE ──(Outbound 22 allowed?)──► Private Instance ──(Inbound 22 allowed?)──► Accepted
```

- If the Endpoint's **outbound** is closed, it can't send traffic.
- If the Private instance's **inbound** is closed, it rejects the traffic.

Result: the private instance is never exposed to `0.0.0.0/0`. It trusts **only** the Endpoint.

### Bastion Security Group

The Bastion keeps its original SSH rule for the admin's IP, plus a second SSH rule that allows traffic from the private instance's SG (added during the connectivity test below).

![Bastion inbound rules](assets/bastion-securitygroup.png)

---

## ⚙ How EC2 Instance Connect Endpoint Works

```
You (Browser) → AWS Console/API → EICE (inside your VPC) → Private Instance
```

1. You authenticate to AWS with IAM, not SSH keys.
2. AWS generates a **one-time SSH public key** and pushes it to the instance metadata (valid for **60 seconds**).
3. The Endpoint opens a tunnel and connects to the instance's **private IP** on port 22.
4. You get a shell, with **no key pair, no public IP, and no inbound internet exposure**.

Evidence from the session: the private instance's `Last login` entry shows a source of `10.0.138.11`, which is a **private address inside the VPC**, not a public IP. That is the Endpoint's network interface.

### Comparison with other access methods

| Method | Needs Public IP | Needs Key Pair | Needs NAT / VPC Endpoints | Notes |
|---|:---:|:---:|:---:|---|
| Classic Bastion + SSH | Bastion: yes | ✅ Yes | No | Extra host to patch and secure |
| **EC2 Instance Connect Endpoint** | ❌ No | ❌ No | ❌ No | ✅ Used in this project |
| SSM Session Manager | ❌ No | ❌ No | ✅ Yes (3 VPC endpoints or NAT) | IAM role required |
| Serial Console | ❌ No | ❌ No | ❌ No | Troubleshooting only |

---

## 🧪 Testing the Bastion Path

After connecting to the private instance through EICE, I tested whether it could reach the Bastion at `10.0.4.8` over SSH.



### FAdd an inbound rule on the Bastion SG

| Type | Port | Source |
|---|---|---|
| SSH | 22 | Private instance's Security Group |

### Test 2: After the fix

```bash
ssh ec2-user@10.0.4.8
The authenticity of host '10.0.4.8 (10.0.4.8)' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.0.4.8' (ED25519) to the list of known hosts.
ec2-user@10.0.4.8: Permission denied (publickey,gssapi-keyex,gssapi-with-mic).
```

![SSH result](assets/connect.png)

### 🔎 Reading the result

| Message | What it proves |
|---|---|
| Host fingerprint shown | The SSH handshake reached the Bastion → **network + SG are correct** |
| `Permission denied (publickey…)` | Authentication failed because no key is registered. This is **expected**, since the instances have no key pair |

> ✅ **Conclusion:** the network path (routing + Security Groups) works end to end. The only missing piece is an SSH key, which this lab deliberately omits.

---

## 🩺 Troubleshooting Guide

| Symptom | Meaning | Fix |
|---|---|---|
| `Connect` button greyed out (Public subnet access) | Instance has no public IP | Use **Private subnet access** with an EICE |
| Endpoint stuck in **Pending** | Still provisioning | Wait a few minutes, then refresh |
| `Connection timed out` | Packets blocked by a Security Group / NACL / route | Check inbound rule on the target SG and outbound rule on the source |
| `Permission denied (publickey)` | **Network is fine**; authentication failed | Provide a valid key, or use EICE / SSM |
| `curl` to internet times out from private instance | No NAT / IGW route (by design) | Expected. Add a NAT Gateway if outbound internet is needed |

---

## 📚 Key Takeaways

- **Public vs. private subnet** is decided by the **route table**: a route to an Internet Gateway makes a subnet public.
- **Security Groups are stateful** and can reference **other Security Groups** as sources.
- Connectivity needs **both** sides open: outbound on the source *and* inbound on the target.
- **`Timed out` ≠ `Permission denied`**: the first is a network problem, the second means the network works but authentication failed.
- **EICE** removes the need for a public IP, key pair, Bastion, or NAT when you only need administrative access to private instances.
- A Bastion **without any SSH key** cannot be used to log in, even when the network is perfect.

---

## 🧹 Cleanup (avoid unexpected charges)

Delete in this order:

1. Terminate both **EC2 instances** (Bastion and Private).
2. Delete the **EC2 Instance Connect Endpoint** (`eice`).
3. Delete the **VPC** (this removes the subnets, route tables, and Internet Gateway).
4. Delete the unused **Security Groups** (`eice-sg`, etc.) if they remain.

> 💰 The EICE itself has no hourly charge, but EC2 instances and any public IPv4 address do.

---

## 🚀 Next Steps

- [ ] Re-run the lab with a **key pair** and test a real Bastion hop using `ProxyJump`:
  ```bash
  ssh -J ec2-user@<BASTION_PUBLIC_IP> ec2-user@<PRIVATE_IP>
  ```
- [ ] Add a **NAT Gateway** so the private instance can install updates.
- [ ] Try **SSM Session Manager** with VPC Interface Endpoints.
- [ ] Automate the whole stack with **Terraform** or **CloudFormation**.
- [ ] Restrict the Bastion's SSH rule to a specific `/32` IP instead of a wide range.

---

⭐ If this helped you, consider starring the repo!
