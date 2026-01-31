## ✅ DAY 21 — S3 Hands-On: Buckets, Uploads & Permissions (SAFE PRACTICE)

### 🎯 Objective for Day 21

By the end of today, you will:

* Create an **S3 bucket** correctly
* Upload and access **objects**
* Understand **S3 permissions at a high level**
* Avoid the most common **public-access mistakes**

Today is **hands-on**, but controlled.

---

## 1️⃣ Create Your First S3 Bucket (STEP-BY-STEP)

1. Go to **S3 → Buckets → Create bucket**
2. **Bucket name**:

   * Must be globally unique
   * Example: `aqib-aws-day21-assets`
3. **Region**: same as your EC2 (recommended)
4. **Block Public Access**: **KEEP ALL CHECKED** (important)
5. Leave everything else default
6. Click **Create bucket**

👉 You now have a private, safe bucket.

---

## 2️⃣ Upload Objects (FILES)

1. Open your bucket
2. Click **Upload**
3. Upload:

   * An image (`.png/.jpg`) or
   * A text file (`hello.txt`)
4. Click **Upload**

S3 stores these as **objects**.

---

## 3️⃣ Understand Object URLs (IMPORTANT)

Click an uploaded file → **Object URL**

If you open it now:
❌ **Access Denied**

This is expected and **GOOD**.

Why?

* Bucket is private
* No public access allowed

This is how secure systems behave.

---

## 4️⃣ S3 Permissions — HIGH-LEVEL ONLY (TODAY)

There are **3 layers** of S3 access control:

1. **Block Public Access (Account/Bucket)**
2. **Bucket Policy**
3. **Object ACLs** (legacy, avoid)

For now:

* We use **Block Public Access = ON**
* We do NOT touch ACLs

---

## 5️⃣ Why “Block Public Access” Matters

Most data leaks happen because:
❌ Buckets are made public accidentally

AWS added **Block Public Access** to prevent this.

👉 **Golden rule**:

> Keep buckets private by default.

We will intentionally open access **later** for static websites.

---

## 6️⃣ Test Permissions (SAFE CHECK)

Try this:

* Open object URL in browser → **Access Denied**

This confirms:
✔ Bucket is private
✔ Permissions working correctly

---

## 7️⃣ Real-World Usage Pattern

Typical setup:

* **Private S3 bucket** for uploads
* App (EC2/Lambda) accesses S3 via **IAM Role**
* Users never access bucket directly

This is **production architecture**.

---

## 8️⃣ Interview-Ready Explanation

> “By default, S3 buckets should be private. Access is controlled using bucket policies and IAM roles, while Block Public Access prevents accidental exposure.”

This shows security awareness.

---

## 🧠 Day 21 Self-Check (MANDATORY)

Answer out loud:

1. Why is your object URL returning Access Denied?
2. Why should buckets be private by default?
3. What is the purpose of Block Public Access?
4. Should we use ACLs for new projects?

If you can answer → Day 21 COMPLETE.

---

## ⏱️ Time Breakdown

* Bucket creation: 10–15 min
* Upload & testing: 15–20 min
* Understanding & self-check: 15 min

---

## ❌ What NOT to Do Today

* Do NOT disable Block Public Access
* Do NOT upload sensitive data
* Do NOT use ACLs

---

### ✅ Day 21 Complete

When ready, say **“Day 22”** and we will **host a static website on S3** (your first frontend hosted fully on AWS).
