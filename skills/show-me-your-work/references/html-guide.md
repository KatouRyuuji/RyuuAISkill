# HTML 视觉规范与单文件参考骨架 — show-me-your-work

> 生成 HTML 报告前按需查阅。目标审美：克制、清爽、信息层级清晰的**工程编辑部质感**，拒绝廉价赛博霓虹、高饱和紫粉渐变与拥挤大卡片的 AI Slop 风格。

## 1. 视觉与排版纪律（反 AI Slop）

- **零外部依赖**：不引入任何 CDN（无 Google Fonts、无 Tailwind CDN、无 Mermaid CDN），确保内网/断网毫秒级打开。
- **克制色板（CSS `:root` Tokens）**：
  - 浅色默认（温润纸感）：页面底 `#f7f6f2`，卡片底 `#ffffff`，次级底 `#f1efe9`，细描边 `#e3e0d8`，正文 `#1c1d21`，次级文字 `#5c606a`。
  - 深色模式（暖炭灰，非纯黑）：页面底 `#121418`，卡片底 `#191c22`，次级底 `#21252d`，细描边 `#2c313c`，正文 `#e9ecf1`，次级文字 `#9aa1ae`。
  - 仅 4 个低饱和语义色：主强调/进行中（蓝 `#2563eb` / `#60a5fa`）、已采纳/通过（绿 `#15803d` / `#4ade80`）、待关注/待决（琥珀 `#b45309` / `#fbbf24`）、回滚/风险（红 `#b91c1c` / `#f87171`）。
- **层次与呼吸感**：内容容器 `max-width: 1020px`；段落正文行宽限制在 `68ch` 内；用 `1px solid var(--border)` 与适度留白区分层级，避免重投影和多余动效；尊重 `@media (prefers-reduced-motion: reduce)`。
- **打印友好**：`@media print` 隐藏顶栏控件与筛选条，并将关键 `<details>` 保持清晰可读。

## 2. 内联 SVG 绘图准则（Figure-First）

- 永远使用 `<figure>` 包裹 SVG，底部配 `<figcaption>` 一句话点明这张图想证明的结论。
- SVG 必须声明明确 `viewBox="0 0 W H"` 与 `width="100%"`，颜色直接引用 CSS 变量（`var(--surface)`、`var(--border)`、`var(--ink)`、`var(--accent)`），自动兼容浅色与深色切换。
- 连线用 `<marker>` 箭头，并尽量在线旁标注**短动词**（如「路由」「读取」「回滚」「实证」），避免无意义的空白连线。
- 单图控制复杂度：**节点 ≤ 8 个，每个节点内文字 ≤ 2 行短词**；复杂系统拆成两张小图，不要塞成一张蜘蛛网。

## 3. 单文件 HTML 参考骨架

按本次场景裁剪不需要的区块，将占位内容替换为真实数据与内联 SVG：

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title><!-- 报告标题 --></title>
  <style>
    :root {
      --bg: #f7f6f2;
      --surface: #ffffff;
      --surface-2: #f1efe9;
      --border: #e3e0d8;
      --ink: #1c1d21;
      --muted: #5c606a;
      --accent: #2563eb;
      --ok: #15803d;
      --ok-bg: #dcfce7;
      --warn: #b45309;
      --warn-bg: #fef3c7;
      --danger: #b91c1c;
      --danger-bg: #fee2e2;
      --info-bg: #dbeafe;
      --radius: 10px;
      --font-sans: "Segoe UI Variable", "PingFang SC", "Microsoft YaHei UI", system-ui, -apple-system, sans-serif;
      --font-mono: "JetBrains Mono", "Cascadia Code", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    }
    [data-theme="dark"] {
      --bg: #121418;
      --surface: #191c22;
      --surface-2: #21252d;
      --border: #2c313c;
      --ink: #e9ecf1;
      --muted: #9aa1ae;
      --accent: #60a5fa;
      --ok: #4ade80;
      --ok-bg: rgba(74, 222, 128, 0.14);
      --warn: #fbbf24;
      --warn-bg: rgba(251, 191, 36, 0.14);
      --danger: #f87171;
      --danger-bg: rgba(248, 113, 113, 0.14);
      --info-bg: rgba(96, 165, 250, 0.16);
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--ink);
      font: 15px/1.65 var(--font-sans);
      -webkit-font-smoothing: antialiased;
    }
    .wrap { max-width: 1020px; margin: 0 auto; padding: 28px 20px 64px; }
    header.topbar {
      display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center;
      gap: 12px; padding-bottom: 18px; border-bottom: 1px solid var(--border);
    }
    .meta { color: var(--muted); font-size: 13px; display: flex; flex-wrap: wrap; gap: 12px; }
    .controls { display: flex; gap: 8px; }
    button.btn {
      background: var(--surface); color: var(--ink); border: 1px solid var(--border);
      border-radius: 7px; padding: 5px 11px; font: 13px/1.4 var(--font-sans); cursor: pointer;
    }
    button.btn:hover { border-color: var(--accent); }
    button.btn.active { background: var(--accent); color: #fff; border-color: var(--accent); }
    h1 { font-size: 26px; line-height: 1.28; margin: 22px 0 8px; letter-spacing: -0.01em; }
    h2 { font-size: 17px; margin: 32px 0 12px; display: flex; align-items: center; gap: 8px; }
    p.lead { max-width: 68ch; color: var(--muted); margin: 0 0 18px; }
    .kpi-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
      gap: 12px; margin: 16px 0 22px;
    }
    .kpi {
      background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius);
      padding: 13px 15px;
    }
    .kpi .label { font-size: 12px; color: var(--muted); }
    .kpi .val { font-size: 22px; font-weight: 650; margin-top: 2px; font-variant-numeric: tabular-nums; }
    .attention {
      background: var(--warn-bg); border: 1px solid var(--warn); border-radius: var(--radius);
      padding: 14px 16px; margin: 18px 0 26px;
    }
    .attention strong { color: var(--warn); display: block; margin-bottom: 6px; font-size: 14px; }
    .attention ul { margin: 0; padding-left: 18px; }
    figure.diagram {
      margin: 0; background: var(--surface); border: 1px solid var(--border);
      border-radius: var(--radius); padding: 18px; overflow-x: auto;
    }
    figure.diagram figcaption { margin-top: 10px; font-size: 13px; color: var(--muted); }
    .filter-bar { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; }
    .timeline { display: flex; flex-direction: column; gap: 10px; }
    details.entry {
      background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius);
      padding: 12px 15px;
    }
    details.entry[hidden] { display: none; }
    details.entry summary {
      list-style: none; cursor: pointer; display: flex; flex-wrap: wrap;
      align-items: center; gap: 10px; font-weight: 550;
    }
    details.entry summary::-webkit-details-marker { display: none; }
    .badge {
      font-size: 12px; font-weight: 600; padding: 2px 8px; border-radius: 999px;
      white-space: nowrap;
    }
    .b-ok { background: var(--ok-bg); color: var(--ok); }
    .b-info { background: var(--info-bg); color: var(--accent); }
    .b-warn { background: var(--warn-bg); color: var(--warn); }
    .b-danger { background: var(--danger-bg); color: var(--danger); }
    .phase { font-size: 12px; color: var(--muted); font-family: var(--font-mono); }
    .why { color: var(--muted); font-size: 14px; margin: 8px 0 0; max-width: 68ch; }
    .evidence {
      margin-top: 10px; padding: 10px 12px; background: var(--surface-2);
      border-radius: 7px; font-size: 13px; font-family: var(--font-mono);
      overflow-x: auto; white-space: pre-wrap;
    }
    table.files {
      width: 100%; border-collapse: collapse; background: var(--surface);
      border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; font-size: 13.5px;
    }
    table.files th, table.files td {
      text-align: left; padding: 9px 12px; border-bottom: 1px solid var(--border); vertical-align: top;
    }
    table.files th { background: var(--surface-2); color: var(--muted); font-weight: 600; font-size: 12px; }
    table.files tr:last-child td { border-bottom: none; }
    code { font-family: var(--font-mono); font-size: 0.9em; }
    @media (prefers-reduced-motion: reduce) { * { transition: none !important; animation: none !important; } }
    @media print {
      .controls, .filter-bar { display: none !important; }
      body { background: #fff; }
      details.entry { break-inside: avoid; }
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header class="topbar">
      <div class="meta">
        <span><!-- 项目/分支 --></span>
        <span><!-- 日期时间 --></span>
        <span><!-- HEAD SHA --></span>
      </div>
      <div class="controls">
        <button class="btn" id="toggle-all" type="button">展开全部</button>
        <button class="btn" id="toggle-theme" type="button">切换深色</button>
      </div>
    </header>

    <h1><!-- 一句话核心结论标题 --></h1>
    <p class="lead"><!-- 2-3 句简明交代目标、实际结果与核心变化 --></p>

    <section class="kpi-grid">
      <div class="kpi"><div class="label"><!-- 指标名 --></div><div class="val"><!-- 实测数字 --></div></div>
    </section>

    <!-- 仅存在需关注项时保留；无则删去整块 -->
    <section class="attention">
      <strong>需你注意 / 待拍板</strong>
      <ul>
        <li><!-- 具体事项与判断所需最小上下文 --></li>
      </ul>
    </section>

    <h2>结构与执行链路</h2>
    <figure class="diagram">
      <svg viewBox="0 0 880 180" width="100%" role="img" aria-label="架构或执行流程图">
        <defs>
          <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="var(--muted)" />
          </marker>
        </defs>
        <!-- 在此绘制 ≤8 个简洁节点与带动词连线 -->
      </svg>
      <figcaption><!-- 一句话说明此图传达的核心事实 --></figcaption>
    </figure>

    <h2>关键决策与验证轨迹</h2>
    <div class="filter-bar" id="filters">
      <button class="btn active" data-filter="all" type="button">全部</button>
      <button class="btn" data-filter="ok" type="button">已采纳 / 通过</button>
      <button class="btn" data-filter="warn" type="button">待关注 / 权衡</button>
      <button class="btn" data-filter="danger" type="button">已回滚 / 风险</button>
    </div>
    <section class="timeline" id="timeline">
      <details class="entry" data-status="ok">
        <summary>
          <span class="badge b-ok">已采纳</span>
          <span class="phase">phase</span>
          <span><!-- 做了什么（一句话） --></span>
        </summary>
        <p class="why"><!-- 为什么这样选（大白话） --></p>
        <div class="evidence"><!-- 证据指针：file:line / commit SHA / 真实命令输出 --></div>
      </details>
    </section>

    <h2>触碰文件与产物索引</h2>
    <table class="files">
      <thead><tr><th>路径</th><th>变更</th><th>说明</th></tr></thead>
      <tbody>
        <tr><td><code>path/to/file</code></td><td>修改</td><td><!-- 一句话说明 --></td></tr>
      </tbody>
    </table>
  </div>

  <script>
    const root = document.documentElement;
    const themeBtn = document.getElementById("toggle-theme");
    const initDark = window.matchMedia && window.matchMedia("(prefers-color-scheme: dark)").matches;
    if (initDark) root.setAttribute("data-theme", "dark");
    const syncThemeLabel = () => {
      themeBtn.textContent = root.getAttribute("data-theme") === "dark" ? "切换浅色" : "切换深色";
    };
    syncThemeLabel();
    themeBtn.addEventListener("click", () => {
      root.setAttribute("data-theme", root.getAttribute("data-theme") === "dark" ? "light" : "dark");
      syncThemeLabel();
    });

    const toggleAllBtn = document.getElementById("toggle-all");
    let expanded = false;
    toggleAllBtn.addEventListener("click", () => {
      expanded = !expanded;
      document.querySelectorAll("details.entry:not([hidden])").forEach((d) => { d.open = expanded; });
      toggleAllBtn.textContent = expanded ? "收起全部" : "展开全部";
    });

    const filters = document.getElementById("filters");
    if (filters) {
      filters.addEventListener("click", (e) => {
        const btn = e.target.closest("button[data-filter]");
        if (!btn) return;
        filters.querySelectorAll("button").forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        const f = btn.dataset.filter;
        document.querySelectorAll("details.entry").forEach((el) => {
          el.hidden = f !== "all" && el.dataset.status !== f;
        });
      });
    }
  </script>
</body>
</html>
```
