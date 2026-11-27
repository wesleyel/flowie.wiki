# Flowie 路线图

> This wiki is Flowie's roadmap and design notes, written in Chinese and kept by the developer. Ideas and feedback are welcome in [Discussions](https://github.com/wesleyel/flowie/discussions); what shipped is in the [changelog](https://github.com/wesleyel/flowie/blob/main/CHANGELOG.md).

这个 Wiki 是 Flowie 路线图和设计记录的唯一来源：一个条目一页，状态只记在本页。已发布的改动以 [CHANGELOG](https://github.com/wesleyel/flowie/blob/main/CHANGELOG.md) 为准，建议和反馈请发到 [Discussions](https://github.com/wesleyel/flowie/discussions)。

## 进行中 · Now

- [下一阶段排期](Release-Plan)：1.0 桌面三端已验收，数据库格式已冻结，发布 PR 已合并；随后推进同步、iOS 原生和浏览器
- [iOS 原生版与跨平台解耦](iOS-Cross-Platform)：模拟器里已能离线编辑；2026-11-27 定下 v1 的范围和界面（UIKit 高密度大纲页、四个标签、最低 iOS 26），按[排期](Release-Plan)的「M3 剩余步骤」推进
- [Linux 版（预览）](Linux)：本地版与打包已实现，Ubuntu ARM64 虚拟机验收通过，待随版本发布

## 待办 · Next

- [按节点同步](Per-Node-Sync)：每个字段一个 LWW 寄存器，Rust 引擎只写一份，每个平台一个 driver（自建 HTTP / CKSyncEngine / fetch）；P0 按 1.0 前后拆开
- [用户反馈汇总](Feedback)：社区讨论与评测反馈的问题、性能压测与需求收集（Discussion #7 等）

## 长期 · Later

- [反链条目](Backlink-Entries)：行内样式、隐藏指向当前页的链接、长条目折叠

## 已完成 · Done

- [Windows / Linux 系统托盘与关闭行为](System-Tray)：关闭窗口时选择隐藏到托盘或直接退出（支持记住选择与设置项配置），Linux 无托盘时自动降级
- [页面标题滚动收起](Large-Title-Collapse)：类 Apple 大标题
- [Agent MCP 批量操作](MCP-Batch)：`batch` 工具，多条 `ids`

## 维护约定

- **状态**有四种：进行中、待办（已决定做，还没开始）、长期（设计中，还没排期）、已完成。状态只体现在本页的分组里，条目页里不重复写；改状态就是把那一行移到另一组。
- **新想法**：先讨论清楚，再新建一页，加进「待办」或「长期」。除非明确说要做，否则只记录不实现。
- **页面名**用英文、单词首字母大写、连字符分隔（如 `Per-Node-Sync`），它就是页面的网址，建好后不要再改；页面正文用中文，第一行是中文标题。页面之间用 `[文字](Page-Name)` 互相链接，不带 `.md`。
- **做完**的条目移到「已完成」，页面保留，作为当时的设计记录。
- **编辑方式**：在主仓库的 `docs/roadmap/`（Wiki 的本地克隆，主仓库不跟踪它）里修改、提交，然后推送。推送 Wiki 不会触发 CI，也不会在主仓库留下提交。
- 侧栏是 `_Sidebar.md`，加页面时一并更新。
