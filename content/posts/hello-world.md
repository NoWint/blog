+++
title = '第一篇文章：开始写博客'
date = 2026-12-05T20:00:00+08:00
draft = false
tags = ['随笔']
categories = ['生活']
description = '博客的第一篇文章，简单记录一下这里会写什么。'
+++

欢迎来到我的博客。这是一个用 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 搭建的静态博客，托管在 GitHub Pages 上。

## 这里会写什么

- 技术笔记
- 产品思考
- 生活随笔

## 怎么写新文章

在仓库的 `content/posts/` 目录下新建 Markdown 文件，例如 `content/posts/my-new-post.md`，然后在开头写上：

```toml
+++
title = '文章标题'
date = 2026-12-05T21:30:00+08:00
draft = false
tags = ['随笔']
+++
```

正文用 Markdown 正常书写即可。提交到 `main` 分支后，GitHub Actions 会自动构建并发布，一两分钟后就能看到更新。

感谢访问。
