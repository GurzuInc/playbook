# 4. Bug & Defect Tracking

**Bug tracking** is the process of logging and monitoring bugs or errors during software testing. It is also referred to as **defect tracking** or **issue tracking**.

Large systems may have hundreds — or thousands — of defects. Each one needs to be:

- **Evaluated** for impact and validity.
- **Monitored** through its lifecycle.
- **Prioritized** for debugging.

In some cases, bugs may need to be **tracked over a long period of time**, especially when the fix is non-trivial or depends on external work.

> "Defect tracking is an important process in software engineering, as complex and business-critical systems have hundreds of defects."

## Why disciplined defect tracking matters

- **Nothing is forgotten.** Every reported defect has a record, an owner, and a status.
- **Priorities are explicit.** Critical defects rise to the top; low-priority ones don't get lost.
- **Root-cause analysis is possible.** Patterns across defects reveal systemic issues that point fixes can't address.
- **Compliance and audit trails.** A clear defect history is a record of how a release was hardened.
- **Communication with clients** is grounded in evidence, not memory.

## The defect lifecycle (typical)

A defect typically moves through these states:

1. **New / Open** — reported, not yet triaged.
2. **Assigned** — triaged and given an owner.
3. **In Progress** — being investigated or fixed.
4. **Fixed / Resolved** — fix is in code, awaiting verification.
5. **Verified** — QA has confirmed the fix on the appropriate environment.
6. **Closed** — defect is resolved and verified; no further action needed.
7. **Reopened** — the issue recurred and the cycle restarts.
8. **Rejected / Won't Fix / Duplicate** — terminal states with explicit reasoning.

## What a good defect report contains

A defect that anyone on the team can pick up should include:

- **Title** — a one-line summary that says what is broken.
- **Environment** — where it was seen (dev, staging, production), browser/device, version, build.
- **Steps to reproduce** — exact, numbered, deterministic.
- **Expected behavior** — what should have happened.
- **Actual behavior** — what did happen.
- **Severity & priority** — impact on the user vs. urgency to fix.
- **Evidence** — screenshots, video, logs, request/response payloads.
- **Reporter & assignee.**
- **Tags / labels** — feature area, release, customer-reported, etc.

A defect report without reproduction steps is closer to a complaint than a bug.

## Practices we follow

- **One issue per defect.** Don't bundle "five small UI issues" into one ticket — they will resolve at different times and confuse status.
- **Triage on a regular cadence.** Defects don't sit "New" for days waiting to be looked at.
- **Severity vs. priority are separate.** A typo on a marketing page can be critical priority (visible everywhere) but low severity (no functional impact).
- **Verify on the right build.** A "fixed" defect is verified on the build that should contain the fix — not on whatever happens to be deployed.
- **Track defect metrics.** Open vs. closed counts, age of open defects, defect density per area — these inform release readiness.

## Tools we use

To keep track of projects we use **GitLab, Trello, and Jira** depending on the project requirement and size. The choice of tracker is less important than the discipline of using one consistently.

---

Previous: [← The Test Plan](./03-test-plan.md) | Next: [Code / Merge Freeze →](./05-code-and-merge-freeze.md)
