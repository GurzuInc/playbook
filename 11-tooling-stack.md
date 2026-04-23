# Chapter 11: Tooling Stack

> **Part 4 — Governance & Operations**

The tooling landscape is evolving rapidly. The following represents a practical stack for Gurzu's current needs, subject to quarterly review. The goal is not to use every tool available but to have a clear, opinionated default for each category that the team can rely on.

## 11.1 Core AI Coding Tools

| Category | Primary | Alternative | Use Case |
|---|---|---|---|
| **IDE Assistant** | Cursor | GitHub Copilot | In-editor code generation, autocomplete, inline chat |
| **Terminal Agent** | Claude Code | Codex CLI, Gemini CLI | Multi-file edits, spec-driven workflows, agentic tasks |
| **Chat Interface** | Claude Pro/Team | ChatGPT Plus | Research, planning, architecture discussions, brainstorming |
| **Code Review** | CodeRabbit / Graphite | Greptile, Claude | Automated PR review, bug detection, style enforcement |

## 11.2 Supporting Infrastructure

- **Version control:** GitHub with protected branches, `CODEOWNERS` file for automatic reviewer assignment, and required status checks before merge.
- **CI/CD:** All tests, linting, type checking, and security scans run on every PR. No green checks, no merge. This is non-negotiable.
- **Stacked PRs:** Evaluate Graphite or similar tooling to manage stacked PR workflows as AI-generated PRs increase in volume. Stacked PRs are the natural complement to Principle 5 (Small, Reviewable Changes).
- **AI code review bot:** Deploy an automated code review tool on all repositories. It serves as the first pass before human review (Chapter 5, Section 5.2).

---

> ### Tooling Review Cadence
>
> Review this stack quarterly. The AI tooling landscape changes fast enough that a tool that was best-in-class six months ago may have been surpassed. The AI engineer role (Chapter 9) owns this review process.

---

**Next:** [Chapter 12: Security, Privacy & Compliance →](./12-security-privacy-and-compliance.md)
