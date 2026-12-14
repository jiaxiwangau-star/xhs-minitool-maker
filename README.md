# 小红书小工具制作 skill（xhs-minitool-maker）

用于制作小红书小工具的 AI Skill。安装后，AI 会先和你梳理需求，再按流程完成开发、自检、预览和提交审核。

开发和打包使用小红书官方打包 Skill，可在创作服务平台的小工具上传页复制改写口令获取。本 Skill 负责打包前后的环节：需求梳理、可行性评估、平台能力、免费与付费、自检、上传、审核和版本管理。

> 内容基于 2026 年 12 月的平台规则，请以[小红书官方文档](https://miniapp-sandbox.xiaohongshu.com/minitool/doc)为准。

在线说明页：https://jiaxiwangau-star.github.io/xhs-minitool-maker/

## 安装

**Claude Code / Claude 桌面版**：将 `xhs-minitool-maker` 文件夹放入 `~/.claude/skills/`（所有项目可用），或项目中的 `.claude/skills/`（仅当前项目可用）。

**claude.ai**：在设置 › Skills 中上传该文件夹的 zip 文件。

**其他 AI 工具**：将 `SKILL.md` 和 `references/` 中的文件作为说明提供给 AI。

## 用法

安装后直接告诉 AI，例如：我想做一个小红书小工具；帮我把这个网页做成小红书小工具；我的小工具需要更新并提交审核。

## 文件

- `SKILL.md`：总流程和各阶段规则
- `使用说明.html`：说明页，双击即可打开
- `references/brainstorm.md`：访谈问什么、需求说明模板
- `references/platform.md`：平台规范、常见形态、能力怎么用
- `references/monetization.md`：免费到付费
- `references/release.md`：上传、预览、送审、版本管理
- `references/pitfalls.md`：踩过的坑和好用的做法

## 许可

MIT License，可自由使用、修改和分发。
