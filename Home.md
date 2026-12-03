# Flowie 待办

> Flowie's personal todo list, kept in Chinese by the developer. Ideas and feedback: [Discussions](https://github.com/wesleyel/flowie/discussions). What shipped: [CHANGELOG](https://github.com/wesleyel/flowie/blob/main/CHANGELOG.md).

## 规则

- **四节**：进行中 · Now（正在做，最多 3 项）→ 待办 · Next（下一批，按顺序做）→ 以后 · Later（想做但不排期）→ 收件箱 · Inbox（随手记，未分拣）。
- **顺序即优先级**：节内越靠上越先做，`to next` 取第一项。不用 `@high` 之类的优先级。
- **一行一件事**：动词开头、写清结果，例如「修复 …」「支持 …」。做不完一次提交的就拆成几行，不用子任务。
- **备注最多两行**：只写为什么做、怎样算完成，或者 Discussion / issue 链接。设计细节写进代码或 `docs/`。
- **标签只用两类**：平台 `#mac` `#ios` `#web` `#linux` `#sync`；需要我亲自动手的（真机、送审、发版）加 `#manual`。
- **做完就删**：`to done`，然后 `to prune`。发布记录以 CHANGELOG 为准。
- **每周过一遍**：清空 Inbox，Later 里三个月没动的删掉，Now 空了就从 Next 顶部补上。

<!-- to:home:start -->
## 待办 · Next

- [ ] 修复复制节点后 Toast 显示原样的 {count} 占位符 `#mac`
  toast.copied（pages/node_page/clipboard.rs:49）调用时已传 count，需查占位符为何没替换。

## 以后 · Later

- [ ] 加大节点圆点的点击区域
- [ ] 点进一行时保持所见即所得，不切换成源码，避免宽度跳动
- [ ] 在节点末尾直接显示标签、到期时间等属性
- [ ] 取消备注，与正文合并：换行后的内容就是正文

> 由 `to` 自动同步 · 未完成 5 项 · 已完成 0 项 · [TODO](TODO)
<!-- to:home:end -->
