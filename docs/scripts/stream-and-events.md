---
description: 在 B-box 中使用 TCP/WebSocket 数据流脚本、系统事件脚本和 Generic 通用脚本与手动调试。
---

# 数据流、事件与通用脚本

除了 `http` 和 `cron`，`experimental.scripts` 还支持三类独立脚本：`stream`（TCP/WebSocket 消息）、`event`（系统/引擎事件）和 `generic`（手动运行与信息面板任务）。三类脚本同样受 `scripts.enabled` 控制，并共用相同的代码来源、`$httpClient`、`$persistentStore`、`$notification`、`$network` 与定时器能力。

## 数据流脚本（`scripts.stream`）

`scripts.stream` 处理 TCP 数据块和 HTTP/1.1 Upgrade 建立的 WebSocket 完整消息（支持分片与 `permessage-deflate` 压缩上下文保持）。匹配规则按数组顺序执行，不依赖是否开启请求记录；处理 WSS 或加密的非 HTTP TLS/TCP 时仍需另行配置并命中独立 [MITM](../mitm/overview.md)（非 HTTP TLS 需 `tcp: true`）。

```json
{
  "experimental": {
    "scripts": {
      "enabled": true,
      "stream": [
        {
          "name": "WebSocket ping responder",
          "type": "websocket",
          "direction": "client",
          "pattern": "^wss?://api\\.example\\.test/messages$",
          "binary_body": false,
          "timeout_ms": 5000,
          "source": "if ($message.body === 'ping') $done({ body: 'hello', inject: [{ direction: 'server', opcode: 1, body: 'pong' }] }); else $done();"
        }
      ]
    }
  }
}
```

### 字段与 `$message` 上下文

| 字段 | 说明 |
| --- | --- |
| `type` | 必填：`tcp` 或 `websocket` |
| `direction` | 可选：`client`（发往上游）或 `server`（返回客户端）；省略匹配双向 |
| `pattern` | 可选：匹配完整 `tcp://` / `tls://` / `ws://` / `wss://` URL，省略匹配全部 |
| `binary_body` | 默认 `false`（UTF-8 字符串）；处理二进制或非 UTF-8 载荷时设为 `true`（`Uint8Array`） |
| `max_body_bytes` | 省略或 `0` 继承 `scripts.max_body_bytes`，`-1` 不限制 |

脚本运行时会注入 `$message`（含 `body`、`type`、`direction`、`opcode`、`url`、`streamId`、`parentId`、`id`），`$script.type` 为 `"stream"`。`$done(...)` 支持以下返回值：

- `$done()` / `$done({})`：保持原消息不变。
- `{ body: ... }`：用字符串或 `Uint8Array` 替换当前消息。
- `{ drop: true }`：丢弃当前消息不转发。
- `{ abort: true }`：立即终止连接。
- `{ inject: [{ direction, body, opcode }] }`：在当前消息后向指定方向注入额外消息（WebSocket `opcode`：`1` 文本、`2` 二进制）；注入消息不会再次触发同一数据流脚本。

注意：TCP 数据流按底层网络读取分块触发，不保证业务协议的消息边界；HTTP/2/3 extended CONNECT WebSocket 不在当前实现范围。

## 事件脚本（`scripts.event`）

`scripts.event` 在本机运行环境变化时自动触发，无需开启 MITM 或请求记录。`event` 字段必填，支持以下三个事件名：

| 事件名 | 触发时机 |
| --- | --- |
| `network-changed` | 默认接口或 DNS 更新（初始接口确认不作为切网事件） |
| `engine-started` | 核心成功启动并激活本配置处理后触发一次 |
| `profile-reloaded` | 已运行核心成功重载并激活新配置后触发一次（初次启动不触发） |

```json
{
  "experimental": {
    "scripts": {
      "enabled": true,
      "event": [
        {
          "name": "Log network switch",
          "event": "network-changed",
          "timeout_ms": 5000,
          "source": "console.log($event.name, $network.type, $network.interface); $done();"
        }
      ]
    }
  }
}
```

事件脚本的 `$script.type` 为 `"event"`，上下文包含 `$event = { name, data }`（触发 `network-changed` 或手动立即运行时，`data` 包含当前网络快照；手动立即运行时 `name` 为 `"manually"`）。

## 通用脚本（`scripts.generic`）

`scripts.generic` 不会自动随网络、启服或日历运行，专用于**手动运行调试**或绑定 [`.bbmd` 模块的信息面板](./modules.md#信息面板)。`$script.type` 为 `"generic"`，运行入口会注入 `$trigger = "editor"`：

```json
{
  "experimental": {
    "scripts": {
      "enabled": true,
      "generic": [
        {
          "name": "Manual diagnostics",
          "argument": "Hello, B-box",
          "timeout_ms": 5000,
          "source": "console.log($trigger); $done({ title: 'Diagnostics', content: $argument, style: 'info' });"
        }
      ]
    }
  }
}
```

## 手动调试（立即运行）

在 **配置 → 编辑 → 脚本** 中，已保存且未禁用的 `cron`、`event`、`generic` 任务菜单均提供 **立即运行脚本**（要求当前配置已在本地服务生效且 `scripts.enabled` 为 `true`）：

- 运行期间可点击 **取消脚本运行** 中止本次执行，同一任务不会并发重叠。
- 执行完成后在弹层直接展示可复制的 `$done` 返回结果（字符串或面板 `{ title, content }`）、错误信息与本次 `console` 输出，同时写入服务日志。
- 远程会话不提供本机任务运行或调试输出。

下一步：[脚本 API](./api.md) · [B-box 模块（.bbmd）](./modules.md)。
