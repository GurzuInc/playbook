# 1. Overview: How We Build Mobile Apps

Mobile development at Gurzu follows a defined **Mobile App Development Life Cycle** — a sequence of phases that takes a project from a client's first idea all the way through to a live app on the App Store and Play Store, and beyond into long-term support.

## The phases at a glance

| Phase | What it produces |
|---|---|
| [Requirement Gathering](./02-requirement-gathering.md) | A shared understanding of the problem, audience, scope, and constraints. |
| [Planning & Research](./03-planning-and-research.md) | Feasibility, platform choice, resources, timeline, milestones, and risks. |
| [Product Design](./04-product-design.md) | Validated UX flows and a high-fidelity prototype. |
| [Sprint Planning & Project Setup](./05-sprint-planning-and-project-setup.md) | Repos, branches, build pipelines, and the first sprint plan. |
| [Continuous Development & Code Review](./06-continuous-development-and-code-review.md) | Working features, written to standard, reviewed before merge. |
| [Testing & Distribution](./07-testing-and-distribution.md) | Unit tests, QA passes, and builds in the hands of testers and the client. |
| [Demo, Feedback & Retrospective](./08-demo-feedback-and-retrospective.md) | Stakeholder feedback, sprint outcomes, and team improvements. |
| [Quality Assurance](./09-quality-assurance.md) | Design QA, automation, performance, and security validation. |
| [Deployment](./10-deployment.md) | Internal builds → client review → App Store and Play Store release. |
| [Handover](./11-handover.md) | Documentation, deliverables, transition plan, and project closure. |
| [Support & Maintenance](./12-support-and-maintenance.md) | Continuous monitoring, fixes, performance work, and platform upgrades. |

## How to read this playbook

- Each chapter is **self-contained** — you can read just the one relevant to the phase you're in.
- Tools mentioned (Flutter, React Native, Kotlin, Swift, Fastlane, Firebase, TestFlight, Appium, JMeter, Sentry, MOBSF, etc.) are our **current defaults**. The principles are stable; the tools may evolve.
- Where we say "we", we mean Gurzu's mobile teams. Where we say "should", treat it as a strong default — deviate only with a clear reason and team agreement.

## What good looks like at every phase

A few cross-cutting principles that show up in every chapter:

- **Talk to the client early and often.** The closer the loop, the smaller the corrections.
- **Ship something working as soon as possible.** A working MVP beats a perfectly-planned spec every time.
- **Test before you assume it works.** Mobile environments have too many variables for any other approach.
- **Plan for the store, not just the build.** Apple App Store and Google Play guidelines shape what we build, when we build it, and how we ship it.
- **Plan for after release.** The maintenance phase starts on day one, not after launch.

---

Next: [Requirement Gathering →](./02-requirement-gathering.md)
