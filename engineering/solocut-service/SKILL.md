---
name: solocut-service
description: Use when implementing or reviewing the SoloCut Go product backend in client/solocut/server, including HTTP contracts, GORM/PostgreSQL persistence, owner projections, idempotency, ETag conflicts, and operation recovery.
---

# SoloCut Service

`client/solocut/server` 是 SoloCut 产品后端，不是 Scaena/Auctra/Sonora/Eikona/DriveBridge/Anatomia/Aigora 的领域真源。

## 先读

1. `client/solocut/server/AGENTS.md`
2. `client/solocut/docs/architecture/backend-boundary.md`
3. `client/solocut/docs/protocols/api-contract.md`
4. `client/solocut/docs/protocols/error-and-recovery.md`
5. `client/solocut/docs/protocols/cli-and-mcp-v2-contract.md` 与 `client/solocut/docs/architecture/next-phase-roadmap.md`

## 分层

`HTTP handler -> application service -> domain -> GORM repository -> PostgreSQL`。

- handler 只解码、认证、调用 service、写 envelope。
- service 负责权限、幂等、ETag、事务和状态转换。
- repository 只用 GORM 做普通业务持久化。
- migration DDL 集中在 `migrations/`。
- owner adapter 只能调用公开 contract。

禁止在 handler、application service 或普通 repository 中硬编码业务 SQL；禁止新增 `database/sql`、`sqlx`、`ent`、`bun` 作为业务访问层。

## 合同

成功使用 `{data,meta}`，失败使用 `{error,meta}`。写操作使用 `Idempotency-Key`；版本写入使用 `If-Match`。unknown 结果只能按原 operation identity reconcile，不能换 key 重提。取消后的迟到结果不能覆盖 cancelled。

身份来自服务端 context；请求体不能自报 user、workspace 或 role。错误不能泄漏 token、Authorization、raw provider payload、prompt 或堆栈。

## 已有合同与历史证据

以下是既有合同和历史证据入口，开始实现前检查当前代码/迁移，不把旧运行目录当最新验收：

- strict/dev auth 隔离；dev headers 仅在 `SOLOCUT_AUTH_MODE=dev` 下读取，workspace membership 仍由 service/store 校验；
- GORM/PostgreSQL migration apply/replay，`001–015`（含 `009_task_runtime`、`011_local_sequence_media`、`012_agent_egress_admission`、`013_drama_bundle_and_finishing`、`014_m7_production_persistence`、`015_session_policy_grants`）与 schema upgrade 检查；`LocalProductionService` 持有本地清单、提案失效、渲染核对、工程收集重链对账与会话级 `SessionPolicyGrant` 租约；
- project/draft/binding/operation 的 membership 边界、ETag/version conflict 和 idempotency replay；
- operation `accepted/running/succeeded/failed/cancelled/unknown` 状态规则、原 operation identity reconcile、cancel replay、transition identity、CAS 并发和 cancelled late result；
- 脱敏 integration evidence，最新参考目录为 `client/solocut/server/temp/integration-test-runs/20261018-131500/`。

正式 OIDC/session、真实 owner projection 与跨端真实 INTEGRATION 必须各自回读验证。桌面已改 MyGo，不再把 Tauri 当依赖。缺少 live DSN 时 PostgreSQL 验收为 `INTEGRATION_PENDING`；缺正式 auth/owner 合同时只阻塞相应真实链路。

已锁定 `A-D1` 双态分离、`D1=B`、`D2=A`、`D3=A` 与 `V2-D2`：PostgreSQL 不进桌面，不用 SQLite 冒充；不建共享凭据池或积分余额表，费用只读透传 `BillingReceipt`。M5b/M6a/M6b/M7 后端均已交付归档；M8 `solocut-m8-cli-mcp-skills-v1` 提供五模态 `solocut` CLI、双模受控 MCP（`stdio` + `127.0.0.1` HTTP，10 工具完整 Schema/资源与 `solocut.preview.look`）以及受 `SessionPolicyGrant` CAS 门控的会话级自动落轨（默认 `review` 仍停 `ProposalTray`）。

## 六端任务合同路由

先读 SoloCut 根的 `docs/protocols/hybrid-task-contract.md`、`docs/architecture/hybrid-runtime-delivery-plan.md` 与 `openspec/changes/solocut-hybrid-runtime-design-v1/`。这些是设计候选，不是已经发布的 API；C1 通过项目工具生成单一 schema/client 后，B1–B3 才接线。

- 产品 task/plan/approval projection 属于 facade；run 属于 runtime；operation/receipt 属于领域 owner。不能把新任务表变成第二份制作状态或用聊天日志当执行日志。
- 共享设备注册、WSS 与通用执行 owner 尚未准入，不把职责自动塞入 SoloCut server 或现有 experimental broker；未 ready 返回明确 blocker，不能 fallback Demo。
- 沿用认证 context、membership、GORM/PostgreSQL、Idempotency-Key、If-Match 和现有 operation recovery。审批绑定 target、plan/input digest、scope、budget、expiry；改变输入或目标需重新审阅。
- 快照附一致水位；事件按 source/run/sequence 去重，cursor 过期重读快照。设备离线、租约超时不证明旧执行器停止；没有 owner fencing/幂等证据不能自动重派未知副作用。
- 202 只代表受理；取消要 executor/owner 确认，迟到 receipt 只附加审计，不悄悄覆盖 cancelled 或采用内容。新持久化与数据保留使用实现 change，不手写业务 SQL、不记录 Provider payload 或私有路径。

## 运行与证据

本地 memory/server smoke：

```bash
cd client/solocut/server
SOLOCUT_AUTH_MODE=dev SOLOCUT_DEV_SEED=1 go run ./cmd/solocut serve
```

基础门禁：

```bash
cd client/solocut/server
go test ./... -count=1
go vet ./...
CGO_ENABLED=0 go build ./cmd/solocut
go run ./cmd/solocut version
go run ./cmd/solocut doctor
```

PostgreSQL live integration：

```bash
cd client/solocut/server
SOLOCUT_TEST_POSTGRES_DSN='<redacted-local-dsn>' \
  go test ./... -run 'Postgres|Migration|Repository' -count=1 -v
```

证据必须写入 `client/solocut/server/temp/integration-test-runs/<run-id>/`，至少包含 command、exit status、stdout/stderr、redacted env、summary 与 artifacts。真实 DSN、密码、token、Authorization、provider payload、raw prompt 和 chain-of-thought 不得写入证据。`go test ./...` 未设置 live DSN 时的 PostgreSQL skip 只能记为 `INTEGRATION_PENDING`；必须用配置 DSN 的独立运行证明 live PostgreSQL。

不运行 race。PostgreSQL integration 使用 disposable PostgreSQL 或 `SOLOCUT_TEST_POSTGRES_DSN`，不能用 SQLite 冒充。
