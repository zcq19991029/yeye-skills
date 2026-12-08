---
name: teach-4-ppt
description: "将教学信息图、截图、PDF 或确定版本 PNG 忠实重建为对象级可编辑 PPTX；适用于用户明确「执行第四步」「第4步」「复刻教学图」、调用 $teach-4-ppt，或要求复刻并保留文字/结构可编辑的单页或多页任务。内置完整 editppt 权威执行引擎。"
---

# 教学图对象级复现（第四步 · editppt 权威执行引擎）

本技能是教学图四步法的**第四步**，只负责将已有确定版本原图（单/多张图片、PDF 或图片型 PPT/PPTX）忠实重建为对象级可编辑 `.pptx`，不重新策划、不生图、不把整张原图铺底后覆盖文字。普通文字、标签、卡片、结构线、箭头、流程关系和可重建几何图形必须是 PPT 原生对象；复杂机器人、设备、照片、品牌标志和风格插图可作为独立位图，但必须先经过源图对照的资产分离。

本技能已完整融合 `editppt` 运行时引擎，所有单页/多页复刻均须严格走本技能内的 `editppt` 状态机与规范文件，不再依赖外部公共技能。

## 权威参考文件（References）

本技能每条规则只在一处权威定义，其余文件只引用不重复：

- [prompts/page-worker.md](prompts/page-worker.md)：页面重建执行模板（page worker 与单页本地模式共用）——职责边界、执行顺序、必需产物与返回格式。
- [scripts/build-page-worker-prompt.py](scripts/build-page-worker-prompt.py)：技能内置 prompt 生成器。读取 `prompts/page-worker.md`，填入 run/page 路径，写出 `worker-prompt.md` 并打印 dispatch 命令模板。
- [references/cli-helper.md](references/cli-helper.md)：`editppt` CLI 安装检查（Pre-Run Check）、命令树与命令语法示例。
- [references/manifest-schema.md](references/manifest-schema.md)：deck/page/image 产物的 JSON 字段契约——`manifest.json` 必填字段、源像素坐标、`image_backend`、`validation.json` 与 `page_result.json` 结构。
- [references/page-decision-tree.md](references/page-decision-tree.md)：页面对象决策唯一事实源——背景处理、前景资产分离、原生图形、公式、text-hints 用法、最终自检以及「必须修复 vs 记录 warning」边界。
- [references/reconstruction-workflow.md](references/reconstruction-workflow.md)：教学图复现细则与三层对照检查表。

## 教学图启动前核对

1. **读项目上下文**：先读父级 `AGENTS.md`、复现项目 `README.md`、`项目交接.md`，再读取本任务实际原图、复现清单、唯一索引、必要独立素材和模板；不要依赖旧聊天摘要或扫描无关项目。
2. **核对任务参数**：核对输入路径、源图哈希、像素尺寸、任务名、完整页序、模板/无模板、分别或合并输出。名称、模板或输出方式不确定时集中提问并等待真实答复；已确认项不重复询问。
3. **检查视频占位页**：视频页不送 OCR、资产分离或复刻；合并输出时保留来源页号、输出页号和「疑似/确认视频、需要用户手动添加」的原生占位说明。

## 引擎入口契约（Entry Contract）

以下父级编排规则仅在此声明一次；页级规则见上述 `references/`：

- **Pre-Run Check**：`editppt` CLI 是必需运行时。先运行 `editppt --help` 与 `editppt doctor`；若失败，先按 `references/cli-helper.md` 的 Pre-Run Check（或从本技能 `<skill-root>/cli` 安装）修复后再继续。
- **状态机唯一入口**：先运行 `editppt prepare <input...>` 创建 run 目录；此后所有关键状态迁移只能通过 `editppt` 命令推进，**禁止手改 run/page 状态 JSON**，以保证可恢复、可追溯。
- **单页 vs 多页所有权**：
  - 多页输入必须由派发的 page worker 并行/分批重建；若当前环境无子 agent 能力，必须停下向用户报告，**不得**退化为父 agent 自己重建多页。
  - 仅 1 页时，父 agent 在执行 `editppt run dispatch --local` 认领后，以本地 page-reconstructor 模式重建，且遵循与 page worker 完全一致的 prompt、参考规范、产物清单与 `run record` 校验路径。
- **写入边界**：除单页 `--local` 认领后的本地模式外，父 agent **不得**直接写任何页级产物（`manifest.json`、`page.pptx`、`preview.png`、`split_assets_contact.png`、`validation.json`、`page_result.json`）。
- **外部 OCR / 图像后端授权**：用户要求将视觉图转为可编辑 PPT 即授权本次转换所需的 OCR（PaddleOCR）与图像后端调用（内置 `image_gen.imagegen`、Codex OAuth/ChatGPT 图像接口或用户已配置的 OpenAI-compatible API），除非用户明确要求仅本地处理或标明涉密。只上传当前任务所需的页图、prompt、mask 与参考图，严禁上传无关文件或凭据。若处于网络受限环境需要审批，申请理由应写明这是用户发起的教学图可编辑 PPT 复刻、仅上传任务内图片与 prompt。
- **自治执行**：常规重建、已配置后端回退与页内修复自主推进，不额外增加确认卡点；仅保留 Phase 1 的 OCR 令牌选择与运行时必需的网络审批。
- **对象决策与构建唯一源**：所有页面对象决策服从 `references/page-decision-tree.md`（含前景视觉对象禁止退化、结构校验不豁免对象来源错误）；`manifest.json` 是权威构建源，`editppt run record` 校验 `page.pptx` 与其一致性，`editppt run finalize` 从已记录的 `manifest.json` 重建最终整份 PPTX。

### 图像后端选择策略（Image Backend Selection）

这是页内所有图像任务（生图、改图、背景修复、透明位图资产、资产表）的权威执行顺序。`prepare` 前先检查当前运行时是否可调用 `image_gen.imagegen`；若可调用，给 `editppt prepare` 传入 `--image-backend builtin-imagegen`，否则保持默认 CLI 契约。页内图像任务**串行**执行：

1. 当前运行时可调用内置 `image_gen.imagegen` 时优先使用。
2. 仅当本次 run 记录的 built-in 回退策略生效时，调用 `editppt image generate/edit`（CLI 回退顺序：Codex OAuth 优先，其次已配置的 OpenAI-compatible API）。

内置参数、输入检查前置条件、输出验收规则与允许回退的事件以 `references/manifest-schema.md` 中 `image_backend` 契约为准，不得削弱或私自放宽。若回退后仍无法产出合规资产，必须判该页失败并返工，不得用近似图标、源图裁剪或原生形状冒充。

## 四阶段权威工作流（Workflow）

### Phase 1: Prepare（准备与 OCR 提示）

参考 `references/cli-helper.md` 的 prepare 示例与 `references/manifest-schema.md` 的目录结构：

```bash
editppt prepare <input...>
# 若当前运行时支持 image_gen.imagegen，追加 --image-backend builtin-imagegen
```

完成后 run 目录必须具备 `deck_manifest.json`、`page_jobs.json`、`notes_manifest.json`，且每页具备 `source.png`、`page_request.json` 与 `text_hints.json`/`text_hints.png`。

- 若 `editppt doctor` 或 `prepare` 报告未配置 PaddleOCR token（离线回退），在派发页面前向用户询问一次：可在 `https://aistudio.baidu.com/account/accessToken` 申请免费 token 并用 `editppt config --paddle-ocr-token <token>` 保存，再跑 `editppt run hints <run>` 原地刷新，可显著提升文字框与字号分组精度。若用户拒绝或要求直接继续，则使用离线 hints 且不再重复询问。
- 若已配置 PaddleOCR token 但因网络/DNS/沙箱审批被拦导致回退，应按入口契约申请网络审批并重跑 `editppt run hints <run>`；仅在审批被拒且用户确认后，或真实服务故障时才退回 `builtin-ink`。

### Phase 2: Rebuild Or Dispatch Pages（单页本地重建 / 多页派发）

循环调用：

```bash
editppt run next <run>
```

- **单页（`stage=rebuild_page_locally`）**：父 agent 必须先认领再动手：
  1. `python3 <skill-root>/scripts/build-page-worker-prompt.py <run> --page <page_id> --out <absolute-run-dir>/pages/<page_id>/worker-prompt.md`
  2. `editppt run dispatch <run> --page <page_id> --agent-id main --prompt-file <absolute-run-dir>/pages/<page_id>/worker-prompt.md --local`
  3. 读取生成的 `worker-prompt.md`，在该页目录内按完整流水线重建（原图与 OCR 双重盘点 → 背景决策 → 前景资产分离 `editppt image import` / `process-sheet` → 原生对象写入 `manifest.json` → `editppt page build`、`page contact-sheet`、`page validate` + 三层视觉对照与修复闭环）。
- **多页（`stage=dispatch_pages`）**：对每个待派发页依次执行：
  1. `python3 <skill-root>/scripts/build-page-worker-prompt.py <run> --page <page_id> --out <absolute-run-dir>/pages/<page_id>/worker-prompt.md`
  2. 使用当前环境的子 agent 工具启动真实 page worker。
  3. `editppt run dispatch <run> --page <page_id> --agent-id <id> --prompt-file <absolute-run-dir>/pages/<page_id>/worker-prompt.md`

> 注意：`--out` 与 `--prompt-file` 必须是**绝对路径**。`build-page-worker-prompt.py` 只写 prompt 与打印模板，不创建 worker，必须在真实 spawn 成功后才调用 `editppt run dispatch`。
> 并发槽位由 `page_jobs.json.max_concurrent_pages` 控制（默认 6）。`stage=wait` 时只需等待在跑 worker，**禁止**因耗时较长而终止、归档或 reset 活跃租约。

### Phase 3: Record（页级验收与记录）

worker 返回或单页本地完成后执行：

```bash
editppt run record <run> --page <page_id> --agent-id <id>
```

- 只有 `manifest.json` 坐标完整、可独立重建 `page.pptx` 且 `validation.json` 顶层 `passed: true` 时才能记录成功；未通过的页面绝不记录。
- 若被拒或存在页内校验/视觉问题，读取失败证据并让当前页面所有者（单页为父 agent，多页为原 worker）只修复受影响产物，重新 build/render/validate 后再次 `run record`；不得重置仍可达的 worker，也不得为修无关文字/表格错误而重做已合规资产。
- 仅在存在明确终态证据（`terminated`、`failed`、`archived`、`not found`）、用户取消或多次不可达且无进展时，才用 `editppt run reset <run> --page <page_id> --agent-id <id> --confirm-lost` 退回 `pending` 重新派发。

### Phase 4: Finalize（整份组装与结构质检）

当 `editppt run next <run>` 返回 finalize 阶段时执行：

```bash
editppt run finalize <run>
```

`finalize` 按页序从已记录的 `pages/page_NNN/manifest.json` 重建最终 PPTX，并做整份结构质检：
- 合法 zip/PPTX 包；
- 页数与输入页序一致；
- 媒体关系完整、manifest 引用的所有资产存在且哈希匹配；
- 备注哈希匹配；
- 不存在「整页 source 位图铺底 + 覆盖可编辑文字」的违规模式。

最后用可用的 OfficeCLI 或原生 Office/WPS 渲染/打开检查；工具不可用时如实记录未验证边界。

## 状态机原则

- `pending`：`prepare` 创建，或 `reset` 退回。
- `dispatched`：`dispatch` 记录的活跃租约（真实 worker 或单页 `--local`）。
- `recorded`：`record` 校验通过（`validation.json` 顶层 `passed: true`）。
- `accepted` / `complete`：`finalize` 写入。
- `imagegen-jobs.json` 仅保留 `recorded`（`editppt image import`）与 `processed`（`editppt image process-sheet`）两个强状态。

## 教学图交付与返工约定

- 任务目录只写本次复现的 PPTX、预览、验证报告和公共运行资料；不改上游原图、模板、提示词或生图任务。
- 正式输出默认命名为 `任务名-可编辑版.pptx`，先另存验收，不覆盖已有成品。
- 交付报告必须分别说明：可改字对象、可移动/替换对象、仍为位图对象、结构验证、OCR/视觉三层对照、实际渲染/打开检查、已知差异（按 `references/page-decision-tree.md` 的 Fix versus Warning 边界）和未验证边界。
- 用户给出 PPT 批注、截图或「请对比原图」时，批注即返工输入：逐条定位对象 ID/坐标，与原图对照，修复后重新 build/render/validate 并逐条复核；不能只回复「已知差异」。
- 完成本阶段后先报告最终 PPTX 文件路径和验证状态，再询问「检查或修订 / 结束」。
