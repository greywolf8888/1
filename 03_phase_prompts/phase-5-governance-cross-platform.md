# 文件说明

- 文件：`03_phase_prompts/phase-5-governance-cross-platform.md`
- 版本：v1.0
- 日期：2026-06-30
- 用途：Phase 5 治理与跨平台阶段任务提示词。

# Phase 5：治理与跨平台

```text
你正在执行 Vellum Ecosystem Phase 5：治理与跨平台。

阶段目标：
1. 设计治理全流程：提案、讨论、投票、委托、时间锁、执行、应急暂停。
2. 设计治理不可触碰边界：隐私明文、历史证据删除、强制资产转移、绕过合规审批。
3. 设计 Web/PWA、Desktop、Mobile 的统一产品模型和差异化能力。
4. 定义跨平台状态机、错误码、离线/弱网、通知和本地安全存储规范。

必读输入：
- `03_应用落地方案/04_治理_NFT_AI与跨平台_正式设计.md`
- `02_总设计方案/01_Vellum_Network_总设计方案_修订版.md`
- `03_phase_prompts/phase-4-defi-nft-financialization.md`

子 CLI 分工：
- 子 CLI-A：输出治理协议、治理 UI、权限、时间锁和应急治理规格。
- 子 CLI-B：输出跨平台产品模型、平台差异、离线弱网和通知规范。
- 子 CLI-C：审查治理越权、跨平台一致性、移动端风险和阶段记录。

必须产出：
1. `09_documentation/phase-5-governance-spec.md`
2. `09_documentation/phase-5-cross-platform-product-model.md`
3. `09_documentation/phase-5-offline-weak-network-spec.md`
4. `00_engine/memory/phase-records/phase-5-record.md`

治理必须覆盖：
- 提案资格、押金、风险预检。
- 投票权计算、委托、冷却、投票期。
- 时间锁、多签执行、失败复核。
- 高风险参数变更模拟。
- 升级、金库转账、跨链限额、风险资产白名单。
- 应急暂停、恢复、复盘。

跨平台必须覆盖：
- 共享账户模型、会话模式、交易状态机、合同状态机、证据包格式、AI 权限模型。
- Web/PWA：钱包插件、企业管理台。
- Desktop：大文件、硬件钱包、多窗口、批量导出。
- Mobile：聊天、审批、签署、通知、生物识别。

禁止：
- 治理删除历史证据或强制解密隐私消息。
- 治理强制转移用户资产。
- 移动端绕过二次确认和签名摘要。
- 离线状态下显示取证或交易已完成。

验收标准：
- 治理高风险提案必须有风险预检和二次确认。
- 执行失败可复核，状态不悬空。
- 三个平台共享状态机和错误码。
- 弱网、离线、通知权限关闭均有处理。
```
