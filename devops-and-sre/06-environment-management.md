# 6. Environment Management

To ensure stable development cycles, we maintain **separate environments** for different stages of the software lifecycle. This separation ensures that **testing never affects live systems**, maintaining stability for users.

## Our standard environments

### Development

Used by engineers for **daily development and testing**.

- Frequent change is expected and welcome.
- Data is non-sensitive — synthetic, scrubbed, or seeded.
- Stability is _not_ guaranteed; this is where things break first by design.

### Staging

A **mirror of the production environment**, used for:

- **QA testing** before release.
- **Client demonstrations** and sign-offs.
- **Performance validation** under realistic conditions.
- **Integration testing** with real or near-real external services.

The closer staging is to production, the more useful it is. We aim for parity in:

- Operating system and runtime versions.
- Service topology (same containers, same orchestrator, same proxies).
- Configuration shape (different values, same variables).
- Data shape (anonymized or scrubbed copies of production data where appropriate).

### Production

**Highly secured and optimized infrastructure** used for live applications.

- Access is restricted to a small set of trusted operators.
- Changes go through CI/CD with explicit approval gates.
- Monitoring, logging, alerting, and backups are all in place from day one.
- Manual SSH or console access is the exception, not the routine.

## Why this separation matters

- **Stability for users.** Experiments and broken builds never reach production.
- **Predictable releases.** Catching issues in staging is dramatically cheaper than catching them in production.
- **Clear contracts.** Each environment has a clear purpose and a clear set of expectations — engineers, QA, and clients all know what each one is for.
- **Compliance and auditability.** Production access and changes are traceable.

## Practices we follow

- **No shared state across environments.** Production data does not flow to dev/staging without explicit, documented handling (anonymization, scrubbing, or sampling).
- **Configuration is environment-specific, secrets are environment-specific.** Dev, staging, and production use different credentials — always.
- **Feature flags for risky changes.** Risky features are rolled out behind flags, not by deploying different code to different environments.
- **Promotion, not rebuilding.** The same artifact is promoted from staging to production — not rebuilt at each stage. For a Rails service, that means the exact Docker image Kamal deployed to staging is the one Kamal rolls into production; for a mobile app, it means the build a tester approved on Firebase App Distribution / TestFlight is the one promoted to the Play Store / App Store.

---

Previous: [← Cloud Integration](./05-cloud-integration.md) | Next: [Automation & Infrastructure as Code →](./07-automation-and-iac.md)
