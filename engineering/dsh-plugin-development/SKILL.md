---
name: dsh-plugin-development
description: "Use when building, reviewing, or cleaning up a DeepSeek Harness (DSH 0.2.x) plugin (DSH 插件): choose official client surfaces, register global pages / right-pane tabs, serve data through exact fetch routes, test a lazy-CJS bundle in a throwaway host, and prevent custom tab/pane/window systems. Carries the host facts verified for dsh 0.2.1-rc.2."
---

# DSH Plugin Development

用于 DeepSeek Harness（DSH）host/client 插件的设计、实现、清理和评审。先选官方表面，再写内容；不要用自建 Workspace/tab strip/pane 复制 DSH 窗口系统。下面的“已验证宿主事实”来自 `dsh@0.2.1-rc.2` 的源码与一次性宿主实测（证据与重跑脚本见 `cli/dsh-media-studio/docs/design/native-extension/`：`01-evidence-ledger.md`、`tools/verify-ledger.mjs`、`tools/spike-host-surfaces.mjs`）。宿主升级后先重跑它们。

## 先判断表面

| 需求 | 官方机制 | 边界 |
|---|---|---|
| 左侧栏全页/项目工作台 | `sidebar.panellist`（list，id）+ `main`（keyed，key = 同一 id） | 一次一个主页面；入口图标组件只收 `{ size, active }`；选中态与 hover 同一填充，插件**不能**加强调标记 |
| 会话右侧监视器 | `ctx.sidebarRightTabs` + `sidebar.right.pane.tab` + dockkit | tab strip/split/float/fullscreen 都由 DSH 提供；**右栏只在选中 Conversation 时存在**，全局页期间不挂载 |
| Header 动作 | `conversation.session.header.utilities` | 空白会话（新建对话）不显示；Companion 入口在那里只能是右栏 Start tile |
| 会话内主区域视图 | `conversation.view` | session-scoped；不要和全局页重复承载同一项目 |
| Agent 实时状态 | Session Projection + `useProjection` | 只在会话作用域槽可用；`main` 页读不到 |
| 数据 | 精确 Fetch 路由（见下） | 不读 owner 私有状态/凭据 |

**先决定表面模型，再写组件。** 同一职责只给一个主入口。

## 两条硬规则

1. **不自建 tab/pane/window 系统。** 不写 dock、可拖拽/可分离的 tab strip、split、float、fullscreen、theater overlay、icon rail；右侧 pane 只用官方 dockkit。页内固定区域（主 pane + Inspector，可收起/加宽/窄屏互换）是页面布局，不算窗口系统（Media Studio 设计 21）。
2. **页面内 tabs 不是 dockable tabs。** 全局面板没有公开 page-tabs slot：页面 tabs 只能是 ARIA tablist 的 section navigation，不拖拽、不 pin、不 split、不 detach。

## 已验证宿主事实（dsh 0.2.1-rc.2；0.2.2-rc.1 增补见下）

**启用与生命周期**

- 启用：`dsh plugin --profile <p> add <目录>` 以 `link:` 安装；包自带的 `cordis.patch.yml` 即启用，无需再改 profile（SP-01）。`engines.dsh` 必须等于运行时版本。
- 全局页：`ctx.slots.inject('main', () => ctx.slots.register({ name:'main', key: ID, locale: NS }, Page))` + `ctx.slots.inject('sidebar.panellist', () => ctx.slots.register({ name:'sidebar.panellist', id: ID, order, label: () => t('panel'), locale: NS }, Icon))`。`label` 用函数，随语言即时更新（SP-16）。
- **无 URL 路由，激活面板只在内存**：重载后一律回原生首页；插件**不要**在启动时调用 `selectPanel`；`ctx.layout.selectPanel(null)` 回首页且不抛错（SP-10、SP-12）；热重载后已打开的插件页回到首页，`<style>`/入口不重复（SP-19–22）。
- 副作用一律走 `ctx.effect(() => disposer, '标签')`；`<style>` 在 effect 里创建/移除。`ctx.scope` 不可直接访问（会抛 `cannot get property "scope" without inject`）。
- locale：`ctx.locale.register(ns, { zh, en })` 要求两种语言齐备；读取 `ctx.locale.getLocale().active`；切换触发 `ctx.on('locale/change')`（SP-14、SP-15）。

- **内网访问**：DSH 拒绝 `--host 0.0.0.0`（会把远程代码执行暴露到网络），只能绑具体网卡地址。推荐保持 loopback，前面放反向代理，并用 `--trusted-host <host:port>`（可重复）扩展 `/api` 的 Host/Origin 栅栏。代理原样转发 Host、支持 WebSocket、关闭缓冲，不要改写 Host/Origin。cookie 按 Host authority 签发，`HttpOnly; SameSite=Strict`，TLS 监听时才带 `Secure`。`--public-url` 只改打印的地址，不授予任何信任。launch token 每次进程重启都会变。

**数据通道**

- **`ctx.connection.rpc.handle` 对第三方插件不可用**：注册即抛 `cannot get property "webServer" without inject`（即使声明 `inject: ['webServer']`，SP-03/04）。**不要用，也不要留回退分支。**
- 用精确 Fetch 路由：`ctx.connection.fetch.register({ path: '/api/<插件>/rpc', methods: ['POST'], requestBody: 'buffered', fetch })`（路径必须在 `/api` 下）。仅 owner 可达（无 Cookie → 401，SP-06）；客户端取消在毫秒级到达 `request.signal`（SP-05）；50 MB 缓冲体可通过（上限 300 MiB，SP-08）；**处理器抛异常会变成无正文 HTTP 400（SP-07）——必须自己 try/catch 并返回 `{ ok:false, error }` JSON**。客户端用 `fetch(new URL('api/<插件>/rpc', document.baseURI), { method:'POST', credentials:'same-origin', signal })`。
- 宿主**没有**媒体令牌；`/api/file?path=` 暴露绝对路径、整文件读入、无 Range。媒体要自建短 TTL token + realpath 白名单 + Range（见 07 §6）。
- 宿主没有面向插件的数据目录 API：偏好写 `<DSH_HOME>/plugin-data/<插件>/` 下的原子文件（临时文件 + rename，0600）；**不用 web 存储**。

**视觉与组件**

- 字号设置（10–22）**只影响会话内容**，壳与全局页恒 16px：插件用 `rem`，不随设置缩放。全局页是居中 960px 列，页边距 `0 48px 48px`，区块 gap 32px。
- 只用语义 token（`--dsw-alias-*`、`--dsw-font-family`、`--ds-font-family-code`）；不要使用值为空的 alias（`bg-l1`、`bg-layer-4`、`fill-l1`、`fill-l2`、`fill-tertiary`、`fill-tsp-secondary`、`label-quaternary`、`separator-primary`、`--dsw-focus-ring-color`）；无 spacing/density token；浅色下 `label-tertiary` 3.71:1、`label-caption` 2.13:1 不达标，次要文字用 `label-secondary`；状态色（warn/success）单独不承载含义，用形状 + 文字。
- primitives（288 个导出）无类型无文档，宿主指南禁止 `require`；种子模块只有：`react`、`react/jsx-runtime`、`react-dom`、`react-dom/client`、`@deepseek-ai/cordis`、`zod`、`@tanstack/react-virtual`、`@deepseek-ai/dsh-client-store`、`-ui-slots`、`-ui-primitives`、`-ui-dockkit`。client bundle 把它们标 external，不打包第二份 React。
- 宿主用容器查询（900/560px）；`main` 页没有宽度 hook，需要时自己用根节点 `ResizeObserver`。Chrome 145 支持 `popover` 与容器查询（SP-17/18），桌面端 Chromium 版本未验证。

**页内复用宿主输入框（`shell.overlay` + 原生对话，2026-10-29 断网 spike 7/7）**

- `shell.overlay`（list，root，点击穿透）条目若声明会话级子槽 `children: { '<key>': { kind:'single', scope:'session' } }`，组件就会收到 `SessionProvider` 与 `renderSlot`。槽位机制通用，不限右栏 tab。
- 子槽组件收到会话标准属性，包括 `sessionId`、`useSession`、`useConversation`、`useInput`、`inputActions`（`captureInsertion` / `insertText` / `setDraft` / `submit`）和 `renderFactorySlot`。`renderFactorySlot('conversation.content', {variant:'embedded', phase, hero:false}, {slots:{views}})` 渲染完整原生对话（@、/、附件、模型、权限、发送）；`views` 里 `props.renderSlot('conversation.session', {view:'chat'})` 是聊天记录。
- 当前会话的公开来源：`ctx.sessions.list` 行的 `retainedBy.mainView > 0`。全局页期间它仍是当前会话。行里有 `cwd`、`displayTitle`、`running`、`updatedAt`、`blank`。
- 绑定：`ctx.sessions.retain(id, { source })` 得到引用后传给 `<SessionProvider session={ref}>`，release 放到下一拍，让宿主子树先卸载。`ctx.sessions.create({ cwd })` 在同目录新开会话；`ctx.uiWorkspace.openSession(id)` 切到对话页，草稿随会话保留。
- 收成「只有输入框」的输入条：factory 不变，只让 `views` 槽位组件在条形态下不渲染 `conversation.session`（展开时再渲染）。编辑器与草稿不重挂；`views` 组件由宿主渲染在插件树内，能读插件的 React context。插入文字只用公开的 `inputActions.captureInsertion()` + `insertText()`（带草稿修订 CAS），状态胶囊用根级 `useSessionStatus`（`pendingInteraction` / `completionUnread` / `running`）。
- 嵌入内容会裁切宿主自己的 @ / / / + 建议列表（列表向上弹出，但挂在内容框里，框是 `overflow:hidden`）。条形态下在 `views` 里放一块空让位区：MutationObserver 发现 `[role="listbox"]` 后，按它的实际顶边在绘制前撑高让位区，列表关闭后归零。浮层以底边定位，输入框不动；页面底部留白要扣掉让位区高度。宿主内容根加 `isolation:isolate`，插件自己的菜单才能盖在输入框上（2026-10-29 断网 spike 7/7 用命中测试验证）。
- 一会话一编辑器：只在 `usePanelInfo().activePanelId === 本页` 时渲染，切页与对话视图在同一次提交里卸载。宿主菜单的 Esc 会 `preventDefault`，只在未处理时收起自己的面板。
- 可选服务：`ctx.inject(['slots','sessions','uiWorkspace'], sub => …)` 在子 fiber 里注册，宿主缺服务时不加载，顶层 `inject` 不变。
- 浮层在 `.ms-root` 之外：样式 token 与重置要挂在自己的浮层根上，重置不要作用到宿主内容。

**原生 @、结构化 chip 与已发消息渲染（2026-10-30 断网探针 `mentions-spike` 6/6，真实插件 `composer-dock-spike` 11/11）**

- @ 来源：`ctx.inputTriggers.registerSource({ trigger:'@', name, order, showGroupTitle, candidates(session,{query,signal}), onPick → { insert:{ source, ref, label, clipboardText } }, openReference(session,{ref}), codec:{ clipboardText(ref), serialize(ref, signal) } })`。
  - 菜单行只显示图标、`label ?? name` 和 description，按 `section` 分组；`hint` 不显示，原型等标注只能写进 section。
  - 图标以 `createElement(icon,{size:14})` 渲染在插件 CSS 之外，所以图标要自带尺寸和描边属性。
  - 不相关的会话返回 `[]`，不要造提示行。
- chip 由宿主绘制：`@` + 标签，最宽 240px，带 `data-composer-chip="<source>"`；点击调用该来源的 `openReference`。插件改不了 chip 的外观，也**不能从草稿里移除 chip**。所以"已在输入框"不要做成 `aria-pressed` 开关，状态改读 `useInput` 的 `occurrences[{source, ref, label, invalid?}]`。
- 页面按钮的结构化插入（CP-B1）：`ctx.conversation.input.for(ctx.sessions.binding(id).ctx).insertReference(ref, span)`，`span` 取自会话子槽的 `inputActions.captureInsertion()`。
  - span 过期时返回 false，原文不丢；重新取 span 再试即可。
  - `phase` 为 `submitting` / `adjudicating` 时输入框锁定，要排队，不能丢。
  - `toggleSource(name, { trigger:'@', query:'', quoted:false, position:'inline', span })`（经 `inputTriggers.sessionOf(actx)`）打开只含一个来源的菜单。
- `codec.serialize(ref, signal)` 只拿到 ref 字符串，返回值原样成为发送文本，气泡里显示的也是这段文本，所以要写成人和模型都读得懂的一行。
  - 抛错时整次发送失败，草稿恢复。
  - 用 `WeakMap<signal, bytes>` 累计本次发送的字节。
  - 重载后插件内存是空的：只对能确定已失效的引用抛错，其余按 ref 里的身份发送。
- 已发消息：`ctx.uiConversation.userText.register({ id, order, match(text, from) })` 配合按 key 注册的 `conversation.user.text.node`（key = 规则 id），props 为 `{ node, raw, interactive }` 加 `inject` 的返回值。
  - order 小于 30 时先于宿主文件规则。
  - 气泡里的 top-layer `popover` 不会被裁切；React 18 类型没有 `popover`，用 ref 回调设置。
  - 助手回复的 markdown 是封闭的（只认 http/https/mailto），引用会显示为原文。
- 进入全局页时外框的列动画期间，`[data-shell-overlay]` 的父元素带 `data-animating`。
  - 嵌入对话的稳定属性：`[data-conversation-content]`（变量 `--dsh-composer-card-max-width` / `--dsh-composer-side-clearance`）、`[data-conversation-scroll]`（`scrollbar-gutter:stable` + `margin-right:2px`）、`[data-composer-card]`。条形态下用属性选择器覆盖，卡片才居中。
  - 页面矩形在 layout 阶段发布，卸载时清空；显示前等矩形稳定、动画结束、composer 变为 active（加超时）；条高记在模块内存里。
  - **坑**：`:not([data-ready]){visibility:hidden}` 这类门也会把元素移出无障碍树，每种形态（例如最小化小球）都要带上该属性；jsdom 单测发现不了，要靠真实宿主用例。
- 窄屏（实测 390 / 768）时，宿主左栏收起为 56px 图标栏，账户菜单按钮（`[data-slot="settings.launcher"] button`）在它底部。浮层默认的宽度和位置要限制在页面矩形（`.ms-root`）之内，不能只限制在视口之内，否则会挡住宿主的按钮（2026-10-30 `composer-dock-spike` l）。

**给模型的工具、工具卡与轮次尾部（2026-10-31 断网 `conversation-spike` 5/5，本地桩模型）**

- 模型工具：宿主半边 `ctx.inject(['tools'], (sub) => sub.tools.register(definition))`，放在可选子 fiber 里，宿主没有该服务时不启动。
  - definition 可以是普通对象：`{ name, description, parameters, output: { schema, render(value), presentationMeta?(args, value) }, isConcurrencySafe?(args), execute(args, exec) }`，`parameters` 与 `output.schema` 用原始 JSON Schema。
  - 注册时检查输出形状、schema 子集和 `timeoutMs`；`run_code` 是保留名。返回绑定调用方 fiber 的 disposer。
  - 注册后描述会进入**每个**会话 agent 的提示（全局花 token）。描述里写清何时调用、参数从哪来；返回样例数据时要在结果里告诉模型。
  - `exec` 有 `signal`、`callId`、`agent`，没有 sessionId / cwd。
  - 持久化的 `tool/result` 是 `{ turn, step, message:{ content, source:{ kind:'tool', callId }, toolCallId, isError }, error?, meta? }`：`meta` 来自 `presentationMeta`，只在成功时有；`execute` 返回的值本身不持久化。
  - dsh-tools 不是种子模块，插件运行时不要导入它，参数自己校验；宿主 bundle 别带进 React（包测试锁导入白名单）。
- 工具卡：`tool.call.toolview` 是会话作用域 keyed 槽位，key = 工具名，第三方可注册；未注册的 key 用通用行。
  - props `{ phase:'preparing'|'start'|'result', block, useDisclosure, callId, toolName, cwd, home, openFile, loadImage, inspect }`。
  - `block.args.value(key)` 惰性读参数；start 阶段有 `argsRaw`；result 阶段有 `meta`、`isError`、`error.code`（`interrupted` 表示用户停止）、`content`。
  - 卡片只信 `meta`，`meta` 缺失或损坏时只显示标题。
  - **坑**：轮次完成后宿主把工具行收进 "Completed in …" → "Called tools"，卡片高度为 0，Playwright 判为 hidden，要先展开这两层。
- 轮次累加器：`ctx.uiConversation.events.register(definition)`，按 `kind` 唯一（重复注册抛错）。
  - `match` 以事件类型为键，返回 `{ id, role:'start'|'update' }`：最早的 start 建上下文，其后的匹配（包括 start）都走 `update`。**某一轮在第一个 start 之前收到 update，这一轮会一直抛错**；能路由到还没有上下文的轮次的 match 一律答 `start`（见下节 PTC 子调用）。
  - `buildLocationData(context, scope, previous)` 返回 `{ kind:'turn', turn, key, value }`，`key` 必须等于 `kind`；值不变时返回 `previous`，保持引用。读取用 `TurnLocation.data.get(key)`。
  - `target` 与 `buildViewNode` 要么都给，要么都不给；只有状态时都不给。
  - `user/message` **没有 turn 字段**（在 `turn/start` 之后进入），路由不到轮次上下文。本轮用户消息要从 `useChat` 的 `chat.nodes.turnDataSource(turn, 'user' | 'steering')` 读：引用稳定，配合 `useSyncExternalStore` 使用。
  - 压缩副本的 `surfaceOp` 不是 `append`，不算新证据。
- 轮次尾部：`conversation.chat.turnTail` 是会话作用域 list 槽位（`{ name, id, order, locale, inject }`），没有 select，没有内容时组件自己返回 null。
  - props 为 `{ turn, seq, openFile }`，加会话标准件。
  - **轮次进行中也会渲染**（这时没有操作行）。所以"发出了调用"不等于"读到了"，要等成功结果再计入。
- 槽位注册时带 `locale: NS`，组件就能拿到 `t`。插件渲染在宿主气泡里的 chip 和卡片也要跟随界面语言。
- 测试用本地桩模型（不调用任何 provider）：在一次性 profile 的 `cordis.patch.yml` 里追加两行。
  - `- id: llm-pi-ai`，`config.providers.<名>: { api: openai-completions, baseURL: http://127.0.0.1:<port>/v1, headers: { Authorization: Bearer stub }, defaultMaxTokens, models: [{ id, name, contextWindow }] }`；
  - `- id: agent-default-model`，`config: { provider: <名>, model: <id> }`。
  - 桩用 `node:http` 返回 SSE：每个 chunk 带 `finish_reason`，结束块为 `stop` 或 `tool_calls`，usage 放在最后一块。
  - 宿主会把时间等上下文作为 **user 消息**追加在最后，所以找用户引用要扫所有 user 消息。会话标题生成也会调默认模型，但不带工具，按是否带工具区分主请求。`codec.serialize` 的返回值原样出现在这两种请求里。
  - **坑**：清空草稿时不要直接点输入框，可能点到 chip，触发 `openReference` 跳走。用 `editor.evaluate(el => el.focus())` 聚焦，再按 Ctrl+A、Delete。

**模式（智能体预设）与 codemode（PTC）（2026-11-02 断网 `modes-refs-spike` 11/11、`drama-mode` 8/8，本地桩模型；Media Studio 设计 30）**

- 模式就是智能体预设（`@deepseek-ai/dsh-agent-preset`；内置 standard / ptc / minimal / cordis，见 `dsh-web-app/presets/*.patch.yml`）。插件在自己的 `cordis.patch.yml` 里插入一行预设（`config.id`、显示名、描述、order），子行照抄已装 ptc 预设各行（注明来源版本，测试里逐行比对防漂移），再加 `dsh-persona` 和自己的包行。
  - 子行按包名解析。同一个包再写一行 `config: { role: 'agent' }`，是同一模块的第二次 `apply`，与主实例共用模块状态：主实例在 `ctx.effect` 里设模块级句柄（清理时只清自己设的那个），agent 行经句柄用主实例的数据通道。
  - 子行不能发布根服务（"Preset services require isolate realms"），只能注册工具、提示段和技能。子行注册的工具只在该预设可见，并遮蔽同名全局工具；根上注册的工具在所有预设可见，描述进所有会话。
- codemode 就是宿主自带的 PTC（`dsh-agent-tool-presentation { mode: ptc }`）：模型只看到 `run_code`，其余工具变成生成的 TypeScript SDK。不要自建沙箱。
  - 参数和 `output.schema` 都生成类型：对象不写 `additionalProperties:false` 会多出 `& Record<string, JsonValue>`；只有描述的 schema 生成 `JsonValue`；属性的 `description` 变成 JSDoc。
  - 返回值按 `output.schema` 校验，不符抛 `ToolOutputError`。schema 子集只有 `type/oneOf/properties/required/additionalProperties/items/enum/const` 和描述类字段，没有 `maxItems/minimum/pattern`，上限在 `execute` 里自己卡。值用显式字段挑选构造，不要展开外部对象。
  - 程序里失败的子调用抛 `ToolCallError`，只剩消息。读不到、没连接、超上限这类可预期情况作为正常结果返回（例如 `problem: { code, why }`），程序才能接着跑；界面按 `code` 用界面语言说，不显示给模型的 `why`。
  - 子调用照常走宿主的策略、审批和日志（id `<parent>:ptc:<n>`），中间结果不进对话。工具卡照常经 `tool.call.toolview`（key = 工具名）渲染，`block.parentCallId` 是 `run_code` 的调用 id，适合画成程序卡下的紧凑行。
  - 每个子调用有一条 `tool/ptc-dispatch` 事件：`{ name, parentCallId, rootCallId, subCallId, arguments, content, isError, meta }`，**没有 turn**；失败的子调用没有 `meta`。
- 轮次累加器收子调用：`match` 只看到这一个事件。在 `run_code` 的 `tool/call`（带 turn）上记下"调用 id → 轮次"，dispatch 按 `rootCallId`（退回 `parentCallId`）查表路由。所有 match 都答 `start`（宿主采纳第一个，之后的按 update 送进来）；`start` 从 Context 的 id 取轮次，并核对 `match.location.turn` 与它一致，不一致不计（同一个调用 id 可能在别的会话出现过）。
- 会话与模式：`ctx.sessions.create({ workspaceId, agentPreset })` 返回 id、不跳页。**只给 `cwd` 建出的会话不属于工作区，不能开始**；`workspaceId` 从 `workspaces.list`（按 `sessionIds` 或路径）找，找不到时退回 `cwd` 并告诉用户。预设名单 `remote.agentPresets.list()`，会话行的模式在 `projectionValues.agentPreset`。页内不要用 `uiWorkspace.startSession`（会切走当前视图）。
- 技能：`ctx.skills.register({ name, description, whenToUse, content, source:'runtime' })`，`name` 必须是 kebab-case。在预设子行注册的技能只在该模式出现，用户从 `/` 的技能组选，模型也能调用。
  - 没有显示名或别名，`/` 菜单按名字过滤（`rankByName`）：中文输入搜不到英文 kebab 名；`description` 只有一种语言，英文界面也显示它。
  - 宿主的技能行选中时只返回 `{ text: '/<name> ' }`，编辑器按技能来源的 lexicon 标记这段文字，发送时宿主把 `<skill_content name="<name>">` 放进请求。所以插件自己的 `/` 来源可以用中文词补技能行、返回同样的文字，效果与宿主行相同。2026-11-02 Media Studio `drama-mode` h 验证。
    - 会话有哪些技能，读 `inputTriggers.sessionOf(actx).lexicon.getSnapshot().get('/')`（公开的 `InputTriggerController.lexicon`，技能目录到达后由技能来源填入）；不要看预设 id：子代理会话的行带着父会话的预设，但宿主不为子代理加载技能。lexicon 变化时宿主会重新问打开着的菜单。
    - 宿主（编辑器标记和服务端触发）只认出现在开头或空白后面的 `/<name>`；`，/`、`：/` 也会打开菜单，但插进去的命令不生效，要补空格。选中参数只有 `position`（`leading` / `inline`）和检测坐标的 `span`，没有文字；公开的 `InputState.draft` 是复制文本形式（chip 写成 `@[…](…)`），只有草稿里没有 chip 时才能按 `span` 取前一个字符。
    - 候选的 `label` 是显示名，与 `name` 不同时宿主把 `name` 跟在后面显示；技能行把命令放在 `name`，用户就看得到会插入什么。宿主的 `rankByName` 按字母顺序可跳字匹配。

**@ / `/` 菜单预览与 `/` 来源（同上 spike）**

- 宿主的 @ / `/` 菜单是 `conversation.input.overlay` 列表槽位里的一项。插件照同样写法注册自己的条目，`inject: (sessionId) => inputTriggers.sessionOf(sessions.scope(sessionId)).menu` 拿到同一个菜单 store（`sessionOf` 在会话代际失效时抛错，要捕获）。
  - 状态 `{ open, hit, generation, groups:[{ source, status, items }], highlight:{ source, index } | null }`，行的 `value` 是来源自己给的值（例如 ref）。只读 `open / groups / highlight`，形状不对就不画。
  - **高亮跨代际保留**，`scrollIntoView` 只在高亮变化时调用：再次打开菜单时高亮可能停在上次的行、不在视口里，回车选的也是它。预览照高亮画即可，不要自己猜"可见的第一行"。
  - 条目组件要用会话标准件 `useInput`，没有时整个条目不渲染。
- 编辑器 chip 没有悬停钩子：第 n 个 `data-composer-chip="<source>"` 对应 `useInput().occurrences` 里按位置排序的第 n 个本来源引用，插入、删除、撤销后都成立；数量对不上就不画。
- `/` 来源：`registerSource({ trigger:'/', name, … })`。**`name` 是菜单分组的键和标题**，同一触发符下唯一，`/` 来源不要与 @ 来源同名。不显示分组标题时 `showGroupTitle:false`，每行用 `section` 写分区词。
- `/` 选中插入"chip + 文字"：`onPick` 返回 `'handled'`，用 `conversation.input.for(actx).insertReference(chip, span)` 放 chip，再用**同一个输入框**的 `inputActions.insertText(text, captureInsertion())` 补文字。返回 `{ text }` 时，里面的 `@[…](…)` 不会变成 chip。选中不要发送。
  - **文字要等一拍（`setTimeout(0)`，微任务不够）**：回车 / Tab 选中时，`onPick` 在编辑器自己的 Lexical 更新里执行（Enter 命令 → arbitrate → pick → onPick），这次更新要等 `onPick` 返回才提交。提交前 `captureInsertion()` 给的是旧光标和旧修订号，`insertText` 照样接受，于是文字丢失或插进用户原有的文字中间。鼠标点选在更新之外，看不出问题，所以要测键盘路径。
  - 宿主在 chip 后补一个空格，除非后面本来就是空格；那时光标紧贴 chip，文字要自己带前导空格。chip 在检测坐标（detect text）里占一个字符（U+FFFC），`captureInsertion().start === span.start + 1` 就说明没补空格。
  - 单测可以加载已装宿主的 `dsh-client-ui-conversation/lib/client.js`（经 `window.__ModuleLoader__` 取 factory，把 `SessionInputShell` 补进 exports），在 jsdom 里用真实输入框和编辑器测；键盘路径用 `editor.registerCommand` + `dispatchCommand` 模拟。没装 DSH 时跳过（Media Studio `tests/client/host-input.ts`）。
- 不要注册 `commands.register` / `commandUi.register`：名字和宿主命令撞了，整个命令组会消失。

**owner CLI（Media Studio 的数据源）**

- 只经 owner CLI 的 `--json`，argv 直接 `execFile`，无 shell；客户端不能提交 argv/路径。
- **Scaena 分镜表（v0.2.1 实测，设计 26）**：
  - 公开只读命令是 `storyboard table show <breakdown> --project --view summary|full --page-size 1..500 --continuation --json --no-remote`，摘要视图为 `scaena.storyboard_table_view.v1alpha1`。
    - 每行有 `scene_ref`、`shot_ref`、`order`（场内序号）、`planned_duration_micros`、`cells`（字段名 → 文本，引用列表是 JSON 字符串）和 `restricted_fields`。
    - 摘要视图没有场次标题。插件只用 summary，受限字段（台词、画面提示词）只写名字。
  - **失败信封不统一**：分镜表找不到或参数错时，退出码是 0，`status:"failed"`，原因在 `data.error_code`；目录没有初始化时，退出码是 1，原因在 `error.code`。以 JSON 为准，不看退出码。
  - **没有任何命令能列出项目的集、分镜表或候选**：`breakdown_ref` 只出现在 `table adopt` 的回执里。插件要让用户连接（粘贴）引用，先读一次再保存。
  - **两种候选互不支持**：`table adopt` 采纳的候选，`breakdown show` 会返回 `OWNER_CONTRACT_UNSUPPORTED`；反过来，模型拆解（`breakdown run`）生成的候选，`table show` 也会返回这个错误（源码可见，没有不调用模型的造法）。
  - **离线造测试数据**：在临时项目里执行 `scaena init`，再执行 `storyboard table adopt episode:<任意> --document=<storyboard.document.v1alpha1 JSON> --template=template:production_detail --template-version=1 --idempotency-key=<k> --source-authorized --confirm --json --no-remote`。不需要先导入原文。`node scripts/capture-fixtures.mjs --only=storyboard` 可以重新捕获这些夹具，并只合并分镜表文件的出处记录。
  - **读也会写**：只有空的 `.scaena/`、没有索引库时，读取会建出约 5 MB 的 `index.sqlite`，所以预检要找 `.scaena/project.json`。索引库是旧版本时，打开就会迁移。
  - **演示命令**：`asset center`、`library`、`detail`、`character bible show`、`storyboard board` 输出的是与项目无关的演示数据，不能当真实数据展示。
- **Scaena 资产登记（v0.2.1 实测，设计 27）**：
  - 公开只读命令是 `asset list --project --limit --cursor --sort --json --no-remote`（`scaena.asset.list_page.v0.1`）和 `asset versions <ref> --project --json --no-remote`（`scaena.asset.version_page.v0.1`）。
  - **卡片只有引用和状态**：`asset_ref`、`kind`（媒体）、`role`、`status`、`version_ref` 和四个决策轴（`scaena_admission`、`subject_freeze`、`production_acceptance`、`current_usability`）；没有名称、缩略图和说明。卡片的 `version` 恒为 0，当前版本要从 `version_ref` 的 `:vN` 解析。
  - **默认排序 `updated_desc` 翻页丢页**：第二页为空，`total_count` 却还有。翻页一律用 `--sort=ref_asc`。
  - **在没有初始化的目录里 `asset list` 会建出整个工作区**（`.scaena/project.json`、约 5 MB 的 `index.sqlite`）：没有 `.scaena/project.json` 绝不起进程。
  - `asset versions` 查不存在的资产也是 success，只是版本为空；`blob_ref` 是内容的 sha256。
  - **不要用 `asset show`**：它是旧投影，JSON 里有受管文件的本机路径（`local_object_path`）。`asset view show` 会报 "character view directory is unsafe"。
  - **离线造测试数据**：`scaena init` 后执行 `asset ingest <文件> --asset asset:<id> --role character|location|prop --project <p> --json --no-remote`（可加 `--permission granted --review-status approved`；只验证过空格分隔的参数写法）。导入后卡片状态不一定等于导入时给的审阅结论。`node scripts/capture-fixtures.mjs --only=assets` 重新捕获夹具。
  - Eikona 的资产以运行为中心（`eikona assets list [run_id]`），没有项目归属，不能当项目资产库。
- **Scaena 剪辑时间线与视频镜次（v0.2.1 实测，设计 28）**：
  - **时间线读取是隐藏动作**：`edit revision inspect --session=<edit-session:…> --project --json --no-remote` 输出 `scaena.edit.timeline_view.v1`（回答里 `command` 是 `scaena.edit.revision.inspect`），但 `edit --help` 只列出 `--session` 等参数，不列动作，`edit revision inspect --help` 打印的也是通用帮助。不要据帮助判断"没有这个命令"，要直接运行一次，并检查回答的 `command`。
  - 视图有片段（`clip_ref`、源和时间线的入出点，毫秒）、字幕（`event_ref` 和起止，**没有文本**）、音频轨（`stem_ref`、`gain_db`，**没有位置**），以及会话版本、修订、画幅和帧率；没有媒体路径。
  - **没有列出剪辑会话的命令**；会话引用是确定的：剧本格式的导入按集生成 `edit-session:episode:<集>`。插件要让用户连接，先读后存。
  - 找不到会话时退出码 1，错误码是 `edit_session_not_found_<会话引用>`（引用拼进了错误码，按前缀判断）。在没有初始化的目录里运行，会建出 `.scaena/index.sqlite`。
  - **离线造测试数据**：`edit import-script --from=<aistarslab.episode_edit_script.v1> --source-revision=<s> --idempotency-key=<k> --confirm --project <p> --json --no-remote`，媒体只要是项目里存在的普通文件（可用 ffmpeg 生成纯色片段）。片段引用是 `clip:<脚本里的镜头编号>`，不是分镜表的 `shot:` 引用。`node scripts/capture-fixtures.mjs --only=timeline` 重新捕获夹具（夹具文件名要带 `edit-` 或 `take-` 前缀，否则 `--only` 合并时会漏掉）。
  - **不是读取**：`edit timeline` 会写生产工作流图，`edit render` 不带修订时用固定的测试媒体，`shot board` 是演示数据，`video task show` 会带凭据访问 provider。HTTP 后端的 timeline-view 和 MCP 的剪辑工具在 v0.2.1 没有接线。
  - **镜次（VideoRun）不能按镜头列出**：生成任务导入的视频进资产登记，类型 `video`，角色 `<provider>_generated_video`（Seedance 换角是 `seedance_role_swap_video`）。`asset list --filter=kind:video` 有效；`--filter=shot:<ref>` 在合同的允许列表里，但查询忽略它，会返回全部资产。list 和 versions 都不公开镜次属于哪个镜头、哪次运行。
- **“读”命令并非零写入**：Scaena/Auctra/Sonora 会建 SQLite 辅助文件，Sonora 在未初始化目录隐式建 `.sonora/`，Eikona 首次读取登记项目。调用前必须做标记文件预检（无标记不调用）并披露；文档与验收不得写“零写入”。仅 Scaena 有 `--no-remote`；其余只能标“本机调用”。Anatomia 的 `doctor`/`config` 忽略 `--help` 直接执行，不能用 `--help` 探测。

## 0.2.2-rc.1 增补事实（2026-11-07 实测，来源：agent-surface 集成）

- 已装宿主漂移到 `0.2.2-rc.1`（`engines.dsh` 等值约束需同步）。**模型轮次会前置注入 user 消息**：`Time sampled while preparing turn <N>, step <M>: <timestamp>`（宿主自带 `@deepseek-ai/dsh-time-context` 插件）、`Current runtime context. This snapshot supersedes …`，以及智能体预设首轮的技能 `<system-reminder>` 内容；会话开场可能只有注入内容（stub-model 测试对它回纯文本即可）。任何读“最后一条 user 消息”的测试/代码必须先过滤这些前缀（实现例：`cli/dsh-media-studio/tests/integration/agent-surface.test.mjs` 的 `realUsers`）。
- 标题生成是无 tools 的独立请求，正文含会话消息 JSON；按“自己的消息”筛请求时要排除它。

## 设计页面 / Tab

写实现前先看 `cli/dsh-media-studio/docs/design/native-extension/00-index.md`（表面模型、范围、逐页设计、状态词表、组件与 token 映射、概念图）。旧稿 `docs/design/page-and-tabs.md` 已被取代，不要当依据。要点：

1. 表面模型：项目页、Conversation、Companion 各自职责，不重复。
2. 状态：loading / empty / error / partial / stale / unknown / forbidden / needs_contract / 未初始化；“空”只在信封能证明时显示；不伪造数据。
3. 行与胶囊选中 = 低对比填充 + 字重 + `aria-selected`；展开 = 箭头 + 浅填充；行首不画强调色条。分区/详情 tab 可用 2px 墨色下划线，卡片选中可用 2px 强调色描边环（Media Studio 设计 21）。
4. 状态 = 图标形状 + 文字；文字动作是真按钮；辅助小字 ≥ 12px。
5. 中英文案整句 key，不拼接。

## 验证

```bash
pnpm typecheck
pnpm test
pnpm build
pnpm pack:plugin
pnpm test:integration   # 真实宿主 + 真实 owner 验收，写 temp/integration-test-runs/<run-id>/
```

- **client apply 单测**：fake ctx 捕获 slot 注册，断言注册面恰为允许的 slot（首切片：`main` + `sidebar.panellist`），没有 `conversation.view`、hero、自建 tab/pane，启动不调用 `selectPanel`。
- **bundle 测试**：在 VM 里加载 lazy-CJS factory，断言 `require` 只请求种子模块、无第二份 React。
- **真实宿主**：`DSH_HOME=<临时目录> dsh --profile P --from-default-profile web --help`（建 profile）→ `dsh plugin --profile P add <目录> --offline` → `dsh --profile P --no-open --port 0`；放在 `unshare -rn` 里断网；Playwright + 系统 Chrome。`--from-default-profile` 只拷随包模板、按 `$DSH_HOME` 解析，不读用户的 `web`。工具：`docs/design/native-extension/tools/host-harness.mjs`。
- **`web` profile**：永不修改。用户自己在跑的 `dsh --profile web` 会改写 `~/.dsh/profiles/web/cordis.patch.yml`，所以指纹要“每次运行前后各取一次”，不要跨小时对比。
- 不运行 race；不打印 secrets；`openspec validate <change> --strict --no-interactive`。

## 反模式

- 自建 Workspace/可停靠 tab strip/icon rail/三栏及以上 pane/theater；全局页、conversation view、右栏 tabs 同时放同一项目内容。
- 用 `rpc.handle` 做第三方插件通道；处理器不 catch 异常（宿主会吞成无正文 400）。
- 给模型的工具返回原型或样例数据，却不在结果里说明，模型会把它当成真实制作数据转述；或者把 turnTail 里"发出了调用"当成"读到了"。
- 为了显示场次标题等内容改用 owner 的 full 视图，或把 owner 扣下的受限字段原文交给页面或模型；让模型触发读取用户没有连接过的 owner 对象。
- 把服务 readiness 卡塞满首页；在空白 hero 假设 view ring 或 header 按钮可见。
- 为了“看起来快”造 fixture/假 stage/假 asset；fixture 只能由环境变量开启并带不可关闭横幅，且不得作为 owner 行为证据。
- 声称“读取零写入”“本地读取”（对没有 `--no-remote` 的 owner）；用 `--help` 探测 Anatomia。
- 对状态只用颜色；文字动作做成无边线裸文字；行选中画强调色条。
- 对“宿主盖戳 generation”的作用域做乐观更新，或在客户端自增 generation：读请求在宿主**收到时**盖戳、写入落盘后才递增，较早发出的读答复可能在写答复之后到达并把旧状态放回去。改为：等宿主答复再应用；只采纳宿主的戳；较新代数胜出，同代内后发请求胜出；只有发出时间晚于已应用答复的请求答出更低代数才当作宿主重启。
- 在输入框上方另做引用预览条，或用没有身份的纯文字冒充引用：引用应是原生 chip（`registerSource` + `insertReference`），已在草稿的状态读 occurrences；`selectPanel` 只在用户点击 chip 回到对象时调用。
- 悬停卡、菜单高亮预览为了"信息全"去发起读取：预览只用内存里已有的数据（引用缓存、持久化的工具 `meta`），没有就显示身份卡。
- 让焦点停在会被 re-render 卸载的按钮上而不处理（焦点掉到 `<body>`）：在页面容器上做焦点救援（被卸载的焦点元素 → 最近仍存在的有意义祖先），并让表单 / 确认条关闭时显式回到触发它的按钮；live region 每次播报换一个新节点，否则连续两次相同文案不会再读。

## Media Studio 参考

- 设计入口：`cli/dsh-media-studio/docs/design/native-extension/00-index.md`
- 首切片 change：`cli/dsh-media-studio/openspec/changes/dsh-media-studio-settings-overview-v1/`
- Foundation 说明：`cli/dsh-media-studio/docs/foundation.md`
