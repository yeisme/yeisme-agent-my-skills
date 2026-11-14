---
name: solocut-editing-workflow
description: "Use when designing, specifying, implementing, or reviewing SoloCut's editing workbench, including media bins, script/storyboard, candidate review, dialogue and subtitle timing, timeline edits, operation recovery, and delivery handoff."
---

# SoloCut Editing Workflow

SoloCut 是剪辑软件和跨 owner 的编辑工作台。它组合公开合同，不拥有 Scaena、Auctra、Sonora、Eikona 或 DriveBridge 的 canonical state。

## 先读

1. `client/solocut/AGENTS.md`
2. `client/solocut/docs/README.md`
3. `client/solocut/docs/product/ceo-strategy-and-market-2026q4.md`
4. `client/solocut/docs/architecture/next-phase-roadmap.md`
5. `client/solocut/docs/protocols/api-contract.md`
6. 根 `docs/architecture/solocut-product-boundary.md`

## 产品边界

| 能力 | owner |
| --- | --- |
| 工程上下文、页面草稿、时间线 UI、候选比较；仅本地工程的 `LocalSequenceBase` 与 `payload.edit` v2（`PD-1`） | SoloCut client |
| 制作计划、候选任务、采用、EditRevision、RenderPlan | Scaena |
| 接受剧本、对白版本、语义事件 | Auctra |
| 实际音频、词级时间、字幕来源 | Sonora |
| 图片绑定、视觉候选与资格 | Eikona |
| 文件引用、传输、交付回执 | DriveBridge |

SoloCut 不实现 3D 视口、相机、场景编辑、WebGL、Provider adapter 或第二份制作时间线。

## 主路径

```text
项目库 → 简报 → 脚本与分镜 → 候选 → 声音与节奏 → 时间线精剪 → 审阅 → 交付
```

每个阶段都必须分别表达：loading、empty、error、permission、pending、unknown、conflict、cancelled 和 recovery。

## 编辑不变量

当前只有 `/projects/:ref/edit` 统一精剪工作台（MyGo + React/Vite）。2026-11-07 起桌面精指针顶栏 `40px`、触屏 `48px`，没有 48px 工具区，也没有 64px 阶段栏；不要恢复导演页或阶段栏。精剪动作经顶栏槽位进入，任务执行目标放同一 AgentDock 的 composer/详情。任务切换不得移动全局控件，不新增第二聊天侧栏。

M0–M7 本地基线（含石墨 `graphite` 默认主题、双监/修剪、变速/倒放、本地 ASR 转写、真 Agent/MCP、响度/无损交换、漫剧制片包、工程收集重链）均已交付归档。V2 深化切片见 `solocut-m8-cli-mcp-skills-v1`、`solocut-m9-agent-ux-unification-v1`、`solocut-m10a-mygo-v09-tray-lifecycle-v1`、`solocut-m10b-web-local-workspace-v1` 及 `docs/design/unified-agent-cockpit-spec.md`、`docs/architecture/dual-host-mygo-and-web.md`。本地工程才持有 `LocalSequenceBase`；跨 Owner 工程只消费公开只读投影或 `ProductionBundle v1`。

- 候选完成不会自动改变正式时间线。
- 人工采用才会生成新的 EditRevision。
- 改对白先计算音频、词级对齐、字幕和关联镜头的影响范围。
- 改字幕样式只重做字幕合成；替换图片只影响绑定镜头。
- 手动修改或锁定范围使冲突提案过期，不覆盖手动内容。
- unknown 只查询原 operation identity，不换 key 重提。
- 任务完成、内容采用、渲染通过、交付确认和文件回存必须分开。
- 六端 task/run/operation、审批和手机审阅见 `client/solocut/docs/design/hybrid-task-ui-spec.md` 与 `client/solocut/docs/protocols/hybrid-task-contract.md`；仅为设计，云端/远控不可据此启用。移动端聚焦任务与审阅，完整精剪继续桌面承接。
- 关闭窗口保留托盘、退出停止本机执行为用户已确认的待实现需求；重开恢复原快照，不重复提交。`local:sha256(path)` 不是内容 hash 或跨设备可读地址。

## OpenDesign 使用

OpenDesign 是设计参考和交互基线。使用 MCP 读取当前项目时，先完成工具发现和会话检查；会话过期时记录 `OPENDESIGN_MCP_SESSION_EXPIRED`，不要猜测远端内容，也不要把本地 HTML 当作远端回读。只迁移 tokens、布局、状态和交互语义，不复制原型源码、chunks、IndexedDB 或 mock service。

## 阶段路由

- `FRONTEND`：React 页面、tokens、状态面板、键盘和 Playwright。
- `BACKEND`：Go API、GORM、ETag、幂等和 operation recovery。
- `INTEGRATION`：公开 owner projection 的最小读取链路。
- `DOCS`：产品、接口、验收和 skill 更新。

阶段没有真实依赖时标记 `BLOCKED` 或 `INTEGRATION_PENDING`，不使用 DemoAdapter 冒充真实结果。

## 验证命令

```bash
cd client/solocut
bun run typecheck
bun run test
bun run build
SOLOCUT_E2E_PORT=4300 bun run test:browser
openspec validate --all --strict --no-interactive
```

后端：

```bash
cd client/solocut/server
go test ./...
go vet ./...
CGO_ENABLED=0 go build ./cmd/solocut
```

不运行 race，不执行付费模型、部署或未授权 owner 写入。
