# 3. Continuous Integration & Continuous Deployment (CI/CD)

We implement automated **CI/CD pipelines using GitHub Actions** to ensure rapid, consistent, and reliable delivery of software updates.

## How it works

GitHub Actions enables us to **automatically trigger workflows** whenever:

- Code changes are pushed to the repository.
- Pull requests are created or updated.
- Releases are tagged.
- Scheduled events fire (for example, nightly tests).

These automated pipelines help maintain code quality and streamline the deployment process.

## What our CI/CD pipelines provide

- **Automated build processes** — applications are automatically built whenever new code is committed (e.g. `bundle install` and asset compilation for our Rails apps, `flutter build` for our Flutter mobile apps).
- **Automated testing** — unit tests and integration tests run automatically to validate code changes (`bin/rails test` for Rails, `flutter test`/Detox for mobile, Cypress for web E2E).
- **Security checks** — automated scans detect potential vulnerabilities or insecure dependencies (`brakeman` and `bundler-audit` on Rails, `npm audit` on Node, MOBSF on mobile builds).
- **Code quality analysis** — static analysis tools verify coding standards and maintainability (`rubocop` for Ruby, ESLint/Prettier for JS/TS, `dart analyze` for Flutter).
- **Controlled production deployment** — approved changes are automatically deployed to staging or production environments via Kamal for our Rails services and via Fastlane → Firebase App Distribution / TestFlight for mobile builds.

## Pipeline stages (typical)

1. **Lint & format** — fast feedback on style and basic correctness (RuboCop, ESLint, `dart format`).
2. **Build** — compile or assemble the application and produce artifacts.
3. **Test** — unit tests, then integration tests.
4. **Security & quality checks** — dependency scanning, secret scanning, static analysis (Brakeman, bundler-audit, MOBSF for mobile).
5. **Package** — produce a deployable artifact (e.g. a Docker image for a Rails service consumed by Kamal, or a signed `.aab`/`.ipa` for a mobile release).
6. **Deploy to staging** — automated, on every successful build of the integration branch.
7. **Deploy to production** — gated by approval, on tagged releases or merges into the production branch.

## Benefits for clients

- **Faster release cycles.**
- **Reduced human error.**
- **Higher code quality.**
- **Reliable and consistent deployments** across environments.

## Practices we follow

- **Pipelines are code.** Workflow files live in the repository, are reviewed in PRs, and evolve with the project.
- **Fail fast.** Cheap checks (lint, unit tests) run before expensive ones (integration tests, deploys).
- **Production deploys are explicit.** Human approval gates protect production from unintended changes.
- **Secrets are managed safely.** CI uses scoped, rotated secrets via GitHub's encrypted secrets — never plain text in workflow files.
- **Rollbacks are first-class.** Every deploy has a known-good previous version we can return to quickly.

---

Previous: [← Code Integration](./02-code-integration.md) | Next: [Container-Based Infrastructure →](./04-containerization.md)
