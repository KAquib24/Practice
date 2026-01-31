## ✅ DAY 27 — Build a Custom VPC (PUBLIC + PRIVATE SUBNETS) — HANDS-ON

### 🎯 Objective for Day 27

By the end of today, you will:

* Create a **custom VPC**
* Create **one public** and **one private subnet**
* Attach an **Internet Gateway**
* Configure **route tables** correctly
* Understand **why traffic works (or doesn’t)**

This is a **major milestone**. Take it slow and precise.

---

## 0️⃣ Safety First (READ)

* Region: use the **same region** consistently
* Do **not** delete the Default VPC
* Naming matters—name everything clearly

---

## 1️⃣ Create a Custom VPC

1. Go to **VPC → Your VPCs → Create VPC**
2. Choose **VPC only**
3. **Name**: `vpc-custom-day27`
4. **IPv4 CIDR**: `10.0.0.0/16`
5. Create

✔ You now have an isolated network.

---

## 2️⃣ Create Subnets

### A) Public Subnet

1. **VPC → Subnets → Create subnet**
2. **Name**: `public-subnet-1`
3. **VPC**: `vpc-custom-day27`
4. **Availability Zone**: any
5. **CIDR**: `10.0.1.0/24`
6. Create

### B) Private Subnet

1. Create another subnet
2. **Name**: `private-subnet-1`
3. **VPC**: `vpc-custom-day27`
4. **CIDR**: `10.0.2.0/24`
5. Create

✔ You now have network separation.

---

## 3️⃣ Create and Attach Internet Gateway (IGW)

1. **VPC → Internet Gateways → Create**
2. **Name**: `igw-day27`
3. Create
4. Select the IGW → **Actions → Attach to VPC**
5. Attach to `vpc-custom-day27`

✔ Your VPC can now reach the internet **if routing allows**.

---

## 4️⃣ Route Tables — The MOST IMPORTANT STEP

### A) Public Route Table

1. **VPC → Route Tables → Create**
2. **Name**: `rtb-public`
3. **VPC**: `vpc-custom-day27`
4. Create

**Add route:**

* Destination: `0.0.0.0/0`
* Target: **Internet Gateway (igw-day27)**
* Save

**Associate subnet:**

* Subnet associations → Edit
* Associate **public-subnet-1**

👉 This makes the subnet **public**.

---

### B) Private Route Table

1. Create another route table
2. **Name**: `rtb-private`
3. **VPC**: `vpc-custom-day27`
4. Create

**Do NOT add internet route.**

**Associate subnet:**

* Associate **private-subnet-1**

👉 This makes the subnet **private**.

---

## 5️⃣ Verify Your Design (CRITICAL)

Say this out loud:

* Public subnet has route to **IGW** → internet reachable
* Private subnet has **no IGW route** → internet blocked
* Both are inside the same **VPC**

If this is clear, you did it right.

---

## 6️⃣ (Optional) Quick Visual Check

```
VPC (10.0.0.0/16)
 ├─ Public Subnet (10.0.1.0/24) → IGW → Internet
 └─ Private Subnet (10.0.2.0/24) → No Internet
```

---

## 7️⃣ Common Mistakes (AVOID)

* ❌ Forgetting to associate subnets to route tables
* ❌ Adding IGW route to private route table
* ❌ Using overlapping CIDR blocks
* ❌ Renaming nothing (confusion later)

---

## 🔊 Interview-Ready Explanation

> “I created a custom VPC with separate public and private subnets, attached an Internet Gateway, and used route tables to control which subnets have internet access.”

This is a **strong practical answer**.

---

## 🧠 Day 27 Self-Check (MANDATORY)

Answer out loud:

1. What makes a subnet public?
2. Where is the Internet Gateway attached?
3. Why does the private subnet not have internet?
4. What controls routing in a VPC?

If you can answer calmly → **Day 27 COMPLETE**.

---

## ⏱️ Time Breakdown

* Creation & configuration: 35–45 min
* Verification & understanding: 15 min

---

## ❌ What NOT to Do Today

* Do NOT launch EC2 yet
* Do NOT add NAT Gateway yet
* Do NOT delete anything

---

### ✅ Day 27 Complete

When ready, say **“Day 28”** and we’ll cover **Security Groups vs NACLs**—the final networking security layer before launching EC2 inside your custom VPC.
