# Flowie 待办

> Flowie's personal todo list, kept in Chinese by the developer. Ideas and feedback: [Discussions](https://github.com/wesleyel/flowie/discussions). What shipped: [CHANGELOG](https://github.com/wesleyel/flowie/blob/main/CHANGELOG.md).

## 规则

- **数据与视图分离**：所有增删改通过 `to` CLI 写入 `tasks.md`（不手工排版），[TODO](TODO) 由 `to render` 自动按「模块（Scope）→ 平台（Platform）→ 当前在做 / 长期计划 / 已完成」生成。
- **模块（`+scope`）**：顶层任务必填（`+editor`、`+nav`、`+keymap`、`+theme`、`+i18n`、`+agent`、`+ios`，未分类临时放 `+inbox`）；子任务可省略，自动继承父任务模块。
- **平台（`#mac` `#ios` `#web` `#linux`）**：省略即 `all`（全平台）；子任务未写时继承父任务平台。需要亲自动手的加 `#manual`。
- **三类阶段**：`@now`（当前在做 / 短期计划，控制并发）→ `@later`（长期计划，默认可省略）→ `[x]`（已完成，`to done` 自动打勾）。
- **日期自动记录与排序**：`to add` / `to done` 自动记录 `added:YYYY-MM-DD` 与 `done:YYYY-MM-DD`，生成视图按日期倒序排列。
- **一行一件事**：具体任务动词开头、写清结果，例如「修复 …」「支持 …」；多步骤任务拆成子任务挂在父任务下。
- **备注不限长度**：须以 `YYYY-MM-DD` 日期开头，主要说明为什么（背景、动机、验收标准或 Discussion / PR / issue 链接），不写具体实现过程；设计细节写进代码或 `docs/`。
- **做完打勾，定期归档**：`to done`，每周用 `to archive` 把已完成的顶层子树移进 [Archive](Archive)。发布记录以 CHANGELOG 为准。

<!-- to:home:start -->
> 由 `to` 自动同步 · 未完成 30 项 · 已完成 16 项 · [TODO](TODO)
<!-- to:home:end -->
