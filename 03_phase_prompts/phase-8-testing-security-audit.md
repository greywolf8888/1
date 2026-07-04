# 文件说明

- 文件：`03_phase_prompts/phase-8-testing-security-audit.md`
- 版本：v1.1
- 日期：2026-06-30
- 用途：Phase 8 测试与安全审计阶段任务提示词。

# Phase 8：测试与安全审计

```text
你正在执行 Vellum Ecosystem Phase 8：测试与安全审计。

阶段目标：
1. 建立覆盖智能合约、MLS/E2EE、存证、金融模型、AI、前端、后端、运维的完整测试矩阵。
2. 建立安全审计门禁：静态分析、模糊测试、不变量测试、威胁模型、渗透测试、第三方审计。
3. 演练关键异常：链重组、RPC 故障、预言机中断、清算拥堵、跨链延迟、AI 不可用、隐私擦除失败。
4. 输出上线阻断标准。

必读输入：
- `04_module_deep_prompts/01_智能合约安全审计提示词.md`
- `04_module_deep_prompts/02_MLS端到端加密实施方案提示词.md`
- `05_financial_model/03_金融核心测试矩阵.md`
- Phase 1-7 阶段记录和规格文件

子 CLI 分工：
- 子 CLI-A：输出功能、集成、端到端、跨平台、钱包、多链、AI 测试矩阵。
- 子 CLI-B：输出智能合约、经济模型、MLS、存证、后端、运维安全审计矩阵。
- 子 CLI-C：审查测试覆盖率、上线阻断项、P0 风险复测和阶段记录。

必须产出：
1. `09_documentation/phase-8-full-test-matrix.md`
2. `09_documentation/phase-8-security-audit-plan.md`
3. `09_documentation/phase-8-launch-blocker-criteria.md`
4. `00_engine/memory/phase-records/phase-8-record.md`

测试必须覆盖：
- 智能合约：权限、升级、暂停、资产流、借贷、清算、预言机、NFT、治理。
- 金融模型：Mock 适配器、USDT 预留适配器、小数位、转账失败、暂停、黑名单。
- MLS：RFC 9420、KeyPackage、Credential、密钥透明、设备验证、设备吊销、密钥轮换、成员变更、擦除、离线、多设备同步。
- 取证：取证证据包哈希一致性、RFC 3161 TSA、CID 授权、链上确认、链重组、TSA 不可用、CID 固定失败。
- 前端：页面状态、模式锁、防误发、公开字段预览、按钮禁用、签名拒绝、弱网、移动端。
- 后端：幂等、重试、死信、索引延迟、权限、审计日志、推送脱敏、CDN purge、日志脱敏、崩溃日志脱敏、数据仓库隔离、备份保留、删除 SLA。
- AI：敏感信息拦截、脱敏、上下文清除、模型不可用降级、AI 不默认读取隐私聊天明文、AI 不保存原文。
- 运维：监控、告警、备份、恢复、应急暂停。

安全工具链建议：
- Slither、Mythril、Aderyn、Echidna、Medusa、Foundry invariant/fuzz。
- OpenZeppelin Upgrades 检查。
- Semgrep、CodeQL、dependency review、SBOM。
- k6、Playwright、OWASP ZAP。

阻断标准：
- 严重/高危漏洞未修复。
- 中危无补偿控制或复测计划。
- 隐私域数据进入不可删存储。
- 隐私域数据进入未脱敏崩溃日志、数据仓库、AI 训练集或公开 CDN。
- 服务端、管理员或 AI 可解密隐私明文。
- 删除 SLA、推送脱敏、日志脱敏、CDN/边缘缓存清理和备份保留边界缺失。
- 金融核心逻辑与具体稳定币耦合。
- AI 可访问密钥或未授权隐私内容。
- 合约管理员可单点升级或转移资产。

验收标准：
- 每个 P0 风险有测试或审查项。
- 每个高风险按钮有端到端测试。
- 聊天 DApp 覆盖隐私域、取证域、AI、前端、后端、运维和商业化支持边界。
- 所有主网关键流程有演练记录。
- 上线阻断标准清晰、可执行。
```
