---
title: 从这里开始
date: 2026-12-08 10:00:00
tags:
  - 博客
  - Hexo
categories:
  - 建站
description: 这个博客是怎么搭起来的，以及之后每天怎么用它。
---

这是我用 Hexo 从零搭起来的博客。整站没有数据库、没有服务器，所有文章都是 `source/_posts/` 下的 Markdown 文件，构建后就是一堆纯静态 HTML。

<!-- more -->

## 它是怎么工作的

三条命令就够了：

```bash
npx hexo new post "文章标题"   # 新建一篇文章
npx hexo server               # 本地预览 http://localhost:4000
npx hexo generate             # 生成 public/ 静态文件
```

写文章 = 编辑 Markdown 文件 → 保存 → 浏览器自动刷新。发布 = `git push`，剩下的交给 GitHub Actions。

## 目录里都有什么

| 路径 | 作用 |
| --- | --- |
| `source/_posts/` | 所有文章，你唯一需要经常碰的地方 |
| `source/tags/` `source/categories/` | 标签页和分类页 |
| `themes/` 或 `node_modules/hexo-theme-*` | 主题文件，不要直接改 |
| `_config.yml` | 站点配置：标题、作者、网址 |
| `_config.butterfly.yml` | 主题配置：菜单、社交、目录 |
| `public/` | 构建产物，不提交到 Git |

## 改自己的信息

打开 `_config.yml`，把 `title`、`author`、`url` 换成你自己的。`url` 一定要写成最终部署的地址，否则 RSS 和站点地图里的链接会错。

接着打开 `_config.butterfly.yml`，`social` 里已经填好了 GitHub 主页地址，换账号时只改这一处。

就这两处，改完博客就是你的了。
