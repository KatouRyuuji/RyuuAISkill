# RyuuAISkill

RyuuAISkill 是一套以个人实际工程工作流为核心的精简 Agent Skill 合集。输入 `/` 时只露出 **4 个高频顶层入口**，其余 7 个专项能力作为内置模块收口在 `/ryuuji-ai-skill` 下按需读取——既保持 `/` 菜单清爽不分散注意力，又确保低频模块平时零上下文元数据占用。

## 设计原则

- **克制 `/` 菜单暴露**：顶层 `skills/*/SKILL.md` 仅保留 4 个高频直达命令（均设 `disable-model-invocation: true`）；专项能力以普通 Markdown 模块存放于 `skills/ryuuji-ai-skill/modules/`，跨所有 Agent 不污染斜杠菜单。
- **职责正交、极简做薄**：扁平单跳路由，无多余中间抽象层，拒绝冗余流程与平台私有包袱。
- **任务级 MCP 隔离**：需要临时 MCP 的任务交给子代理 inline `mcpServers` 或独立 `claude -p` 进程，任务结束即断开。
- **默认可逆与收口**：临时报告、断点与实验产物收口到当前工作区被忽略的 `Tmp/` 目录，文件删除默认走系统回收站。

## 顶层 `/` 入口（4 个）

| 命令 | 作用 |
|---|---|
| [`/ryuuji-ai-skill`](./skills/ryuuji-ai-skill/SKILL.md) | 统一薄入口，按意图单跳路由到下方 7 个内置模块与任务级 MCP |
| [`/sharpen`](./skills/sharpen/SKILL.md) | 明确需求并优化、拔高、专业化、扩宽重写提示词（不擅自追加约束或验证） |
| [`/clean-handoff`](./skills/clean-handoff/SKILL.md) | 梳理 Git 仓库或非 Git 工作区，高自治清理内外冗余与 AI 垃圾，并维护 `docs/REPO_HANDOFF.md` |
| [`/show-me-your-work`](./skills/show-me-your-work/SKILL.md) | 生成单文件自包含、离线秒开的交互式 HTML 工作汇报、架构走查与决策追溯页 |

## `/ryuuji-ai-skill` 内置模块（7 个，不占 `/` 菜单）

| 模块 | 作用 |
|---|---|
| [`investigation`](./skills/ryuuji-ai-skill/modules/investigation.md) | 纯只读调研代码与系统机制，输出基于一手证据的心智模型或决策权衡 |
| [`bug-fix`](./skills/ryuuji-ai-skill/modules/bug-fix.md) | 原路径复现、活体信号观测与二分定位根因、最小修复与原路径复验 |
| [`refactor`](./skills/ryuuji-ai-skill/modules/refactor.md) | 保行为结构重构：锚定行为、先减后改、一步迁完调用方不留兼容垫片 |
| [`blast-radius`](./skills/ryuuji-ai-skill/modules/blast-radius.md) | 改动前排查 `grep` 扫不到的隐性破坏面，并按实证层级验证核心安全前提 |
| [`pause-safely`](./skills/ryuuji-ai-skill/modules/pause-safely.md) | 会话中途安全暂停，在仓库内 `Tmp/` 留冷启动断点笔记 |
| [`storage-audit`](./skills/ryuuji-ai-skill/modules/storage-audit/guide.md) | 只读分析目录冗余、可再生缓存、压缩包副本与磁盘空间（Windows/Unix 双轨脚本） |
| [`agent-prompt-sync`](./skills/ryuuji-ai-skill/modules/agent-prompt-sync/guide.md) | 分析本机各 Agent 用户级提示词，完整预览后写成独立可编辑的普通文件 |

任务级 MCP 与隔离测试：

- [Scoped MCP 约定](./skills/ryuuji-ai-skill/references/scoped-mcp.md)：通过项目子代理 inline `mcpServers` 隔离任务专用 MCP。
- [独立 MCP 会话](./skills/ryuuji-ai-skill/references/independent-mcp.md)：通过独立 `claude -p` 进程和显式 MCP 配置运行一次性任务。
- [`tests/scoped-mcp`](./tests/scoped-mcp/)：验证两种隔离方式的 MCP 生命周期、权限与清理。

## 安装

仓库内置零第三方依赖的 Node 事务安装器。克隆仓库后在父目录运行：

```bash
git clone https://github.com/KatouRyuuji/RyuuAISkill.git
node ./RyuuAISkill/scripts/install.mjs --target "$HOME/.claude"
```

`--target` 为对应 Agent 的全局配置根目录（如 Claude Code 为 `~/.claude`，Codex 为 `~/.codex`，Cursor 为 `~/.cursor`，跨 Agent 通用目录为 `~/.agents`）。

安装器复制 `skills/`（及存在的 `agents/`），排除 `node_modules`，保留目标目录中无关的既有 skill。相同内容重复安装幂等无改动；同名但内容不同时默认拒绝覆盖，确认更新追加 `--force`（旧文件保存在 `backupPath`，中途失败自动回滚）。

## 常用方式

```text
/sharpen 帮我写一份新渲染管线的架构说明
/clean-handoff 梳理当前工作区并更新交接文档
/show-me-your-work 生成本次重构的交互式 HTML 汇报
/ryuuji-ai-skill 调研这个渲染管线的数据流
/ryuuji-ai-skill 对 D:\data 做 quick 存储审计，不写报告文件
/ryuuji-ai-skill 同步本机各 agent 的用户级提示词
```

用户级提示词共同模板位于 [`ryuuji-user-prompt.md`](./skills/ryuuji-ai-skill/modules/agent-prompt-sync/references/ryuuji-user-prompt.md)。

## 目录结构

```text
skills/
  ryuuji-ai-skill/               # 统一薄入口、7 个内置模块与任务级 MCP 约定
    modules/
      investigation.md           # 只读系统调研与心智模型
      bug-fix.md                 # 实证复现、活体观测定位根因与最小修复
      refactor.md                # 保行为结构重构
      blast-radius.md            # 隐性破坏面排查与安全前提实证
      pause-safely.md            # 会话中途安全暂停断点
      storage-audit/             # 只读存储与冗余审计（含 PS1/Bash 采集脚本）
      agent-prompt-sync/         # 多 Agent 用户级提示词分析、预览与同步
    references/                  # Scoped MCP 与 Independent MCP 规范
  sharpen/                       # 需求澄清与提示词优化、拔高、专业化重写
  clean-handoff/                 # 广义工作区/仓库梳理、内外垃圾清理与持久化交接
  show-me-your-work/             # 单文件自包含交互式 HTML 汇报与决策追溯
scripts/install.mjs              # 无第三方依赖的事务安装器
tests/install/                   # 安装冲突、备份、幂等、回滚与无 agents 目录测试
tests/scoped-mcp/                # 子代理与独立进程的 MCP 隔离测试
```

## 验证

在仓库根目录运行：

```bash
node --test tests/install/install.test.mjs
bash skills/ryuuji-ai-skill/modules/storage-audit/scripts/collect.test.sh
node tests/scoped-mcp/run.mjs
node tests/scoped-mcp/independent.mjs
```

`storage-audit` 的 Windows `quick` 只读采集示例：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "skills/ryuuji-ai-skill/modules/storage-audit/scripts/collect.ps1" -Target "D:/path/to/audit" -Mode quick
```

## 许可与致谢

本仓库使用 [MIT License](./LICENSE)。部分工程工作流思路早期受 [`pstack`](https://github.com/backnotprop/pstack) 启发，现已彻底剥离并围绕个人工作流独立重写。
