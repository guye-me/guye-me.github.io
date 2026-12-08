---
title: 写作与发布流程
date: 2026-12-08 10:30:00
tags:
  - 写作
  - 工作流
categories:
  - 建站
description: 一篇文章从新建到上线的完整流程，以及常用的 Markdown 写法。
---

## 新建一篇文章

```bash
npx hexo new post "我的第二篇文章"
```

Hexo 会在 `source/_posts/` 生成一个 `.md` 文件，开头是一段 front-matter：

```yaml
---
title: 我的第二篇文章
date: 2026-12-08 10:30:00
tags:
  - 随笔
categories:
  - 生活
---
```

`title` 和 `date` 会自动填好，`tags`、`categories` 可以写多个。没填 `categories` 的文章会归到 `uncategorized`。

<!-- more -->

## 摘要分隔

在正文里插入一行 `<!-- more -->`，它之前的内容会作为首页摘要，之后的内容点「阅读全文」才展开。这是控制首页长度的最省事办法。

## 常用 Markdown

```markdown
**加粗**  *斜体*  `行内代码`  [链接](https://hexo.io)

> 引用

- 无序列表
1. 有序列表

![图片描述](/images/pic.png)
```

代码块用三个反引号加语言名，主题会自动做高亮：

```python
def hello(name):
    print(f"hello, {name}")
```

## 发布

```bash
git add .
git commit -m "add: 第二篇文章"
git push
```

推送后 GitHub Actions 会自动构建并发布到 Pages，一两分钟后线上就是最新内容。

## 本地预览的两种方式

- `npx hexo server`：实时预览，改完保存刷新即可，地址 `http://localhost:4000`
- `npx hexo generate` 后直接打开 `public/index.html`：适合检查最终产物

注意 `hexo server` 不会自动热更新，改完手动刷新浏览器。
