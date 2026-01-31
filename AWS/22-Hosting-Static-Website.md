## ✅ DAY 22 — Host a Static Website on S3 (REAL FRONTEND DEPLOYMENT)

### 🎯 Objective for Day 22

By the end of today, you will:

* Host a **real static website** on S3
* Understand **when and why S3 can serve websites**
* Safely configure **public access for a specific use case**
* Clearly differentiate **private buckets vs public website buckets**

This is your **first frontend deployment on AWS**.

---

## 1️⃣ What “Static Website” Means (CLEAR FIRST)

A **static website**:

* Uses **HTML, CSS, JavaScript**
* Has **no backend logic**
* Does NOT need a server like EC2

Perfect use case for **S3**.

Examples:

* Portfolio
* Landing page
* Documentation site

---

## 2️⃣ Prepare Website Files (LOCAL)

Create a folder on your system with these files:

### `index.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>My First AWS Site</title>
</head>
<body>
  <h1>Hello from AWS S3</h1>
  <p>This site is hosted on Amazon S3.</p>
</body>
</html>
```

(Optional) add `error.html`:

```html
<h1>Page not found</h1>
```

---

## 3️⃣ Enable Static Website Hosting (BUCKET LEVEL)

1. Go to **S3 → Your bucket**
2. Open **Properties**
3. Scroll to **Static website hosting**
4. Enable it
5. Choose **Host a static website**
6. Index document: `index.html`
7. Error document: `error.html` (optional)
8. Save changes

AWS will give you a **website endpoint URL** (note it).

---

## 4️⃣ Upload Website Files

1. Go to **Objects**
2. Upload:

   * `index.html`
   * `error.html`
3. Upload complete

---

## 5️⃣ Allow Public Access (CONTROLLED & INTENTIONAL)

⚠️ This step is **intentional and specific**.

### Step A — Disable Block Public Access (Bucket Only)

1. Permissions → Block public access
2. Edit
3. Uncheck **all**
4. Save changes

---

### Step B — Add Bucket Policy (READ CAREFULLY)

Go to **Permissions → Bucket policy**, paste this:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
```

Replace `YOUR_BUCKET_NAME` exactly.

Save policy.

---

## 6️⃣ Test Your Website (SUCCESS CHECK)

Open the **S3 website endpoint URL** in browser.

You should see:

```
Hello from AWS S3
```

🎉 **Your website is live on AWS.**

---

## 7️⃣ Understand What You Just Did (IMPORTANT)

You:

* Used S3 as a **web server**
* Made **only GET access public**
* Did NOT expose write/delete permissions

This is **safe, minimal public access**.

---

## 8️⃣ When to Use S3 for Websites (INTERVIEW GOLD)

Use S3 when:

* Website is static
* No backend logic
* High traffic expected
* Cost must be low

Do NOT use S3 when:

* Backend processing required
* Server-side rendering needed

---

## 9️⃣ Common Mistakes (AVOID THESE)

❌ Forgetting bucket policy
❌ Using object URL instead of website endpoint
❌ Making bucket public for uploads
❌ Storing sensitive files in public bucket

---

## 🔊 Interview-Ready Explanation

> “I hosted a static website using Amazon S3 by enabling static website hosting and configuring a bucket policy to allow public read-only access.”

This is a **strong practical answer**.

---

## 🧠 Day 22 Self-Check (MANDATORY)

Answer out loud:

1. Why did we disable Block Public Access?
2. Why do we use bucket policy instead of ACL?
3. Why does S3 work well for static websites?
4. What permissions did we make public?

If you can answer calmly → Day 22 COMPLETE.

---

## ⏱️ Time Breakdown

* File prep: 10–15 min
* S3 configuration: 20–25 min
* Testing & understanding: 15 min

---

## ❌ What NOT to Do Today

* Do NOT upload sensitive files
* Do NOT reuse this bucket for uploads
* Do NOT forget this is a **public bucket**

---

### ✅ Day 22 Complete

When ready, say **“Day 23”** and we will cover **S3 advanced features: versioning, lifecycle rules, and storage classes**.
