# 5. Code / Merge Freeze

In the SDLC, **code/merge freeze** is an activity that must be followed for the **efficiency of the teams**.

While developing software, teams take care of the minutest details. By doing so, testers are able to ensure that the **quality and functionality of the deliverables is as requested by the client**.

One element that carries great importance during the development process is **code freeze**.

## What code freeze is

**Code freeze** is the point in the development process **after which making changes in the source code and other related resources becomes stricter and more difficult**.

- After freeze, only **critical defects** justify code changes.
- Such changes require **approval from the change control board** — typically the team, project manager, and team leads — before the developer makes the change.

## When code freeze happens

Code freeze is executed:

- At the **end of an iteration**, or
- **Before the release** of the product.

The goal is to **reduce the scale or frequency of changes** in the software. Modifications during this phase end completely once the team confirms that all elements of the software are implemented correctly and contain no defects.

After code freeze, the build is **deployed to the production environment**.

## Who decides the freeze date

The **team decides the day** on which they will implement the code/merge freeze.

- Looking at the sprint length (commonly 1–4 weeks), the team has flexibility to choose when freeze happens.
- The freeze should leave enough time for **regression testing**, **stabilization**, and **release deployment** before the planned release date.

## Why this matters

- **Prevents last-minute surprises.** A change made the morning of release can break things tested all week.
- **Lets QA finish strong.** Testers need a stable target — every commit during late testing invalidates earlier results.
- **Forces priority discipline.** "Nice-to-haves" that didn't make it before freeze become candidates for the next release, not last-minute scope creep.
- **Creates a release artifact.** What ships is exactly what was tested.

## Practices we follow

- **Communicate freeze dates clearly.** Everyone on the team — engineering, design, QA, PM — knows the freeze day in advance.
- **Define what "freeze" applies to.** Source code, configuration, infrastructure, content — be explicit, especially if some of those are excluded.
- **Create a clear exception process.** Critical fixes after freeze go through change control, not direct commits.
- **Tag the freeze.** A Git tag or release branch makes the frozen state reproducible.
- **Don't freeze too early or too late.** Too early starves the release of polish; too late starves QA of stable test runs.

---

Previous: [← Bug & Defect Tracking](./04-bug-and-defect-tracking.md) | Next: [Design QA →](./06-design-qa.md)
