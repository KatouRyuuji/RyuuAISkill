# 工作区外产物与广义副本扫描规则 — clean-handoff

> 执行 Phase 2 时按需查阅。**硬前提：工作区外任何清理必须先证明与当前项目/工作区的强归属关系，禁止跨项目误伤；所有文件删除一律移入系统回收站。**

## 强归属证据标准（至少满足其一）

1. **Git 登记证据**：出现在当前仓库的 `git worktree list --porcelain` 输出中，或其 `.git` 文件明确 `gitdir:` 指向当前仓库的 `.git/worktrees/*`。
2. **显式路径/内容证据**：文件或目录名包含当前项目名或完整路径 slug，且抽读头部/元数据确认引用了当前工作区路径或 remote URL。
3. **工程身份证据**：满足 [../../ryuuji-ai-skill/modules/storage-audit/references/ecosystem-patterns.md](../../ryuuji-ai-skill/modules/storage-audit/references/ecosystem-patterns.md) 的工程身份字段匹配（如 `package.json` name、`Cargo.toml`、`pyproject.toml`、`ProjectSettings`、`.idea.<真名>`、`.git/config` remote）。

仅凭泛名（`tmp`、`backup`、`logs`、`output.json`、`test.png`）**不得**归入当前工作区清理范围。

---

## 1. 并行工作副本与孤儿工作树（Git + 非 Git 广义场景）

### A. Git Worktree（仅 Git 模式）

- 唯一事实源：运行原生 `git worktree list --porcelain`（不依赖外部脚本，也不凭记忆手猜路径）。
- 重点核查常见外部落点是否残留未注销空壳：
  - 父目录兄弟目录（`<repo>-*`、`<repo>-worktrees/`）
  - Cursor：`~/.cursor/worktrees/<repo>/`（Windows：`%USERPROFILE%\.cursor\worktrees\<repo>\`）
  - Claude Code：`<repo>/.claude/worktrees/` 或外部派生的 worktree 目录
- 对每个非主 worktree 逐项核实：
  1. `git -C <wt> status --porcelain`（是否完全干净，无未提交改动 `wip` 或未跟踪代码文件）；
  2. `git merge-base --is-ancestor <wt-head> <base>`（提交是否已完整合入基线）；
  3. 是否仍被当前会话、近期未结束会话或用户置顶会话占用（有疑问一律降为 B 级）。
- **定级**：同时满足「已合入基线 + 工作区干净 + 无活跃占用」→ **A 级**（记录路径、分支名与 `HEAD` SHA 后 `git worktree remove` + `git worktree prune`）；任一不满足 → **B 级**。

### B. 非 Git 并行工作副本、临时拷贝与引擎/IDE 派生目录

- 面向无 `.git` 的工程（如 Unity/Unreal/Godot 工程、研究/设计/脚本目录）或人工/AI 额外拷出的临时工作目录：
  - 扫描父目录深度 1 与常见临时派生路径，识别带强工程身份匹配的并行副本（如 `<proj>-copy`、`<proj>-exp`、`<proj>-test`、AI 临时克隆目录）。
- **定级**：**一律 B 级**，列出正本与副本的工程身份、文件数/体积与修改时间差异，交由用户确认正本后再移入回收站。

---

## 2. 系统临时目录与外部散落日志/输出

### 扫描范围

- Windows：`%TEMP%`（通常与 `%LOCALAPPDATA%\Temp` 同路径），以及必要时核查用户反映或本工作区外相邻盘符/根目录下由 AI 随手创建的带本工作区名称前缀的孤立目录或日志（**绝不全盘扫描，只按强关联特征定向核查**）。
- macOS / Linux：`/tmp`、`$TMPDIR`。
- **禁止扫描或清空整个系统临时目录。**

### 典型目标与定级

| 典型产物 | 判定要点 | 默认级别 |
|---|---|---|
| 带本工作区强关联标识的 AI 临时日志、调试输出、临时截图、采集 JSON | 路径/内容可确认归属当前工作区，且无运行中进程持有句柄 | **A 级**（移入回收站） |
| 已退出 `claude -p` 独立任务残留的临时 MCP 配置与临时目录（见 [../../ryuuji-ai-skill/references/independent-mcp.md](../../ryuuji-ai-skill/references/independent-mcp.md)） | 先确认对应 `claude` 及子 MCP 进程已退出，且非用户持久化配置 | **A 级**（移入回收站） |
| 安装/验证脚本异常中断留下的临时夹具目录（如 `<slug>-*-test-*`） | 确认当前无对应进程在跑 | **A 级**（移入回收站） |
| 归属不完全明确、位于工作区外 C/D 盘自定义目录、或近期刚修改的文件 | 可能被其他进程或项目使用 | **B 级**（或跳过） |

---

## 3. 各 AI Agent 关联本工作区的临时产物与异常链接

> 此类目录紧邻工具配置与会话状态，**默认归 B 级（列出路径与证据，确认后再移入回收站）**。

| 工具 | 仅允许检查的本工作区关联临时项 | ⛔ 严禁触碰（C 级红线） |
|---|---|---|
| Claude Code | 本工作区明确对应的临时子代理输出、已废弃临时 worktree | `~/.claude/CLAUDE.md`、`~/.claude-alt/CLAUDE.md`、`~/.claude/settings*.json`、`~/.claude/rules/`、`~/.claude/projects/<slug>/*.jsonl` 对话转录、`~/.claude/skills/` |
| Codex | 本工作区明确对应的临时运行产物/scratch | `~/.codex/AGENTS.md`、`~/.codex/config.toml`、`~/.codex/sessions/` |
| Cursor | `~/.cursor/worktrees/<repo>/` 孤儿工作树（按第 1 节处理）、明确的一次性导出物 | `~/.cursor/rules/`、`%APPDATA%\Cursor\User`、`~/Library/Application Support/Cursor`、`state.vscdb*`、聊天记录 |
| Antigravity / Gemini | 明确关联本工作区且已完结的一次性 `scratch/` 临时产物 | `~/.gemini/config/`、活跃会话目录、非本工作区 brain 目录与全局扩展 |

- **异常链接与快照排查**：若发现指向当前工作区、且未经用户确认创建的 symlink / hardlink / junction / 临时快照目录，一律列为 **B 级**（解除链接本身不删原目标，等用户确认后再处理）。
- 若盘点中发现大体积跨项目全局缓存（npm/pnpm/pip/cargo/Docker VHDX/浏览器缓存/本地模型），不要在此 skill 越界清理，提示用户另行调用 `/ryuuji-ai-skill` 做 `storage-audit`（`machine` 模式）只读盘点。

---

## 4. 父目录相邻副本、备份与导出压缩包

### 扫描范围

- 仅扫描工作区父目录**深度 1**，筛出与当前项目同名、同前缀或同工程身份的候选：如 `<proj>-bak`、`<proj>-old`、`<proj>_YYYYMMDD`、`<proj>*.zip` / `.7z` / `.rar`。

### 判定与处置规则（一律 B 级，绝不自动删除）

1. 复用 [../../ryuuji-ai-skill/modules/storage-audit/guide.md](../../ryuuji-ai-skill/modules/storage-audit/guide.md) 的 L2（压缩包 vs 目录）与 L3（同族多版本）判定标准：
   - 压缩包只读中央目录（Windows 用 .NET `ZipFile`，Unix 用 `unzip -l` / Python `zipfile`；`.7z`/`.rar` 仅在有 `7z` 时列清单），**禁止整包解压**。
   - 核对工程身份字段、条目量级与正本关系（当前活跃正本优先于静态快照副本）。
   - 存在 mtime 冲突、缺工具核验或体积量级差 >2× 未解释时，标「未验证」，仅呈报，不建议删除。
2. 呈报 B 级表时写明「保留方 = 当前正本及理由」，建议处置统一为**移入系统回收站**。

---

## ⛔ 工作区外绝对红线速查

以下对象永远归 C 级，禁止提议自动删除：

- 任意 AI 工具的全局提示词、全局规则、MCP 常驻配置、扩展/插件安装目录、用户对话历史与 transcript；
- 本地模型权重（Ollama、HuggingFace、LM Studio、Torch）；
- 凭证、SSH/GPG 密钥、`.env` 备份、云盘同步目录、系统目录与回收站本体；
- 无法证明归属当前工作区的任何其他项目目录或文件。
