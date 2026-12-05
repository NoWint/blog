# blog

NoWint 的个人博客，使用 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 构建，部署在 GitHub Pages。

- 线上地址：https://nowint.github.io/blog/
- 仓库：https://github.com/NoWint/blog

## 网页写文章（推荐）

本站已配置 [Pages CMS](https://pagescms.org)，可以直接在浏览器里写文章，使用 GitHub 账号登录和授权。

1. 打开 https://app.pagescms.org
2. 使用 GitHub 账号登录，并安装 Pages CMS 的 GitHub App（选择 `NoWint/blog` 仓库）
3. 打开 `NoWint/blog` 项目
4. 在「文章」集合里新建或编辑文章，点击保存
5. 保存会自动提交到仓库，GitHub Actions 随后自动构建发布

「首页」条目可以直接编辑主页展示的文字内容。

## 评论

文章页使用 [giscus](https://github.com/giscus/giscus)，评论数据存放在 GitHub Discussions 中。

首次启用需要在 GitHub 上安装 giscus App：打开 https://github.com/apps/giscus/installations/new ，选择 `NoWint` 账号和 `NoWint/blog` 仓库安装。安装后评论区即可正常加载。

## 本地写文章

在 `content/posts/` 下新建 Markdown 文件，例如 `content/posts/my-new-post.md`：

```markdown
+++
title = '文章标题'
date = 2026-12-05T20:00:00+08:00
draft = false
tags = ['随笔']
categories = ['生活']
description = '一句话摘要'
+++

正文内容。
```

提交并推送到 `main` 后，GitHub Actions 会自动构建并发布。

## 本地预览

```bash
hugo server -D
```

打开 http://localhost:1313/blog/ 。

## 目录结构

```text
content/
├── _index.md          # 首页内容（可在 Pages CMS 编辑）
├── about.md           # 关于页
├── archives.md        # 归档页
├── search.md          # 搜索页
└── posts/             # 文章
    ├── _index.md      # 文章列表页
    └── hello-world.md
```

## 部署

`.github/workflows/hugo.yaml` 会在推送 `main` 时自动构建并部署到 GitHub Pages，无需手动发布。
