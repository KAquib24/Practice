## ✅ DAY 26 — NAT Gateway (How Private Subnets Access the Internet)

### 🎯 Objective for Day 26

By the end of today, you will:

* Understand **why private subnets still need internet access**
* Know **what a NAT Gateway is and what it does**
* Clearly differentiate **Internet Gateway vs NAT Gateway**
* Be ready to design **secure outbound-only access** for private resources

This is a **concept day**. No hands-on yet.

---

## 1️⃣ The Core Problem (WHY NAT EXISTS)

You want:

* Databases and backend services **private**
* No inbound internet access to them

But you still need:

* OS updates
* Package installs
* External API calls

❓ Question:
How can private resources **access the internet** without being exposed?

👉 **Answer: NAT Gateway**

---

## 2️⃣ What Is a NAT Gateway?

**NAT = Network Address Translation**

A **NAT Gateway**:

* Allows **outbound internet access**
* Blocks **inbound internet access**
* Is placed in a **public subnet**
* Is used by **private subnets**

Think of it as:

> “A one-way internet door.”

---

## 3️⃣ Internet Gateway vs NAT Gateway (VERY IMPORTANT)

| Feature     | Internet Gateway        | NAT Gateway       |
| ----------- | ----------------------- | ----------------- |
| Direction   | Inbound + Outbound      | Outbound only     |
| Used by     | Public subnets          | Private subnets   |
| Attached to | VPC                     | Subnet (public)   |
| Security    | Open (controlled by SG) | Safe (no inbound) |

This table is **interview gold**.

---

## 4️⃣ How NAT Gateway Works (FLOW)

```
Private EC2
   ↓
Route Table (0.0.0.0/0 → NAT Gateway)
   ↓
NAT Gateway (Public Subnet)
   ↓
Internet Gateway
   ↓
Internet
```

Inbound traffic from internet:
❌ **Blocked**

Outbound traffic from private subnet:
✅ **Allowed**

---

## 5️⃣ Where NAT Gateway Is Used (REAL SYSTEMS)

Use NAT Gateway when:

* Private EC2 needs updates
* Backend calls external APIs
* Containers pull images
* Databases download patches

Almost every production VPC uses NAT.

---

## 6️⃣ Cost Awareness (IMPORTANT)

⚠️ NAT Gateway is **NOT free**.

You are charged for:

* Hourly usage
* Data processed

For learning:

* Understand concept
* Do NOT create NAT Gateway yet

---

## 7️⃣ Common Beginner Mistakes (AVOID)

❌ Putting NAT Gateway in private subnet
❌ Expecting inbound traffic through NAT
❌ Using NAT when not required
❌ Forgetting NAT costs money

---

## 8️⃣ Interview-Ready Explanation (MEMORIZE)

> “A NAT Gateway allows instances in a private subnet to access the internet for outbound traffic while preventing inbound internet access.”

This is a perfect answer.

---

## 🧠 Day 26 Self-Check (MANDATORY)

Answer out loud:

1. Why do private subnets need NAT?
2. Where is NAT Gateway placed?
3. Can the internet initiate traffic to private subnet via NAT?
4. Difference between IGW and NAT Gateway?

If you can answer calmly → Day 26 COMPLETE.

---

## ⏱️ Time Breakdown

* Learning & diagrams: 30–35 min
* Thinking & explanation: 15 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT create NAT Gateway
* Do NOT modify route tables
* Do NOT worry about pricing deeply

---

### ✅ Day 26 Complete

When ready, say **“Day 27”** and we will **build a custom VPC hands-on (public + private subnet)** — this is a major milestone.
