# Flowie 待办

> Flowie's personal todo list, kept in Chinese by the developer. Ideas and feedback: [Discussions](https://github.com/wesleyel/flowie/discussions). What shipped: [CHANGELOG](https://github.com/wesleyel/flowie/blob/main/CHANGELOG.md).

## 规则

- **数据与视图分离**：源数据保存在主仓库根目录的 `todo.txt`，平时通过 `to` CLI 维护；[TODO](TODO) 由 `to export -i wiki/export.json` 自动生成 GFM 分组视图。
- **格式**：未完成以 `- ` 开头，已完成以 `x ` 开头，2 空格缩进支持层级；子任务自动继承父任务的 `+scope` 与 `#tag`。
- **标签**：`+scope` 不设限制（自由模块名）、`#tag` 标平台（`#mac` `#ios` `#web` `#linux`，空为全平台）或 `#manual`、`@now` / `@later`（阶段）、`@added(YYYY-MM-DD)` / `@done(YYYY-MM-DD)`（日期自动记录与排序）。
- **备注不限长度**：须以 `YYYY-MM-DD` 日期开头，主要说明为什么（背景、动机、验收标准或 Discussion / PR / issue 链接），不写具体实现过程；设计细节写进代码或 `docs/`。

查看完整分组列表：[TODO](TODO) · 设计方案：[iOS 交互设计方案](ios-interaction)（[HTML 交互原型](ios-redesign-draft.html)）
