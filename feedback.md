# 用户反馈汇总

这里是社区讨论和用户真实使用中的反馈的收件箱，用来排优先级。某一条决定要做时，再拆成独立的条目文件，加进 [README](README.md) 的表格。不用 GitHub Issues。

每条下面的「核对」是对照代码得出的结论，括号里是对应的 issue 和修复它的 commit（在 `main` 上），2026-11-26 基于 `main`（`70de32d`）：属实、推断合理（需要复现）、原因与原文分析不同，或不做。

## GitHub Discussion #7（2026-11-26，Windows 深度评测）

来源：<https://github.com/wesleyel/flowie/discussions/7>

### 交互 Bug

- [x] **代码块里粘贴多行代码会被拆成多个节点**（[#11](https://github.com/wesleyel/flowie/issues/11)，`aa51d05`）：多行代码粘贴进 `BlockKind::Code` 时被当成大纲解析，拆成了多个节点。
  - 核对：属实。`crates/flowie-app/src/outline/clipboard.rs` 的 `paste` 遇到多行文本就调 `parse_any`，`Target::Text` 的多行分支没有排除 Code。处理：当前行是 Code 时，直接把纯文本插进这一行。
- [x] **搜索过滤后复制会带上未匹配的隐藏节点**（[#12](https://github.com/wesleyel/flowie/issues/12)，`9ed3107`）：在过滤状态下选中节点复制，`copy` 直接调 `tree.to_items(&roots)`，导出了整棵子树，包括被过滤掉的后代。
  - 核对：属实，而且影响更大。`cut` 和 `delete_node`（`outline/structure.rs:239`）走的是同一个 `block_roots()`，所以过滤状态下剪切或删除，也会把看不见的后代一起移进回收站。东西能从回收站恢复，但用户预料不到。修复时三个命令要一起考虑：只操作可见节点，还是至少提示「包含 N 个隐藏的后代」。
- [x] **在视口最后一行回车，新行跑到窗口下方**（[#13](https://github.com/wesleyel/flowie/issues/13)，`7f39199`，未在界面里实测）：新行没有自动滚进可见区域，要手动滚动。
  - 核对：推断合理，需要复现。`outline/history.rs:34-36` 先 `refresh(true)`，再 `reveal_edit()`（`outline/display.rs:174`），后者调 `list.scroll_to_reveal_item`。新行还没测量，高度按 0 算，很可能被判断为「已经可见」。可以试两种改法：下一帧（测量之后）再 reveal；或者先给新行一个估计高度（见下面「超大文档长滚动」）。
- [x] **正文节点（`Paragraph`）回车后变回 `Bullet`**（[#14](https://github.com/wesleyel/flowie/issues/14)，`d572fcb`）：没有延续正文样式。
  - 核对：属实。`crates/flowie-core/src/tree/node.rs` 的 `BlockKind::is_list` 只包含 Todo 和 Numbered。建议：Paragraph 回车后仍是 Paragraph，空行再回车退回 Bullet，和 `tree/ops.rs` 里空列表项的现有规则一致。

### 性能、存储与导入

- [x] **超大文档滚动**（[#16](https://github.com/wesleyel/flowie/issues/16)，`5c91efc`：用估算的平均行高预填，没有采用 Fenwick 方案）：没测量过的行默认高度为 0。导入 Bike 的 `MobyDick.opml` 后，滚动条一段一段地变长，没法一次拖到底。
  - 用户实测可行的方案（备选，没有采用）：
    1. 按字符类型、长度、字号、缩进、备注、窗口宽度，粗估每行换行后的高度；
    2. 用树状数组（Fenwick Tree）维护累计高度索引，单次拖动期间冻结快照，避免真实高度回填导致跳动；
    3. 落到目标长段后，再按段内比例精确定位；
    4. 编辑单行时局部更新，窗口宽度、展开状态或搜索变化时重建。
  - 核对：属实，但有更省事的第一步。GPUI（`gpui-pre 0.3.12` 的 `ListState`）自带 `with_uniform_item_height`：先给没测量的行填一个统一的估计高度，渲染后再换成真实高度。另外还有 `measure_all`，但对超大文档太贵。Flowie 目前两个都没用（`outline/mod.rs:329`）。建议先接上估计高度，不够再考虑 Fenwick 方案。
- [x] **清空回收站后，SQLite 文件体积不变小**（[#17](https://github.com/wesleyel/flowie/issues/17)，`8ad52e3`）：删除并彻底清除（purge）后，磁盘空间没有回收。
  - 核对：属实，代码里没有设置 `auto_vacuum`。改 `auto_vacuum` 要对老库跑一次 `VACUUM`，按兼容规则要加一个 `MIGRATIONS` 步骤。更省事的做法：只在用户主动「清空回收站」之后跑一次 `VACUUM`（或者放到后台执行），不改数据库格式。
- [ ] **展开或删除大文档后内存不回落**（[#18](https://github.com/wesleyel/flowie/issues/18)；撤销部分已修，`171d218`：Moby-Dick ×5 导入的撤销记录从 13.1 MB 降到 0.4 MB；界面层占用的内存还没有复现）：导入 5 遍 `MobyDick.opml` 后按 `Ctrl+0` 全部展开，内存涨到约 200 MB；导入 100 MB 的 Markdown 涨到约 555 MB；删除节点后内存不降。
  - 核对：属实，但原因和原文的分析不同。
    1. main 上撤销用的 `Change`（`crates/flowie-core/src/tree/mod.rs:30`）保存的是整个节点的前后快照。
    2. `history.rs` 的 `LIMIT = 2000` 限制的是撤销步数，不是字节数；一次大导入只算一步，却握着全部节点。
    3. 删除是软删除，节点在保留期内本来就留在内存里，所以「删了内存不降」符合当前设计。

    [按节点同步](per-node-sync.md) 的 P0.6 按字段补丁目前只在 `per-node-sync` 分支（`db9ed26`），分支上新建只记父节点、同一步里同一字段的补丁合并（`9e8164e`），导入的撤销步骤和 main 一样在 1 MB 以内；删除为永久删除时仍要存整个节点，这是重做所需。
  - 下一步：先量一下撤销栈、`Tree` 和排版缓存各占多少内存，再决定要不要按字节限制撤销栈，以及大导入之后是否清空撤销栈。
- [ ] **大型 Markdown 导入与超长备注**（[#19](https://github.com/wesleyel/flowie/issues/19)；导入部分已修，`68d7ef3`；超长备注不能滚动还没修）：导入 100 MB 的维基语料时，`###` 标题变成了带 `###` 的普通节点，正文全塞进一个节点的 `note`，出现超长备注；而且超长备注点开后，在节点内和视口内都没法正常滚动。
  - 核对：属实，有两个原因。
    1. `crates/flowie-core/src/io/text.rs` 的 `parse_line` 只认带空格的 `# ` / `## ` / `### `，所以 `####` 及更深的标题和 `###标题` 这种不带空格的写法，都会原样变成普通行。
    2. `parse_text` 里，只要文件中出现过一个列表标记（`has_markers`），所有不带标记的段落都会追加进上一项的备注。所以一个标题下面的整节正文都进了它的备注。

    处理：H4 到 H6 映射成 H3；标题下的段落改成子节点（Paragraph），不再塞进备注。超长备注不能滚动是另一个界面 bug，要单独修。

### 体验与功能许愿

以下都是新功能，按规则先记录，不实现。

- [x] **把中文顿号 `、` 当成 `/` 唤起斜杠菜单**（[#15](https://github.com/wesleyel/flowie/issues/15)，`70ee5e8`）：这样在中文输入法下不用频繁切换中英文。
  - 核对：可以做。触发点在 `crates/flowie-app/src/text/inline.rs` 的 `InlineKind::Slash`（第 156 行）和 `before.ends_with('/')`（第 184 行）。`、` 是 3 个字节，而现在的 `caret - 1` 默认前一个字符只占 1 个字节，要一起改。有 `at_word_start` 检查，中文句子中间正常打出的顿号不会误触发。
- [x] **内容区最大宽度设置**：全屏或宽屏时限制行宽，长文读起来更舒服。
  - 已实现（`88475db`）：窄 680 px、适中 960 px、全宽（默认）三档，在「设置 → 外观」里选择，或按 ⌃⌘W（Windows / Linux 上是 Alt+W）循环切换，大纲菜单里也有。
- [ ] **全局快捷键呼出 Quick Capture 小窗**：直接记进当天的日记。
- [x] **关闭窗口后驻留后台 / 系统托盘**：符合 Windows / Linux 的使用习惯，不用反复重开（见 [系统托盘与关闭行为](system-tray.md)）。
- [x] **更新 README 的 Windows 支持说明**：评测认为 Windows 版已经相当可用，空载内存约 19 MB。
  - 核对：不做。README 已经有「Windows (preview)」一节，内容准确；按文档范围规则，README 只写核心功能，内存数字这类细节不放进去。
