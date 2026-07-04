# 文件说明

- 文件：`03_phase_prompts/phase-9-deployment-commercialization.md`
- 版本：v1.0
- 日期：2026-06-30
- 用途：Phase 9 部署与商业化准备阶段任务提示词。

# Phase 9：部署与商业化准备

```text
你正在执行 Vellum Ecosystem Phase 9：部署与商业化准备。

阶段目标：
1. 设计测试网、预主网、主网部署流程。
2. 建立多签、时间锁、应急暂停、监控告警、回滚与恢复机制。
3. 输出商业化落地检查清单：合规、运营、文档、支持、SLA、数据保护、开源许可证。
4. 输出真实商业化运营包：ICP、定价、GTM、企业入驻、账单、支持、Trust Center、隐私与数据治理、发布后治理、KPI。
5. 完成最终交付包、交付索引和新人使用说明。

必读输入：
- Phase 0-8 阶段记录
- `06_tools_resources/04_商业化落地检查清单.md`
- `06_tools_resources/05_真实商业化元任务验证矩阵.md`
- `04_module_deep_prompts/06_商业化落地与运营治理提示词.md`
- `07_quality_review/01_自我审查报告.md`
- `00_engine/memory/global-state.json`
- `00_engine/memory/decision-log.md`

子 CLI 分工：
- 子 CLI-A：输出部署架构、环境、CI/CD、监控、回滚、应急流程。
- 子 CLI-B：输出商业化运营包、GTM、企业入驻、账单、支持、SLA、Trust Center、合规材料清单。
- 子 CLI-C：审查最终交付完整性、索引、文件可访问性、质量门禁和商业化阻断项。

必须产出：
1. `09_documentation/phase-9-deployment-runbook.md`
2. `09_documentation/phase-9-operations-and-incident-response.md`
3. `09_documentation/phase-9-commercial-readiness.md`
4. `09_documentation/phase-9-commercial-operating-model.md`
5. `09_documentation/phase-9-trust-center-and-compliance-pack.md`
6. `09_documentation/phase-9-kpi-and-post-launch-governance.md`
7. `08_delivery/01_最终交付索引.md`
8. `08_delivery/02_使用说明.md`
9. `00_engine/memory/phase-records/phase-9-record.md`

部署必须覆盖：
- 环境：local、devnet/testnet、staging、pre-mainnet、mainnet。
- 配置：链、RPC、索引器、存储、AI 模型、稳定币适配器、风险参数。
- 安全：多签、时间锁、权限最小化、密钥管理、审计日志。
- 发布：CI、构建、测试、审计、签名、部署、验证。
- 监控：链上事件、预言机、清算、跨链、索引延迟、AI 服务、后端任务。
- 应急：暂停、恢复、升级失败、回滚、用户公告、复盘。

商业化必须覆盖：
- ICP、首批客户画像、试点客户准入和试点到生产转换门禁。
- 收入模型、套餐、定价、账单、发票、退款、失败回滚和财务对账。
- 企业入驻、KYB、授权代表、组织租户、成员权限、钱包绑定和权限审计。
- 开源许可证审查。
- 隐私政策和数据保留策略。
- DPA、DPIA、数据处理记录、子处理方清单和跨境数据评估。
- 合同存证法律边界说明。
- 金融服务风险揭示。
- `$VLM` 非稳定币、非保本、非固定兑付声明。
- 合同 NFT 金融化合规门禁。
- Trust Center、安全白皮书、审计报告索引、漏洞赏金政策。
- 支持、SLA/SLO、工单等级、状态页、事故公告和客户沟通模板。
- 发布后风险委员会、变更管理、参数调整、紧急暂停审批和事故复盘。
- KPI 仪表盘：客户激活、存证成功率、交易失败率、SLA 达成率、隐私擦除成功率、AI 敏感拦截率、MRR/ARR（如适用）。
- 文档、培训、交付清单和客户成功 runbook。

禁止：
- 在主网默认启用 Mock 稳定币适配器。
- 省略多签、时间锁或应急暂停。
- 以营销方式承诺投资收益、保本、司法必然采信或绝对隐私删除。
- 未定义费用边界时对外收费。
- 未完成目标市场法律评估时开放代币、稳定资产或合同 NFT 金融化商业功能。
- 未建立支持、SLA、事故沟通和发布后治理即主网上线。
- 在交付索引中遗漏 P0 决策和 P0 风险处理结果。

验收标准：
- 新人能依据 `08_delivery/02_使用说明.md` 启动下一轮开发。
- 所有阶段文件存在且可访问。
- 所有 P0 风险有处理结论。
- 主 CLI 可从记忆文件断点续做。
- 商业化检查清单无未解释阻断项。
- 商业化元任务验证矩阵无 P0/P1 未解释缺口。
- 开发、审计、运营、支持、合规、销售材料和客户成功均有明确交付路径。
```
