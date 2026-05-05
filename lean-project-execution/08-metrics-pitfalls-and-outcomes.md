# Chapter 8: Metrics, Common Pitfalls & Expected Outcomes

> **Part 4 — Improvement**

A process is only as good as the team's willingness to measure it, notice when it is breaking, and adjust. This final chapter covers three things: the small set of metrics every Gurzu project tracks, the common pitfalls that signal lean execution is slipping, and the outcomes the team should expect when the playbook is followed.

## 8.1 Metrics to Track

The temptation with metrics is to track everything. The discipline is to track little, but track it consistently. Four numbers are enough to tell a Gurzu project how it is doing.

### 1. Tasks Completed per Week

The count of tasks that moved to **Done** during the week — using the strict Definition of Done from Chapter 6 (merged, deployed, verified).

What it tells you:

- **The team's actual throughput.** Not "tasks committed to," not "tasks started" — tasks finished.
- **Whether weekly commitments are realistic.** A team that consistently commits to 5 and finishes 2 has a sizing problem. A team that consistently finishes everything plus more has room to take on more outcome work.

What it does not tell you:

- **Value delivered.** Five trivial tasks are not better than one significant task. Use this number alongside the weekly _goal_ from Monday planning, not as a standalone score.

### 2. PR Size

The lines-of-diff distribution of PRs merged during the week. The target is the principle from Chapter 5: **~200–400 lines per PR**.

What it tells you:

- **Whether the team is genuinely working in small batches** (Principle 2). A creeping median PR size is one of the earliest signals that lean execution is drifting.
- **Where review is going to slow down.** Beyond ~400 lines, review quality drops sharply and the cycle time for that PR will be long.

A team where most PRs sit comfortably under 400 lines is healthy. A team where most PRs are 800+ lines has stopped splitting work and is paying for it elsewhere — usually in review delays and merge conflicts.

### 3. Cycle Time

The time from **task moved to In Progress** → **task moved to Done**.

What it tells you:

- **How fast work actually flows through the system.** This is the truest measure of lean execution.
- **Where work gets stuck.** A long cycle time with a small PR usually means a slow review or deploy step. A long cycle time with a large PR usually means the task was not split.

Track the median, not the average — outliers will distort the average and disguise normal performance. A trend (week-over-week) is more useful than an absolute number; every project has its own baseline.

### 4. Deployment Frequency

How often code reaches production. The target, from Chapter 5, is **prefer daily releases**.

What it tells you:

- **Whether feedback loops are actually fast** (Principle 3). A team deploying once a week is, by definition, getting feedback once a week.
- **Whether `main` is shippable at all times.** A team that can only deploy on a specific day is signaling that something — branching, testing, environment confidence — needs investment.

Daily or near-daily deploys are the standard. A team that goes a week without a deploy should treat it as a question worth asking, not a normal state.

### How to use these metrics

These are **diagnostic** numbers, not performance targets. They are not used to rank developers, judge teams, or report up to clients in raw form. They are used by the team itself, in the Friday review, to ask:

- _Did this week's throughput match our weekly goal?_
- _Are our PRs trending bigger than they should?_
- _Is anything stuck in cycle time? Where?_
- _When did we last deploy? Why so long?_

Used that way, four numbers are plenty. Used as a scoreboard, even four numbers cause harm.

## 8.2 Common Mistakes to Avoid

Every team that strays from lean execution does so in one of a small handful of ways. Recognizing the pattern is half the fix.

### Mistake 1: Large Tasks

A task that takes more than 1–2 days is almost always two or three tasks pretending to be one. Symptoms:

- Acceptance criteria with 12+ items.
- "Phase 1 of..." in the title.
- The owner cannot describe in a sentence what they are doing today on the task.

Fix: split before starting. Refer to Chapter 3.

### Mistake 2: Large PRs

The downstream consequence of large tasks. A 1,500-line PR cannot be reviewed well — even by a strong reviewer, even with patience. The review is either superficial (and risky) or exhausting (and slow).

Fix: split into multiple PRs, ideally stacked. The first PR introduces the structural change; subsequent PRs add functionality on top.

### Mistake 3: Too Many Parallel Tasks

A developer at 3, 4, or 5 active tasks is rarely productive — they are routing, not building. Velocity drops, conflicts rise, and reviews back up.

Fix: enforce the WIP limit (Chapter 6). Finish before starting, even when starting feels more interesting.

### Mistake 4: Delayed Deployment

"Merged but not deployed" is one of the most expensive states a change can be in. Bugs found in the running system cost more than bugs found right after merge, and the longer the gap, the harder the debug.

Fix: treat deploy as part of merge, not a separate weekly event. If deploys are scary or slow, fix the deploy pipeline — that is a higher-leverage investment than almost anything else.

### Mistake 5: No Clear Acceptance Criteria

A task without acceptance criteria is a task that ends in a debate. The reviewer thinks it is missing something; the author thinks it is done; nobody is wrong because nobody agreed in advance.

Fix: refuse to start tasks that do not meet the standard in Chapter 3. Five minutes of refinement up front saves an hour of rework.

### Mistake 6: Decisions That Are Not Written Down

A decision that lives only in someone's head is not a decision; it is a guess waiting to be re-litigated. This is the most common Campfire failure mode (Chapter 7).

Fix: every decision worth making is worth a Message Board post. If it is too small to write down, it is too small to argue about later.

### Mistake 7: Marking Tasks Done Before They Are

The slow leak that sinks projects. Tasks marked done because "it is basically there" instead of because the Definition of Done is met (Chapter 6).

Fix: hold the line on the five conditions. A truthful "still in progress" is far more valuable than a misleading "done."

## 8.3 Expected Outcomes

When this playbook is followed consistently — not perfectly, but consistently — Gurzu teams should see, over the span of a few weeks:

- **Faster delivery cycles.** Smaller batches and daily deploys compress the time from idea to production. Stakeholders feel the difference within a week or two.
- **Better team alignment.** A single source of truth for work and code, plus a predictable weekly rhythm, removes a huge category of "wait, I thought we were doing X" conversations.
- **Higher code quality.** Small PRs are reviewed better. Clear acceptance criteria are tested better. A strict Definition of Done means fewer regressions slipping through.
- **Improved client satisfaction.** Clients see consistent weekly progress, can read what shipped without chasing the team, and stop feeling like updates are a negotiation.
- **Reduced operational chaos.** Fewer "where did this come from?" moments. Fewer late-Friday surprises. Fewer half-finished branches and forgotten decisions.

These outcomes are not magic. They are the natural result of small batches, fast feedback, single source of truth, finish-before-start, and outcome-over-output, applied every week.

## 8.4 The Final Rule

> **If it feels complicated, simplify it.**

Lean execution is about **clarity, speed, and discipline**. Every rule in this playbook exists to serve those three. The moment a practice starts costing more than it returns — adding ceremony, slowing decisions, generating busywork — it is a signal to revisit, not to layer another process on top.

This playbook will evolve. Practices that prove their weight will stay. Practices that quietly turn into overhead will be removed. The version number on the cover is there because we expect it to change, and because we expect the team to be the ones to change it.

Lean is not a state to reach. It is a discipline to maintain.

---

← [Back to Lean Project Execution Playbook](./README.md)
