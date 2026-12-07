# 小红书小工具制作 skill（xhs-minitool-maker）

一个给 Claude 等 AI 助手用的 skill，帮你从一个点子做到小红书小工具上线：访谈想清楚要做什么、判断适不适合、出小样、开发、自检、上传预览、送审、管理版本，附带踩过的坑。

写代码和打包这一步交给小红书官方的打包 skill（在小红书创作服务平台的小工具上传页复制改写口令获取），这个 skill 管它前后的事。

> 平台规则变化很快，内容是 2026 年 12 月的情况，一律以[官方在线文档](https://miniapp-sandbox.xiaohongshu.com/minitool/doc)为准。

## 安装

**Claude Code / Claude 桌面版（本地）**：把 `xhs-minitool-maker` 文件夹整个放进 `~/.claude/skills/`（所有项目可用），或项目里的 `.claude/skills/`（只这个项目用）。

**claude.ai**：在设置的 Skills 里上传 `xhs-minitool-maker` 文件夹打成的 zip。

**其他 AI 工具**：把 `xhs-minitool-maker/SKILL.md` 和 `references/` 里的文件当作说明交给它。

## 用法

装好后直接说「我想做一个小红书小工具」「帮我把这个网页做成小红书小工具」「这个小工具要更新送审」，AI 会按流程先问你问题。

## 文件

- `SKILL.md`：总流程和每一步的规矩
- `references/brainstorm.md`：访谈问什么、需求说明模板
- `references/platform.md`：平台规范、常见形态、能力怎么用
- `references/monetization.md`：免费到付费
- `references/release.md`：上传、预览、送审、版本管理
- `references/pitfalls.md`：踩过的坑和好用的做法

## 许可

MIT，随便用、随便改、随便转。
