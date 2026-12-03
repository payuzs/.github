[English](SECURITY.md) | [O'zbekcha](SECURITY-UZ.md) | [Русский](SECURITY-RU.md)

# Security Policy

Because `payuzs` libraries handle payment flows, webhook signature verification, and Banking-as-a-Service (BaaS) integrations, security issues must be handled responsibly.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Instead, please report them privately using GitHub's **Private Vulnerability Reporting** ("Security" tab -> "Advisories" -> "Report a vulnerability") on the affected repository, or by emailing the maintainer directly at [nozimurolov1@gmail.com](mailto:nozimurolov1@gmail.com).

When reporting an issue, please include:

- Affected package/repository and version
- Description of the vulnerability (e.g., signature bypass, timing leak, injection, improper validation)
- Steps to reproduce or a minimal proof-of-concept using dummy/sandbox values (never real merchant secrets)

## Secrets Hygiene

- Never commit real `secretKey`, `merchantId`, `serviceId`, API tokens, or certificates in issues, PRs, or test fixtures.
- All examples and tests must use clearly fake placeholder values.
