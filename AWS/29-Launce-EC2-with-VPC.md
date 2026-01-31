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
