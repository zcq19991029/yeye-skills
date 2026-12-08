---
name: powerpoint-live-builder
description: Create polished editable teaching and lesson-preparation PowerPoint decks with learning objectives, learner analysis, knowledge-point sequencing, examples, practice, summaries, AI-generated instructional illustrations, sampled/feathered image-background blending, click-to-reveal elements, Office validation, and an optional visible blank-to-finished demonstration in Microsoft PowerPoint. Use for classroom .pptx creation or redesign, courseware, trial lessons, training lessons, beginner explanations, dynamic board-writing effects, sequential teaching reveals, live Codex PPT demonstrations, PowerPoint AppleScript on macOS, or COM/VBA automation on Windows.
---

# PowerPoint Live Builder

Create the finished `.pptx` first, validate it, and add native PowerPoint animation. Treat the live build as a separate optional presentation mode.

This skill is subject-agnostic but teaching-centered. Apply it to mathematics, engineering, language, vocational education, science, humanities, software, professional training, and other lessons. Never reuse the bundled example's subject, school, palette, page count, or chalkboard style unless the user explicitly requests them.

## Non-negotiable behavior

- Ask about subject/topic, learner level, lesson duration, teaching context, learning objectives, difficult points, page count, visual style, brand, and animation behavior when missing and materially consequential. Do not invent school facts or teaching requirements.
- Default to output only. Do not open applications or demonstrate the build unless the user explicitly asks to see it.
- When the user explicitly requests a demonstration, show the real Microsoft PowerPoint front end and build every requested page from a blank canvas by revealing or creating elements in layer order.
- Preserve the normal deliverable while using a separate `-现场搭建演示.pptx` copy for demonstrations.
- Prefer Microsoft PowerPoint. WPS macOS lacks a dependable external animation/document object model; do not promise equivalent automation.
- Preserve editable text, shapes, formulas, and images. Avoid flattening whole slides into screenshots.

## Workflow

1. Load the available presentation skill and use its required artifact creation and render/verify workflow.
2. Read the source material completely and plan the lesson before authoring. Read `references/teaching-workflow.md`.
3. Generate original raster illustrations with the image-generation skill when custom teaching visuals improve comprehension.
4. Build the deck as a distinct output file. Use consistent slide size, visual hierarchy, margins, and brand accents.
5. Blend illustrations using the exact procedure in `references/visual-quality.md`; do not eyeball a color from a screenshot.
6. Render every slide, inspect all pages, run the slide-overflow test, and validate the `.pptx` with Office tooling when available.
7. Add native click-to-reveal animation with the platform script in `scripts/`.
8. Confirm all slide XML files contain animation timing before delivery.
9. If the user explicitly requests a live demonstration, read `references/live-demonstration.md` and run the platform-specific reveal workflow.

## Animation defaults

- Keep full-slide background, persistent header chrome, page number, and footer visible when the deck structure makes those elements identifiable. Otherwise animate all shapes rather than assuming template-specific shape indexes.
- Animate meaningful content in pedagogical order: problem/context, prior knowledge, diagram or evidence, labels, derivation or reasoning, conclusion, then practice prompt.
- Use a restrained fade entrance, `0.35–0.5 s`, triggered on page click.
- Do not animate decorative borders separately when they logically belong to a label; group them when supported or reveal them consecutively.
- If the user asks for automatic playback, change triggers to `after previous` and set deliberate delays. Do not silently switch click animations to automatic.

## Platform routing

- **macOS + Microsoft PowerPoint:** use `scripts/add-animations-macos.applescript`; use `scripts/live-reveal-macos.sh` only after an explicit demonstration request.
- **Windows + Microsoft PowerPoint:** use `scripts/powerpoint-windows.ps1`, which calls the PowerPoint COM object model.
- **WPS:** deliver the `.pptx`, but explain that native PowerPoint animation/live automation may not be fully compatible.
- **No desktop automation capability:** still produce and validate the `.pptx`; explain that the live UI demonstration is unavailable in that environment.

## Resources

- `references/visual-quality.md`: exact image-background sampling, feathering, layout, and QA rules.
- `references/teaching-workflow.md`: general lesson-preparation structure and classroom quality checks.
- `references/live-demonstration.md`: safe output-only versus live-show behavior and presentation sequence.
- `references/platform-automation.md`: macOS AppleScript and Windows COM mapping.
- `scripts/sample-and-feather.sh`: sample image pixels and create an edge-feathered transparent PNG without recoloring it.
- `scripts/add-animations-macos.applescript`: add click-fade effects to an unanimated deck on macOS.
- `scripts/live-reveal-macos.sh`: create a separate live copy, hide shapes, then reveal all pages in PowerPoint.
- `scripts/powerpoint-windows.ps1`: add animations or run the live reveal on Windows.

---

# PPT 内嵌交互式 HTML 兼容规范

制作或改造要嵌入 **PowerPoint / WPS 放映页**（WebView2 / CEF / LiveWeb / 教学一体机内嵌 WebView）运行的交互式 HTML 课件、仿真实验或课堂工具时，必须严格遵守本规范。

> **核心原则**：在 PPT 放映宿主中，一切依赖操作系统原生窗口句柄（HWND）或宿主弹窗拦截机制的 Web API 都可能**静默失效、白屏卡死或被放映层遮挡**。所有交互控件必须用**页面内纯 DOM** 自绘实现。

---

## 一、硬性禁令（违背任一条即判不兼容）

| 禁用项 | 典型症状（PPT 内嵌 WebView 下） | 替代方案 |
|---|---|---|
| `window.alert()` / `confirm()` / `prompt()` | 静默吞掉直接返回 `false`/`null`，或弹出系统模态框抢走 PPT 放映焦点导致切出全屏/卡死 | 统一使用页面内纯 DOM 异步模态框 `uiAlert` / `uiConfirm` / `uiPrompt` |
| 裸 `<select>` | 系统级原生下拉弹窗经常被全屏放映层遮挡、位置错位，或在触控一体机上点不开 | 统一使用纯 DOM 自定义下拉组件 `.csel` |
| `<input type="date">` / `<input type="time">` / `<input type="color">` | 同属系统原生浮层控件，WebView2/CEF 宿主中极易无法弹出或焦点丢失 | 改用纯 DOM 面板（色板按钮组、步进器或自定义选择器） |
| `window.open()` / `<a target="_blank">` | 被内嵌宿主直接拦截无反应，或意外拉起外部浏览器打断 PPT 授课 | 改为页内抽屉/模态框展示，或提供「复制链接」按钮 + 离线二维码 |
| 原生 `<dialog>` + `showModal()` | 慎用！部分老版本 CEF / WPS 内嵌内核对 Top-Layer (`::backdrop`) 与全屏缩放存在层级错乱或键盘事件异常 | 优先使用普通 `<div class="ui-modal-mask">` + 高 `z-index`（如 `9999`） |

---

## 二、可直接复用的纯 DOM 组件模板

### 1. 纯 DOM 异步模态框：`uiAlert` / `uiConfirm` / `uiPrompt`

将以下 CSS、HTML、JS 直接内联到单文件 HTML 中，业务代码用 `await uiAlert(...)` / `await uiConfirm(...)` / `await uiPrompt(...)` 替换原生弹窗：

```html
<style>
  .ui-mask {
    position: fixed; inset: 0; z-index: 9999;
    background: rgba(15, 23, 42, .48);
    display: none; align-items: center; justify-content: center;
    padding: 16px; box-sizing: border-box;
  }
  .ui-mask.open { display: flex; }
  .ui-box {
    width: min(440px, 92vw); background: #fff; color: #0f172a;
    border-radius: 14px; padding: 20px 22px;
    box-shadow: 0 20px 50px rgba(15, 23, 42, .25);
    font-family: system-ui, -apple-system, "Microsoft YaHei", sans-serif;
  }
  .ui-title { font-size: 18px; font-weight: 700; margin: 0 0 10px; }
  .ui-msg { font-size: 15px; line-height: 1.6; color: #334155; margin: 0 0 16px; white-space: pre-wrap; }
  .ui-input {
    width: 100%; box-sizing: border-box; padding: 10px 12px; margin-bottom: 16px;
    border: 1px solid #cbd5e1; border-radius: 8px; font-size: 15px; outline: none;
  }
  .ui-input:focus { border-color: #4f46e5; box-shadow: 0 0 0 3px rgba(79, 70, 229, .15); }
  .ui-acts { display: flex; justify-content: flex-end; gap: 10px; }
  .ui-btn {
    border: 0; border-radius: 8px; padding: 9px 18px; font-size: 14px;
    font-weight: 600; cursor: pointer;
  }
  .ui-btn.cancel { background: #e2e8f0; color: #334155; }
  .ui-btn.ok { background: #4f46e5; color: #fff; }
</style>

<div id="uiMask" class="ui-mask" role="dialog" aria-modal="true">
  <div class="ui-box">
    <h3 id="uiTitle" class="ui-title">提示</h3>
    <p id="uiMsg" class="ui-msg"></p>
    <input id="uiInput" class="ui-input" type="text" style="display:none" />
    <div class="ui-acts">
      <button id="uiCancel" class="ui-btn cancel" type="button">取消</button>
      <button id="uiOk" class="ui-btn ok" type="button">确定</button>
    </div>
  </div>
</div>

<script>
  function _uiModal({ title = '提示', message = '', mode = 'alert', defaultValue = '', placeholder = '' }) {
    return new Promise((resolve) => {
      const mask = document.getElementById('uiMask');
      const elTitle = document.getElementById('uiTitle');
      const elMsg = document.getElementById('uiMsg');
      const elInput = document.getElementById('uiInput');
      const btnCancel = document.getElementById('uiCancel');
      const btnOk = document.getElementById('uiOk');

      elTitle.textContent = title;
      elMsg.textContent = message;
      elInput.style.display = mode === 'prompt' ? 'block' : 'none';
      elInput.value = defaultValue;
      elInput.placeholder = placeholder;
      btnCancel.style.display = mode === 'alert' ? 'none' : 'inline-block';

      const close = (val) => {
        mask.classList.remove('open');
        btnOk.onclick = btnCancel.onclick = mask.onclick = null;
        document.removeEventListener('keydown', onKey);
        resolve(val);
      };
      const onKey = (e) => {
        if (e.key === 'Escape') close(mode === 'prompt' ? null : false);
        if (e.key === 'Enter') close(mode === 'prompt' ? elInput.value : true);
      };

      btnOk.onclick = () => close(mode === 'prompt' ? elInput.value : true);
      btnCancel.onclick = () => close(mode === 'prompt' ? null : false);
      mask.onclick = (e) => { if (e.target === mask) close(mode === 'prompt' ? null : false); };
      document.addEventListener('keydown', onKey);

      mask.classList.add('open');
      if (mode === 'prompt') { elInput.focus(); elInput.select(); }
      else { btnOk.focus(); }
    });
  }

  const uiAlert = (message, title = '提示') => _uiModal({ title, message, mode: 'alert' });
  const uiConfirm = (message, title = '请确认') => _uiModal({ title, message, mode: 'confirm' });
  const uiPrompt = (message, defaultValue = '', title = '请输入') => _uiModal({ title, message, defaultValue, mode: 'prompt' });
</script>
```

### 2. 纯 DOM 自定义下拉组件：`.csel`

彻底替代 `<select>`，无系统窗口穿透，支持鼠标点击与触屏一体机：

```html
<style>
  .csel { position: relative; display: inline-block; min-width: 150px; user-select: none; }
  .csel-btn {
    width: 100%; display: flex; align-items: center; justify-content: space-between; gap: 8px;
    padding: 8px 12px; border: 1px solid #cbd5e1; border-radius: 8px;
    background: #fff; color: #0f172a; font-size: 14px; cursor: pointer;
  }
  .csel-btn::after { content: "▾"; font-size: 12px; color: #64748b; }
  .csel-menu {
    position: absolute; left: 0; right: 0; top: calc(100% + 4px); z-index: 9000;
    background: #fff; border: 1px solid #cbd5e1; border-radius: 8px;
    box-shadow: 0 10px 28px rgba(15, 23, 42, .16);
    max-height: 240px; overflow-y: auto; display: none; padding: 4px;
  }
  .csel.open .csel-menu { display: block; }
  .csel-opt {
    padding: 8px 10px; border-radius: 6px; font-size: 14px; color: #1e293b; cursor: pointer;
  }
  .csel-opt:hover { background: #f1f5f9; }
  .csel-opt.active { background: #eef2ff; color: #4f46e5; font-weight: 600; }
</style>

<script>
  /**
   * 挂载纯 DOM 自定义下拉框
   * @param {HTMLElement} host 容器元素
   * @param {Array<{value:string, label:string}>} options 选项列表
   * @param {string} initialValue 初始值
   * @param {(value:string)=>void} onChange 变更回调
   */
  function mountCsel(host, options, initialValue, onChange) {
    let current = initialValue ?? (options[0] ? options[0].value : '');
    host.classList.add('csel');
    host.innerHTML = `<button type="button" class="csel-btn"><span class="csel-label"></span></button><div class="csel-menu"></div>`;
    const btn = host.querySelector('.csel-btn');
    const label = host.querySelector('.csel-label');
    const menu = host.querySelector('.csel-menu');

    const render = () => {
      const hit = options.find((o) => o.value === current) || options[0];
      label.textContent = hit ? hit.label : '请选择';
      menu.innerHTML = '';
      options.forEach((o) => {
        const item = document.createElement('div');
        item.className = 'csel-opt' + (o.value === current ? ' active' : '');
        item.textContent = o.label;
        item.onclick = (e) => {
          e.stopPropagation();
          current = o.value;
          host.classList.remove('open');
          render();
          if (onChange) onChange(current);
        };
        menu.appendChild(item);
      });
    };

    btn.onclick = (e) => {
      e.stopPropagation();
      document.querySelectorAll('.csel.open').forEach((el) => { if (el !== host) el.classList.remove('open'); });
      host.classList.toggle('open');
    };
    document.addEventListener('click', () => host.classList.remove('open'));
    render();
    return { setValue(v) { current = v; render(); }, getValue() { return current; } };
  }
</script>
```

---

## 三、PPT 16:9 宽屏放映适配与单文件离线要求

1. **16:9 视口铺满（零横向滚动条）**：
   - 根容器使用 `width: 100vw; height: 100vh; overflow: hidden;`（或主内容区内部独立滚动），避免在 PPT 放映框内出现双滚动条或左右白边。
   - 优先以 `1280×720` / `1920×1080`（16:9）为基准设计字号与按钮热区：正文 ≥ `14px`–`16px`，标题 ≥ `20px`，触控按钮高度 ≥ `36px`。
   - 不写死 `min-width: 1200px` 这类硬下限，改用 `min-width: 0` + `flex` / `grid` 自适应。
2. **键盘事件不抢占 PPT 翻页（按需处理）**：
   - 仅在输入框聚焦或模态框打开时消费 `Escape` / `Enter` / 方向键；非交互态不全局 `preventDefault()` 方向键与 `PageUp`/`PageDown`，以免阻塞教师翻页笔。
3. **纯单文件离线可运行**：
   - 所有 HTML / CSS / JS / SVG 图标全部内联在单个 `.html` 文件中，**禁止外链 CDN（如 jsdelivr、unpkg、Google Fonts）**。
   - 状态持久化使用 `localStorage` 并包裹 `try/catch`（部分受限 `file://` 或无痕 WebView 环境下 `localStorage` 可能抛 `SecurityError`，需优雅降级到内存状态）。

---

## 四、交付前自检命令

在交付任何嵌入 PPT 的 `.html` 文件前，必须运行正则扫描确认**零命中**（PowerShell 5.1）：

```powershell
# 扫描原生弹窗、裸 <select>、系统级 input、新窗口打开与外链 CDN
$target = "你的课件.html"
Select-String -Path $target -Pattern '\b(alert|confirm|prompt|window\.open)\s*\(|<select\b|type\s*=\s*["''](date|time|color)["'']|target\s*=\s*["'']_blank["'']|<dialog\b|https?://(cdn\.|unpkg\.|fonts\.googleapis)'
```

> 预期输出：**空（0 命中）**。若存在命中项，必须逐条替换为本文第二节的纯 DOM 组件或内联资源后再交付。
