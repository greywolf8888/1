# 文件说明

- 文件：`03_phase_prompts/phase-7-backend-ai-integration.md`
- 版本：v1.1
- 日期：2026-06-30
- 用途：Phase 7 后端服务与 AI 集成阶段任务提示词。

# Phase 7：后端服务与 AI 集成

```text
你正在执行 Vellum Ecosystem Phase 7：后端服务与 AI 集成。

阶段目标：
1. 设计后端服务边界：API、任务队列、索引器、对象存储、权限、审计、配置。
2. 设计 AI 服务层：模型注册、RAG、推理部署、脱敏、安全过滤、降级策略。
3. 设计 Web2 连接器：HR、ERP、OA、CRM、财务、物流、电子签/身份认证。
4. 建立后端对稳定币适配器、链抽象、取证证据包和前端状态机的支持。

必读输入：
- `03_应用落地方案/01_双版本聊天DApp_正式设计.md`
- `03_应用落地方案/02_通用合同存证系统_正式设计.md`
- `03_应用落地方案/04_治理_NFT_AI与跨平台_正式设计.md`
- `04_module_deep_prompts/02_MLS端到端加密实施方案提示词.md`
- `04_module_deep_prompts/04_AI与Web3集成方案提示词.md`（若不存在先创建）
- `05_financial_model/01_金融模型拓展性架构.md`

子 CLI 分工：
- 子 CLI-A：输出后端服务架构、API 边界、数据模型、任务队列和索引器规格。
- 子 CLI-B：输出 AI 模型注册、RAG、脱敏、安全过滤、Web2 连接器规格。
- 子 CLI-C：审查权限、隐私、AI 泄露、索引一致性、配置驱动适配器切换。

必须产出：
1. `09_documentation/phase-7-backend-service-architecture.md`
2. `09_documentation/phase-7-ai-service-and-rag-spec.md`
3. `09_documentation/phase-7-web2-connectors-spec.md`
4. `00_engine/memory/phase-records/phase-7-record.md`

后端必须覆盖：
- API Gateway、Auth、RBAC/ABAC、审计日志。
- Chain Adapter 服务、交易监听、确认数、链重组处理。
- Evidence Service、Contract Service、Chat Relay、NFT Service、DeFi Risk Service。
- Chat Relay 必须拆分隐私域和取证域：独立 API、数据库 schema、对象桶、缓存前缀、队列 topic、日志字段白名单和备份策略。
- 隐私域只处理中继密文 envelope、TTL、最小路由元数据、擦除回执；服务端不可解密，管理员不得解密。
- 隐私擦除必须覆盖数据库、对象存储、缓存、队列、推送脱敏、CDN/边缘缓存、索引、日志脱敏、崩溃日志、数据仓库进入口、备份保留和删除 SLA。
- 取证域必须支持取证证据包、RFC 3161 TSA、哈希规范化、CID 授权、核验链接、链重组恢复和出证包导出。
- Job Queue、幂等键、重试、死信队列。
- PostgreSQL、Redis、对象存储、IPFS/Arweave 固定、索引器。
- 配置中心：启用稳定币适配器、风险参数、链配置、AI 模型配置。

AI 必须覆盖：
- 模型注册表：名称、来源、许可证、部署方式、上下文长度、禁用场景。
- vLLM/Transformers 自托管推理。
- RAG 文档索引与权限隔离。
- 合同摘要、治理摘要、DeFi 风险解释、开发文档问答。
- 敏感字段拦截、脱敏、上下文清除、引用来源。
- AI 不默认读取隐私聊天明文，AI 不保存原文，不训练隐私原文，不绕过隐私导出向导。
- 模型不可用时降级到规则引擎或模板结果。

禁止：
- AI 读取私钥、助记词、会话密钥。
- AI 默认读取隐私聊天明文。
- AI 保存隐私原文、将隐私原文写入数据仓库或训练集。
- AI 输出直接改变链上状态，或不经人工确认自动触发链上动作。
- 隐私域数据进入不可删存储、IPFS、Arweave、公开 CDN、未脱敏崩溃日志或数据仓库。
- Web2 同步覆盖链上已锚定事实。
- 后端把密钥或生产配置写入文档。

验收标准：
- API 与任务均有幂等、重试、审计和错误码。
- 索引延迟和链重组不会造成假成功。
- AI 输出有引用来源和人工确认边界。
- 聊天隐私域、取证域和 AI 服务的权限边界可通过测试验证。
- 稳定币适配器可通过配置切换，核心业务服务不判断具体 USDT 地址。
```
