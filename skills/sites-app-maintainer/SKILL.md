---
name: sites-app-maintainer
description: 维护 Ai设计 目录下使用 Sites 托管、GitHub 保存源码的教学型网站与 Worker/D1 应用，并验证真实线上版本。
---

# Sites 应用维护

## 发布不变量

- 先读取项目 `AGENTS.md`、`.openai/hosting.json` 和项目内部 skills；GitHub 是源码与审计记录，Sites 是线上入口，除非用户明确要求，不把 GitHub Pages 当生产渠道。
- Worker 源码修改后必须重新构建 Worker，确保 `dist/server/index.js`（或项目声明的构建产物）与源码一致；不能只提交 `worker/index.js`。
- 固定发布顺序：
  1. 构建并完成本地语法/交互检查；
  2. 推送完整源码提交；
  3. 用同一个完整 SHA 生成归档；
  4. 调用 `save_site_version`；
  5. 核对返回的 `source.commit_sha` 与该 SHA 完全一致；
  6. 调用 `deploy_site_version`；
  7. 用缓存破坏参数检查线上 HTML、版本文件、Worker API、D1 绑定与版本号。
- Windows 中文路径若 Sites 打包脚本/WSL 把 `C:` 误作远程路径，用 Python `tarfile` 或 ASCII 临时目录生成归档；临时兼容文件不得提交。
- 不把 Sites token、API key、密码、会话令牌或明文邀请码写入仓库、Skill、归档说明或日志。

## 线上验证

- 逐项确认部署状态、生产 URL、实际 HTML/版本标记、Worker 路由和 D1 读写；不能只看“部署成功”提示。
- 发布失败或 SHA 不一致时停止继续部署，先核对 source repository、完整 SHA、归档内容和版本记录。
- 变更数据类应用时先做 D1 只读健康检查和快照，发布后复查表行数与迁移审计；旧 Supabase 配置若仍存在，只标记为兼容/迁移用途，不擅自删除。
- 公开 Sites 的访问权限和登录入口必须按用户要求设置；缓存问题用新版本参数验证，不通过改按钮或清空数据掩盖。

## 项目结构与安全

- 每个项目放在 `Ai设计\\项目名称` 独立目录；发布目录由 `.openai/hosting.json` 的 `static.directory` 指定。
- Git 提交只包含源代码、必要发布产物和配置模板；密钥通过 Sites 环境变量/机密注入。
- 最终报告同时给出 GitHub 源码、Sites 线上地址、完整 commit SHA、部署状态和实际验证结果，并明确哪些行为未能在真实账号下验证。
