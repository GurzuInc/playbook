# 10. Backup & Disaster Recovery

To protect against unexpected failures, we implement **automated backup and disaster recovery strategies**.

## What we back up

- **Scheduled database backups** — full and incremental, on a defined cadence.
- **File storage backups** — user-uploaded content, generated artifacts, and application state.
- **Infrastructure snapshots** — point-in-time snapshots of servers and volumes.
- **Geographic backup replication** — copies stored in a different region or availability zone for resilience against site-level failures.

## Why disaster recovery matters

In case of failure — whether from hardware issues, software bugs, accidental deletion, or external events — our disaster recovery processes allow systems to be **restored quickly**, ensuring **business continuity**.

A backup is only as good as the restore. **A backup that has never been restored is a hope, not a plan.**

## Practices we follow

- **Automate backups.** Manual backup processes get skipped, especially under pressure.
- **Define RPO and RTO explicitly.**
  - **RPO (Recovery Point Objective)** — how much data are we willing to lose in a worst case? For a fintech wallet processing live transactions, this is typically minutes; for a marketing site, it can be hours.
  - **RTO (Recovery Time Objective)** — how quickly must we be back online? An OTA booking platform during peak season is held to a much tighter RTO than an internal admin tool.
  - These numbers drive backup frequency, replication strategy, and infrastructure choices, and they should be agreed in writing with the client before launch — not improvised during an incident.
- **Encrypt backups.** Backups contain the same sensitive data as production — they must be protected with the same rigor (encryption at rest, restricted access).
- **Off-site copies.** At least one backup copy lives in a different geographic location from the primary system.
- **Test restores regularly.** Periodic restore drills verify that backups are usable, complete, and within RTO.
- **Document the runbook.** Restore procedures are written down, kept current, and findable when needed (which is rarely a calm moment).
- **Version retention.** Multiple historical versions are kept — protecting against silent corruption that may not be noticed for days.

## A short checklist before going live

- Are databases backed up automatically, with verified restore?
- Are file storage and uploads backed up?
- Are backups encrypted, both in transit and at rest?
- Are at least some backups stored in a separate region?
- Is there a documented, tested recovery runbook?
- Do the team and the client agree on the RPO and RTO?

If any of these is "no," the system is not ready for production traffic.

---

Previous: [← Centralized Logging](./09-centralized-logging.md) | Next: [Scalability & Performance Optimization →](./11-scalability-and-performance.md)
