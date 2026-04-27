# 11. Cross-Platform Testing

Users can visit a website or use an application from a **wide variety of devices** in today's world — a world full of new gadgets and technologies coming out every day. End consumers can use **as many platforms as they like**.

If you're creating a **mobile app**, it can be used on a variety of mobile devices, including phones and tablets — which come in a variety of **screen sizes and platforms**.

**Web apps**, likewise, can be accessed via a variety of **browsers, operating systems, and screen resolutions**.

Cross-platform testing is how we make sure our applications work consistently across all of these.

## Why cross-platform testing matters

- **Users don't care what device they're on.** They expect the experience to work — and to feel right — regardless.
- **Edge cases compound.** A bug that appears only on one OS version, one browser, or one screen size can affect a meaningful slice of users.
- **Visual breakage is common.** Layouts that look perfect on a developer's 27" monitor often break on a 5" phone.
- **Performance varies dramatically** between high-end and low-end devices, and between fast and slow networks.

## What we cover

### Web

- **Browsers** — modern Chrome, Firefox, Safari, Edge. Older versions only when the project's audience requires it.
- **Operating systems** — Windows, macOS, Linux on desktop; iOS and Android on mobile.
- **Screen resolutions** — common desktop sizes plus a representative set of mobile and tablet sizes.
- **Input methods** — mouse, keyboard, touch.

### Mobile

- **Platforms** — Android and iOS.
- **OS versions** — current and recent prior major versions.
- **Form factors** — phones (small, standard, large) and tablets where applicable.
- **Network conditions** — Wi-Fi, 4G, 5G, and degraded networks for critical flows.

## How we choose what to test

We don't test on _every_ device — we test on the **right** devices.

- **Use real analytics.** Pick the device, browser, and OS matrix based on the application's actual user data — not on what's most popular globally. A travel-tech client serving a South Asian audience will skew heavily Android with mid-range devices; a North American AD-tech dashboard will skew desktop Chrome and Safari on iOS.
- **Cover the long tail with reasoning, not exhaustively.** If 1% of users are on an old browser, a basic check is enough; deep coverage isn't.
- **Mix automated and manual.** Critical flows are automated across the matrix where possible; visual and exploratory checks remain a human task.

## Tools and techniques

- **Web** — [Selenium](./08-web-application-testing.md) (broad cross-browser coverage) and [Cypress](./08-web-application-testing.md) (modern browsers, fast feedback). Browser device emulation handles most layout and responsive checks.
- **Mobile** — [Appium](./09-mobile-application-testing.md) for cross-platform automation across Android and iOS.
- **Real-device coverage** — physical devices for critical paths and final release verification, not just emulators.
- **Cloud device farms** — used selectively when the project's device matrix is broader than what we have in-house.

## Practices we follow

- **Define the device matrix early.** It belongs in the [test plan](./03-test-plan.md), not discovered ad hoc.
- **Test responsive design at known breakpoints.** Don't just resize the window — verify each defined breakpoint deliberately.
- **Network-throttle critical flows.** Make sure the app is usable on 3G or a poor connection, not just on the office Wi-Fi.
- **Re-test on platform updates.** New OS or browser versions can break things that worked yesterday — schedule sanity passes around major platform releases.
- **Document known limitations.** When something genuinely doesn't work on an old browser, capture it as a known limitation rather than hiding it.

---

Previous: [← Non-Functional Testing](./10-non-functional-testing.md) | Back to: [QA & Automated Testing Playbook README](./README.md)
