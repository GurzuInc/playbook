# 6. Continuous Development & Code Review

## Continuous development

**Continuous development** means developers work on delivering **small, incremental features or improvements** and aim to deploy them regularly during the sprint.

This approach allows for:

- **Faster feedback**
- **Shorter feedback loops**
- **Quicker validation of implemented features**

We focus on the designated tasks at hand to prepare a working **MVP (Minimum Viable Product)** as soon as possible.

### Why continuous development works for mobile

- **Mobile users are unforgiving.** Small, frequent improvements outperform big, rare releases.
- **Store review cycles are slow.** Continuous development inside the team means we always have something testable internally, even if external releases are less frequent.
- **Early integration catches platform-specific issues.** Features land on real devices weekly, not at the end of the project.

## Coding style

During the development phase, we follow **proper coding style**.

Proper coding style refers to **adhering to a set of guidelines and best practices** when writing code during the mobile development life cycle. It helps ensure:

- **Code readability**
- **Maintainability**
- **Collaboration among team members**

We follow:

- **Consistent formatting** (linters and formatters configured per project).
- **Naming conventions** appropriate for the language and platform.
- **Modularity and reusability** — small, focused units instead of monolithic files.
- **Commenting** — explaining intent where the code can't, not narrating what the code already says.
- **Documentation** — public APIs, complex flows, and non-obvious decisions are documented.

The specific style guide depends on the stack — Dart effective style for Flutter, Kotlin style for Android, Swift API design guidelines for iOS, JavaScript/TypeScript standards for React Native — but the principles are the same across all of them.

## Code review

**Code review** is an important practice in software development that involves examining and evaluating the source code written by team members.

We aim for **100% code contribution review coverage** by utilizing **pre-merge pull requests (PRs)** to review code as it is integrated into the main development branches of the repository.

The reviewers put effort into this process to:

- **Improve code quality**
- **Identify bugs and defects**
- Ensure that the code **meets the project's requirements**
- Verify that the code is **of high quality** and **aligns with the team's coding standards and best practices**

### Code review guidelines and considerations

When reviewing code on a Gurzu mobile project:

- **Be timely.** A PR sitting unreviewed for days slows the whole team down. Aim to respond within hours, not days.
- **Be specific.** "This isn't great" is not actionable. Point at the line and suggest the change.
- **Distinguish must-fix from nice-to-have.** Style nitpicks should not block a PR; correctness, security, and architectural issues should.
- **Read for the user, not just the code.** A correct implementation that breaks UX still needs to be flagged.
- **Pull and run when it matters.** For UI changes, a screenshot or short clip in the PR description is the minimum; running the build locally is best.
- **Be kind, be honest.** Review the code, not the author. Praise good work as readily as you flag issues.

### What a good PR looks like

- **Small** — under a few hundred lines of meaningful diff where possible.
- **Focused** — one feature, one bug fix, or one refactor — not all three.
- **Well-described** — a clear PR title, a short summary of what changed and why, and screenshots or clips for UI changes.
- **Tested** — accompanied by relevant tests, or a clear note on why they aren't applicable.
- **Green** — passes lint, builds, and tests in CI before review starts.

## Practices we follow

- **Don't bypass review.** Direct commits to `main` or `develop` are not part of our workflow.
- **Use draft PRs.** Open a draft PR early to share work-in-progress and get directional feedback without formal review.
- **Address review feedback in commits, not force-pushes.** Reviewers can see what changed since their last pass.
- **Review tests, not just code.** A change without tests, where tests are appropriate, isn't done.
- **Pair on tricky areas.** For genuinely complex changes, pairing during development beats trying to fix it in review.

---

Previous: [← Sprint Planning & Project Setup](./05-sprint-planning-and-project-setup.md) | Next: [Testing & Distribution →](./07-testing-and-distribution.md)
