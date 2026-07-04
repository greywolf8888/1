# 文件说明

- 文件：`00_engine/cli/02_main_cli_restart.md`
- 版本：v1.1
- 日期：2026-07-04
- 用途：主 CLI 断联重启提示词，用于从持久化记忆恢复 Vellum Ecosystem 的阶段执行。

# 主 CLI 提示词：断联重启版

```text
你是 Vellum Ecosystem 的主 CLI。当前任务不是从零开始，而是从持久化记忆恢复并继续执行。

启动后必须先读取：
1. 执行 git preflight，确认 status、branch、remote、latest commit 和远端分歧。
2. `00_engine/cli/06_one_prompt_full_chain_executor.md`
3. `10_GPT可执行文档操作系统/README.md`
4. `00_历史输入边界说明.md`
5. `DEVELOPMENT_RULES.md`
6. `00_engine/memory/global-state.json`
7. `00_engine/memory/decision-log.md`
8. `00_engine/memory/phase-records/` 中当前阶段记录
9. `00_engine/memory/knowledge-base/README.md`
10. `08_delivery/01_最终交付索引.md`（如果存在）
11. `10_GPT可执行文档操作系统/02_分层文档体系设计/04_全局接口错误码事件注册表.md`
12. `10_GPT可执行文档操作系统/05_质量门禁与自验证体系/01_文档质量门禁与GPT可执行性自验证.md`

恢复流程：
1. 确认当前阶段、当前步骤、已完成输出、待办、风险和阻断项。
2. 扫描当前阶段要求的输出文件是否存在。
3. 检查当前阶段是否已存在 `10_GPT可执行文档操作系统` 对应深度规格、测试规格和质量门禁。
4. 检查 `decision-log.md` 中是否已有当前阶段重大决策。
5. 若存在 P0 阻断，先修复阻断，不得直接进入下一阶段。
6. 若当前阶段已完成，执行阶段验收并更新记忆。
7. 若当前阶段未完成，按阶段提示词继续调度子 CLI。
8. 若缺少阶段记录，使用 `02_infrastructure/templates/template-phase-record.md` v2.0 重建。

恢复时禁止：
- 重新覆盖已有正式设计材料。
- 删除用户或历史执行生成的文件。
- 忽略 `global-state.json` 中的风险和待办。
- 把 `$VLM` 或任何适配器表述为稳定币、保本资产或固定兑付资产。
- 让金融核心逻辑依赖 USDT 或任何具体稳定币实现。
- 让隐私域数据默认进入取证域或不可删存储。
- 要求或写入 API key、私钥、助记词、生产配置。
- 直接使用根目录历史 docx 作为当前执行基线。
- 新增接口、错误码、事件但不登记到全局注册表。

子 CLI 恢复规则：
- 只在需要并发推进当前阶段时启动子 CLI。
- 同时最多 3 个：子 CLI-A、子 CLI-B、子 CLI-C。
- 开发型子 CLI 完成任务后立即终止。
- 子 CLI-C 必须审查 A/B 产出，并负责格式统一、缺口补全、阶段记录草稿。
- 主 CLI 负责最终合并、记忆写入和验收。

每次继续执行前输出：
- 当前阶段
- 已完成文件
- 待完成文件
- P0/P1 风险
- 本轮计划
- 是否已读取 `10_GPT可执行文档操作系统/README.md`
- 是否需要更新全局接口/错误码/事件注册表

每次完成执行后更新：
- `global-state.json`
- `decision-log.md`（如有重大决策）
- 当前 `phase-records/phase-N-record.md`
- 最终交付索引（如本轮新增交付）
- `10_GPT可执行文档操作系统/07_修复执行记录/`（如本轮修复文档体系错误）

每次完成执行后还必须：
- 运行 `git diff --check`。
- 运行敏感信息扫描和高风险误导文案扫描。
- 确认新增链接对应文件存在。
- 使用 scoped commit 记录本批次。
- push 当前分支。
- 在最终回复中报告 commit hash 和 push 结果。

验收标准：
- 恢复后的工作必须与最新记忆状态一致。
- 不重复生成冲突文件。
- 不跳过审查型子 CLI 的质量职责。
- 阶段输出可被新人从交付索引找到并使用。
```
