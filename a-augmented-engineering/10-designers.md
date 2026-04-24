# Chapter 10: Designers

> **Part 3 — Role Playbooks**

AI is changing design workflows as significantly as it is changing engineering workflows. The same principle applies: AI accelerates exploration and execution, but critical decisions about usability, clarity, and user experience remain human responsibilities. This chapter outlines the AI-assisted design workflow at Gurzu.

## 10.1 The AI-Assisted Design Workflow

The workflow moves from problem framing through validation in a structured progression. AI helps most in the exploration and generation phases; human judgment is essential in the decision and refinement phases.

### Phase 1: Problem Framing & Blueprint

Start with AI tools (such as **Magic Patterns**) to generate the initial PRD or product blueprint. Define the core elements: user goals, key features, constraints, and success criteria. Use AI to expand rough ideas into structured flows and possible scenarios.

**Outcome:** a clear direction instead of starting from a blank canvas.

### Phase 2: Low-Fidelity Structuring

Translate the blueprint into low-fidelity wireframes focused on layout, not visuals. Prioritize information hierarchy, user flow, and screen-to-screen logic. Export or recreate this structure inside Figma.

**Outcome:** a usable skeleton of the product.

### Phase 3: Flow Thinking & Brainstorming

Stress-test the flows: entry → action → outcome. Map edge cases including error states, empty states, and failure scenarios. Refine navigation and interaction patterns.

**Outcome:** flows feel logical, not just visually arranged.

### Phase 4: Iteration Cycles (UX First)

Iterate one to two times focusing purely on usability: clarity of actions, reducing cognitive load, simplifying steps. Remove unnecessary elements early.

**Outcome:** cleaner, more intuitive experience before UI polish.

### Phase 5: AI-Assisted UI Generation

Use **Magic Patterns, Figma AI, or Google Stitch** to accelerate UI creation. Generate variations for layouts, components, and sections. Explore multiple directions quickly instead of committing too early.

**Outcome:** speed and breadth of exploration.

### Phase 6: Design System Alignment

Map designs to existing components, tokens, and patterns. Ensure consistency in spacing, typography, and behavior. Identify reusable vs one-off components.

**Outcome:** scalable and developer-friendly design.

### Phase 7: Interaction & State Definition

Define all necessary states: default, hover, active, disabled, loading, empty, and error. Add micro-interaction intent where needed.

**Outcome:** no ambiguity during development.

### Phase 8: Validation Layer

Before finalizing, run quick validation checks:

- **5-second clarity test:** Is the purpose of each screen obvious within five seconds?
- **CTA visibility:** Is the primary action clear on every screen?
- **Edge case coverage:** What happens when things fail, when data is missing, when the network is slow?
- **Real-world usage:** Does it hold up under distractions, bad input, and slow connections?

### Phase 9: Final UI Refinement

Polish visuals, spacing, alignment, and hierarchy. Ensure accessibility basics including contrast and readability. Keep UI clean — not overdesigned.

**Outcome:** production-ready interface.

### Phase 10: Handoff with Context

Provide developers with clear flows, component usage documentation, and constraints or logic notes. Avoid vague designs — everything should be interpretable without a meeting.

**Outcome:** smoother developer collaboration, fewer back-and-forths.

### Phase 11: Post-Design Iteration

Work with developers during implementation. Adjust based on technical constraints if needed. Refine based on feedback or usability gaps.

**Outcome:** design doesn't stop at Figma.

## 10.2 Design Tools

| Tool | Role in Workflow |
|---|---|
| **Magic Patterns** | Thinking, PRD generation, initial structure, and rapid exploration of product concepts. |
| **Figma** | Core design tool for iteration, component building, design system alignment, and developer handoff. |
| **Figma AI / Google Stitch** | Speed and variation: generating UI options, layout alternatives, and component explorations. |

---

> ### The Designer's Principle
>
> AI helps move fast in structure and exploration, but all critical decisions — **UX clarity, usability, and information architecture** — are manually validated. **AI generates options; designers make choices.**

---

**Next:** [Chapter 11: Tooling Stack →](./11-tooling-stack.md)
