# 6. Design QA

**Design QA (Quality Assurance)** is an essential part of product development. It is the process that ensures the **design we created is implemented in the correct way** in the product.

It is **different from the normal QA process** because it focuses more on the **visual design itself and its functionality** — and it is usually performed by a **UX designer**, not a QA engineer.

## Where Design QA fits

Design QA is **a step in the process between development and testing**. It is the chance for the designer to:

- **Review the coded version of the UI** before it goes to functional testing.
- **Work with the developers** to make UI updates in code where the implementation has drifted from the design.

Design QA can be performed once **all frontend tasks are merged on the testing environment**. One level of testing can be done by the QA team, but the **UX designer verifies the design implementation** specifically.

## What Design QA actually checks

- **Layout and spacing** — does the implementation match the agreed grid, padding, and alignment?
- **Typography** — fonts, weights, sizes, and line heights as specified.
- **Color and theme** — color tokens applied correctly, light/dark variants, accessibility contrast.
- **Imagery and iconography** — correct assets at correct sizes.
- **States** — hover, focus, active, disabled, loading, empty, error.
- **Responsive behavior** — breakpoints, mobile layouts, touch targets.
- **Motion and microinteractions** — transitions, animations, easing.
- **Accessibility basics** — focus order, keyboard navigation, alt text, ARIA where applicable.

## Why Design QA matters

- **Closes the loop** between design intent and implementation reality.
- **Catches small drifts early** — a 4px gap difference, a slightly off font weight, a missing focus state — before they accumulate into a different-feeling product.
- **Reduces churn.** Discovering visual issues in production and fixing them later is far more expensive than catching them on the test environment.
- **Keeps designers in the build loop.** Designers see how their work renders in real conditions, not just in static mockups.

## Practices we follow

- **Run Design QA before functional QA signs off.** Visual issues that block usability should be fixed before the build is declared "ready for QA."
- **Use the same tracker.** Design QA findings go into the same defect tracker as functional bugs (see [Defect Tracking](./04-bug-and-defect-tracking.md)) — with a clear `design-qa` label.
- **Reference the source design.** Each design QA defect links to the relevant Figma frame, design spec, or component reference.
- **Distinguish "spec mismatch" from "design improvement."** Spec mismatches are bugs to be fixed in the current release. Design improvements are tracked separately for future iterations.
- **Engage developers early.** A short design walkthrough at the start of frontend implementation prevents most design QA issues from happening at all.

---

Previous: [← Code / Merge Freeze](./05-code-and-merge-freeze.md) | Next: [QA Tools Overview →](./07-qa-tools-overview.md)
