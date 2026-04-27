# 2. Code Integration (Git & GitHub)

Reliable software starts with reliable source control. We use **Git** as our distributed version control system and **GitHub** as our collaboration and automation platform.

## 2.1 Git

Git is a **distributed version control system (DVCS)** used to manage and track changes in source code. Every developer working on a project has a complete copy of the repository, including its history.

### Why we use Git

- **Track the history** of code changes.
- **Enable safe collaboration** between developers.
- **Manage different versions** of software.
- **Support branching strategies** — feature branches, release branches, hotfix branches.
- **Quickly revert or debug issues** by reviewing commit history.

### Git workflow

A typical Git workflow on our projects:

1. Create a **feature branch** from `main` (or the team's integration branch).
2. Commit changes locally with **clear, descriptive messages**.
3. Push the branch to GitHub.
4. Open a **pull request** for review.
5. Address review feedback with additional commits.
6. Merge into `main` once approved and CI is green.

Branch hygiene is part of the work. Stale branches, force pushes to shared branches, and giant "everything in one PR" commits all slow the team down.

## 2.2 GitHub

**GitHub** is a cloud-based platform that hosts Git repositories and provides tools for collaboration, project management, and DevOps automation.

### Why we use GitHub

- **Centralized remote repository hosting**.
- **Code review** through pull requests.
- **Issue tracking** and project management.
- **Integration with CI/CD pipelines**.
- **Collaboration** across distributed teams.

### How we use GitHub

The common workflow:

1. Developers push code to **feature branches**.
2. A **Pull Request (PR)** is created.
3. **Code reviewers** check the changes.
4. **Automated tests** run through CI pipelines.
5. After approval, the branch is **merged into `main`**.

### Additional GitHub features we rely on

- **Issues** for bug tracking and feature requests.
- **Project boards** for task management.
- **Security scanning** (Dependabot, secret scanning, code scanning).
- **Repository access control** — least-privilege team and collaborator permissions.

## What good looks like

- Every change goes through a PR — no direct commits to `main` on shared repositories.
- PRs are **small, focused, and reviewable** — ideally under a few hundred lines of meaningful diff.
- CI must be green before merge.
- At least one reviewer (other than the author) approves before merge, by default.
- Sensitive values (keys, tokens, passwords) **never** end up in commits.

---

Previous: [← Overview](./01-overview.md) | Next: [CI/CD with GitHub Actions →](./03-ci-cd.md)
