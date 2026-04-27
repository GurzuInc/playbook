# 9. Mobile Application Testing

For automated mobile testing, we use **Appium**.

## Appium

**Appium** is an **open-source, cross-platform automation testing tool**. It is used for automating test cases for **native, hybrid, and web applications**.

The tool has a major focus on both **Android and iOS apps**.

### Why we use Appium

- **Free and open source.**
- **Truly cross-platform** — the same test code can target Android and iOS.
- **No need for application source code** — tests run against the built app, just like a real user.
- **Application is not reinstalled** between tests, keeping test runs fast.
- **Strong tooling support** for inspecting app UI and writing scripts.
- **A lively community** of contributors and users.

### What Appium can test

- **Native apps** — built specifically for Android (Java/Kotlin) or iOS (Swift/Objective-C).
- **Hybrid apps** — native shells with web views for parts of the UI.
- **Mobile web apps** — running in mobile browsers.

This breadth is valuable: a single tool covers most of the mobile testing surface, regardless of how an app is built.

## What we typically automate on mobile

- **Critical user journeys** — onboarding, login, primary task flows, payments, and other revenue-critical paths.
- **Cross-platform parity** — the same flow works on both Android and iOS.
- **Regression checks** for features released in previous sprints.
- **Smoke tests** that run on every build to confirm the app even launches and reaches the home screen.

## What we usually keep manual

- **Visual polish and look-and-feel** — covered better by [Design QA](./06-design-qa.md) than by automation.
- **Exploratory testing** — finding the unexpected, which is fundamentally human work.
- **Device-specific behaviors** — sensors, camera, biometrics, push notifications — harder to automate reliably on the full device matrix.

## Practices we follow

- **Real devices for critical paths.** Emulators and simulators are great for fast feedback; real-device runs catch what emulators miss (performance, sensors, OS quirks).
- **Maintain a device matrix.** A defined set of OS versions and screen sizes, prioritized by user analytics, not by what's on someone's desk.
- **Page Object Model (or equivalent).** Keeps tests readable and maintainable as the UI evolves.
- **Stable locators.** Use accessibility identifiers (`accessibilityIdentifier` on iOS, `content-desc` on Android) — not brittle XPath that breaks on every layout change.
- **Test data hygiene.** Tests create their own users and data where possible; production-style accounts are not used for automated tests.

---

Previous: [← Web Application Testing](./08-web-application-testing.md) | Next: [Non-Functional Testing →](./10-non-functional-testing.md)
