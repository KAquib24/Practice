## ✅ DAY 30 — RDS Basics (MANAGED DATABASE FUNDAMENTALS)

### 🎯 Objective for Day 30

By the end of today, you will:

* Understand **what RDS is and why it exists**
* Know **why databases should NOT run directly on EC2 (in most cases)**
* Learn **RDS components and deployment concepts**
* Be ready to **launch an RDS instance safely** on Day 31

Today is **concept-first**. No database creation yet.

---

## 1️⃣ What Is RDS?

**RDS (Relational Database Service)** is a **managed database service** in AWS.

It lets you run databases like:

* MySQL
* PostgreSQL
* MariaDB
* Oracle
* SQL Server

Without managing:

* OS
* Patching
* Backups
* Failover (most of it)

Think of RDS as:

> “A database you use, not a database you babysit.”

---

## 2️⃣ Why NOT Run Databases on EC2? (VERY IMPORTANT)

You *can* run a DB on EC2, but you **shouldn’t** unless required.

### ❌ Database on EC2 means YOU manage:

* OS updates
* DB installation
* Backups
* Replication
* Failover
* Security hardening

### ✅ RDS means AWS manages:

* Automated backups
* Patching
* Monitoring
* High availability (Multi-AZ)
* Recovery

👉 **RDS reduces operational risk**.

---

## 3️⃣ RDS in Cloud Architecture

Revisiting your architecture:

```
User → EC2 / Lambda → RDS → Response
```

Important:

* RDS is **inside a VPC**
* Usually placed in a **private subnet**
* Accessed only by application servers

This is **secure-by-design**.

---

## 4️⃣ Core RDS Concepts (MUST KNOW)

### 🔹 DB Instance

* The actual database server
* Has CPU, memory, storage

---

### 🔹 DB Engine

* MySQL / PostgreSQL etc.
* Determines features and SQL behavior

---

### 🔹 Storage

* Allocated size
* Grows automatically (if enabled)

---

### 🔹 Endpoint

* DNS name used to connect
* Example:

  ```
  mydb.xxxxxx.ap-south-1.rds.amazonaws.com
  ```

Never connect via IP — always endpoint.

---

## 5️⃣ High Availability (Multi-AZ) — CONCEPT ONLY

**Multi-AZ**:

* Standby DB in another AZ
* Automatic failover
* Used in production

For learning:

* ❌ Not required
* Costs more

We will use **Single-AZ**.

---

## 6️⃣ RDS Security (CRITICAL)

RDS is protected by:

* **VPC placement**
* **Security Groups**
* **No public IP** (by default)

Golden rule:

> Databases should **never** be publicly accessible.

---

## 7️⃣ Cost Awareness (IMPORTANT)

RDS costs include:

* Instance size
* Storage
* Backup retention

For learning:

* Use smallest instance
* Free Tier if eligible
* Delete when done

---

## 8️⃣ Interview-Ready Explanation

> “RDS is a managed relational database service that handles backups, patching, and availability, allowing developers to focus on application logic instead of database operations.”

This is a **strong and correct answer**.

---

## 🧠 Day 30 Self-Check (MANDATORY)

Answer out loud:

1. What problem does RDS solve?
2. Why not run DB on EC2?
3. Where should RDS be placed in VPC?
4. What is an RDS endpoint?

If you can answer calmly → **Day 30 COMPLETE**.

---

## ⏱️ Time Breakdown

* Learning & diagrams: 30–35 min
* Thinking & explanation: 15 min
* Notes & self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT launch RDS yet
* Do NOT make DB public
* Do NOT skip understanding cost

---

### ▶️ NEXT STEP

Say **“Day 31”** and we will **launch a MySQL RDS instance and connect to it from EC2 (securely)**.
