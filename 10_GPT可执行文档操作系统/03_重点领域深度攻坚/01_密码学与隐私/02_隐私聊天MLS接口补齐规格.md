# 隐私聊天 MLS 接口补齐规格

版本：v1.0
日期：2026-07-02
状态：Ready-for-Implementation

> 本文档为设计指导，实际上线前需专业密码学审查、安全审计和法律审查。本文档不承诺绝对安全、100% 隐私或绝对删除；删除仅覆盖平台可控范围。本文档不得用于生成真实私钥、助记词、API key 或生产配置。

## 0. 文档元数据

```yaml
doc_id: VLM-PRIVACY-002
level: L3-L5
status: Ready-for-Implementation
owners:
  - security
  - privacy
  - backend
  - client
depends_on:
  - 03_应用落地方案/01_双版本聊天DApp_正式设计.md
  - 10_GPT可执行文档操作系统/02_分层文档体系设计/04_全局接口错误码事件注册表.md
  - 10_GPT可执行文档操作系统/03_重点领域深度攻坚/01_密码学与隐私/01_MLS密钥管理与隐私擦除实施规格.md
  - 10_GPT可执行文档操作系统/04_测试与验证体系/01_全局测试金字塔安全测试与性能基准.md
blocks:
  - privacy-api-implementation
  - privacy-client-sdk
  - privacy-erasure-worker
last_reviewed: 2026-07-02
```

## 1. 模块概述

是什么：本规格补齐隐私聊天 MLS/E2EE 模块在真实编码前缺失的 REST API、客户端服务接口、数据库表、队列事件、错误码、审计动作、测试断言和运维指标。

做什么：

- 统一隐私域 API 前缀为 `/api/privacy/*`。
- 统一错误码为 `VLM_PRIVACY_*`。
- 定义设备、KeyPackage、密钥透明、会话、Commit、Envelope、Ack、Erasure 的可实现接口。
- 定义服务端只能处理密文 envelope、KeyPackage bytes、commit bytes 和最小路由元数据。
- 定义客户端必须负责 MLS 状态、明文处理、加解密、密钥销毁和设备验证 UI。

不做什么：

- 不规定某个 MLS 库的内部私有 API；编码前必须锁定 `OpenMLS`、`mls-rs` 或等价库版本并审查许可证。
- 不让服务端生成、保存或恢复 MLS 会话密钥、私钥、明文正文或明文附件。
- 不承诺阻止截图、拍照、恶意客户端保存、对方设备离线复制或平台不可控副本。
- 不把隐私消息写入链上、IPFS、Arweave、NFT 元数据、治理提案、AI 训练集或长期 BI。

在整体架构中的位置：

```text
Client MLS Engine
  -> /api/privacy devices/key-packages/conversations/commits/envelopes/erase
  -> privacy-api
  -> PostgreSQL privacy schema + Redis short TTL + privacy-erasure-worker
  -> object storage private temporary bucket
```

上游输入：

- 用户账户和租户身份。
- 客户端生成的设备公钥、Credential、KeyPackage、MLS Commit、密文 envelope。

下游输出：

- 设备状态、KeyPackage claim 结果、commit 同步结果、密文投递状态、擦除回执、脱敏审计事件。

## 2. 设计目标

| 目标 | 决策 | 理由 |
| --- | --- | --- |
| 可直接编码 | 给出 request/response/error/schema | 避免 GPT 生成互不兼容的接口 |
| 服务端不可解密 | API 不接受明文和会话密钥字段 | 保持隐私边界 |
| 多设备一致性 | Commit/Sync 独立接口 | 处理 epoch mismatch 和离线恢复 |
| KeyPackage 不被重复消费 | claim 使用事务和状态转换 | 防止并发加入破坏 MLS 安全属性 |
| 擦除可验证 | job + receipt + resource enum | 明确平台可控范围和部分失败 |
| 可审计但不泄露 | 审计动作只记录脱敏资源 ID 和结果 | 企业安全需要审计，不能泄露内容 |

关键权衡：

- 服务端只校验 envelope 元数据，不理解 MLS 明文内容；这会降低服务端反垃圾能力，但能维护端到端加密边界。
- 密钥透明先采用 append-only 应用日志接口，未来可替换为 Merkle tree 或外部透明日志；接口保留 `treeHead` 和 `inclusionProof` 字段。
- 擦除回执不声称“彻底删除”，只列出平台可控资源处理状态。

放弃方案：

- 放弃服务端代管会话密钥。
- 放弃隐私消息进入取证存储桶后再做删除。
- 放弃用普通聊天消息表复用隐私 envelope。

## 3. 核心概念

| 术语 | 精确定义 | 易混淆点 | 示例 |
| --- | --- | --- | --- |
| Privacy Device | 一个账户下的一台独立设备身份 | 不等同于账户钱包地址 | 手机 App、桌面 App |
| Device Credential | 账户、租户、设备公钥、有效期的签名凭证 | 不包含设备私钥 | `credentialBytes` |
| Device Verification | 用户确认设备身份的状态 | 不是服务端替用户信任设备 | QR、安全码、人工比对 |
| KeyPackage | MLS 加入前发布的预密钥包 | 必须短期有效或一次性消费 | `keyPackageBytes` |
| Key Transparency Entry | 设备密钥发布、吊销、轮换的 append-only 记录 | 不等于审计日志全文 | `entryType=key_package_published` |
| Privacy Conversation | 隐私模式会话元数据 | 不保存 MLS group secret | `conversationId` |
| MLS Commit | 客户端生成的 MLS 群状态更新 | 服务端只路由和持久化 bytes | add/remove/update |
| Privacy Envelope | MLS 加密后的消息载体 | 不含明文或会话密钥 | `ciphertext` |
| Ack | 投递、打开、解密失败等最小回执 | 不记录阅读内容 | `ackType=opened` |
| Erasure Job | 平台可控资源的删除任务 | 不保证平台外副本删除 | `jobId` |

## 4. 数据模型

### 4.1 通用字段约束

| 字段 | 类型 | 规则 |
| --- | --- | --- |
| `tenantId` | string | 企业场景必填；个人场景使用个人默认租户 |
| `actorId` | string | 当前登录主体，来自认证上下文，不信任客户端传入 |
| `accountId` | string | 用户账户 ID |
| `deviceId` | string | 服务端生成或客户端生成后服务端唯一校验；推荐 `dev_<random>` |
| `conversationId` | string | 隐私域专用，不得复用取证会话 ID |
| `messageId` | string | 客户端生成随机 ID，服务端唯一约束 |
| `idempotencyKey` | string | 格式 `privacy:<resourceId>:<action>:<clientNonce>` |
| `resourceVersion` | uint64 | 乐观并发控制，用于擦除和状态更新 |

禁止字段名：

- `plaintext`
- `plainText`
- `messageText`
- `content`
- `sessionKey`
- `privateKey`
- `mnemonic`
- `seedPhrase`
- `attachmentFileName`
- `cid`
- `ipfsHash`
- `arweaveId`

### 4.2 服务端表

| 表 | 字段 | 类型 | 必填 | 约束 | 说明 |
| --- | --- | --- | --- | --- | --- |
| `privacy_devices` | `tenant_id` | string | 是 | index | 租户隔离 |
|  | `account_id` | string | 是 | index | 设备归属账户 |
|  | `device_id` | string | 是 | unique | 设备 ID |
|  | `device_public_key` | bytes | 是 | not null | 长期设备公钥 |
|  | `credential_bytes` | bytes | 是 | not null | 可验证凭证，不含私钥 |
|  | `credential_expires_at` | timestamp | 是 | index | 到期后禁止发布 KeyPackage |
|  | `verification_state` | enum | 是 | unverified/verified/changed/revoked | 设备验证状态 |
|  | `revoked_at` | timestamp | 否 | nullable | 吊销时间 |
|  | `created_at` | timestamp | 是 | index | 创建时间 |
| `privacy_key_packages` | `key_package_id` | string | 是 | unique | KeyPackage ID |
|  | `tenant_id` | string | 是 | index | 租户隔离 |
|  | `account_id` | string | 是 | index | 账户 |
|  | `device_id` | string | 是 | index | 设备 |
|  | `key_package_bytes` | bytes | 是 | not null | MLS KeyPackage bytes，不含私钥 |
|  | `signature` | bytes | 是 | not null | 设备签名 |
|  | `status` | enum | 是 | active/claimed/consumed/revoked/expired | 生命周期 |
|  | `claimed_by_conversation_id` | string | 否 | nullable | 并发控制辅助 |
|  | `expires_at` | timestamp | 是 | index | 到期时间 |
| `privacy_transparency_entries` | `entry_id` | string | 是 | unique | append-only ID |
|  | `entry_type` | enum | 是 | device_created/key_package_published/key_package_claimed/device_verified/device_revoked | 透明日志类型 |
|  | `subject_device_id` | string | 是 | index | 被记录设备 |
|  | `payload_hash` | string | 是 | not null | 对公开 payload 的哈希 |
|  | `previous_entry_hash` | string | 否 | nullable | append-only 链接 |
|  | `tree_head` | string | 否 | nullable | 未来 Merkle tree 头 |
|  | `created_at` | timestamp | 是 | index | 写入时间 |
| `privacy_conversations` | `conversation_id` | string | 是 | unique | 隐私会话 ID |
|  | `tenant_id` | string | 是 | index | 租户隔离 |
|  | `creator_account_id` | string | 是 | index | 创建者 |
|  | `state` | enum | 是 | active/locked/erasing/closed | 会话元状态 |
|  | `current_epoch` | uint64 | 是 | index | 服务端已知最新 epoch |
|  | `ttl_policy_seconds` | uint32 | 是 | check > 0 | 默认 TTL |
|  | `created_at` | timestamp | 是 | index | 创建时间 |
| `privacy_conversation_members` | `conversation_id` | string | 是 | composite unique | 会话 |
|  | `account_id` | string | 是 | composite unique | 成员账户 |
|  | `device_id` | string | 是 | composite unique | 成员设备 |
|  | `member_state` | enum | 是 | invited/active/removed/revoked | 成员状态 |
|  | `joined_epoch` | uint64 | 是 | not null | 加入 epoch |
|  | `removed_epoch` | uint64 | 否 | nullable | 移除 epoch |
| `privacy_commits` | `commit_id` | string | 是 | unique | commit ID |
|  | `conversation_id` | string | 是 | index | 会话 |
|  | `from_epoch` | uint64 | 是 | index | 起始 epoch |
|  | `to_epoch` | uint64 | 是 | unique per conversation | 目标 epoch |
|  | `commit_type` | enum | 是 | create/add/remove/update/rotate | 类型 |
|  | `sender_device_id` | string | 是 | index | 提交设备 |
|  | `commit_bytes` | bytes | 是 | not null | MLS commit bytes |
|  | `welcome_bytes` | bytes | 否 | nullable | 新成员 welcome bytes |
|  | `created_at` | timestamp | 是 | index | 创建时间 |
| `privacy_envelopes` | `message_id` | string | 是 | unique | 消息 ID |
|  | `conversation_id` | string | 是 | index | 会话 |
|  | `sender_device_id` | string | 是 | index | 发送设备 |
|  | `epoch` | uint64 | 是 | index | MLS epoch |
|  | `ciphertext` | bytes | 是 | not null | MLS 密文 |
|  | `aad_hash` | string | 是 | not null | AAD 哈希，不存明文正文 |
|  | `ttl_expires_at` | timestamp | 是 | index | TTL 到期 |
|  | `delivery_state` | enum | 是 | queued/delivered/expired/erasing/erased | 投递状态 |
|  | `resource_version` | uint64 | 是 | not null | 擦除版本 |
|  | `created_at` | timestamp | 是 | index | 创建时间 |
| `privacy_envelope_acks` | `ack_id` | string | 是 | unique | 回执 ID |
|  | `message_id` | string | 是 | index | 消息 |
|  | `device_id` | string | 是 | index | 回执设备 |
|  | `ack_type` | enum | 是 | delivered/opened/decrypt_failed/erased | 回执类型 |
|  | `error_code` | string | 否 | nullable | 仅 decrypt_failed 可填 |
|  | `created_at` | timestamp | 是 | index | 时间 |
| `privacy_erasure_jobs` | `job_id` | string | 是 | unique | 擦除任务 ID |
|  | `message_id` | string | 是 | index | 目标消息 |
|  | `requested_by_account_id` | string | 是 | index | 请求者 |
|  | `resource_version` | uint64 | 是 | not null | 防误删版本 |
|  | `scope` | enum | 是 | local_hint/server_controlled/conversation_batch | 范围 |
|  | `status` | enum | 是 | queued/running/partial_failed/failed/completed | 状态 |
|  | `attempt_count` | uint32 | 是 | default 0 | 尝试次数 |
|  | `created_at` | timestamp | 是 | index | 创建时间 |
|  | `finished_at` | timestamp | 否 | nullable | 完成时间 |
| `privacy_erasure_receipts` | `receipt_id` | string | 是 | unique | 回执 ID |
|  | `job_id` | string | 是 | index | 任务 |
|  | `message_id` | string | 是 | index | 消息 |
|  | `resource_type` | enum | 是 | db/cache/object/queue/push/log/cdn/crash_report/warehouse/backup_marker | 资源 |
|  | `status` | enum | 是 | success/failed/not_applicable/pending_retention_expiry | 状态 |
|  | `provider_ref_hash` | string | 否 | nullable | provider 引用哈希，不写原始文件名 |
|  | `error_code` | string | 否 | nullable | 失败码 |
|  | `finished_at` | timestamp | 否 | nullable | 完成时间 |

### 4.3 索引与唯一性

| 表 | 索引 | 唯一 | 目的 |
| --- | --- | --- | --- |
| `privacy_devices` | `(tenant_id, account_id)` | `device_id` | 查询账户设备 |
| `privacy_key_packages` | `(device_id, status, expires_at)` | `key_package_id` | claim 可用包 |
| `privacy_transparency_entries` | `(subject_device_id, created_at)` | `entry_id` | 设备透明日志 |
| `privacy_conversation_members` | `(conversation_id, account_id, device_id)` | 同左 | 授权检查 |
| `privacy_commits` | `(conversation_id, to_epoch)` | 同左 | 防止 epoch 分叉 |
| `privacy_envelopes` | `(conversation_id, created_at)` | `message_id` | 拉取离线消息 |
| `privacy_erasure_jobs` | `(message_id, resource_version)` | 可按幂等键唯一 | 防重复擦除 |

### 4.4 保留与删除

| 数据 | 保留期 | 删除方式 | 例外 |
| --- | --- | --- | --- |
| `privacy_envelopes.ciphertext` | 到 `ttl_expires_at` 或擦除完成 | 删除或不可读化后保留 tombstone | 法律保留只可保留最小元数据，不能恢复明文 |
| `privacy_key_packages` | 到期后短期保留状态 | 删除 bytes，保留状态摘要 | 安全审计需要状态 |
| `privacy_commits` | 会话存在期间 | 保留 commit bytes 供同步 | 不含会话密钥 |
| `privacy_erasure_receipts` | 按隐私政策保留 | 保留回执元数据 | 不含内容 |
| `privacy_transparency_entries` | append-only | 不删除，只追加吊销记录 | 不含私钥或明文 |

## 5. 状态机

### 5.1 设备状态

```text
created
-> key_package_published
-> verified
-> active
-> changed
-> revoked
```

异常状态：

| 状态 | 触发条件 | 用户可见表现 | 恢复方式 |
| --- | --- | --- | --- |
| `unverified` | 新设备或 Credential 未人工确认 | 发送按钮禁用或二次确认 | 安全码、QR 或人工比对 |
| `changed` | 公钥、Credential 或透明日志不一致 | 阻断发送 | 重新验证或吊销 |
| `revoked` | 用户或管理员吊销设备 | 不再接收新 epoch | 新设备重新加入，不恢复历史 |

### 5.2 KeyPackage 状态

```text
active -> claimed -> consumed
active -> expired
active -> revoked
```

规则：

- `claim` 必须在单事务内把 `active` 改为 `claimed`。
- commit 成功发布后把 `claimed` 改为 `consumed`。
- commit 失败超过 10 分钟可由后台任务把 `claimed` 回收为 `active` 或 `expired`，具体取决于 `expires_at`。

### 5.3 Conversation/Commit 状态

```text
conversation active
  -> commit proposed by client
  -> commit accepted if from_epoch == current_epoch
  -> current_epoch = to_epoch
  -> members updated
```

异常状态：

| 状态 | 触发条件 | 处理 |
| --- | --- | --- |
| `epoch_mismatch` | `fromEpoch` 小于或大于服务端当前 epoch | 返回 `VLM_PRIVACY_EPOCH_MISMATCH`，客户端调用 sync |
| `commit_conflict` | 同一 `toEpoch` 已存在不同 commit | 返回 `VLM_PRIVACY_COMMIT_CONFLICT`，人工审计 |
| `device_revoked` | 发送设备已吊销 | 返回 `VLM_PRIVACY_DEVICE_REVOKED` |

### 5.4 Envelope 状态

```text
queued -> delivered -> opened -> erasing -> erased
queued -> expired -> erased
queued -> decrypt_failed
```

服务端不得因 `decrypt_failed` 请求明文或密钥。

### 5.5 Erasure 状态

```text
queued -> running -> completed
queued -> running -> partial_failed -> running -> completed
queued -> running -> failed
```

`partial_failed` 必须返回资源级失败回执，UI 不得显示“彻底删除”。

## 6. 接口规范

### 6.1 通用响应格式

成功：

```json
{
  "ok": true,
  "data": {},
  "requestId": "req_example",
  "serverTime": "2026-07-02T00:00:00Z"
}
```

失败：

```json
{
  "ok": false,
  "error": {
    "code": "VLM_PRIVACY_EPOCH_MISMATCH",
    "message": "正在同步密钥状态",
    "retryable": true,
    "details": {
      "serverEpoch": 12
    }
  },
  "requestId": "req_example",
  "serverTime": "2026-07-02T00:00:00Z"
}
```

错误响应禁止包含明文、私钥、会话密钥、完整附件名、CID、链上字段或完整参与方画像。

### 6.2 API 总览

| 名称 | 方法与路径 | 权限 | 幂等 | 事件 |
| --- | --- | --- | --- | --- |
| 注册设备 | `POST /api/privacy/devices` | authenticated | 是 | `PrivacyDeviceRegistered` |
| 查询设备 | `GET /api/privacy/devices` | self/member policy | 否 | 无 |
| 验证设备 | `POST /api/privacy/devices/{deviceId}/verify` | self or allowed admin metadata only | 是 | `PrivacyDeviceVerified` |
| 吊销设备 | `POST /api/privacy/devices/{deviceId}/revoke` | self or tenant security admin | 是 | `PrivacyDeviceRevoked` |
| 发布 KeyPackage | `POST /api/privacy/key-packages` | device owner | 是 | `PrivacyKeyPackagePublished` |
| 领取 KeyPackage | `POST /api/privacy/key-packages:claim` | conversation creator/member manager | 是 | `PrivacyKeyPackageClaimed` |
| 拉取透明日志 | `GET /api/privacy/key-transparency/entries` | authenticated | 否 | 无 |
| 创建隐私会话 | `POST /api/privacy/conversations` | authenticated | 是 | `PrivacyConversationCreated` |
| 发布 Commit | `POST /api/privacy/conversations/{conversationId}/commits` | active member device | 是 | `PrivacyCommitPublished` |
| 拉取 Commit | `GET /api/privacy/conversations/{conversationId}/commits` | active member device | 否 | 无 |
| 同步会话 | `GET /api/privacy/conversations/{conversationId}/sync` | active member device | 否 | 无 |
| 投递密文 | `POST /api/privacy/envelopes` | active member device | 是 | `PrivacyEnvelopeCreated` |
| 拉取密文 | `GET /api/privacy/conversations/{conversationId}/envelopes` | active member device | 否 | 无 |
| 发送回执 | `POST /api/privacy/envelopes/{messageId}/ack` | recipient device | 是 | `PrivacyEnvelopeAcked` |
| 请求擦除 | `POST /api/privacy/erase` | sender/recipient by policy | 是 | `PrivacyErasureRequested` |
| 查询擦除 | `GET /api/privacy/erase/{jobId}` | requester/member by policy | 否 | 无 |
| 重试擦除 | `POST /api/privacy/erase/{jobId}:retry` | requester or ops with policy | 是 | `PrivacyErasureRetryScheduled` |
| 查询隐私审计 | `GET /api/privacy/audit` | tenant auditor | 否 | 无 |

### 6.3 注册设备

`POST /api/privacy/devices`

Request：

```json
{
  "accountId": "acct_example",
  "devicePublicKey": "base64url_public_key_bytes",
  "credentialBytes": "base64url_credential_bytes",
  "credentialSignature": "base64url_signature",
  "deviceLabelHash": "sha256:v1:label_hash",
  "idempotencyKey": "privacy:acct_example:register-device:nonce"
}
```

Response：

```json
{
  "deviceId": "dev_example",
  "verificationState": "unverified",
  "credentialExpiresAt": "2026-07-09T00:00:00Z",
  "transparencyEntryId": "kte_example"
}
```

服务端校验：

1. `actorId` 必须能操作 `accountId`。
2. `devicePublicKey`、`credentialBytes`、`credentialSignature` 格式合法。
3. Credential 绑定 `tenantId/accountId/devicePublicKey/expiresAt`。
4. 不接受私钥、助记词、会话密钥字段。

错误码：

- `VLM_PRIVACY_DEVICE_CREDENTIAL_INVALID`
- `VLM_PRIVACY_DEVICE_ALREADY_EXISTS`
- `VLM_COMMON_IDEMPOTENCY_CONFLICT`

### 6.4 查询设备

`GET /api/privacy/devices?accountId=acct_example&includeRevoked=false`

Response：

```json
{
  "devices": [
    {
      "deviceId": "dev_example",
      "accountId": "acct_example",
      "devicePublicKey": "base64url_public_key_bytes",
      "verificationState": "verified",
      "credentialExpiresAt": "2026-07-09T00:00:00Z",
      "lastTransparencyEntryId": "kte_example"
    }
  ]
}
```

禁止返回：

- 设备私钥。
- 设备本地安全区引用。
- 完整设备名、推送 token 或可识别硬件序列号。

### 6.5 验证设备

`POST /api/privacy/devices/{deviceId}/verify`

Request：

```json
{
  "verificationMethod": "qr_code",
  "verificationCodeHash": "sha256:v1:code_hash",
  "verifiedAtClient": "2026-07-02T00:00:00Z",
  "idempotencyKey": "privacy:dev_example:verify:nonce"
}
```

Response：

```json
{
  "deviceId": "dev_example",
  "verificationState": "verified",
  "transparencyEntryId": "kte_example"
}
```

规则：

- 服务端只记录验证元数据和哈希，不记录安全码原文。
- 企业管理员不得替用户绕过隐私会话设备验证；管理员只能触发“需要重新验证”或吊销。

错误码：

- `VLM_PRIVACY_DEVICE_NOT_FOUND`
- `VLM_PRIVACY_DEVICE_REVOKED`
- `VLM_AUTH_PERMISSION_DENIED`

### 6.6 吊销设备

`POST /api/privacy/devices/{deviceId}/revoke`

Request：

```json
{
  "reason": "lost_device",
  "affectedConversationIds": ["conv_example"],
  "idempotencyKey": "privacy:dev_example:revoke:nonce"
}
```

Response：

```json
{
  "deviceId": "dev_example",
  "verificationState": "revoked",
  "mustPublishRemoveCommits": ["conv_example"],
  "transparencyEntryId": "kte_example"
}
```

客户端后续必须：

1. 对每个 `mustPublishRemoveCommits` 生成 MLS Remove commit。
2. 调用 `POST /api/privacy/conversations/{conversationId}/commits`。
3. 在 commit 成功前阻断该会话新消息发送或显示风险状态。

错误码：

- `VLM_PRIVACY_DEVICE_NOT_FOUND`
- `VLM_PRIVACY_DEVICE_REVOKED`
- `VLM_AUTH_PERMISSION_DENIED`

### 6.7 发布 KeyPackage

`POST /api/privacy/key-packages`

Request：

```json
{
  "deviceId": "dev_example",
  "keyPackageBytes": "base64url_mls_key_package",
  "signature": "base64url_device_signature",
  "expiresAt": "2026-07-03T00:00:00Z",
  "idempotencyKey": "privacy:dev_example:publish-key-package:nonce"
}
```

Response：

```json
{
  "keyPackageId": "kp_example",
  "status": "active",
  "expiresAt": "2026-07-03T00:00:00Z",
  "transparencyEntryId": "kte_example"
}
```

规则：

- `expiresAt` 不得超过服务端配置的最大 KeyPackage TTL，初始建议 24 小时。
- 设备必须是 `verified` 或用户显式允许的 `unverified` 受限状态；生产默认要求 `verified`。
- `keyPackageBytes` 不得重复发布为 active。

错误码：

- `VLM_PRIVACY_KEY_PACKAGE_INVALID`
- `VLM_PRIVACY_KEY_PACKAGE_EXPIRED`
- `VLM_PRIVACY_DEVICE_UNVERIFIED`
- `VLM_PRIVACY_DEVICE_REVOKED`

### 6.8 领取 KeyPackage

`POST /api/privacy/key-packages:claim`

Request：

```json
{
  "accountId": "acct_recipient",
  "deviceId": "dev_recipient",
  "conversationId": "conv_example",
  "idempotencyKey": "privacy:conv_example:claim-key-package:nonce"
}
```

Response：

```json
{
  "keyPackageId": "kp_example",
  "accountId": "acct_recipient",
  "deviceId": "dev_recipient",
  "keyPackageBytes": "base64url_mls_key_package",
  "credentialBytes": "base64url_credential_bytes",
  "devicePublicKey": "base64url_public_key_bytes",
  "transparencyEntryId": "kte_example",
  "expiresAt": "2026-07-03T00:00:00Z"
}
```

并发规则：

```text
begin transaction
  select first active key_package
    where device_id = request.deviceId
      and expires_at > now()
    for update skip locked
  if none: return VLM_PRIVACY_KEY_PACKAGE_NOT_AVAILABLE
  update status = claimed, claimed_by_conversation_id = request.conversationId
  insert transparency entry key_package_claimed
commit
```

错误码：

- `VLM_PRIVACY_KEY_PACKAGE_NOT_AVAILABLE`
- `VLM_PRIVACY_KEY_PACKAGE_EXPIRED`
- `VLM_PRIVACY_DEVICE_REVOKED`
- `VLM_AUTH_PERMISSION_DENIED`

### 6.9 拉取密钥透明日志

`GET /api/privacy/key-transparency/entries?accountId=acct_example&afterEntryId=kte_prev&limit=100`

Response：

```json
{
  "entries": [
    {
      "entryId": "kte_example",
      "entryType": "key_package_published",
      "subjectDeviceId": "dev_example",
      "payloadHash": "sha256:v1:payload_hash",
      "previousEntryHash": "sha256:v1:prev_hash",
      "treeHead": "optional_tree_head",
      "inclusionProof": [],
      "createdAt": "2026-07-02T00:00:00Z"
    }
  ],
  "nextCursor": "kte_next"
}
```

客户端验证：

1. 检查 entry 链或 inclusion proof 连续。
2. 检查 `subjectDeviceId` 与设备列表一致。
3. 检查 KeyPackage 对应设备签名和 Credential。
4. 检查 revoked 后不再接受该设备新 KeyPackage。

错误码：

- `VLM_PRIVACY_TRANSPARENCY_LOG_INCONSISTENT`
- `VLM_COMMON_VALIDATION_FAILED`

### 6.10 创建隐私会话

`POST /api/privacy/conversations`

Request：

```json
{
  "clientConversationId": "conv_client_random",
  "memberDeviceIds": ["dev_sender", "dev_recipient"],
  "initialEpoch": 0,
  "initialCommitBytes": "base64url_mls_commit_or_group_info",
  "ttlPolicySeconds": 3600,
  "idempotencyKey": "privacy:conv_client_random:create-conversation:nonce"
}
```

Response：

```json
{
  "conversationId": "conv_example",
  "state": "active",
  "currentEpoch": 0,
  "createdAt": "2026-07-02T00:00:00Z"
}
```

规则：

- 服务端不创建 MLS group secret。
- `initialCommitBytes` 仅用于成员同步，不得含明文或私钥。
- `memberDeviceIds` 必须属于可见账户，且不含 revoked 设备。

错误码：

- `VLM_PRIVACY_DEVICE_UNVERIFIED`
- `VLM_PRIVACY_DEVICE_REVOKED`
- `VLM_COMMON_VALIDATION_FAILED`

### 6.11 发布 MLS Commit

`POST /api/privacy/conversations/{conversationId}/commits`

Request：

```json
{
  "commitId": "commit_example",
  "fromEpoch": 3,
  "toEpoch": 4,
  "commitType": "remove",
  "senderDeviceId": "dev_sender",
  "commitBytes": "base64url_mls_commit",
  "welcomeBytes": null,
  "affectedDeviceIds": ["dev_removed"],
  "idempotencyKey": "privacy:conv_example:commit:nonce"
}
```

Response：

```json
{
  "commitId": "commit_example",
  "conversationId": "conv_example",
  "currentEpoch": 4,
  "accepted": true
}
```

服务端校验：

1. `senderDeviceId` 是会话 active member。
2. `fromEpoch == privacy_conversations.current_epoch`。
3. `toEpoch == fromEpoch + 1`，除非后续版本明确定义批量 commit。
4. `commitId` 幂等一致。
5. `affectedDeviceIds` 不含跨租户设备。

成员状态更新：

| `commitType` | 更新 |
| --- | --- |
| `add` | 新设备 `member_state=active`，`joined_epoch=toEpoch`，对应 KeyPackage `consumed` |
| `remove` | 目标设备 `member_state=removed`，`removed_epoch=toEpoch` |
| `update` | 推进 epoch，不改成员 |
| `rotate` | 推进 epoch，记录轮换原因到脱敏审计 |

错误码：

- `VLM_PRIVACY_EPOCH_MISMATCH`
- `VLM_PRIVACY_COMMIT_CONFLICT`
- `VLM_PRIVACY_DEVICE_REVOKED`
- `VLM_PRIVACY_CONVERSATION_NOT_FOUND`

### 6.12 拉取 Commit

`GET /api/privacy/conversations/{conversationId}/commits?afterEpoch=3&limit=50`

Response：

```json
{
  "commits": [
    {
      "commitId": "commit_example",
      "fromEpoch": 3,
      "toEpoch": 4,
      "commitType": "remove",
      "senderDeviceId": "dev_sender",
      "commitBytes": "base64url_mls_commit",
      "welcomeBytes": null,
      "createdAt": "2026-07-02T00:00:00Z"
    }
  ],
  "currentEpoch": 4,
  "nextCursor": null
}
```

规则：

- 被移除设备只能拉取到 `removed_epoch` 之前允许的 commit；不得拉取移除后的新 epoch 材料。
- 新加入设备只能获得 `welcomeBytes` 和加入后 commit。

### 6.13 同步会话

`GET /api/privacy/conversations/{conversationId}/sync?knownEpoch=3&deviceId=dev_example`

Response：

```json
{
  "conversationId": "conv_example",
  "serverEpoch": 4,
  "deviceMemberState": "active",
  "requiredActions": ["pull_commits", "retry_pending_envelopes"],
  "commitCursor": "epoch:3",
  "envelopeCursor": "msg_cursor"
}
```

客户端算法：

```text
if send returns VLM_PRIVACY_EPOCH_MISMATCH:
  call sync(conversationId, knownEpoch)
  if requiredActions contains pull_commits:
    GET commits after knownEpoch
    apply commits locally in order
  retry original send once with new epoch
  if retry fails again:
    show key state error and stop
```

### 6.14 投递密文 Envelope

`POST /api/privacy/envelopes`

Request：

```json
{
  "messageId": "msg_example",
  "conversationId": "conv_example",
  "senderDeviceId": "dev_sender",
  "epoch": 4,
  "ciphertext": "base64url_mls_ciphertext",
  "aad": {
    "conversationId": "conv_example",
    "messageId": "msg_example",
    "senderDeviceId": "dev_sender",
    "epoch": 4,
    "ttlExpiresAt": "2026-07-02T01:00:00Z"
  },
  "attachmentRefs": [
    {
      "attachmentId": "att_random",
      "encryptedObjectRefHash": "sha256:v1:object_ref_hash",
      "sizeBytes": 1024,
      "mimeType": "application/octet-stream"
    }
  ],
  "ttlExpiresAt": "2026-07-02T01:00:00Z",
  "idempotencyKey": "privacy:msg_example:create-envelope:nonce"
}
```

Response：

```json
{
  "messageId": "msg_example",
  "deliveryState": "queued",
  "resourceVersion": 1,
  "serverAcceptedAt": "2026-07-02T00:00:00Z"
}
```

服务端校验：

- `epoch == conversation.current_epoch`。
- `senderDeviceId` 是 active member。
- `ttlExpiresAt` 不超过会话策略上限。
- `ciphertext` 大小不超过配置。
- `attachmentRefs` 不含文件名、CID、IPFS、Arweave 或公开 URL。
- `aad` 只用于计算 `aad_hash`；服务端可存最小 AAD 元数据，不存明文正文。

错误码：

- `VLM_PRIVACY_EPOCH_MISMATCH`
- `VLM_PRIVACY_MESSAGE_REPLAYED`
- `VLM_PRIVACY_TTL_INVALID`
- `VLM_PRIVACY_FORBIDDEN_STORAGE_TARGET`

### 6.15 拉取密文 Envelope

`GET /api/privacy/conversations/{conversationId}/envelopes?deviceId=dev_example&afterCursor=cursor&limit=50`

Response：

```json
{
  "envelopes": [
    {
      "messageId": "msg_example",
      "conversationId": "conv_example",
      "senderDeviceId": "dev_sender",
      "epoch": 4,
      "ciphertext": "base64url_mls_ciphertext",
      "aadHash": "sha256:v1:aad_hash",
      "attachmentRefs": [],
      "ttlExpiresAt": "2026-07-02T01:00:00Z",
      "resourceVersion": 1,
      "createdAt": "2026-07-02T00:00:00Z"
    }
  ],
  "nextCursor": "cursor_next"
}
```

规则：

- `ttlExpiresAt <= now()` 的 envelope 不再返回，转入擦除或过期处理。
- 被移除设备不得拉取 `removed_epoch` 之后的 envelope。
- 服务端不根据 envelope 内容做全文搜索。

### 6.16 发送回执

`POST /api/privacy/envelopes/{messageId}/ack`

Request：

```json
{
  "deviceId": "dev_recipient",
  "ackType": "opened",
  "clientObservedAt": "2026-07-02T00:00:10Z",
  "errorCode": null,
  "idempotencyKey": "privacy:msg_example:ack-opened:nonce"
}
```

Response：

```json
{
  "ackId": "ack_example",
  "messageId": "msg_example",
  "ackType": "opened"
}
```

允许的 `ackType`：

- `delivered`
- `opened`
- `decrypt_failed`
- `erased`

`decrypt_failed` 只能使用以下 `errorCode`：

- `VLM_PRIVACY_DECRYPT_FAILED`
- `VLM_PRIVACY_EPOCH_MISMATCH`
- `VLM_PRIVACY_DEVICE_REVOKED`

### 6.17 请求擦除

`POST /api/privacy/erase`

Request：

```json
{
  "messageId": "msg_example",
  "resourceVersion": 1,
  "scope": "server_controlled",
  "reason": "ttl_expired",
  "idempotencyKey": "privacy:msg_example:erase:nonce"
}
```

Response：

```json
{
  "jobId": "erase_job_example",
  "messageId": "msg_example",
  "status": "queued",
  "acceptedResourceTypes": ["db", "cache", "object", "queue", "push", "log", "cdn", "crash_report", "warehouse", "backup_marker"]
}
```

规则：

- `resourceVersion` 必须匹配，防止误删新版本资源。
- 已本地擦除后不得要求客户端上传明文用于“确认”。
- 擦除请求只覆盖平台可控资源；UI 必须说明局限。

错误码：

- `VLM_PRIVACY_ERASURE_NOT_FOUND`
- `VLM_PRIVACY_ERASURE_VERSION_CONFLICT`
- `VLM_PRIVACY_ERASURE_ALREADY_RUNNING`

### 6.18 查询擦除

`GET /api/privacy/erase/{jobId}`

Response：

```json
{
  "jobId": "erase_job_example",
  "messageId": "msg_example",
  "status": "partial_failed",
  "receipts": [
    {
      "receiptId": "receipt_db",
      "resourceType": "db",
      "status": "success",
      "finishedAt": "2026-07-02T00:01:00Z"
    },
    {
      "receiptId": "receipt_backup",
      "resourceType": "backup_marker",
      "status": "pending_retention_expiry",
      "finishedAt": null
    }
  ]
}
```

### 6.19 重试擦除

`POST /api/privacy/erase/{jobId}:retry`

Request：

```json
{
  "resourceTypes": ["object", "cdn"],
  "idempotencyKey": "privacy:erase_job_example:retry:nonce"
}
```

Response：

```json
{
  "jobId": "erase_job_example",
  "status": "queued",
  "retryAttempt": 2
}
```

错误码：

- `VLM_PRIVACY_ERASURE_JOB_UNKNOWN`
- `VLM_PRIVACY_ERASURE_RETRY_LIMIT_EXCEEDED`
- `VLM_AUTH_PERMISSION_DENIED`

### 6.20 查询隐私审计

`GET /api/privacy/audit?conversationId=conv_example&from=2026-07-02T00:00:00Z&to=2026-07-03T00:00:00Z`

Response：

```json
{
  "events": [
    {
      "auditAction": "privacy.message.erase",
      "actorId": "acct_example",
      "resourceId": "msg_example",
      "result": "success",
      "createdAt": "2026-07-02T00:00:00Z"
    }
  ],
  "nextCursor": null
}
```

审计查询不得返回：

- 明文、密文正文、附件原名、完整推送 token、设备私钥、会话密钥。

## 7. 客户端服务接口

语言无关接口名：

```text
IPrivacyDeviceService
  registerDevice(accountId, devicePublicKey, credentialBytes, credentialSignature) -> DeviceRegistrationResult
  listDevices(accountId) -> PrivacyDevice[]
  verifyDevice(deviceId, verificationMethod, verificationCodeHash) -> PrivacyDevice
  revokeDevice(deviceId, reason) -> DeviceRevocationResult

IPrivacyKeyPackageService
  publishKeyPackage(deviceId, keyPackageBytes, signature, expiresAt) -> KeyPackagePublishResult
  claimKeyPackage(accountId, deviceId, conversationId) -> ClaimedKeyPackage
  fetchTransparencyEntries(accountId, afterEntryId) -> TransparencyEntryPage

IPrivacyConversationService
  createConversation(memberDeviceIds, initialCommitBytes, ttlPolicySeconds) -> PrivacyConversation
  publishCommit(conversationId, commit) -> CommitPublishResult
  pullCommits(conversationId, afterEpoch) -> CommitPage
  syncConversation(conversationId, knownEpoch, deviceId) -> ConversationSyncResult

IPrivacyEnvelopeService
  sendEnvelope(envelope) -> EnvelopeSendResult
  pullEnvelopes(conversationId, deviceId, cursor) -> EnvelopePage
  ackEnvelope(messageId, ackType, errorCode) -> EnvelopeAck

IPrivacyErasureService
  eraseLocalMessage(messageId) -> LocalEraseReceipt
  requestRemoteErasure(messageId, resourceVersion, scope, reason) -> ErasureJob
  getErasureJob(jobId) -> ErasureJobWithReceipts
  retryErasure(jobId, resourceTypes) -> ErasureJob
```

TypeScript DTO 约束示例：

```ts
type PrivacyErrorCode =
  | "VLM_PRIVACY_EPOCH_MISMATCH"
  | "VLM_PRIVACY_KEY_PACKAGE_NOT_AVAILABLE"
  | "VLM_PRIVACY_DECRYPT_FAILED";

type EnvelopeAckType = "delivered" | "opened" | "decrypt_failed" | "erased";

interface CreateEnvelopeRequest {
  messageId: string;
  conversationId: string;
  senderDeviceId: string;
  epoch: number;
  ciphertext: string;
  aad: {
    conversationId: string;
    messageId: string;
    senderDeviceId: string;
    epoch: number;
    ttlExpiresAt: string;
  };
  attachmentRefs: Array<{
    attachmentId: string;
    encryptedObjectRefHash: string;
    sizeBytes: number;
    mimeType: "application/octet-stream";
  }>;
  ttlExpiresAt: string;
  idempotencyKey: string;
}
```

实现注意：

- `number` 不能安全表示大于 `2^53 - 1` 的 epoch；如果实现可能超过该范围，SDK 必须使用 string 或 BigInt。
- 客户端日志不得打印 DTO 原文；必须用敏感字段红线扫描。

## 8. 核心算法

### 8.1 发送隐私消息

```text
function sendPrivacyMessage(conversationId, plaintext, ttlSeconds):
  assert currentConversation.mode == "privacy"
  assert plaintext never enters application logger

  device = loadLocalDeviceIdentity()
  groupState = loadEncryptedMlsGroupState(conversationId)
  sync = api.syncConversation(conversationId, groupState.epoch, device.deviceId)

  if sync.serverEpoch > groupState.epoch:
    commits = api.pullCommits(conversationId, groupState.epoch)
    groupState = applyCommitsInOrder(groupState, commits)

  assert all active recipient devices are verified or user explicitly accepted risk
  aad = buildAad(conversationId, messageId, device.deviceId, groupState.epoch, ttlExpiresAt)
  ciphertext = mlsEncrypt(groupState, plaintext, aad)
  zeroize plaintext buffer where platform allows

  response = api.sendEnvelope({
    messageId,
    conversationId,
    senderDeviceId: device.deviceId,
    epoch: groupState.epoch,
    ciphertext,
    aad,
    ttlExpiresAt,
    idempotencyKey
  })

  if response.error == VLM_PRIVACY_EPOCH_MISMATCH:
    sync once and retry once
  if retry fails:
    block send and show key state error
```

### 8.2 加人

```text
function addDeviceToConversation(conversationId, accountId, deviceId):
  device = api.getDevice(deviceId)
  verify transparency entries for device
  claimed = api.claimKeyPackage(accountId, deviceId, conversationId)
  verify KeyPackage signature and credential

  groupState = loadGroupState(conversationId)
  commit = mlsCreateAddCommit(groupState, claimed.keyPackageBytes)
  api.publishCommit(conversationId, {
    fromEpoch: groupState.epoch,
    toEpoch: groupState.epoch + 1,
    commitType: "add",
    commitBytes: commit.bytes,
    welcomeBytes: commit.welcomeBytes,
    affectedDeviceIds: [deviceId]
  })
  persist new groupState
```

### 8.3 踢人或吊销设备

```text
function removeDeviceFromConversation(conversationId, deviceId, reason):
  groupState = loadGroupState(conversationId)
  commit = mlsCreateRemoveCommit(groupState, deviceId)
  result = api.publishCommit(conversationId, {
    fromEpoch: groupState.epoch,
    toEpoch: groupState.epoch + 1,
    commitType: "remove",
    commitBytes: commit.bytes,
    affectedDeviceIds: [deviceId]
  })
  if result.accepted:
    persist new groupState
    block removed device from future envelope delivery
```

### 8.4 擦除 worker

```text
function runErasureJob(jobId):
  job = loadJobForUpdate(jobId)
  if job.status in ["completed", "running"] and idempotentDuplicate:
    return existing receipts

  mark job running
  for resourceType in configuredResourceTypes:
    try:
      eraseResource(resourceType, job.messageId, job.resourceVersion)
      insert receipt success
    catch retryableError:
      insert receipt failed with error code
    catch notApplicable:
      insert receipt not_applicable

  if any failed:
    mark job partial_failed or failed
  else:
    mark envelope erased
    mark job completed
```

### 8.5 边界条件

| 条件 | 处理 |
| --- | --- |
| KeyPackage claim 后 commit 失败 | 后台回收 claimed 包或过期；记录审计 |
| 同一 messageId 重发且幂等请求一致 | 返回原 deliveryState |
| 同一 messageId 重发但 payload hash 不同 | `VLM_COMMON_IDEMPOTENCY_CONFLICT` |
| envelope 到期但客户端离线 | 不再返回 envelope；擦除 job 后台执行 |
| 被移除设备请求拉取新消息 | `VLM_AUTH_PERMISSION_DENIED` 或空列表，记录安全事件 |
| 透明日志不连续 | 阻断建群或加人，要求重新同步 |
| 擦除部分失败 | UI 展示资源级失败，允许重试，不恢复明文 |

## 9. 错误处理

| 错误码 | HTTP | 含义 | 可重试 | 用户提示 |
| --- | ---: | --- | --- | --- |
| `VLM_PRIVACY_DEVICE_CREDENTIAL_INVALID` | 400 | 设备凭证无效 | 否 | 设备身份验证失败 |
| `VLM_PRIVACY_DEVICE_ALREADY_EXISTS` | 409 | 设备已注册 | 否 | 设备已存在 |
| `VLM_PRIVACY_DEVICE_NOT_FOUND` | 404 | 设备不存在 | 否 | 设备不存在 |
| `VLM_PRIVACY_DEVICE_UNVERIFIED` | 409 | 设备未验证 | 否/用户处理 | 请先验证设备 |
| `VLM_PRIVACY_DEVICE_REVOKED` | 403/409 | 设备已吊销 | 否 | 设备已失效 |
| `VLM_PRIVACY_KEY_PACKAGE_INVALID` | 400 | KeyPackage 格式或签名无效 | 否 | 设备密钥包无效 |
| `VLM_PRIVACY_KEY_PACKAGE_EXPIRED` | 409 | KeyPackage 已过期 | 是 | 对方设备密钥已过期 |
| `VLM_PRIVACY_KEY_PACKAGE_NOT_AVAILABLE` | 409 | 无可用 KeyPackage | 是 | 对方设备密钥不可用 |
| `VLM_PRIVACY_TRANSPARENCY_LOG_INCONSISTENT` | 409 | 透明日志不一致 | 是/人工 | 设备密钥记录异常 |
| `VLM_PRIVACY_CONVERSATION_NOT_FOUND` | 404 | 会话不存在 | 否 | 会话不存在 |
| `VLM_PRIVACY_EPOCH_MISMATCH` | 409 | epoch 不一致 | 是 | 正在同步密钥状态 |
| `VLM_PRIVACY_COMMIT_CONFLICT` | 409 | commit 冲突或分叉 | 否/人工 | 密钥状态冲突 |
| `VLM_PRIVACY_MESSAGE_REPLAYED` | 409 | 消息重放 | 否 | 消息已处理 |
| `VLM_PRIVACY_DECRYPT_FAILED` | 422 | 客户端解密失败回执 | 否 | 此设备无法解密 |
| `VLM_PRIVACY_TTL_INVALID` | 400 | TTL 不合法 | 否 | 消息有效期无效 |
| `VLM_PRIVACY_FORBIDDEN_STORAGE_TARGET` | 422 | 附件或字段指向禁止存储 | 否 | 隐私内容不能进入公开或永久存储 |
| `VLM_PRIVACY_ERASURE_NOT_FOUND` | 404 | 擦除目标不存在 | 否 | 清理目标不存在 |
| `VLM_PRIVACY_ERASURE_VERSION_CONFLICT` | 409 | 擦除版本冲突 | 否 | 清理状态已变化 |
| `VLM_PRIVACY_ERASURE_ALREADY_RUNNING` | 409 | 擦除已在执行 | 是 | 清理正在进行 |
| `VLM_PRIVACY_ERASURE_JOB_UNKNOWN` | 404 | 擦除任务不存在 | 否 | 清理任务不存在 |
| `VLM_PRIVACY_ERASURE_RETRY_LIMIT_EXCEEDED` | 429 | 重试次数超限 | 人工 | 清理重试次数过多 |
| `VLM_PRIVACY_AI_CONTEXT_FORBIDDEN` | 403 | AI 请求隐私上下文被拒绝 | 否 | AI 无权读取隐私内容 |

## 10. 安全边界

### 10.1 资产与攻击面

| 资产 | 攻击面 | 影响 |
| --- | --- | --- |
| 设备私钥 | 客户端本地存储、崩溃日志 | 设备被冒充 |
| KeyPackage | 服务端替换、重复消费、过期包 | MITM 或加人失败 |
| MLS group state | 客户端持久化、备份 | 历史消息泄露 |
| 密文 envelope | 服务端数据库、缓存、对象存储 | 元数据泄露、重放 |
| 擦除回执 | 审计日志、导出 | 泄露资源关系 |
| 透明日志 | 服务端篡改、回滚 | 静默换钥 |

### 10.2 Top 风险

| 风险 | 攻击路径 | 防护措施 | 验证方法 | 局限性 |
| --- | --- | --- | --- | --- |
| 服务端静默替换 KeyPackage | 返回攻击者 KeyPackage | Credential 验签、透明日志、设备安全码 | 篡改 KeyPackage 集成测试 | 用户忽略验证提示仍有风险 |
| KeyPackage 重复消费 | 并发 claim 同一包 | `for update skip locked` 或等价事务 | 并发 claim 测试 | 依赖数据库隔离级别 |
| 旧设备继续读新消息 | 吊销后未发布 remove commit | revoke 返回 `mustPublishRemoveCommits` | 设备吊销 E2E | 恶意设备可保存旧明文 |
| Epoch 分叉 | 两个 commit 写同一 toEpoch | 唯一索引和 conflict 错误 | commit conflict 测试 | 离线客户端需同步恢复 |
| 消息重放 | 重投旧 envelope | `messageId` 唯一、MLS 序号 | replay 测试 | 服务端不解析 MLS 内部序号 |
| 明文进入日志 | DTO/error 打印 | 日志字段白名单、DLP CI | 日志扫描 | 第三方 SDK 需审查 |
| 附件进入永久存储 | 传入 CID/IPFS URL | schema 禁止字段和存储策略 | 存储策略测试 | 用户手动外传不可控 |
| AI 越权读取 | RAG 请求隐私上下文 | 默认拒绝、`VLM_PRIVACY_AI_CONTEXT_FORBIDDEN` | AI 权限测试 | 本地用户授权处理需单独审查 |
| 擦除误删 | messageId 冲突或版本旧 | `resourceVersion` 和幂等键 | 版本冲突测试 | 平台外副本不可删除 |
| 透明日志回滚 | 服务端返回旧日志视图 | previous hash/tree head 检查 | rollback fixture | 需要未来强化 gossip/外部见证 |

### 10.3 禁止项

- 禁止 API 接收或返回明文正文、会话密钥、私钥、助记词、seed、完整附件名。
- 禁止隐私附件引用 IPFS、Arweave、公开 CDN、链上 CID 或 NFT 元数据。
- 禁止企业管理员绕过设备验证加入隐私会话。
- 禁止 AI 默认读取隐私明文、密文正文或密钥材料。
- 禁止使用“彻底删除”“绝对隐私”“100% 安全”等文案。

## 11. 性能考虑

| 指标 | 初始目标 | 测试方法 | 降级策略 |
| --- | --- | --- | --- |
| 设备注册 API | p95 < 300ms | API 压测 | 延迟透明日志 proof 生成 |
| KeyPackage claim | p95 < 300ms，冲突率 < 1% | 并发 claim 压测 | 要求设备批量发布更多 KeyPackage |
| Commit 发布 | p95 < 500ms | 100 人群组成员变更测试 | 限制群规模或分批加人 |
| Envelope 投递 | p95 < 300ms，不含客户端加密 | API 压测 | 后台重试队列 |
| Envelope 拉取 | p95 < 300ms/50 条 | 分页查询测试 | 限制 page size |
| 擦除入队 | p95 < 500ms | job queue 压测 | 展示后台处理中 |
| 擦除热数据完成 | 分钟级 | worker 测试 | 扩容 worker |

指标是初始工程目标，必须用真实设备、真实网络和 staging 压测重新校准。

## 12. 测试策略

| 测试类型 | 范围 | 必测用例 | 工具 | 通过标准 |
| --- | --- | --- | --- | --- |
| 单元 | DTO 校验、错误码、状态机 | 禁止字段、TTL、resourceVersion | 语言测试框架 | 100% 通过 |
| 集成 | 设备、KeyPackage、commit、envelope、erase | P-01 到 P-20 映射 | API test runner | 无明文服务端可读 |
| 并发 | KeyPackage claim、commit conflict、幂等 | 100 并发 claim | k6/自定义测试 | 无重复消费 |
| 安全 | KeyPackage 篡改、透明日志回滚、replay、AI 越权 | 攻击 fixture | Semgrep/DLP/API tests | 攻击失败 |
| E2E | 建群、加人、踢人、离线同步、擦除失败 UI | Web/PWA/移动端 | Playwright/移动测试 | 用户状态正确 |
| 运维 | worker 失败、队列积压、对象存储失败 | chaos fixture | staging 演练 | 告警触发，恢复成功 |

### 12.1 API 到 Top 20 测试映射

| 测试编号 | 覆盖接口 | 关键断言 |
| --- | --- | --- |
| P-01 | `POST /conversations`、`POST /commits` | 所有成员 epoch 一致 |
| P-02 | `key-packages:claim`、`commits` | 新成员不能读加入前 envelope |
| P-03 | `devices/{id}/revoke`、`commits`、`envelopes` | 被移除设备不能拉取新 epoch |
| P-04 | `POST /key-packages`、`key-packages:claim` | 过期包不可 claim |
| P-05 | `key-transparency/entries`、claim | 篡改签名被拒绝 |
| P-06 | `POST /envelopes` | 重复 messageId 被拒绝或幂等返回 |
| P-07 | `sync`、`commits` | 离线设备按顺序应用 commit |
| P-08 | `devices/{id}/revoke` | 吊销设备不可发布 KeyPackage |
| P-09 | 全部存储 | DB/log/object 无明文字段 |
| P-10 | 日志 | 私钥/明文/会话密钥 0 命中 |
| P-11 | 客户端 `eraseLocalMessage` | 应用内不可恢复 |
| P-12 | `POST /erase` | DB envelope 删除或 tombstone |
| P-13 | worker cache erasure | Redis key 0 命中 |
| P-14 | worker object erasure | 对象不可读 |
| P-15 | worker queue erasure | 无待发任务 |
| P-16 | backup marker | 按保留策略过期 |
| P-17 | storage scan | 链上 0 命中 |
| P-18 | attachment validation | IPFS/Arweave 引用被拒绝 |
| P-19 | AI context request | `VLM_PRIVACY_AI_CONTEXT_FORBIDDEN` |
| P-20 | `GET /erase/{jobId}` | 部分失败展示资源级状态 |

### 12.2 测试数据

- 使用合成账户、设备和消息 ID。
- 使用测试向量或临时随机 KeyPackage；不得保存真实私钥或助记词。
- 测试明文必须是虚构文本，并确保不会进入日志快照。
- 对象存储测试使用临时 bucket 和自动清理策略。

## 13. 运维注意

| 场景 | 操作 | 监控 | 告警 | 恢复 |
| --- | --- | --- | --- | --- |
| KeyPackage claim 失败率升高 | 检查设备发布、到期配置和 DB 锁 | `privacy_keypackage_claim_fail_rate` | 5 分钟 > 5% | 提示客户端补发 KeyPackage，扩容 API |
| Commit conflict | 暂停目标会话成员变更 | `privacy_commit_conflict_total` | > 0 P1 | 拉取审计，要求客户端 sync |
| Epoch mismatch 激增 | 检查 commit 分发和离线同步 | `privacy_epoch_mismatch_rate` | 5 分钟 > 2% | 暂停批量成员变更 |
| Envelope 投递失败 | 检查 DB、队列和权限 | `privacy_envelope_create_error_rate` | 5 分钟 > 1% | 启用重试，降级附件 |
| 擦除任务积压 | 扩容 worker | `privacy_erasure_queue_lag_seconds` | > 300s | 扩容、重试失败资源 |
| 隐私隔离扫描命中 | 冻结发布 | `privacy_forbidden_storage_hits` | > 0 P0 | 删除违规数据、复盘 |
| AI 越权请求 | 检查 RAG 权限过滤 | `privacy_ai_context_denied_total` | 异常激增 P1 | 封禁调用方或降级 AI |

Runbook：

```text
privacy_p0_incident:
  freeze release
  disable affected write path if needed
  preserve minimal audit metadata
  run DLP scan
  rotate affected device credentials if key material exposure suspected
  notify security/legal review channel
  prepare user-facing statement without overpromising
  add regression test before reopening release
```

## 14. 自验证清单

- [x] 一个中等水平开发者可按本文列出后端路由、DTO、表结构和 worker。
- [x] 所有 API 使用 `/api/privacy/*`。
- [x] 所有新增错误码使用 `VLM_PRIVACY_*`。
- [x] 服务端不接收、不返回、不记录隐私明文和会话密钥。
- [x] KeyPackage 并发 claim、透明日志、commit sync、epoch mismatch 有明确处理。
- [x] 擦除 job、receipt、retry 和部分失败有 schema 和状态机。
- [x] 每个 Top 风险都有防护和测试映射。
- [x] 运维指标和告警能映射到接口或 worker。
- [x] 未生成真实私钥、助记词、API key 或生产配置。
- [x] 明确上线前需专业密码学审查、安全审计和法律审查。
