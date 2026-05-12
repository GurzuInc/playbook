# Chapter 7: Communication Guidelines

> **Part 3 — Discipline & Flow**

How a team communicates determines how a team executes. The same group of people, with the same skills, can ship twice as much when communication is structured — or descend into chaos when it is not. This chapter defines how Gurzu teams communicate inside a project, and just as importantly, where they do not.

The principle underneath this chapter is **single source of truth** (Chapter 1, Principle 4). Communication tools are not interchangeable; each one has a job, and using the wrong tool for the job is the root cause of most "we discussed that already" conversations.

## 7.1 The Two Channels

A Gurzu project uses two channels of communication on Basecamp, and each has a clearly bounded purpose.

### Message Board — durable, decision-grade

The Message Board is for communication that **needs to survive**. If a stakeholder reads it three months later, it should still make sense without context.

Use the Message Board for:

- **Decisions.** Any decision that affects scope, schedule, technical direction, or trade-offs. Captured with the option chosen, the alternatives considered, and the reasoning. Not just "we decided X" — "we decided X because Y, instead of Z which would have meant W."
- **Planning.** The Monday post defining the weekly goal and selected tasks (Chapter 4).
- **Important discussions.** Conversations that need stakeholder visibility or that future team members will need to find. Architecture changes, third-party choices, scope renegotiations.
- **Sprint summary.** The Friday post — what shipped, what was learned, what will improve.

Posts on the Message Board are written, not chatted. They have a title, a body, and enough context to be self-contained. They are the project's institutional memory.

### Campfire — quick, ephemeral

Campfire is for communication that **is fine to lose**. It is the channel equivalent of poking your head into someone's office.

Use Campfire for:

- **Quick questions.** "Anyone else seeing the staging build fail?" "What's the URL for the new env?"
- **Blockers.** A short flag that someone is stuck and needs help, ideally with a link to the task. The detailed write-up still goes in the task.
- **Lightweight coordination.** "Going to push a small fix to `main` in 5 minutes." "Pairing with X on the auth bug now."

Campfire is _not_ for:

- Decisions.
- Status updates that stakeholders need to see.
- Bug reports.
- Anything you would be unhappy to lose if the chat history disappeared tomorrow.

### The escalation rule

If a Campfire conversation produces a decision, a scope change, or a piece of information that future-you will need — **post it to the Message Board.** A two-minute write-up at the end of the chat is the difference between knowledge that compounds and knowledge that evaporates.

This is the most common Campfire failure mode: a real, important decision happens in chat, no one writes it down, and two weeks later the team has the same conversation again.

## 7.2 Communication Inside Tasks

Discussion specific to a single task lives **on that task in Basecamp** — not on the Message Board, not in Campfire, not on the PR.

The reason is symmetry: anyone reading the task later should see the full history of what was decided about it, in one place. Comments on the task track:

- Clarifying questions and the answers.
- Mid-flight scope adjustments.
- Blockers and how they were resolved.
- A final note when the task moves to **Done** with a link to the PR and a short summary of what shipped.

The PR can link to the task; the task should not need to be reconstructed from the PR conversation.

## 7.3 Communication Inside Pull Requests

PR comments are for **code-specific discussion**: this function, this query, this edge case. They do not replace task-level discussion.

A few useful conventions:

- Keep PR comments scoped to the diff. _"This loop should use the existing helper"_ belongs on the PR. _"Should this feature also handle case X?"_ belongs on the task — it is a scope question, not a code question.
- Distinguish blocking from non-blocking feedback. Prefix nits with `nit:` so the author knows what is optional.
- Use threaded replies and resolve threads when addressed. Closed threads make it visually obvious which feedback has been handled.
- The author is responsible for resolving threads after addressing feedback, not the reviewer.

PR-level conventions (description format, review etiquette, AI-generated code) are covered in Chapter 5.

## 7.4 Synchronous Meetings — The Minimum Set

This playbook is biased toward async. Meetings are expensive — they cost the team's collective attention and they break flow for several people at once.

The only meetings that are part of this playbook are:

- **Monday planning** — 30 minutes (Chapter 4).
- **Friday review** — 30 minutes (Chapter 4).
- **Ad-hoc problem-solving** — when an async thread has stalled for more than a day or when a topic genuinely benefits from real-time discussion.

A daily standup is **not** required. Some teams find a brief async or sync check-in useful; that is fine. But it is an option, not a rule, and it does not replace the weekly cycle.

If a recurring meeting cannot point to a clear, weekly outcome it produces, it is a candidate for cancellation.

## 7.5 Avoid

A short list of patterns that quietly break the system:

- **Scattered communication.** A decision discussed in Campfire, refined over DM, finalized over a call, and never written down. Future-you will not find it.
- **Untracked decisions.** "We agreed on the call yesterday" — if it is not in the Message Board, it did not happen.
- **Status updates in chat.** A stakeholder asking _"how is project X going?"_ should be able to read the latest Friday Sprint Summary and have an answer. They should not need a private update.
- **Side-channel work tracking.** A separate Trello board, a personal spreadsheet, or a private list of "real" priorities outside Basecamp. There is one source of truth.
- **Notification debt.** A growing pile of unread Basecamp pings is a symptom that the team is using the channel wrong — too much in chat, or too little structure in the post.

## 7.6 A Practical Test

If you are unsure where something belongs, ask:

- _"Will I (or someone else) need to find this in three months?"_ → **Message Board** or **task**.
- _"Is this just to keep the work moving in the next hour?"_ → **Campfire**.
- _"Is this about a specific change in code?"_ → **PR**.
- _"Is this about a specific task's scope or status?"_ → **the task itself**.

Answer those four questions correctly, consistently, and most of this chapter takes care of itself.

---

**Next:** [Chapter 8: Metrics, Common Pitfalls & Expected Outcomes →](./08-metrics-pitfalls-and-outcomes.md)
