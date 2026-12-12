# 夜夜原创 AI Skills 合集

本仓库是夜夜原创 Skills 的唯一事实源（SSOT）。网站“技能与插件”只展示本目录和独立插件仓库的 GitHub 链接，不保存 ZIP、不挂载源码、不承担版本发布。更新方式是修改对应目录后提交并推送 GitHub；安装方式是把仓库链接交给 Skill 管家或 Codex/Claude 的安装功能。

## 安装与使用

Skill 安装后，按下表的调用名使用。只安装单个 Skill 时，导入 `https://github.com/zcq19991029/yeye-skills/tree/main/skills/<目录名>`；需要整套源码时导入本仓库根链接。Skill 的完整规则、参考资料和使用说明均在对应目录内，README 是面向用户的说明，`SKILL.md` 是执行规范。

## 目录与顺序

| 顺序 | 标题 | 目录 | 使用方式 |
|---:|---|---|---|
| 1 | Orca 多 Agent 监督式编排 | `orca-supervised-orchestration` | 调用 `$orca-supervised-orchestration`，描述任务并让主会话按模型能力拆分、派发和验收。 |
| 2 | 多 Agent 协作面板开发规范 | `yeye-plugin-dev` | 开发或维护 Orca 插件时调用 `$yeye-plugin-dev`，按通信清洗、UI、热重载和真实验收规范执行。 |
| 3 | 职教 PPT 逐字稿与平板讲稿 | `ppt-script` | 调用 `$ppt-script`，提供 PPT、教材、视频或教案，生成逐页可照读的 Word/PDF 讲稿。 |
| 4 | 冲击波光环动效 | `kubai-shockwave-glow` | 调用 `$kubai-shockwave-glow`，先确认触发点、发散位置、扭曲、色散和配色，再落地实现。 |
| 5 | PowerPoint 现场交互式教学课件构建 | `powerpoint-live-builder` | 制作或改造可编辑教学 PPT 时调用 `$powerpoint-live-builder`，按教学目标、动画和现场验收执行。 |
| 6 | 教学图四步法 ①：规划与提示词 | `teach-1-plan` | 发送“执行第一步”或调用 `$teach-1-plan`，先分析 PPT、确认图数和标题，再保存完整提示词。 |
| 7 | 教学图四步法 ②：信息图生成 | `teach-2-gen` | 规划确认后发送“执行第二步”或调用 `$teach-2-gen`，逐张生成并保存图片、哈希和复现清单。 |
| 8 | 教学图四步法 ③：模板嵌图 | `teach-3-embed` | 图片定稿后发送“执行第三步”或调用 `$teach-3-embed`，合成展示版 PPTX。 |
| 9 | 教学图四步法 ④：可编辑 PPT 复刻 | `teach-4-ppt` | 发送“执行第四步”或调用 `$teach-4-ppt`，把确定图片重建为对象级可编辑 PPTX 并完成视觉验收。 |
| 10 | 高职机电类课改材料与教学设计 | `kegai-skills` | 调用 `$kegai-skills`，提供课表、进度表、教材和模板，先核对课次再生成教案、教学设计和工单。 |
| 11 | Orca 深度追问与需求对齐 | `orca-deep-ask` | 复杂、模糊或高风险需求调用 `$orca-deep-ask`，按单问题深挖、专业词重写和证据验收推进。 |
| 12 | 夜夜三角色线上真实验收闭环 | `yeye-e2e-verify` | 功能开发或修复后调用 `$yeye-e2e-verify`，用专属测试角色完成 RBAC、越权、业务闭环和隔离验证。 |
| 13 | 行业型 AI 网站构建 | `ai-industry-web-builder` | 调用 `$ai-industry-web-builder`，选择 `new_site` 或 `customize_aihot`，先确定数据流、信源和验收。 |
| 14 | Sites 教学网站与 Worker/D1 维护 | `sites-app-maintainer` | Sites/Worker/D1 变更调用 `$sites-app-maintainer`，按同一 SHA 构建、发布和线上真实核验。 |
| 15 | 课堂气泡赋分系统维护 | `classroom-bubble-maintainer` | 维护课堂气泡、教师账号、考勤、成绩和 Sites 发布时调用 `$classroom-bubble-maintainer`，保护真实数据。 |
| 16 | 资格证刷题 Pages 发布规范 | `quiz-pages-release` | 发布资格证刷题网站时调用 `$quiz-pages-release`，核对时间戳、缓存版本、题库和真实页面。 |

## 插件仓库

- 多 Agent 协作面板：<https://github.com/zcq19991029/orca-yeye-agent-router>
- 夜夜开发者工具（私有）：<https://github.com/zcq19991029/orca-yeye-dev-tools>

插件是“一插件一仓库”，使用 `orca plugin install <仓库链接>` 安装。插件更新只推送其独立 GitHub 仓库；本合体仓库只保存 Skills。

## 维护约定

- 不提交学生真实姓名、学号、手机号、口令、令牌、数据库连接串或任务原始资料。
- 每个 Skill 的说明必须和目录标题、调用名、实际 `SKILL.md` 一致。
- 网站索引只记录标题、简介、标签、GitHub 仓库、分支和子目录；不再产生或上传 ZIP。
