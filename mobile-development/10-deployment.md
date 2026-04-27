# 10. Deployment

Deployment for a mobile app is not a single moment — it's a sequence of stages that take a build from **the development team**, through **internal testing**, then **client review**, and finally to the **App Store and Play Store**.

## Internal testing

The deployment process starts with the **distribution of app builds to an internal testing team**.

- The build pipeline was set up earlier — see [Sprint Planning & Project Setup](./05-sprint-planning-and-project-setup.md).
- For the distribution of test builds, we use **TestFlight** or **Firebase App Distribution**, with **Fastlane automating the process**.
- A **test build is released after the completion of a development sprint**.

### Flow

1. Build is produced automatically by the CI pipeline at the end of the sprint.
2. Build is sent **first to the internal testing team only**.
3. After the team confirms the build is **free of issues**, the build is sent out **to the client for verification**.

This double-gate prevents broken builds from reaching the client and protects the trust relationship: the client only ever sees builds that have already passed an internal pass.

## Review phase

After the **completion of all the features**, a build is again sent **first to the internal testing team and then the client**.

After confirmation from both the testers and the client that the app is **ready**, the app is prepared for sending it for review in the **Apple App Store** and **Google Play Store**.

A **checklist is followed to confirm that everything is ready** before the app is sent for review. Typical items on the checklist:

- **App metadata** complete on both stores — title, description, keywords, screenshots, privacy details.
- **App icons and splash screens** in all required sizes and densities.
- **Signing and provisioning** correct for production — not test or ad-hoc certificates.
- **Build number incremented** above any prior submission.
- **Versioning** matches the agreed release plan.
- **Privacy and permissions** declarations match what the app actually does.
- **Crash reporting and analytics** wired up and verified.
- **Compliance items** addressed — encryption export declarations, age rating, content guidelines.

### Client evaluation

This phase is also when the app is **presented to the client for their evaluation**.

This includes a **comprehensive demo of the fully completed features**. The client has the opportunity to:

- **Explore the app's functionalities.**
- **Provide feedback.**

This step ensures that the **client is actively involved in the review process** and allows for any **necessary refinements before finalizing the app**.

## App Store and Play Store

If the **review was successful**, the app is then made available on the respective app stores:

- **Play Store** — for Android devices.
- **App Store** — for iOS devices.

This enables the **target audience to download and utilize the app**.

### Practices we follow at submission time

- **Read the latest store guidelines.** Apple and Google update theirs regularly. What was acceptable last release may not be this release.
- **Submit a buffer release before any hard deadline.** Reviews can be rejected or delayed; assume at least one round of back-and-forth.
- **Ship a privacy-focused app.** Both stores treat data collection and tracking as a first-class concern. Be honest in privacy declarations and minimal in data collection.
- **Stage the rollout when possible.** Both Play Store (staged rollout) and App Store (phased release) let you push to a percentage of users first. Use this for any non-trivial release.
- **Watch crash and analytics dashboards immediately after release.** A surge in crashes deserves a fast response, not a next-sprint conversation.

## What "deployment done" looks like

- The app is live on **both stores** (or whichever stores were in scope).
- The build that's live is **traceable** back to a specific Git commit and CI build.
- **Crash reporting, analytics, and performance monitoring** are active and visible to the team.
- The **client has access** to the relevant store consoles and analytics dashboards.
- **Release notes** for the version are documented and shared.

---

Previous: [← Quality Assurance](./09-quality-assurance.md) | Next: [Handover →](./11-handover.md)
