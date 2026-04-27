# 1. Overview: Testing at Gurzu

## Why we test, and how

QA at Gurzu rests on a few simple ideas:

- **Testing is structured.** It follows a [defined lifecycle](./02-stlc.md), not an ad-hoc routine.
- **Testing is planned.** Every project has a [test plan](./03-test-plan.md) before testing begins.
- **Defects are tracked, not remembered.** Every bug we find is [logged, prioritized, and tracked](./04-bug-and-defect-tracking.md) until it is closed.
- **Releases have boundaries.** [Code/merge freeze](./05-code-and-merge-freeze.md) protects a build from last-minute changes during stabilization.
- **Design is part of QA, not just functionality.** [Design QA](./06-design-qa.md) ensures what was designed is what got built.
- **Automation scales us.** We use [automated tools](./07-qa-tools-overview.md) for web, mobile, non-functional, and cross-platform testing.

## What this playbook covers

| Part | Chapters |
|---|---|
| **Foundation** | [STLC](./02-stlc.md), [Test Plan](./03-test-plan.md) |
| **Process** | [Defect Tracking](./04-bug-and-defect-tracking.md), [Code Freeze](./05-code-and-merge-freeze.md), [Design QA](./06-design-qa.md) |
| **Tools** | [Overview](./07-qa-tools-overview.md), [Web](./08-web-application-testing.md), [Mobile](./09-mobile-application-testing.md), [Non-Functional](./10-non-functional-testing.md), [Cross-Platform](./11-cross-platform-testing.md) |

## What good QA looks like at Gurzu

- A new engineer can read the test plan and understand what is being tested and why.
- Defects are reproducible from their tracker entries — anyone on the team can pick one up and verify it.
- Critical bugs are caught **before** the customer sees them, not after.
- Automated test suites run consistently in [CI](../devops-and-sre/03-ci-cd.md) and fail loudly when something breaks.
- QA, design, and engineering are partners — not gatekeepers and adversaries.

---

Next: [Software Testing Life Cycle (STLC) →](./02-stlc.md)
