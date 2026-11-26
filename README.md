# Flowie 路线图

Flowie 的 backlog 和长期设计都在这个目录里讨论、修改，一个条目一个文件。

## 条目

| 状态 | 条目 | 摘要 |
|---|---|---|
| 进行中 | [下一阶段排期](release-plan.md) | 1.0 桌面三端已验收，数据库格式已冻结，发布 PR 已合并；随后推进同步、iOS 原生和浏览器 |
| 待办 | [按节点同步](per-node-sync.md) | 每个字段一个 LWW 寄存器，Rust 引擎只写一份，每个平台一个 driver（自建 HTTP / CKSyncEngine / fetch）；P0 按 1.0 前后拆开 |
| 进行中 | [Linux 版（预览）](linux.md) | 本地版与打包已实现，Ubuntu ARM64 虚拟机验收通过，待随版本发布 |
| 待办 | [iOS 原生版与跨平台解耦](ios-cross-platform.md) | SwiftUI + UIKit 精简版，经 UniFFI 调 `flowie-doc`（Workspace + Op + Outcome）；浏览器用 TS + wasm |
| 待办 | [用户反馈汇总](feedback.md) | 社区讨论与评测反馈的问题、性能压测与需求收集（Discussion #7 等） |
| 长期 | [反链条目](backlink-entries.md) | 行内样式、隐藏指向当前页的链接、长条目折叠 |
| 已完成 | [Windows / Linux 系统托盘与关闭行为](system-tray.md) | 关闭窗口时选择隐藏到托盘或直接退出（支持记住选择与设置项配置），Linux 无托盘时自动降级 |
| 已完成 | [页面标题滚动收起](large-title-collapse.md) | 类 Apple 大标题 |
| 已完成 | [Agent MCP 批量操作](mcp-batch.md) | `batch` 工具，多条 `ids` |

状态有四种：**长期**（设计中，还没排期）、**待办**、**进行中**、**已完成**。状态只记在上面这张表里，条目文件里不重复写。

## 怎么用

- 新的功能想法：先讨论清楚，再写成一个新文件，加进上表，状态为「待办」或「长期」。除非明确说要做，否则只记录不实现。
- 设计改动直接改对应文件，和代码一样走 commit。
- 文件名用英文 kebab-case，正文用中文；条目之间用相对链接互相引用。
- 做完的条目把状态改成「已完成」，文件保留，作为当时的设计记录。
