## ✅ DAY 35 — CloudTrail (AUDIT LOGS & ACCOUNT VISIBILITY)

### 🎯 Objective for Day 35

By the end of today, you will:

* Understand **what CloudTrail is and why it exists**
* Know **the difference between CloudTrail and CloudWatch**
* Identify **who did what, when, and from where** in AWS
* Be ready for **security, compliance, and incident analysis**

This is **security visibility**, not performance monitoring.

---

## 1️⃣ What Is CloudTrail?

**CloudTrail** records **AWS account activity**.

It answers:

* **Who** made the API call?
* **What** action was taken?
* **When** did it happen?
* **From where** (IP, region)?
* **Was it successful or denied**?

Think of CloudTrail as:

> “The black box recorder of your AWS account.”

CloudTrail is a core security service of **Amazon Web Services**.

---

## 2️⃣ CloudTrail vs CloudWatch (CLEAR DIFFERENCE):

----------------------------------------------------------------------
| Feature            | CloudTrail            | CloudWatch             |
| ------------------ | --------------------- | ---------------------- |
| Purpose            | Audit & security      | Monitoring & logs      |
| Focus              | API actions           | Performance & app logs |
| Questions answered | Who did what?         | How is it performing?  |
| Examples           | Create EC2, Delete S3 | CPU usage, app errors  |
-----------------------------------------------------------------------

👉 **CloudTrail = accountability**
👉 **CloudWatch = health**

Both are required in production.

---

## 3️⃣ What CloudTrail Records (IMPORTANT)

CloudTrail logs:

* Console actions (clicks)
* API calls (CLI, SDK, Terraform)
* IAM actions
* EC2, S3, RDS, VPC changes

Examples:

* `RunInstances`
* `CreateBucket`
* `DeleteSecurityGroup`
* `AssumeRole`

This is invaluable during incidents.

---

## 4️⃣ Default CloudTrail (GOOD NEWS)

AWS provides:

* **One default trail**
* Records **management events**
* Stored for **90 days**
* No setup required

You already have CloudTrail data.

For production:

* You send logs to **S3** for long-term retention (later).

---

## 5️⃣ Management Events vs Data Events (HIGH LEVEL)

### 🔹 Management Events

* Control plane actions
* Create/modify/delete resources
* Enabled by default

### 🔹 Data Events

* High-volume
* Object-level S3 access
* Lambda invocations
* Optional (extra cost)

For now, understand **management events**.

---

## 6️⃣ Real Incident Example (VERY IMPORTANT)

Scenario:

> An EC2 instance was deleted.

Without CloudTrail:
❌ No idea who did it

With CloudTrail:
✔ User name
✔ Time
✔ IP address
✔ API call

This is how teams **resolve incidents**.

---

## 7️⃣ Console Observation (SAFE)

1. Go to **CloudTrail**
2. Open **Event history**
3. Filter:

   * Event source: `ec2.amazonaws.com`
4. Observe:

   * Event name
   * Username
   * Time
   * Source IP

Do **NOT** change trail settings today.

---

## 8️⃣ Compliance & Security Importance

CloudTrail is used for:

* Security audits
* Compliance (ISO, SOC, etc.)
* Incident investigation
* Change tracking

Many companies **mandate CloudTrail**.

---

## 9️⃣ Interview-Ready Explanations

**What is CloudTrail?**

> “CloudTrail records AWS API activity, providing visibility into who performed actions on AWS resources for auditing and security purposes.”

**CloudTrail vs CloudWatch?**

> “CloudTrail tracks account activity and API calls, while CloudWatch monitors system performance and application logs.”

These answers are spot on.

---

## 🧠 Day 35 Self-Check (MANDATORY)

Answer out loud:

1. What problem does CloudTrail solve?
2. What does CloudTrail record?
3. Difference between CloudTrail and CloudWatch?
4. Why is CloudTrail critical for security?

If you can answer calmly → **Day 35 COMPLETE**.

---

## ⏱️ Time Breakdown

* Learning & scenarios: 30–35 min
* Console observation: 10–15 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT disable CloudTrail
* Do NOT confuse it with CloudWatch
* Do NOT ignore audit logs

---

### ▶️ NEXT STEP

Say **“Day 36”** and we’ll move to **AWS Load Balancers (ALB/NLB)** — scaling and high availability start here.
