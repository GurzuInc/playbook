# 7. QA Tools Overview

**QA tools** in software testing can be defined as products that support various test activities — from **planning, requirement gathering, build creation, test execution, defect logging, and test analysis**.

These tools are mainly used to test software for **firmness, thoroughness, and other performance parameters**.

## How we choose tools

Tool selection at Gurzu is driven by:

- **What we are testing** — a web app, a mobile app, an API, or end-to-end performance.
- **Project size and longevity** — a one-month MVP and a multi-year platform have different tooling needs.
- **Team familiarity** — sticking with proven tools beats chasing the newest one.
- **Integration with our pipeline** — tools that fit cleanly into our [CI/CD workflow](../devops-and-sre/03-ci-cd.md) earn priority.
- **Open source vs. licensed** — we lean toward open source by default, paid where the value is clear.

## Project tracking

To keep track of projects we use **GitLab, Trello, and Jira** depending on project requirement and size. The tracker holds:

- **Issues and defects** (see [Defect Tracking](./04-bug-and-defect-tracking.md))
- **Test cases and runs** where the tracker supports it
- **Sprint and release planning**

## Tools by category

The remaining chapters cover the testing tool stack we rely on most often:

| Category | Tools | Chapter |
|---|---|---|
| **Web application testing** | Selenium, Cypress | [Web Application Testing](./08-web-application-testing.md) |
| **Mobile application testing** | Appium | [Mobile Application Testing](./09-mobile-application-testing.md) |
| **Non-functional testing** (load, performance) | JMeter | [Non-Functional Testing](./10-non-functional-testing.md) |
| **Cross-platform testing** | Mix of the above plus device/browser matrices | [Cross-Platform Testing](./11-cross-platform-testing.md) |

## Backend / API testing

Backend and API-level testing is a critical part of our QA stack — it catches issues earlier, runs faster, and is more stable than UI tests for the same logic.

This playbook does not yet prescribe a single tool for API testing. Common choices on Gurzu projects include language-native frameworks (RSpec, pytest, Jest, JUnit), Postman/Newman, and REST-Assured. **This section will be expanded in a future revision once we standardize a default.**

## Practices we follow

- **Automate the right things.** Stable, high-value, repetitive flows are great automation candidates. Flaky or constantly changing UI is not.
- **Run tests in CI.** Automated tests live in the [CI pipeline](../devops-and-sre/03-ci-cd.md) and gate merges — not on someone's laptop.
- **Keep tests fast.** Slow test suites get skipped under pressure. Fast suites get run on every change.
- **Quarantine flaky tests.** A test that fails randomly is worse than no test — it trains the team to ignore failures. Mark, isolate, and fix or remove.
- **Treat test code like production code.** Reviews, refactors, and standards apply to the test suite just as they do to the application.

---

Previous: [← Design QA](./06-design-qa.md) | Next: [Web Application Testing →](./08-web-application-testing.md)
