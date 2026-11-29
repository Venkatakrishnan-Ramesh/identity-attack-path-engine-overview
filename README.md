# Identity Attack Path Engine (overview)

**Finds how a compromised cloud identity can end up reading sensitive data, by chaining permissions that each look harmless on their own.**

This repository is a public overview. The source code is private while I explore protecting the core technique. **Code walkthroughs are available on request** for hiring conversations.

---

## The problem

Cloud breaches rarely come from one obviously dangerous permission. They come from chains:

> an engineer can start a VM, the VM can read a secret, the secret belongs to a service account, and that service account can read the customer data bucket.

Each step passes review on its own. The chain is the vulnerability. Permission graphs that only ask "who has a direct binding to what?" miss many of these chains, because some steps only become possible once an attacker has picked up something earlier in the path.

## What the engine does

- **Ingests real IAM** from AWS (roles and policies) and GCP (IAM policy exports, with predefined roles expanded).
- **Finds attack paths** from a starting identity to sensitive data, including multi-step chains that direct-permission graphs don't show, and flags paths that would depend on an attacker changing policy.
- **Ranks paths** with a fixed, explainable risk score based on the steps involved and how sensitive the target data is.
- **Previews fixes exactly:** for a binding you are thinking of removing, it shows which identities lose which sensitive targets and which paths stay open, before you touch production IAM.
- **Produces reports:** CLI output, JSON for automation, an HTML report dashboard and a small web UI.
- **Runs locally.** It reads exported IAM data and never calls cloud APIs or changes real permissions.

## Example (simulated environment)

Starting from an engineer identity that can only create compute, the engine reports a four-step path to a customer data bucket the engineer has no direct access to:

```text
engineer  ->  VM in production VPC  ->  secret manager  ->  production service account  ->  customer bucket
```

It also surfaces shorter paths to an analytics dataset and a database, ranked by risk, and separately marks a route that would only exist if the attacker modified IAM policy.

## Using AI responsibly in a security tool

The engine can optionally use a local or hosted language model, but only in tightly bounded ways:

- **The model never decides what is true.** Path finding, risk scores and fix previews are fully deterministic. Model output is advisory.
- **Untrusted by default.** Anything the model sees from the environment is passed as data, never as instructions. Every response is validated against a strict schema, and anything out of bounds is rejected rather than trusted.
- **Fails safe.** Outages, rate limits or malformed answers fall back to deterministic results instead of breaking a scan or inventing a conclusion.
- **Auditable.** Prompt and schema versions are recorded with every model-assisted result.
- **Evaluated before use.** An offline harness compares model output against labelled ground truth before a model is allowed to influence anything.
- **Locked down.** Hosted endpoints must be on an exact-hostname allowlist, and API keys never appear in logs or error messages (both are enforced by tests).

## Engineering

- **Python**, with no heavy runtime dependencies for the core engine
- **569 automated tests:** unit, integration, security (secret redaction, host allowlists, input validation) and model-evaluation tests
- Deterministic by design: the same input always produces the same paths and scores
- Lean, offline-by-default container build with optional local-model support; CI pipeline and secret-scanning checks

## Limitations

- Deny policies, IAM conditions and permission boundaries are not evaluated yet, so reported paths are candidates to verify.
- Cross-account and federated identities are supported in simple cases only.
- Azure is not supported yet.

## About

Built by **Venkatakrishnan Ramesh**, Senior IT Engineer at Palo Alto Networks working on application security automation (SAST/SCA in CI/CD, IAM controls, PII protection). This is a personal project.

- LinkedIn: https://www.linkedin.com/in/venkatakrishnan-ramesh-997409214
- GitHub: https://github.com/Venkatakrishnan-Ramesh

*Interested in the implementation? Reach out and I can walk you through the code.*
