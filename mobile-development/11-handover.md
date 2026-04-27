# 11. Handover

After the successful deployment of a software project, the **project handover to the client** marks a **crucial milestone**.

It involves the **transfer of project ownership, responsibility, and credentials** from the development team to the client.

A clean handover is part of the deliverable. A messy handover undoes much of the trust built during the project — and often leads to issues months later that are entirely avoidable.

## Key elements of a project handover

### 1. Documentation and user manuals

**Detailed documentation and user manuals** are provided to the client, explaining:

- **Software functionality**
- **Configuration**
- **Setup instructions**
- **System architecture**
- **Usage guidelines**

The documentation acts as a **reference guide** that enables the client to **understand and utilize the software features** — both for their own use and for any team they hand the project to in the future.

### 2. Final deliverables

We ensure that **all agreed-upon project deliverables** have been completed and are ready for handover. These typically include:

- **Source code** — repositories, branches, tags, and signing materials, transferred to the client's accounts.
- **Design files** — Figma (or equivalent) files, source assets, and any exported assets used in the app.
- **App store credentials and access** — Apple Developer Account, Google Play Console access, transferred or shared as agreed.
- **Build and CI configuration** — pipeline definitions, Fastlane lanes, environment variables, and signing certificates.
- **Test artifacts** — test plans, test cases, automation scripts, and recent test reports.
- **Other outputs** of the project specific to the engagement.

Every deliverable should be **traceable** — the client can find it, open it, and use it without needing to come back to ask where something is.

### 3. Handover meetings and discussions

The project handover involves **meetings and discussions** between the development team and the client to facilitate a **comprehensive understanding** of:

- **The software's functionalities**
- **Its configurations**
- **Ongoing support processes**

These sessions allow for:

- **Clarification of any queries**
- **Agreement on the handover plan**

A typical handover engagement includes one or more of:

- A **walkthrough of the codebase** — architecture, key modules, and where things live.
- A **walkthrough of the build and deploy process** — how to ship a new release.
- A **walkthrough of the monitoring and analytics setup** — where to look when something looks wrong.
- A **Q&A session** for the client's team to ask anything they need to.

### 4. Transition plan and closure

A formal **transition plan** is developed that outlines the **handover process** and the **steps involved**.

The **roles and responsibilities** of both parties are **clearly defined** — for example:

- Who maintains the app post-handover.
- Who responds to store-review issues if they arise.
- Who has admin access to which accounts (Apple, Google, Firebase, analytics).
- How long Gurzu remains available for transition support, if any.

The **closure process** ensures that all **contractual, financial, and administrative aspects** of the project are appropriately addressed.

## A handover checklist

A simple checklist we follow at handover time:

- [ ] Source code repositories transferred to (or shared with) the client's organization.
- [ ] Apple Developer Account and Google Play Console access transferred per the agreed plan.
- [ ] Signing certificates, keystores, and provisioning profiles transferred securely.
- [ ] CI/CD configuration, secrets, and environment variables transferred or documented.
- [ ] Firebase / TestFlight access transferred or shared.
- [ ] Crash reporting, analytics, and monitoring access transferred or shared.
- [ ] Final documentation and user manuals delivered.
- [ ] Walkthrough sessions completed.
- [ ] Open issues and known limitations documented.
- [ ] Outstanding work, if any, captured in a follow-up plan.
- [ ] All financial and contractual closure items completed.

## Practices we follow

- **Start preparing handover early, not at the end.** Documentation written during the project is much better than documentation rushed at the end.
- **Transfer credentials securely.** Use proper secret-sharing tools — not email or chat.
- **Don't hand over a moving target.** Stop active development a defined number of days before handover, so what is handed over matches what is documented.
- **Be available after handover.** A short post-handover support window prevents minor issues from becoming emergencies.
- **Treat handover as a relationship, not an exit.** Many of our best long-term clients started as straightforward project handovers.

---

Previous: [← Deployment](./10-deployment.md) | Next: [Support & Maintenance →](./12-support-and-maintenance.md)
