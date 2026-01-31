## ✅ DAY 32 — DynamoDB (NoSQL) — WHEN RELATIONAL DBs ARE NOT THE RIGHT TOOL

### 🎯 Objective for Day 32

By the end of today, you will:

* Understand **what DynamoDB is**
* Know **when to choose DynamoDB vs RDS**
* Learn **core NoSQL concepts** (tables, items, keys)
* Be ready to build a **serverless data layer** later

Today is **concept-first** with light console observation.

---

## 1️⃣ What Is DynamoDB?

**DynamoDB** is a **fully managed NoSQL key–value database**.

Think of it as:

> “A database designed for massive scale, very fast access, and zero server management.”

AWS manages:

* Servers
* Scaling
* Patching
* Replication

You manage:

* Data model
* Access patterns

---

## 2️⃣ How DynamoDB Is Different from RDS

| Aspect   | RDS (SQL)         | DynamoDB (NoSQL)  |
| -------- | ----------------- | ----------------- |
| Schema   | Fixed tables      | Flexible          |
| Scaling  | Vertical/Manual   | Automatic         |
| Queries  | SQL               | Key-based         |
| Joins    | Yes               | No                |
| Speed    | Good              | Extremely fast    |
| Use case | Complex relations | High-scale access |

👉 **Rule of thumb**

* Complex relationships → **RDS**
* Massive scale, simple access → **DynamoDB**

---

## 3️⃣ Core DynamoDB Concepts (MUST KNOW)

### 🔹 Table

* Collection of items
* Like a table, but **schema-light**

---

### 🔹 Item

* A single record
* Like a row
* Can have different attributes per item

---

### 🔹 Attributes

* Key–value pairs
* Flexible per item

---

### 🔹 Primary Key (CRITICAL)

Two types:

**1) Partition Key**

* Required
* Determines where data is stored

**2) Partition Key + Sort Key**

* Enables range queries
* Groups related items

Choosing keys is the **most important DynamoDB decision**.

---

## 4️⃣ How You Query DynamoDB

You usually:

* Get item by **primary key**
* Query by **partition + sort key**

You do **not**:

* Run joins
* Scan entire table often

Design is **access-pattern driven**.

---

## 5️⃣ When DynamoDB Shines (REAL USE CASES)

Use DynamoDB for:

* User sessions
* Shopping carts
* Event logs
* Leaderboards
* Serverless apps

DynamoDB + Lambda = very common.

---

## 6️⃣ Security & Networking (IMPORTANT)

* DynamoDB is **not inside your VPC**
* Access is controlled by **IAM**
* No Security Groups needed
* No public endpoints to manage

Security is **identity-based**, not network-based.

---

## 7️⃣ Cost Model (HIGH LEVEL)

You pay for:

* Read/Write capacity
* Storage used

Good news:

* **Free Tier** exists
* On-demand capacity simplifies learning

Avoid scans → save cost.

---

## 8️⃣ Console Observation (SAFE)

Go to:

* DynamoDB → Tables
* Explore:

  * Create table screen
  * Partition key field
  * Capacity modes

Do NOT create a table yet unless you want to explore.

---

## 9️⃣ Interview-Ready Explanations

**What is DynamoDB?**

> “DynamoDB is a fully managed NoSQL key–value database designed for high availability, scalability, and low-latency access.”

**DynamoDB vs RDS?**

> “RDS is suited for relational data and complex queries, while DynamoDB is optimized for high-scale, simple access patterns.”

These answers are solid.

---

## 🧠 Day 32 Self-Check (MANDATORY)

Answer out loud:

1. What type of database is DynamoDB?
2. When would you choose DynamoDB over RDS?
3. What is a partition key?
4. Why are joins not common in DynamoDB?

If you can answer calmly → **Day 32 COMPLETE**.

---

## ⏱️ Time Breakdown

* Learning & comparison: 30–35 min
* Console observation: 10–15 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT think DynamoDB replaces all SQL
* Do NOT design tables without access patterns
* Do NOT compare using “better/worse”—use **use cases**

---

### ▶️ NEXT STEP

Say **“Day 33”** and we’ll **compare RDS vs DynamoDB using real scenarios** and lock in the decision-making framework you’ll use in interviews and projects.
