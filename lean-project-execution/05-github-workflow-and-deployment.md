# Chapter 5: GitHub Workflow & Deployment

> **Part 2 — Day-to-Day Execution**

GitHub is where work becomes code, and code becomes product. The workflow described here is intentionally simple: trunk-based, small PRs, fast review, and deploy from `main`. It is the engineering counterpart to the Basecamp rhythm in Chapter 4.

If the Basecamp side defines _what_ we work on, this chapter defines _how_ that work flows from a branch to production.

## 5.1 Branching Model

Gurzu projects use **trunk-based development** with short-lived feature branches. There is one long-living branch — `main` — and every other branch exists only long enough to deliver a single task.

### Branch naming convention

Branch names follow a small set of prefixes so anyone scanning a list of branches knows what kind of change is in flight.

- `feature/<short-description>` — new functionality.
- `fix/<short-description>` — bug fixes and regressions.
- `chore/<short-description>` — maintenance, dependency updates, refactors with no behavior change.
- `docs/<short-description>` — documentation-only changes.

Examples:

- `feature/booking-checkout-validation`
- `fix/pdf-upload-500-error`
- `chore/upgrade-node-20`

The description is short, kebab-cased, and in plain English. Branch names are not the place for the full task title — that is what the task ID and PR title are for (see Chapter 6 on traceability).

### Lifecycle rules

- Branch off the latest `main`.
- Keep the branch alive for as short as possible — ideally hours or 1–2 days.
- Rebase or merge from `main` regularly to avoid drift.
- Delete the branch immediately after merge. Stale branches are noise.

## 5.2 Pull Request Rules

Every change to the product flows through a Pull Request. No direct commits to `main`, no exceptions, no "tiny fix" loopholes.

### Every PR must include

A PR description with these four sections:

1. **What problem it solves** — usually a one- or two-sentence restatement of the task's problem statement, plus a link to the Basecamp task.
2. **What was done** — a short summary of the approach. Not a line-by-line description of the diff (that's what the diff is for) — the reasoning behind it.
3. **How to test** — concrete steps a reviewer can follow to verify the change locally or in a preview environment. "Pull, run, click around" is not enough.
4. **Screenshots or recordings** — required for any UI change. Before/after if the change modifies existing UI.

A PR description that does not include these is sent back before review begins. The five minutes the author spends writing them save the reviewer fifteen.

### PR Guidelines

- **Small and focused.** Target ~200–400 lines of diff. PRs significantly larger than this are split, not pushed through.
- **Reviewable within 15 minutes.** If a reviewer cannot give meaningful feedback inside 15 minutes, the PR is too large or too unfocused.
- **One task = one PR.** Two tasks in one PR forces the reviewer to context-switch and makes rollbacks messy. If a refactor is needed for a feature, the refactor goes in its own PR first.
- **Self-review before requesting review.** The author opens their own PR, reads the diff as a stranger would, and fixes obvious issues before tagging anyone. The first reviewer should not be catching dead code or accidental commits.

### Draft PRs

Open early and open often. A draft PR with the first slice of work, opened on day one of a task, is more valuable than a "complete" PR opened on day three. It:

- Shares direction before too much is built in the wrong direction.
- Lets CI catch issues early.
- Gives the team visibility that the work is actually moving.

## 5.3 Code Review

Code review is a quality gate _and_ a teaching loop. Both purposes matter.

### Reviewer expectations

- **Minimum one reviewer** must approve before merge. Higher-risk changes (auth, payments, data migrations, infrastructure) should attract a second reviewer — match review depth to risk.
- **Reviews happen the day the PR is opened.** Not "when I have time." If you are too busy, say so on the PR so the author can find someone else.
- **Focus on what matters:**
  - **Logic clarity** — is the intent obvious to a future reader?
  - **Simplicity** — could this be done with less code, less indirection, fewer concepts?
  - **Edge cases** — what inputs, states, or failure modes are not handled?
  - **Acceptance criteria** — does the PR actually satisfy the task it claims to?

### Review etiquette

- Comments are about the code, not the author. _"This branch is unreachable"_ — not _"you forgot to think about this."_
- Distinguish blocking from non-blocking feedback. Prefix nits with `nit:` so the author knows what is optional.
- Approving with comments is fine when the feedback is small and trustable. Withholding approval over typos slows the team down.
- The author is responsible for resolving threads after addressing feedback — not the reviewer.

### Review and AI-generated code

For projects using AI assistance, the same review bar applies regardless of who or what wrote the code. AI-generated code is a draft, not a deliverable; see the [AI-Augmented Engineering Playbook](../ai-augmented-engineering/README.md) for the full standard.

## 5.4 Merge Rules

A PR is merged only when **all** of the following are true:

- It has at least one approving review.
- All required CI checks are green.
- The author has resolved or responded to every review comment.
- It targets `main` — the only protected long-living branch in the repository.

After merge:

- The branch is deleted automatically (or manually).
- The Basecamp task is updated with the merged-PR link.
- The task moves toward **Done** once the change is deployed and verified (Chapter 6).

There is no "merge train" or batched-release strategy. Each PR stands on its own and ships on its own.

## 5.5 CI Expectations

CI is not optional and is not "the team's problem" — it is the team's safety net.

- **Every PR runs CI.** Lint, type-check, unit tests, integration tests where relevant.
- **Red CI blocks merge.** No "I'll fix it after merge."
- **Flaky CI is treated as a bug.** A flaky test that is ignored becomes a culture problem within weeks. Fix or quarantine flakes the moment they appear.
- **CI duration matters.** If CI takes 25 minutes, fast feedback (Principle 3) is dead. Investing in faster CI is investing in lean execution.

The specifics of CI configuration — caching, parallelism, container images, secret handling — live in the [DevOps & SRE Playbook](../devops-and-sre/README.md). What this playbook requires is that CI exists, is enforced, and is healthy.

## 5.6 Deployment Process

Deployment is the moment work becomes real. The default posture is:

> **Merge to `main` deploys to production. Prefer daily releases.**

### Why daily

- It keeps the diff between any two production versions small and easy to debug.
- It makes rollback simple — there is rarely "more than one feature" inside a release.
- It removes "release day" as an event. Releases stop being scary because they happen all the time.

Batching multiple features into a weekly or biweekly release violates Principle 3 (fast feedback) and is not how Gurzu projects are expected to operate. A team that finds itself batching is signaling that something earlier in the pipeline (CI, environments, deploy automation, confidence in tests) needs to be invested in.

### When the change is not ready to be visible

Sometimes code needs to be merged before it is ready to be used by end users — for example, a partially built feature or a change waiting on a third-party launch. The answer is **feature flags**, not long-lived branches.

- Merge the code behind a flag that defaults to off.
- Toggle the flag on when the feature is ready to be visible.
- Remove the flag once the feature is fully launched.

This keeps `main` shippable at all times, which is the single most valuable property a codebase can have.

### Hotfixes

Hotfixes follow the same flow: branch (`fix/...`), PR, review, CI, merge, deploy. They are not an excuse to skip review or push directly to `main`. The fact that something is urgent does not make it correct, and an unreviewed hotfix is one of the most common ways production gets broken twice.

The only acceptable shortcut for a true emergency is to:

1. Open the fix as a PR.
2. Get an expedited but real review.
3. Merge and deploy.

Steps 1–3 take 15 minutes if the team is set up for it. They are non-negotiable.

---

**Next:** [Chapter 6: Traceability, Definition of Done & WIP Limits →](./06-traceability-and-definition-of-done.md)
