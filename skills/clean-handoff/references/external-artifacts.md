# 仓库外 AI 垃圾与临时产物扫描规则 — clean-handoff

> 执行 Phase 2 时按需查阅。**硬前提：仓库外任何清理必须先证明与当前仓库的强归属关系，禁止跨项目误伤。**

## 强归属证据标准（至少满足其一）

1. **Git 注册证据**：出现在当前仓库的 `git worktree list --porcelain` 输出中，或其 `.git` 文件明确 `gitdir:` 指向当前仓库的 `.git/worktrees/*`。
2. **显式路径/身份证据**：文件或目录名包含当前仓库名或完整路径 slug，且抽读头部/元数据确认引用了当前仓库路径或 remote URL。
3. **工程身份证据**：满足 [../../storage-audit/references/ecosystem-patterns.md](../../storage-audit/references/ecosystem-patterns.md) 的工程身份字段匹配（如 `package.json` name、`Cargo.toml`、`pyproject.toml`、`ProjectSettings`、`.idea.<真名>`、`.git/config` remote）。

仅凭泛名（`tmp`、`backup`、`logs`、`output.json`、`test.png`）**不得**归入当前仓库清理范围。

---

## 1. 孤儿 Git Worktree

### 扫描范围

- 唯一事实源：先跑 `git worktree list --porcelain`，不要只凭记忆手猜路径。
- 有 bash 时优先只读运行 [worktree-audit.sh](../../poteto-mode/scripts/worktree-audit.sh)（`bash "<本skill>/../poteto-mode/scripts/worktree-audit.sh" [-b <base>] "<repo>"`）。
- 重点核对常见外部落点是否残留未注销空壳：
  - 仓库父目录兄弟目录（`<repo>-*`、`<repo>-worktrees/`）
  - Cursor：`~/.cursor/worktrees/<repo>/`（Windows：`%USERPROFILE%\.cursor\worktrees\<repo>\`）
  - Claude Code：`<repo>/.claude/worktrees/` 或外部派生的 worktree 目录

### 活跃占用与定级

- 参考 [../../poteto-mode/playbooks/worktree-cleanup.md](../../poteto-mode/playbooks/worktree-cleanup.md)：先核查是否被当前会话、近期未结束会话或用户置顶会话占用。有疑问一律降为 B 级。
- **A 级（直接清理）**：同时满足「已合入基线 + `git status --porcelain` 为空 + 无活跃/置顶会话占用」。清理前记录路径、分支名与 `HEAD` SHA，执行 `git worktree remove <path>` 与 `git worktree prune`。
- **B 级（暂停确认）**：含未提交改动（`wip`）、未合入提交、未跟踪有价值代码、疑似活跃会话占用，或脱离 `git worktree list` 的残留目录。

---

## 2. 系统临时目录（`%TEMP%` / `/tmp`）

### 扫描范围

- Windows：`%TEMP%`（通常与 `%LOCALAPPDATA%\Temp` 同一路径）
- macOS / Linux：`/tmp`、`$TMPDIR`
- **只按当前仓库名、路径 slug 或明确关联前缀定向过滤，禁止全量遍历或清空临时目录。**

### 典型目标与定级

| 典型产物 | 判定要点 | 默认级别 |
|---|---|---|
| AI 临时日志、调试输出、临时截图、采集 JSON（如 `storage-audit` 临时结果） | 路径/内容可确认属于本仓库，且无运行中进程持有句柄 | **A 级** |
| 已退出 `claude -p` 独立任务残留的临时 MCP 配置与临时目录（见 [../../ryuuji-ai-skill/references/independent-mcp.md](../../ryuuji-ai-skill/references/independent-mcp.md)） | 先确认对应 `claude` 及子 MCP 进程已退出，且非用户持久化配置 | **A 级** |
| 仓库测试/安装器异常中断留下的临时夹具目录（如 `<repo-slug>-*-test-*`） | 确认当前无测试进程在跑 | **A 级** |
| 归属不完全明确、或最近数分钟内刚修改的文件 | 可能属于活跃进程或并发会话 | **B 级**（或跳过） |

---

## 3. 各 AI Agent 关联本仓库的散落临时产物

> 此类目录紧邻工具配置与会话状态，**默认归 B 级（列出路径与证据，确认后再删）**；仅当文件本身明确为已完结的一次性 scratch/导出物且用户明确授权时清理。

| 工具 | 仅允许检查的本仓库关联临时项 | ⛔ 严禁触碰（C 级红线） |
|---|---|---|
| Claude Code | 本仓库明确对应的临时子代理输出、已废弃临时 worktree | `~/.claude/CLAUDE.md`、`~/.claude/settings*.json`、`~/.claude/rules/`、`~/.claude/projects/<slug>/*.jsonl` 对话转录、`~/.claude/skills/` |
| Codex | 本仓库明确对应的临时运行产物/scratch | `~/.codex/AGENTS.md`、`~/.codex/config.toml`、`~/.codex/sessions/` |
| Cursor | `~/.cursor/worktrees/<repo>/` 孤儿工作树（按第 1 节处理）、明确的一次性导出物 | `~/.cursor/rules/`、`%APPDATA%\Cursor\User`、`~/Library/Application Support/Cursor`、`state.vscdb*`、聊天记录 |
| Antigravity / Gemini | 明确关联本仓库且已完结的一次性 `scratch/` 临时产物 | `~/.gemini/config/`、活跃会话目录、非本仓库 brain 目录与全局扩展 |

若盘点中顺带发现大体积全局缓存（npm/pnpm/pip/cargo/Docker VHDX/浏览器缓存/本地模型），不要在此 skill 越界清理，提示用户另行调用 `/storage-audit`（`machine` 模式）。

---

## 4. 本仓库父目录相邻副本、备份与导出压缩包

### 扫描范围

- 仅扫描仓库父目录**深度 1**，筛出与当前仓库同名、同前缀或同工程身份的候选：如 `<repo>-bak`、`<repo>-old`、`<repo>_YYYYMMDD`、`<repo>*.zip` / `.7z` / `.rar`。

### 判定与处置规则（一律 B 级，绝不自动删除）

1. 复用 [../../storage-audit/SKILL.md](../../storage-audit/SKILL.md) 的 L2（压缩包 vs 目录）与 L3（同族多版本）判定标准：
   - 压缩包只读中央目录（Windows 用 .NET `ZipFile`，Unix 用 `unzip -l` / Python `zipfile`；`.7z`/`.rar` 仅在有 `7z` 时列清单），**禁止整包解压**。
   - 核对工程身份字段、条目量级与正本关系（当前活跃 Git 仓库正本优先于无 `.git` 的静态快照副本）。
   - 存在 mtime 冲突、缺工具核验或体积量级差 >2× 未解释时，标「未验证」，仅呈报，不建议删除。
2. 呈报 B 级表时必须写明「保留方 = 当前正本仓库及理由」，且建议处置统一优先**移入系统回收站**而非永久删除。

---

## ⛔ 仓库外绝对红线速查

以下对象永远归 C 级，禁止提议自动删除：

- 任意 AI 工具的全局提示词、全局规则、MCP 常驻配置、扩展/插件安装目录、用户对话历史与 transcript；
- 本地模型权重（Ollama、HuggingFace、LM Studio、Torch）；
- 凭证、SSH/GPG 密钥、`.env` 备份、云盘同步目录、系统目录与回收站本体；
- 无法证明归属当前仓库的任何其他项目目录或文件。
