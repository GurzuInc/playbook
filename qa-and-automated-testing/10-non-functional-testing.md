# 10. Non-Functional Testing

**Non-functional testing** verifies how a system behaves — not just whether it produces the right output, but whether it does so **reliably, quickly, and at scale**.

Common non-functional test types include:

- **Load testing** — does the system handle expected user volume?
- **Performance testing** — how fast and responsive is it under realistic conditions?
- **Stress testing** — what happens at and beyond the breaking point?
- **Soak / endurance testing** — does the system stay healthy under sustained load over hours or days?
- **Regression testing** for performance — has a recent change degraded the system without anyone noticing?

For these, our primary tool is **JMeter**.

## JMeter

**Apache JMeter** is a software that can perform **load tests, performance-oriented business (functional) tests, regression tests**, and more.

### JMeter features

- **Open source software** — freely available.
- **Simple and intuitive GUI** for designing test plans.
- **Supports many server types** — Web, HTTP, HTTPS, SOAP, and more.
- **Test plans stored in XML format** — meaning you can generate or modify a test plan with a text editor (or with other tools) when scripting at scale.
- **Full multi-threading framework** — allows concurrent sampling by many threads, and simultaneous sampling of different functions by separate thread groups.
- **Functional testing** — JMeter can also be used to perform automated and functional testing of applications, in addition to non-functional testing.

### What we typically test with JMeter

- **API endpoints** under varying load levels — for example, the search and pricing APIs of a travel booking platform under simulated peak-season traffic.
- **Page load and response times** for web applications.
- **Concurrent user scenarios** — N users performing realistic flows in parallel, such as a fintech wallet's sign-up + KYC + first-transfer flow run by 500 simulated users at once.
- **System limits** — finding the throughput at which latency or error rates spike, so we know the headroom before launch.

## How we run non-functional tests

- **Against a production-like environment.** Performance numbers from a tiny dev box are not meaningful. We run load tests against staging or a dedicated performance environment with parity to production.
- **From outside the system.** Tests run from a separate machine (or set of machines) so the load generator does not steal resources from the system under test.
- **With realistic data and traffic patterns.** Empty databases, single-user scenarios, and uniform request patterns produce misleadingly good numbers.
- **With clear pass/fail criteria.** Before running a test, we define what "good" looks like — for example, "p95 latency on the hotel-search endpoint under 500ms with 200 concurrent users," agreed with the client up front.
- **As part of release readiness for high-traffic systems.** Non-functional regressions are caught before launch, not after.

## Practices we follow

- **Baseline first.** Establish a known-good performance baseline early in the project; track changes against it.
- **Profile before optimizing.** Performance work is driven by data — see [Scalability & Performance Optimization](../devops-and-sre/11-scalability-and-performance.md) in the DevOps playbook.
- **Tie to monitoring.** During load tests, watch the same dashboards we use in production (see [Monitoring & Observability](../devops-and-sre/08-monitoring-and-observability.md)).
- **Automate where it pays off.** For systems with frequent releases and tight performance requirements, JMeter scenarios live in CI and run on a regular cadence.
- **Don't over-test.** Not every project needs full load testing. For small internal tools, a few sanity-check runs are enough.

---

Previous: [← Mobile Application Testing](./09-mobile-application-testing.md) | Next: [Cross-Platform Testing →](./11-cross-platform-testing.md)
