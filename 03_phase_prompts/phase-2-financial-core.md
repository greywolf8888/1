# 文件说明

- 文件：`03_phase_prompts/phase-2-financial-core.md`
- 版本：v1.0
- 日期：2026-06-30
- 用途：Phase 2 金融模型核心逻辑阶段任务提示词，含 Mock 稳定币适配器。

# Phase 2：金融模型核心逻辑

```text
你正在执行 Vellum Ecosystem Phase 2：金融模型核心逻辑。

阶段目标：
1. 设计借贷、流动性、清算、风控、预言机、费用结算的核心金融逻辑。
2. 采用“抽象接口层 + 适配器模式”实现稳定币解耦。
3. 当前阶段使用 Mock 稳定币适配器，支持开发测试中的可铸造、无风险、可重置余额。
4. 预留 USDT 适配器接口，未来部署新适配器和更新配置即可接入，核心逻辑零改动。

必读输入：
- `05_financial_model/01_金融模型拓展性架构.md`（若不存在先创建）
- `03_应用落地方案/03_DeFi代币与合同NFT金融化_正式设计.md`
- `05_子代理考核/03_DeFi代币安全评审.md`
- `03_phase_prompts/phase-1-smart-contract-core.md`

子 CLI 分工：
- 子 CLI-A：输出金融核心架构、领域模型、状态机、风控参数和接口。
- 子 CLI-B：输出 Mock 稳定币适配器、USDT 预留适配器、配置驱动切换和测试矩阵。
- 子 CLI-C：审查稳定币解耦、预言机风险、清算风险、配置风险和文档一致性。

必须产出：
1. `05_financial_model/01_金融模型拓展性架构.md`
2. `05_financial_model/02_稳定币适配器接口提示词.md`
3. `05_financial_model/03_金融核心测试矩阵.md`
4. `00_engine/memory/phase-records/phase-2-record.md`

必须定义：
- `IStablecoinAdapter`
- `MockStablecoinAdapter`
- `USDTStablecoinAdapter`
- `StablecoinAdapterRegistry`
- `StableAssetConfig`
- `LendingPool`
- `LiquidityVault`
- `LiquidationEngine`
- `RiskEngine`
- `OracleAdapter`

解耦规则：
- 核心金融逻辑只读取 `IStablecoinAdapter` 暴露的标准能力。
- 核心逻辑不得判断 `USDT`、`MockUSD`、具体合约地址或具体代币符号。
- 小数位、转账返回值、暂停、黑名单、手续费型转账、授权行为差异由适配器处理。
- 配置决定当前启用适配器，切换必须经过多签、时间锁、审计和测试。

验收标准：
- 不修改核心借贷、流动性、清算、风控逻辑即可从 Mock 切换到未来 USDT 适配器。
- Mock 适配器只用于开发、测试、测试网或沙盒，不得默认主网使用。
- USDT 适配器接口覆盖非标准 ERC-20 行为和合规风险提示。
- 测试覆盖小数差异、转账失败、暂停、黑名单、预言机异常、清算边界。

记忆写入：
- `IStablecoinAdapter` 与适配器决策写入 `decision-log.md`。
- 已确认接口写入 `global-state.json.interfaces.confirmed`。
```
