---
title: "给 Apipost 写了个命令行客户端：把接口文档接进 AI 工作流"
date: 2026-11-01T21:40:00+08:00
draft: false
ShowLastMod: false
description: "Apipost 自带 OpenAPI MCP 端点，但直接用不够。于是写了个零依赖 CLI：自己完成 MCP 握手、写操作先出计划、OpenAPI 全量 diff 同步、文档批量实测。记录设计取舍和踩过的坑。"
summary: "把 Apipost 的 MCP 端点包成一个 CLI + Agent Skill，重点解决写操作护栏和 OpenAPI 同步。"
categories: ["工具"]
tags: ["MCP", "Apipost", "CLI", "Node.js", "踩坑"]
keywords: ["Apipost", "MCP", "OpenAPI", "接口文档", "CLI", "Agent Skill"]
---

## 起因

我们用私有化部署的 Apipost 管理接口文档。它本身提供了 OpenAPI 的 MCP 端点，理论上 AI 客户端配一下就能读写文档。

真用起来有几个问题：

1. **每个 AI 客户端都要配一遍**：今天用这个 agent，明天换那个 IDE 插件，MCP server 配置得重复抄
2. **写操作没有护栏**：AI 一句话就能改线上文档，改错了没人知道改了什么
3. **批量和同步没有工具**：把 OpenAPI spec 同步进文档、或批量验证文档里的接口，得自己写脚本

所以我把它包成了一个 **CLI + Agent Skill**：CLI 自己完成 MCP 握手，agent 只要会跑命令就行，不用在客户端里配 MCP server。

## 核心设计

### 零依赖

整个项目只用 Node 20 内置的 `fetch`，没引第三方库。包括：

- MCP 的 JSON-RPC 通信
- SSE 响应解析
- YAML 解析（自己写了个子集解析器，够读 OpenAPI 就行）
- 参数解析、输出格式化

好处是拷走就能跑，不用担心依赖树和版本冲突。代价是 YAML 解析器只支持 OpenAPI 用到的那部分——但这个约束反而是好事，遇到不支持的语法会直接报错，不会静默解析错。

### 自己做 MCP 握手

MCP 是 JSON-RPC 2.0，走 HTTP 时典型流程是：

```
POST initialize          → 拿到 server capabilities
POST notifications/initialized
POST tools/list          → 拿到工具清单
POST tools/call          → 调用具体工具
```

响应是 SSE 格式（`event: message` + `data: {...}`），要自己按行切出来再解析 json。

这样做的结果是：**agent 不需要理解 MCP**，它只需要会跑命令行。CLI 帮它把 MCP 这层挡掉了。

### 配置文件分层

优先级从高到低：

```
命令行参数 > 系统环境变量 > 当前目录 .env > ~/.apipost-client/.env
```

最常用的配置写在家目录，跑特定环境时用 `--env-file` 临时覆盖。token 只存在 `~/.apipost-client/.env`，权限 0600。

## 命令长什么样

```bash
# 配置（token 回显自动脱敏）
apipost config set --base-url https://apipost.example.com \
  --token <api-token> --project <项目ID>
apipost config show
apipost doctor                      # 自检

# 只读查询
apipost ls --tree                   # 目录树
apipost ls --grep 用户 --type api    # 搜索
apipost api get "POST /auth/login"  # 看详情

# 写操作
apipost api create --name 登录 --method POST --url /auth/login --folder 用户中心
apipost folder create --name 支付中心

# OpenAPI 同步
apipost sync openapi.yaml --folder 用户中心
apipost sync openapi.yaml --folder 用户中心 --update --apply

# 批量实测
apipost run --folder 用户中心 --env-url https://dev.example.com --limit 10

# 逃生口：直接调 MCP 工具
apipost mcp tools
apipost mcp call get_api --args '{"target_id":"..."}'
```

## 写操作必须有护栏

这是整个工具里我最在意的部分。

**不带 `--apply` 时，写命令只打印计划，不写任何东西**，退出码是 2：

```
$ apipost api create --name 登录 --method POST --url /auth/login --folder 用户中心

将新建接口（仅计划）：
  项目   : 12345
  目录   : 用户中心（1d0b53a264a2a0）
  接口   : POST /auth/login  登录
  target : 3f9c2a71b0d4e6
  请求体 : (无)

（以上仅为计划，未写入。确认后加 --apply 重跑同一条命令。）
```

这个设计的用意是：**AI 天然会"先做再问"，而文档改动是不可逆的。** 强制走「计划 → 人确认 → `--apply`」这条路径，AI 就得先把意图摊开给人看。

配套还有几条：

- **每次成功写入进审计日志**（JSONL，追加到 `~/.apipost-client/audit.log`），记录动作、`target_id`、目录、摘要
- **重复建档默认拒绝**：同目录下已有相同 `method + url` 的接口，或同父目录下已有同名目录，直接报错并给出已有 ID。确认要重复才加 `--force`
- **不提供删除**：MCP 端点本身没有删除工具，`sync` 也只增不删，多出来的接口只报告不动手

## OpenAPI 同步：只增不删的 diff

把 OpenAPI spec 同步进 Apipost，核心是「算清楚要做什么」：

```bash
apipost sync openapi.yaml --folder 用户中心            # 只看计划
apipost sync openapi.yaml --folder 用户中心 --apply    # 真正写入
apipost sync openapi.yaml --folder 用户中心 --update --apply   # 已有接口也对齐
```

计划里给出 `summary`（新建目录数 / 新建接口数 / 更新数 / 跳过数 / 孤儿数）和逐项 `items`。

几个关键规则：

**分组**：默认用第一个 `tag`。`用户/管理` 这种写法会建多级目录。不想按 tag 分可以用 `--group-by path` 或 `none`，spec 里也能用 `x-apipost-folder` 显式指定。

**匹配**：在目标目录子树内按 `method + url` 配对。已存在的默认跳过，只有加 `--update` 才对齐。

**URL 用网关相对路径**。这一点容易搞错——写进文档的应该是 `/user/123` 这种相对路径，环境前缀（`https://dev.example.com`）交给「前置 URL」去拼。spec 里的公共前缀用 `--strip-prefix` 去掉。

**只增不删**：Apipost 里有的、spec 里没有的接口，列在计划末尾标记为 orphans，绝不自动删。

**单条失败不中断**：逐项处理，失败项记录原因，最后有失败就返回退出码 1。

## 批量实测：从文档生成请求

文档写完不验证等于没写。`run` 命令直接拿文档当请求定义去发真实请求：

```bash
apipost run --folder 用户中心 --env-url https://dev.example.com --limit 10
apipost run --target <id1>,<id2> --env-url https://dev.example.com \
  --header "Authorization: Bearer x" --var userId=42 --json --out run.json
```

请求的 method、URL、header、query、body 全部从文档生成。URL 里的 `{id}` / `{{id}}` 和 body 里的 `{{var}}` 用 `--var` 替换。

结果会分类，而不是简单判对错：

```
ALIGNED              响应结构符合文档示例
ALIGNED_NO_EXAMPLE   结构对，但文档没写示例
SHAPE_MISMATCH       响应结构和文档对不上
BIZ_ERR              业务错误码
AUTH_FAIL / NOT_FOUND / BAD_REQUEST / SERVER_ERR
NOT_JSON / TIMEOUT / NETWORK_ERR / HTTP_xxx
```

这样跑完一轮，能直接看出「文档里哪些接口和实际实现已经不一致了」——这是接口文档最难维护的地方。

`--dry-run` 只打印最终请求不发，`--verbose` 打印请求响应明细，单条排查不用先 `api get`。

## 踩过的坑

这部分是真正花时间的。

### 1. token 的 header 名不能带下划线

一开始用 `api_token` 当 header 名，本地测通，某些网关环境直接丢掉了——**有些网关会丢弃带下划线的 header**。

改成 `api-token`，并且加了 `APIPOST_TOKEN_HEADER` 可配置，同时在每次调用的参数里也显式带一份 `api_token`。

### 2. `target_id` 长度有坑

CLI 生成 14 位 hex（首字符限制 1-7），生成后查重。个别实例会拒绝 16 位的合法 Long，报 `INVALID_TARGET_ID`。

### 3. `create_api` 强制要求自定义属性

有些实例建接口时报「模块下的属性：接口类型不能为空」。这不是 bug，是实例上配置了必填的自定义属性。

解决办法是照抄一个现有接口的 `attribute_info` 值：

```bash
APIPOST_ATTRIBUTE_INFO='{"1":"2"}'
```

### 4. `update_api` 会重置没传的字段

这个最危险：只传 `name` 去更新，其他字段（url、parent、mark、request、response）**会被清空**。

所以 CLI 的做法是先 fetch 详情 → 合并改动 → 全量回传，任何情况下都不允许手写局部 payload 绕过。

### 5. version 快照会失效

Apipost 的接口带 `version`，批量更新时必须逐条 fetch 最新的 version，否则会冲突。`sync --update` 内部已经处理：先拉最新详情，内容一致就跳过，要更新就全量回传 + 带上最新 version。

### 6. 业务错误会伪装成成功

MCP 返回 `isError: false`，但内容里是：

```json
{"error": {"code": "...", "message": "..."}}
```

只看 `isError` 会以为成功了。CLI 现在会解析返回体，识别这种「假成功」。

### 7. 目录名不唯一

`--folder 用户中心` 如果匹配到多个同名目录，直接报错并列出候选 ID，让你改用 `target_id` 或 `父/子` 的写法。宁可报错也不猜。

### 8. PowerShell 的 JSON 参数

Windows 下传 `--body '{"a":1}'` 很容易被 PowerShell 的引号处理搞坏。所以加了 `--body-file` 和 `--args-file`，把 JSON 写文件里传。

（顺带一提：PowerShell 里 git 命令报 `NativeCommandError` 只是显示方式问题，看 `错误:` 那行才是真的错误信息。）

## 缓存与性能

目录树和接口详情都有 5 分钟缓存，存在系统临时目录：

- `apipost ls` 会先看缓存，`--refresh` 跳过
- `api get` 之后紧接着 `run`，不会重复拉详情
- `run --target <id>` 走快速路径：直接取详情，不拉整棵目录树

调试时可以开 `APIPOST_TRACE=1`，把每个 MCP 请求打到 stderr，用来核对到底调了几次。

## 安全上的几点

- token 只存 `~/.apipost-client/.env`，权限 0600
- 打印时脱敏成 `abcd…wxyz(len=n)`
- 写入必须显式 `--apply`，且逐条进审计
- `run` 会带上你给的 Cookie/Header 发**真实请求**，注意别打到生产

## 小结

回头看，这个工具真正解决的问题不是「让 AI 能读写文档」，而是两件更朴素的事：

**一是把不可逆操作变得可见。** 计划闸门 + 审计日志 + 不提供删除，让 AI 的每次改动都有痕迹、都需要人点头。

**二是把「文档和实现对不上」这个老问题变成可以批量检查的。** `run` 那一套分类结果，比人工点一遍接口有效率得多。

至于 MCP 那层，反而是最简单的部分——协议就那几个方法，自己实现一遍比配置一堆客户端还快。

代码结构也很直白：`cli.mjs` 管命令和护栏，`mcp.mjs` 管协议，`sync.mjs` 管 diff，`run.mjs` 管实测，各自独立，配了离线单测和 mock MCP。
