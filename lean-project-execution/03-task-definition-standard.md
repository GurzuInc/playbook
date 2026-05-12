# Chapter 3: Task Definition Standard

> **Part 2 — Day-to-Day Execution**

A task is the atomic unit of work in this playbook. Get the task right and most of the rest of the system runs itself. Get the task wrong — vague title, no acceptance criteria, no clear outcome — and no amount of process discipline downstream will save the team from rework.

This chapter defines the minimum standard every task on every Gurzu project must meet before it is allowed into **This Week**.

## 3.1 Why a Standard Matters

A well-defined task does four things at once:

1. **Aligns the team** on what success looks like before code is written.
2. **Lets the owner self-verify** when the work is actually done.
3. **Lets a reviewer evaluate the PR** without re-discovering the requirements.
4. **Creates a durable record** so a stakeholder reading the task three months later still understands why it existed.

A task that cannot answer "what problem are we solving and how will we know it's solved?" is not yet a task. It is an idea.

## 3.2 The Four Required Fields

Every task must include the following four fields. These are not optional. A task missing any of them is sent back to the author for refinement before it is scheduled.

### 1. Clear Title

A short, specific, action-oriented title. The title alone should tell a teammate roughly what the task is about.

- Good: _"Validate required fields on booking checkout form"_
- Good: _"Fix 500 error when uploading PDFs over 10MB"_
- Bad: _"Checkout fixes"_
- Bad: _"Improve UX"_

If the title needs the description to be understandable, it is too vague.

### 2. Problem Statement

One or two sentences describing the actual problem from the user's or business's perspective. Not the proposed solution — the problem.

This forces the author to separate _"what is broken or missing"_ from _"how I think we should fix it."_ It also gives the implementer room to find a better solution than the one originally imagined.

### 3. Expected Outcome

A clear statement of what changes for the user, the system, or the metric when this task is done. This is the **outcome over output** principle from Chapter 1, made concrete.

The outcome is not "the code is merged" — that is output. The outcome is what is different in the world after the code is merged.

### 4. Acceptance Criteria

A short checklist of conditions that must be true for the task to be considered done. Acceptance criteria should be:

- **Specific** — written so two people would agree on whether each item is met.
- **Testable** — verifiable by inspection, manual test, or automated test.
- **Bounded** — every criterion is in scope; anything outside the list is a separate task.

Three to seven items is a healthy range. If you find yourself listing fifteen, the task is probably too large and should be split (Principle 2: Small Batches).

## 3.3 Worked Example

Here is a complete task written to the standard:

> **Title:** Improve booking checkout validation
>
> **Problem:**
> Users are dropping off during the booking checkout flow because the form accepts invalid input (missing required fields, malformed email, invalid phone format) and only fails at submission time, by which point the user has lost context.
>
> **Expected Outcome:**
> Users receive immediate, in-line feedback on invalid input and cannot submit an incomplete or malformed form. Checkout submission errors caused by client-side-detectable issues drop to near zero.
>
> **Acceptance Criteria:**
> - All required fields (name, email, phone, date) are validated on blur and on submit.
> - Email and phone fields validate format, not just presence.
> - Inline error messages appear next to the offending field and are screen-reader accessible.
> - The Submit button is disabled while the form is invalid.
> - No request is sent to the server when the form is in an invalid state.
> - Existing happy-path checkout flow still passes its automated tests.

Notice what this task does:

- The **title** is short and specific.
- The **problem** describes the user impact, not "we need validation."
- The **outcome** is measurable (submission errors drop to near zero).
- The **acceptance criteria** are concrete enough that the implementer, the reviewer, and the QA engineer all agree on what "done" means before any code is written.

## 3.4 Anti-Patterns to Avoid

The following are common ways tasks go wrong. Each is a signal to stop and rewrite the task before scheduling it.

- **Solution-as-task.** _"Add Yup validation library to the checkout form."_ This skips the problem and the outcome. If a better solution exists, this title hides it.
- **Wishlist task.** _"Improve performance."_ No problem, no outcome, no criteria. Cannot be done because there is no definition of done.
- **Container task.** _"Phase 1 of new admin dashboard."_ This is an epic, not a task. Split it.
- **Implicit acceptance.** _"Make it work like Figma."_ The reviewer will discover the criteria during review, which means rework is guaranteed.
- **Bug-as-feature.** _"Fix bug reported by client on Tuesday."_ Captures none of the four required fields. A bug ticket needs the same standard as any other task.

## 3.5 Refining Tasks

Most tasks do not arrive in finished form. They start as ideas, requests, or roughed-out items in the **Backlog**. Refinement is the process of bringing a backlog item up to the standard above before it enters **This Week**.

Refinement is a normal, ongoing activity — not a separate ceremony. It typically happens:

- During Monday planning, when items are pulled into **This Week**.
- Whenever the task author has more information (e.g. after a stakeholder conversation).
- The moment a developer picks up the task and finds a missing field — they push back, do not "guess and continue."

A task that cannot be refined to meet the standard is not yet ready to be worked on, and that is useful information. Acknowledging "we don't yet know what done looks like" is far cheaper than discovering it mid-implementation.

---

**Next:** [Chapter 4: The Weekly Execution Cycle →](./04-weekly-execution-cycle.md)
