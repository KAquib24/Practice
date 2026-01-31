## ✅ DAY 34 — CloudWatch Basics (MONITORING & LOGGING FOUNDATION)

### 🎯 Objective for Day 34

By the end of today, you will:

* Understand **why monitoring is critical in production**
* Learn **what CloudWatch is and what it monitors**
* Know the difference between **metrics, logs, and alarms**
* Be ready to **observe and debug AWS resources**

Today is **concept + light hands-on**.

---

## 1️⃣ Why Monitoring Matters (READ THIS)

In production:

* Systems **fail**
* Traffic spikes
* Servers crash
* Memory fills up

If you don’t monitor:
❌ You find out from users
❌ You can’t debug issues

Monitoring is **non-negotiable** in real systems.

---

## 2️⃣ What Is CloudWatch?

**CloudWatch** is AWS’s **monitoring and observability service**.

It helps you:

* Collect **metrics**
* Store and view **logs**
* Set **alarms**
* Understand system health

Think of CloudWatch as:

> “Your eyes and ears inside AWS.”

---

## 3️⃣ CloudWatch Metrics (MUST KNOW)

**Metrics** are numerical values collected over time.

Examples:

* CPU utilization
* Network in/out
* Disk read/write

For EC2:

* Metrics are available **by default**
* No setup required

---

## 4️⃣ CloudWatch Logs

**Logs** are:

* Text output from applications
* System logs
* Error messages

Examples:

* App logs
* Web server logs
* Lambda logs

Logs help answer:

> “What exactly went wrong?”

---

## 5️⃣ CloudWatch Alarms

**Alarms**:

* Watch a metric
* Trigger an action when threshold is crossed

Example:

* CPU > 80% for 5 minutes
* Disk space low
* Server down

Actions:

* Send notification
* Trigger auto-scaling
* Call Lambda

---

## 6️⃣ Metrics vs Logs vs Alarms (CLEAR DIFFERENCE)

| Type   | Purpose           | Example          |
| ------ | ----------------- | ---------------- |
| Metric | Measure behavior  | CPU = 75%        |
| Log    | Explain behavior  | “Server crashed” |
| Alarm  | React to behavior | Send alert       |

This table is **interview gold**.

---

## 7️⃣ Console Observation (SAFE & REQUIRED)

### View EC2 Metrics

1. Go to **EC2 → Instances**
2. Select your instance
3. Open **Monitoring** tab
4. Observe:

   * CPU
   * Network
   * Disk

No configuration needed.

---

### View CloudWatch Dashboard

1. Go to **CloudWatch**
2. Explore:

   * Metrics
   * Logs
   * Alarms

Do NOT create alarms yet.

---

## 8️⃣ Real Debugging Example

Problem:

> Website is slow

Debug flow:

1. Check CPU metric
2. Check memory usage
3. Check app logs
4. Identify bottleneck

Monitoring helps you **pinpoint issues**.

---

## 9️⃣ Interview-Ready Explanation

> “CloudWatch provides monitoring, logging, and alerting capabilities that help track system performance and troubleshoot issues in AWS.”

This is a solid answer.

---

## 🧠 Day 34 Self-Check (MANDATORY)

Answer out loud:

1. Why is monitoring important?
2. What is a metric?
3. Difference between logs and metrics?
4. What triggers an alarm?

If you can answer calmly → **Day 34 COMPLETE**.

---

## ⏱️ Time Breakdown

* Learning & examples: 30–35 min
* Console observation: 10–15 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Don’t ignore monitoring
* Don’t over-configure alarms
* Don’t skip understanding logs

---

### ▶️ NEXT STEP

Say **“Day 35”** and we’ll cover **CloudTrail (audit logs)** — knowing *who did what* in AWS.
