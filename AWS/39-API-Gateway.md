## ✅ DAY 39 — API Gateway (Expose Lambda as an HTTP API)

### 🎯 Objective for Day 39

By the end of today, you will:

* Understand **what API Gateway is and why it exists**
* Expose your **Lambda function as a real HTTP endpoint**
* Learn **request → Lambda → response** flow
* Test a **public API URL** end to end

This is where **serverless becomes a real backend**.

---

## 1️⃣ What Is API Gateway?

**API Gateway** is a fully managed service that:

* Accepts HTTP requests
* Routes them to backend services (Lambda, EC2, etc.)
* Handles authentication, throttling, and routing

Think of it as:

> “The front door to your backend.”

Without API Gateway:

* Lambda cannot be called from a browser directly

---

## 2️⃣ Why Lambda Needs API Gateway

Lambda:

* Runs code
* Has no public URL

API Gateway:

* Creates a public HTTP endpoint
* Converts HTTP request → event
* Converts Lambda response → HTTP response

They are **designed to work together**.

---

## 3️⃣ Choose the Right API Type (IMPORTANT)

API Gateway offers:

* REST API (older, feature-rich)
* **HTTP API (recommended)**

For learning and modern systems:
👉 **Use HTTP API** (simpler, cheaper, faster)

---

## 4️⃣ Create HTTP API (STEP-BY-STEP)

1. Go to **API Gateway**
2. Click **Create API**
3. Choose **HTTP API**
4. Click **Build**

### Configure Integration

* Integration type: **Lambda**
* Lambda function: `day38-hello-lambda`
* API name: `day39-lambda-api`

Click **Next**.

---

## 5️⃣ Configure Routes

1. Route: `GET /hello`
2. Integration target: your Lambda
3. Click **Next**

---

## 6️⃣ Configure Stages

* Stage name: `prod`
* Auto-deploy: enabled

Click **Create**.

---

## 7️⃣ Get Your Public API URL

After creation, you’ll see an endpoint like:

```
https://abcd1234.execute-api.ap-south-1.amazonaws.com/prod/hello
```

This is your **real backend URL**.

---

## 8️⃣ Test Your API (MANDATORY)

Open browser or use curl:

```bash
curl https://<API_ID>.execute-api.<region>.amazonaws.com/prod/hello
```

Expected response:

```
Hello, World from AWS Lambda!
```

🎉 Your Lambda is now a public HTTP API.

---

## 9️⃣ Pass Query Parameters (IMPORTANT)

Modify Lambda code slightly:

```python
import json

def lambda_handler(event, context):
    params = event.get("queryStringParameters") or {}
    name = params.get("name", "World")

    return {
        'statusCode': 200,
        'body': json.dumps(f"Hello, {name} from API Gateway!")
    }
```

Save.

Test in browser:

```
https://<API_URL>/hello?name=Aqib
```

Expected:

```
Hello, Aqib from API Gateway!
```

---

## 10️⃣ Request Flow (LOCK THIS IN)

```
Client
 → API Gateway
   → Lambda
     → Code executes
   ← Response
 ← HTTP response
```

This flow appears **constantly** in interviews.

---

## 11️⃣ CloudWatch Logs (DEBUGGING)

* API Gateway logs request
* Lambda logs execution
* Errors appear in CloudWatch

Always debug:

1. API Gateway response
2. Lambda logs

---

## 12️⃣ Security Preview (DON’T CONFIGURE YET)

API Gateway can support:

* IAM auth
* JWT / Cognito
* API keys
* Rate limiting

We’ll handle security later.

---

## 🔊 Interview-Ready Explanation (MEMORIZE)

> “I exposed a Lambda function using API Gateway HTTP API, creating a public endpoint that routes HTTP requests to the function and returns responses.”

This is a **strong, practical answer**.

---

## 🧠 Day 39 Self-Check (MANDATORY)

Answer out loud:

1. Why does Lambda need API Gateway?
2. Difference between REST API and HTTP API?
3. What converts HTTP request into a Lambda event?
4. Where do you debug if API fails?

If you can answer calmly → **Day 39 COMPLETE**.

---

## ⏱️ Time Breakdown

* API creation: 15–20 min
* Lambda update & testing: 20–25 min
* Understanding & self-check: 10 min

---

## ❌ What NOT to Do Today

* Do NOT secure the API yet
* Do NOT add databases yet
* Do NOT jump ahead

---

### ✅ Day 39 Complete

When ready, say **“Day 40”** and we’ll build a **mini serverless project** using **Lambda + API Gateway + DynamoDB** (this ties everything together).
