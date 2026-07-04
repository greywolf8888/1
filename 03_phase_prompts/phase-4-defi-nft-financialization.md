# 文件说明

- 文件：`03_phase_prompts/phase-4-defi-nft-financialization.md`
- 版本：v1.0
- 日期：2026-06-30
- 用途：Phase 4 DeFi 与 NFT 金融化阶段任务提示词。

# Phase 4：DeFi 与 NFT 金融化

```text
你正在执行 Vellum Ecosystem Phase 4：DeFi 与 NFT 金融化。

阶段目标：
1. 设计 DeFi 模块：资产总览、兑换、借贷、质押、清算、预言机、风险参数。
2. 设计 NFT 模块：图片 NFT、合同存证 NFT、权利 NFT、成员/权限 NFT。
3. 设计合同 NFT 金融化四阶段：存证 NFT、权利 NFT、抵押融资、二级市场/碎片化。
4. 将 Phase 2 的稳定币适配器解耦原则贯彻到所有金融流程。

必读输入：
- `03_应用落地方案/03_DeFi代币与合同NFT金融化_正式设计.md`
- `03_应用落地方案/04_治理_NFT_AI与跨平台_正式设计.md`
- `05_financial_model/01_金融模型拓展性架构.md`
- `05_子代理考核/03_DeFi代币安全评审.md`

子 CLI 分工：
- 子 CLI-A：输出 DeFi 协议规格、风险参数、预言机、清算流程。
- 子 CLI-B：输出 NFT 金融化规格、权利数据、合规门禁、页面按钮和状态机。
- 子 CLI-C：审查经济安全、法律边界、重复质押、清算可执行性、稳定币解耦。

必须产出：
1. `09_documentation/phase-4-defi-protocol-spec.md`
2. `09_documentation/phase-4-contract-nft-financialization-spec.md`
3. `09_documentation/phase-4-oracle-risk-liquidation-spec.md`
4. `00_engine/memory/phase-records/phase-4-record.md`

必须覆盖：
- `$VLM` 用途、非用途、费用边界、Gas 抽象。
- veVLM 对风险参数和治理的影响。
- AMM/兑换：滑点、价格影响、报价过期、MEV 风险。
- 借贷：抵押率、清算阈值、健康因子、利率、坏账处理。
- 预言机：多源价格、TWAP、熔断、低流动性限制。
- 合同 NFT：权利归属、可转让性、争议状态、冻结、合规审查。
- 清算：部分清算、激励上限、线下处置、仲裁/违约流程。

禁止：
- 承诺固定收益、刚性兑付、保本。
- 将普通合同存证 NFT 默认做成可自由交易资产。
- 未通过 KYC/KYB、权利确认、争议审查就开放金融化。
- 让清算或借贷核心逻辑依赖具体稳定币实现。

验收标准：
- 合同 NFT 金融化在争议、冻结、权属不清时自动禁用。
- 预言机异常和低流动性场景有熔断。
- 清算后健康度改善，不变量测试可定义。
- 所有高风险按钮有二次确认和审计事件。
```
