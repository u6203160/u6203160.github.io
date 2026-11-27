# premiere的空间

个人博客站点源码。基于 Hugo + PaperMod，部署在 GitHub Pages。

**线上地址：<https://u6203160.github.io/>**

## 技术栈

| 组件 | 版本 | 说明 |
|---|---|---|
| Hugo | 0.170.1 | 静态站点生成器 |
| PaperMod | v8.0 | 主题，要求 Hugo ≥ 0.158.0 |
| GitHub Pages | — | 免费托管 + 自动部署 |

## 目录结构

```
.
├── hugo.toml                 # 站点主配置（改这里控制全站）
├── archetypes/default.md     # 新建文章时的模板
├── content/                  # 【写文章的地方】
│   ├── posts/                # 文章
│   ├── about.md              # 关于页
│   ├── search/_index.md      # 搜索页
│   └── archives/_index.md    # 归档页
├── layouts/_partials/        # 覆盖主题模板（v8 路径带下划线）
├── assets/images/            # 需要 Hugo 处理压缩的图片
├── static/                   # 原样复制到产物里的文件
├── themes/PaperMod/          # 主题（git 子模块，别手动改）
└── .github/workflows/deploy.yml   # 自动部署流程
```

## 日常写作

```powershell
# 1. 新建文章
hugo new posts/文章标题.md

# 2. 写作（生成的文件默认 draft: true，是草稿）
code content/posts/文章标题.md

# 3. 本地预览，浏览器打开 http://localhost:1313
hugo server -D

# 4. 发布（先把 front matter 里的 draft 改成 false）
git add .
git commit -m "post: 文章标题"
git push
```

推送后 GitHub Actions 会自动构建，约 1~2 分钟线上可见。

## 常用命令

| 命令 | 作用 |
|---|---|
| `hugo server -D` | 本地预览（含草稿） |
| `hugo server` | 本地预览（不含草稿） |
| `hugo --minify --gc` | 手动构建到 `public/` |
| `hugo new posts/xxx.md` | 新建文章 |
| `git submodule update --remote themes/PaperMod` | 升级主题 |

## Front Matter 说明

```yaml
---
title: "文章标题"
date: 2026-11-27T17:30:00+08:00
draft: false          # true = 草稿不发布，false = 发布
description: "列表页摘要 + SEO 描述"
categories: ["随笔"]
tags: ["标签"]
---
```

> ⚠️ 两个最容易踩的坑：
> 1. 忘了把 `draft: true` 改成 `false` → 推了但线上没有
> 2. `date` 写成未来时间 → 被 `buildFuture = false` 过滤掉，构建成功但没有这一页

## 配置要点（hugo.toml 里容易忽略的）

- `baseURL` **末尾必须有斜杠**，否则 CSS/图片全部 404
- `[outputs] home` 必须包含 `JSON`，否则搜索页有界面但搜不到内容
- `[[menu.main]]` 完全定义导航栏，不配就是空的（PaperMod v8 无默认菜单）
- 每个导航项对应的页面文件必须存在，否则死链：
  - `/search/` → `content/search/_index.md`（必须是 `_index.md`）
  - `/archives/` → `content/archives/_index.md`
  - `/about/` → `content/about.md`

## 部署故障排查

| 现象 | 原因 | 处理 |
|---|---|---|
| Actions 没触发 | workflow 只监听 main，仓库默认是 master | 补 `branches: ["main","master"]`（已配） |
| `theme not found` | 没拉子模块 | checkout 加 `submodules: true`（已配） |
| 站点 404 | Pages 没开 | Settings → Pages → Source 选 **GitHub Actions** |
| 部署 job 失败 `Get Pages site failed` | Pages 未启用就跑了 | 启用 Pages 后重新运行 workflow |
| 中文显示成方块/乱码 | `defaultContentLanguage` 没设 | 已设为 `zh` |

## 备注

- 主题升级：`git submodule update --remote themes/PaperMod` 后重新提交 `themes/PaperMod` 指针
- 想改主题样式，不要改 `themes/` 里的文件（会被覆盖），在 `layouts/` 或 `assets/css/extended/` 里覆盖
