# 🗄️ AWS Lab 5: Build Your DB Server and Interact With Your DB Using an App

![AWS](https://img.shields.io/badge/AWS-RDS-orange?logo=amazonaws)
![Engine](https://img.shields.io/badge/Engine-MySQL-blue?logo=mysql&logoColor=white)
![Deployment](https://img.shields.io/badge/Deployment-Multi--AZ-green)
![Region](https://img.shields.io/badge/Region-us--east--1-lightgrey)

> Launch a **highly available Amazon RDS MySQL database** (Multi-AZ), lock it down so that **only the web server can reach it**, and connect a web application to it. ☁️

---

## 📚 Table of Contents

- [🎯 Objectives](#-objectives)
- [🗺️ Architecture](#️-architecture)
- [🧱 Part 1: Building the network from scratch (personal AWS account)](#-part-1-building-the-network-from-scratch-personal-aws-account)
- [🎓 Part 2: The lab on the lab platform](#-part-2-the-lab-on-the-lab-platform)
- [🧹 Cleanup](#-cleanup)
- [💡 Lessons Learned](#-lessons-learned)

---

## 🎯 Objectives

- ✅ Launch an Amazon RDS DB instance with **high availability** (Multi-AZ)
- ✅ Configure the DB instance to **permit connections only from the web server**
- ✅ Open a web application and **interact with the database**

---

## 🗺️ Architecture

```
                    🌐 Internet
                        │
                  ┌─────▼─────┐
                  │  Lab IGW  │
                  └─────┬─────┘
 ┌──────────────────────▼───────────────────────────┐
 │  Lab VPC  (10.0.0.0/16)                          │
 │                                                  │
 │  us-east-1a                    us-east-1b        │
 │  ┌──────────────────┐   ┌──────────────────┐     │
 │  │ Public Subnet 1  │   │ Public Subnet 2  │     │
 │  │ 10.0.0.0/24      │   │ 10.0.2.0/24      │     │
 │  │ 🖥️ WebServer     │   │                  │     │
 │  └────────┬─────────┘   └──────────────────┘     │
 │           │ MySQL (3306)                         │
 │  ┌────────▼─────────┐   ┌──────────────────┐     │
 │  │ Private Subnet 1 │   │ Private Subnet 2 │     │
 │  │ 10.0.1.0/24      │   │ 10.0.3.0/24      │     │
 │  │ 🗄️ RDS Primary   │◄─►│ 🗄️ RDS Standby   │     │
 │  └──────────────────┘   └──────────────────┘     │
 └──────────────────────────────────────────────────┘
```

| Component | Details |
|---|---|
| 🌐 VPC | `Lab VPC` (`10.0.0.0/16`) |
| 🔓 Public subnets | `10.0.0.0/24`, `10.0.2.0/24` → route to the Internet Gateway |
| 🔒 Private subnets | `10.0.1.0/24`, `10.0.3.0/24` → `local` route only |
| 🛡️ Web SG | HTTP (80) from anywhere |
| 🛡️ DB SG | MySQL/Aurora (3306) **only from the Web Security Group** |
| 🗄️ Database | MySQL, Multi-AZ, `db.t3.micro`, 20 GB |

---

## 🧱 Part 1: Building the network from scratch (personal AWS account)

The lab platform gives you a ready-made network. To really understand what is underneath, I first built the **whole network by hand** in my own AWS account. 💪

### 1️⃣ Create the VPC 🌐

Created **`Lab VPC`** with CIDR `10.0.0.0/16` (VPC only) and enabled **DNS hostnames** so the RDS endpoint name resolves inside the VPC.

![Lab VPC](images/01-lab-vpc.png)

### 2️⃣ Create the Subnets 🧩

Four subnets across two Availability Zones: two public (web tier) and two private (database tier).

| Name | AZ | CIDR |
|---|---|---|
| Public Subnet 1 | us-east-1a | `10.0.0.0/24` |
| Private Subnet 1 | us-east-1a | `10.0.1.0/24` |
| Public Subnet 2 | us-east-1b | `10.0.2.0/24` |
| Private Subnet 2 | us-east-1b | `10.0.3.0/24` |

![Subnets](images/02-subnets.png)

### 3️⃣ Create and attach the Internet Gateway 🚪

Created **`Lab IGW`** and attached it to `Lab VPC`. Creating it is not enough: it must be **Attached**.

![Internet Gateway](images/03-internet-gateway.png)

### 4️⃣ Public Route Table 🛣️

`Public Route Table` has the local route plus `0.0.0.0/0 → Lab IGW`. That default route is what makes a subnet "public".

![Public Route Table](images/04-public-route-table.png)

Associated with **Public Subnet 1** and **Public Subnet 2**:

![Public subnet associations](images/05-public-subnet-associations.png)

### 5️⃣ Private Route Table 🔒

`Private Route Table` has **only the `local` route**, so there is no path to or from the Internet. No NAT Gateway is needed because the database never has to reach out. 💰

![Private Route Table](images/06-private-route-table.png)

Associated with **Private Subnet 1** and **Private Subnet 2**:

![Private subnet associations](images/07-private-subnet-associations.png)

### 6️⃣ Security Groups 🛡️

**`Web Security Group`**: allows HTTP (port 80) from the Internet to the web server.

![Web Security Group](images/08-web-security-group.png)

**`DB Security Group`**: allows MySQL/Aurora (port 3306) **only from the Web Security Group** (the source is a security group, not an IP address).

![DB Security Group](images/09-db-security-group.png)

---

## 🎓 Part 2: The lab on the lab platform

On the lab platform the VPC, subnets, Web Security Group and web server already exist, so only the database layer is built.

### 7️⃣ Create the DB Subnet Group 🧭

Created **`DB-Subnet-Group`** using the two **private** subnets (`10.0.1.0/24` and `10.0.3.0/24`) in `us-east-1a` and `us-east-1b`. A DB subnet group needs subnets in at least two AZs, which is what enables Multi-AZ.

> 📝 RDS displays the name in lowercase (`db-subnet-group`).

![DB Subnet Group](images/10-db-subnet-group.png)

### 8️⃣ Create the RDS database 🗄️

Created a **MySQL** database with these settings:

| Setting | Value |
|---|---|
| Creation method | Full configuration |
| Template | Dev/Test |
| Availability | **Multi-AZ DB instance** |
| DB instance identifier | `lab-db` |
| Master username | `main` |
| Instance class | Burstable, `db.t3.micro` |
| Storage | General Purpose SSD, 20 GB |
| VPC / Subnet group | `Lab VPC` / `DB-Subnet-Group` |
| Public access | **No** |
| Security group | `DB Security Group` only (removed `default`) |
| Enhanced monitoring | ❌ Disabled |
| Initial database name | `lab` |
| Automated backups / Encryption | ❌ Disabled (faster deployment for the lab) |

![RDS database creating](images/11-rds-database.png)

### 9️⃣ Copy the endpoint 📋

Once the status is **Available**, the endpoint is in **Connectivity & security**. It looks like `lab-db.xxxx.us-east-1.rds.amazonaws.com`. Only the hostname is needed, without `-h` or the port.

![RDS endpoint](images/12-rds-endpoint.png)

### 🔟 Connect the web application 🔌

Opened the WebServer IP in the browser (`http://`), chose the **RDS** link and filled in:

| Field | Value |
|---|---|
| Endpoint | *(the RDS endpoint)* |
| Database | `lab` |
| Username | `main` |
| Password | `lab-password` |

![Web app RDS form](images/13-web-app-rds-form.png)

After **Submit**, the app shows an **Address Book** backed by the RDS database. Adding, editing and removing contacts writes to the primary instance, which replicates synchronously to the standby in the other AZ. 🔁

---

## 🧹 Cleanup

Resources in a personal account keep billing until deleted, and Multi-AZ RDS costs per hour. Delete in this order, because AWS blocks deleting anything that still has dependencies:

1. 🖥️ EC2: terminate `WebServer`
2. 🗄️ RDS: delete `lab-db` (no final snapshot)
3. 🧭 RDS: delete `DB-Subnet-Group`
4. 🛡️ VPC: delete `DB Security Group`, then `Web Security Group`
5. 🚪 VPC: detach and delete `Lab IGW`
6. 🌐 VPC: delete the subnets, route tables, then `Lab VPC`

On the lab platform, just press **End Lab**. ✅

---

## 💡 Lessons Learned

- 🔐 **Defense in depth**: private subnets, no public access, and a security group that trusts only the web tier's security group.
- 🛣️ **Public vs private is decided by the route table**, not by the subnet name.
- 🔁 **Multi-AZ needs subnets in two AZs**, which is why the DB subnet group requires them.
- 🌍 **Resources are per-Region**: switching Region makes everything look "missing".
- 💸 **Free plan → Paid plan is one-way** in AWS accounts, so check plan and costs before changing it.
- 📛 **Exact names matter** in graded labs (`DB Security Group`, `DB-Subnet-Group`, `lab-db`, `lab`).

---

*Built with ☕ and a lot of screenshots.*
