# 文件说明

- 文件：`03_phase_prompts/00_phase_prompt_index.md`
- 版本：v1.0
- 日期：2026-06-30
- 用途：索引 Phase 0 至 Phase 9 的阶段任务提示词。

# 阶段提示词索引

| 阶段 | 文件 | 目标 |
| --- | --- | --- |
| Phase 0 | `phase-0-architecture-standards.md` | 架构设计与规范定义 |
| Phase 1 | `phase-1-smart-contract-core.md` | 智能合约核心层 |
| Phase 2 | `phase-2-financial-core.md` | 金融模型核心逻辑，含 Mock 稳定币适配器 |
| Phase 3 | `phase-3-evidence-mls-encryption.md` | 存证与聊天加密层 |
| Phase 4 | `phase-4-defi-nft-financialization.md` | DeFi 与 NFT 金融化 |
| Phase 5 | `phase-5-governance-cross-platform.md` | 治理与跨平台 |
| Phase 6 | `phase-6-frontend-app-layer.md` | 前端应用层 |
| Phase 7 | `phase-7-backend-ai-integration.md` | 后端服务与 AI 集成 |
| Phase 8 | `phase-8-testing-security-audit.md` | 测试与安全审计 |
| Phase 9 | `phase-9-deployment-commercialization.md` | 部署与商业化准备 |

## 通用执行顺序

1. 主 CLI 读取 `global-state.json` 和当前阶段提示词。
2. 主 CLI 读取 `08_delivery/03_开发执行索引.md`，确认子 CLI 调度方式。
3. 主 CLI 写入阶段目标到阶段记录。
4. 子 CLI-A 与 B 并行产出开发型成果。
5. 子 CLI-C 审查、补缺、统一格式并输出阶段记录草稿。
6. 主 CLI 写入记忆系统并执行阶段验收。

## 开发和审计调度入口

完整开发调度说明见 `08_delivery/03_开发执行索引.md`。该文件定义：

- 子 CLI-A/B/C 的启动模板。
- 每个阶段的开发重点和审计重点。
- 每阶段最小产出。
- 审计强制阻断门禁。
- 金融模型、MLS、DeFi/NFT、AI 和商业化的必读清单。

本文件到此结束。
