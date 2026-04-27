# 5. Sprint Planning & Project Setup

Once design is far enough along to start building, we move into the development cycle. The first two activities are **sprint planning** and **project setup** — they set the rhythm and the foundation for everything that follows.

## Sprint planning

**Sprint planning** is a core component of the **Scrum framework**, an agile project management methodology commonly used in software development.

At Gurzu, the entire team — **designers, developers, managers, testers** — sits down to discuss the target points for the upcoming sprint, which usually lasts about **2 weeks**.

All members of the team are assigned **suitable tasks** that propel the entire project a step closer toward completion.

### What a sprint plan covers

- **Sprint goal** — a one-sentence summary of what this sprint should deliver.
- **Tasks pulled from the backlog** — prioritized, sized, and assigned.
- **Definition of done** — what "complete" means for each task this sprint.
- **Dependencies** — internal and external blockers, identified up front.
- **Risks** — anything likely to derail the sprint that we should watch for.

### Why this matters

- **Shared commitment.** Everyone knows what we're trying to deliver, not just what they personally are doing.
- **Cross-functional input from the start.** QA and design see what's coming, not just engineering.
- **Realistic scoping.** A 2-week sprint forces honesty about what fits.

## Project setup

**Project setup** entails where the code we write is placed, and how we get the application we build to internal testers and to the client for verification.

### 1. Repository setup

A **source code repository** is a central location where we store and manage the source code and related resources. This central location is usually **GitLab or GitHub**, and the system we use to push our latest changes to the online repository is called **Git**.

- A new project is initialized using one of various technologies — **Flutter, React Native, Kotlin, or Swift** — based on the platform decision made in [Planning & Research](./03-planning-and-research.md).
- The new project is then **uploaded to the repository** where everyone can work together in a shared space.

Our code is further broken down into **different branches** to allow developers to work together without interfering with each other. For the branching model, we use **GitFlow** to organize a repo into distinct branches.

### 2. Build pipeline setup

This is the process of **automating the build, testing, and deployment** of the applications that we build — to ensure that our clients get hands-on a working prototype as **soon and as frequently as possible**.

To achieve this, we use:

- **Fastlane** to build the application and then distribute it.
- **Google Firebase App Distribution** for distributing test builds (Android and iOS).
- **TestFlight** for distributing iOS test builds.

### 3. Continuous build and deployment

For continuous build and deployment, we use **GitLab Runner**:

- The runner is **configured and connected with a self-hosted GitLab server**.
- Builds are triggered automatically on commits and merges, producing a deployable artifact for each release.

### Reference documents

The detailed setup process and our CI/CD is described in dedicated internal documents:

- Fastlane Setup
- Firebase Build Automation
- CI/CD Workflow

_(These are internal Gurzu references; if you are reading this externally, the principles transfer to similar tools — Bitrise, GitHub Actions, App Center, EAS, Xcode Cloud, and so on.)_

## What good project setup looks like

- A new developer can **clone the repo and run the app** in well under an hour.
- **Branching and merging** rules are documented and consistent across the team.
- **Test builds reach testers and the client automatically** — no manual emailing of `.apk` or `.ipa` files.
- **Secrets are not in the repo.** API keys, signing certificates, and passwords are managed via secret stores and CI variables.
- **Both platforms are wired up from day one**, even if one is implemented later — fewer surprises that way.

## Practices we follow

- **Set up CI before sprint 1 ends.** Manual builds slow the team down and introduce errors. Automate before momentum is lost.
- **Distribute early, even with little to show.** Testers and clients should get builds from the very first sprint — even when there's almost nothing in the app yet.
- **Sign and version every build.** Every TestFlight or Firebase build has a clear version + build number that maps back to a Git commit.
- **Keep `main` releasable.** Whatever is on the main branch should be capable of producing a clean, signed build at any time.

---

Previous: [← Product Design](./04-product-design.md) | Next: [Continuous Development & Code Review →](./06-continuous-development-and-code-review.md)
