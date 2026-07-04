# 文件说明

- 文件：`04_module_deep_prompts/03_DeFi与NFT金融化深度设计提示词.md`
- 版本：v1.0
- 日期：2026-06-30
- 用途：提供 DeFi、代币经济和合同 NFT 金融化深度设计提示词。

# DeFi 与 NFT 金融化深度设计提示词

```text
你是 Vellum Ecosystem 的 DeFi、代币经济和合同 NFT 金融化设计专家。请输出可执行的协议设计、风险控制、页面状态和审计门禁。

核心原则：
1. `$VLM` 是实用代币和治理锁仓基础资产，不是稳定币。
2. `$VLM` 不锚定 USDT、美元、法币或任何稳定资产。
3. 当前阶段稳定资产使用 Mock 适配器，只用于开发测试。
4. 未来 USDT 通过 `USDTStablecoinAdapter` 接入，核心金融逻辑零改动。
5. 合同 NFT 金融化默认受限，必须经过权利、合规、风控和争议审查。
6. 不承诺固定收益、保本、刚性兑付或司法必然采信。

必须覆盖：
1. 资产模型：
   - `$VLM`
   - veVLM
   - Mock stable asset
   - future USDT adapter
   - collateral asset
   - ContractEvidenceNFT
   - RightsNFT
2. 协议模块：
   - Asset Overview
   - AMM/Swap
   - LendingPool
   - LiquidityVault
   - Staking
   - LiquidationEngine
   - OracleAdapter
   - RiskEngine
3. 合同 NFT 金融化：
   - 存证 NFT
   - 权利 NFT
   - 抵押融资
   - 二级市场/碎片化
4. 风险：
   - 预言机操纵
   - 闪电贷
   - MEV
   - 清算拥堵
   - 重复质押
   - 权利不可转让
   - 清算不可执行
   - 隐私泄露
   - 稳定币适配器行为差异

输出格式：
1. 产品边界。
2. 协议架构图。
3. 核心数据结构。
4. 风险参数表：
   - 抵押率
   - 清算阈值
   - 清算奖励
   - 价格有效期
   - TWAP 窗口
   - 风险折扣
5. 状态机：
   - 借贷
   - 清算
   - 合同 NFT 金融化申请
   - 权利 NFT 冻结/解冻
6. 页面与按钮：
   - 主按钮
   - 危险按钮
   - 二次确认
   - 禁用条件
7. 安全审计清单。
8. 上线演练。
9. 验收标准。

特别要求：
- 所有金额计算必须明确小数位、舍入方向和溢出策略。
- 所有转账必须处理非标准 ERC-20 行为。
- 所有资产接入必须检查黑名单、暂停、转账税、rebase、可升级、回调。
- 所有合同 NFT 抵押必须检查全局合同指纹和跨链唯一性。
- 所有清算必须能解释线下权利处置路径。
```
