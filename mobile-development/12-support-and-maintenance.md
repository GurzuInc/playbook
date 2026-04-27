# 12. Support & Maintenance

The **support and maintenance** phase is an important part of the **Mobile App Development Life Cycle**.

During this phase, the focus shifts from **building the app** to **ensuring its smooth operation, addressing any issues that arise, and making enhancements to improve the app's functionality and user experience** — according to the **Support and Maintenance agreement** with the client.

We perform **continuous monitoring** of the mobile app to ensure that it is **functioning as intended** and to **identify any potential issues**.

## Tools we use for continuous monitoring

- **Sentry** — error and crash reporting with full stack traces.
- **Firebase** — Crashlytics, Analytics, and Performance Monitoring.
- **Google Analytics** — usage and behavior analytics.
- **Google Play Console (Statistics)** — Android-side install, uninstall, and crash data.
- **App Store Connect (App Analytics)** — iOS-side usage and crash data.

This includes monitoring **app crashes, error logs, server performance, and network connectivity**.

The activities of this phase fall into five main categories.

## 1. Resolve issues

During the monitoring process, **bugs or errors in the app may be identified**.

These can range from **minor glitches** to **critical issues** that affect the app's usability or security.

We:

- **Prioritize and fix these bugs promptly** to maintain a **stable and reliable app**.
- **Prepare incident / diagnostic reports** for the issues — recording what happened, how we found it, what the impact was, and what we did to fix it.

A clear incident record is part of how we keep the app trustworthy over time, and a useful artifact for clients who need to understand what happened.

## 2. Performance optimization

Mobile apps often need **performance optimization** to ensure they **run smoothly** and **respond quickly to user interactions**.

This may involve:

- **Analyzing app performance metrics**.
- **Identifying bottlenecks**.
- **Optimizing code, network requests, or database queries**.

Performance optimization aims to enhance the app's:

- **Speed**
- **Efficiency**
- **Responsiveness**

Performance work is **driven by data, not vibes** — we use the analytics and performance dashboards listed above to find what's actually slow for real users, and prioritize accordingly.

## 3. Compatibility updates

**Mobile devices and operating systems undergo regular updates**, and **new devices are introduced to the market**.

To ensure that the app **remains compatible with the latest devices and operating system versions**, developers need to **test and update the app accordingly**.

This includes adapting to changes in:

- **Screen sizes**
- **Resolutions**
- **Device capabilities**
- **Software development kits (SDKs)**

We follow a **proper upgrade plan** to keep up with the latest updates — both at the OS level (iOS major releases, Android major releases) and at the platform-tooling level (Xcode, Android Studio, language and framework versions).

## 4. Security updates

**Security is of utmost importance** for mobile apps, as they handle **sensitive user data** and may **connect to external services or APIs**.

The maintenance phase involves **monitoring and addressing any security vulnerabilities or threats** that may arise.

This includes:

- **Implementing security patches**.
- **Fixing vulnerabilities**.
- **Keeping the app up to date with the latest security standards and best practices**.

Combined with the security testing approach in [Quality Assurance](./09-quality-assurance.md) (using MOBSF and similar tools), this gives us continuous coverage — not just at release time.

## 5. Library upgrades

Mobile app development often relies on **various third-party libraries and frameworks**.

These libraries may release updates with:

- **Bug fixes**
- **New features**
- **Improved performance**

It is essential to **regularly review and upgrade these libraries** to ensure that the app benefits from the **latest enhancements** and remains **compatible with the evolving technology landscape**.

A common pattern of failure on long-running mobile apps is to skip library updates for too long — eventually a forced major upgrade (because of a security issue or store policy change) becomes a rewrite. We avoid that by upgrading incrementally on a regular cadence.

## What good support and maintenance looks like

- **Crash and error rates are watched**, not just available — the team has dashboards they actually look at.
- **Issues found in production are tracked and resolved** through the same process as development bugs (see [Defect Tracking](../qa-and-automated-testing/04-bug-and-defect-tracking.md)).
- **Performance is monitored continuously**, not just measured at release.
- **OS, SDK, and library upgrades happen on a defined cadence**, not in panic mode.
- **The client knows what they're paying for** — what's in scope under the maintenance agreement and what isn't.

## Practices we follow

- **Define the SLA up front.** Response times, resolution targets, and severity definitions are agreed at the start of maintenance — not negotiated during an incident.
- **Keep the build pipeline alive.** A maintenance phase with a broken CI is one OS release away from a crisis. CI keeps working.
- **Schedule regular release windows.** Even if the app is stable, regular updates (security, library, OS compatibility) keep it healthy.
- **Talk to the client regularly.** A short monthly review of issues, usage trends, and upcoming risks beats six months of silence followed by a long emergency call.
- **Plan for the next big OS release every year.** Both Apple and Google release a major OS each year that affects mobile apps. The first beta is the right time to start testing — not the public release.

---

Previous: [← Handover](./11-handover.md) | Back to: [Mobile Development Playbook README](./README.md)
