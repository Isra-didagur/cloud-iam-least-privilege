# Cloud IAM Audit & Least Privilege Enforcement (AWS IAM)

A hands-on cloud security lab demonstrating how to identify over-privileged AWS IAM identities, remove dangerous wildcard (`*`) permissions, and enforce least-privilege policies with explicit privilege-escalation guardrails. Built and tested locally using the **Floci AWS Emulator** and **AWS CLI**.

## Objectives
1. Provision an intentionally over-privileged IAM environment simulating common real-world misconfigurations.
2. Verify UI and backend synchronization in Floci Cloud Explorer.
3. Attach and audit inline policies containing wildcard admin (`*:*`) and overly broad service (`s3:*`) permissions.
4. Remediate identities with strict, job-specific least-privilege policies and explicit `Deny` guardrails against IAM privilege escalation.
5. Verify the hardened posture via AWS CLI.

## Before vs. After Security Posture

| Identity | Before (Insecure) | After (Least Privilege) |
| :--- | :--- | :--- |
| **`dev-intern-alex`** | `LegacyAdminAccess` (`Action: "*"`, `Resource: "*"`) | `LeastPrivDevReadOnly` (read-only `Describe`/`List`/`GetUser` + explicit `Deny` on `iam:CreateUser`, `AttachUserPolicy`, `PutUserPolicy`, `DeleteUserPolicy`) |
| **`reporting-svc-bot`** | `LegacyS3FullAccess` (`Action: "s3:*"`, `Resource: "*"`) | `LeastPrivReportsReadOnly` (`s3:ListBucket` & `s3:GetObject` scoped strictly to `arn:aws:s3:::corp-reports-bucket`) |

## Project Structure

```text
cloud-iam-least-privilege/
├── README.md
├── policies/
│   ├── bad-admin-policy.json
│   ├── bad-s3-policy.json
│   ├── least-priv-dev.json
│   └── least-priv-bot.json
└── screenshots/
    ├── 01-create-iam-users.png
    ├── 02-floci-ui-iam-users.png
    ├── 03-before-bad-policies.png
    ├── 04-remediation-applied.png
    └── 05-after-audit-verified.png
```

## Lab Walkthrough & Key Commands

### 1. Environment Setup (Windows PowerShell)
```powershell
$env:AWS_ENDPOINT = "http://localhost:4566"
$env:AWS_ACCESS_KEY_ID = "test"
$env:AWS_SECRET_ACCESS_KEY = "test"
$env:AWS_DEFAULT_REGION = "us-east-1"
```

### 2. Provision & Audit Insecure Identities ("Before")
- Created `dev-intern-alex` and `reporting-svc-bot` via AWS CLI and confirmed both synced live in Floci UI (**Cloud Explorer → Identity**).
- Attached `LegacyAdminAccess` (`policies/bad-admin-policy.json`) and `LegacyS3FullAccess` (`policies/bad-s3-policy.json`).
- Audited policies with `aws iam list-user-policies` and `aws iam get-user-policy`, confirming unrestricted wildcard access.

### 3. Remediation ("After")
```powershell
# Remove wildcard policies
aws --endpoint-url $env:AWS_ENDPOINT iam delete-user-policy --user-name dev-intern-alex --policy-name LegacyAdminAccess
aws --endpoint-url $env:AWS_ENDPOINT iam delete-user-policy --user-name reporting-svc-bot --policy-name LegacyS3FullAccess

# Apply least-privilege policies
aws --endpoint-url $env:AWS_ENDPOINT iam put-user-policy `
  --user-name dev-intern-alex `
  --policy-name LeastPrivDevReadOnly `
  --policy-document file://policies/least-priv-dev.json

aws --endpoint-url $env:AWS_ENDPOINT iam put-user-policy `
  --user-name reporting-svc-bot `
  --policy-name LeastPrivReportsReadOnly `
  --policy-document file://policies/least-priv-bot.json
```

### 4. Verification
```powershell
aws --endpoint-url $env:AWS_ENDPOINT iam list-user-policies --user-name dev-intern-alex
aws --endpoint-url $env:AWS_ENDPOINT iam get-user-policy --user-name dev-intern-alex --policy-name LeastPrivDevReadOnly

aws --endpoint-url $env:AWS_ENDPOINT iam list-user-policies --user-name reporting-svc-bot
aws --endpoint-url $env:AWS_ENDPOINT iam get-user-policy --user-name reporting-svc-bot --policy-name LeastPrivReportsReadOnly
```
Verified that `LegacyAdminAccess` and `LegacyS3FullAccess` were completely removed and only `LeastPrivDevReadOnly` and `LeastPrivReportsReadOnly` remain active.

## Evidence & Screenshots

### 1. Provisioned IAM Users (CLI & Floci UI)
![Create IAM Users](screenshots/01-create-iam-users.png)
![Floci UI IAM Users](screenshots/02-floci-ui-iam-users.png)

### 2. Before: Over-Privileged Wildcard Policies
![Before Bad Policies](screenshots/03-before-bad-policies.png)

### 3. After: Remediation & Verified Least Privilege
![Remediation Applied](screenshots/04-remediation-applied.png)
![After Audit Verified](screenshots/05-after-audit-verified.png)