# 反链条目：行内样式、隐藏当前页链接、长条目折叠

- [ ] 反链条目渲染行内样式：显示 `==高亮==`、粗体、斜体；链接只显示为普通文字。现在底部「引用来源」列表（`crates/flowie-app/src/pages/node_page/rows.rs:516`）和引用弹窗（`crates/flowie-app/src/pages/node_page/popover.rs:205`）都经 `plain_text_and_note` → `markup::plain_text` 去掉了所有标记，rc1–rc5 都是这样。
- [ ] 反链条目里隐藏指向当前页面的那个链接：用户已经在这一页，再显示一遍链接文字是冗余。
- [ ] 长反链条目默认只显示 3 行，点击后展开，保证反链多时能快速扫读。
