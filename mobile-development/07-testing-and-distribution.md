# 7. Testing & Distribution

**Testing and distribution** is a crucial part of the entire development process — to ensure that the software is **thoroughly tested for quality and readiness** before it is deployed or released to end-users.

It happens continuously inside the sprint, not just at the end of the project.

## Unit testing

We write **unit tests** to verify the behavior of **individual components or units of code**.

- These tests focus on **specific functions or methods**.
- They help ensure their **correctness and reliability**.
- They run on every build, in CI, providing the fastest feedback loop a developer has.

Unit tests are written by the developers as part of feature work — they are not an extra step layered on at the end.

## QA testing

Our **Quality Assurance team** checks for the finished product or feature at a particular moment and **verifies that the application is working as intended**.

- They test the application **from the perspective of the end user**.
- This encourages developers to further **polish the application** before release.
- They produce defect reports for issues that need fixing.

For deeper coverage of how QA runs across our projects (lifecycle, test plans, defect tracking, automation tools), see the [QA & Automated Testing Playbook](../qa-and-automated-testing/README.md). The mobile-specific QA tooling and phases are covered in [Quality Assurance](./09-quality-assurance.md) later in this playbook.

## Distribution

We provide **proper training to clients** with the tools we use for **distribution and testing**.

We want everyone to feel comfortable with **how the app we build gets to their personal mobile devices**, where they can go through the entire app with ease.

### Tools we use

- **Firebase App Distribution** — for both Android and iOS test builds.
- **TestFlight** — for iOS test builds (Apple's first-party distribution tool).

### How distribution works

- Respective **user accounts are added to these distribution platforms**.
- Testers and clients are **notified about every new release** of the application.
- New builds are produced **automatically by the CI pipeline** (see [Sprint Planning & Project Setup](./05-sprint-planning-and-project-setup.md)).
- Each build is **versioned** and tied to a specific code commit, so issues can always be traced back to the change that introduced them.

## What good testing & distribution looks like

- **Tests run automatically** on every push and PR, not on someone's laptop.
- **Builds are sent out continuously**, ideally at least once per sprint, often more.
- **Testers and clients always know which build to test** and what's new in it.
- **Bugs found in distribution are tracked**, prioritized, and fixed — see [Defect Tracking](../qa-and-automated-testing/04-bug-and-defect-tracking.md) in the QA playbook.
- **Crash reporting is wired up early.** Crashes from test builds reveal issues before they ever reach production.

## Practices we follow

- **Distribute even early, ugly builds.** Internal testers see the app long before it's polished — they are not the audience to impress, they are the audience to spot problems.
- **Don't email APKs and IPAs.** Use Firebase or TestFlight. Sideloaded files cause confusion and lose the ability to track what version is in whose hands.
- **Treat the client as a tester, not a recipient.** They should be installing and using builds throughout the project, not just at the end.
- **Track tester feedback in the same place as bugs.** Don't let feedback live in chat, where it gets lost. Capture it in the issue tracker.
- **Shorten the path to fixes.** A tester reporting a bug today should see it fixed in the next build, not the next milestone.

---

Previous: [← Continuous Development & Code Review](./06-continuous-development-and-code-review.md) | Next: [Demo, Feedback & Sprint Retrospective →](./08-demo-feedback-and-retrospective.md)
