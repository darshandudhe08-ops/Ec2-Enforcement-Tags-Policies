# Project 2: EC2 Instance Launch with Enforced Tagging Policy Using IAM

## Project Overview

This project demonstrates how to enforce mandatory tagging on EC2 instances using AWS IAM Deny policies. The tag enforcement ensures that no EC2 instance can be launched unless all required identification tags are provided at launch time.

---

## Architecture```
![Architecture](images/Architecture%20Diagram.drawio.png)
```

---

## Required Tags

Every EC2 instance must have the following tags at launch time:

| Tag Key   | Value Example              | Purpose                      |
|-----------|----------------------------|------------------------------|
| Name      | Darshan                    | Instance identification       |
| emailID   | darshandudhe08@gmail.com   | Owner contact email           |
| phoneNo   | 9112857208                 | Owner contact number          |
| Place     | Pune                       | Location/region identifier    |

---

## Technologies Used

- AWS IAM (Identity and Access Management)
- Amazon EC2
- AWS Console
- IAM Condition Keys (`aws:RequestTag`)

---

## Step-by-Step Setup Guide

### Step 1: Create a Test IAM User

1. Go to **AWS Console → IAM → Users → Create User**
2. Username: `test-user`
3. Select **"Attach policies directly"**
4. Attach **`AmazonEC2FullAccess`**
5. Create the user
6. Go to **Security Credentials tab → Create Console Password**

> **Why a separate user?** Root and Admin accounts bypass Deny policies. A restricted IAM user is needed to actually see enforcement in action.
![User-created](images/user-create.png)
---

### Step 2: Create the IAM Deny Policy

1. Go to **IAM → Policies → Create Policy → JSON tab**
2. Paste the following policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyEC2WithoutRequiredTags",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "Null": {
          "aws:RequestTag/Name": "true",
          "aws:RequestTag/emailID": "true",
          "aws:RequestTag/phoneNo": "true",
          "aws:RequestTag/Place": "true"
        }
      }
    }
  ]
}
```

3. Name the policy: `EnforceEC2TagPolicy`
4. Click **Create Policy**

**Policy explanation:**
- `aws:RequestTag/Name` — checks if the "Name" tag was passed at launch
- `"Null": "true"` — condition is true when the tag is absent
- `Effect: Deny` — blocks the action when any tag is missing
- Targets only `instance/*` resource type (not AMI, volume, etc.)

![Policy-created](images/policy-created.png)
---

### Step 3: Attach Policy to Test User

1. Go to **IAM → Users → test-user → Add Permissions**
2. Search for `EnforceEC2TagPolicy` → Attach it

The test user now has:
- `AmazonEC2FullAccess` — allows EC2 launch
- `EnforceEC2TagPolicy` — denies launch if tags are missing

> **IAM Rule:** Deny always overrides Allow. Even with full EC2 access, the Deny policy will block launches when tags are absent.
![Policy-Attached](images/policy-attached.png)
---

### Step 4: Test Without Tags (Expected: FAIL ❌)

1. Open an **Incognito/Private browser window**
2. Log into AWS Console using `test-user` credentials
3. Go to **EC2 → Launch Instance**
4. Leave the **Name field completely empty**
5. Do NOT add any additional tags
6. Click **"Launch instance"**

**Expected result:**
```
Instance launch failed
You are not authorized to perform this operation.
User: arn:aws:iam::XXXXXXXXXXXX:user/test-user is not authorized 
to perform: ec2:RunInstances... with an explicit deny in an 
identity-based policy: EnforceEC2TagPolicy
```
![Denied Without Tags](images/denied-no-tags.png)
---

### Step 5: Test With All Required Tags (Expected: SUCCESS ✅)

1. Click **"Edit instance config"** to go back
2. In the **Name field**, enter: `Darshan`
3. Click **"Add additional tags"** and add:

| Key       | Value                        |
|-----------|------------------------------|
| emailID   | darshandudhe08@gmail.com     |
| phoneNo   | 9112857208                   |
| Place     | Pune                         |

4. Click **"Launch instance"**

**Expected result:** Instance launches successfully with all 4 tags attached.

---

### Step 6: Verify Tags on Running Instance

1. Go to **EC2 → Instances**
2. Select the newly launched instance
3. Click the **Tags tab** at the bottom
4. Verify all 4 tags are present:

| Key       | Value                      |
|-----------|----------------------------|
| Name      | Darshan                    |
| emailID   | darshandudhe08@gmail.com   |
| phoneNo   | 9112857208                 |
| Place     | Pune                       |


![Allowed with Tags](images/allow-using-tags.png)

## Security Considerations

- The Deny policy targets only the `instance` resource type, not AMI, volume, or security group resources
- Root account users bypass IAM Deny policies — always test with a non-root IAM user
- `aws:RequestTag` checks tags at request time (launch), not after the instance is running
- Admin users with `AdministratorAccess` may also bypass Deny policies in some cases
- For organization-wide enforcement, use AWS Organizations + Service Control Policies (SCPs)
- Store sensitive tag values (emails, phone numbers) carefully — avoid hardcoding in scripts

---

## Key Concepts Learned

| Concept | Description |
|---|---|
| `aws:RequestTag` condition key | Checks for tag presence at resource creation time |
| IAM Deny overrides Allow | Fundamental IAM evaluation logic |
| IAM Condition — Null operator | True when a key is absent or null |
| Resource-level IAM targeting | Applying policy only to `instance/*` not all EC2 resources |
| Principle of Least Privilege | test-user has only necessary permissions + enforcement |

---

