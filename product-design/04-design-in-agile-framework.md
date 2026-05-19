# 4. Design in an Agile Framework

An agile design process allows us to use **iterative as well as incremental approaches** to deliver design to our customers. We divide the required functionality into small iterations so that, by the end of an iteration, we are sharing our design with the customer to get their feedback.

## Iteration is the core tool

The main tool of agile development is **iteration** — a process where a set of actions is repeated in sequence until a condition is met. Different agile methods achieve iteration in different ways.

**Scrum**, for example, implements **Sprints**:

- Sprints are fixed periods, generally **1–2 weeks long** (Gurzu projects most commonly run 2-week sprints).
- During a sprint, the development team completes a certain part of the functionality and achieves pre-established goals — for instance, "ship the hotel-search flow with mock pricing data" in week 1, then "wire it to the live Amadeus integration" in week 2.
- At the end of each sprint, design and built work is shared with the customer for feedback — usually as a working build distributed via Firebase App Distribution, TestFlight, or a staging URL.

## Why this works for design

This approach allows designers to go beyond "just creating a product." Instead, they are able to:

- **Improve a product's design with each iteration.**
- **Solve important problems one at a time**, rather than attempting to answer everything up front.
- **Feed real feedback** back into the next iteration instead of guessing.

As a result, this leads to a **better user experience** and higher **customer satisfaction**.

## What the cadence looks like

Design inside a sprint typically interleaves **design thinking activities** with **agile ceremonies**:

- **Design thinking:** empathize, define, ideate (covered in the next chapter).
- **Agile ceremonies:** daily standup, sprint planning, sprint review, sprint retrospective.

Design is not a separate phase that happens before the sprint starts — it moves _with_ the sprint:

- Early in the sprint: ideation, low-fidelity exploration, reviewing feedback from the previous sprint.
- Mid-sprint: refining selected directions, higher-fidelity work, validating with engineering.
- End of sprint: sharing what we built and learned, gathering feedback, feeding it into the next sprint's backlog.

_(The original internal diagram of design thinking + agile ceremonies lives in our design repository and can be linked here when available.)_

# 4.1 Modern Agile Design Practices
While traditional design processes are valuable, it is not always necessary to strictly follow every conventional step. In agile environments, spending excessive time on lengthy wireframing or overly detailed early-stage screens can slow down iteration and reduce momentum.

Today, AI-powered design tools such as Figma Make, Stitch (which I personally use for fast iteration) and other rapid prototyping platforms help accelerate parts of the design workflow. These tools allow designers to quickly explore ideas, generate layouts, and iterate on concepts within seconds. Instead of investing long hours creating low-value deliverables, teams can focus more on refining ideas, validating flows, and improving the overall user experience through faster iterations.

One important lesson learned during the design process was the need for strong Information Architecture (IA) early on. In some cases, continuing design work without a clearly documented IA created confusion around screen hierarchy, navigation flow, and feature relationships. Relying only on mental mapping or “breadcrumbs” made it difficult to track how screens connected across the product.

A well-defined Information Architecture should take priority over producing large numbers of screens. Clear user flows, navigation structures, and screen relationships create a stronger foundation for scalable design systems and smoother collaboration between design and development teams. Once the structure is clear, visual design and iteration become significantly more efficient and consistent.

## What to watch out for

- **Big-bang design.** Spending 6 weeks on pixel-perfect screens before anyone writes code. The point of agile is to avoid this.
- **Design debt.** Moving fast is good; leaving unfinished, inconsistent patterns behind is not. Every few sprints, schedule time to pay down design debt.
- **Feedback without a receiver.** Customer feedback at every sprint is only useful if someone is responsible for deciding what to do with it.

With the cadence in place, the _how_ of solving problems inside each iteration comes from [design thinking](./05-design-thinking.md).

---

Previous: [← Framing the Problem](./03-framing-the-problem.md) | Next: [Design Thinking →](./05-design-thinking.md)
