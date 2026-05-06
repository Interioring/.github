# Contributing to Interioring

Thank you for your interest in contributing to Interioring's codebase. This document outlines the rules and expectations for all contributors across this organization.

> **Access:** This is a private organization. If you need access to any repository, email [srini@interioring.com](mailto:srini@interioring.com).

---

## Who Can Contribute

All contributions must come from **authorized team members**. External contributions are not accepted unless explicitly invited. If you believe you should have access, contact srini@interioring.com.

---

## Branching Strategy

- `main` — production-ready code; direct pushes are **not allowed**
- `develop` — integration branch for ongoing work
- Feature branches — named `feature/<short-description>`
- Bug fixes — named `fix/<short-description>`
- Hotfixes — named `hotfix/<short-description>`

All changes to `main` and `develop` must go through a **pull request** and require at least **one approving review**.

---

## Pull Request Guidelines

1. Keep pull requests **focused and small** — one feature or fix per PR.
2. Write a clear **title and description** explaining what the PR does and why.
3. Link the relevant **issue or task** in the PR description.
4. Ensure all **CI checks pass** before requesting a review.
5. Resolve all **review comments** before merging.
6. **Squash commits** when merging to keep history clean, unless preserving individual commits is intentional.

---

## Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) standard:

```
<type>(<scope>): <short summary>
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Examples:
- `feat(lead-agent): add WhatsApp webhook handler`
- `fix(quoting): correct area calculation for irregular rooms`
- `docs(readme): update onboarding instructions`

---

## Code Quality

- All code must pass the repository's **linter and formatter** before submission.
- Write **unit tests** for new logic; aim to maintain or improve test coverage.
- Do not commit **secrets, API keys, credentials, or personally identifiable information (PII)**.
- Follow the language-specific style guide used in each repository.

---

## AI Agent Development

When contributing to any of the five core AI agents (Lead Capture, Quoting, Content Generation, Client Communication, Vendor Coordination):

- Document the **agent's role, inputs, outputs, and failure modes**.
- Any change to agent behavior must include a **regression test**.
- Changes affecting client-facing communication (WhatsApp, email) require **extra review scrutiny**.

---

## Security

Do not introduce code that:
- Exposes internal APIs or services without authentication
- Stores sensitive client or vendor data insecurely
- Bypasses access controls

Report security concerns privately to [srini@interioring.com](mailto:srini@interioring.com). See [SECURITY.md](SECURITY.md) for the full policy.

---

## Questions

For any questions about contribution process, repo access, or architecture decisions, reach out to [srini@interioring.com](mailto:srini@interioring.com).
