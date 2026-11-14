---
name: solocut-operator
description: "Use when an external agent (Claude Code, Codex, Pi) or human operator drives SoloCut via the solocut AI-native CLI or loopback MCP to inspect timelines/transcripts, simulate Ghost Diff proposals, check composite frames with look, import AI drama bundles, export OTIO/XML/EDL/SRT, or manage session-scoped auto-apply grants."
---

# SoloCut Operator

SoloCut 是可核对提案式 Agent 专业剪辑台与跨 Owner 制片消费端（`client/solocut`）。本 Skill 面向**使用 `solocut` CLI 或本机受控 MCP 驱动视频剪辑与单集总装**的操作者与外部 Agent，不修改 SoloCut 自身源码，也不改写 Scaena、Auctra、Sonora、Eikona 或 DriveBridge 的领域真源。

## 1. 先从当前连接环境发现合同（无 CLI 亦可独立运行）

已连接 SoloCut MCP 的客户端**不需要预装 `solocut` CLI**：

1. 先调用 `tools/list` 读取当前封闭 10 工具目录及各自的完整 `inputSchema`。
2. 再读取 `resources/read`：
   - `solocut://capabilities/readiness`（当前实例就绪度、活跃 `SessionPolicyGrant` 模式、错误码与恢复动作）
   - `solocut://schemas/proposal-v2`（结构化 `Proposal` 与 `EditDraftV2` 命令格式）
   - `solocut://docs/mcp-onboarding`（四步安全闭环）
3. 本机已安装 `solocut` CLI 时，可选用五模态命令做预检与配置生成（输出永远零明文密钥）：

```bash
solocut doctor --agent
solocut mcp status --json
solocut mcp config-snippet --client codex
```

外部客户端统一通过 `solocut mcp stdio`（自动按请求读取当前用户 `0600` `mcp-session.json` 转发至 `127.0.0.1` 轮换 Bearer 端点）连接，不要在配置文件硬编码一次性 Bearer。

## 2. 标准四步剪辑闭环（Discover → Inspect → Simulate & Look → Submit）

任何通过 MCP 或 CLI 发起的剪辑修改都必须遵守同源模拟与策略边界：

1. **确认目标工程身份（不凭相似名字盲改）**：
   - MCP：`solocut.project.list` → `solocut.project.read_readiness`
   - CLI：`solocut project list --agent` → `solocut project describe <project_ref> --json`
2. **读取脱敏时间线拓扑与词级转写**：
   - MCP：`solocut.project.read_timeline_map`（仅含 opaque `track_ref / clip_ref / asset_ref / media_digest` 与帧区间，零磁盘路径）与 `solocut.transcript.read`（检查 `stale=false` 后再按词级 `start_ms..end_ms` 切气口）。
   - CLI：`solocut sequence inspect <project_ref> --json`、`solocut transcript list <project_ref> --agent`。
3. **先试算 Ghost Diff，再用 `look` 看帧自检**：
   - 调用 `solocut.proposal.simulate` 检验 `ghost_diff`、`change_tier`（`edit | structure | protected`）与 `policy_decision`（`allow | ask | deny`）。
   - 涉及字幕、片头标题、画幅变换或调色时，调用 `solocut.preview.look`（最多 4 个关键 `at_ms` 时间码）检查标题是否压住字幕、安全框是否越界。
4. **提交提案并核对采纳状态**：
   - 默认 `review` 档：调用 `solocut.proposal.submit` 放入工作台 `ProposalTray`（`pending-review`），等待创作者在时间线 Ghost Diff 确认，随后用 `solocut.proposal.get` 查询是否 `applied`。
   - 会话级自动落轨（`auto / goal`）：仅当创作者在界面或经 `solocut policy grant <project_ref> --mode auto --if-match <etag>` 显式开启有效租约时，传入 `apply_if_permitted: true` 才允许范围内非删除、未锁定编辑原子落为单条可撤销草稿决定；若触发删除或超过 20 个片段，系统会自动降级放入 `ProposalTray`（`applied=false`），**不得重复盲提或试图绕过精剪桥**。

## 3. 双核心高频工作流命令速查

### 口播粗剪与无损交换导出

```bash
# 1. 检查工程与转写状态
solocut project describe <project_ref> --agent
solocut transcript list <project_ref> --json

# 2. 试算并提交结构化粗剪提案
solocut proposal simulate <project_ref> --file proposal.json --json
solocut proposal submit <project_ref> --file proposal.json --apply-if-permitted --json

# 3. 导出 OTIO / FCP7 XML / CMX3600 EDL / SRT 及诚实降级清单
solocut exchange export <project_ref> --format otio --out roughcut.otio --json
```

### AI 漫剧 `ProductionBundle v1` 只读核验与单集总装

```bash
# 校验并只读导入制片包（区分 owner_verified 与 unverified_bundle，不回写上游 Owner）
solocut bundle validate ./episode-01-bundle --json
solocut bundle import <project_ref> --from ./episode-01-bundle --json
```

## 4. 安全与失败恢复红线

- **禁止字段**：任何请求严禁携带 `executable`、`argv`、`args`、`cwd`、`env`、`shell`、绝对文件路径或 `api_key / token / authorization`，违者由 `ValidateRuntimePayload` 直接拦截。
- **未知状态不重提**：遇到超时、断连或 `unknown` 状态，只调用 `solocut.task.reconcile` 或 `solocut task reconcile <task_id> <run_id> --json` 对账原身份，绝不换幂等键重新发起副作用。
- **过期上下文恢复**：收到 `STALE_CONTEXT (-32009)` 或 `409 VERSION_CONFLICT` 时，重新读取 `read_timeline_map` 与最新 `ETag` 后重算，不强行覆盖创作者手动修改。
- **单槽凭据脱敏**：本地模型/BYOK 凭据只走 `solocut credential set <provider> --api-key-stdin --no-output` 或 `credentialctl`，不在命令行参数、日志或回执中出现真实密钥。
