[English](CONTRIBUTING.md) | [O'zbekcha](CONTRIBUTING-UZ.md) | [Русский](CONTRIBUTING-RU.md)

# Contributing to payuzs

Thank you for helping build Uzbekistan's open-source payment and Banking-as-a-Service (BaaS) ecosystem!

## Ways to Contribute

- **New provider integrations:** Add adapters for Uzbek payment gateways and bank/BaaS APIs (e.g., Payme, Uzum, Paynet, Humo/Uzcard, local bank APIs).
- **Language & framework libraries:** Expand SDK coverage or add framework examples (Express, Hono, Fastify, Next.js, etc.).
- **Unified documentation & translations:** Help keep docs accurate and up to date in **English** (`README.md`), **Uzbek** (`README-UZ.md`), and **Russian** (`README-RU.md`).
- **Bug fixes & tests:** Improve edge-case handling, type safety, and mocked contract tests.

## Documentation Language Policy

All public repositories in `payuzs` maintain documentation in three languages:

- **English (default):** `README.md`
- **Uzbek:** `README-UZ.md`
- **Russian:** `README-RU.md`

When changing user-facing docs or adding a new package/repo README, please update all three language files when possible (or note in your PR if a translation still needs review).

## Local Development (`payuzs/payuzs`)

### Prerequisites

- **Node.js** 22+ (tested on Node 26)
- **pnpm**
- **Vite+** (`vp` is installed locally in the workspace via `pnpm install`)

### Setup & Verification

```bash
git clone https://github.com/payuzs/payuzs.git
cd payuzs
pnpm install
pnpm run build
pnpm run check
pnpm run test
```

## Guidelines for Payment & BaaS Integrations

1. **Verify against official provider docs:** Never guess undocumented endpoints, fields, error codes, or signature formulas. Cite official documentation links and verification dates in docs/PRs.
2. **Never commit real credentials:** Do not include live merchant IDs, secret keys, certificates, or production tokens in code, fixtures, or tests.
3. **Use mocked provider tests:** All unit and contract tests must run offline against deterministic mocked responses and sample payloads.
4. **Keep adapters modular:** Separate provider-specific payloads and signature logic from shared `@payuzs/core` primitives.

## Pull Request Workflow

1. Fork the repository and create a branch from `main` (e.g., `feat/payme-adapter`, `docs/uz-readme`, `fix/click-signature`).
2. Keep commits focused and clear.
3. Ensure `pnpm run build`, `pnpm run check`, and `pnpm run test` pass before opening a PR.
4. Open a pull request against `main` with a clear summary and links to any related issues or official API references.
