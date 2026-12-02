# RyuuAISkill

RyuuAISkill 是我长期维护的 Agent Skill 合集。它以显式的 `/ryuuji-ai-skill` 为统一入口，保留完整的 `/poteto-mode`，并提供存储审计、仓库梳理与交接、项目级按需 MCP 和多 agent 用户级提示词迁移。

Claude Code 是首要目标平台；仓库同时保留 pstack 对其他 harness 的兼容说明。

## 为什么做这个合集

这个合集解决四个实际问题：

- **入口集中**：通用工作流从同一个显式入口进入，不要求每个扩展都成为新的主入口。
- **项目默认干净**：扩展 skill 正文和任务级 MCP 默认不加载、不连接；名称和描述可以作为元数据存在。
- **任务隔离**：需要临时 MCP 的工作交给子代理或独立 `claude -p` 进程，详细工具输出不进入主会话，任务结束后 MCP 断开。
- **复用成熟实现**：保留 poteto-mode 的 playbooks、principles 和子代理，不重写一套相似架构。

## 包含什么

| 内容 | 作用 |
|---|---|
| [`/ryuuji-ai-skill`](./skills/ryuuji-ai-skill/SKILL.md) | RyuuAI 的显式统一入口，负责扩展路由和 poteto-mode 回退 |
| [`/poteto-mode`](./skills/poteto-mode/SKILL.md) | 原有的完整工程编排入口，可独立使用 |
| [`/storage-audit`](./skills/storage-audit/SKILL.md) | 只读分析目录冗余、缓存、压缩包副本和存储空间 |
| [`/agent-prompt-sync`](./skills/agent-prompt-sync/SKILL.md) | 分析各 agent 的用户级提示词，展示预期内容并生成独立普通文件 |
| [`/sharpen`](./skills/sharpen/SKILL.md) | 明确需求并优化、拔高、专业化、扩宽重写提示词（不擅自追加约束或验证） |
| [`/clean-handoff`](./skills/clean-handoff/SKILL.md) | 梳理仓库与仓库外 AI 临时产物，高自治清理并维护持久化单活交接文档 `docs/REPO_HANDOFF.md` |
| [Scoped MCP 约定](./skills/ryuuji-ai-skill/references/scoped-mcp.md) | 使用项目子代理的 inline `mcpServers`，在任务期间连接 MCP |
| [独立 MCP 会话](./skills/ryuuji-ai-skill/references/independent-mcp.md) | 使用独立 `claude -p` 进程和显式 MCP 配置执行一次性任务 |
| [`tests/scoped-mcp`](./tests/scoped-mcp/) | 验证两种隔离方式的 MCP 生命周期、权限和清理 |

`/poteto-mode` 没有被 `/ryuuji-ai-skill` 替代。你可以继续直接使用它。

## 安装

RyuuAISkill 使用仓库自带的 Node 安装器，无第三方安装依赖。克隆仓库后，在父目录运行：

```bash
git clone https://github.com/KatouRyuuji/RyuuAISkill.git
node ./RyuuAISkill/scripts/install.mjs --target "$HOME/.claude"
```

`--target` 是包含 `skills/` 和 `agents/` 的 Agent 配置根目录，Claude Code 为 `~/.claude`。其他 Agent 使用其官方配置根目录。

安装器完整复制 `skills/` 和 `agents/`，排除 `node_modules`，保留无关文件。重复安装相同内容不产生改动；同名但内容不同的目标默认拒绝覆盖。确认更新时追加 `--force`，旧文件保存在输出的 `backupPath`，中途失败会回滚。

完整安装包含 `poteto-mode` 按名称加载的全部工作流和原则技能。

## 使用

### 统一入口

```text
/ryuuji-ai-skill 对 D:\data 做 quick 存储审计，不写报告文件
```

RyuuAI 目前这样路由：

- 存储分析 → `storage-audit`。
- 用户级提示词分析、精简或同步 → `agent-prompt-sync`。
- 需要明确需求，或优化、拔高、专业化、重写提示词 → `sharpen`。
- 仓库梳理、清理内外 AI 临时垃圾并生成持久化进度/交接汇总 → `clean-handoff`。
- 需要任务级 MCP → 对应的预注册项目 agent 或独立 `claude -p` 进程。
- 其他请求 → 只进入一次 `poteto-mode`。

混合请求会先拆成明确任务，每个任务只路由一次。

### 直接使用 poteto-mode

```text
/poteto-mode 修复这个 bug，先复现，再修复并做运行时验证
```

原有的 playbooks、principles 和 `poteto-agent` 保持可用。

### 在项目中使用任务级 MCP

1. 在消费项目的 `.claude/agents/` 中定义 agent。
2. 在 agent 的 inline `mcpServers` 中配置任务专用 server，不把它作为父会话的常驻 `.mcp.json` 配置。
3. 新开会话，让 Claude Code 发现该 agent。
4. 通过 `/ryuuji-ai-skill` 派发匹配任务。子代理启动时连接 MCP，结束时断开，主会话只接收结果摘要或产物路径。

完整的 agent 示例、工具白名单和首次连接等待方式见 [`scoped-mcp.md`](./skills/ryuuji-ai-skill/references/scoped-mcp.md)。已有的常驻 MCP 不受影响。

### 使用独立 MCP 会话

需要与当前会话分开的进程时，按 [`independent-mcp.md`](./skills/ryuuji-ai-skill/references/independent-mcp.md) 创建临时配置并运行 `claude -p`：

- `--mcp-config` 与 `--strict-mcp-config` 只加载显式指定的 MCP。
- 一次性任务使用 `--no-session-persistence`。
- MCP-only 任务使用 `--tools ""` 禁用内置工具；`--allowedTools` 只负责权限放行，不是工具白名单。
- 进程退出后确认 MCP 已停止，再删除临时配置和目录。

### 同步用户级提示词

```text
/agent-prompt-sync 分析本机 agent 的用户级提示词并给出预期文件内容
```

skill 读取现有提示词，分析共同内容和各 agent 的附加内容，先贴出每个目标文件的完整预期内容，再在确认后写成独立可编辑的普通文件。下次同步重新读取当时的内容，不维护链接或同步状态。

[`ryuuji-user-prompt.md`](./skills/agent-prompt-sync/references/ryuuji-user-prompt.md) 可作为共同基础的模板。只有明确要求更新模板时才会修改它。

### 优化与拔高提示词

```text
/sharpen 帮我写一份新计费服务的接入文档
```

skill 只做三件事：明确需求、站在专业实践高度拔高/专业化/扩宽问题表述、输出紧凑可直接执行的重写提示词。严禁擅自添加用户未要求的约束、边界、格式规范或验证/测试清单，避免分散下游 LLM 注意力；不自动执行重写后的任务。

### 仓库梳理与持久化交接

```text
/clean-handoff 梳理当前仓库，清理内外 AI 临时产物并更新交接文档
```

skill 覆盖仓库内（未跟踪临时产物、`.gitignore` 补全、已合并干净的分支/worktree、轻量零引用清理）与仓库外 4 类关联目标（孤儿 worktree、`%TEMP%`/`/tmp` 临时产物、AI 工具关联本仓库的散落 scratch、父目录同族备份/导出包）。按 A/B/C 分级高自治执行，改后运行仓库验证，并将进度追踪、冷启动交接与历次梳理汇总持续写入单活文档 `docs/REPO_HANDOFF.md`；默认不自动 commit，永不自动 push。外部扫描规则与模板见 [`external-artifacts.md`](./skills/clean-handoff/references/external-artifacts.md) 和 [`handoff-template.md`](./skills/clean-handoff/references/handoff-template.md)。

## 设计思路

### 薄入口，单次路由

`ryuuji-ai-skill` 只维护扩展触发条件和路径。命中 RyuuAI 扩展时只执行该扩展；其他请求只交给一次 poteto-mode，不重复选择 playbook。

### 渐进披露

扩展 skill 使用 `disable-model-invocation: true`。需要时才读取正文、references 或脚本，避免所有说明同时进入上下文。

### 任务拥有 MCP 生命周期

inline server 随子代理启动而连接、随子代理结束而断开；独立进程只加载显式配置，并在退出时结束自己的 MCP。父会话保留自己的常驻 MCP，主流程负责路由、状态、审批和共享写入。

### 状态与编排复用 poteto

多 agent 编排继续使用 poteto-mode 的 playbooks 和子代理，不新增平行工作流。

### 仓库独立维护

RyuuAISkill 是独立的公开仓库，不设置指向原 fork 的上游同步，也不包含 `sync-pstack`。pstack 的来源说明和 MIT 许可继续保留，但不构成仓库同步关系。

## 目录

```text
skills/
  ryuuji-ai-skill/     # 统一入口和 scoped MCP 约定
  agent-prompt-sync/   # 提示词分析、完整内容预览与普通文件写入
  clean-handoff/       # 仓库梳理、内外 AI 临时产物清理与持久化交接
  sharpen/             # 明确需求并优化、拔高、专业化重写提示词
  storage-audit/       # 只读存储审计扩展
  poteto-mode/         # poteto 编排、playbooks 和状态脚本
  principle-*/         # poteto 原则叶子 skills
agents/                # pstack 子代理定义
scripts/install.mjs    # 无第三方依赖的事务安装器
tests/install/         # 安装冲突、备份、幂等与回滚测试
tests/scoped-mcp/      # 子代理与独立进程的 MCP 测试
docs/guide/            # pstack 使用指南
```

## 验证

在仓库根目录运行：

```bash
npx --yes bun install --cwd skills/poteto-mode/scripts --frozen-lockfile
npx --yes bun test --cwd skills/poteto-mode/scripts
npx --yes bun run --cwd skills/poteto-mode/scripts typecheck
bash skills/storage-audit/scripts/collect.test.sh
bash skills/poteto-mode/scripts/worktree-audit.test.sh
node tests/scoped-mcp/run.mjs
node tests/scoped-mcp/independent.mjs
node --test tests/install/install.test.mjs
```

storage-audit 的 quick 只读采集示例：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "skills/storage-audit/scripts/collect.ps1" -Target "D:/path/to/audit" -Mode quick
```

采集器只在系统临时目录写 JSON，不删除或整理目标目录。

## 许可与来源

本仓库使用 [MIT License](./LICENSE)。

仓库包含来自 pstack 的 skills、playbooks、agents 和相关文档，并保留 poteto 名称以维持使用兼容性。pstack 的来源包括 [`backnotprop/pstack`](https://github.com/backnotprop/pstack) 和 [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack)。
