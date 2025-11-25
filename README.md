# AWS Cost Optimization: Sandbox Environment Budget Alerting with Email Notifications  

```markdown
# AWS Sandbox Cost Monitoring with Budgets & Email Alerts

This guide explains how to set up an AWS Budget that monitors only your sandbox/non-production resources and sends you email alerts when costs approach or exceed your defined limit (e.g., $10 / ₹500 per month).

Perfect for personal accounts, labs, or sandbox environments where you want to avoid surprise bills.

## Why This Setup?

- Automatically tracks only resources tagged as `Environment=Sandbox`
- Sends email alerts at 80%, 100%, or any custom threshold
- Zero extra cost (AWS Budgets and SNS email are free for reasonable usage)
- Prevents accidental overspending in playground environments

## Prerequisites

- An AWS account with billing access
- Permission to:
  - Manage tags on resources
  - Create SNS topics and subscriptions
  - Create and manage AWS Budgets

## Architecture Overview

```
Tagged Resources (Environment=Sandbox)
           ↓
      AWS Cost Explorer
           ↓
      AWS Budget (filtered by tag)
           ↓
      SNS Topic → Email Subscription → Your Inbox
```

## Step-by-Step Implementation

### Step 1: Define Your Monthly Budget Limit

Decide how much you're comfortable spending on sandbox per month.

**Common examples:**
- $5, $10, $20
- ₹300, ₹500, ₹1000

We'll use **$10 per month** in this guide.

### Step 2: Tag All Sandbox Resources

Tag every resource that belongs to your sandbox environment.

**Recommended tag:**
- Key:   `Environment`
- Value: `Sandbox`  (case-sensitive)

Resources to tag:
- EC2 instances
- RDS databases
- S3 buckets
- Lambda functions
- EKS/EFS/VPC endpoints
- Any other billable service

> Tip: Use AWS Tag Policies or Tag Editor to bulk-tag existing resources.

### Step 3: Create an SNS Topic for Alerts

1. Go to **Amazon SNS** → **Topics** → **Create topic**
2. Type: **Standard**
3. Name: `sandbox-budget-alerts` (or any name you prefer
4. Click **Create topic**
5. After creation, go to **Subscriptions** → **Create subscription**
   - Protocol: `Email`
   - Endpoint: `your-email@example.com`
6. Click **Create subscription**
7. Check your inbox (and spam) → Click **Confirm subscription**
   → You will see "Subscription confirmed!"

You now have a working email notification channel.

### Step 4: Create the AWS Budget

1. Open **AWS Billing and Cost Management** console  
   → https://console.aws.amazon.com/billing/
2. In the left menu → **Budgets** → **Create budget**
3. Budget setup:
   - Budget type: **Cost budget**
   - Name: `Sandbox Monthly Budget`
   - Period: **Monthly**
   - Budgeting method: **Fixed**
   - Budgeted amount: `$10` (or your chosen amount)
4. Click **Configure alerts**

### Step 5: Configure Alert Thresholds

Add one or more alerts:

| Threshold | Type         | Notification |
|----------|--------------|--------------|
| 80%      | Actual spend | Recommended  |
| 100%     | Actual spend | Critical     |
| 120%     | Forecasted  | Optional (early warning) |

For each alert:
- Threshold: e.g., `80%`
- Alert type: `Actual` or `Forecasted`
- Notification: Select **SNS topic** → `sandbox-budget-alerts`

### Step 6: Scope the Budget to Sandbox Only (Critical Step!

Scroll down to **Budget scope** → **Configure filters**

Click **Add filter** → Choose:
- Filter type: **Tag**
- Tag key: `Environment`
- Tag values: `Sandbox`

This ensures the budget only tracks resources with `Environment=Sandbox`.

### Step 7: Review & Create

- Click **Create budget**

Done! Your budget is now active.

## Sample Email Alert You Will Receive

Subject: `AWS Budget Alert - Sandbox Monthly Budget has exceeded threshold`

Body:
> Your AWS Budget "Sandbox Monthly Budget" has exceeded the alert threshold of 80% ($8.00 USD) of your budgeted amount ($10.00 USD) for the current month.

## How to Test the Setup

Since real costs take ~12–24 hours to appear:

**Fast test method (recommended):**
1. Launch a tiny `t3.micro` or `t4g.micro` EC2 instance
2. Tag it with `Environment=Sandbox`
3. Let it run for a few hours
4. Optionally, generate some S3 traffic or Lambda invocations
5. Wait up to 24 hours → Cost Explorer updates
6. Once actual spend > $8 → you get 80% alert email

**Alternative:** Use AWS Budget "Test alert" feature (available in some regions) or wait for monthly cycle.

## Bonus: Automate with Terraform (Optional)

```hcl
resource "aws_budgets_budget" "sandbox" {
  name              = "Sandbox-Monthly-Budget"
  budget_type       = "COST"
  limit_amount      = "10"
  limit_unit        = "USD"
  time_unit         = "MONTHLY"

  cost_filter {
    name = "TagKeyValue"
    values = [
      "Environment$Sandbox"
    ]
  }

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 80
    threshold_type             = "PERCENTAGE"
    notification_type          = "ACTUAL"
    subscriber_sns_topic_arns  = [aws_sns_topic.sandbox_alerts.arn]
  }

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 100
    threshold_type             = "PERCENTAGE"
    notification_type          = "ACTUAL"
    subscriber_sns_topic_arns  = [aws_sns_topic.sandbox_alerts.arn]
  }
}

resource "aws_sns_topic" "sandbox_alerts" {
  name = "sandbox-budget-alerts"
}
```

## Best Practices

- Always tag new resources via automation (CDK, Terraform, CLI)
- Set up multiple budgets if you have dev/test/staging
- Enable AWS Cost Anomaly Detection for extra safety
- Review Cost Explorer monthly even with alerts
