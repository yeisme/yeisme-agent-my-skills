---
name: solocut-client
description: Use when planning, specifying, reviewing, or implementing the SoloCut director client in client/solocut. Enforces the OpenDesign progress gate, owner boundaries, public contracts, and honest task, candidate, adoption, render, and delivery states before any code change.
---

# SoloCut Client

SoloCut 是已批准的跨 owner 导演客户端，代码入口是 `client/solocut`。本 skill 负责任务路由和边界，不实现 UI，也不替代 owner 的领域规则。

## 先读

1. `client/solocut/AGENTS.md`
2. `client/solocut/docs/README.md`
3. `client/solocut/docs/product/ceo-strategy-and-market-2026q4.md`
4. `client/solocut/docs/architecture/next-phase-roadmap.md`
5. 根 `docs/architecture/solocut-product-boundary.md`

## 边界

| 能力 | 归属 |
| --- | --- |
| 页面草稿、导航、布局偏好 | SoloCut |
| 制作计划、候选、采用、渲染 | Scaena |
| 接受文本和语义事件 | Auctra |
| 音频、词级时间和字幕来源 | Sonora |
| 图片绑定和当前资格 | Eikona |
| 文件引用和传输回执 | DriveBridge |
| 原片观察和参考包 | Anatomia |
| 模型能力、路由和原任务 | Aigora |

不得读取 owner 私有存储，不得保存 Provider 凭据，不得复制第二份时间线、候选账本或权利账本。

## 实现门禁

没有用户明确的实现授权时，只修改规格、文档和 skill。

同时满足以下条件后才允许单独的实现 change 修改产品代码：

- 用户已接受 `solocut-agent-editor/base.html` 作为设计与交互基线；当前条件已满足。
- 新增页面补齐对应 UI Spec、组件状态和响应式验收。
- 每个真实 owner 接线有 typed contract、错误、权限、幂等、恢复和独立 `INTEGRATION` 任务。
- 演示数据、合成媒体和未接线能力在界面上保持明确标记。

## 状态

任务受理、任务成功、待审阅、已采用、渲染通过、交付接受、文件回存和结果未知必须分开。未知结果只用原 identity 查询，取消后的迟到结果不得回写。

## 只有精剪工作台（2026-11-03 起）

- 用户决定只保留剪辑工作台：创作总览、六个导演页、顶栏“精剪｜导演”与 64px 阶段栏都已移除，不要恢复。工程只有 `/projects/:ref/edit`；旧地址由 `WorkbenchRedirect` 换成它并打开对应标签（`?pane=`，总览与分镜不切换）；facade 的 `StageId` 仍是 7 个，只用于就绪推导与跳转目标。
- 简报、审阅（意见跟进）、候选（人工检查与采用）与交付（渲染读数 + 交付前检查）是工作台标签，各 feature 只导出 `XxxPane`；总览的进度在交付前检查，待处理数量是标签徽标。见已归档的 `solocut-frontend-workbench-feature-panes-v1` 与 `solocut-frontend-workbench-only-v1`。
- 制作就绪只读推导自草稿、owner 投影、本机 attempt 与操作回执，不持久化；每个事实只从其规范阶段的投影读取；状态只写就绪 / 需处理 / 受阻 / 未接入，不写“完成”、不显示 ✓。
- 审片意见跟进与候选人工检查是 SoloCut 草稿段（`review.notes[]`、`candidates.checks[]`），用共享段会话：attempt 按段分槽、保存后不信任响应体、未保存修改写本段的本机恢复快照、页面打开时还原未确认的 attempt、读不懂的条目原样写回。检查不打分、不影响采用。
- 面板与 Agent 联动（2026-11-04 起 `solocut-frontend-pane-agent-links-v1`）：“引用到 Agent”按 Agent 目录的身份插入（`referInAgent`，记号由目录给）；审阅的问题与意见经 `workbench-references` 进入 `@` 列表（“审阅”类型，“在审阅中查看”回到行，关于意见的指令落到播放该镜头的片段）；Agent 的待确认提案经 `agent-pending` 在时间线、字幕 / 音频 / 文字行与属性顶部标出，只显示不写；新提案不换掉 Agent 列里的工具（只提示）；标签里的 ⌘/Ctrl+S 只存本段，交付里什么也不存；地址带来的标签不写本机布局。
- 标签正文的分节（2026-11-04 起 `solocut-frontend-display-polish-v1`）：标签正文用 `PaneSection`（小标题 + 细线）而不是卡片，行是平铺行，状态提示是无边框底色块，排布按面板宽度（容器查询）；项目库演示工程有标“示意”的演示画面，“继续创作”的步骤打开工程的简报 / 全屏 Agent / 精剪；精剪任何宽度都不显示演示横幅（顶栏“演示”徽标可按开整句）；`--panel-*` 与 `GEOMETRY` 同值；吸底操作行不遮焦点（`data-draft-actions` → `scroll-padding-bottom`），焦点环用全局 `--focus-ring`（≥ 3:1）。
- 表单控件（2026-11-05 起 `solocut-frontend-form-controls-v1`）：共享 `Input` / `Select` / `Textarea` 的 `size`（sm 28 / md 32 / lg 36，粗指针 44），标签里的表单用 `md`；分段选择 `SegmentedControl`；提交即生效的数字 `ScrubNumber` / `useNumberField`（spinbutton，按住方向键或拖标签只预览、松开提交一次）；`SliderField`、`ColorInput`、`PropertyRow` / `PropertySection`、`PaneNote`；文字不用 `--meta`。参考 OpenChatCut 只借结构与交互语义。
- 属性标签（2026-11-05 起 `solocut-frontend-inspector-v2`）：`PropertyRows`（数值、颜色、分段、复选框）+ `PropertySection`，`data-inspector-field` 键名不变；拖标签 / 按住方向键 / 拖滑条只写会话内 `prop-preview`（读属性经 `withPropPreview`），松开提交一个 `props` 决定；⌘/Ctrl 不拆分步长；同种多选一个决定、逐条试算并点名；Agent 提案字段由 `fieldChanges` 从命令推出、标在字段旁；时间线没读到写“时间线投影未读取”。
- 抽卡与生图（2026-11-06 起 `solocut-frontend-generation-v1`）：`/shot`（生图、抽卡、再抽）先回设置卡（描述、画幅、张数 1–4、参考、费用），按“生成 N 张”或全自动 `generate` 档才开工；卡的各组按 `requestId` 从仓库读；再抽这一张是 1 张的新组；张数不随模型档位。素材标签按任务与组、候选按镜头，“✦ 生成”只把 `/shot @片段` 填进 Agent；`TakeCard` 共用；筛选、保留、隐藏只是本页界面状态；素材徽标是进行中的任务数，不在眼前时完成发“生成”通知。
- 精剪其余标签（2026-11-06 起 `solocut-frontend-edit-panes-v2`）：字幕、音频、标记、文字、版本用 `PaneSection`（节标题不重复标签名）与 `pane-rows.ts` 的 `rowLook` / `ROW_LIST`（选中 accent、播放头行竖条、≥28rem 两列）、`Chip`、无框 `PaneEmptyNote`；标记的添加与复制清单在工具条，筛选在页面；标签正文是唯一滚动区。
- 跨 feature 只读引用只走 `public-model.ts`，且只有 readiness 可以引用。细节见 `client/solocut/AGENTS.md` 与已归档的 `client/solocut/openspec/changes/archive/2026-10-25-solocut-frontend-director-parity-v1/`。

## 工作台与入口（2026-10-28 起）

- 精剪每一侧要么是标签面板、要么是 56px 图标栏（图标 + 名称），同一侧从不同时出现，左侧打开时没有左栏；<760px 顶栏菜单按钮打开导航抽屉（工程、返回项目库与全部工具）；Agent 只有一个顶栏按钮（⌘/Ctrl+J 显示并聚焦输入）。
- 精剪是可操作的标签面板：壳层持有 Agent 所在一侧的整列（标签条 + 工具槽位 + Agent，300–480，默认 312），页面持有预览、另一侧面板与时间线；标签始终图标 + 名称（放不下时横向滚动、两端渐隐、“全部标签”菜单），可拖放、Alt 移动、“⋯”整理、收起成 56px 图标栏，三条分隔条可调；预览列不小于 560，放不下时非 Agent 一侧自动收成图标栏。布局存 `solocut.workbench.panes.v1`（Agent 位置仍以 `solocut.agent.placement.v1` 为准），个人布局预设存 `solocut.workbench.pane-presets.v1`；都只是本机界面偏好，不进草稿。
- 全屏 Agent 是当前页面上的叠加（`?agent=full`，页面留在下面且 inert），所以全屏里的精剪提案可以直接应用；旧 `/projects/:ref/agent` 重定向到 `edit?agent=full`。
- Agent 面板：对话流贴底跟随与“↓ 新消息”、长消息折叠、输入框增高与字数、`/` 只在开头（中文别名、收藏 → 最近 → 目录）、`/` `@` 选择器的详情条与 `@` 类型筛选和只预览的“定位”、输入框里的引用胶囊、托盘四段编号与“应用所选 N 项”、过期提案“重新规划”、“定位预览 · 未执行”只在时间线标出范围；会话历史是盖住面板正文的 sheet（全文搜索与命中跳转、置顶、就地重命名，仅本机）。
- 精剪时间线工具条承载播放控制与时间码，窄时按优先级收进“⋯”；预览下方是播放进度条（`role=slider`）；精剪不显示演示横幅，诚实标记写成短标签、完整句子放在提示与读屏描述里，禁用原因走按钮提示。细节见 `client/solocut/docs/design/page-ui-specs.md` §8、§10、§11 与已归档的 `solocut-frontend-unified-workbench-v1`、`solocut-frontend-agent-pane-v1`、`solocut-frontend-edit-workbench-polish-v1`。

## 用 Agent 制作（2026-10-30 起）

- 精剪草稿命令新增 `clip-add` 与 `replace-source`；生成（标题模板、Sonora 字幕、演示画面、候选）只把结果放进草稿，候选始终“未采用”，未接入的生成写原因。
- 版本在草稿顶层段 `edit_versions`，随显式保存合并写入；恢复不保存。
- 自动 / 全自动按权限矩阵写入，全自动只在勾选后于干净结束时保存；模型选择服务模式只有“本地规则”。细节见 `client/solocut/AGENTS.md` 与已归档的 `client/solocut/openspec/changes/archive/2026-10-30-solocut-frontend-agent-production-v1/`。

## OpenDesign 基线

以 `solocut-agent-editor/base.html` 为基线读取以下事实：

- `apple-token-contract`：颜色、字体、间距、圆角、阴影、焦点和动效。
- `project-library`：项目库布局和空状态。
- `agent-integration-entry`：Agent × 精剪入口。
- `continue-creation`：简报 → 协作 → 精剪成片路径（原型写“导演协作”，界面写“Agent 协作”）。

只迁移设计合同和交互语义，不复制 HTML、Next.js chunks、静态资源、IndexedDB 或 demo service。

## 后续阶段路由

开始新任务前先读取：

- `client/solocut/docs/architecture/next-phase-roadmap.md`
- `client/solocut/docs/verification/phase-acceptance-matrix.md`
- `client/solocut/docs/product/ceo-strategy-and-market-2026q4.md`

按单一阶段开工：

- `FRONTEND`：只修改 `src/`、前端测试和 mock；Go API 合同只读。
- `BACKEND`：只修改 `server/` 和后端证据；不做页面验收。
- `NATIVE`：只修改 `desktop/` 和 native bridge；浏览器 fallback 必须保留。
- `INTEGRATION`：只验证列出的最小真实链路，证据写入 `temp/integration-test-runs/<run-id>/`。

没有 PostgreSQL DSN、正式 auth、MyGo 平台依赖或 owner public contract 时，只对受影响的验收标记 `BLOCKED`/`INTEGRATION_PENDING`，不阻止独立文档或 mock 设计，不绕过合同。

已锁定 `D1=B`、`D2=A`、`D3=A`、`D4=A`、`A-D1`、`PD-1`–`PD-8` 与 `V2-D1`–`V2-D3`。M0–M7 本地基线（含石墨 `graphite` 默认主题 13 切片、M5a 本地 ASR、M5b 运行时/MCP、M6a 响度与无损交换、M6b 漫剧制片包、M7 工程收集重链与首屏 `<256KB` 预算）均已交付归档。V2 当前推进切片为：`solocut-m8-cli-mcp-skills-v1`、`solocut-m9-agent-ux-unification-v1`（统一 Agent 座舱与 `Alt+S` 跨区点选）、`solocut-m10a-mygo-v09-tray-lifecycle-v1`（MyGo v0.9 托盘/通知 + `apiVersion=13`）、`solocut-m10b-web-local-workspace-v1`（`MediaHostAdapter` + 浏览器零上传剪辑与按需懒加载 WebCodecs 导出）。默认 `review` 档保持 Proposal-Only / Ghost-Diff，仅当用户显式开启会话级 `auto / goal` 租约时允许范围内非锁定编辑经同一精剪桥原子写入单步可撤销草稿决定。

## 当前桌面与六端设计

- 桌面升级为 MyGo v0.9.0 + React/Vite WebView（`CGO_ENABLED=0`，`host="mygo"`、`apiVersion=13`，含 `mygo.NewTray` 系统托盘、`win.OnClose` 隐藏驻留、`NewNotification`、`Power.KeepRunning` 与 `LookTimelineFrame`）；普通浏览器由 `BrowserWebHostAdapter` 提供零上传本地选片、同源 `scfast1` 摘要、WebAudio 波形、剪映 `.zip` 下载与按需动态加载 WebCodecs 导出（参见 `docs/architecture/dual-host-mygo-and-web.md`）。绑定通过 `bun run desktop:generate` 生成，不手改生成文件。
- 顶栏只有一行（没有 48px 工具区；2026-11-07 起桌面精指针 `40px`、触屏 `48px`）：精剪的草稿状态与动作组经顶栏槽位进入，全屏 Agent 时与工作区、通知一起 `inert`；顶栏是两个弹性半列（动作组按右半列测量）。Agent 输入框的 `/指令`（技能也是 `/` 指令，如 `/duck`）与 `@引用` token 只改显示，没有 `$`；指令与技能由本地规则解析器展开、提案仍逐项确认，目录只有 `agent-commands.ts` 一份。唯一 AgentDock 在工作台各标签与全屏之间共享，任务目标放 composer/详情，不创建全局本地/云端模式或第二聊天栏。
- 用户已确认关闭窗口保留托盘，退出应用才停止本机执行；这是待实现需求，不能把已有 macOS keep-alive 当完整托盘。后台任务不能依赖 WebView 存活，云端任务不随桌面退出取消。
- 六端任务读取 `docs/design/hybrid-task-ui-spec.md`、`docs/protocols/hybrid-task-contract.md`、`docs/architecture/hybrid-runtime-delivery-plan.md`（均相对 SoloCut 根）。设计 change 为 `solocut-hybrid-runtime-design-v1`；实现另开 change，不把设计任务完成当运行能力完成。
- OpenDesign 保留 `solocut-agent-editor/base.html`，六端增量为 `hybrid-six-platform-v1.html`。MCP 过期先检查现有授权入口并初始化新会话；无法恢复才显式记 fallback。HTTP 不是 MCP，写成功还需读回 digest 和浏览器检查；不自动重启网关或改凭据。
- task/run/owner operation 分离；readiness、模型位置、数据外发和预算分别显示；unknown 只核对原 identity，离线不等于 failed，取消请求不等于已停止。手机保留云端 AI、任务与审批入口，不缩放整个时间线。
- 设备注册、WSS、通用 local/cloud runtime 的正式 owner 尚待准入。SoloCut facade 只拥有产品意图和投影；不得通过 MyGo bridge 暴露任意 executable/argv/cwd/env。

## 验证

规格变更使用：

```bash
cd client/solocut
openspec validate --all --strict --no-interactive
```

skill 变更使用：

```bash
scripts/skills.sh validate-custom
scripts/skills.sh profile validate client/solocut
scripts/skills.sh sync-target client/solocut
```

不要把规格校验写成测试、构建或真实联调通过。
