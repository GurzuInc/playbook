# 5. Cloud Integration

While we maintain reliable **in-house servers** for core workloads, we also integrate **cloud infrastructure through Amazon Web Services (AWS)** when additional scalability, resilience, or geographic distribution is required.

## Why hybrid

Cloud services let us **dynamically allocate computing resources** and extend our infrastructure beyond local data centers. By combining on-premise systems with cloud resources, we build a **hybrid infrastructure** that can adapt to varying workload demands and provide high availability.

This hybrid approach gives us the best balance of:

- **Performance** — predictable latency from on-prem for steady workloads.
- **Reliability** — cloud redundancy and multi-region failover when uptime is critical.
- **Cost efficiency** — scale up in the cloud only when we actually need to.

## When we reach for the cloud

We utilize AWS cloud services for:

- **Auto-scaling applications** — automatically increasing or decreasing compute capacity based on system load (typical for AD-tech impression pipelines and seasonal travel-tech traffic spikes).
- **High-traffic systems** — leveraging scalable compute and load balancing to maintain performance during peak usage.
- **Global content delivery** — using distributed content delivery networks to reduce latency for users in different regions, with Cloudflare R2 commonly fronting our Rails Active Storage assets.
- **Disaster recovery and redundancy** — replicating infrastructure across multiple availability zones to ensure service continuity.
- **Backup and archival storage** — secure and durable storage for application data, logs, and system backups.
- **Managed infrastructure services** — managed databases, storage, and networking services that reduce operational complexity.

## AWS services we commonly use

| AWS Service | Purpose / Use Case |
|---|---|
| **EC2** | Scalable virtual servers for running applications and workloads. |
| **S3** | Secure, durable object storage for backups, logs, and static content. |
| **RDS** | Managed relational databases for production and staging environments. |
| **CloudWatch** | Monitoring, logging, and alerting for infrastructure and applications. |
| **IAM** | Access control and security management for users, roles, and policies. |
| **Auto Scaling** | Dynamically adjusts compute resources to handle varying workloads. |
| **Route 53** | DNS management and routing for high availability and geographic distribution. |
| **Elastic Load Balancing (ELB)** | Distributes traffic across multiple servers to ensure availability. |
| **Backup & Glacier** | Long-term backup and archival storage for disaster recovery. |

## Practices we follow

- **IAM by least privilege.** Each role has only the permissions it needs. Root accounts are not used for daily work.
- **Multi-AZ by default for production.** Single-AZ deployments are exceptions, not the norm.
- **Tag everything.** Resources are tagged with project, environment, and owner — for cost tracking and clean teardown.
- **Cost reviews.** Cloud bills are reviewed regularly; idle or oversized resources are pruned.
- **Region awareness.** Data residency, latency, and compliance dictate region choices — not convenience.

This hybrid cloud approach provides the best balance between performance, reliability, and cost efficiency, allowing us to **scale infrastructure when needed** while **maintaining control over core systems**.

---

Previous: [← Container-Based Infrastructure](./04-containerization.md) | Next: [Environment Management →](./06-environment-management.md)
