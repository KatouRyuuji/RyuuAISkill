---
name: clean-handoff
description: 梳理仓库并提升整洁度，高自治清理仓库内外冗余、AI 临时垃圾与已合并干净的孤儿 worktree，并在仓库内维护持久化单活文档 docs/REPO_HANDOFF.md（进度追踪、冷启动交接、历次梳理汇总）。显式调用，默认不自动触发。Triggers on "clean-handoff", "clean_handoff", "仓库梳理", "清理仓库", "提升整洁度", "清理AI垃圾", "生成交接文档", "进度汇总与交接".
allowed-tools: Read, Write, Edit, Bash, Glob, Grep
disable-model-invocation: true
---

# Clean & Handoff — 仓库梳理、清理与持久化交接

梳理目标仓库的结构、Git 状态、轻量死代码以及仓库外关联本仓库的 AI 临时产物，按风险分级执行高自治清理，验证改动，并将当前进度、冷启动交接与历次清理汇总持久化到单一活文档 `docs/REPO_HANDOFF.md`。

本 skill 目录：`SKILL.md`（主协议）· [references/external-artifacts.md](references/external-artifacts.md)（仓库外扫描与红线）· [references/handoff-template.md](references/handoff-template.md)（单活文档模板与更新规则）。

复用的仓内能力（不重复造轮子）：

- 孤儿 worktree 只读审计：[../poteto-mode/scripts/worktree-audit.sh](../poteto-mode/scripts/worktree-audit.sh) 与安全判定规则 [../poteto-mode/playbooks/worktree-cleanup.md](../poteto-mode/playbooks/worktree-cleanup.md)
- 缓存分层与父目录副本/压缩包身份判定：[../storage-audit/SKILL.md](../storage-audit/SKILL.md) 与 [../storage-audit/references/ecosystem-patterns.md](../storage-audit/references/ecosystem-patterns.md)

## 核心原则（不可违反）

1. **高自治但不越界**——仅 A 级确定零风险项直接清理；凡有潜在丢失风险、涉及已追踪文件/源码删改、未提交/未合并改动、活跃会话占用、唯一副本或外部归属不清的项（B 级），必须暂停并附证据请用户确认。
2. **先证归属，再动仓库外**——清理仓库外任何条目，必须具备与当前仓库的强关联证据（`git worktree list` 登记、明确包含仓库路径/slug、或工程身份字段匹配）；禁止跨项目误伤。
3. **不改核心业务逻辑**——轻量代码整洁只处理已证明零引用的孤儿脚本、死代码和未引用资源；不做大范围目录重组或架构重构。
4. **改后必验，红灯回滚**——凡修改或删除了代码、脚本、配置或 `.gitignore`，必须实跑项目现有检查（测试/类型检查/构建/lint）；任何验证失败立即恢复对应改动，禁止带着红灯交接。
5. **单活文档持久化**——进度追踪、冷启动交接和历次清理汇总统一写入 `docs/REPO_HANDOFF.md` 并留待纳入 Git。上半部幂等刷新当前状态，下半部按日期追加汇总，不篡改既往历史。
6. **默认不自动 commit，永不自动 push**——清理与更新文档后保留在工作区供用户审查；仅在用户明确要求时创建本地 commit。

## 输入与模式

| 参数 | 默认值 | 说明 |
|---|---|---|
| 目标仓库 | 当前目录所在 Git 仓库根 | 通过 `git rev-parse --show-toplevel` 解析；用户指定路径时切至目标仓库 |
| 运行范围 | 全量（仓库内 + 仓库外 + 更新交接） | 支持按用户要求限定为「仅仓库内」「仅仓库外」「仅更新交接」或 `dry-run`（纯只读盘点，不做任何删改） |
| 合并基线 `--base` | 自动探测 `origin/HEAD` → `origin/main` → `origin/master` → 本地主干 | 用于判定分支与 worktree 是否已完整合入 |

## 风险分级与执行门禁

| 级别 | 判定标准 | 典型对象 | 执行方式 |
|---|---|---|---|
| **A 级（零风险直接清理）** | 可证实无业务内容、无未提交/未合并丢失风险、无活跃进程或会话占用、归属唯一明确 | ① 仓库内**未跟踪**的明确临时产物（`*.tmp`、`*.bak`、`*.log`、调试截图、一次性验证输出、无业务价值的 AI 临时草稿）与空目录；② 轻量可再生测试/缓存残留（`coverage/`、`.pytest_cache/`、`.mypy_cache/`、`.ruff_cache/`、`TestResults/` 等）；③ 同时满足「已合入基线 + 工作区干净 + 非活跃/置顶会话占用」的孤儿 worktree；④ 已完整合入基线、非当前检出、未绑定 worktree 且非主干/保护分支的本地陈旧分支；⑤ 系统临时目录（`%TEMP%`/`/tmp`）中带强本仓库归属且无进程锁定的 AI 临时文件与已退出 `claude -p` 临时 MCP 配置；⑥ 向 `.gitignore` 末尾追加缺失的明显临时产物忽略规则 | **直接执行**。删除任何分支或 worktree 前先记录分支名与 `HEAD` SHA；文件系统删除一律移入回收站，禁止直接永久删除（如 `rm`、`Remove-Item`），除非用户明确要求 |
| **B 级（暂停，逐项确认）** | 存在潜在丢失、影响业务/团队协作、重建代价高或归属存疑 | ① 任何**已纳入 Git 追踪**的文件删除或精简（过期文档、一次性脚本、轻量代码整洁发现的死代码/未引用资源/重复工具脚本）；② 含未提交改动（`wip`）、未合入提交或活跃会话占用的 worktree / 分支 / `git stash`；③ AI 工具目录下关联本仓库的散落缓存或 scratch；④ 父目录下同族备份副本、快照目录或导出压缩包；⑤ 高重建代价严格 L1（`node_modules/`、`Library/`、`target/`、`DerivedData/`）与条件 L1（`.venv/`、`dist/`、`build/`、`.idea/`） | **暂停执行**。列证据表等用户批复后再动；用户声明长期保留的条目写入 `docs/REPO_HANDOFF.md` 的 `⛔ 长期豁免清单` |
| **C 级（⛔ 绝对红线）** | 不可逆破坏历史、越权改写全局配置或泄露/丢失关键资产 | ① 改写 Git 历史或破坏性命令（`git reset --hard`、`git clean -fdx`、`git push --force`、`filter-repo`）；② 全局 Agent 配置与用户对话记录（`CLAUDE.md`、`AGENTS.md`、`settings.json`、`mcp_config.json`、transcript/sessions）；③ 密钥、凭证、环境变量文件（`.env*`、`*.pem`、`*.key`）、唯一副本、无强归属证明的仓库外路径；④ `docs/REPO_HANDOFF.md` 中 `⛔ 长期豁免清单` 内的路径 | **永不触碰**。命中时在报告中如实标明豁免原因 |

## 工作流

### Phase 0：基线快照与边界对齐

1. 判断 OS。Windows 优先使用 PowerShell 原生命令或 `git`，禁止依赖 GNU `du`/`grep`/`find`；若使用 Git Bash，路径统一正斜杠且避免对父子路径同次调用 `du`。
2. 采集仓库基线：`git rev-parse --show-toplevel`、当前分支、`git rev-parse --short HEAD`、`git status --short`、默认合并基线 ref。若目录不是 Git 仓库，停止并向用户确认目标路径。
3. 读取既有 `docs/REPO_HANDOFF.md`（若存在），继承未闭环进度、已知陷阱和 `⛔ 长期豁免清单`。若仓库根目录或 `docs/` 已存在明确同类交接文档（如 `HANDOFF.md`、`PROGRESS.md`），先告知用户确认沿用还是归并至 `docs/REPO_HANDOFF.md`。

### Phase 1：仓库内全景扫描（只读）

1. **结构与卫生**
   - 检查 `git status --ignored --short` 与未跟踪文件，识别临时产物、调试截图、一次性脚本、AI 随手留下的草稿/报告与空目录。
   - 审视根目录与 `docs/` 下的文档，标记明显过期、重复或已被取代的文档（归 B 级）。
   - 识别反复冒出却未被忽略的本地/AI/工具临时文件，拟定 `.gitignore` 补全条目（归 A 级，仅追加分节，不改动已有规则）。
2. **Git 态**
   - **Worktree**：有 bash 时优先运行只读审计 `bash "<本skill>/../poteto-mode/scripts/worktree-audit.sh" [-b <base>] "<repo>"`；无 bash 时以 `git worktree list --porcelain` 为唯一事实源，逐个检查 `git -C <wt> status --porcelain` 与 `git merge-base --is-ancestor <wt-head> <base>`。
   - **分支与 Stash**：检查 `git branch -vv`、`git branch --merged <base>`、`git branch --no-merged <base>` 与 `git stash list`（对每条 stash 用 `git stash show --stat` 核对内容，stash 一律归 B 级）。
   - **构建/测试残留**：对照 [../storage-audit/references/ecosystem-patterns.md](../storage-audit/references/ecosystem-patterns.md)，只将轻量测试/分析残留归 A 级，高重建代价或条件 L1 归 B 级。
3. **轻量代码整洁**（不改业务逻辑，不做目录重组）
   - 排查明显孤儿脚本、未引用测试夹具、无引用静态资源、重复工具函数或明确死导出。
   - **零引用证明门槛**：必须通过全仓 `Grep`（覆盖源码、配置、`package.json`/构建脚本、CI 与文档）及可用静态检查交叉确认；反射/动态加载/框架约定入口/对外公开导出不得判为死代码。全部候选项归 B 级。

### Phase 2：仓库外关联垃圾与临时产物扫描（只读）

读取 [references/external-artifacts.md](references/external-artifacts.md)，逐类扫描四类来源并按其中的强归属证据标准定级：

1. 关联本仓库的孤儿 worktree（含 `.cursor/worktrees`、`.claude/worktrees` 与父目录兄弟 worktree；务必排查活跃/置顶会话占用）。
2. 系统临时目录（`%TEMP%` / `/tmp`）中带本仓库强关联特征的日志、截图、采集输出、已退出 `claude -p` 留下的临时 MCP 配置。
3. 各 AI Agent 关联本仓库的散落临时产物、缓存或 scratch（严格排除全局配置与用户对话历史）。
4. 本仓库父目录深度 1 内的同族备份副本、快照目录或导出压缩包（按 [../storage-audit/SKILL.md](../storage-audit/SKILL.md) 的 L2/L3 身份与正本规则核验，一律归 B 级）。

### Phase 3：分级清理执行

- 若为 `dry-run` 模式，直接输出分级盘点清单并结束，不修改任何文件。
- **先执行 A 级（直接清理）**：
  - 删除已合并本地分支或孤儿 worktree 前，先记录原分支名/路径与 `HEAD` SHA。
  - 移除 worktree 用 `git worktree remove <path>`（若仅余 ignored 产物阻拦且已确认为可再生残留，再移除残留空壳）并运行 `git worktree prune`。
  - 删除文件或目录一律移入系统回收站，禁止直接 `rm` / `Remove-Item` 永久删除（仅用户明确要求时例外；无回收站环境则移入仓库内临时隔离目录或暂停询问）。
  - 追加 `.gitignore` 规则时带清晰分节注释，避免重复条目。
- **再呈报 B 级（暂停等确认）**：
  - 用统一表格展示全部 B 级候选项：`编号 | 范围(内/外) | 对象/路径 | 判定证据 | 建议处置 | 保留方或回退方式`。
  - 等用户逐项或按编号批复后，仅执行明确批准的条目；若用户指定某些条目「以后都别再问」，将其登记进 `docs/REPO_HANDOFF.md` 的 `⛔ 长期豁免清单`。

### Phase 4：清理后验证

- 凡本轮修改或删除了已追踪文件、源码、脚本、配置或 `.gitignore`：
  - 从仓库实际配置（`package.json`、`README.md`、`Makefile`、`pyproject.toml`、CI 配置等）识别并运行现有测试、typecheck、lint 或构建命令。
  - 运行 `git status --short`、`git diff --stat` 与 `git worktree list`，确认无误删依赖、无异常 untracked 产物。
  - 若任一验证失败，立即回滚引发失败的改动并复跑至绿灯，在汇总中如实记录回滚原因。
- 若仅清理了未跟踪临时文件或外部产物：核对 `git status --short` 与目标路径已清除，不编造不存在的测试结果。

### Phase 5：生成或更新 `docs/REPO_HANDOFF.md`

读取 [references/handoff-template.md](references/handoff-template.md)，创建或增量更新 `docs/REPO_HANDOFF.md`：

1. **上半部（幂等刷新）**：重写当前快照、进度追踪看板、冷启动交接（核心入口、实测可用命令、关键决策与陷阱、`⛔ 长期豁免清单`、下次接手的第一条具体动作），确保新会话只读这一半即可立即上手。
2. **下半部（按日期追加）**：在「梳理与清理汇总」末尾追加本次记录（日期、范围、A 级清理清单与分支/worktree 原 SHA、B 级确认与挂起项、`.gitignore` 改动、实跑验证命令与结果）。绝不删改既有历史条目；超过 10 条时提示用户是否压缩早期条目为单行摘要表。
3. 写完后读回 `docs/REPO_HANDOFF.md`，核对路径、SHA、验证状态与事实完全一致。

### Phase 6：收尾汇报

在对话中简明输出：

1. **已自动清理（A 级）**：仓库内 / 仓库外明细（分支与 worktree 附原 `HEAD` SHA）。
2. **已确认执行 / 挂起待决（B 级）**与豁免说明。
3. **实跑验证结果**：执行的命令与通过状态（未执行则说明原因）。
4. **`docs/REPO_HANDOFF.md` 更新摘要**与当前 `git status --short`。
5. **建议的本地 Commit 信息草案**：默认停在工作区由用户审查后提交；仅当用户明确要求时执行本地 `git commit`，绝不执行 `git push`。
