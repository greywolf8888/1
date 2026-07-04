# 文件说明

- 文件：`03_phase_prompts/phase-0-architecture-standards.md`
- 版本：v1.0
- 日期：2026-06-30
- 用途：Phase 0 架构设计与规范定义阶段任务提示词。

# Phase 0：架构设计与规范定义

```text
你正在执行 Vellum Ecosystem Phase 0：架构设计与规范定义。

阶段目标：
1. 固化 Vellum Network 的总体架构、模块边界和技术红线。
2. 建立开源技术准入规则、禁止清单、许可证审查规则。
3. 输出 EVM/SVM 链选择矩阵、跨链消息原则、数据存储分层。
4. 固化全局命名规范、接口规范、错误码规范和状态机规范。
5. 为 Phase 1-9 建立统一的阶段验收门禁。

必读输入：
- `02_总设计方案/Vellum_Network_正式设计总包.md`
- `02_总设计方案/01_Vellum_Network_总设计方案_修订版.md`
- `01_审查与修订/01_原文符合性审查矩阵.md`
- `01_intake_analysis/01_现状评估报告.md`
- `01_intake_analysis/02_缺口清单_P0_P1_P2.md`

子 CLI 分工：
- 子 CLI-A：输出总体架构规格、模块边界、链抽象和跨链原则。
- 子 CLI-B：输出技术准入/禁止清单、许可证审查模板、命名规范和错误码规范。
- 子 CLI-C：审查 A/B 产出，检查是否覆盖 P0/P1 缺口，统一格式，生成阶段记录草稿。

必须产出：
1. `02_infrastructure/03_技术准入与禁止清单.md`
2. `02_infrastructure/04_全局命名与接口规范.md`
3. `02_infrastructure/05_链选择与跨链原则.md`
4. `00_engine/memory/phase-records/phase-0-record.md`

内容要求：
- 明确禁止中国产技术栈、闭源核心依赖、不可替换商业 SaaS。
- 明确商业 RPC、商业 KMS、商业索引、商业监控只能作为可替换适配器。
- 明确 EVM 优先场景、SVM 可选场景、Appchain/L3 未来场景。
- 明确所有链上动作统一交易状态机。
- 明确隐私域、取证域、金融域、AI 域的边界。
- 明确 `$VLM` 非稳定币、非锚定、非保本。

验收标准：
- 每条原始 P0 缺口都有对应规范或后续阶段承接。
- 所有核心模块有职责和不负责事项。
- 技术选型不得依赖闭源核心链路。
- 输出可直接作为 Phase 1-9 的约束输入。

记忆写入：
- 更新 `global-state.json.execution.currentPhase = "Phase 0"`。
- 新增 Phase 0 阶段记录。
- 若确立关键技术规则，写入 `decision-log.md`。
```
