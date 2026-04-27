# 2. Software Testing Life Cycle (STLC)

The **Software Testing Life Cycle (STLC)** is a sequence of specific actions performed during the testing process to ensure that the software's quality objectives are met.

The STLC includes both **verification and validation**. Contrary to popular belief, software testing is not just a separate activity — it consists of a **series of methodological activities** that help certify a software product.

The STLC has several interconnected phases. They are sequential and run in parallel with the SDLC.

## The six phases

1. [Requirement Analysis](#1-requirement-analysis)
2. [Test Planning](#2-test-planning)
3. [Test Case Development](#3-test-case-development)
4. [Test Environment Setup](#4-test-environment-setup)
5. [Test Execution](#5-test-execution)
6. [Test Cycle Closure](#6-test-cycle-closure)

### 1. Requirement Analysis

The test team studies requirements **from a testing point of view** to identify testable requirements. The QA team may interact with various stakeholders to understand requirements in detail.

- Requirements may be **functional** or **non-functional**.
- **Automation feasibility** for the testing project is also assessed in this stage.

### 2. Test Planning

The **test plan** is formed in this phase — the concretization of all aspects of the testing effort: timing, participants, and responsibilities.

The result of test planning gives us:

- The **participants** and their roles in testing.
- The necessary **testing tools**.
- The necessary **test environment**.

The test plan deliverable itself is described in the next chapter — see [The Test Plan](./03-test-plan.md).

### 3. Test Case Development

This phase involves the **creation, verification, and rework** of test cases and test scripts after the test plan is ready.

Typical flow:

1. **Test data** is identified.
2. Test data is **created and reviewed**.
3. Data is **reworked** based on preconditions.
4. The QA team starts the **development process of test cases** for individual units.

### 4. Test Environment Setup

Decides the **software and hardware conditions** under which a work product is tested. It is one of the critical aspects of the testing process.

- This phase can run **in parallel with Test Case Development**.
- The test team may not be involved in this activity if the development team provides the test environment.
- The test team must perform a **readiness check (smoke testing)** of the given environment before real testing begins.

### 5. Test Execution

Carried out by the testers — testing of the software build is done based on test plans and test cases prepared.

The process consists of:

- **Test script execution.**
- **Test script maintenance.**
- **Bug reporting.**

If bugs are reported, they are **reverted to the development team** for correction, and **retesting** is performed once a fix is delivered.

### 6. Test Cycle Closure

Completion of test execution. Activities include:

- **Test completion reporting.**
- **Collection of test completion metrics** and test results.

The testing team meets, **discusses and analyzes testing artifacts**, and identifies strategies that should be applied in future cycles. Lessons from the current test cycle are captured to **remove process bottlenecks** for future ones.

## Why the STLC matters

- It makes testing a **process**, not a personal practice that varies from engineer to engineer.
- It gives PMs and clients a **shared vocabulary** for what stage testing is in.
- It surfaces **automation opportunities early** (during requirement analysis) instead of as a retrofit.
- It treats **closure as a phase** — capturing learnings, not just shipping the build.

---

Previous: [← Overview](./01-overview.md) | Next: [The Test Plan →](./03-test-plan.md)
