# Chapter 2: Core Principles

> **Part 1 — Foundation**

These six principles are the foundation of every workflow, policy, and practice in this playbook. They are non-negotiable. They apply to every project, every role, and every AI tool. When in doubt about how to handle a specific situation, return to these principles — the answer is usually here.

## Principle 1: Spec Before Code

No feature development begins without a written specification. AI agents produce dramatically better output when given structured context. Vague prompts produce vague code. A clear spec acts as a contract between the engineer and the AI, minimizing course corrections and hallucinated assumptions. The spec defines the **what**, the **why**, the **constraints**, and the **acceptance criteria**.

**In practice:** Before writing any code for a feature, create a spec document (`spec.md`) that covers the what, why, constraints, and acceptance criteria. The AI implements this spec, not against ad-hoc conversation. Chapter 3 covers Spec-Driven Development in detail.

## Principle 2: AI Output Is a Draft, Not a Deliverable

Every line of AI-generated code is treated as a first draft requiring human review. Studies show AI-assisted developers write less secure code in four out of five tasks, with a 3.5× increase in false confidence about code security. AI-generated code can look correct while containing subtle logical flaws, security misconfigurations, or architectural choices that accumulate into technical debt.

**In practice:** All AI-generated code passes through the same review gates as human-written code. No exceptions. Engineers are accountable for code they commit, regardless of who or what generated it.

## Principle 3: Tests Are the Primary Feedback Loop

Tests are not just quality assurance; they are the mechanism that keeps AI-generated code honest. Test-driven development becomes a superpower when working with AI agents because tests provide an objective, automated check against AI drift. Without tests, AI agents may silently introduce regressions or even delete failing tests to make them "pass."

**In practice:** Every task prompt to an AI agent includes "including tests." CI must pass before any merge. Test coverage for new features is a hard requirement, not a nice-to-have.

## Principle 4: Context Is King — Maintain CLAUDE.md / Project Rules

AI assistants have no persistent memory of your project between sessions. The `CLAUDE.md` file serves as a **project constitution** — it tells the AI how to work in your specific codebase: conventions, patterns, file structure, do's and don'ts. Without it, every AI session starts from zero. Context engineering has become as important as prompt engineering.

**In practice:** Every active project maintains a `CLAUDE.md` at the repo root. It is updated as conventions evolve. It is as important as your README. Chapter 4 covers the complete context engineering ecosystem.

## Principle 5: Small, Reviewable Changes

AI tools have increased median PR size by 33%. Larger PRs take exponentially longer to review, and review quality degrades sharply past 200–400 lines. The same AI reviewer that produces noise on a 1,000-line diff produces useful feedback on a 150-line diff. The tool doesn't get smarter — you give it a problem it can actually solve.

**In practice:** PRs should target **200–400 lines of code**. For larger features, use **stacked PRs**: sequential, dependent PRs that reviewers examine incrementally. Break AI-generated work into atomic, independently reviewable chunks.

## Principle 6: Guardrails Scale With Risk

Not every change carries the same risk. A dependency version bump and an authentication refactor should not go through the same pipeline. Match review intensity to the actual risk of the change. Low-risk changes can have lighter reviews. High-risk changes require senior human review regardless of whether AI assisted.

**In practice:** Establish a risk classification for PRs. Automated gates (CI, lint, security scan) are mandatory for all changes. Human review depth scales with risk tier.

---

### These Principles Are Referenced Throughout

Chapters 3–5 show how these principles translate into daily workflows. The role playbooks (Chapters 6–10) show how each discipline applies them. If you remember nothing else from this playbook, remember these six principles.

---

**Next:** [Chapter 3: Spec-Driven Development →](./03-spec-driven-development.md)
