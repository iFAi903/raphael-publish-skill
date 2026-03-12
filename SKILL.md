---
name: raphael-publish
description: 专为微信公众号打造的现代 Markdown 排版引擎。支持飞书/Notion等富文本复制自动转 Markdown，并提供 30+ 高级排版主题。一键转换为微信兼容格式，彻底解决微信排版的痛点（防盗链图片自动转 Base64，多图完美并排，无需手动调参）。
---

# Raphael Publish - 公众号排版大师

本技能用于借助 Raphael Publish 引擎，将 Markdown 文本自动转换为微信公众号支持的极简、高级排版格式，并解决防盗链和复杂布局塌陷的问题。

## 核心能力与适用场景

- **极简排版**：提供基于 Markdown 的纯文本排版体验，摒弃繁杂的花边。
- **多端富文本转换（魔法粘贴）**：能完美将飞书、Notion 等富文本一键转为干净的 Markdown。
- **图片防盗链突破**：自动将所有外部链接图片转为 Base64，避免微信报错“此图片来自第三方”。
- **多图兼容**：通过底层 DOM 重塑，在微信中完美渲染并排多图和复杂表格。

## 30套高定主题

包含经典（Mac 纯净白、Claude 燕麦色、微信原生、NYT 纽约时报等）与潮流（Notion、GitHub、少数派等）共 30 套排版风格。推荐使用 **Claude 燕麦色** 或 **NYT 纽约时报** 配合长篇深度内容。

## 推荐操作流

1. **写稿**：用 Markdown 编写深度文章。
2. **排版预览**：前往 [https://publish.raphael.app](https://publish.raphael.app) 将 Markdown 粘贴进去。
3. **选择主题**：挑选合适的极简高定主题（如 `tech` 赛博极客风、`Claude` 燕麦色）。
4. **一键同步**：在右侧预览区点击“复制到公众号”，即可直接在微信公众号后台 `Ctrl+V`，获得完美的高级感排版。

## 本地部署指令（按需）

如果在自动化流水线中需要本地跑服务（基于 React/Vite）：
```bash
git clone https://github.com/liuxiaopai-ai/raphael-publish.git
cd raphael-publish
pnpm install
pnpm build
```
（本地打包生成的 dist 目录可静态托管，也可作为我们的内部排版引擎节点）