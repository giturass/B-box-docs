---
description: 编写、导入和管理 B-box 原生 .bbmd JSON 模块与信息面板，理解合并顺序、附件资源与安全边界。
---

<script setup>
import { withBase } from 'vitepress'
</script>

# B-box 模块（`.bbmd`）

B-box 原生模块使用 **`.bbmd`** 扩展名，内容是 UTF-8 JSON。你可以把一组相关的 DNS、路由规则、规则集、MITM 域名、HTTP 改写、脚本和信息面板打包成独立模块，在 **配置 → 编辑 → 模块** 中按需启用、排序、更新或移除，而不必手动把大量规则混写进基础配置。

B-box 不解析或转换 Surge `.sgmodule` 分节文本、`surge://` 安装链接、参数占位符或行规则；非 `.bbmd` 格式会作为无效模块拒绝。

## 模块示例

<a :href="withBase('/examples/example.bbmd')" download="example.bbmd">下载原生模块示例（example.bbmd）</a>

<<< @/public/examples/example.bbmd{json}

示例使用保留测试域名，可直接作为本地新建或文件导入的起点。

## 文档结构与合并方式

根对象必须包含 `"format": "b-box-module"` 和 `"version": 1`，可选 `name`、`description`。未知字段、重复键或任一无效条目都会拒绝整个模块。启用的模块按列表顺序合并到当前配置（不改写基础配置原文，禁用或移除后对应贡献立即消失）：

| 模块字段 | 能力与合并方式 |
| --- | --- |
| `dns.servers` / `dns.rules` | 原生 DNS 服务器**追加**、DNS 规则**前插** |
| `route.rule_set` / `route.rules` | 原生规则集**追加**（支持 `inline` 与 `remote`，不支持需落盘的本地 `path` / `initial_path`）、路由规则**前插** |
| `mitm.hosts` | 主机模式**前插**到基础 `mitm.hosts` 之前，不修改协议或证书选项 |
| `http_rewrite` | URL / Header / Body / Map Local / Map Remote 原生对象数组**前插**（不接受 Surge 单行字符串），另含独立 `resources` 字典 |
| `scripts` | `http` 与 `stream` 数组**前插**；`cron`、`event`、`generic` **追加**到基础任务之后；支持独立 `resources` 字典 |
| `panels` | 信息面板声明数组，每项绑定本模块内唯一同名的 `generic` 任务 |

模块**不能**修改全局 `enabled` 开关、端口/应用范围、正文限额、基础 DNS/路由默认策略、入站或代理节点。**启用模块不会替你打开配置的 MITM、HTTP 改写或脚本总开关**，这些开关仍由对应配置页独立控制。

## 导入、附件与安全机制

在 **配置 → 编辑 → 模块** 中支持：

- **新建模块**：直接编辑 `.bbmd` JSON。
- **文件导入**：选择本地 `.bbmd` 文件进入预览编辑器，可在提交前补充、替换或删除附件。
- **URL 批量导入**：通过 HTTP(S) URL 下载并一次校验保存（单文件/单响应上限 4 MiB，下载时限 1 分钟；拒绝带用户凭据的 URL，不后台轮询模块 URL）。

模块中的相对路径资源解析与基础配置隔离：

- `script_path` 与 `data_type: "file"` 的 HTTP(S) 地址直接使用；远程模块的相对地址相对于模块来源 URL 解析；本地相对地址仅读取该模块自带的 `attachments`（脚本附件须为 UTF-8），不读取配置目录中的同名文件。
- 模块内的 `resources` 字典与脚本 `storage_namespace` 均按模块 ID 隔离，不会覆盖基础配置或其他模块的同名资源与持久存储。
- **脚本审核保护**：包含脚本的新模块，或修改正文、来源、附件后的模块默认处于**关闭**状态，需要你在核对内容后手动开启；保存前仍会以临时启用的完整配置做核心预检，确保没有缺失引用或标签冲突。

## 信息面板

模块可在 `panels` 中声明信息面板：

| 字段 | 说明 |
| --- | --- |
| `name` | 面板唯一标识 |
| `title` / `content` | 静态默认标题与正文（未刷新前可见） |
| `style` | 状态样式：`good`、`info`、`alert`、`error`（不支持 SF Symbol） |
| `script` | 绑定本模块内同名的 `generic` 任务 |
| `update_interval` | 可选自动刷新间隔（秒）；仅在进入面板页或返回前台时检查，省略时仅手动刷新 |

在 **仪表盘右上角**（本地已选配置且非编辑态）或模块详情页可打开 **信息面板**。刷新面板需要本地服务已运行且配置开启了 `scripts.enabled`；脚本调用 `$done({ title, content, style })` 返回非空标题后才替换展示内容并写入本机缓存（每份配置上限 1 MiB，不进入配置备份），出错时保留上次成功结果。

相关页面：[编辑与应用配置](../guide/configuration.md) · [数据流、事件与通用脚本](./stream-and-events.md)。
