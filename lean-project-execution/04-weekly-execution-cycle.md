# Chapter 4: The Weekly Execution Cycle

> **Part 2 — Day-to-Day Execution**

A predictable rhythm is one of the most underrated tools in lean execution. When the team knows what happens on Monday, what happens during the week, and what happens on Friday, planning stops being a recurring debate and becomes muscle memory.

This chapter defines that rhythm. It is intentionally short and intentionally strict.

## 4.1 The Cycle at a Glance

| Day | Activity | Time-box |
|---|---|---|
| **Monday** | Planning — set the weekly goal, select 3–5 tasks | 30 min |
| **Tue–Thu** | Execution — build, review, merge, deploy | Continuous |
| **Friday** | Review — what shipped, what we learned, what to improve | 30 min |

Everything else flows out of this rhythm.

## 4.2 Monday — Planning

Monday is when the team turns intent into committed work. It is the most important meeting of the week and the only one that is non-optional.

### What happens

1. **Define one weekly goal.**
   A single sentence that describes the outcome the team is chasing this week. Not a list of tasks — _the_ thing the week is about. For example: _"Reduce checkout drop-off by shipping form validation and error handling end-to-end."_

   If the team cannot agree on one goal, the team is trying to do too many things at once. Pick one.

2. **Select 3–5 tasks from the Backlog.**
   These are the tasks that, taken together, advance the weekly goal. Each must already meet the [Task Definition Standard](./03-task-definition-standard.md). Tasks that do not meet the standard are either refined on the spot or left in the Backlog.

   Why 3–5? Because most teams that try to commit to 8 or 10 tasks finish 4 of them and leave the rest as "carry-over." Committing to fewer, more-finishable items produces more shipped work, not less.

3. **Move selected tasks to "This Week."**
   This is a commitment, not a wish. Once moved, the team is expected to finish them before pulling new work.

4. **Assign a single owner per task.**
   Every task in **This Week** must have one and only one named owner. "The team will get to it" is not an assignment.

5. **Post the plan to the Message Board.**
   A short Monday post that includes:
   - The weekly goal.
   - The selected tasks and their owners.
   - Any known dependencies, risks, or external blockers.

   This post is the contract between the team and stakeholders for the week.

### Time-box

**30 minutes.** If Monday planning routinely runs longer, the cause is almost always tasks arriving in poor shape. The fix is upstream — in backlog grooming and task definition — not in a longer meeting.

## 4.3 Tuesday–Thursday — Execution

The middle of the week is where the work happens. There is no daily ceremony required. Async updates in the task itself, and a healthy Campfire for quick unblocks, are enough.

### The standard task flow

For every task an owner picks up, the flow is the same:

1. **Pick a task** from **This Week** and move it to **In Progress**. Respect the WIP limit (Chapter 6).
2. **Create a GitHub branch** following the naming convention in Chapter 5. The branch name and Basecamp task ID are linked from day one.
3. **Implement the solution** against the task's acceptance criteria — not against your own interpretation. If the criteria are unclear or wrong, fix the task first, then code.
4. **Open a Pull Request** as soon as there is something to review. PRs do not need to be "finished" to be useful — a draft PR with the first slice is better than a giant PR at the end.
5. **Get the PR reviewed and merged** following the rules in Chapter 5.
6. **Deploy.** A merge to `main` is expected to reach production the same day (Chapter 5).
7. **Verify the outcome.** Confirm in the running system that the acceptance criteria are met. This is what makes Definition of Done (Chapter 6) real.
8. **Move the task to "Done"** with a short note that says what was shipped and links to the PR.

This loop, repeated, _is_ the week.

### Daily expectations (lightweight)

- Owners post a one-liner on their task if they are blocked or if their estimate has changed materially.
- Reviewers process open PRs at least once per day — preferably first thing.
- Anything that looks like it might miss the week is flagged early, on the Message Board, not at 5pm Friday.

There is no required daily standup. If a team finds a 10-minute async or sync check-in genuinely useful, they may add one — but it is not mandated by this playbook.

## 4.4 Friday — Review

Friday is when the team converts a week of activity into a week of learning. It is short, it is honest, and it is forward-looking.

### What happens

The team answers three questions, in order:

1. **What was shipped?**
   List the tasks that moved to **Done** this week. Anything that is still **In Progress** or merged-but-not-deployed does not count. This is a deliberate forcing function — it makes the cost of unfinished work visible.

2. **What was learned?**
   Surprises, broken assumptions, new constraints, or technical findings worth remembering. Could be small ("the API we depended on is rate-limited") or large ("our checkout funnel has a bigger drop on mobile than we thought"). Captured in writing.

3. **What will improve next week?**
   One or two concrete adjustments. Not a wish list — pick the things the team will actually change. Examples: _"Move CI to a faster runner,"_ _"Split tasks more aggressively next sprint,"_ _"Spec the new admin work before scheduling it."_

### Output

A short Message Board post — the **Sprint Summary** — capturing the answers to the three questions and the items moved to **Done**. This post serves three audiences:

- The team next Monday, when planning.
- Stakeholders who want to know what shipped without reading every PR.
- Future team members trying to reconstruct why a project went the way it did.

### Time-box

**30 minutes maximum.** Review is not a retro in the heavyweight sense. It is a habit, not a ritual. The discipline is in doing it _every_ Friday, not in doing it perfectly.

## 4.5 Carry-Over and Unfinished Work

Sometimes a task does not finish in the week. That is expected. The rule is:

- If a task is **almost done** (in review, awaiting deploy), it stays in **In Progress** and is finished first thing Monday — before anything new is pulled.
- If a task is **stuck or scope-grew**, it goes back to the **Backlog** with a note explaining what was learned. It is not silently rolled forward week after week.

Carry-over should be the exception, not the norm. A team that carries over more than 30–40% of its weekly tasks is consistently over-committing — that is signal, and Friday review is where it gets named and corrected.

## 4.6 Public Holidays, Time Off, and Real Life

The weekly cycle adapts to reality:

- A short week (holiday, all-hands, training) means fewer tasks, not the same number squeezed harder.
- Owners who are out write a brief handover in the task or close it out before leaving.
- The cycle continues — Monday planning still happens, even if the week is shorter.

The point is the rhythm, not the calendar.

---

**Next:** [Chapter 5: GitHub Workflow & Deployment →](./05-github-workflow-and-deployment.md)
