# 12. Security & Data Protection

Security is **built into every stage** of our DevOps workflow — not bolted on at the end. From source control to deployment to operations, every step has security considerations baked in.

## What our security practices include

- **Secure infrastructure configuration** — hardened defaults, minimal exposed surface, regular patching.
- **Strict access control policies** — role-based access, MFA for privileged accounts, time-bound credentials.
- **HTTPS/TLS encryption** for all services — no plaintext traffic across networks we don't fully control.
- **Firewall protection** — explicit allow-lists, restricted inbound and outbound traffic.
- **Automated vulnerability monitoring** — dependency scanning, image scanning, infrastructure scanning.
- **Secure credential management** — secrets stored in dedicated secret managers, rotated, and never committed to source control.

## Principle of least privilege

We follow the **principle of least privilege**: systems and users have **only the permissions they absolutely need** — nothing more.

In practice that means:

- Service accounts have scoped permissions, not blanket admin rights.
- Production access is granted to a small set of operators, not the whole team.
- Read access is preferred over write access; write access is preferred over admin access.
- Permissions are reviewed periodically and revoked when no longer needed.

This helps maintain **strong protection for client systems and user data**.

## Security across the DevOps lifecycle

| Stage | Security practice |
|---|---|
| **Code** | Secret scanning, dependency scanning, code review for security-sensitive changes. |
| **Build** | Trusted base images, signed artifacts, reproducible builds where possible. |
| **Deploy** | Approval gates, scoped CI secrets, immutable deployment artifacts. |
| **Run** | TLS everywhere, WAF and rate-limiting where appropriate, audit logs for sensitive actions. |
| **Operate** | Patching, vulnerability scanning, periodic access reviews. |
| **Respond** | Documented incident response plan, contact paths, breach notification procedures. |

## Data protection

- **Encryption in transit.** TLS for all client-facing and inter-service traffic that crosses untrusted networks.
- **Encryption at rest.** Databases, backups, and object storage are encrypted at rest.
- **Sensitive data minimization.** We collect and retain only what we need.
- **PII handling.** Personally identifiable information is identified, access-controlled, and logged carefully (and never logged in the clear — see [Centralized Logging](./09-centralized-logging.md)).
- **Backups protected to the same standard as production.** A backup is a copy of production — and deserves the same level of protection (see [Backup & Disaster Recovery](./10-backup-and-disaster-recovery.md)).

## What clients can expect from us

- Their systems are configured to **secure defaults**, not whatever is fastest to set up.
- Access to their data and infrastructure is **logged, scoped, and revocable**.
- Vulnerabilities are **monitored continuously**, not just at launch.
- Incidents have a **response plan**, not an improvised reaction.

## What we don't promise

We don't promise that systems are unhackable, or that security is "done." Security is an **ongoing posture**, not a milestone. What we do promise is to apply known good practices, stay current on threats relevant to our stack, and respond quickly and transparently when something goes wrong.

---

Previous: [← Scalability & Performance Optimization](./11-scalability-and-performance.md) | Back to: [DevOps & SRE Playbook README](./README.md)
