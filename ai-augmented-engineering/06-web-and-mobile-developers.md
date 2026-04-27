# Chapter 6: Web & Mobile Developers

> **Part 3 — Role Playbooks**

Web and mobile developers are the largest group of AI tool users at Gurzu. The principles from Parts 1 and 2 apply directly — this chapter shows how they translate into the specific workflows of frontend, backend, and mobile development.

## Core Practices

| Practice | Implementation |
|---|---|
| **AI-assisted coding** | Use Cursor, Claude Code, or Copilot for implementation tasks. Always start from a spec (Chapter 3), not from a blank prompt. Provide `CLAUDE.md` context so the AI follows your project's patterns, not generic conventions. |
| **Component generation** | Provide a clear spec with props, behavior, edge cases, and design constraints. The AI generates the component; you review for accessibility, performance, and design system compliance. Never accept a generated component without verifying it handles loading, error, and empty states. |
| **Refactoring** | AI excels at systematic refactoring across multiple files: renaming, extracting components, migrating patterns. Typical Gurzu examples include moving a Rails app from controller-fat to service-object patterns, migrating a React app from class components to hooks, lifting a REST API to GraphQL, or porting an older Flutter project to a newer state-management library. Use stacked PRs (Principle 5) to keep refactoring changes reviewable. Always run the full test suite after AI-driven refactoring. |
| **Bug investigation** | Feed stack traces, error logs, and reproduction steps to AI for analysis. AI is excellent at narrowing down root causes from error output. But verify the fix — AI sometimes patches the symptom rather than the cause, creating a fix that passes the failing test but introduces a subtler regression. |
| **Learning new tech** | Use AI to explore unfamiliar frameworks or APIs with working code examples tailored to your project's stack. Ask the AI to explain trade-offs, not just give you the answer. Build understanding, not just working code. |

---

> ### Frontend-Specific Caution
>
> AI-generated UI code often looks correct but fails on accessibility, responsive behavior, and edge states. Always test generated components across screen sizes, with keyboard navigation, and with screen readers. **AI does not test what it cannot see.**

---

**Next:** [Chapter 7: DevOps Engineers →](./07-devops-engineers.md)
