# 1. Overview: DevOps Practices at Gurzu

## DevOps practices that power reliable & scalable software

Modern software development requires more than just writing code. To deliver reliable, secure, and scalable applications, companies must adopt strong DevOps practices that streamline development, deployment, and operations.

At Gurzu, DevOps is deeply integrated into our engineering culture. We follow proven practices that ensure:

- **Faster delivery** through automated pipelines and consistent environments.
- **High reliability** through monitoring, observability, and disaster recovery.
- **Strong security** built into every stage of the workflow.
- **Seamless scalability** through containerization, cloud integration, and infrastructure as code.

## What this playbook covers

The chapters in this playbook walk through the practices we apply on every project — from how code is integrated and shipped, to how it is hosted, monitored, secured, and recovered when things go wrong.

| Area | Chapters |
|---|---|
| **Source & Delivery** | [Code Integration](./02-code-integration.md), [CI/CD](./03-ci-cd.md), [Containerization](./04-containerization.md) |
| **Infrastructure** | [Cloud Integration](./05-cloud-integration.md), [Environments](./06-environment-management.md), [Automation & IaC](./07-automation-and-iac.md) |
| **Reliability** | [Monitoring](./08-monitoring-and-observability.md), [Logging](./09-centralized-logging.md), [Backup & DR](./10-backup-and-disaster-recovery.md), [Scalability](./11-scalability-and-performance.md) |
| **Security** | [Security & Data Protection](./12-security-and-data-protection.md) |

## How to read it

- Each chapter is **self-contained** — you can read just the one relevant to your task.
- Tools mentioned (Git, GitHub, Docker, AWS, Grafana, Uptime Kuma, Ansible, GitHub Actions) are our **current defaults**, not mandates. The principles are stable; the tools may evolve.
- Where we say "we", we mean Gurzu's engineering teams. Where we say "should", treat it as a strong default — deviate only with a clear reason and team agreement.

---

Next: [Code Integration (Git & GitHub) →](./02-code-integration.md)
