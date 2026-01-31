## ✅ DAY 28 — Security Groups vs NACLs (NETWORK SECURITY LAYERS)

### 🎯 Objective for Day 28

By the end of today, you will:

* Clearly understand **Security Groups vs Network ACLs (NACLs)**
* Know **where each one applies** in a VPC
* Understand **stateful vs stateless**
* Avoid common networking security mistakes

This day completes **VPC networking security**.

---

## 1️⃣ The Big Picture (VERY IMPORTANT)

AWS uses **two network security layers**:

```
Internet
  ↓
NACL (Subnet level)
  ↓
Security Group (Instance level)
  ↓
EC2
```

Both work together. They are **not alternatives**.

---

## 2️⃣ Security Groups (RECAP + CLARITY)

### What Security Groups Do

* Act as **firewall for EC2**
* Control **inbound and outbound traffic**
* Attached to **instances**

### Key Properties

* **Stateful**
* If inbound is allowed → outbound response is allowed automatically
* Default: deny all inbound

### When You Use SGs

* Opening ports (22, 80, 443, 3000)
* Restricting traffic to specific IPs
* Everyday EC2 security

👉 **Security Groups are your main tool.**

---

## 3️⃣ Network ACLs (NACLs)

### What NACLs Do

* Act as **firewall for subnets**
* Apply to **all resources** in a subnet
* Evaluate rules **in order**

### Key Properties

* **Stateless**
* You must explicitly allow:

  * Inbound
  * Outbound
* Rules are numbered (priority matters)

### Default NACL

* Allows all inbound & outbound
* Usually fine for beginners

---

## 4️⃣ Stateful vs Stateless (MEMORIZE)

| Feature       | Security Group | NACL           |
| ------------- | -------------- | -------------- |
| Level         | Instance       | Subnet         |
| Stateful      | ✅ Yes          | ❌ No           |
| Rule order    | Not applicable | Important      |
| Default       | Deny inbound   | Allow all      |
| Use frequency | Very high      | Low (advanced) |

This table alone can answer **multiple interview questions**.

---

## 5️⃣ Real-World Usage Pattern

In real systems:

* **NACLs** → coarse-grained control (rarely changed)
* **Security Groups** → fine-grained control (daily use)

If something is blocked:

1. Check Security Group first
2. Then check NACL

---

## 6️⃣ Common Beginner Mistakes (AVOID)

❌ Trying to manage everything with NACL
❌ Forgetting outbound rules in NACL
❌ Blocking traffic accidentally at subnet level
❌ Confusing SG with IAM

---

## 7️⃣ Console Observation (SAFE)

Go to:

* VPC → Network ACLs
* Click **default NACL**
* Observe:

  * Inbound rules
  * Outbound rules
  * Rule numbers

Do NOT edit anything.

---

## 8️⃣ Interview-Ready Explanations

### Security Group

> “Security Groups are stateful firewalls attached to EC2 instances that control inbound and outbound traffic.”

### NACL

> “Network ACLs are stateless firewalls applied at the subnet level, providing an additional layer of network security.”

Say this clearly → strong impression.

---

## 🧠 Day 28 Self-Check (MANDATORY)

Answer out loud:

1. Which is stateful: SG or NACL?
2. Where are NACLs applied?
3. Why must outbound rules be defined in NACL?
4. Which one do you usually modify daily?

If you can answer calmly → **Day 28 COMPLETE**.

---

## ⏱️ Time Breakdown

* Learning & tables: 30–35 min
* Console observation: 10–15 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT edit NACL rules
* Do NOT block ports randomly
* Do NOT skip understanding stateful vs stateless

---

### 🎉 VPC NETWORKING COMPLETE

You now understand:
✔ VPC
✔ Subnets
✔ Internet Gateway
✔ NAT Gateway (concept)
✔ Route Tables
✔ Security Groups
✔ NACLs

---

### ▶️ NEXT STEP

Say **“Day 29”** and we will **launch EC2 inside your custom VPC** and test public vs private subnet behavior (this is very important).
