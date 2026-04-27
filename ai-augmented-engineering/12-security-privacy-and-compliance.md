# Chapter 12: Security, Privacy & Compliance

> **Part 4 — Governance & Operations**

This chapter covers company-wide security policies that apply to every role, not just DevOps. For infrastructure-specific security (Docker layers, IaC hardening, secrets lifecycle), see Chapter 7.

## 12.1 Data Sensitivity

**Never paste proprietary client data, credentials, or PII into external AI tools.** Use API-based access with data retention controls. Configure enterprise plans that guarantee code is not used for model training. When in doubt about whether data is sensitive, treat it as sensitive.

### Practical rules

- Do not paste client database schemas, API keys, or environment variables into any AI chat interface. This includes things like Rails `config/credentials.yml.enc` content, AWS access keys, Firebase service-account JSON, Apple App Store / Play Store signing keys, and Amadeus / payment-gateway sandbox credentials.
- Do not upload client documents, contracts, or internal communications to AI tools unless the tool has a zero-data-retention agreement in place.
- Use API-based access (not copy-paste) for any workflow that touches client data. API access can be configured with data retention controls that chat interfaces cannot.
- When using AI for code review, ensure the review tool's data handling policy is compatible with the client's agreement — fintech and healthcare-adjacent engagements at Gurzu often have stricter data-handling clauses than the default consumer-product setup.

## 12.2 AI Tool Data Retention

Not all AI tools handle data the same way. Before using any AI tool on client projects, verify:

- Does the provider use your inputs for model training? (Must be "no" for client work.)
- What is the data retention period? (Prefer zero-retention or time-limited retention.)
- Where is data processed and stored? (Relevant for clients with data residency requirements.)
- Is there an enterprise agreement in place? (Required for any tool used on client projects.)

## 12.3 Model Selection and Cross-Checking

Not all AI models are equal. Use the right model for the right task. Cross-check outputs between models for critical decisions. Consult leaderboards when evaluating new models: [vellum.ai](https://vellum.ai), [lmarena.ai](https://lmarena.ai), [artificialanalysis.ai](https://artificialanalysis.ai).

For security-critical code (authentication, authorization, encryption, data validation), **never rely on a single model's output.** Generate with one model, review with another, and have a human verify the final result. The cost of a security bug far exceeds the cost of a second model call.

---

> ### Security Is Everyone's Responsibility
>
> These policies are not just for DevOps or AI engineers. Every developer, designer, and QA professional who uses an AI tool is responsible for understanding what data they are sharing and with whom. **When in doubt, ask before pasting.**

---

**Next:** [Chapter 13: AI Usage Policy →](./13-ai-usage-policy.md)
