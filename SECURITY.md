# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in any Interioring repository or system, **do not open a public issue**.

Report it privately to:

**Srini** — [srini@interioring.com](mailto:srini@interioring.com)

Please include:
- A clear description of the vulnerability
- Steps to reproduce or a proof-of-concept
- The potential impact
- Any suggested mitigation (optional)

We will acknowledge your report within **2 business days** and aim to resolve confirmed vulnerabilities within **14 days**, depending on severity.

---

## Supported Versions

We only apply security fixes to the latest released version of each service. Older versions are not supported.

---

## Security Expectations for Contributors

All contributors must follow these rules:

- **Never commit secrets.** API keys, passwords, tokens, and credentials must never appear in source code or commit history. Use environment variables and secret managers.
- **Never store PII insecurely.** Customer names, phone numbers, addresses, and any other personally identifiable information must be encrypted at rest and in transit.
- **Validate all inputs.** All data entering the system — from users, clients, vendors, or external APIs — must be validated and sanitized.
- **Enforce least privilege.** Services and agents should only have the permissions they require. Do not grant broad access unnecessarily.
- **Keep dependencies up to date.** Regularly audit and update dependencies to avoid known vulnerabilities.

---

## Scope

This policy applies to all code, infrastructure, and services managed within the Interioring GitHub organization.
