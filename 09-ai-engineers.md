# Chapter 9: AI Engineers

> **Part 3 — Role Playbooks**

AI engineers at Gurzu occupy a dual role: they build AI-powered products and features, and they serve as the internal experts who help the rest of the engineering team use AI tools effectively. This chapter covers both responsibilities.

## Core Practices

| Practice | Implementation |
|---|---|
| **Tooling & integration** | Own the AI infrastructure: API access, model selection, token budgets, and enterprise plan configuration. Evaluate new tools against real team needs, not hype. Ensure data retention controls are configured correctly — no client data should be used for model training. Maintain the relationship with AI tool vendors. |
| **Prompt engineering** | Develop and maintain shared prompt libraries for common tasks: code review prompts, spec generation prompts, test scaffolding prompts. These become slash commands and skills (Chapter 4) that the whole team uses. Iterate on prompts based on actual results, not theory. |
| **Evaluation & measurement** | Track AI impact with real metrics: PR cycle time, change failure rate, escaped defects, developer satisfaction (Chapter 14). Build dashboards that show trends over time. Identify where AI is helping and where it is introducing risk. Report findings to engineering leadership quarterly. |
| **Training & enablement** | Run regular workshops. Pair with developers to demonstrate effective AI workflows in their actual codebase, not abstract examples. Create internal documentation on AI best practices specific to Gurzu's stack and clients. Maintain the playbook you are reading now. |

---

> ### AI Engineer's Unique Responsibility
>
> AI engineers are the bridge between the AI tools and the rest of the team. When a developer struggles with an AI tool, the first question is not "is this developer doing it wrong?" but **"is our context engineering good enough?"** The AI engineer's job is to make the rest of the team successful with AI — through better `CLAUDE.md` files, better skills, better prompts, and better training.

---

**Next:** [Chapter 10: Designers →](./10-designers.md)
