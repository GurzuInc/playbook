# Chapter 13: AI Usage Policy

> **Part 4 — Governance & Operations**

This chapter defines the behavioral expectations for all Gurzu engineers using AI tools. These are **professional standards, not suggestions.**

## 13.1 Attribution & Ownership

Engineers own the code they commit. **"The AI wrote it" is not an acceptable explanation for a bug or security issue.** If you commit it, you own it. This principle applies regardless of which AI tool generated the code, how confident the AI appeared, or how much of the code was AI-generated versus human-written.

In code reviews, the reviewer is also accountable. If you approve a PR, you are vouching that the code is correct, secure, and architecturally sound. The fact that AI generated it does not reduce the reviewer's responsibility.

## 13.2 Skill Maintenance

Engineers should periodically code without AI to maintain raw problem-solving skills. AI tools **amplify** expertise — they cannot **substitute** for it. Junior developers especially need to build deep debugging instincts through manual practice.

### Practical approaches

- Dedicate one task per sprint to manual implementation — no AI assistance.
- When debugging, try to identify the root cause yourself before asking the AI. Use the AI to confirm your hypothesis, not to generate one.
- Participate in code reviews actively. Reading and evaluating other people's code (including AI-generated code) builds the judgment that makes AI delegation effective.

## 13.3 Responsible Use

AI tools should be used to **enhance the quality** of your work, not to create the **appearance** of productivity. Generating large volumes of code that requires extensive review and rework is not productive — it shifts the burden to your reviewers and degrades team velocity.

### Guidelines

- Prefer small, well-specified AI tasks over large, open-ended generation.
- Review your own AI-generated code before submitting it for peer review. Do not use your teammates as the first line of quality control.
- If you do not understand what the AI-generated code does, do not commit it. Ask the AI to explain, or rewrite the unclear sections yourself.
- Use AI to learn, not just to produce. When the AI writes something you would not have written yourself, understand why before moving on.

---

> ### The Standard
>
> Use AI the way a skilled craftsperson uses a power tool: **deliberately, with respect for what it can and cannot do, and with full accountability for the result.**

---

**Next:** [Chapter 14: Measuring Impact →](./14-measuring-impact.md)
