# 文件说明

- 文件：`03_phase_prompts/phase-1-smart-contract-core.md`
- 版本：v1.0
- 日期：2026-06-30
- 用途：Phase 1 智能合约核心层阶段任务提示词。

# Phase 1：智能合约核心层

```text
你正在执行 Vellum Ecosystem Phase 1：智能合约核心层。

阶段目标：
1. 设计智能合约核心层的模块边界、接口、权限、升级和暂停机制。
2. 建立 EVM 合约优先基线，SVM 程序作为可选扩展基线。
3. 定义 `$VLM`、veVLM、治理、证据锚定、NFT、稳定币适配器入口的合约行为规范。
4. 建立合约安全基线：OpenZeppelin、Foundry、静态分析、模糊测试、不变量测试、升级检查。

必读输入：
- `02_infrastructure/03_技术准入与禁止清单.md`
- `02_infrastructure/04_全局命名与接口规范.md`
- `02_infrastructure/05_链选择与跨链原则.md`
- `03_应用落地方案/03_DeFi代币与合同NFT金融化_正式设计.md`
- `05_子代理考核/03_DeFi代币安全评审.md`

子 CLI 分工：
- 子 CLI-A：输出合约模块架构、接口草案、权限模型、升级/暂停机制。
- 子 CLI-B：输出合约测试矩阵、安全工具链要求、事件规范、错误码规范。
- 子 CLI-C：审查权限、升级、资产流、稳定币适配器边界和安全门禁。

必须产出：
1. `09_documentation/phase-1-smart-contract-core-spec.md`
2. `09_documentation/phase-1-contract-security-baseline.md`
3. `00_engine/memory/phase-records/phase-1-record.md`

合约模块必须覆盖：
- `$VLM` 实用代币行为边界。
- veVLM 锁仓治理行为边界。
- Governance + Timelock + Multisig 操作边界。
- EvidenceAnchor 证据锚定。
- ContractEvidenceNFT 与 RightsNFT 的默认限制。
- StablecoinAdapterRegistry 适配器注册表。
- OracleAdapter、RiskParameterStore、EmergencyPause。

硬性约束：
- 不在本阶段写生产合约代码，只输出行为规格、接口草案、事件、错误、测试门禁。
- 不将 `$VLM` 设计为稳定币或 USDT 锚定币。
- 不让借贷/清算核心逻辑直接依赖 USDT 地址。
- 所有管理员权限必须经过多签、时间锁、最小权限和审计事件。

验收标准：
- 严重权限单点不存在。
- 所有资产相关模块有事件、错误、暂停、升级和测试要求。
- 合约测试覆盖静态分析、模糊测试、不变量测试、存储布局检查。
- Phase 2 能基于本阶段接口继续设计金融核心。

记忆写入：
- 写入合约核心接口到 `global-state.json.interfaces.draft/confirmed`。
- 重大合约架构决策写入 `decision-log.md`。
```
