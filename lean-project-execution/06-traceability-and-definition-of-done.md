# Chapter 6: Traceability, Definition of Done & WIP Limits

> **Part 3 — Discipline & Flow**

The previous chapters described the rhythm and the workflow. This chapter is about the discipline that holds them together: **how work stays connected across tools, when work is actually finished, and how much work is allowed to be in flight at once.**

These are the three things that, when neglected, quietly turn a lean process into a chaotic one.

## 6.1 Traceability — Linking Basecamp & GitHub

A task in Basecamp and a PR in GitHub describe the same change from two angles: one is the _intent_, the other is the _implementation_. They must be linked, in both directions, so anyone can navigate from one to the other in a single click.

This matters because:

- A PR without a linked task gives the reviewer no context for _why_ the change exists.
- A task without a linked PR makes it impossible to answer "what actually shipped this week?" without archaeology.
- Six months from now, when someone is debugging a regression, they need to find the original problem statement — not just the diff.

### Naming Convention

Every task and every PR uses a shared identifier so they are obviously related.

- **Basecamp task title:** `[BC-<id>] <Task title>`
- **GitHub PR title:** `[BC-<id>] <Concise change description>`
- **Branch name:** `feature/bc-<id>-<short-description>` (or `fix/...`, `chore/...`)

Where `<id>` is the Basecamp task ID. The exact format of the ID is project-specific — the rule is consistency within a project, not a universal format.

### Linking Rules

- **The Basecamp task links to the PR.** When a PR is opened, paste its URL into the task. When merged, update the task with the merged-PR link.
- **The PR references the Basecamp task.** The PR description starts with a link to the task. This is part of the four-section PR description from Chapter 5.
- **Multi-PR tasks** (rare, but they happen for genuinely larger changes) link _all_ PRs back to the same task. If a task needs more than two PRs, it is almost always a sign the task should have been split — see Principle 2.

### Why the prefix matters

Putting `[BC-<id>]` at the start of titles is not bureaucracy — it is searchability. A reviewer scanning a list of recent merges can immediately group them by task. A stakeholder reading the weekly summary can click straight from the merge to the original problem. Five seconds of typing on the author's side saves hours of "where did that change come from?" downstream.

## 6.2 Definition of Done

A task is **Done** when, and only when, all of the following are true:

1. **Code is complete.** The implementation satisfies every item in the task's acceptance criteria. Not "satisfies most of them" — every one.
2. **PR is merged.** The change is on `main`, not sitting in review or marked draft.
3. **Deployed to production.** The change is live in the production environment that real users (or the real downstream system) interact with.
4. **Acceptance criteria are met _in the running system_.** Not just in tests, not just on the developer's machine — in production. Someone has clicked through, queried the API, or otherwise verified that the criteria are objectively true.
5. **Basic testing has been performed.** At minimum: the relevant automated tests pass in CI, and a manual smoke test has been run on the deployed change. Larger or higher-risk changes follow the [QA & Automated Testing Playbook](../qa-and-automated-testing/README.md).

Only when all five are satisfied does the task move to the **Done** column on Basecamp. Until then, it stays where it is — usually **In Progress** — with a note about what is still outstanding.

### No exceptions

This is the single most violated rule on troubled projects. Tasks get marked done because:

- "It is merged, deployment is later this week."
- "It works on staging, prod is the same."
- "We agreed it is good enough."

Each of those is a tiny dishonesty that compounds into a misleading project status. A task half-done that is recorded as done is worse than a task half-done that is recorded as half-done — because the first one lies, and the second one tells the truth.

The discipline is simple: **if any of the five conditions is missing, it is not done.** Move it back, write a one-liner about why, and finish it before pulling new work.

### What "Done" gives the team

When the team consistently honors this definition:

- The Friday review becomes truthful — "what shipped" is a real list.
- Velocity numbers (Chapter 8) reflect reality, not optimism.
- Stakeholders trust the board because the board matches the product.
- Carry-over is named and managed instead of hidden.

That trust is one of the most valuable things lean execution produces.

## 6.3 Work-In-Progress (WIP) Limits

Limiting work in progress is the most important and least intuitive rule in this playbook. Most teams resist it because starting feels productive. But the math of flow is unforgiving: the more concurrent tasks a person carries, the slower _all_ of them finish.

### The Limit

> **Maximum 2 active tasks per developer at any time.**

"Active" means:

- The task is in the **In Progress** column on Basecamp, _and_
- The developer is the named owner.

A task in **This Week** that has not been started does not count. A task that is merged-and-deployed but not yet verified does count, until it moves to **Done**.

### The Rule

> **Do not start new work until current work is finished.**

The only acceptable reason to pick up a third task is that one of the first two is genuinely blocked — meaning waiting on someone or something outside the developer's control, _and_ the blocker has been written down on the task.

"Waiting on review" counts as a blocker, but the right response is usually to chase the review, not to start a third task. Reviews unblock the team; new third tasks slow it down.

### Why 2, not 1, not 5

- **One** is too tight in practice — natural pauses (waiting for a CI run, a review, a stakeholder reply) leave the developer idle.
- **Five** is too loose — the developer becomes a router between half-finished work, every task takes longer, and merge conflicts multiply.
- **Two** is the sweet spot: one primary task, plus one parallel item to pick up when the primary is briefly waiting.

### Why WIP limits are a team property

WIP limits are not a personal productivity choice. They are a property of the system. When one person breaks the limit, three things happen:

1. PRs back up because reviewers are also juggling more.
2. Merge conflicts increase because more branches are alive at once.
3. The Friday review reveals less actually finished work.

So the team enforces the limit collectively. If a developer is at 2 and is asked to "just start one more thing," the right answer is _no_ — and the playbook supports that no.

### When the limit must flex

Real work is messy. Occasionally a developer will hit 3 active tasks for a short period — for example, when a review-blocker stretches into the next day and a new task must be started to keep the week on track. That is acceptable as an exception, not as a pattern.

The signal that something is wrong is not "we hit 3 once" — it is "we are routinely at 3 or 4." That is when the playbook is being violated and the team needs to course-correct.

---

**Next:** [Chapter 7: Communication Guidelines →](./07-communication-guidelines.md)
