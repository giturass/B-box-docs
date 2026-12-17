---
description: 选择 B-box HTTP 改写类型，理解请求与响应阶段、首条匹配、范围和失败行为。
---

# 处理顺序与规则选择

HTTP 改写位于 `experimental.http_rewrite`。它适合可以声明清楚的变更：添加头部、替换 URL、修改正文、切换目标服务或直接返回本地内容。

HTTPS 请求需要先命中独立的 [MITM 配置](../mitm/overview.md)。只开启改写不会解密 HTTPS。

## 选择哪种规则

| 目标 | 使用能力 | 命中方式 |
| --- | --- | --- |
| 增删或替换头部 | [Header Rewrite](./headers.md) | 匹配规则按顺序执行 |
| 改 URL、返回 302/307、拒绝请求 | [URL Rewrite](./url-and-remote.md) | 首条匹配规则 |
| 让上游换成另一个地址 | [Map Remote](./url-and-remote.md#map-remote) | 首条匹配规则 |
| 文本替换或修改 JSON 字段 | [Body Rewrite / jq](./body.md) | 匹配规则按顺序执行 |
| 返回固定内容、文件或小图片 | [Map Local](./map-local.md) | 首条匹配规则 |
| 分支判断、主动联网、共享数据 | [JavaScript](../scripts/overview.md) | 匹配的启用 HTTP 脚本按顺序串联执行 |

## 完整处理顺序

| 阶段 | 按顺序执行 |
| --- | --- |
| 请求 | Header → URL → Map Remote → Body / jq → 请求脚本（串联） → Map Local |
| 上游 | 没有提前生成响应时，向最终目标发出请求（录制中如有断点，在此前暂停） |
| 响应 | Header → Body / jq → 响应脚本（串联；录制中如有断点，返回客户端前暂停） |

由重定向、拒绝、请求脚本 Mock 或 Map Local 生成的本地响应，仍会进入响应处理阶段。例如，Map Local 返回 JSON 后，可以继续由响应 jq 和响应脚本处理。

请求脚本生成 Mock 会提前结束请求阶段，后面的请求脚本和 Map Local 不再执行。URL `header` 与 Map Remote 同时匹配时，Map Remote 决定最终目标。

## 最小结构

```json
{
  "experimental": {
    "http_rewrite": {
      "enabled": true,
      "header_rewrite": [
        {
          "name": "Add a response marker",
          "pattern": "^http://demo\\.bbox\\.test/",
          "phase": "response",
          "operation": "add",
          "header": "X-Rewritten",
          "value": "B-box"
        }
      ]
    }
  }
}
```

这是片段。已有 `http_rewrite` 时，把规则追加到其数组中，保留其他规则；不要覆盖[入门演示](../guide/quick-start.md)中的 Map Local。

## URL 匹配与复合条件 `match`

每条改写规则和 HTTP 脚本规则须至少填写 `pattern` 或 `match` 之一；同时填写时两者都须满足。

`pattern` 是正则表达式，匹配完整 URL（含协议、路径和查询参数）。依次尝试：

1. 原始完整 URL。
2. 替换为可见 Host 的 URL。
3. 替换为底层连接域名的 URL。

任一候选完整命中规则即可，请求与响应阶段使用同一组候选。URL 替换使用实际命中的候选，捕获组仅来自顶层 `pattern`；脚本中的 `$request.url` 则是前序规则处理后的值。

例如 `/profile$` 不匹配 `/profile?page=1`。需要允许查询参数时，可以用 `/profile(?:\?.*)?$`，放进 JSON 则写成 `/profile(?:\\?.*)?$`。

需要结合方法、请求/响应头或状态码筛选时，可使用声明式复合条件 `match`。`match` 组节点包含非空的 `all`（全部满足）或 `any`（任一满足）数组，支持任意嵌套；叶节点填写 `subject` 以及互斥的 `equals` 或 `regex`：

| `subject` | 比较对象与类型 |
| --- | --- |
| `url` | 完整 URL 候选（与 `pattern` 共用同一候选） |
| `request.method` | 原请求方法（字符串） |
| `request.header` | 另填 `header` 头名（头名不区分大小写；重复头任一值命中即可） |
| `response.status` | 原响应状态（`equals` 为 100～999 整数，`regex` 比较十进制文本） |
| `response.header` | 另填 `header` 头名 |

请求方法与请求头在请求改写前固定，响应状态与响应头在响应改写前固定；响应规则可以引用 `request.*`，但请求阶段规则（含 URL Rewrite、Map Remote、Map Local）不能引用尚未产生的 `response.*`。例如只改写特定客户端 POST 得到的 200 JSON 响应：

```json
{
  "pattern": "^https://api\\.example\\.test/json$",
  "match": {
    "all": [
      { "subject": "request.method", "equals": "POST" },
      {
        "any": [
          { "subject": "request.header", "header": "X-Client", "equals": "mobile" },
          { "subject": "request.header", "header": "X-Client", "equals": "desktop" }
        ]
      },
      { "subject": "response.status", "equals": 200 },
      { "subject": "response.header", "header": "Content-Type", "regex": "(?i)^application/json\\b" }
    ]
  },
  "phase": "response",
  "jq": ".debug = true"
}
```

## Surge 单行写法

`url_rewrite`、`header_rewrite`、`body_rewrite` 和 `map_local` 的数组项既可以是 JSON 对象，也可以直接写一行字符串（语法兼容 Surge 对应段落的单行规则），格式化和保存时原样保留。同一数组内两种写法可以混用，顺序即执行顺序：

| 列表 | 单行写法 |
| --- | --- |
| `url_rewrite` | `<正则> <替换> [header\|302\|307\|reject]`（省略类型为 `header`，`reject` 替换写 `-`） |
| `header_rewrite` | `[http-request\|http-response] <URL 正则> header-add\|header-del\|header-replace\|header-replace-regex <头名> [值] [模板]` |
| `body_rewrite` | `http-request\|http-response <URL 正则> <正则> <替换> [...]`，或 `http-request-jq\|http-response-jq <URL 正则> '<jq 表达式>'` |
| `map_local` | `<URL 正则> data-type=text\|base64\|tiny-gif\|file data="…" status-code=200 header="a:b\|c:d" update-interval=秒` |

单行写法无法表达 `name`、`match` 和 `disabled`，需要这些字段时请使用 JSON 对象。此外，[`.bbmd` 模块](../scripts/modules.md)只接收原生 JSON 对象，不接收单行字符串。

## 范围与开关

`ports` 默认是 `80`、`443`、`8080`、`8443`，按**原始目的端口**判断；`packages` 为空表示不限制应用。范围与 MITM、脚本、记录分别设置。

规则可添加 `name` 便于日志识别，`disabled: true` 表示停用。所有新建页面示例默认禁用，确认改好后再启用。

## 出错时会发生什么

| 情况 | 行为 |
| --- | --- |
| jq 执行/输入错误、取消、无输出或超过用户限额 | 保留该规则执行前的正文；错误会告警，无输出保持原文 |
| 脚本未捕获异常、超时或源码加载失败 | 跳过本次脚本并记录告警，保留前序处理后的报文继续执行后续匹配脚本 |
| `$done({ abort: true })` | HTTP/1 关闭连接，HTTP/2 重置当前流；不生成错误响应页 |
| 非法 `$done`、分帧错误、正则处理错误、上游失败 | 返回 502 |
| 需要处理的请求正文超过上限 | 返回 413 |
| 响应正文超过处理上限 | 回放已读前缀并继续转发，跳过正文处理 |

处理不改变正常的核心路由语义。跨 origin 改写会重新进入同一核心进行路由选择，保留来源与应用归属，没有设备直连回退。

规则组合示例见[可下载示例](../examples/index.md)。
