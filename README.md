# yangxt65535 的 Hugo 博客

基于 [Clean White](https://github.com/zhaohuabing/hugo-theme-cleanwhite) 主题，通过 Hugo Modules 引入，使用 GitHub Actions 部署到 GitHub Pages。

站点地址：https://yangxt65535.github.io/

## 目录约定

| 路径 | 用途 |
| --- | --- |
| `content/post/` | **文章存放处**（扁平放置，用 tags / categories 区分） |
| `content/about/` | 关于我 |
| `content/archive/` | 归档页 |
| `content/dynamo/` | Dynamo 社区周报列表页（独立样式，不使用主题版面） |
| `data/reports.toml` | 周报索引（每期一条记录） |
| `static/dynamo/` | 周报模板、样式与已发布周报 HTML |
| `layouts/dynamo/` | 周报列表页模板（独立完整页面） |
| `static/img/` | 头图、头像、配图 |

> Clean White 按 `Type: post` 收集首页文章，因此目录名必须是 `post`（不是 `posts`）。

## 本地预览

1. 安装 [Hugo Extended](https://gohugo.io/installation/)（建议 ≥ 0.120）
2. 在仓库根目录执行：

```bash
hugo mod tidy
hugo server
```

浏览器打开 http://localhost:1313/

## 写一篇新文章

```bash
hugo new post/my-article.md
```

或直接在 `content/post/` 新建 Markdown，front matter 示例：

```yaml
---
title: "文章标题"
date: 2026-07-22T12:00:00+08:00
draft: false
tags: ["Hugo"]
---
```

- `categories`：建议少而稳，如 `Note` / `学习笔记`
- `tags`：可随时增减，无需预先登记
- `draft: true` 时仅本地 `-D` 可见
- 建议 `date` 带时区（如 `+08:00`），避免被当成未来文章而不发布

## 发布 Dynamo 社区周报

周报是“固定模板 + 固定样式 + 每期独立 HTML 页面”，由自动化任务（或人工）按提示词生成内容并填入模板。

1. 打开并遵循提示词：`static/dynamo/prompt.txt`（对应任务输入）。
2. 复制模板 `static/dynamo/report-template.html` 为 `static/dynamo/YYYY-WW.html`（例如 `2026-W23.html`）。
3. 只替换模板中的 `{{...}}` 占位与示例条目，保留 HTML 结构和 class；不要改 `report.css`、不要内联样式。某栏目无进展时保留栏目并写“本周暂无重要进展”。
4. 在 `data/reports.toml` 追加一条 `[[reports]]` 记录（`week/title/summary/period/generated/url/status`），`url` 填 `/dynamo/YYYY-WW.html`。
5. 本地执行 `hugo server`，检查 `/dynamo/` 列表和 `/dynamo/YYYY-WW.html` 页面渲染正常后再提交。

> 约定：周报 HTML 是独立可打开的完整页面（不经过 Hugo Markdown 渲染），因此样式与结构由 `static/dynamo/report.css` 和 `report-template.html` 统一控制；`/dynamo/` 列表页同样为独立完整页面（`layouts/dynamo/list.html`，不套用主题版面），只负责按 `data/reports.toml` 列出各期并复用同一套 `report.css`。站点导航 WEEKLY 指向 `/dynamo/`。

## 部署

推送到 `master` 后，`.github/workflows/hugo.yml` 会自动构建并发布。

首次使用前请在 GitHub 仓库设置中确认：

**Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。

## 设计文档

见 [docs/superpowers/specs/2026-07-23-hugo-blog-architecture-design.md](docs/superpowers/specs/2026-07-23-hugo-blog-architecture-design.md)。
