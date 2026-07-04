# Version

Repository version: `v0.2.0-public-release-prep`

Date: 2026-07-04

Status: documentation operating system, not production application code.

## Current Release Meaning

`v0.2.0-public-release-prep` means the repository has:

- A single full-chain startup prompt for continuing work.
- A private-repository git execution loop: preflight, scoped batch, validation, commit, push.
- A public-release boundary document for separating the formal private repository from a future public mirror.
- Architecture, DApp, DeFi, privacy, evidence, AI, testing, and commercialization design paths connected through indexes.

It does not mean that production DApp software, smart contracts, CI/CD, deployment infrastructure, or audited mainnet systems are complete.

## Execution Baseline

Use this prompt for all remaining work:

`00_engine/cli/06_one_prompt_full_chain_executor.md`

The next implementation wave remains:

1. Environment matrix and configuration management.
2. CI/CD release pipeline.
3. SLO/SLI monitoring and alerting.
4. OpenAPI and SDK specification.
5. Local development environment.

## Public Release Gate

Before mirroring to a public GitHub repository, complete the checklist in:

`08_delivery/04_公开仓库发布配置.md`

Public publishing must not include real secrets, private keys, mnemonics, API keys, production configs, private user data, or unreviewed confidential source material.
