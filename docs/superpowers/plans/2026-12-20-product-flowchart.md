# 产品六步闭环流程图 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 `index.html` 的「我们的产品」区块新增一张通栏玻璃卡片，展示 6 步闭环业务流程图（内联 SVG，明暗主题适配、响应式、可访问）。

**Architecture:** 纯静态单文件 `index.html`。新增一组 `--flow-*` 主题变量与 `.flow-*` 样式，在 `#products` 的 section-head 之后、`.product-list` 之前插入 `.flow-card` 标记，内含桌面横排与移动端纵排两套内联 SVG（由媒体查询切换）以及 `sr-only` 有序列表。

**Tech Stack:** HTML5 + CSS3（CSS 变量、内联 SVG、媒体查询），无 JS 改动、无依赖。

**Spec:** `docs/superpowers/specs/2026-12-20-product-flowchart-design.md`

## Global Constraints

- 仅修改 `index.html`；不新增外部资源或依赖。
- 复用站点现有 CSS 变量与字体变量，统一 5px 圆角（把 `.flow-card` 加入文末统一圆角选择器列表）。
- 步骤顺序固定：制定流程 → 流程审核 → 流程运用 → 产出审核 → 数据分析 → 流程改进，并有「流程改进」回到「制定流程」的反馈线。
- 连线动画必须在 `prefers-reduced-motion: reduce` 下停止。
- 未经用户要求不要执行 git commit / push。

## Review Focus

- 浅色/深色主题下 SVG 文字与连线对比度：两套主题分别用 `--flow-line-from/to`（浅色 #0891b2/#0e9f6e，深色 #2ddaf0/#3de6b0），不得写死单一颜色。
- 窄屏（≤900px）只显示纵向 SVG、隐藏横向 SVG，文字不被裁剪或溢出 viewBox。
- 无障碍：两个 SVG 加 `aria-hidden="true" focusable="false"`，由 `.sr-only` 有序列表承载流程文本；避免重复朗读。
- 回流线与节点底部留 6px 间隙（箭头不压住节点），回流标签胶囊盖住线条但不遮挡文字。

---

### Task 1: 添加主题变量、样式与流程图标记

**Files:**
- Modify: `index.html`（`:root` 约 110 行、dark `:root` 约 200 行、`.integration-svg` 样式后约 634 行、`@media (max-width: 900px)` 约 850 行、`@media (max-width: 640px)` 约 872 行、统一圆角列表约 934 行、`#products` 区块约 1184 行）

**Interfaces:**
- Produces: CSS 变量 `--flow-line-from`、`--flow-line-to`；类 `.flow-card`、`.flow-head`、`.flow-diagram`、`.flow-svg`、`.flow-svg-desktop`、`.flow-svg-mobile`、`.flow-node`、`.flow-node-bar`、`.flow-step`、`.flow-label`、`.flow-line`、`.flow-loop`、`.flow-pill`、`.flow-pill-text`、`.flow-stop-from`、`.flow-stop-to`、`.flow-arrow-to`、`.flow-arrow-from`；SVG 渐变 id `flowGradD/flowLoopGradD/flowGradM/flowLoopGradM`，箭头 marker `flowArrowD/flowArrowLoopD/flowArrowM/flowArrowLoopM`。

- [ ] **Step 1: 添加主题变量**

  - light `:root`（`--int-core-text` 之后）加：
    ```css
    --flow-line-from: #0891b2;
    --flow-line-to: #0e9f6e;
    ```
  - dark `:root[data-theme="dark"]`（`--int-core-text` 之后）加：
    ```css
    --flow-line-from: #2ddaf0;
    --flow-line-to: #3de6b0;
    ```

- [ ] **Step 2: 添加 `.flow-*` 样式**

  放在 `.integration-svg text { ... }` 之后。要点：
  - `.flow-card { margin-top: 48px; padding: 34px 36px 30px; }`，`.flow-card + .product-list { margin-top: 22px; }`（卡片与产品列表更紧凑）。
  - `.flow-head { text-align: center; }`；`h3` 字号 `clamp(1.25rem, 2vw, 1.55rem)`、`margin-top: 10px`、700；`p` 最大宽 560px 居中、`color: var(--muted)`、13.5px。
  - `.flow-diagram { margin-top: 28px; }`；`.flow-svg { width: 100%; height: auto; max-width: 1120px; margin-inline: auto; }`；`.flow-svg-mobile { display: none; max-width: 360px; }`。
  - SVG 文本统一 `font-family: var(--font-display)`。
  - 类配色：`.flow-stop-from { stop-color: var(--flow-line-from); }`、`.flow-stop-to { stop-color: var(--flow-line-to); }`、`.flow-arrow-to { fill: var(--flow-line-to); }`、`.flow-arrow-from { fill: var(--flow-line-from); }`。
  - `.flow-node { fill: var(--mock-card-bg); stroke: var(--mock-card-border); stroke-width: 1.2; }`；`.flow-node-bar { fill: url(#flowGradD); }` 不写死在类里，用元素 `fill` 属性区分横/竖渐变。
  - `.flow-step { fill: var(--primary); font-size: 11px; font-weight: 700; letter-spacing: 2px; }`；`.flow-label { fill: var(--foreground); font-size: 15.5px; font-weight: 700; }`；移动 SVG 内 `.flow-step` 10.5px/letter-spacing 1.5px、`.flow-label` 15px。
  - `.flow-line, .flow-loop { fill: none; stroke-width: 1.8; stroke-linecap: round; stroke-dasharray: 5 5; animation: flowMarch 1.6s linear infinite; }`，`@keyframes flowMarch { to { stroke-dashoffset: -20; } }`。
  - `.flow-pill { fill: var(--surface); stroke: var(--mock-card-border); stroke-width: 1; }`；`.flow-pill-text { fill: var(--muted-strong); font-size: 11.5px; font-weight: 600; letter-spacing: .5px; }`；旋转标签 `.flow-pill-text-rot { font-size: 10.5px; letter-spacing: 1px; }`。
  - 在 `@media (max-width: 900px)` 中加：`.flow-card { padding: 28px 24px 24px; } .flow-svg-desktop { display: none; } .flow-svg-mobile { display: block; }`。
  - 在 `@media (max-width: 640px)` 中加：`.flow-card { padding: 22px 18px 20px; } .flow-head h3 { font-size: 1.15rem; } .flow-head p { font-size: 12.5px; } .flow-diagram { margin-top: 22px; }`。
  - 在 `@media (prefers-reduced-motion: reduce)` 中加：`.flow-line, .flow-loop { animation: none; }`。
  - 在文末统一 5px 圆角选择器列表中加入 `.flow-card,`。

- [ ] **Step 3: 在 `#products` 中插入流程图卡片**

  位置：`<div class="section-head reveal">...</div>` 之后、`<div class="product-list">` 之前。结构：
  ```html
  <div class="flow-card glass reveal" style="--delay:0ms">
    <div class="flow-head">
      <span class="eyebrow">业务流程闭环</span>
      <h3>六步闭环，让每一次协作持续改进</h3>
      <p>从流程制定到数据复盘，每一步都留痕可查，持续驱动流程优化。</p>
    </div>
    <div class="flow-diagram">
      <svg class="flow-svg flow-svg-desktop" viewBox="0 0 1120 190" fill="none" aria-hidden="true" focusable="false">…</svg>
      <svg class="flow-svg flow-svg-mobile" viewBox="0 0 360 504" fill="none" aria-hidden="true" focusable="false">…</svg>
      <ol class="sr-only" aria-label="六步闭环业务流程">
        <li>制定流程</li><li>流程审核</li><li>流程运用</li>
        <li>产出审核</li><li>数据分析</li><li>流程改进</li>
        <li>流程改进后回到制定流程，形成持续改进闭环</li>
      </ol>
    </div>
  </div>
  ```

- [ ] **Step 4: 绘制桌面横向 SVG（viewBox 0 0 1120 190）**

  - `<defs>`：线性渐变 `flowGradD`（userSpaceOnUse，x1=15 y1=0 x2=1105 y2=0，stop0 class `flow-stop-from`，offset=1 class `flow-stop-to`）；`flowLoopGradD`（x1=1030 x2=90，stop0 class `flow-stop-to`，offset=1 class `flow-stop-from`）；marker `flowArrowD`（markerWidth/Height=8、refX=8、refY=4、orient=auto、markerUnits=userSpaceOnUse、viewBox 0 0 8 8，path `M0 0 8 4 0 8Z` class `flow-arrow-to`）与 `flowArrowLoopD`（class `flow-arrow-from`）。
  - 6 个节点 `g`：rect 宽 150 高 84、rx=5、y=12，x 依次为 15、203、391、579、767、955；节点内 accent 条 rect 宽 24 高 3、rx=1.5、x=节点x+63、y=27、`fill="url(#flowGradD)"`；序号 `text` class `flow-step` x=节点x+75 y=50，内容 `01`…`06`；名称 `text` class `flow-label` x=节点x+75 y=76，依次为 制定流程、流程审核、流程运用、产出审核、数据分析、流程改进。
  - 相邻节点连线：`path` class `flow-line`、`stroke="url(#flowGradD)"`、`marker-end="url(#flowArrowD)"`，y=54，x1=左节点x+155，x2=左节点x+182（即 170→197、358→385、546→573、734→761、922→949）。
  - 回流线：`path` class `flow-loop`、`stroke="url(#flowLoopGradD)"`、`marker-end="url(#flowArrowLoopD)"`，`d="M1030 96V150Q1030 164 1016 164H104Q90 164 90 150V102"`；胶囊 rect class `flow-pill` x=508 y=152 宽 104 高 24 rx=12；文字 class `flow-pill-text` x=560 y=168 text-anchor=middle，内容「持续改进闭环」。

- [ ] **Step 5: 绘制移动端纵向 SVG（viewBox 0 0 360 504）**

  - `<defs>`：`flowGradM`（x1=0 y1=12 x2=0 y2=490，from→to）；`flowLoopGradM`（x1=0 y1=461 x2=0 y2=41，to→from）；marker `flowArrowM`（class `flow-arrow-to`）与 `flowArrowLoopM`（class `flow-arrow-from`），其余属性同桌面 marker。
  - 6 个节点：rect x=68 宽 250 高 58 rx=5，y 依次为 12、96、180、264、348、432；序号 text x=193 y=节点y+22（class `flow-step`），名称 text x=193 y=节点y+44（class `flow-label`），内容同桌面。
  - 节点间向下连线：class `flow-line`、`stroke="url(#flowGradM)"`、`marker-end="url(#flowArrowM)"`，x=193，`M193 {y+61}V{y+78}`（y 取 12/96/180/264/348 → 73→90、157→174、241→258、325→342、409→426）。
  - 回流线：class `flow-loop`、`stroke="url(#flowLoopGradM)"`、`marker-end="url(#flowArrowLoopM)"`，`d="M68 461H46Q32 461 32 447V55Q32 41 46 41H62"`；旋转标签 text class `flow-pill-text flow-pill-text-rot` `x="16" y="244" text-anchor="middle" transform="rotate(-90 16 244)"`，内容「持续改进闭环」。

- [ ] **Step 6: 静态检查**

  Run: `node -e "const fs=require('fs');const h=fs.readFileSync('index.html','utf8');for(const t of ['flow-card','flowGradD','flowGradM','flowArrowD','flowArrowM','flow-svg-desktop','flow-svg-mobile','持续改进闭环']){if(!h.includes(t))throw new Error('missing '+t)};const ids=[...h.matchAll(/id=\"([^\"]+)\"/g)].map(m=>m[1]);const d=ids.filter((x,i)=>ids.indexOf(x)!==i);if(d.length)throw new Error('dup ids '+d);console.log('ok')"`
  Expected: 输出 `ok`（关键片段齐全且无重复 id）。

### Task 2: 浏览器渲染验证

**Files:**
- Verify only；临时截图放系统临时目录，不提交。

- [ ] **Step 1: 用 Edge 无头截图检查桌面浅色、桌面深色、移动窄屏**

  - 浅色桌面：`msedge.exe --headless=new --disable-gpu --hide-scrollbars --window-size=1440,4200 --virtual-time-budget=6000 --screenshot=<tmp>/flow-light.png "file:///D:/codeSpace/gitCode/digital/index.html"`
  - 深色桌面：把 `index.html` 复制到临时目录，将初始化脚本中 `var theme = 'light';` 改为 `'dark'` 后同样截图。
  - 移动窄屏（390x844，全页长图 390,4200 并用 device scale）：检查纵向 SVG 显示、横向 SVG 隐藏。
  - 检查点：6 个节点文字不溢出、箭头指向正确（01→…→06、06 回流到 01）、明暗主题对比度正常、回流线位于节点下方、流程卡片与产品卡片间距合理。

- [ ] **Step 2: 修复发现的问题并复查**

  若截图中发现文字溢出、线条错位、暗色主题不可见等，调整坐标/样式后重新截图，直到 3 组截图均正常。
