# Chapter 3: Spec-Driven Development

> **Part 2 — The Workflow**

ThoughtWorks called Spec-Driven Development "one of the most important practices to emerge in 2025." Now in 2026, three major implementations exist: **Kiro IDE** (Amazon), **GitHub Spec Kit**, and **Claude Code's native SDD workflow**. The tools differ; the core workflow is the same across all three.

Spec-Driven Development replaces ad-hoc prompting with a structured process. Instead of telling the AI "build me an auth system" and hoping for the best, you walk through a progression that narrows scope at each phase, creates reviewable artifacts, and ensures the AI is implementing against a clear specification.

## 3.1 The Four-Phase Pipeline

| Phase | Output | Who Does It | Key Activities |
|---|---|---|---|
| **Specify** | `requirements.md` | Human writes high-level PRD; AI expands into formal requirements with acceptance criteria, edge cases, and constraints | Define scope, acceptance criteria, constraints, non-functional requirements, and what is explicitly out of scope |
| **Design** | `design.md` | AI proposes architecture; Human reviews and approves or redirects | System architecture, API design, data models, sequence diagrams, technology choices with rationale |
| **Tasks** | `tasks.md` | AI breaks design into atomic tasks; Human validates ordering, scope, and dependencies | Dependency-aware task list, scoped inputs/outputs per task, estimated complexity |
| **Implement** | Code + Tests | AI implements each task; Human reviews at each gate before proceeding | Code generation, test writing, PR creation, CI validation, incremental review |

> ### Key Insight
>
> **Review at phase gates, not during implementation.** Let the AI complete each phase fully, then review the output before the next phase begins. Interrupting mid-phase confuses the agent and produces worse results.

## 3.2 The Four Types of Specs

Not all specs serve the same purpose. Understanding the taxonomy helps you apply the right level of rigor:

| Spec Type | Purpose | Example |
|---|---|---|
| **Product / Feature Spec** | Defines what to build and why. The classic PRD-style document. | `requirements.md` for a user authentication feature: user stories, acceptance criteria, security constraints |
| **Agent Identity Spec** | Defines the personality, capabilities, and boundaries of a specialized AI agent. | `code-reviewer.md`: "You are a security-focused reviewer. Only flag auth, input validation, and data exposure issues." |
| **Task / Workflow Spec** | Describes processes, sequences, and how components interact. | `tasks.md` with dependency ordering, parallel execution groups, inputs/outputs per task |
| **Knowledge Spec** | Captures domain knowledge and conventions the AI needs consistently. | `testing-patterns/SKILL.md`: "We use msw for API mocking. Never use jest.mock for network calls." |

## 3.3 Writing a Good Spec

Addy Osmani (Google's Chrome team, author of *Beyond Vibe Coding*) published a detailed framework for spec writing. The key principles:

### Start with What and Why, Not How

Focus on user stories and acceptance criteria. Let the AI propose the "how." Provide a high-level description of what you're building and why, and let the coding agent generate a detailed specification. Your job shifts to **evaluating and constraining** rather than inventing from scratch.

### The Interview Pattern

Instead of writing a complete spec yourself, use the AI to interview you:

```
I want to build [brief description]. Interview me about this feature.
Ask about: target users, core workflows, edge cases, constraints,
integration points, and what success looks like.
Ask one question at a time. Wait for my answer before proceeding.
After the interview, produce a structured requirements.md.
```

The interview pattern surfaces requirements you might not think to write down — edge cases, error states, and integration points that engineers often skip.

### Plan First in Read-Only Mode, Then Execute

Separate planning from execution. Have the AI plan in read-only mode (no file editing), review and approve the plan, then start a fresh session for implementation. The fresh session has clean context focused on execution, with the written spec as reference. This prevents context pollution from the planning phase leaking into implementation.

### Build in Self-Audit

Append verification instructions to your task prompts:

```
After implementing, compare the result with the spec:
- List each acceptance criterion and whether it is met
- List any spec requirements that were not implemented
- List any implementation decisions that deviated from the spec
- Flag any assumptions you made that are not in the spec
```

This pushes the AI to reflect on its output relative to the spec, catching omissions before you even run tests.

---

> ### SDD Across Tools
>
> **Kiro IDE** defaults to three steering files and generates specs via its agent. **GitHub Spec Kit** uses a `constitution.md` plus a `/specs` directory. **Claude Code** achieves the same via `CLAUDE.md`, subagents, and slash commands. Pick the tool that fits your stack; follow the process.

---

**Next:** [Chapter 4: Context Engineering →](./04-context-engineering.md)
