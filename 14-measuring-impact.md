# Chapter 14: Measuring Impact

> **Part 4 — Governance & Operations**

**Stop measuring AI success by lines of code generated. Measure outcomes.**

## Key Metrics

| Metric | What It Tells You | Target |
|---|---|---|
| **PR cycle time** | Speed from PR open to merge. Measures whether AI is actually accelerating delivery or just creating more work for reviewers. | Decrease without quality regression |
| **Change failure rate** | Percentage of changes causing production incidents. The most important safety metric — if AI increases velocity but also increases failures, the net impact is negative. | Flat or decreasing |
| **Escaped defects** | Bugs that reach production despite review and testing. Tracks whether AI-generated code is introducing subtle bugs that slip through quality gates. | Flat or decreasing |
| **Review rework rate** | Number of change requests per PR. If AI-generated PRs consistently require multiple rounds of review, the AI is not saving time — it is shifting effort from writing to reviewing. | Decreasing |
| **Developer satisfaction** | Qualitative measure: is AI actually helping? Do engineers feel more productive, or do they feel like they are babysitting a code generator? | Quarterly survey |

---

> ### Warning from Industry Data
>
> Incidents per PR are rising across the industry. Teams that only track velocity metrics (PRs merged, lines written, features shipped) miss the quality degradation happening underneath. **Always pair velocity metrics with quality metrics.** If PR cycle time is decreasing but change failure rate is increasing, AI is not helping — it is creating the illusion of progress while accumulating risk.

## Reporting Cadence

The **AI engineer role** (Chapter 9) produces a **quarterly report** on these metrics, with trends over time and recommendations for adjustments to tooling, workflow, or training.

---

**Next:** [Appendix A: Sources & References →](./appendix-sources-and-references.md)
