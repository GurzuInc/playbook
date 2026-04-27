# 3. The Test Plan

A **Test Plan** is a detailed document that describes the **test strategy, objectives, schedule, estimation, deliverables, and resources** required to perform testing for a software product.

The test plan helps us determine the **effort needed to validate the quality** of the application under test. It serves as the **blueprint to conduct software testing activities** as a defined process — minutely monitored and controlled by the test manager.

## Why the test plan matters

- **Helps people outside the test team** — developers, business managers, and customers — understand the details of testing.
- **Guides our thinking.** It is like a rule book that needs to be followed.
- **Documents key aspects** like test estimation, test scope, and test strategy, so they can be reviewed by the management team and **re-used for other projects**.

A good test plan is the difference between "we tested it" and "we tested **these things**, in **this way**, against **these criteria**, and **here is the result**."

## How we build a test plan

We build a test plan in eight steps:

1. **Analyze the product** — what is being built, who will use it, and what risks matter most.
2. **Design the test strategy** — types of testing (functional, regression, performance, security, exploratory, etc.) and the high-level approach.
3. **Define the test objectives** — what success looks like for testing on this project.
4. **Define test criteria** — entry, exit, and acceptance criteria for each phase of testing.
5. **Resource planning** — people, skills, environments, and tools required.
6. **Plan the test environment** — hardware, software, data, and access required to run tests reliably.
7. **Schedule and estimation** — when each phase happens and how long it should take.
8. **Determine test deliverables** — test cases, scripts, reports, metrics, and any other artifacts the team will produce.

## What a useful test plan contains

| Section | What it covers |
|---|---|
| **Scope** | What is in scope, and what is explicitly out of scope. |
| **Strategy** | Types of testing, levels (unit, integration, system, acceptance), automation vs. manual. |
| **Objectives & criteria** | Measurable goals, entry/exit/acceptance criteria. |
| **Resources** | People, roles, tools, environments. |
| **Schedule** | Milestones and timeline aligned with the SDLC. |
| **Deliverables** | Test cases, scripts, defect reports, summary reports, metrics. |
| **Risks & mitigations** | Known risks to test execution and how we plan to address them. |

## Practices we follow

- **Write the plan early** — during the [Requirement Analysis](./02-stlc.md#1-requirement-analysis) phase, not after testing has already started.
- **Keep it living.** Update it as scope, schedule, or environments change. A stale test plan is worse than no test plan.
- **Make it readable** to people outside QA — developers, PMs, and clients should be able to read it without a translator.
- **Right-size it.** A two-week throwaway prototype does not need a 20-page test plan; a six-month travel-tech booking platform with payment integration does.

---

Previous: [← Software Testing Life Cycle (STLC)](./02-stlc.md) | Next: [Bug & Defect Tracking →](./04-bug-and-defect-tracking.md)
