## ✅ DAY 25 — Subnets (Public vs Private) + Internet Gateway

### 🎯 Objective for Day 25

By the end of today, you will:

* Understand **what subnets are**
* Clearly differentiate **public vs private subnets**
* Know **how the internet reaches (or doesn’t reach) resources**
* Be ready to design **secure AWS network layouts**

This day makes VPC **practical and real**.

---

## 1️⃣ What Is a Subnet?

A **subnet** is a **smaller network inside a VPC**.

If:

```
VPC = City
Subnet = Neighborhood
```

Subnets allow you to:

* Separate public-facing resources
* Protect private resources
* Control routing and access

Every EC2 instance **must live inside a subnet**.

---

## 2️⃣ Why We Need Multiple Subnets

You do NOT want:

* Databases exposed to the internet
* Internal services publicly accessible

So we split networks into:

* **Public Subnet** → Internet-facing
* **Private Subnet** → Internal only

This is **basic cloud security design**.

---

## 3️⃣ Public Subnet (VERY IMPORTANT)

A **public subnet**:

* Has a route to the **Internet Gateway**
* Can host:

  * EC2 web servers
  * Load balancers
  * Bastion hosts

### Key rule:

> A subnet is public **only if** it has a route to the Internet Gateway.

---

## 4️⃣ Private Subnet

A **private subnet**:

* Has **no direct route** to the internet
* Used for:

  * Databases
  * Backend services
  * Internal apps

Private subnet resources are **not reachable from the internet**.

---

## 5️⃣ What Is an Internet Gateway (IGW)?

An **Internet Gateway**:

* Connects a VPC to the internet
* Is attached **at VPC level**
* Enables inbound & outbound internet traffic

Without IGW:

* No internet access
* No public traffic

---

## 6️⃣ Route Tables (HIGH LEVEL TODAY)

A **route table** decides:

> “Where should traffic go?”

Example:

```
0.0.0.0/0 → Internet Gateway
```

Means:

* All internet-bound traffic goes to IGW

Public subnet = route table with this entry
Private subnet = no such entry

We’ll configure this hands-on later.

---

## 7️⃣ Visual Mental Model (IMPORTANT)

```
Internet
   |
Internet Gateway
   |
Public Subnet  ---- EC2 (Web/App)
   |
Private Subnet ---- Database
```

This architecture is used **everywhere**.

---

## 8️⃣ Default VPC vs Custom VPC (Reminder)

* Default VPC:

  * All subnets are public
  * Easy but insecure for production

* Custom VPC:

  * You design public/private subnets
  * Secure and professional

We move to **custom VPC hands-on soon**.

---

## 9️⃣ Interview-Ready Explanation

> “Public subnets are used for internet-facing resources and have a route to an Internet Gateway, while private subnets are isolated and used for internal services like databases.”

This answer is **exactly what interviewers want**.

---

## 🧠 Day 25 Self-Check (MANDATORY)

Answer out loud:

1. What is a subnet?
2. What makes a subnet public?
3. Where should databases be placed?
4. Can an EC2 in a private subnet access the internet directly?

If you can answer calmly → Day 25 COMPLETE.

---

## ⏱️ Time Breakdown

* Learning & thinking: 30–35 min
* Diagram drawing (optional): 10 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT create subnets yet
* Do NOT touch routing tables
* Do NOT try NAT Gateway yet

---

### ✅ Day 25 Complete

When ready, say **“Day 26”** and we’ll cover **NAT Gateway (how private subnets access the internet safely)**.
