---
title: "如何使用 AI 搭建自己的博客"
date: 2026-11-27T18:15:00+08:00
draft: false
description: "从零到上线，让 AI 全程动手搭一个 Hugo + PaperMod + GitHub Pages 的博客，两小时，0 元。附上照抄教程一定会踩的 8 个坑。"
summary: "让 AI 全程动手搭博客的真实记录：它哪里真的省时间，哪里帮不上忙，以及照抄教程会踩的 8 个坑。"
categories: ["随笔"]
tags: ["Hugo", "建站", "AI"]
keywords: ["Hugo", "PaperMod", "GitHub Pages", "AI 建站", "博客搭建"]
---

先说结果：**从空文件夹到博客上线，约两小时，0 元，全程没有买服务器、没有备案。**

地址在 <https://u6203160.github.io/>，源码在 [GitHub](https://github.com/u6203160/u6203160.github.io)。

这篇文章记录完整过程。但比"怎么做"更有价值的是后半部分——**照抄任何教程都会踩的坑**，以及**AI 到底能替你做哪一半**。

## 一、为什么要自己搭

在现成平台写作很省事，但有几件事你控制不了：广告、推荐位、审核边界、数据归属。想搬家时才发现文章和图片是绑死在平台里的。

自己搭的好处很直接：

- 文章是纯 Markdown 文件，存在自己的硬盘和 Git 仓库里
- 平台关停、改规则，都不影响你
- 想改样式就改样式，没有插件和广告
- 一分钱不花

技术选型对比：

| 方案 | 优点 | 缺点 |
|---|---|---|
| **Hugo + GitHub Pages** | 免费、纯 Markdown、构建极快、随时可迁 | 要会一点点命令行 |
| Hexo + Vercel | 生态热闹 | Node 依赖链容易崩 |
| 语雀 / 知乎 | 零门槛、自带流量 | 数据不在自己手里 |
| WordPress | 功能最全 | 要服务器、要长期维护 |

选 Hugo 的核心理由只有一个：**文章是纯文本，100% 可迁移。**

## 二、第一件事：让 AI 先体检，别急着照抄教程

我把需求丢给 AI 之后，它做的第一件事不是敲 `hugo new site`，而是先探测环境：

```powershell
hugo version        # 没装
git --version       # 有
winget --version    # 有
```

然后它去查当下最新版本，而不是照抄教程里写的版本号。这一步价值很大——我参考的那篇[教程](https://sikinzen.github.io/posts/howtobuildblog)写于五个月前，里面钉死的 Hugo `0.162.1` 和几个 GitHub Actions 版本都已经落后于当前版本（虽然还能用）：

| 项目 | 教程写的 | 实际该用 |
|---|---|---|
| Hugo | 0.162.1 | **0.170.1** |
| PaperMod 最低要求 | 未提 | **Hugo ≥ 0.158.0** |
| `actions/checkout` | `@v4` | **`@v7`** |
| `peaceiris/actions-hugo` | `@v2` | **`@v3`** |
| `upload-pages-artifact` | `@v3` | **`@v5`** |
| `deploy-pages` | `@v4` | **`@v5`** |

还有个小变化：新版 `hugo new site` 生成的是 `hugo.toml`，不再是 `config.toml`。

> **AI 在这里最大的价值不是打字快，是会去查现在是什么版本。**

## 三、建站：真正省时间的部分

确认环境后，剩下的都是流水线：

```powershell
winget install Hugo.Hugo.Extended   # 必须 Extended
hugo new site . --force
git init
git submodule add https://github.com/adityatelange/hugo-PaperMod themes/PaperMod
```

主题用 git submodule 装，好处是以后一条 `git submodule update --remote` 就能升级。

然后写配置。这部分如果自己啃文档，估计要一两小时；AI 直接把配置写全了：

- `baseURL`、`locale`、`title`、`theme`
- 导航菜单、首页个人名片、右上角社交图标
- 代码高亮、文章目录、分页
- 文章底部"修改记录"链接、最后修改时间

**但配置能写对的前提是它去读了主题源码**，这一点很关键，下面单独说。

## 四、重点：照抄教程一定会踩的 8 个坑

这部分是这篇文章真正的价值。我参考的那篇教程质量很高，但它写于五个月前，而**主题已经升到 v8，模板结构变了**。更麻烦的是，有些坑任何教程都写不到，只能靠自己撞。

### 坑 1：导航栏一片空白

教程说"PaperMod 导航栏自带搜索和归档按钮，但需要手动创建页面，否则 404"。

**实际上 v8 的导航栏根本没有默认按钮。** AI 去读了 `layouts/_partials/header.html`，发现它只做一件事：

```go
{{- range site.Menus.main }}
```

也就是说，不写 `[[menu.main]]` 就是空的。教程里那三个"导航按钮 404"的踩坑记录，在 v8 里已经不复存在——因为按钮压根不会自己冒出来。

（反过来也要注意：你自己定义的菜单项，指向的页面仍然必须真实存在，否则照样 404。）

### 坑 2：搜索页有输入框，但什么都搜不到

搜索靠 `/index.json`，而这个文件只有首页输出列表里包含 `JSON` 时才会生成。少这一行，搜索框就是个摆设：

```toml
[outputs]
  home = ['HTML', 'RSS', 'JSON']
```

### 坑 3：覆写模板不生效

教程教你在 `layouts/partials/post_meta.html` 覆盖模板。**在 v8 里这个路径无效**，Hugo 已经改用新的模板结构：

```
layouts/_partials/     ← 注意下划线
layouts/_shortcodes/
layouts/_markup/
```

### 坑 4：想用 SCSS，报 `You need to install Dart Sass`

Hugo 0.170 已经**不再内置 libsass**，"Extended" 版也不再自带 Sass 编译器。教程里"必须装 Extended 否则 SCSS 报错"的说法已经过时。

好消息是 PaperMod 是纯 CSS（我数了下，主题里 0 个 `.scss` 文件），不受影响。真要用 SCSS 得另外装 Dart Sass。

### 坑 5：构建直接失败

```
failed to load Git data: fatal: your current branch 'main' does not have any commits yet
```

原因是我开了"显示最后修改时间"，`enableGitInfo = true` 要读 git 历史。**仓库还没有任何提交时，构建直接报错。** 顺序必须是先 commit，再 build。

### 坑 6：构建成功，但文章没生成

第一次构建显示成功，页数也对，但文章页是 404。原因：

- 我把文章 `date` 写成了 `18:00`
- 当时是 `17:45`
- 配置里 `buildFuture = false`

所以这篇文章被当成"未来文章"过滤掉了，**构建过程一声不吭**。

### 坑 7：内容是中文，html 的 lang 属性还是 en

只设 `locale = 'zh-CN'` 不够，主题的中文词条是靠语言代码匹配的，还得加：

```toml
defaultContentLanguage = 'zh'
```

### 坑 8：控制台 5 个 favicon 404

主题的 `head.html` 里硬编码引用了 5 个图标文件，但主题本身不附带：

```
favicon.ico  favicon-16x16.png  favicon-32x32.png
apple-touch-icon.png  safari-pinned-tab.svg
```

不补就是 5 个 404。AI 用我的头像当场生成了这一套（ICO 文件是手工拼的容器格式），顺便让浏览器标签页也有了图标。

## 五、AI 帮不上忙的两件事

### 1. GitHub 的授权，它不能替你做

这是整个流程里唯一卡住的地方。AI 不能替你点 OAuth 授权页面。

正确的做法是**设备码授权**，全程不涉及密码：

```powershell
gh auth login --hostname github.com --git-protocol https --web --scopes "repo,workflow"
```

终端会给你一个形如 `AF9C-3046` 的一次性码，你在 <https://github.com/login/device> 输入、点授权，就完了。

**为什么必须带 `workflow` 权限**：不授权这一项，GitHub 会拒绝推送 `.github/workflows/` 里的文件。这个错误提示很不直观，容易卡很久。

### 2. 账号信息，AI 猜不对

我一开始跟 AI 说用户名是 `premiere`。它去查了一下，发现 <https://github.com/premiere> 已经被别人占了（一个早就注册、但没有任何内容的号）。我的账号其实是 `u6203160`，`premiere` 只是显示名。

AI 的处理方式值得记一下：它没有直接动手，而是先把所有跟地址有关的地方列出来，等我确认后再统一改——`baseURL`、社交链接、文章底部"修改记录"链接、关于页的 GitHub 链接。要是漏一个，上线后就有一处指向别人的站点。

### ⚠️ 一个我差点犯的错

我一开始直接把 GitHub 密码发给了 AI。这是**错误的做法**，它拒绝了，也没有使用。

密码一旦出现在聊天记录里就应该视为泄露，必须立刻改。**任何情况下都不要把密码交给 AI 或任何第三方工具**，需要授权的场景一律用设备码或 token。

另外 AI 还主动处理了一个我没想到的问题：我的 Git 全局邮箱是公司邮箱，每次 commit 都会**永久写进公开仓库的提交历史**。它换成了 GitHub 的匿名地址：

```
26053131+u6203160@users.noreply.github.com
```

既保护隐私，提交又能正确显示在我头像下。

## 六、上线

配置好后，剩下的交给 GitHub Actions：

```yaml
- name: Checkout
  uses: actions/checkout@v7
  with:
    submodules: true      # 拉主题
    fetch-depth: 0        # 拉完整历史，为了让"最后修改时间"准确
```

两个参数都是必须的，少一个就报 `theme not found` 或者时间不准。

Pages 的开启（Settings → Pages → Source 选 **GitHub Actions**）本来要手动点，这次 AI 用 API 直接开了：

```powershell
gh api -X POST "repos/用户名/用户名.github.io/pages" -f build_type=workflow
```

**构建 7 秒，部署 9 秒。**

## 七、成本

| 项目 | 时间 | 费用 |
|---|---|---|
| 搭建（含踩坑） | 约 2 小时 | 0 元 |
| 每次发文 | 写作时间 + 1 分钟 | 0 元 |
| 服务器 / 数据库 / 备案 | 不需要 | 0 元 |
| 域名（可选） | 15 分钟 | 约 60 元/年 |

## 八、日常写作

搭好之后，每次发文就三步：

```powershell
hugo new posts/文章标题.md       # 1. 新建
hugo server -D                   # 2. 预览 → localhost:1313
git add . ; git commit -m "post: 文章标题" ; git push   # 3. 发布
```

两个最容易翻车的点：

1. **忘了把 `draft: true` 改成 `false`** → 推了但线上没有
2. **`date` 写成未来时间** → 构建成功但文章被过滤

## 九、一点体会

用 AI 搭博客，最省时间的不是它敲命令快，而是三件事：

**一、它会去查当下版本。** 教程的版本号一定会过期，这是所有技术教程的通病。让 AI 去查 winget、去读主题的 `theme.toml`，比信教程里的数字可靠。

**二、它会去读源码判断行为。** 教程说"导航栏自带按钮"，AI 读了 `header.html`，发现 v8 已经改成菜单驱动。**这是照抄教程和让 AI 干活的根本区别——前者信二手结论，后者看一手实现。** 上面 8 个坑里，至少 4 个是靠读源码发现的。

**三、它会把你的疏忽指出来。** 公司邮箱、密码泄露、用户名被占用、未来日期——这些我自己都没意识到，是它主动发现的。

至于它做不了的部分，也很清楚：**需要你本人授权的操作、需要你本人确认的信息。** 这两类事情，AI 应该停下来问你，而不是猜。

最后，如果你也想搭一个：整个过程里唯一需要你动手的，就是打开 <https://github.com/login/device> 输一串码。剩下的，都可以交给它。
