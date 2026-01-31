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
