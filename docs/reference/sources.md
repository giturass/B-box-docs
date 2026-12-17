---
description: B-box 指南的固定源码版本、功能依据、上游官方资料与文档站维护说明。
---

# 资料来源与版本

本站面向 B-box 用户，依据实际实现整理操作说明。它不是 sing-box、FlClash 或 Surge 的官方文档。

## 本轮内容基线

| 项目 | 核对版本 |
| --- | --- |
| B-box | [`3f79915fbeff14813db432847a71a752169d1c4a`](https://github.com/giturass/B-box/tree/3f79915fbeff14813db432847a71a752169d1c4a) |
| 核心子模块（`giturass/sing-box`） | [`b299aac1d701c2f36b0aabab23492bdfbbed22a8`](https://github.com/giturass/sing-box/tree/b299aac1d701c2f36b0aabab23492bdfbbed22a8)（`b-box` 分支） |
| 核对日期 | 2026-12-17 |
| 文档所用分支 | `newui` |
| B-box 应用版本 | `v1.0.5`（`versionCode 753`），以该提交的 `version.properties` 为准 |
| sing-box 核心基线 | `v1.15.0-beta.1`（`go1.27.5`），以该提交的 `version.properties` 为准 |
| FlClash 界面参考 | `v0.9.6-pre.3+1`（与 `prism_ui` `54d965d`）；不作为核心版本号 |

**当前源码不等同于已发布 APK。** 入口、字段和功能支持以安装包所含提交为准；项目的旧构建成功记录也不能证明新提交已完成全部设备验证。

更新本文时应同时核对相关实现与示例，不能只刷新日期或替换版本号。

## 功能依据

以下链接固定到上述 B-box 与核心子模块提交，便于复查：

| 文档内容 | 依据 |
| --- | --- |
| 项目定位与安装范围 | [README](https://github.com/giturass/B-box/blob/3f79915fbeff14813db432847a71a752169d1c4a/README.md) |
| 核心扩展、默认值、执行顺序和限制 | [libbox.md](https://github.com/giturass/B-box/blob/3f79915fbeff14813db432847a71a752169d1c4a/libbox.md) |
| 证书、Android 信任与配置生命周期 | [app.md](https://github.com/giturass/B-box/blob/3f79915fbeff14813db432847a71a752169d1c4a/app.md) |
| 配置编辑、模块与连接请求入口 | [flclash.md](https://github.com/giturass/B-box/blob/3f79915fbeff14813db432847a71a752169d1c4a/flclash.md) |
| MITM 字段、域名规则、HTTP/3 与 TLS/TCP | [mitm_config.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/mitm_config.go)、[mitm_hosts.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/mitm_hosts.go)、[http3.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/http3.go)、[mitm_tcp.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/mitm_tcp.go) |
| 改写字段、复合匹配与单行写法 | [rewrite_config.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/rewrite_config.go)、[rewrite.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/rewrite.go)、[rewrite_match.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/rewrite_match.go)、[surge_line.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/surge_line.go) |
| 脚本字段、宿主 API 与数据流/事件/通用任务 | [script_config.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/script_config.go)、[script.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/script.go)、[script_stream.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/script_stream.go)、[script_tasks.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/script_tasks.go) |
| HTTP 客户端 | [script_http.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/script_http.go) |
| Cron、存储与定时器 | [script_cron.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/script_cron.go)、[script_storage.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/script_storage.go)、[script_timers.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/script_timers.go) |
| 外部资源与原生 `.bbmd` 模块 | [processing_resources.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/processing_resources.go)、[ui_modules.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/libbox/ui_modules.go) |
| gRPC 单消息帧与 gzip 工具 | [grpc_body.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/grpc_body.go)、[script_utils.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/script_utils.go) |
| 用户正文限额与缓冲记账 | [processing_limits.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/processing_limits.go)、[body_budget.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/body_budget.go) |
| 记录、正文视图、WebSocket、断点、重放、限速与 HAR | [config.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/config.go)、[body_view.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/body_view.go)、[websocket.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/websocket.go)、[replay.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/replay.go)、[breakpoint.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/breakpoint.go)、[throttle.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/throttle.go)、[export.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/export.go)、[import_har.go](https://github.com/giturass/sing-box/blob/b299aac1d701c2f36b0aabab23492bdfbbed22a8/experimental/httpdebug/import_har.go) |
| 统一请求页、正文卡片与模块界面 | [requests.dart](https://github.com/giturass/B-box/blob/3f79915fbeff14813db432847a71a752169d1c4a/flutter/lib/pages/requests.dart)、[captured_body.dart](https://github.com/giturass/B-box/blob/3f79915fbeff14813db432847a71a752169d1c4a/flutter/lib/components/captured_body.dart)、[modules.dart](https://github.com/giturass/B-box/blob/3f79915fbeff14813db432847a71a752169d1c4a/flutter/lib/pages/modules.dart) |
| 本地资源导入与备份范围 | [BoxProfiles.kt](https://github.com/giturass/B-box/blob/3f79915fbeff14813db432847a71a752169d1c4a/app/src/main/java/io/nekohasekai/sfa/flutter/BoxProfiles.kt)、[app.md 配置处理生命周期](https://github.com/giturass/B-box/blob/3f79915fbeff14813db432847a71a752169d1c4a/app.md#配置处理生命周期) |
| 示例参考 | [B-box examples](https://github.com/giturass/B-box/tree/3f79915fbeff14813db432847a71a752169d1c4a/examples) |

本站示例按这些字段和行为编写，使用测试域名。原仓库提供的 Android/Go 验证记录见固定版本 [app.md](https://github.com/giturass/B-box/blob/3f79915fbeff14813db432847a71a752169d1c4a/app.md)；文档站构建通过不替代 App 实机验证。

## 官方参考资料

- [sing-box 配置文档](https://sing-box.sagernet.org/configuration/)与 [mixed 入站](https://sing-box.sagernet.org/configuration/inbound/mixed/)。
- [sing-box-for-android](https://github.com/SagerNet/sing-box-for-android)。
- [FlClash v0.9.6-pre.3+1 参考提交](https://github.com/chen08209/FlClash/tree/86051228eff663700ad0bb88a5e30da493ab3e29) 与 [prism_ui `54d965d`](https://github.com/chen08209/prism_ui/tree/54d965df44e240c26b9d41460cd0b37fb86d2126)。
- Surge [HTTP Processing](https://manual.nssurge.com/http/overview.html)、[MITM](https://manual.nssurge.com/http/mitm.html)、[Host List](https://manual.nssurge.com/profile/host-list.html)、[JavaScript API](https://manual.nssurge.com/scripting/api.html)。这些资料用于理解参考语义，不能替代 B-box 的字段说明。
- [Android Network Security Configuration](https://developer.android.com/privacy-and-security/security-config)，理解用户 CA 与应用信任。
- [Magisk 模块指南](https://topjohnwu.github.io/Magisk/guides.html)、[KernelSU 模块指南](https://kernelsu.org/guide/module.html)。
- SSL Pinning 排错推荐 [TrustMe](https://github.com/kirklin/TrustMe)，安装条件及 hook 范围按 [`f0226dd` 的 README](https://github.com/kirklin/TrustMe/blob/f0226dd613453e85b752135cc08910f71faf8eb7/README.md)核对。它是独立的 LSPosed / 兼容 Xposed 模块，使用步骤见[证书教程](../mitm/certificate.md#ssl-pinning-与-trustme)。
- gRPC 官方 [HTTP/2 协议](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)及 [gRPC-Web 协议](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md)。B-box 的具体支持范围以表中的实现为准。

## 文档站维护

源码仓库：[giturass/B-box-docs](https://github.com/giturass/B-box-docs)。本站用 VitePress 1.6.4，中文搜索在浏览器本地运行。

站标与浏览器标签页图标使用 B-box 的[应用启动器图标](https://github.com/giturass/B-box/blob/3f79915fbeff14813db432847a71a752169d1c4a/app/src/main/res/mipmap-xxxhdpi/ic_launcher.png)，原样保存为 `docs/public/b-box.png`。

推送 `main` 后，GitHub Actions 检查 Markdown/示例引用，分别构建 GitHub Pages 子路径和 Vercel 根路径，并在手机与桌面浏览器中检查导航、搜索和下载。检查通过后部署 GitHub Pages；Vercel 可直接导入仓库部署。

页面底部的“文档更新”表示该页在文档仓库的编辑时间，不能据此推断 App 功能刚刚被验证。内容基线始终以上方表格为准。
