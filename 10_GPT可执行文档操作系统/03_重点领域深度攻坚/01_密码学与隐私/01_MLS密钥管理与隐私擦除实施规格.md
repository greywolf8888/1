# MLS 密钥管理与隐私擦除实施规格

版本：v1.1
日期：2026-07-02
状态：Ready-for-Implementation

> 本文档为设计指导，实际上线前需专业密码学审查、安全审计和法律审查。本文档不承诺绝对安全、100% 隐私或绝对删除；删除仅覆盖平台可控范围。

## 0. 文档元数据

```yaml
doc_id: VLM-PRIVACY-001
level: L3-L5
status: Ready-for-Implementation
owners:
  - security
  - privacy
  - client
depends_on:
  - 03_应用落地方案/01_双版本聊天DApp_正式设计.md
  - 10_GPT可执行文档操作系统/03_重点领域深度攻坚/01_密码学与隐私/02_隐私聊天MLS接口补齐规格.md
  - 06_tools_resources/03_安全审计工具链推荐.md
blocks:
  - 隐私聊天客户端实现
  - 隐私擦除测试套件
last_reviewed: 2026-07-02
```

接口命名说明：本文件第 6 节为核心接口摘要；正式编码必须以 `02_隐私聊天MLS接口补齐规格.md` 为准。隐私域 REST API 统一使用 `/api/privacy/*`，错误码统一使用 `VLM_PRIVACY_*`。

## 1. 模块概述

是什么：Vellum 隐私聊天的 MLS/E2EE、密钥生命周期、设备验证、密钥透明和擦除链路实施规格。

做什么：

- 使用 MLS RFC 9420 语义实现群组端到端加密。
- 管理设备身份、KeyPackage、Credential、Epoch、Commit、Proposal。
- 实现设备验证、设备吊销、密钥轮换。
- 实现隐私消息本地和服务端可控范围擦除。

不做什么：

- 不自创群组加密协议。
- 不让服务端、管理员、AI 或运维人员获取隐私明文或会话密钥。
- 不承诺阻止截图、拍照、恶意客户端保存、对方设备离线复制。
- 不把隐私消息写入链上、IPFS、Arweave、NFT 元数据或治理提案。

## 2. 设计目标

| 目标 | 决策 | 理由 |
| --- | --- | --- |
| 群组 E2EE | 采用 MLS，而不是 Signal Protocol 直接扩展 | MLS 原生支持群组成员变更、epoch、proposal/commit，更适合组织和多设备群组 |
| 服务端不可读 | 客户端加密，服务端只转发密文 envelope | 降低服务端泄露影响 |
| 多设备可审计 | 每个设备独立身份和 KeyPackage | 防止账号级模糊信任 |
| 可控删除 | 密钥销毁 + 资源删除 + 回执 | 明确删除范围，避免虚假承诺 |
| 密钥透明 | KeyPackage 发布和吊销进入 append-only 日志 | 防止服务端静默替换设备密钥 |

放弃方案：

- 放弃自研 E2EE 协议：密码学风险不可接受。
- 放弃服务端托管会话密钥：违反隐私模式边界。
- 放弃隐私附件进入永久存储：不可删除风险不可接受。

## 3. 核心概念

| 术语 | 定义 | 注意 |
| --- | --- | --- |
| Device Identity | 设备长期身份密钥和设备 ID | 每台设备独立生成，不与账户助记词混用 |
| Credential | 绑定账户、组织成员和设备身份的签名凭证 | 必须可吊销和过期 |
| KeyPackage | MLS 新成员加入前发布的预密钥包 | 一次性或短期有效，使用后作废 |
| Epoch | MLS 群组状态版本 | 成员、设备或密钥变化必须推进 epoch |
| Proposal | 加人、踢人、更新密钥等待提交操作 | 不能直接改变群状态 |
| Commit | 将 proposal 应用到新 epoch 的提交 | 需要签名和验证 |
| Tombstone | 擦除后保留的最小墓碑记录 | 不含明文、可逆密文、附件名或敏感画像 |

## 4. 数据模型

### 4.1 客户端本地

| 实体 | 字段 | 类型 | 约束 |
| --- | --- | --- | --- |
| `device_identity` | `deviceId` | string | 随机生成，唯一 |
|  | `identityPublicKey` | bytes | 可同步到服务端 |
|  | `identityPrivateKeyRef` | secure-ref | 存安全区或系统 keystore |
| `mls_group_state` | `conversationId` | string | 不跨隐私/取证域复用 |
|  | `epoch` | uint64 | 单调递增 |
|  | `stateBlob` | encrypted bytes | 仅本设备可解 |
| `privacy_message_cache` | `messageId` | string | 随机，不复用取证 ID |
|  | `ciphertext` | bytes | 可 TTL 删除 |
|  | `ttlExpiresAt` | timestamp | 必填 |

### 4.2 服务端

| 表 | 字段 | 类型 | 约束 |
| --- | --- | --- | --- |
| `privacy_key_packages` | `keyPackageId` | string | 唯一，使用后标记 consumed |
|  | `accountId` | string | 索引 |
|  | `deviceId` | string | 索引 |
|  | `keyPackageBytes` | bytes | 不含私钥 |
|  | `expiresAt` | timestamp | 必填 |
|  | `status` | enum | active/consumed/revoked/expired |
| `privacy_envelopes` | `messageId` | string | 唯一 |
|  | `conversationId` | string | 索引 |
|  | `epoch` | uint64 | 必填 |
|  | `ciphertext` | bytes | TTL |
|  | `ttlExpiresAt` | timestamp | 必填 |
|  | `eraseState` | enum | active/pending_erasure/erased/failed |
| `privacy_erasure_receipts` | `receiptId` | string | 唯一 |
|  | `messageId` | string | 索引 |
|  | `resourceType` | enum | db/cache/object/queue/log/backup_marker |
|  | `status` | enum | success/failed/not_applicable |
|  | `finishedAt` | timestamp | 必填 |

禁止字段：

- 明文正文。
- 明文附件。
- 会话密钥。
- 完整附件文件名。
- 可还原内容的全文索引。

## 5. 状态机

### 5.1 消息生命周期

```text
draft
-> recipient_key_checked
-> encrypted
-> queued
-> delivered
-> opened
-> ttl_running
-> local_erasing
-> local_erased
-> server_erasing
-> server_erased
-> tombstoned
```

异常状态：

| 状态 | 触发 | 恢复 |
| --- | --- | --- |
| `device_unverified` | 收件设备未验证 | 用户验证设备或移除设备 |
| `epoch_mismatch` | 客户端 epoch 落后 | 拉取 commit，重建 group state |
| `key_package_expired` | KeyPackage 过期 | 要求目标设备发布新 KeyPackage |
| `erasure_failed` | 服务端某资源删除失败 | 重试删除，不恢复明文 |

### 5.2 设备生命周期

```text
created -> key_package_published -> verified -> active -> rotated -> revoked
```

## 6. 接口规范

### 6.1 服务端 API

| API | 方法 | 输入 | 输出 | 错误码 |
| --- | --- | --- | --- | --- |
| `/api/privacy/devices` | POST | `accountId`, `devicePublicKey`, `credentialBytes`, `credentialSignature`, `idempotencyKey` | `deviceId`, `verificationState`, `transparencyEntryId` | `VLM_PRIVACY_DEVICE_CREDENTIAL_INVALID` |
| `/api/privacy/key-packages` | POST | `deviceId`, `keyPackageBytes`, `signature`, `expiresAt`, `idempotencyKey` | `keyPackageId`, `status`, `transparencyEntryId` | `VLM_PRIVACY_KEY_PACKAGE_INVALID` |
| `/api/privacy/key-packages:claim` | POST | `accountId`, `deviceId`, `conversationId`, `idempotencyKey` | `keyPackageId`, `keyPackageBytes`, `credentialBytes` | `VLM_PRIVACY_KEY_PACKAGE_NOT_AVAILABLE` |
| `/api/privacy/conversations/{conversationId}/commits` | POST | `commitId`, `fromEpoch`, `toEpoch`, `commitType`, `commitBytes`, `idempotencyKey` | `commitId`, `currentEpoch`, `accepted` | `VLM_PRIVACY_EPOCH_MISMATCH` |
| `/api/privacy/envelopes` | POST | `messageId`, `conversationId`, `epoch`, `ciphertext`, `ttlExpiresAt`, `idempotencyKey` | `deliveryState`, `resourceVersion` | `VLM_PRIVACY_EPOCH_MISMATCH` |
| `/api/privacy/erase` | POST | `messageId`, `resourceVersion`, `scope`, `idempotencyKey` | `erasureJobId`, `status` | `VLM_PRIVACY_ERASURE_NOT_FOUND` |
| `/api/privacy/erase/{jobId}` | GET | `jobId` | `ErasureReceipt[]` | `VLM_PRIVACY_ERASURE_JOB_UNKNOWN` |

### 6.2 客户端封装接口

```text
createDeviceIdentity(accountId) -> DeviceIdentity
publishKeyPackage(deviceId, credential) -> KeyPackageId
createMlsGroup(conversationId, members[]) -> GroupState
addMember(groupState, keyPackage) -> CommitResult
removeMember(groupState, memberDeviceId) -> CommitResult
encryptMessage(groupState, plaintext, aad) -> CipherEnvelope
decryptMessage(groupState, envelope) -> Plaintext
rotateGroupSecret(groupState, reason) -> CommitResult
eraseLocalMessage(messageId) -> LocalEraseReceipt
requestRemoteErasure(messageId, resourceVersion) -> ErasureJobId
```

## 7. 核心算法

### 7.1 发送消息

```text
function sendPrivacyMessage(conversationId, plaintext, ttl):
  assert mode == privacy
  groupState = loadGroupState(conversationId)
  assert all recipient devices are active
  assert groupState.epoch == serverKnownEpoch(conversationId)
  aad = {conversationId, senderDeviceId, epoch, ttlExpiresAt}
  envelope = mlsEncrypt(groupState, plaintext, aad)
  zeroize plaintext buffer where platform allows
  post /api/privacy/envelopes with idempotencyKey
  store local ciphertext only if local cache policy allows
```

### 7.2 成员移除

```text
function removeDevice(conversationId, deviceId):
  groupState = loadGroupState(conversationId)
  proposal = createRemoveProposal(deviceId)
  commit = commitProposal(groupState, proposal)
  publishCommit(commit)
  persist new groupState with epoch + 1
  mark removed device unable to receive future epoch messages
```

### 7.3 擦除

```text
function eraseMessage(messageId):
  localReceipt = eraseLocalMessage(messageId)
  remoteJobId = requestRemoteErasure(messageId, resourceVersion)
  poll remote receipts until terminal state
  display exact failed resource types if any
  never restore plaintext after local erasure
```

## 8. 错误处理

| 错误 | 处理 | 用户提示 | 告警 |
| --- | --- | --- | --- |
| KeyPackage 不可用 | 阻断加人或发送 | “对方设备密钥不可用” | 高失败率告警 |
| Epoch 不一致 | 拉取 commit 并重试一次 | “正在同步密钥状态” | 连续失败告警 |
| 解密失败 | 不回退到服务端明文 | “此设备无法解密该消息” | 记录脱敏错误 |
| 擦除部分失败 | 展示失败范围并重试 | “部分远端资源清理失败” | P1 告警 |
| 设备吊销失败 | 阻断新消息发送 | “设备状态异常” | P0 告警 |

## 9. 安全边界

### 9.1 Top 10 风险

| 风险 | 攻击路径 | 防护 | 验证 |
| --- | --- | --- | --- |
| 服务端静默替换 KeyPackage | 服务端返回攻击者 KeyPackage | Credential 签名、密钥透明日志、安全码验证 | 篡改 KeyPackage 集成测试 |
| 旧设备继续读新消息 | 移除设备后未推进 epoch | Remove commit 后禁止旧 epoch 发送 | 设备吊销测试 |
| 重放旧消息 | 攻击者重复投递旧 envelope | MLS 序号、epoch、messageId 去重 | replay 测试 |
| 明文进入日志 | 客户端或服务端日志记录 plaintext | 日志字段白名单、敏感扫描 | CI 日志扫描 |
| 隐私附件进入永久存储 | 上传路径复用取证桶 | 独立 bucket、策略拒绝 IPFS/Arweave | 存储策略测试 |
| 擦除误删 | messageId 冲突或无版本 | resourceVersion、idempotencyKey | 幂等和冲突测试 |
| 设备恢复绕过验证 | 新设备自动加入历史群组 | 新设备必须重新验证，历史访问边界提示 | 恢复流程测试 |
| AI 越权读取 | AI 服务读隐私明文 | 后端 ACL、默认禁止隐私上下文 | AI 权限测试 |
| 备份长期可恢复 | 密文和密钥同时进入备份 | 密钥不进服务端备份，备份 TTL | 备份恢复演练 |
| 客户端内存残留 | 明文缓冲未清 | 平台可行范围 zeroize、短生命周期 | 移动/桌面安全测试 |

### 9.2 禁止项

- 禁止把隐私明文、会话密钥、私钥、助记词写入日志、崩溃报告、数据仓库或 AI 上下文。
- 禁止隐私消息默认上链或进入不可删存储。
- 禁止用“彻底删除”“绝对隐私”等无法保证的文案。
- 禁止企业管理员绕过设备验证加入隐私会话。

## 10. 性能考虑

| 指标 | 初始目标 | 测试方法 | 降级 |
| --- | --- | --- | --- |
| 1:1 消息加密 | p95 < 100ms | 客户端 benchmark | 提示设备性能不足 |
| 100 人群组 commit | p95 < 2s | 群组成员变更压测 | 分批更新或限制群规模 |
| 擦除任务入队 | p95 < 500ms | API 压测 | 后台继续处理 |
| 删除回执生成 | 热数据分钟级 | 任务队列测试 | 展示资源级延迟 |

以上为初始工程目标，必须在真实设备和测试网环境重新校准。

## 11. 测试策略

| 测试 | 用例 | 工具 | 通过标准 |
| --- | --- | --- | --- |
| 单元 | KeyPackage 过期、Credential 验签、messageId 去重 | 语言测试框架 | 100% 通过 |
| 集成 | 建群、加人、踢人、轮换、离线同步 | 客户端 + 测试服务端 | 无明文服务端可读 |
| 安全 | KeyPackage 篡改、replay、旧设备读取 | 自定义攻击 fixture | 攻击失败 |
| 擦除 | DB/cache/object/queue/log 删除回执 | 测试资源桶 | 资源状态准确 |
| 隔离 | 隐私消息不得进入取证表、IPFS、Arweave | 数据扫描 | 0 命中 |

## 12. 运维注意

| 场景 | 监控 | 告警 | 操作 |
| --- | --- | --- | --- |
| KeyPackage 失败率升高 | `privacy_keypackage_claim_fail_rate` | 5 分钟 > 5% | 检查设备发布服务 |
| Epoch mismatch 激增 | `privacy_epoch_mismatch_rate` | 5 分钟 > 2% | 暂停成员变更，排查 commit 分发 |
| 擦除任务积压 | `privacy_erasure_queue_lag_seconds` | > 300s | 扩容 worker，重试失败资源 |
| 隐私隔离扫描命中 | `privacy_forbidden_storage_hits` | > 0 | P0 事故，冻结相关发布 |
| 崩溃日志敏感命中 | DLP 扫描 | > 0 | 删除日志、封禁版本、复盘 |

## 13. 自验证清单

- [x] 一个中等水平开发者可按接口开始实现。
- [x] 明确 MLS 而不是自研协议。
- [x] 明确服务端不可解密。
- [x] 明确擦除局限性。
- [x] 明确 Top 风险、攻击路径、防护和验证。
- [x] 明确测试和运维指标。
