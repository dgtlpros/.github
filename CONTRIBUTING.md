# Contributing to DGTL PROS Open Source

Thank you for building with **DGTL PROS**! We welcome developers of all experience levels—from first-time contributors earning verified resume proof to seasoned maintainers.

By participating in any `dgtlpros` repository, you agree to follow our [Code of Conduct](./CODE_OF_CONDUCT.md) and review our [Contributor Rewards Charter](./REWARDS.md).

---

## Workflow: Fork → Branch → PR

External contributors do **not** need org membership or write access to contribute.

1. **Pick an issue** labeled `good first issue`, `help wanted`, or `bounty`. Leave a short comment asking to be assigned before starting large changes.
2. **Fork** the repository to your personal GitHub account and clone your fork locally.
3. **Create a descriptive branch** from `main`:
   ```bash
   git checkout -b feat/short-description
   # or fix/..., docs/..., chore/...
   ```
4. **Make focused, minimal changes** following the repo's conventions and run local verification checks (lint, typecheck, build, tests).
5. **Commit clearly** using [Conventional Commits](https://www.conventionalcommits.org/) (e.g., `feat(web): add swipe feed snap container`).
6. **Open a Pull Request** against `main` using the PR template, link the issue (`Closes #12`), and include screenshots or a short screen recording for UI changes.
7. **Respond to review feedback** promptly. Maintainers review PRs for correctness, simplicity, security, and maintainability.

---

## AI-Assisted Development Policy

We are an **AI engineering community**—using AI coding assistants (Cursor, Copilot, Claude, Gemini, etc.) is encouraged! However, **you are responsible for every line you submit**:

- **Understand what you submit:** Be able to explain the architecture, trade-offs, and edge cases in PR review.
- **Verify locally:** Always run the app, tests, and checks yourself—never submit untested AI-generated code or "slop" PRs.
- **Keep diffs scoped:** Avoid massive unrequested refactors, unnecessary dependencies, or rewritten unrelated files.
- **Disclose AI assistance** briefly in the PR checklist.

---

## Security & Secrets Hygiene

- **Never commit** `.env` files, API keys, service-role tokens, private certificates, or real user data.
- Use `.env.example` with safe placeholder values only.
- Never open a public issue for a security vulnerability—see [SECURITY.md](./SECURITY.md).

---

## Questions & Pairing

Jump into our [Free DGTL PROS Discord](https://discord.gg/zKxDuWM6hN) to ask setup questions, find collaborators, or show off your merged PRs!
