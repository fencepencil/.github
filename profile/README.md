# FencePencil

**Cloud infrastructure to ship your product.**

Push your code. We handle the rest — web apps, databases, cron jobs, and infrastructure deployed across AWS, Azure, and GCP with zero config.

## What we're building

FencePencil is a deployment platform that gives teams production-ready cloud infrastructure without the complexity. One command to deploy. Any cloud. Any framework.

- **Multi-cloud** — AWS, Azure, and GCP from a single workflow
- **Zero config** — framework detection, SSL, DNS, and provisioning handled automatically
- **Infrastructure as code** — Terraform-managed, auditable, and reproducible
- **Customer isolation** — dedicated infrastructure per customer with shared tooling

## Repositories

| Repo                            | Description                                           |
| ------------------------------- | ----------------------------------------------------- |
| `fencepencil-platform`          | Monorepo — API, dashboard, and marketing site         |
| `aws-modules`                   | Reusable Terraform modules for AWS                    |
| `azure-modules`                 | Reusable Terraform modules for Azure                  |
| `infra-aws`                     | AWS infrastructure environments                       |
| `customer-infra-aws-template`   | Template for provisioning new customer infrastructure |
| `customer-bootstrap-aws-remote` | Bootstrap Terraform backend for new AWS accounts      |
