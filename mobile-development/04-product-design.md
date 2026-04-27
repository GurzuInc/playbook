# 4. Product Design

The product design phase translates the **understanding from requirement gathering and planning** into concrete, validated user experiences — before significant code is written.

We follow a six-step design process: **Understand → Define → Sketch → Decide → Prototype → Validate**.

## 1. Understand

**Gain a deep understanding of the problem and the user needs** to inform the design process.

This sets the foundation for creating relevant and effective solutions. We re-read what we learned in [Requirement Gathering](./02-requirement-gathering.md) and [Planning & Research](./03-planning-and-research.md), and dig deeper where understanding is shallow:

- Who are the users, and what are they actually trying to accomplish?
- Where do they get stuck today?
- What's the cost — to them or the business — of staying stuck?

## 2. Define

**Clearly state the problem, frame the design challenge, and set goals and objectives.**

This step prepares the team for the next phase and is **crucial for success**. A well-defined problem makes the rest of the process focused; a vague one leads to drift.

Outputs of this step typically include:

- A short, sharp **problem statement**.
- **Design goals** and **objectives** specific to the mobile context (small screens, intermittent connectivity, on-the-go usage).
- **Success criteria** that we can evaluate against later.

## 3. Sketch

**Generate a wide range of potential solutions on paper**, encouraging creative thinking and quick ideation. The goal is to have a variety of ideas to evaluate and refine later.

During this phase, designers engage in **collaborative discussions with engineers** to ensure the **technical feasibility** of the proposed solutions. By involving engineers early on, the team assesses whether the explored solutions align with practical possibilities. This collaboration ensures that the **subsequent stages of the design process are grounded in realistic options**.

The aim is to generate a **diverse range of potential solutions** for further evaluation and refinement in the following phases.

## 4. Decide

**Evaluate and select the best solution to implement.**

We use a systematic process — considering goals, objectives, research, and data gathered during the process. The decision is **explicit and documented**, so the rest of the team understands not just _what_ was chosen, but _why_.

Common factors we weigh:

- **User value** — does it solve the right problem?
- **Technical feasibility** — can we build it well within scope?
- **Platform fit** — does it follow iOS / Android conventions where appropriate?
- **Effort vs. impact** — is this the right thing to build _first_?

## 5. Prototype

**Create a tangible representation of the chosen solution and test it with users.** Develop a **high-fidelity prototype** for meaningful user interaction and feedback.

For mobile, "high fidelity" means more than pretty screens:

- **Realistic interactions** — taps, swipes, transitions.
- **Realistic data** — not "Lorem ipsum" everywhere.
- **Edge states** — empty, loading, error, and success cases.
- **Both platforms where relevant** — iOS and Android conventions are different, and ignoring that often shows up later as "this doesn't feel native."

## 6. Validate

**Gather feedback from users to inform future iterations of the solution.**

Test with **representative users**, collect both **qualitative and quantitative data**, and analyze for **insights and necessary refinements**:

- Where do users get confused?
- Where do they breeze through?
- What did they expect that we didn't provide?
- What did we provide that they didn't notice?

The insights from validation feed back into earlier stages — sometimes refining the design, sometimes redefining the problem.

## Why this process matters for mobile

Mobile apps live in a **constrained, attention-poor environment**:

- Users are mid-task in the real world, not sitting at a desk.
- Screens are small; mistakes feel large.
- Reviews and ratings are public and immediate.
- Removing a confusing screen costs almost nothing in design; doing it after launch is far harder.

Spending time in design _before_ development is one of the highest-leverage things we do on a mobile project.

## Practices we follow

- **Design for the platform, not against it.** iOS and Android have established patterns. Familiarity beats novelty for most apps.
- **Design states, not just screens.** Loading, empty, error, and offline states are part of the design — not a developer afterthought.
- **Prototype the hardest flow first.** If the riskiest flow works, the rest usually follows.
- **Validate with real users when possible.** Internal "looks-good-to-me" reviews are useful but cannot replace people who don't already know what the app is supposed to do.
- **Hand off cleanly.** Specs, components, tokens, and state coverage should all be ready before development starts on a screen.

For deeper context on how we run product design across all projects, see also the [Product Design Playbook](../product-design/README.md).

---

Previous: [← Planning & Research](./03-planning-and-research.md) | Next: [Sprint Planning & Project Setup →](./05-sprint-planning-and-project-setup.md)
