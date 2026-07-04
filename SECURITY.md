# Security Policy

## Reporting Security Issues

Do not open public issues containing exploit details, private keys, mnemonics, API keys, production configs, personal data, or operational secrets.

Use a private reporting channel controlled by the repository owner. If no private channel is configured yet, contact the owner out of band and provide only a minimal, non-exploit summary until a secure channel is available.

## Scope

Security-sensitive areas include:

- MLS/E2EE, device identity, KeyPackage, key transparency, and privacy erasure.
- Smart contract permissions, upgrades, timelocks, pausing, and asset transfer paths.
- DeFi lending, liquidation, oracle, and economic attack surfaces.
- AI/RAG permissions, context isolation, and prompt-injection boundaries.
- Enterprise tenant isolation, SSO, SCIM, audit logs, and data residency.
- CI/CD, release, rollback, monitoring, and incident response.

## Disclosure Rules

- Do not publish proof-of-concept exploit steps before maintainers have triaged the issue.
- Do not include real secrets or real user data in reports.
- Do not claim a fix is complete until regression tests and security retests are documented.
- Do not treat documentation guidance as a replacement for professional audit.
