# Development Rules

Version: v1.1
Date: 2026-07-04

> This document is design and contribution guidance. Before production launch, obtain professional security, cryptography, smart contract, economic model, and legal review.

## 1. Non-Negotiable Boundaries

- Never commit real private keys, mnemonics, API keys, production configs, production secrets, or real user data.
- Never put privacy plaintext, session keys, private keys, complete attachment names, push tokens, or reversible private content into logs, analytics, AI contexts, chain data, IPFS, Arweave, NFT metadata, or governance proposals.
- Never describe `$VLM` as a stablecoin, principal-protected asset, fixed-yield product, fixed-redeemable asset, or fiat-backed product.
- Never promise absolute security, 100% privacy, absolute deletion, or guaranteed judicial admissibility.
- Legal material in this repo is framework and methodology only. It is not legal advice.

## 2. Documentation Gate Before Code

Before implementing a module, confirm the following files answer the coding questions:

1. `10_GPT可执行文档操作系统/README.md`
2. `10_GPT可执行文档操作系统/01_全面审计与缺口识别/02_领域缺口矩阵.md`
3. `10_GPT可执行文档操作系统/02_分层文档体系设计/02_模块12部分标准模板.md`
4. `10_GPT可执行文档操作系统/02_分层文档体系设计/04_全局接口错误码事件注册表.md`
5. The target module deep spec under `10_GPT可执行文档操作系统/03_重点领域深度攻坚`
6. `10_GPT可执行文档操作系统/04_测试与验证体系/01_全局测试金字塔安全测试与性能基准.md`
7. `10_GPT可执行文档操作系统/05_质量门禁与自验证体系/01_文档质量门禁与GPT可执行性自验证.md`

If any P0 interface, data model, state machine, error code, event, test, or operation step is missing, patch the docs first.

## 3. Interface and Error Rules

- REST APIs must use `/api/<domain>/<resource>`.
- Errors must use `VLM_<DOMAIN>_<REASON>`.
- Events must use PascalCase and must not contain plaintext private content.
- Audit actions must use `<domain>.<resource>.<action>`.
- New APIs, errors, events, and audit actions must be registered in `10_GPT可执行文档操作系统/02_分层文档体系设计/04_全局接口错误码事件注册表.md`.
- Historical bare prefixes such as `MLS_*`, `PRIV_*`, `AUTH_*`, and `FIN_*` are migration references only.

## 4. Commit Rules

Use small, scoped commits:

```text
docs: add repository governance files
docs(privacy): add MLS API supplement
chore(git): initialize repository metadata
```

Before each commit:

1. Run `git diff --check`.
2. Run a sensitive-content scan for keys, mnemonics, API keys, production secrets, production configs, and real user data.
3. Run a high-risk wording scan for overpromises about safety, privacy, deletion, legal effect, financial return, fixed yield, principal protection, or stablecoin behavior.
4. Confirm new links resolve to existing files.
5. Confirm docs that introduce interfaces also update the global registry.
6. Confirm the batch is scoped to one coherent objective.
7. Stage only the files that belong to the current batch.
8. Run `git diff --cached --stat` and `git diff --cached --check`.

Recommended execution entry for future agents:

```text
00_engine/cli/06_one_prompt_full_chain_executor.md
```

Future implementation work should follow that prompt's loop: git preflight -> one scoped batch -> validation -> commit -> push.

## 5. Review Rules

Review in this order:

1. P0 security and privacy boundaries.
2. Interface/data/state consistency.
3. Testability and operational runbook coverage.
4. Legal and financial wording.
5. Readability and navigation.

No P0 module may move to implementation if the document quality score is below the gate defined in the quality system.

## 6. GitHub Push Rules

- Push only after local commits are coherent and sensitive-content scans are clean.
- If the remote has unrelated history, fetch and inspect before merging.
- Do not force push unless repository owners explicitly approve it.
- Use SSH remote `git@github.com:greywolf8888/Full-Web3-ecosystem.git` unless the owner changes it.
- Before push, confirm the current branch with `git branch --show-current`.
- If push is rejected because the remote is ahead, run `git fetch origin`, inspect divergence, then prefer `git pull --rebase origin <branch>`.
- After rebase or conflict resolution, rerun validation before pushing again.
- Each final execution report must include the commit hash and whether push succeeded.
