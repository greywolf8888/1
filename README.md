# Full Web3 Ecosystem

Version: `v0.2.0-public-release-prep`

Vellum Ecosystem is a GPT-executable documentation operating system for designing, auditing, and implementing a full Web3 product ecosystem. The repository currently contains architecture, module specifications, CLI orchestration prompts, quality gates, security boundaries, and implementation-ready documentation. It is not yet a production application codebase.

Public mirror note: this repository excludes private work records and historical docx source files. See [`PUBLIC_RELEASE.md`](./PUBLIC_RELEASE.md).

> This repository is design guidance. Production launch requires professional security audit, cryptography review, smart contract audit, economic model review, and legal review. Nothing here is legal advice, investment advice, a financial promise, or a security guarantee.

## Start Here

For ordinary review, read in this order:

1. [`交付索引.md`](./交付索引.md)
2. [`VERSION.md`](./VERSION.md)
3. [`PUBLIC_RELEASE.md`](./PUBLIC_RELEASE.md)
4. [`08_delivery/04_公开仓库发布配置.md`](./08_delivery/04_公开仓库发布配置.md)
5. [`10_GPT可执行文档操作系统/README.md`](./10_GPT可执行文档操作系统/README.md)
6. [`00_历史输入边界说明.md`](./00_历史输入边界说明.md)
7. [`DEVELOPMENT_RULES.md`](./DEVELOPMENT_RULES.md)
8. [`09_documentation/README.md`](./09_documentation/README.md)

For continuing implementation work with one prompt, use:

1. [`00_engine/cli/06_one_prompt_full_chain_executor.md`](./00_engine/cli/06_one_prompt_full_chain_executor.md)
2. Follow its git preflight, scoped-batch execution, validation, commit, and push loop.

## What This Repository Contains

| Area | Entry |
| --- | --- |
| Public mirror notice | [`PUBLIC_RELEASE.md`](./PUBLIC_RELEASE.md) |
| Version and release status | [`VERSION.md`](./VERSION.md) |
| Public repository release profile | [`08_delivery/04_公开仓库发布配置.md`](./08_delivery/04_公开仓库发布配置.md) |
| GPT-executable documentation OS | [`10_GPT可执行文档操作系统/README.md`](./10_GPT可执行文档操作系统/README.md) |
| One-prompt full-chain executor | [`00_engine/cli/06_one_prompt_full_chain_executor.md`](./00_engine/cli/06_one_prompt_full_chain_executor.md) |
| Delivery index | [`交付索引.md`](./交付索引.md) |
| Newcomer navigation | [`09_documentation/README.md`](./09_documentation/README.md) |
| CLI orchestration prompts | [`00_engine/cli`](./00_engine/cli) |
| Global API/error/event registry | [`10_GPT可执行文档操作系统/02_分层文档体系设计/04_全局接口错误码事件注册表.md`](./10_GPT可执行文档操作系统/02_分层文档体系设计/04_全局接口错误码事件注册表.md) |
| Privacy MLS/E2EE implementation specs | [`10_GPT可执行文档操作系统/03_重点领域深度攻坚/01_密码学与隐私`](./10_GPT可执行文档操作系统/03_重点领域深度攻坚/01_密码学与隐私) |
| Testing and quality gates | [`10_GPT可执行文档操作系统/04_测试与验证体系`](./10_GPT可执行文档操作系统/04_测试与验证体系) |
| Remaining implementation backlog | [`10_GPT可执行文档操作系统/07_修复执行记录/06_剩余内容完成计划.md`](./10_GPT可执行文档操作系统/07_修复执行记录/06_剩余内容完成计划.md) |

## Repository Rules

- Do not commit real private keys, mnemonics, API keys, production configs, or real user data.
- Do not describe `$VLM` as a stablecoin, principal-protected asset, fixed-yield product, or fixed-redeemable asset.
- Do not promise absolute security, 100% privacy, absolute deletion, or guaranteed judicial admissibility.
- New APIs, errors, events, and audit actions must be registered in the global registry before implementation.
- New module specs must follow the 12-part module template.
- High-risk modules must include implementation details, tests, operations, attack paths, mitigations, and validation methods.

## Development Workflow

1. Run git preflight before editing: status, branch, remote, latest commit, and remote divergence.
2. Select one scoped batch from the remaining implementation backlog.
3. Read the module deep spec and any supplement specs.
4. Confirm API, errors, events, audit actions, data models, and tests are registered.
5. Implement only after the documentation gate is satisfied.
6. Add tests or document why no code tests apply, run scans, and update the quality gate evidence.
7. Commit with a scoped message and push the branch after each coherent batch.

See [`DEVELOPMENT_RULES.md`](./DEVELOPMENT_RULES.md) and [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## Public Repository Preparation

The formal private repository remains the source of truth for complete history and execution records. A public GitHub repository should be created only after applying the boundary in [`08_delivery/04_公开仓库发布配置.md`](./08_delivery/04_公开仓库发布配置.md).

Recommended public GitHub description:

```text
GPT-executable Web3 ecosystem design OS for EVM-first DApps, privacy/evidence workflows, DeFi risk gates, AI/RAG boundaries, testing, and commercialization execution.
```

## Security

Security issues should be handled according to [`SECURITY.md`](./SECURITY.md). Do not open public issues containing exploit details, secrets, or sensitive operational information.
