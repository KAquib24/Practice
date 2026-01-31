## ✅ DAY 20 — Amazon S3 Basics (OBJECT STORAGE FOUNDATION)

### 🎯 Objective for Day 20

By the end of today, you will:

* Understand **what S3 is and what it is NOT**
* Know **how S3 stores data**
* Learn **buckets, objects, and regions**
* Identify **real-world use cases** of S3
* Be ready to use S3 safely (hands-on starts Day 21)

Today is **concept-first**. Minimal console clicks.

---

## 1️⃣ What Is S3?

**S3 (Simple Storage Service)** is **object storage**.

Think of S3 as:

> “An infinitely scalable storage system for files, accessed over the internet.”

It is used to store:

* Images
* Videos
* PDFs
* Logs
* Backups
* Static website files

⚠️ S3 is **NOT a server** and **does not run code**.

---

## 2️⃣ How S3 Stores Data (CORE CONCEPT)

S3 stores data as **objects** inside **buckets**.

### 🔹 Bucket

* A container (top-level)
* Has a **globally unique name**
* Exists in a **region**

Example:

```
my-app-assets-bucket
```

---

### 🔹 Object

* Actual file
* Has:

  * Data
  * Key (file name)
  * Metadata

Example:

```
images/logo.png
```

---

## 3️⃣ S3 vs EC2 Storage (VERY IMPORTANT)

| Feature            | EC2 (EBS) | S3            |
| ------------------ | --------- | ------------- |
| Storage type       | Block     | Object        |
| Attached to server | Yes       | No            |
| Scalability        | Limited   | Infinite      |
| Use case           | OS, apps  | Files, assets |

👉 **Rule**:

* EC2 disk = server data
* S3 = shared file storage

---

## 4️⃣ Why S3 Is So Powerful

S3 provides:

* **High durability** (11 nines)
* Automatic replication
* No server management
* Pay only for storage used

Companies love S3 because:

* It scales automatically
* It is extremely reliable
* It is cost-effective

---

## 5️⃣ Common S3 Use Cases (REAL PROJECTS)

You will see S3 used for:

* Hosting frontend (HTML/CSS/JS)
* Storing user uploads
* Application logs
* Backups
* Data lakes

Most AWS projects **start with S3**.

---

## 6️⃣ Important S3 Concepts (DO NOT SKIP)

### 🔹 Global Namespace

* Bucket names must be unique **across all AWS**
* Example:

  * ❌ `images`
  * ✅ `myapp-images-2026`

---

### 🔹 Region

* Bucket lives in **one region**
* Data stays in that region unless configured

---

### 🔹 Folder Illusion

* S3 has **no real folders**
* Everything is an object with a key

Example:

```
folder1/folder2/file.txt
```

This is just a **key**, not real directories.

---

## 7️⃣ What S3 Does NOT Do (CLEAR CONFUSION)

❌ Run backend code
❌ Replace databases
❌ Act like EC2

It only **stores and serves files**.

---

## 8️⃣ Interview-Ready Explanation

> “S3 is an object storage service used to store and retrieve any amount of data, offering high durability, scalability, and cost efficiency.”

This is a clean, correct answer.

---

## 🧠 Day 20 Self-Check (MANDATORY)

Answer out loud:

1. What is S3 used for?
2. Difference between bucket and object?
3. Why shouldn’t we store app files on EC2 disk?
4. Can S3 run backend code?

If you can answer calmly → Day 20 COMPLETE.

---

## ⏱️ Time Breakdown

* Learning: 30–35 min
* Thinking & mapping: 15 min
* Notes: 10 min

---

## ❌ What NOT to Do Today

* Do NOT create public buckets yet
* Do NOT upload sensitive data
* Do NOT confuse S3 with EC2

---

### ✅ Day 20 Complete

When ready, say **“Day 21”** and we’ll **create your first S3 bucket, upload files, and understand permissions safely**.


---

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

---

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

---


## ✅ DAY 23 — S3 Advanced Concepts (VERSIONING, LIFECYCLE, STORAGE CLASSES)

### 🎯 Objective for Day 23

By the end of today, you will:

* Understand **S3 versioning** and why it matters
* Learn **lifecycle rules** for cost optimization
* Know **S3 storage classes** and when to use each
* Think about S3 like a **production engineer**, not a beginner

No risky actions today. Mostly **concept + light console viewing**.

---

## 1️⃣ S3 Versioning (VERY IMPORTANT)

### What Is Versioning?

S3 versioning:

* Keeps **multiple versions** of the same object
* Protects against:

  * Accidental deletion
  * Accidental overwrite

Example:

* Upload `index.html`
* Upload a new `index.html`
* Old version is still stored

---

### Why Versioning Matters

In real systems:

* Developers overwrite files
* Bugs get deployed
* Rollback is needed

Versioning = **rollback safety**.

---

### When to Enable Versioning

✅ Enable for:

* Critical data
* Static websites
* Important documents

❌ Optional for:

* Temporary files
* Logs (depends)

---

### Console (OBSERVE ONLY)

* S3 → Bucket → Properties
* See **Bucket Versioning**

Do NOT enable yet unless you want to experiment.

---

## 2️⃣ S3 Lifecycle Rules (COST SAVER)

### What Is a Lifecycle Rule?

Lifecycle rules:

* Automatically **move or delete objects**
* Based on **age**

Example:

* Move files to cheaper storage after 30 days
* Delete files after 365 days

---

### Why Companies Use Lifecycle Rules

* Storage grows endlessly
* Old data is rarely accessed
* Lifecycle rules save **huge costs**

---

### Example Rule (Concept)

* Day 0–30 → Standard
* Day 31–90 → Infrequent Access
* Day 91+ → Archive
* Day 365 → Delete

Automation beats manual cleanup.

---

## 3️⃣ S3 Storage Classes (KNOW THE IDEA)

You do NOT memorize all prices.
You memorize **use cases**.

### 🔹 S3 Standard

* Frequently accessed data
* Websites, active files

---

### 🔹 S3 Infrequent Access (IA)

* Accessed occasionally
* Backups, reports

---

### 🔹 S3 Glacier

* Rarely accessed
* Long-term archives
* Retrieval takes minutes–hours

---

### 🔹 S3 Glacier Deep Archive

* Almost never accessed
* Compliance, legal data
* Cheapest, slowest retrieval

---

## 4️⃣ How Professionals Choose Storage Class

Ask 3 questions:

1. How often is data accessed?
2. How quickly is it needed?
3. How much data is there?

Correct class = **cost optimization**.

---

## 5️⃣ Common Beginner Mistakes (AVOID)

❌ Keeping everything in Standard forever
❌ No lifecycle rules
❌ No versioning on important buckets
❌ Deleting data manually

---

## 6️⃣ Interview-Ready Explanations

### Versioning

> “S3 versioning helps protect data by keeping multiple versions of objects, allowing easy recovery from accidental deletions or overwrites.”

### Lifecycle

> “Lifecycle rules automatically transition or delete objects to reduce storage costs over time.”

### Storage Classes

> “Different S3 storage classes balance cost and access frequency based on usage patterns.”

---

## 🧠 Day 23 Self-Check (MANDATORY)

Answer out loud:

1. Why is S3 versioning useful?
2. What problem do lifecycle rules solve?
3. When would you use Glacier?
4. Why not store everything in S3 Standard?

If you can answer calmly → Day 23 COMPLETE.

---

## ⏱️ Time Breakdown

* Learning: 30–35 min
* Console observation: 10–15 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT enable lifecycle rules blindly
* Do NOT archive active data
* Do NOT ignore cost thinking

---

### 🎉 S3 PHASE COMPLETE

You now understand:
✔ Private vs public buckets
✔ Static website hosting
✔ Cost optimization strategies

---

### ▶️ NEXT STEP

Say **“Day 24”** and we move into **VPC basics** — this is where AWS networking really begins.

---

## ✅ DAY 24 — VPC Basics (AWS NETWORKING FOUNDATION)

### 🎯 Objective for Day 24

By the end of today, you will:

* Understand **what a VPC is and why it exists**
* Know **why networking is isolated in AWS**
* Learn **CIDR blocks** at a practical level
* Be ready to understand **subnets, routing, and gateways** next

No complex math. No heavy networking theory.
This is **conceptual clarity** first.

---

## 1️⃣ What Is a VPC?

**VPC (Virtual Private Cloud)** is your **own private network inside AWS**.

Think of it as:

> “A private data center network that only you control, but hosted inside AWS.”

Inside a VPC, you place:

* EC2 instances
* Databases
* Load balancers

By default, **everything is isolated** from the internet.

---

## 2️⃣ Why VPC Exists (VERY IMPORTANT)

Without VPC:

* All AWS resources would be public
* No isolation
* No security control

With VPC:

* Network isolation
* Traffic control
* Security boundaries
* Custom architecture

Every production AWS system **must use VPC correctly**.

---

## 3️⃣ Default VPC vs Custom VPC

### 🔹 Default VPC

* Automatically created by AWS
* Has public subnets
* Easy for beginners
* Used implicitly so far

You have already used **Default VPC** with EC2.

---

### 🔹 Custom VPC

* Fully controlled by you
* You design subnets and routing
* Used in **real production systems**

We will build a **custom VPC step-by-step** starting Day 27.

---

## 4️⃣ CIDR Blocks (DO NOT PANIC)

CIDR defines the **IP address range** of your VPC.

Example:

```
10.0.0.0/16
```

Meaning:

* All IPs from `10.0.0.0` to `10.0.255.255`
* Private IP range
* Used internally only

### You only need to remember:

* `/16` = large network
* `/24` = smaller subnet

No calculations required.

---

## 5️⃣ VPC at High Level (MENTAL MAP)

Inside a VPC you will later have:

```
VPC
 ├── Subnets
 │    ├── Public Subnet
 │    └── Private Subnet
 ├── Route Tables
 ├── Internet Gateway
 └── Security Groups
```

Today → understand **VPC only**
Tomorrow → **Subnets**

---

## 6️⃣ How VPC Fits Into Request Flow

Revisiting your core flow:

```
User → Internet → VPC → EC2 → App → Response
```

If VPC is misconfigured:

* Traffic never reaches EC2
* App appears “down”

Networking problems are **usually VPC-related**.

---

## 7️⃣ What VPC Is NOT (CLEAR CONFUSION)

❌ VPC is not a server
❌ VPC does not run applications
❌ VPC does not replace Security Groups

VPC = **network container**

---

## 8️⃣ Console Exploration (OBSERVE ONLY)

Go to:

* VPC → Your VPCs
* Look at:

  * Default VPC
  * CIDR block
  * Region

Do **NOT** create or delete anything today.

---

## 9️⃣ Interview-Ready Explanation

> “A VPC is a logically isolated virtual network in AWS that allows control over IP addressing, subnets, routing, and network security.”

This is a **perfect junior-level answer**.

---

## 🧠 Day 24 Self-Check (MANDATORY)

Answer out loud:

1. What is a VPC?
2. Why does AWS isolate networking?
3. What is CIDR used for?
4. Are EC2 instances always inside a VPC?

If you can answer calmly → Day 24 COMPLETE.

---

## ⏱️ Time Breakdown

* Learning & thinking: 30–35 min
* Console observation: 10–15 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT create VPCs yet
* Do NOT touch routing
* Do NOT panic about CIDR

---

### ✅ Day 24 Complete

When ready, say **“Day 25”** and we will move to **Subnets (Public vs Private)** — this is where VPC becomes practical.

---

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
 
---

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

---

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


---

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


---

## ✅ DAY 29 — Launch EC2 Inside Custom VPC (PUBLIC vs PRIVATE BEHAVIOR)

### 🎯 Objective for Day 29

By the end of today, you will:

* Launch **one EC2 in a public subnet**
* Launch **one EC2 in a private subnet**
* Visually and practically understand **why one is reachable and the other is not**
* Lock in **VPC networking behavior** permanently

This is a **hands-on proof day**.

---

## 1️⃣ What We Are Proving Today

You will **see with your own eyes** that:

* Public subnet + IGW + route → ✅ Internet access
* Private subnet + no IGW route → ❌ No direct internet access

Once you experience this, VPC clicks forever.

---

## 2️⃣ Launch EC2 in PUBLIC Subnet

### Step-by-step

1. Go to **EC2 → Launch instance**
2. **Name**: `ec2-public-day29`
3. **AMI**: Ubuntu LTS
4. **Instance type**: `t2.micro` / `t3.micro`
5. **Key pair**: Use existing key
6. **Network settings**:

   * VPC: `vpc-custom-day27`
   * Subnet: `public-subnet-1`
   * Auto-assign public IP: **Enable**
7. **Security Group**:

   * Create new: `sg-public-day29`
   * Allow:

     * SSH (22) → My IP
     * HTTP (80) → Anywhere
8. Launch instance

Wait until **Running**.

---

## 3️⃣ Test Public EC2 (MANDATORY)

### SSH into it

```bash
ssh -i your-key.pem ubuntu@<PUBLIC_IP>
```

### Install nginx

```bash
sudo apt update
sudo apt install nginx
systemctl status nginx
```

### Test in browser

```
http://<PUBLIC_IP>
```

You should see **Welcome to nginx**.

✔ Public subnet works.

---

## 4️⃣ Launch EC2 in PRIVATE Subnet

### Step-by-step

1. Launch new EC2
2. **Name**: `ec2-private-day29`
3. **AMI**: Ubuntu LTS
4. **Instance type**: Free Tier
5. **Key pair**: Same
6. **Network settings**:

   * VPC: `vpc-custom-day27`
   * Subnet: `private-subnet-1`
   * Auto-assign public IP: **Disable**
7. **Security Group**:

   * Create new: `sg-private-day29`
   * Allow:

     * SSH (22) → ONLY from `sg-public-day29` (important)
8. Launch instance

---

## 5️⃣ Observe the Difference (IMPORTANT)

* Public EC2:

  * Has public IP
  * SSH works
  * Browser access works

* Private EC2:

  * ❌ No public IP
  * ❌ Cannot SSH from your laptop
  * ✔ Exists safely inside VPC

This is **correct behavior**.

---

## 6️⃣ (Concept) How You’d Access Private EC2

In real systems:

* SSH into **public EC2 (bastion)**
* From there → SSH into private EC2

We don’t need to do it today.
Understanding is enough.

---

## 7️⃣ What You Just Learned (CRITICAL)

You now understand:

* Public vs private subnet behavior
* Role of route tables
* Why databases are private
* Why NAT Gateway exists (later)

This is **real AWS networking**.

---

## 8️⃣ Interview-Ready Explanation

> “I launched EC2 instances in both public and private subnets to validate routing behavior. Public subnet instances were internet-accessible via an Internet Gateway, while private subnet instances had no direct internet exposure.”

This is an **excellent practical answer**.

---

## 🧠 Day 29 Self-Check (MANDATORY)

Answer out loud:

1. Why does the public EC2 have internet access?
2. Why can’t you SSH directly into private EC2?
3. What controls public vs private behavior?
4. Where would a database be placed?

If you can answer calmly → **Day 29 COMPLETE**.

---

## ⏱️ Time Breakdown

* Public EC2: 25–30 min
* Private EC2: 20–25 min
* Understanding & self-check: 10–15 min

---

## ❌ What NOT to Do Today

* Do NOT add IGW route to private subnet
* Do NOT open private EC2 to the internet
* Do NOT forget to stop instances after testing

---

### 🎉 VPC HANDS-ON COMPLETE

You now **truly understand AWS networking**.

---

### ▶️ NEXT STEP

Say **“Day 30”** and we move to **Databases (RDS basics)** — how real applications store data securely in AWS.

---

## ✅ DAY 30 — RDS Basics (MANAGED DATABASE FUNDAMENTALS)

### 🎯 Objective for Day 30

By the end of today, you will:

* Understand **what RDS is and why it exists**
* Know **why databases should NOT run directly on EC2 (in most cases)**
* Learn **RDS components and deployment concepts**
* Be ready to **launch an RDS instance safely** on Day 31

Today is **concept-first**. No database creation yet.

---

## 1️⃣ What Is RDS?

**RDS (Relational Database Service)** is a **managed database service** in AWS.

It lets you run databases like:

* MySQL
* PostgreSQL
* MariaDB
* Oracle
* SQL Server

Without managing:

* OS
* Patching
* Backups
* Failover (most of it)

Think of RDS as:

> “A database you use, not a database you babysit.”

---

## 2️⃣ Why NOT Run Databases on EC2? (VERY IMPORTANT)

You *can* run a DB on EC2, but you **shouldn’t** unless required.

### ❌ Database on EC2 means YOU manage:

* OS updates
* DB installation
* Backups
* Replication
* Failover
* Security hardening

### ✅ RDS means AWS manages:

* Automated backups
* Patching
* Monitoring
* High availability (Multi-AZ)
* Recovery

👉 **RDS reduces operational risk**.

---

## 3️⃣ RDS in Cloud Architecture

Revisiting your architecture:

```
User → EC2 / Lambda → RDS → Response
```

Important:

* RDS is **inside a VPC**
* Usually placed in a **private subnet**
* Accessed only by application servers

This is **secure-by-design**.

---

## 4️⃣ Core RDS Concepts (MUST KNOW)

### 🔹 DB Instance

* The actual database server
* Has CPU, memory, storage

---

### 🔹 DB Engine

* MySQL / PostgreSQL etc.
* Determines features and SQL behavior

---

### 🔹 Storage

* Allocated size
* Grows automatically (if enabled)

---

### 🔹 Endpoint

* DNS name used to connect
* Example:

  ```
  mydb.xxxxxx.ap-south-1.rds.amazonaws.com
  ```

Never connect via IP — always endpoint.

---

## 5️⃣ High Availability (Multi-AZ) — CONCEPT ONLY

**Multi-AZ**:

* Standby DB in another AZ
* Automatic failover
* Used in production

For learning:

* ❌ Not required
* Costs more

We will use **Single-AZ**.

---

## 6️⃣ RDS Security (CRITICAL)

RDS is protected by:

* **VPC placement**
* **Security Groups**
* **No public IP** (by default)

Golden rule:

> Databases should **never** be publicly accessible.

---

## 7️⃣ Cost Awareness (IMPORTANT)

RDS costs include:

* Instance size
* Storage
* Backup retention

For learning:

* Use smallest instance
* Free Tier if eligible
* Delete when done

---

## 8️⃣ Interview-Ready Explanation

> “RDS is a managed relational database service that handles backups, patching, and availability, allowing developers to focus on application logic instead of database operations.”

This is a **strong and correct answer**.

---

## 🧠 Day 30 Self-Check (MANDATORY)

Answer out loud:

1. What problem does RDS solve?
2. Why not run DB on EC2?
3. Where should RDS be placed in VPC?
4. What is an RDS endpoint?

If you can answer calmly → **Day 30 COMPLETE**.

---

## ⏱️ Time Breakdown

* Learning & diagrams: 30–35 min
* Thinking & explanation: 15 min
* Notes & self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT launch RDS yet
* Do NOT make DB public
* Do NOT skip understanding cost

---

### ▶️ NEXT STEP

Say **“Day 31”** and we will **launch a MySQL RDS instance and connect to it from EC2 (securely)**.


---

## ✅ DAY 31 — Launch RDS (MySQL) + Secure Connection from EC2

### 🎯 Objective for Day 31

By the end of today, you will:

* Launch a **MySQL RDS instance (Free Tier–friendly)**
* Place it **securely in a private subnet**
* Configure **Security Groups correctly**
* **Connect to RDS from EC2** (not from the internet)

This is **real production-style database setup**.

---

## 0️⃣ Safety & Prep (READ FIRST)

* Region: same as your VPC/EC2
* Use **Single-AZ**
* Use **smallest instance**
* Plan to **delete RDS** when finished (cost control)

---

## 1️⃣ Create a DB Subnet Group (REQUIRED)

RDS needs subnets across AZs.

1. Go to **RDS → Subnet groups → Create**
2. **Name**: `rds-subnet-group-day31`
3. **VPC**: `vpc-custom-day27`
4. **Add subnets**:

   * Add `private-subnet-1`
   * (If you have only one private subnet, that’s fine for learning)
5. Create

---

## 2️⃣ Create Security Group for RDS

1. Go to **EC2 → Security Groups → Create**
2. **Name**: `sg-rds-day31`
3. **VPC**: `vpc-custom-day27`
4. **Inbound rule**:

   * Type: MySQL/Aurora
   * Port: `3306`
   * Source: **Security Group** → select your **EC2 public SG** (or app SG)
5. **Outbound**: default (allow all)
6. Create

👉 This ensures **only your EC2 can access the DB**.

---

## 3️⃣ Launch RDS (MySQL)

1. Go to **RDS → Databases → Create database**
2. **Standard create**
3. **Engine**: MySQL
4. **Template**: Free tier
5. **DB instance identifier**: `mysql-day31`
6. **Master username**: `admin`
7. **Password**: strong (save it securely)

### Instance settings

* **DB instance class**: `db.t3.micro` (or Free Tier)
* **Storage**: default

### Connectivity

* **VPC**: `vpc-custom-day27`
* **Subnet group**: `rds-subnet-group-day31`
* **Public access**: ❌ No
* **VPC security group**: `sg-rds-day31`

### Additional settings

* Disable automated backups (optional, to reduce cost)
* Disable deletion protection (learning only)

Create database.

⏳ Creation takes **5–10 minutes**.

---

## 4️⃣ Get RDS Endpoint

Once status = **Available**:

* Click DB → copy **Endpoint**
* Example:

  ```
  mysql-day31.xxxxxx.ap-south-1.rds.amazonaws.com
  ```

You will **never** get a public IP. This is correct.

---

## 5️⃣ Connect to RDS from EC2 (MANDATORY)

### SSH into your **public EC2**:

```bash
ssh -i your-key.pem ubuntu@<PUBLIC_IP>
```

### Install MySQL client:

```bash
sudo apt update
sudo apt install mysql-client -y
```

### Connect using endpoint:

```bash
mysql -h <RDS_ENDPOINT> -u admin -p
```

Enter password.

If you see:

```
mysql>
```

🎉 **Connection successful**.

---

## 6️⃣ Verify DB Works (Quick Check)

Inside MySQL:

```sql
SHOW DATABASES;
CREATE DATABASE testdb;
USE testdb;
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50));
SHOW TABLES;
```

Exit:

```sql
exit;
```

---

## 7️⃣ What You Just Proved (IMPORTANT)

You now understand:

* RDS lives in **private subnet**
* No public access to database
* Security Groups control DB access
* Apps connect using **endpoint**

This is **exactly how production systems work**.

---

## 8️⃣ Common Errors & Fixes

❌ Connection timeout
✔ Check SG allows **EC2 SG**, not IP

❌ “Access denied”
✔ Username/password incorrect

❌ Trying from laptop
✔ DB is private (as it should be)

---

## 9️⃣ Interview-Ready Explanation

> “I deployed an RDS MySQL instance in a private subnet and allowed access only from application EC2 instances using Security Groups, ensuring the database is not publicly accessible.”

Excellent answer.

---

## 🧠 Day 31 Self-Check (MANDATORY)

Answer out loud:

1. Why is RDS private?
2. How does EC2 access RDS securely?
3. What is an RDS endpoint?
4. Why shouldn’t DB be publicly accessible?

If you can answer calmly → **Day 31 COMPLETE**.

---

## ⏱️ Time Breakdown

* RDS setup: 30–40 min
* Connection & testing: 20–25 min
* Understanding & self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT enable public access
* Do NOT share DB credentials
* Do NOT leave RDS running if not practicing

👉 **Stop or delete RDS after practice to avoid cost.**

---

### ▶️ NEXT STEP

Say **“Day 32”** and we’ll cover **DynamoDB (NoSQL) — when relational databases are not the right choice**.


---

## ✅ DAY 32 — DynamoDB (NoSQL) — WHEN RELATIONAL DBs ARE NOT THE RIGHT TOOL

### 🎯 Objective for Day 32

By the end of today, you will:

* Understand **what DynamoDB is**
* Know **when to choose DynamoDB vs RDS**
* Learn **core NoSQL concepts** (tables, items, keys)
* Be ready to build a **serverless data layer** later

Today is **concept-first** with light console observation.

---

## 1️⃣ What Is DynamoDB?

**DynamoDB** is a **fully managed NoSQL key–value database**.

Think of it as:

> “A database designed for massive scale, very fast access, and zero server management.”

AWS manages:

* Servers
* Scaling
* Patching
* Replication

You manage:

* Data model
* Access patterns

---

## 2️⃣ How DynamoDB Is Different from RDS

| Aspect   | RDS (SQL)         | DynamoDB (NoSQL)  |
| -------- | ----------------- | ----------------- |
| Schema   | Fixed tables      | Flexible          |
| Scaling  | Vertical/Manual   | Automatic         |
| Queries  | SQL               | Key-based         |
| Joins    | Yes               | No                |
| Speed    | Good              | Extremely fast    |
| Use case | Complex relations | High-scale access |

👉 **Rule of thumb**

* Complex relationships → **RDS**
* Massive scale, simple access → **DynamoDB**

---

## 3️⃣ Core DynamoDB Concepts (MUST KNOW)

### 🔹 Table

* Collection of items
* Like a table, but **schema-light**

---

### 🔹 Item

* A single record
* Like a row
* Can have different attributes per item

---

### 🔹 Attributes

* Key–value pairs
* Flexible per item

---

### 🔹 Primary Key (CRITICAL)

Two types:

**1) Partition Key**

* Required
* Determines where data is stored

**2) Partition Key + Sort Key**

* Enables range queries
* Groups related items

Choosing keys is the **most important DynamoDB decision**.

---

## 4️⃣ How You Query DynamoDB

You usually:

* Get item by **primary key**
* Query by **partition + sort key**

You do **not**:

* Run joins
* Scan entire table often

Design is **access-pattern driven**.

---

## 5️⃣ When DynamoDB Shines (REAL USE CASES)

Use DynamoDB for:

* User sessions
* Shopping carts
* Event logs
* Leaderboards
* Serverless apps

DynamoDB + Lambda = very common.

---

## 6️⃣ Security & Networking (IMPORTANT)

* DynamoDB is **not inside your VPC**
* Access is controlled by **IAM**
* No Security Groups needed
* No public endpoints to manage

Security is **identity-based**, not network-based.

---

## 7️⃣ Cost Model (HIGH LEVEL)

You pay for:

* Read/Write capacity
* Storage used

Good news:

* **Free Tier** exists
* On-demand capacity simplifies learning

Avoid scans → save cost.

---

## 8️⃣ Console Observation (SAFE)

Go to:

* DynamoDB → Tables
* Explore:

  * Create table screen
  * Partition key field
  * Capacity modes

Do NOT create a table yet unless you want to explore.

---

## 9️⃣ Interview-Ready Explanations

**What is DynamoDB?**

> “DynamoDB is a fully managed NoSQL key–value database designed for high availability, scalability, and low-latency access.”

**DynamoDB vs RDS?**

> “RDS is suited for relational data and complex queries, while DynamoDB is optimized for high-scale, simple access patterns.”

These answers are solid.

---

## 🧠 Day 32 Self-Check (MANDATORY)

Answer out loud:

1. What type of database is DynamoDB?
2. When would you choose DynamoDB over RDS?
3. What is a partition key?
4. Why are joins not common in DynamoDB?

If you can answer calmly → **Day 32 COMPLETE**.

---

## ⏱️ Time Breakdown

* Learning & comparison: 30–35 min
* Console observation: 10–15 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT think DynamoDB replaces all SQL
* Do NOT design tables without access patterns
* Do NOT compare using “better/worse”—use **use cases**

---

### ▶️ NEXT STEP

Say **“Day 33”** and we’ll **compare RDS vs DynamoDB using real scenarios** and lock in the decision-making framework you’ll use in interviews and projects.


---

## ✅ DAY 33 — RDS vs DynamoDB (DECISION-MAKING FRAMEWORK)

### 🎯 Objective for Day 33

By the end of today, you will:

* **Confidently choose** between RDS and DynamoDB
* Explain **why one fits and the other doesn’t** for a given problem
* Answer **interview questions** without hesitation
* Think like an **architect**, not a tool user

No console work today. This is **thinking + reasoning**.

---

## 1️⃣ Stop Asking “Which Is Better?”

The correct question is:

> **“Which database fits this problem?”**

AWS interviews are about **trade-offs**, not favorites.

---

## 2️⃣ The Core Differences (ONE TABLE TO REMEMBER)

| Factor         | RDS (SQL)          | DynamoDB (NoSQL)     |
| -------------- | ------------------ | -------------------- |
| Data structure | Relational tables  | Key–value / document |
| Schema         | Fixed              | Flexible             |
| Relationships  | Strong (joins)     | None                 |
| Query style    | SQL                | Key-based            |
| Scaling        | Vertical / limited | Automatic & massive  |
| Transactions   | Strong             | Limited (but exists) |
| Ops overhead   | Medium             | Very low             |

---

## 3️⃣ Decision Framework (USE THIS ALWAYS)

Ask these **5 questions** in order:

### 1. Do I need joins or complex queries?

* **Yes** → RDS
* **No** → DynamoDB

---

### 2. Is data highly relational?

* Users ↔ Orders ↔ Payments
  → **RDS**

---

### 3. Do I need extreme scale with predictable access?

* Millions of reads/writes
  → **DynamoDB**

---

### 4. Is schema likely to change frequently?

* Changing attributes
  → **DynamoDB**

---

### 5. Do I want minimal ops work?

* Serverless mindset
  → **DynamoDB**

This framework alone is **interview gold**.

---

## 4️⃣ Real-World Scenarios (VERY IMPORTANT)

### Scenario 1 — E-commerce App

* Users
* Orders
* Products
* Payments

👉 **RDS**
Why?

* Relationships
* Transactions
* Joins

---

### Scenario 2 — User Login Sessions

* UserID → Session data
* Fast reads
* No joins

👉 **DynamoDB**
Why?

* Key-based access
* High scale
* Low latency

---

### Scenario 3 — Blog Website

* Posts
* Authors
* Comments

👉 **RDS**
Why?

* Relationships
* Query flexibility

---

### Scenario 4 — Event Logging System

* Millions of events/day
* Simple writes
* Rare reads

👉 **DynamoDB**
Why?

* Massive write throughput
* Serverless scale

---

## 5️⃣ Common Beginner Mistakes (AVOID)

❌ Using DynamoDB for relational data
❌ Using RDS for massive key-value access
❌ Designing DynamoDB like SQL
❌ Ignoring access patterns

Remember:

> **DynamoDB is designed around access patterns, not queries.**

---

## 6️⃣ Interview Questions & PERFECT ANSWERS

### Q: Why not use DynamoDB everywhere?

**A:**

> “DynamoDB is excellent for key-based access at scale, but it lacks complex querying and relational features, which makes RDS a better choice for relational data.”

---

### Q: Why not use RDS for everything?

**A:**

> “RDS works well for relational workloads, but it doesn’t scale as seamlessly as DynamoDB for high-throughput, low-latency access patterns.”

---

### Q: Can you use both in one system?

**A:**

> “Yes. Many systems use RDS for transactional data and DynamoDB for high-scale access patterns like sessions or caching.”

This answer shows **senior-level thinking**.

---

## 7️⃣ Mini Exercise (DO THIS)

For each app, say **RDS or DynamoDB and WHY**:

1. Chat messages
2. Banking transactions
3. Product catalog
4. IoT sensor data
5. User profile storage

If you can justify → you understand databases.

---

## 🧠 Day 33 Self-Check (MANDATORY)

Answer out loud:

1. One reason to choose RDS
2. One reason to choose DynamoDB
3. Why joins matter
4. Why access patterns matter

If you can answer calmly → **Day 33 COMPLETE**.

---

## ⏱️ Time Breakdown

* Comparison & thinking: 30–35 min
* Scenario reasoning: 15–20 min
* Self-check: 10 min

---

## ❌ What NOT to Do Today

* Don’t memorize services
* Don’t argue “better/worse”
* Don’t skip reasoning

---

### 🎉 DATABASE PHASE COMPLETE

You now:
✔ Understand SQL vs NoSQL
✔ Can choose correctly
✔ Can explain decisions clearly

---

### ▶️ NEXT STEP

Say **“Day 34”** and we’ll move to **CloudWatch (Monitoring & Logs)** — this is how you know what’s happening in production.

---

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

---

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

---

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

---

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

---

## ✅ DAY 38 — Build Your First AWS Lambda Function (HANDS-ON)

### 🎯 Objective for Day 38

By the end of today, you will:

* Create a **real AWS Lambda function**
* Understand the **Lambda handler**
* See **logs in CloudWatch**
* Invoke Lambda manually and via test events
* Be comfortable with the **Lambda console**

This is your **first true serverless hands-on day**.

---

## 1️⃣ What We Are Building Today

A **simple Lambda function** that:

* Takes an input event
* Returns a response
* Logs execution details

No API Gateway yet.
No VPC yet.
Keep it **simple and clean**.

---

## 2️⃣ Create a Lambda Function (STEP-BY-STEP)

1. Go to **AWS Console → Lambda**
2. Click **Create function**
3. Choose **Author from scratch**
4. Configure:

   * **Function name**: `day38-hello-lambda`
   * **Runtime**: Python 3.x (recommended)
   * **Architecture**: x86_64
5. **Execution role**:

   * Choose **Create a new role with basic Lambda permissions**
6. Click **Create function**

✔ Lambda function is created.

---

## 3️⃣ Understand the Lambda Handler (VERY IMPORTANT)

You will see default code like this:

```python
import json

def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'body': json.dumps('Hello from Lambda!')
    }
```

### Key things:

* `lambda_handler` → entry point
* `event` → input data
* `context` → runtime metadata
* Function **returns**, it does not stay running

---

## 4️⃣ Test the Lambda Function

1. Click **Test**
2. Create new test event
3. Name: `test-event`
4. Leave default JSON
5. Click **Test**

Expected result:

* Status: **Succeeded**
* Response:

  ```json
  "Hello from Lambda!"
  ```

✔ Lambda executed successfully.

---

## 5️⃣ Modify the Function (DO THIS)

Update the code:

```python
import json

def lambda_handler(event, context):
    name = event.get("name", "World")

    return {
        'statusCode': 200,
        'body': json.dumps(f"Hello, {name} from AWS Lambda!")
    }
```

Save.

---

### Test with Custom Input

Test event JSON:

```json
{
  "name": "Aqib"
}
```

Expected output:

```
Hello, Aqib from AWS Lambda!
```

---

## 6️⃣ View Logs in CloudWatch (CRITICAL SKILL)

1. Go to **Monitor → View logs in CloudWatch**
2. Open latest log stream
3. Observe:

   * START
   * END
   * REPORT

### Important insight:

> Every Lambda execution automatically logs to CloudWatch.

This is how you debug Lambda in real systems.

---

## 7️⃣ What You Just Learned (CONNECT THE DOTS)

You now understand:

* How Lambda is created
* How code is executed
* How input/output works
* Where logs go
* Why Lambda is event-driven

This is **core serverless knowledge**.

---

## 8️⃣ Common Beginner Mistakes (AVOID)

❌ Forgetting to save code
❌ Editing wrong handler name
❌ Expecting Lambda to keep running
❌ Ignoring CloudWatch logs

---

## 🔊 Interview-Ready Explanation

> “I created an AWS Lambda function using Python, configured an execution role, tested it with custom events, and analyzed execution logs in CloudWatch.”

This is a **strong practical answer**.

---

## 🧠 Day 38 Self-Check (MANDATORY)

Answer out loud:

1. What triggers Lambda execution?
2. What is the handler?
3. Where do Lambda logs go?
4. Why doesn’t Lambda keep running?

If you can answer calmly → **Day 38 COMPLETE**.

---

## ⏱️ Time Breakdown

* Function creation: 10–15 min
* Code editing & testing: 20–25 min
* Logs & understanding: 10–15 min

---

## ❌ What NOT to Do Today

* Do NOT add API Gateway yet
* Do NOT attach VPC
* Do NOT overcomplicate logic

---

### ✅ Day 38 Complete

When ready, say **“Day 39”** and we’ll expose this Lambda using **API Gateway (build a real HTTP API)**.
