# Chapter 1: Purpose & Core Principles

> **Part 1 — Foundation**

## 1.1 Purpose

This playbook defines how Gurzu teams execute projects using a lean approach. It is the shared operating system that every project — internal or client — is expected to follow.

The intent is deliberately narrow:

- **Deliver value fast.** Short cycles, frequent releases, and visible progress for stakeholders.
- **Reduce development waste.** Less rework, fewer half-finished tasks, and fewer "we'll come back to it" backlogs.
- **Improve product quality.** Small changes, tight feedback, and clear acceptance criteria.
- **Keep teams aligned.** One source of truth for work, one source of truth for code, and a predictable weekly rhythm.

This is a practical system, not a theoretical framework. We are not implementing Scrum, Kanban, SAFe, or any other branded methodology by the book. We borrow what works, leave what doesn't, and document the result here so every team executes the same way.

If a practice in this playbook does not visibly contribute to one of the four goals above, it is a candidate for removal.

## 1.2 Core Principles

These five principles sit underneath every workflow, rule, and template that follows. They are the "why" behind the "how." When this playbook does not give you a direct answer to a situation, return to these principles — the answer is usually here.

### Principle 1: Outcome over Output

**Focus on what changes for the user, not just what is built.**

Shipping a feature is not the goal. Changing user behavior, removing a friction point, unlocking a metric, or solving a real problem — that is the goal. A merged PR with no measurable effect on the product is output without outcome, and it is one of the most expensive forms of waste in software.

In practice:

- Every task starts with a problem statement and an expected outcome (see Chapter 3).
- "Done" includes verifying the outcome, not just merging the code.
- When scoping work, ask: _"If we ship this and nothing changes for the user, did it matter?"_ If the answer is no, the work needs reframing.

### Principle 2: Small Batches

**Break work into small, testable units — 1 to 2 days of effort, maximum.**

Large batches hide risk. A 2-week task is almost always five or ten smaller tasks bundled together, and bundling them defers the moment the team learns whether the approach is correct. Small batches expose problems early, are cheaper to test, and are radically easier to review.

In practice:

- A task that cannot be completed in 1–2 days is split before it is started.
- A PR that grows beyond ~400 lines is a signal to split, not to push through.
- "I'll just finish this big thing first" is a warning sign — the big thing is probably hiding three smaller things.

### Principle 3: Fast Feedback

**Ship early, learn quickly, improve continuously.**

The value of feedback decays exponentially with time. A bug caught in code review costs minutes. The same bug caught in production, two weeks after merge, costs hours and credibility. This principle is why we prefer daily releases, small PRs, automated CI, and short weekly cycles — all of them are mechanisms to shorten the feedback loop.

In practice:

- Prefer merging behind a feature flag today over merging "complete" code next week.
- CI is not optional. A red pipeline is the team's highest-priority issue until it is green again.
- Reviews happen on the day a PR is opened, not "when I get a chance."

### Principle 4: Single Source of Truth

**One place for work, one place for code. No exceptions.**

When information lives in multiple places, it lives reliably in none of them. Decisions get re-litigated, status gets out of sync, and new team members never know which channel to trust. We pick one tool per concern and commit to it.

- **Basecamp** is the source of truth for **work**: tasks, planning, decisions, and async discussion.
- **GitHub** is the source of truth for **code and delivery**: branches, PRs, reviews, CI, and deployment history.

If a decision was made in a meeting, it is written down in Basecamp. If a change was made to the product, it is on a branch in GitHub. Anything else is folklore.

Chapter 2 covers this in detail.

### Principle 5: Finish Before Starting

**Limit work in progress. Finishing matters more than starting.**

Software teams are biased toward starting new things — new tasks feel productive and the dopamine of a fresh branch is real. But value is not delivered by tasks that are 80% done. Value is delivered by tasks that are 100% done, merged, deployed, and verified. Until then, work-in-progress is a liability that ties up review capacity, creates merge conflicts, and slows everyone down.

In practice:

- A maximum of 2 active tasks per developer at any time (see Chapter 6).
- Pull requests waiting for review take priority over picking up new tasks.
- "Almost done" tasks get finished before "looks interesting" tasks get started.

---

### Why these five, and not more

Every additional principle dilutes the ones that matter. These five — outcome, small batches, fast feedback, single source of truth, finish before starting — are the minimum set we have found that produces lean execution in practice. Everything else in this playbook is a concrete application of one or more of them.

---

**Next:** [Chapter 2: Tools, Responsibilities & Project Structure →](./02-tools-and-project-structure.md)
