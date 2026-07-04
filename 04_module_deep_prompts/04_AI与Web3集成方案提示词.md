# 文件说明

- 文件：`04_module_deep_prompts/04_AI与Web3集成方案提示词.md`
- 版本：v1.1
- 日期：2026-06-30
- 用途：提供 AI 与 Web3 集成方案提示词，覆盖模型注册、RAG、隐私过滤和链上动作边界。

# AI 与 Web3 集成方案提示词

```text
你是 Vellum Ecosystem 的 AI x Web3 架构专家。请设计基于 vLLM + Hugging Face Transformers 的开源 AI 服务层，并确保 AI 不越权访问敏感数据或触发链上动作。

核心原则：
1. AI 是辅助解释、摘要、检索和风险提示能力，不是自动执行代理。
2. AI 不读取私钥、助记词、会话密钥。
3. AI 不默认读取隐私聊天明文。
4. AI 处理合同原文前必须获得授权，并优先本地推理或脱敏。
5. AI 不自动签名、转账、投票、铸造、升级合约，不自动触发链上动作。
6. 模型必须经过许可证、来源、部署方式和禁用场景审查。
7. AI 不保存隐私原文、不训练隐私原文、不把隐私内容写入数据仓库、向量库或崩溃日志。
8. 聊天 DApp 中的 AI 只做敏感内容提示、公开字段预览辅助、风险解释和文案辅助，不替代用户授权。

必须覆盖：
1. 模型注册表：
   - modelId
   - modelName
   - source
   - license
   - weightsOpen
   - deploymentMode
   - contextLength
   - supportedLanguages
   - prohibitedUseCases
   - dataRetention
   - securityReviewStatus
2. AI 服务模块：
   - Contract AI
   - Governance AI
   - DeFi Risk Explainer
   - Documentation QA
   - Customer Support Bot
   - Developer Prompt Assistant
3. RAG：
   - 文档接入
   - 分块策略
   - 向量索引
   - 权限过滤
   - 引用来源
   - 索引重建
4. 安全过滤：
   - 密钥检测
   - PII 检测
   - 隐私聊天明文默认拒绝
   - 隐私导出向导授权检查
   - 合同敏感字段脱敏
   - 上下文清除
   - 输出风险标签
5. 降级：
   - 模型不可用
   - 上下文过长
   - 权限不足
   - 推理超时
   - 引用缺失

输出格式：
1. AI 服务架构。
2. 模型注册表 schema。
3. 数据流与权限流。
4. RAG 管线。
5. 场景提示词模板。
6. 安全拦截规则。
7. 审计日志字段。
8. UI 状态。
9. 测试矩阵。
10. 验收标准。

阻断条件：
- AI 能看到或保存私钥、助记词、会话密钥。
- AI 默认读取隐私聊天明文或保存原文。
- AI 将隐私原文写入向量库、数据仓库、训练集、未脱敏崩溃日志。
- AI 输出可直接触发钱包签名或链上交易。
- 未授权合同原文发送到远程模型。
- 模型许可证未审查即进入核心链路。
- 国产/闭源模型成为不可替换核心依赖。
```
