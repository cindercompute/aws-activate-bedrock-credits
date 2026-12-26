# AWS Activate & Amazon Bedrock Credits — Zero-Root IAM Guardrails (Claude Opus 5.5 / 5.6)

Open-source IAM scoping and billing-offset verification checklist for startup engineering teams holding unused or expiring **AWS Activate** allocations.

- **Interactive Surplus Capacity & Settlement Estimator:** [cindercompute.com/aws-activate-bedrock-credits](https://cindercompute.com/aws-activate-bedrock-credits)
- **Multi-Cloud Expiring Credits Hub (EN / FR / ES / PL / DE):** [cindercompute.com/unused-cloud-credits-expiring](https://cindercompute.com/unused-cloud-credits-expiring)
- **Cloud Consultant, DevOps & Fractional CFO Referral Program (8%–10% Share):** [cindercompute.com/partners](https://cindercompute.com/partners)

## Architecture Principles
1. **100% Root Ownership Retained:** Never transfer AWS root credentials, MFA, or billing profiles.
2. **Scoped `bedrock:InvokeModel` Only:** Explicit `Deny` on `iam:*`, `billing:*`, `organizations:*`, `ec2:*`, and `s3:*`.
3. **Hard AWS Budgets Ceilings:** Configure a `$50` budget alert prior to running a `$10–$20` Cost Explorer credit-offset smoke test (`Charge Type: Credit`).
4. **Regional Marketplace Payment Check:** Ensure international USD/EUR/AED/SGD Visa/Mastercard profiles are active so Bedrock Anthropic Claude Opus 5.5 / 5.6 invokes cleanly.

See [`bedrock-claude-opus-iam.json`](./bedrock-claude-opus-iam.json) for the drop-in policy template.