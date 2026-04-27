# 8. Web Application Testing

For automated testing of web applications we primarily use **Selenium** and **Cypress** — the choice between them depends on the project, the team, and what we are testing.

## Selenium

**Selenium** is one of the most widely used **open-source Web UI automation testing suites**. Selenium supports automation across **different browsers, platforms, and programming languages**.

### Selenium WebDriver

**Selenium WebDriver** is a web framework that allows you to execute **cross-browser tests**. It is used to automate web-based application testing to verify that the application performs as expected.

Key points:

- Selenium WebDriver allows you to **choose a programming language** to create test scripts (Java, Python, JavaScript, C#, Ruby, and others).
- Selenium WebDriver is **not capable of handling native window components** — it is only for the **web application**.

### When Selenium fits

- Cross-browser test coverage is a hard requirement.
- Testers prefer working in a language other than JavaScript.
- The team already has Selenium expertise and existing test suites.
- The project has integration needs with the broader Selenium Grid / Java ecosystem.

## Cypress

**Cypress** is an **end-to-end testing framework for web test automation**. It enables front-end developers and test automation engineers to **write automated web tests in JavaScript** — the main language used for developing modern websites.

The use of JavaScript makes Cypress especially attractive to **developers**, because they can write tests in the same language as the application they are building.

### Benefits of using Cypress

- **Cypress is more universal** — runs in the browser alongside the application code.
- **Cypress automation is simple to set up** — minimal configuration to get going.
- **Cypress has strong debugging capabilities** — time-travel debugging, snapshots, and DOM inspection.
- **Cypress automation offers fast test execution.**
- **Cypress has an active community** of developers and contributors.

### When Cypress fits

- The team is JavaScript/TypeScript-fluent (which most modern frontend teams are).
- Tests are written by frontend developers, not just QA specialists.
- Fast feedback during development matters more than exhaustive cross-browser coverage.
- The application is a modern single-page or server-rendered web app.

## Selenium vs. Cypress — at a glance

| Aspect | Selenium | Cypress |
|---|---|---|
| Language support | Multiple (Java, Python, JS, C#, Ruby…) | JavaScript / TypeScript |
| Cross-browser scope | Broad — including older browsers | Modern browsers (Chrome, Edge, Firefox, Electron) |
| Setup complexity | Moderate — drivers, hubs, grids | Low — single npm package, runs in-browser |
| Debugging | External tooling | Built-in time-travel debugger |
| Community | Very large, mature | Active and growing |
| Best for | Cross-browser regression, legacy apps, polyglot teams | Modern web apps, developer-driven testing |

Both tools are valid. We pick based on the project, not based on personal preference.

## Practices we follow

- **Test user-visible behavior, not implementation.** Tests should keep working when the internals are refactored.
- **Stable selectors.** Use `data-testid` or similar dedicated test selectors — not brittle CSS or text-based locators.
- **Independent tests.** Each test sets up its own state and tears it down. Order should not matter.
- **Run on every PR.** Web tests run automatically in the [CI pipeline](../devops-and-sre/03-ci-cd.md) and block merges on failure.
- **Pyramid, not ice-cream cone.** Most coverage comes from unit and API tests; UI tests cover critical user journeys, not every detail.

---

Previous: [← QA Tools Overview](./07-qa-tools-overview.md) | Next: [Mobile Application Testing →](./09-mobile-application-testing.md)
