## ✅ DAY 37 — AWS Lambda Basics (SERVERLESS COMPUTE)

### 🎯 Objective for Day 37

By the end of today, you will:

* Understand **what serverless really means**
* Know **what AWS Lambda is and is not**
* Understand **how Lambda executes code**
* Clearly decide **when to use Lambda vs EC2**

This day is **conceptual clarity**. Hands-on starts next.

---

## 1️⃣ What “Serverless” Actually Means (CLEAR THIS FIRST)

**Serverless does NOT mean “no servers.”**
It means:

* You don’t manage servers
* You don’t patch OS
* You don’t think about scaling
* You focus only on **code**

AWS manages the servers **for you**.

---

## 2️⃣ What Is AWS Lambda?

**AWS Lambda** lets you run code:

* Without provisioning servers
* In response to events
* Automatically scaled
* Paid **per execution**

Think of Lambda as:

> “A function that runs only when needed.”

---

## 3️⃣ How Lambda Works (EXECUTION MODEL)

Basic flow:

```
Event → Lambda → Code runs → Response → Lambda stops
```

Key points:

* Lambda is **stateless**
* Execution environment is temporary
* No guarantee the same instance is reused

---

## 4️⃣ Events That Can Trigger Lambda

Lambda can be triggered by:

* API Gateway (HTTP requests)
* S3 events (file upload)
* DynamoDB streams
* CloudWatch Events
* SQS messages
* SNS notifications

Lambda is **event-driven by design**.

---

## 5️⃣ Lambda Execution Limits (MUST KNOW)

Important limits:

* Max execution time: **15 minutes**
* Memory: configurable
* Disk: limited (temporary `/tmp`)
* No long-running processes

👉 Lambda is **not for always-running apps**.

---

## 6️⃣ Cold Start (INTERVIEW FAVORITE)

### What Is Cold Start?

* First request after inactivity
* Lambda environment needs to initialize
* Causes slight delay

Occurs when:

* Function hasn’t run recently
* New container is created

### Reality:

* Usually milliseconds
* Acceptable for most use cases
* Rarely a real problem

---

## 7️⃣ Lambda vs EC2 (CORE COMPARISON)

| Feature           | EC2            | Lambda            |
| ----------------- | -------------- | ----------------- |
| Server management | You manage     | AWS manages       |
| Scaling           | Manual / ASG   | Automatic         |
| Billing           | Per hour       | Per request       |
| Runtime           | Always running | Event-based       |
| Long tasks        | Yes            | No (15 min limit) |

### Rule of thumb:

* **Always-on apps** → EC2
* **Event-driven logic** → Lambda

---

## 8️⃣ When to Use Lambda (REAL USE CASES)

Use Lambda for:

* APIs
* Background jobs
* File processing
* Cron jobs
* Serverless backends

Do NOT use Lambda for:

* Stateful apps
* WebSockets (without design)
* Heavy long-running tasks

---

## 9️⃣ Security Model (IMPORTANT)

Lambda uses:

* **IAM execution role**
* No Security Groups (unless VPC-attached)
* Permissions are **identity-based**

Never hardcode secrets.

---

## 🔊 Interview-Ready Explanation (MEMORIZE)

> “AWS Lambda is a serverless compute service that runs code in response to events, automatically scales, and charges only for execution time.”

This answer is **perfect**.

---

## 🧠 Day 37 Self-Check (MANDATORY)

Answer out loud:

1. What does serverless mean?
2. When should you use Lambda instead of EC2?
3. What is a cold start?
4. Why is Lambda stateless?

If you can answer calmly → **Day 37 COMPLETE**.

---

## ⏱️ Time Breakdown

* Concepts & models: 30–35 min
* Comparison thinking: 15 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Don’t think Lambda replaces EC2
* Don’t ignore limits
* Don’t overthink cold starts

---

### ▶️ NEXT STEP

Say **“Day 38”** and we’ll **build your first Lambda function hands-on** (simple, safe, Free Tier).
