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
- [ ] 加宽节点圆点的点击区域到约一级缩进，悬停反馈覆盖整个区域
  圆点不放大；别和左侧折叠箭头抢点击。

## 以后 · Later

- [ ] 支持 Shift+Enter 在正文和备注里一律节点内换行
  面包屑、链接和页标题只取第一行；导出、iOS、网页端要一起验证。
- [ ] 改用 ⌥Enter 进出备注，不再把光标后的文字搬进备注
  保留备注字段，不与正文合并。
- [ ] 支持在备注末尾空行再按回车时新建下一个节点
- [ ] 编辑时只展开光标所在的标记，先让外部链接保持折叠
  不做完整所见即所得；目的是减少点进一行时的换行跳动。
- [ ] 把标签和日期原地显示成小标签样式，未完成待办的过期日期变色
  不挪到行尾，不新增节点属性。
- [ ] 支持命令面板，可搜索并执行全部命令
- [ ] 支持打字机模式，编辑时让光标所在行保持在屏幕固定高度
- [ ] 支持可开关的大纲侧边栏，按首页顺序浏览并切换页面
  只列有子节点的条目和星标页，默认展开一层；不做文件夹，不新增数据结构。

## 收件箱 · Inbox

- [ ] 把行内公式和镜像从 ⌘M、⌘⌥M 换开，让给系统最小化 `#mac`
  同时给“最小化”菜单项配上 ⌘M。
- [ ] 更换打开废纸篓的默认键 ⌘⇧⌦ `#mac`
  笔记本键盘没有向前删除键。
- [ ] 给复制节点加默认键 ⌘D
- [ ] 核实 ⌃1–⌃4 展开层级是否被系统切换桌面截走 `#mac` `#manual`

> 由 `to` 自动同步 · 未完成 14 项 · 已完成 0 项 · [TODO](TODO)
<!-- to:home:end -->
