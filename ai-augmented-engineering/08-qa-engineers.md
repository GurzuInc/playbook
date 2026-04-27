# Chapter 8: QA Engineers

> **Part 3 — Role Playbooks**

AI changes QA's role more than any other discipline. Test generation, which used to consume a large portion of QA time, is now something AI handles competently. This frees QA engineers to focus on what AI cannot do: **exploratory testing, risk assessment, test strategy, and the judgment calls about what to test and why.**

## 8.1 Core Practices

| Practice | Implementation |
|---|---|
| **Test generation** | AI generates test scaffolding from specs and acceptance criteria. QA reviews for coverage completeness: are edge cases covered? Are failure modes tested? Are the assertions meaningful, or is the AI just checking that the code runs without crashing? |
| **Test maintenance** | Use AI to update tests when code changes. AI handles the mechanical work of updating selectors, adjusting assertions, and refactoring test utilities. QA validates that updated tests still verify the right behavior, not just the current implementation. |
| **Exploratory testing** | AI cannot replace exploratory testing. Use AI to generate checklists and test scenarios, but the actual exploration — trying unexpected inputs, navigating unusual paths, thinking like a confused user — requires human intuition. This is where QA adds irreplaceable value. |
| **Bug documentation** | AI assists in writing clear bug reports from reproduction steps and logs. Feed the AI a stack trace and context, and it produces a structured report with steps to reproduce, expected vs actual behavior, and potential root causes. |

## 8.2 AI-Enhanced Testing Practices

Beyond the core practices, AI enables several testing approaches that were previously too time-consuming to do consistently:

| Practice | Implementation |
|---|---|
| **Shift-left testing** | AI converts requirements directly into test cases before implementation begins. QA reviews these generated test cases for completeness and correctness, ensuring acceptance criteria are fully covered before a single line of code is written. |
| **Data-driven testing** | AI generates structured test data (JSON, CSV) covering normal cases, boundary values, and edge cases. QA validates data quality and adds domain-specific scenarios that AI might miss — for Gurzu projects this often means non-Latin names and addresses for travel-tech, real-world IBAN/SWIFT formats and currency edge cases for fintech, and noisy sensor readings for IoT. |
| **API testing** | AI creates API test scripts (e.g., Postman collections, pytest suites, RSpec request specs for our Rails APIs) from API specs or OpenAPI definitions. QA reviews for authentication edge cases, rate limiting behavior, and error response validation that AI often undercovers. |
| **A/B testing** | AI helps compare multiple versions by analyzing test results, identifying statistical significance, and generating comparison reports. QA defines the success criteria and interprets results in business context. |
| **Load testing** | AI helps generate load test scenarios and analyze results for bottlenecks. QA defines realistic load profiles based on production traffic patterns and interprets results against SLA requirements. |

## 8.3 Testing Framework Skills

Organize testing knowledge as skills in your repository so AI agents can load the right testing patterns for the right context:

```
skills/
├── testing-patterns/
│   └── SKILL.md              # Cross-framework testing principles
│
└── testing-frameworks/
    ├── cypress/
    │   └── SKILL.md          # Cypress-specific patterns, selectors, best practices
    ├── selenium/
    │   └── SKILL.md          # Selenium grid setup, waits, page objects
    └── playwright/
        └── SKILL.md          # Playwright patterns, fixtures, parallelization
```

Each `SKILL.md` contains framework-specific conventions: how to write selectors, how to handle async operations, what assertion patterns to use, and what anti-patterns to avoid. When the AI is asked to write a Cypress test, it loads the Cypress skill and follows your team's specific patterns rather than generic conventions.

---

> ### QA's Evolving Role
>
> AI is shifting QA from **"write tests"** to **"design test strategy."** The mechanical work of writing test code is increasingly automated. The valuable work — deciding what to test, assessing risk, exploratory testing, and validating that tests actually prove correctness rather than just exercising code paths — remains deeply human.

---

**Next:** [Chapter 9: AI Engineers →](./09-ai-engineers.md)
