# 9. Quality Assurance

**Quality Assurance** is a crucial aspect of mobile development — ensuring that the application meets the desired standards in terms of **functionality, performance, and user experience**.

At Gurzu, we run several phases of QA to achieve the quality we expect from a mobile application.

## 1. Design QA (Design Audit)

**Design QA** ensures that the application design is **as of the product design** in terms of:

- **Alignment**
- **Size**
- **Color**
- **Icon**
- and so on.

It identifies any **design flaws or inconsistencies** that could impact the overall user satisfaction and functionality of the application.

This is where the **UX designer verifies** that what was designed is what got built — fonts, spacing, color tokens, states, transitions, and platform conventions.

For deeper context on Design QA across all our projects, see the [Design QA chapter](../qa-and-automated-testing/06-design-qa.md) in the QA playbook.

## 2. Test automation

**Test automation** automates the software testing process using **test scripts**.

Test scripts are step-by-step instructions on how to test a test case. There are some **automation testing tools** that:

- **Enter the test data** into the system under test.
- **Compare expected and actual results.**
- **Generate detailed test reports.**

> At Gurzu, we use **Appium** for running test automation on mobile applications.

Appium is open-source, cross-platform, and works for **native, hybrid, and web mobile apps** on both Android and iOS — see [Mobile Application Testing](../qa-and-automated-testing/09-mobile-application-testing.md) in the QA playbook for the broader practices we follow.

## 3. Performance testing

**Performance testing** focuses on assessing the application's performance by measuring:

- **App speed**
- **Memory consumption**
- **User load**
- **Network usage**
- **Overall performance**

> At Gurzu, we use:
>
> - **Apache JMeter** to check **API performance** that the mobile app depends on.
> - **AppTim** to test **mobile application performance** directly on the device.

Performance issues on mobile rarely show up in development — they show up on real devices, on weaker hardware, on poor networks, with real data volumes. Testing for those conditions deliberately is the only way to catch them before users do.

## 4. Security testing

**Security testing** ensures that the application is **free of potential security vulnerabilities and risks**.

> At Gurzu, we use **MOBSF (Mobile Security Framework)** to identify security vulnerabilities and risks.
>
> MOBSF combines several other security testing tools and techniques to provide a **holistic analysis of mobile app security** — covering static analysis, dynamic analysis, and malware analysis for both Android and iOS.

### What mobile security testing covers

- **Hardcoded secrets** — API keys, tokens, certificates accidentally committed in code.
- **Insecure data storage** — sensitive data left unencrypted on the device.
- **Insecure network communication** — missing TLS, weak ciphers, certificate pinning issues.
- **Permissions and entitlements** — apps requesting more than they need.
- **Code-level vulnerabilities** — common patterns like SQL injection in local queries, insecure deserialization, or unsafe WebView use.

## What good QA looks like for a mobile project

- **Design QA passes before functional QA signs off.** Visual issues don't go to production.
- **Critical user flows have automated coverage** — at least smoke tests on both platforms.
- **Performance is measured against a defined baseline**, not just observed informally.
- **Security testing is run regularly** — not only at release time.
- **All findings live in the same defect tracker**, are prioritized, fixed, verified, and closed (see [Bug & Defect Tracking](../qa-and-automated-testing/04-bug-and-defect-tracking.md)).

## Practices we follow

- **Test on real devices.** Emulators and simulators are great for fast feedback, but real devices catch what they miss.
- **Maintain a device matrix.** A defined set of OS versions, screen sizes, and form factors based on actual user analytics — not what's on someone's desk.
- **Test on flaky networks.** "Works on Wi-Fi" is not the same as "works on a slow 4G connection in a basement."
- **Test offline behavior.** Mobile users go offline. The app should not silently break when they do.
- **Run security scans on every release candidate**, not just at the start and end of a project.

---

Previous: [← Demo, Feedback & Sprint Retrospective](./08-demo-feedback-and-retrospective.md) | Next: [Deployment →](./10-deployment.md)
