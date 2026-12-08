---
name: ryuuji-ai-skill
description: RyuuAISkill 的显式统一入口：按意图单次路由到内置专项模块（调研、修 bug、重构、破坏面、安全暂停、存储审计、提示词同步）、任务级隔离 MCP 或独立高频 skill。Use for /ryuuji-ai-skill or requests to enter RyuuAI.
disable-model-invocation: true
---

# RyuuAI

显式薄路由入口：按请求意图匹配最贴合的一个模块或独立 skill，完整读取对应文件后直接执行。每个子任务只路由一次，不叠加多余中间层。

## 路由表

| 意图与场景 | 目标文件 |
|---|---|
| 只读调研代码/系统机制、建立心智模型或做技术决策查证 | `modules/investigation.md` |
| 实证复现缺陷、活体观测定位根因与最小修复 | `modules/bug-fix.md` |
| 保行为结构重构（先减后改、一步迁完不留兼容垫片） | `modules/refactor.md` |
| 改动前排查 `grep` 扫不到的隐性破坏面并实证核心安全前提 | `modules/blast-radius.md` |
| 会话中途安全暂停并在仓库 `Tmp/` 留冷启动断点 | `modules/pause-safely.md` |
| 只读分析目录冗余、可再生缓存、压缩包副本与磁盘空间 | `modules/storage-audit/guide.md` |
| 分析本机各 Agent 用户级提示词、展示完整预览并同步为普通文件 | `modules/agent-prompt-sync/guide.md` |
| 明确需求，优化、拔高、专业化、扩宽并重写提示词（不执行） | `../sharpen/SKILL.md` |
| 梳理工作区/仓库、高自治清理内外冗余与 AI 垃圾并更新 `docs/REPO_HANDOFF.md` | `../clean-handoff/SKILL.md` |
| 生成单文件自包含交互式 HTML 工作汇报、架构走查或决策追溯 | `../show-me-your-work/SKILL.md` |
| 任务级隔离 MCP（子代理 inline `mcpServers` / 独立 `claude -p` 进程） | `references/scoped-mcp.md` / `references/independent-mcp.md` |

## 路由规则

- 混合请求先拆成明确子任务，每个子任务只路由一次。
- 不命中上表任何专项能力的常规任务，直接按当前工作原则处理，不硬套无关流程。
