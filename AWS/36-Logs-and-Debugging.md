## ✅ DAY 36 — Debugging Mindset (THINK LIKE A CLOUD ENGINEER)

### 🎯 Objective for Day 36

By the end of today, you will:

* Develop a **systematic debugging mindset**
* Stop guessing and start **isolating failures logically**
* Know **where to look first** when something breaks
* Think like a **production cloud engineer**, not a tutorial follower

This day is **critical**. Tools don’t fix systems — thinking does.

---

## 1️⃣ The Golden Rule of Debugging (MEMORIZE)

> **Never debug randomly. Always debug layer by layer.**

Most beginners:
❌ Change 5 things at once
❌ Restart everything blindly
❌ Say “AWS is not working”

Professionals:
✅ Isolate
✅ Verify assumptions
✅ Move step-by-step

---

## 2️⃣ The 6-Layer Debugging Model (CORE FRAMEWORK)

You will use this model **for the rest of your career**:

```
1. User / Client
2. DNS
3. Network
4. Compute (EC2 / Lambda)
5. Application
6. Database
```

Always start at the **top** and go **downward**.

---

## 3️⃣ Layer-by-Layer: What to Check

### 🔹 1. User / Client Layer

Questions:

* Is the URL correct?
* Is the browser cache causing issues?
* Does it fail for everyone or only one user?

Quick checks:

* Open in incognito
* Try curl/Postman
* Try from another network

---

### 🔹 2. DNS Layer

Questions:

* Is the domain resolving?
* Does it point to the correct endpoint?

Checks:

```bash
nslookup example.com
ping example.com
```

Common failures:

* Wrong DNS record
* Old IP after EC2 restart
* TTL delay

---

### 🔹 3. Network Layer (MOST COMMON FAILURE)

Check in this exact order:

1. Security Groups
2. NACLs
3. Route Tables
4. Public vs Private subnet

Questions:

* Is the port open?
* Is traffic allowed inbound?
* Is there a route to the internet?

👉 **80% of AWS issues are here**

---

### 🔹 4. Compute Layer

EC2:

* Is instance running?
* CPU maxed?
* Disk full?

Lambda:

* Function errors?
* Timeouts?
* Permissions?

Checks:

* EC2 status checks
* CloudWatch metrics

---

### 🔹 5. Application Layer

Questions:

* Is the app process running?
* Is it listening on `0.0.0.0`?
* Is it crashing on startup?

Checks:

```bash
ps aux
ss -tulnp
journalctl
```

---

### 🔹 6. Database Layer

Questions:

* Is DB reachable?
* Credentials correct?
* Connection limits reached?

Checks:

* Security Group allows DB port
* DB status = available
* App logs show DB errors

---

## 4️⃣ Real Debugging Scenario (IMPORTANT)

### Problem:

> Website not loading

Correct thought process:

1. Does DNS resolve?
2. Is port 80/443 open?
3. Is EC2 running?
4. Is app listening?
5. Is DB blocking response?

Wrong approach:
❌ Restart everything
❌ Recreate resources

---

## 5️⃣ CloudWatch-First Mindset

Golden rule:

> **Metrics tell you *what*, logs tell you *why*.**

Always:

* Check metrics first
* Then open logs
* Then fix root cause

---

## 6️⃣ Production Habits You Must Build

✔ Change one thing at a time
✔ Verify before and after
✔ Keep notes during incidents
✔ Never assume — confirm

These habits separate **engineers** from **users of AWS**.

---

## 7️⃣ Interview-Ready Explanation (MEMORIZE)

> “I debug cloud systems by isolating failures layer by layer — starting from the client and DNS, then checking networking, compute health, application logs, and finally database connectivity.”

This answer is **very strong**.

---

## 🧠 Day 36 Self-Check (MANDATORY)

Answer out loud:

1. What is the first layer you check?
2. Why is networking the most common failure point?
3. Difference between metrics and logs?
4. Why is random debugging dangerous?

If you can answer calmly → **Day 36 COMPLETE**.

---

## ⏱️ Time Breakdown

* Framework understanding: 25–30 min
* Scenario thinking: 20 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Don’t memorize commands blindly
* Don’t skip the mindset
* Don’t rush to tools

---

### ✅ Day 36 Complete

When ready, say **“Day 37”** and we will move into **Serverless Computing (AWS Lambda fundamentals)** — a major shift in how applications are built and scaled.
