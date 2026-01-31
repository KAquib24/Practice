## ✅ DAY 31 — Launch RDS (MySQL) + Secure Connection from EC2

### 🎯 Objective for Day 31

By the end of today, you will:

* Launch a **MySQL RDS instance (Free Tier–friendly)**
* Place it **securely in a private subnet**
* Configure **Security Groups correctly**
* **Connect to RDS from EC2** (not from the internet)

This is **real production-style database setup**.

---

## 0️⃣ Safety & Prep (READ FIRST)

* Region: same as your VPC/EC2
* Use **Single-AZ**
* Use **smallest instance**
* Plan to **delete RDS** when finished (cost control)

---

## 1️⃣ Create a DB Subnet Group (REQUIRED)

RDS needs subnets across AZs.

1. Go to **RDS → Subnet groups → Create**
2. **Name**: `rds-subnet-group-day31`
3. **VPC**: `vpc-custom-day27`
4. **Add subnets**:

   * Add `private-subnet-1`
   * (If you have only one private subnet, that’s fine for learning)
5. Create

---

## 2️⃣ Create Security Group for RDS

1. Go to **EC2 → Security Groups → Create**
2. **Name**: `sg-rds-day31`
3. **VPC**: `vpc-custom-day27`
4. **Inbound rule**:

   * Type: MySQL/Aurora
   * Port: `3306`
   * Source: **Security Group** → select your **EC2 public SG** (or app SG)
5. **Outbound**: default (allow all)
6. Create

👉 This ensures **only your EC2 can access the DB**.

---

## 3️⃣ Launch RDS (MySQL)

1. Go to **RDS → Databases → Create database**
2. **Standard create**
3. **Engine**: MySQL
4. **Template**: Free tier
5. **DB instance identifier**: `mysql-day31`
6. **Master username**: `admin`
7. **Password**: strong (save it securely)

### Instance settings

* **DB instance class**: `db.t3.micro` (or Free Tier)
* **Storage**: default

### Connectivity

* **VPC**: `vpc-custom-day27`
* **Subnet group**: `rds-subnet-group-day31`
* **Public access**: ❌ No
* **VPC security group**: `sg-rds-day31`

### Additional settings

* Disable automated backups (optional, to reduce cost)
* Disable deletion protection (learning only)

Create database.

⏳ Creation takes **5–10 minutes**.

---

## 4️⃣ Get RDS Endpoint

Once status = **Available**:

* Click DB → copy **Endpoint**
* Example:

  ```
  mysql-day31.xxxxxx.ap-south-1.rds.amazonaws.com
  ```

You will **never** get a public IP. This is correct.

---

## 5️⃣ Connect to RDS from EC2 (MANDATORY)

### SSH into your **public EC2**:

```bash
ssh -i your-key.pem ubuntu@<PUBLIC_IP>
```

### Install MySQL client:

```bash
sudo apt update
sudo apt install mysql-client -y
```

### Connect using endpoint:

```bash
mysql -h <RDS_ENDPOINT> -u admin -p
```

Enter password.

If you see:

```
mysql>
```

🎉 **Connection successful**.

---

## 6️⃣ Verify DB Works (Quick Check)

Inside MySQL:

```sql
SHOW DATABASES;
CREATE DATABASE testdb;
USE testdb;
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50));
SHOW TABLES;
```

Exit:

```sql
exit;
```

---

## 7️⃣ What You Just Proved (IMPORTANT)

You now understand:

* RDS lives in **private subnet**
* No public access to database
* Security Groups control DB access
* Apps connect using **endpoint**

This is **exactly how production systems work**.

---

## 8️⃣ Common Errors & Fixes

❌ Connection timeout
✔ Check SG allows **EC2 SG**, not IP

❌ “Access denied”
✔ Username/password incorrect

❌ Trying from laptop
✔ DB is private (as it should be)

---

## 9️⃣ Interview-Ready Explanation

> “I deployed an RDS MySQL instance in a private subnet and allowed access only from application EC2 instances using Security Groups, ensuring the database is not publicly accessible.”

Excellent answer.

---

## 🧠 Day 31 Self-Check (MANDATORY)

Answer out loud:

1. Why is RDS private?
2. How does EC2 access RDS securely?
3. What is an RDS endpoint?
4. Why shouldn’t DB be publicly accessible?

If you can answer calmly → **Day 31 COMPLETE**.

---

## ⏱️ Time Breakdown

* RDS setup: 30–40 min
* Connection & testing: 20–25 min
* Understanding & self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT enable public access
* Do NOT share DB credentials
* Do NOT leave RDS running if not practicing

👉 **Stop or delete RDS after practice to avoid cost.**

---

### ▶️ NEXT STEP

Say **“Day 32”** and we’ll cover **DynamoDB (NoSQL) — when relational databases are not the right choice**.
