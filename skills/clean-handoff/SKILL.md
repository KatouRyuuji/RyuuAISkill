---
name: clean-handoff
description: 梳理项目或工作区并提升整洁度，高自治清理内外冗余、AI 临时垃圾、散落日志/链接与孤儿工作副本（兼容 Git 仓库与非 Git 工程目录），并在目录内维护持久化单活文档 docs/REPO_HANDOFF.md（进度追踪、冷启动交接、历次梳理汇总）。显式调用，默认不自动触发。Triggers on "clean-handoff", "clean_handoff", "仓库梳理", "工作区整理", "清理仓库", "提升整洁度", "清理AI垃圾", "生成交接文档", "进度汇总与交接".
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
disable-model-invocation: true
---

# Clean & Handoff — 项目梳理、清理与持久化交接

梳理目标项目或工作区（支持标准 Git 仓库、多仓库工作区、游戏引擎/资产工程与非 Git 目录）的结构、版本控制状态、轻量死代码，以及工作区外关联产生的 AI 临时产物、散落日志、异常链接与并行工作副本；按风险分级执行高自治清理，验证改动，并将当前进度、冷启动交接与历次清理汇总持久化到单一活文档（默认 `docs/REPO_HANDOFF.md`）。

本 skill 目录：`SKILL.md`（主协议）· [references/external-artifacts.md](references/external-artifacts.md)（外部产物与广义工作副本扫描规则）· [references/handoff-template.md](references/handoff-template.md)（单活文档模板与更新规则）。

复用的仓内能力（纯 Markdown 协议，零新增脚本）：

- 缓存分层与同族副本/压缩包身份判定：[../ryuuji-ai-skill/modules/storage-audit/guide.md](../ryuuji-ai-skill/modules/storage-audit/guide.md) 与 [../ryuuji-ai-skill/modules/storage-audit/references/ecosystem-patterns.md](../ryuuji-ai-skill/modules/storage-audit/references/ecosystem-patterns.md)

## 核心原则（不可违反）

1. **高自治但不越界**——仅 A 级确定零风险项直接清理；凡有潜在丢失风险、涉及已追踪/正式文件删改、未提交/未合并改动、活跃会话占用、唯一副本或外部归属不清的项（B 级），必须暂停并附证据请用户确认。
2. **先证归属，再动工作区外**——清理目标工作区外任何条目，必须具备强关联证据（Git worktree 登记、明确包含项目路径/slug、或工程身份字段匹配）；禁止跨项目误伤。
3. **收口归类而非随处散放**——确实需要保留的临时或实验文件，引导按职责/类别收敛进项目内专用目录（如 `Tmp/`、`Test/`）并配置忽略（优先 `.gitignore`，协作仓库不便改公共忽略时写 `.git/info/exclude`）；重复使用的内容应提示持久化、正式化，而非长期依赖缓存或临时文件。
4. **删除默认可逆**——删除文件或目录一律移入系统回收站，禁止直接 `rm` / `Remove-Item` 永久删除（仅用户明确要求时例外；无回收站环境移入项目内待删隔离目录或暂停询问）。
5. **不改核心业务逻辑**——轻量代码整洁只处理已证明零引用的孤儿脚本、死代码和未引用资源；不做大范围目录重组或架构重构。
6. **改后必验，红灯回滚**——凡修改或删除了源码、脚本、配置或忽略规则，必须实跑项目现有检查（测试/类型检查/构建/lint）；任何验证失败立即恢复对应改动，禁止带着红灯交接。
7. **单活文档持久化、默认不自动 commit**——进度追踪、冷启动交接与历次汇总统一写入单活文档（上半部幂等刷新，下半部按日期追加，不篡改历史）；改动留在工作区供用户审查，仅在明确要求时执行本地 `git commit`，永不自动 `git push`。

## 输入与模式

| 参数 | 默认值 | 说明 |
|---|---|---|
| 目标路径 | 当前 Git 仓库根（非 Git 目录则为当前工作区根目录） | 先尝试 `git rev-parse --show-toplevel`；非 Git 目录时直接以当前工作区根运行，自动跳过 Git 专属步骤 |
| 运行范围 | 全量（工作区内 + 工作区外 + 更新交接） | 支持按用户要求限定为「仅区内」「仅区外」「仅更新交接」或 `dry-run`（纯只读盘点，不做任何删改） |
| 合并基线 `--base` | 仅 Git 模式生效：依次探测 `origin/HEAD` → `origin/main` → `origin/master` → 本地主干 | 用于判定分支与 Git worktree 是否已完整合入 |

## 风险分级与执行门禁

| 级别 | 判定标准 | 典型对象 | 执行方式 |
|---|---|---|---|
| **A 级（零风险直接清理）** | 可证实无业务内容、无未提交/未合并丢失风险、无活跃进程或会话占用、归属唯一明确 | ① 工作区内**未纳入版本追踪**（非 Git 目录须核实非正式源码/资产）的明确临时产物（`*.tmp`、`*.bak`、`*.log`、调试截图、一次性验证输出、无业务价值的 AI 临时草稿）与空目录；② 轻量可再生测试/分析缓存（`coverage/`、`.pytest_cache/`、`.mypy_cache/`、`.ruff_cache/`、`TestResults/` 等）；③ Git 模式下同时满足「已合入基线 + 工作区干净 + 非活跃/置顶会话占用」的孤儿 worktree，以及已完整合入基线、非当前检出、未绑定 worktree 且非主干/保护分支的本地陈旧分支；④ 系统临时目录（`%TEMP%`/`/tmp`）或外部散落位置中带强本工作区归属且无进程锁定的 AI 临时文件、散落日志与已退出 `claude -p` 临时 MCP 配置；⑤ 补全 `.gitignore`（或 `.git/info/exclude`）中缺失的明显临时目录/AI 产物忽略规则 | **直接执行**。删除任何分支或 worktree 前先记录分支名/路径与 `HEAD` SHA；文件系统删除一律移入回收站 |
| **B 级（暂停，逐项确认）** | 存在潜在丢失、影响业务/资产完整、重建代价高或归属存疑 | ① 任何**已纳入 Git 追踪**（或非 Git 目录下的正式代码/资产/文档）的删除、迁移或精简（过期文档、一次性脚本、轻量代码整洁发现的死代码/未引用资源/重复工具脚本）；② 含未提交改动（`wip`）、未合入提交或活跃会话占用的 worktree / 分支 / `git stash`；③ 任何非 Git 并行工作副本、未经确认创建的软链接/硬链接/junction、备份目录、快照目录或父目录导出压缩包；④ AI 工具目录下关联本工作区的散落缓存或 scratch；⑤ 高重建代价严格 L1（`node_modules/`、`Library/`、`Intermediate/`、`target/`、`DerivedData/`）与条件 L1（`.venv/`、`dist/`、`build/`、`.idea/`） | **暂停执行**。列证据表等用户批复后再动；用户声明长期保留的条目写入交接文档的 `⛔ 长期豁免清单` |
| **C 级（⛔ 绝对红线）** | 不可逆破坏历史、越权改写全局配置或泄露/丢失关键资产 | ① 改写 Git 历史或破坏性命令（`git reset --hard`、`git clean -fdx`、`git push --force`、`filter-repo`）；② 全局 Agent 配置与用户对话记录（`CLAUDE.md`、`AGENTS.md`、`GEMINI.md`、`settings.json`、`mcp_config.json`、transcript/sessions）；③ 密钥、凭证、环境变量文件（`.env*`、`*.pem`、`*.key`）、唯一副本、无强归属证明的外部路径；④ 交接文档 `⛔ 长期豁免清单` 内的路径 | **永不触碰**。命中时在报告中如实标明豁免原因 |

## 工作流

### Phase 0：基线快照与边界对齐

1. 判断 OS。Windows 优先使用 PowerShell 原生命令或 `git`，禁止依赖 GNU `du`/`grep`/`find`；若使用 Git Bash，路径统一正斜杠且避免对父子路径同次调用 `du`。
2. 识别工作区形态：
   - **Git 仓库**：采集 `git rev-parse --show-toplevel`、当前分支、`git rev-parse --short HEAD`、`git status --short` 与默认合并基线 ref。
   - **非 Git 工程/目录**：以目标目录为工作区根，识别工程类型（Unity/Unreal/Godot/Node/Python/文档资料等），后续自动跳过 Git 专属检查。
3. 读取既有 `docs/REPO_HANDOFF.md`（若存在），继承未闭环进度、已知陷阱和 `⛔ 长期豁免清单`。若目录已有明确同类交接文档（如根目录 `HANDOFF.md`、`PROGRESS.md`），先告知用户确认沿用还是归并至 `docs/REPO_HANDOFF.md`。

### Phase 1：工作区内全景扫描（只读）

1. **结构与卫生**
   - 盘点未跟踪/散落的临时文件、调试截图、一次性脚本、散乱日志、AI 遗留草稿与空目录。
   - 检查项目内是否已按职责/类别收敛临时与实验产物（如 `Tmp/`、`Test/`）；若发现重复使用的脚本/数据滞留在临时或缓存目录中，标记提示正式化/持久化（归 B 级）。
   - 检查目录内是否存在未经确认创建的软链接、硬链接、junction、`-bak`/快照副本（一律归 B 级）。
   - 审视根目录与 `docs/` 下的文档，标记明显过期、重复或已被取代的文档（归 B 级）。
   - （Git 模式）整理待补全的 `.gitignore` 或 `.git/info/exclude` 规则（归 A 级，仅追加分节，不改动已有规则）。
2. **Git 态（仅 Git 模式）**
   - **Worktree**：以原生 `git worktree list --porcelain` 为唯一事实源，对每个非主 worktree 逐个核查 `git -C <wt> status --porcelain`、`git merge-base --is-ancestor <wt-head> <base>` 及近期会话占用。
   - **分支与 Stash**：检查 `git branch -vv`、`git branch --merged <base>`、`git branch --no-merged <base>` 与 `git stash list`（逐条 `git stash show --stat` 核对内容，stash 一律归 B 级）。
3. **构建/测试残留**
   - 对照 [../ryuuji-ai-skill/modules/storage-audit/references/ecosystem-patterns.md](../ryuuji-ai-skill/modules/storage-audit/references/ecosystem-patterns.md)，只将轻量测试/分析残留归 A 级，高重建代价或条件 L1 归 B 级。
4. **轻量代码与资源整洁**（不改业务逻辑，不做目录重组）
   - 排查明显孤儿脚本、未引用测试夹具、无引用静态资源、重复工具函数或明确死导出。
   - **零引用证明门槛**：必须通过全区 `Grep`（覆盖源码、配置、构建脚本、场景/工程配置、CI 与文档）及可用静态检查交叉确认；反射、动态加载、引擎序列化引用、框架约定入口与公开导出不得判为死代码。全部候选项归 B 级。

### Phase 2：工作区外关联产物与广义副本扫描（只读）

读取 [references/external-artifacts.md](references/external-artifacts.md)，按其中的强归属证据标准扫描 4 类广泛场景：

1. **并行工作副本与孤儿工作树**：Git worktree（`.cursor/worktrees`、`.claude/worktrees`、兄弟目录）**以及**非 Git 并行克隆/拷贝目录、IDE 派生的独立工作副本。
2. **系统临时目录与磁盘散落日志/输出**：`%TEMP%` / `/tmp`、C/D 盘根或用户目录下带本工作区强关联证据的临时目录、日志、截图、导出物、已退出独立 MCP 临时配置。
3. **各 AI Agent 关联本工作区的临时产物与异常链接**：散落 scratch/缓存、未经确认的 symlink/hardlink/junction（严守红线，绝不碰全局配置与对话历史）。
4. **父目录相邻副本、快照与导出压缩包**：父目录深度 1 内的同族备份目录、快照与 `.zip/.7z/.rar`（按 [../ryuuji-ai-skill/modules/storage-audit/guide.md](../ryuuji-ai-skill/modules/storage-audit/guide.md) 的 L2/L3 身份与正本规则核验，一律归 B 级）。

### Phase 3：分级清理执行

- 若为 `dry-run` 模式，直接输出分级盘点清单并结束，不修改任何文件。
- **先执行 A 级（直接清理）**：
  - 删除已合并本地分支或孤儿 Git worktree 前，先记录原分支名/路径与 `HEAD` SHA。
  - 移除干净已合并的 Git worktree 用 `git worktree remove <path>` + `git worktree prune`（若仅余可再生 ignored 空壳阻拦，将该残留目录移入回收站后再 `prune`）。
  - 删除任何文件或目录一律移入系统回收站（Windows 使用 `Microsoft.VisualBasic.FileIO.FileSystem` 移入回收站），禁止直接 `rm` / `Remove-Item` 永久删除；无回收站环境则移入项目内临时隔离目录或暂停询问。
  - 追加 `.gitignore` / `.git/info/exclude` 规则时带清晰分节注释，避免重复条目。
- **再呈报 B 级（暂停等确认）**：
  - 用统一表格展示全部 B 级候选项：`编号 | 范围(内/外) | 对象/路径 | 判定证据 | 建议处置 | 保留方或回退方式`。
  - 等用户逐项或按编号批复后，仅执行明确批准的条目；用户指定「以后不再提议删除」的条目登记进交接文档的 `⛔ 长期豁免清单`。

### Phase 4：清理后验证

- 凡本轮修改或删除了源码、脚本、配置、文档链接或忽略规则：
  - 从项目实际配置（`package.json`、`README.md`、`Makefile`、`pyproject.toml`、引擎工程/CI 配置等）识别并运行现有检查，不编造命令、不滥造新测试。
  - （Git 模式）运行 `git status --short`、`git diff --stat` 与 `git worktree list`，核对无误删依赖、无异常未跟踪产物。
  - 任一验证失败立即恢复对应改动并复跑至绿灯，在汇总中如实记录。
- 若仅清理了未跟踪临时文件或外部产物：核对目录整洁度提升且目标已移入回收站。

### Phase 5：生成或更新持久化单活文档（默认 `docs/REPO_HANDOFF.md`）

读取 [references/handoff-template.md](references/handoff-template.md)，创建或增量更新单活文档：

1. **上半部（幂等刷新）**：重写当前快照、进度追踪看板、冷启动交接（核心入口、实测可用命令、关键决策与陷阱、`⛔ 长期豁免清单`、下次接手第一条具体动作）。
2. **下半部（按日期追加）**：在「梳理与清理汇总」末尾/顶部按统一倒序追加本次记录（日期、范围、A 级清理清单与分支/worktree 原 SHA、B 级确认与挂起项、忽略规则或结构收敛改动、验证结果）。绝不删改既有历史条目；超过 10 条时提示用户是否压缩早期条目。
3. 写完后读回文档，核对路径、SHA、验证状态与事实一致。

### Phase 6：收尾汇报

在对话中简明输出：

1. **已自动清理（A 级）**：工作区内 / 外明细（已移入回收站；分支与 worktree 附原 `HEAD` SHA）。
2. **已确认执行 / 挂起待决（B 级）**与豁免说明。
3. **验证结果**：实跑的命令与结果（未执行则说明原因）。
4. **交接文档更新摘要**与当前工作区状态（Git 模式附 `git status --short`）。
5. **建议的本地 Commit 信息草案**（仅 Git 模式）：默认留在工作区供审查，仅在用户明确要求时执行本地 `git commit`，绝不自动 `git push`。
