# Chapter 2: Tools, Responsibilities & Project Structure

> **Part 1 — Foundation**

The fastest way to slow a team down is to give them too many tools and no clarity on which one owns which decision. This chapter defines the two tools we use, what each is responsible for, and the standard structure every Gurzu project must follow inside them.

The rule is simple: **two tools, two jobs, no overlap.**

## 2.1 Tools & Responsibilities

### Basecamp — Project Management

Basecamp is the source of truth for **work**.

It is used for:

- **Task tracking** — every piece of planned work lives here as a to-do.
- **Planning** — weekly goals, backlog grooming, and prioritization.
- **Communication** — async discussion, status updates, and stakeholder visibility.
- **Decisions** — every decision that affects scope, schedule, or direction is written down on the Message Board.

If it is not in Basecamp, it does not exist as work. There is no "shadow backlog" in Slack, in someone's notebook, or in a separate spreadsheet.

### GitHub — Engineering Execution

GitHub is the source of truth for **code and delivery**.

It is used for:

- **Code** — all source code, configuration, and infrastructure-as-code.
- **Pull Requests** — every change to the product flows through a PR.
- **Code Reviews** — review history, comments, and approvals are kept on the PR.
- **Deployment pipeline** — CI, automated checks, environments, and release history.

If a change is not in GitHub, it is not in the product. Hotfixes typed directly into a server, manual database edits, and "I'll commit it later" branches all violate this rule and are not acceptable.

### What lives where — quick reference

| Concern | Tool | Notes |
|---|---|---|
| Task / to-do | Basecamp | Includes problem, outcome, and acceptance criteria |
| Weekly plan | Basecamp | Message Board post every Monday |
| Decision log | Basecamp | Message Board, not Campfire |
| Quick question | Basecamp Campfire | Ephemeral, not authoritative |
| Source code | GitHub | Including configs, IaC, and docs |
| PR / code review | GitHub | One task = one PR |
| CI / deploy logs | GitHub Actions / pipeline | Not screenshotted into Basecamp |
| Bug report | Basecamp (linked to PR) | Engineering follow-up tracked in GitHub |

When in doubt: **work-related → Basecamp. Code-related → GitHub.**

## 2.2 Standard Project Structure (Basecamp)

Every Gurzu project on Basecamp must be set up with the same structure. This is non-negotiable. A standard structure means anyone — a new engineer, a rotating PM, or a stakeholder — can open any project and immediately know where to look.

### To-do Lists

Every project has exactly four to-do lists, in this order:

1. **Backlog**
   The full pool of identified-but-not-yet-scheduled work. Items here are problems, ideas, or roughed-out tasks. Not everything in the backlog will be built. The backlog is reviewed and groomed regularly so it does not become a graveyard.

2. **This Week**
   The 3–5 tasks selected for the current weekly cycle. Pulled from the Backlog every Monday. Once a task is in **This Week**, it is committed: the team is expected to finish it before pulling new work.

3. **In Progress**
   Tasks actively being worked on right now. Each task in this list has a single owner and an open GitHub branch. The number of items here should be small — see WIP limits in Chapter 6.

4. **Done**
   Tasks that meet the full Definition of Done (Chapter 6): merged, deployed, and verified. Items move here only when they are truly finished, not when they are "merged but not yet deployed."

> Avoid creating extra columns like "Blocked," "QA," or "Review." If a task is blocked, leave it in **In Progress** and write the blocker in the task itself. Adding columns adds ceremony without adding clarity.

### Message Board

The Message Board is for **durable, async, decision-grade communication**. Posts here are expected to be readable a month from now and to make sense without context.

It is used for:

- **Weekly planning** — the Monday post that names the weekly goal and the selected tasks.
- **Key decisions** — scope changes, technical direction shifts, and trade-offs that future team members need to understand.
- **Sprint summary** — the Friday post that captures what shipped, what was learned, and what to improve.

If a decision happens in a meeting or in Campfire, the outcome is written up on the Message Board. The chat is ephemeral; the post is the record.

### Campfire

Campfire is for **quick, ephemeral communication only**. Things like:

- "Anyone reviewing PRs right now?"
- "Staging is acting up — known issue?"
- "Heads up: pushing a small fix to `main` in 5 minutes."

What Campfire is **not** for:

- Decisions
- Bug reports
- Status updates that stakeholders need to see
- Anything you would be unhappy to lose if the chat history disappeared

If a Campfire conversation produces a decision, it gets posted to the Message Board.

## 2.3 Standard Project Structure (GitHub)

The Basecamp structure has a counterpart on the engineering side. Every project must have:

- A single primary repository per deliverable, with `main` as the protected default branch.
- A clear `README.md` explaining how to run the project locally, where it is deployed, and how to contribute.
- Branch protection on `main` requiring at least one approving review and passing CI before merge (see Chapter 5).
- A CI pipeline that runs on every PR — not just on `main`.
- A documented deployment path: how `main` reaches production, and who is allowed to trigger it.

Project-level conventions (folder layout, linting, test framework, AI rules files) are inherited from the relevant role playbooks — for example, the [AI-Augmented Engineering Playbook](../ai-augmented-engineering/README.md) and [DevOps & SRE Playbook](../devops-and-sre/README.md). This playbook is concerned with the _flow of work_, not the language- or stack-specific conventions.

## 2.4 Roles & Responsibilities

Lean execution does not depend on titles, but it does require clarity on who owns what. On every project:

- **Project Lead / PM** — owns the Basecamp board, runs Monday planning and Friday review, makes sure decisions are written down.
- **Tech Lead** — owns the GitHub repository structure, branch protection, CI health, and review standards.
- **Task Owner** — for any task in **In Progress**, exactly one person is the owner. They drive it from start to merged-and-deployed and write the final note in the task when it moves to **Done**.
- **Reviewer** — every PR has at least one named reviewer (see Chapter 5).

A person can wear more than one hat — but every hat must be on someone's head.

---

**Next:** [Chapter 3: Task Definition Standard →](./03-task-definition-standard.md)
