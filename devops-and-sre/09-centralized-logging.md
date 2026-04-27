# 9. Centralized Logging

We maintain **centralized logging systems** that collect logs from all services and infrastructure components into a single, searchable place.

## Why centralized logging

Centralized logging enables our engineers to:

- **Debug issues faster** — search across services from one interface.
- **Trace system events** — follow a request as it crosses service boundaries.
- **Perform root-cause analysis** — correlate events from application, infrastructure, and external services.
- **Maintain compliance and auditing** — keep tamper-resistant records of access and changes.

Centralized logging dramatically **reduces troubleshooting time** and **improves system reliability**.

## What we log

- **Application logs** — request handling, business events, errors, warnings.
- **Infrastructure logs** — server, container, and orchestrator events.
- **Security logs** — authentication, authorization, and access attempts.
- **Audit logs** — administrative actions and configuration changes.

## Practices we follow

- **Structured logging.** Logs are emitted as structured records (JSON or similar), not just free-form text — they should be machine-parseable.
- **Consistent fields.** Common fields (timestamp, level, service, request ID, user ID where appropriate) follow a shared schema across services.
- **No secrets in logs.** Tokens, passwords, full payment details, and personal data are filtered or redacted at the source — never logged in the clear.
- **Right level, right place.** `DEBUG` for development, `INFO` for normal operations, `WARN` for unusual but recoverable situations, `ERROR` for failures.
- **Retention with intention.** Log retention is set based on value and compliance requirements — not "keep everything forever."
- **Searchable and indexed.** Logs are indexed so engineers can find what they need in seconds, not minutes.

## Logs vs. metrics vs. traces

Logs are part of a broader observability picture, alongside [metrics](./08-monitoring-and-observability.md) and traces:

| Signal | Best for |
|---|---|
| **Metrics** | "Is something wrong?" — aggregate health, latency, error rates. |
| **Logs** | "What exactly happened?" — discrete events with context. |
| **Traces** | "Where did time go?" — following a single request across services. |

Each signal answers a different question. Centralized logging is one piece of the picture — not the whole picture.

---

Previous: [← Monitoring & Observability](./08-monitoring-and-observability.md) | Next: [Backup & Disaster Recovery →](./10-backup-and-disaster-recovery.md)
