# iOS 原生版与跨平台解耦

状态：草案（2026-11-26 按[下一阶段排期](Release-Plan)重写）。这次重写改了两件事：iOS 从 GPUI 改成原生界面；旧方案里的 `flowie-session` 大重构裁成了 `flowie-doc`。

2026-11-27 修订：重度用户、信息密度、iOS 平台、技术可行性、市场五个产品角色讨论了两轮，每个角色只和协调人对话，由协调人汇总分歧、交给各方反驳，最后由维护者拍板。据此改了 §2 范围、§4 界面、§5 速记入口和 §8 发布门槛与最低系统。

目标有两个：
- 推出精简的 iOS 原生版：离线可用，能速记、能查阅、能同步。
- Rust 核心只写一份，同时供三类客户端使用：GPUI 桌面（macOS、Windows、Linux）、Swift 写的 iOS、浏览器。

## 0. 结论先行

- **iOS 用原生界面**：SwiftUI 做外壳，大纲页用 UIKit。不追求和桌面功能对齐。
- **大纲页要密**：默认字号下一屏 20 行以上，正文不被缩进挤窄（§4.1）。
- **最低 iOS 26**，App Store 版只走 iCloud，iCloud 在 Mac 和 iPhone 之间跑通之前不发布（§8）。
- **Swift 只做投影**：所有读写都经 UniFFI 调 Rust 的 `flowie-doc`。Swift 不碰 SQLite schema，不自己做合并，也不用 CoreData 再存一份。
- **不做大 session 重构**：改成一个薄的 `flowie-doc`，内容是 Workspace + Op + Outcome。规则是「同一段逻辑有了第二个使用方才下沉」。iOS 就是 Enter/Backspace 语义的第二个使用方，搬过去的时候，桌面端在同一个 commit 里改为调用它。
- **浏览器最后做**：TS 原生界面加 wasm 核心，复用的是 iOS 那套 Op 接口。
- **边界靠工具强制**，不靠自觉：cargo-deny 的 wrappers，加上 CI 里各个 target 的检查。

## 1. 为什么放弃 GPUI-on-iOS

旧方案（2026-11-26 调研，见 git 历史 `a3280c5`）打算一套 GPUI 界面覆盖 iOS。`gpui-pre-ios` 已经有的能力：完整的 `UITextInput`（含输入法组字）、触摸手势、边缘返回、键盘 inset。

缺的部分，原生界面都是系统自带的：
- **VoiceOver**：没有接 UIAccessibility，上游路线里也没有这项。
- **`UITextInteraction`**：没有选择手柄、放大镜和编辑菜单。
- **按键投递**：回车和硬件键盘快捷键不会作为 key event 送过来。
- **其他系统能力**：系统上下文菜单、拖放、触感反馈、滚动回弹、富剪贴板。

另外还要像 `third_party/gpui-pre-macos` 那样再扫一遍私有 API。

iOS 版只需要精简功能。走原生的代价只是 iOS 界面单独写一份，而 Rust 核心（树、存储、同步、markup、搜索、编辑规则）照样复用。桌面三端继续用 GPUI。

## 2. iOS v1 范围

### 2.1 必须有

| 功能 | 说明 |
|---|---|
| 浏览大纲 | 从 Home 进入；点圆点缩放进入（NavigationStack 压栈）；面包屑可以点 |
| 编辑 | 回车在光标处拆分出新行；行首退格合并；缩进 / 反缩进；上移 / 下移；完成；删除（软删除，底部 toast 可撤销）；折叠 / 展开；撤销 / 重做 |
| 移动到… | 用搜索的选择器选目标，把条目移过去。手机上没有拖拽，没有它就整理不了大纲 |
| 显示 / 隐藏已完成 | 页面「…」菜单里切换，复用 `ViewOptions.hide_completed` |
| 最近删除 | 设置里的一个列表，只能恢复，不做清空。只用 iPhone 的用户也要能找回内容 |
| 图片 | 同步过来的图片显示成缩略图（见 §2.3）；不能插入新图片 |
| 今天的日记 | 支持前一天 / 后一天切换 |
| 搜索 | 复用 `flowie-core/src/search.rs`，过滤语法和桌面一致 |
| 星标 | 列表，加星 / 取消 |
| 备注 | 可以查看，在 sheet 里编辑 |
| 速记 | App Intent「记到今天的日记」。它跑在主 App 进程里，快捷指令、Siri、Action Button、控制中心一次全覆盖；另加主屏幕快捷操作 |
| 同步 | App Store 版只有 iCloud。自建服务器只在调试版和 TestFlight 里保留，用来在 iCloud 跑通之前测同步 |

### 2.2 明确不做

- 公式渲染。
- 插入图片（显示已同步的图片是要做的，见 §2.1）。
- 新建镜像或链接。
- 拖拽排序、多选。
- `/` 菜单、改块类型。
- 导入导出、分享包。
- 完整的回收站（清空、永久删除）。v1 只有「最近删除」的恢复。
- 日历。
- MCP。
- 教程。
- 分享扩展：放到 iOS 1.1，见 §5。
- 小组件：以后再做。
- 显示密度设置：不做，字号和密度都跟随系统的 Dynamic Type。

放到 iOS 1.1：分享扩展；带 AppEntity / IndexedEntity 的 Intent（打开页面、搜索）、Spotlight 和 Handoff；页面底部的只读反向链接；键盘工具栏的 Aa 格式菜单。

### 2.3 没渲染的内容怎么显示，怎么防止坏数据

文本存的是 markdown-lite 纯字符串（`markup.rs`），桌面端本来就是「只有正在编辑的那一行显示标记」。iOS 照搬这个规则：

- **非焦点行**：Rust 用 `markup::parse` 得到 runs，Swift 映射成 `AttributedString`。粗体、斜体、删除线、代码、高亮、颜色、标签、日期、链接都渲染。`flowie:ID` 链接点了就跳转。
- **焦点行**：显示原文，可以编辑，和桌面一样。
- **公式**：显示成带底色的等宽 `$…$` 原文，可以编辑，不会丢数据。
- **图片**：显示缩略图，最高 64pt。宽高在 `blobs` 表里已经有，行高提前算好，加载完成时不会跳动。文件还没下载到本机时显示占位。
- **镜像**：显示源节点的内容，编辑时写回源节点，由 Rust 的 `resolve` / `source` 处理。

必须防住三种坏数据的情况：

1. iOS 的智能引号和智能破折号会改写标记符号。代码里关掉，正文也默认关掉。
2. 输入法组字期间触发结构操作。回车只在 `markedTextRange == nil` 时才转成 Enter。
3. Swift 自己写库，绕过镜像解析、分数 rank、HLC 和 outbox。从设计上杜绝：Swift 根本拿不到库。

### 2.4 验收标准

- 只装了 iPhone 版的新用户，能离线浏览、编辑、搜索、速记，也能找回删掉的内容。
- 默认字号下，6.1 英寸的 iPhone 一屏显示 20 行以上；中文拼音组字时回车不会拆行。
- 同时有 Mac 版的用户，在手机上用快捷指令记到今天的日记，Mac 在 1 分钟内能看到（前台时通常 5 秒内）。
- 两端各自正常使用一周，不丢内容，不出现重复的日记页，不破坏 markup 原文。

这也是 App Review 4.2.3（必须能独立使用）的要求：没有 iCloud 也必须能在本地编辑。

## 3. 代码复用与解耦

### 3.1 crate 图

```
flowie-core      树 · 存储 · 图片 · 导入导出 · 搜索 · markup · flatten · 日记
                 [feature store：schema + SQL，native/wasm 都能编]
                 [feature writer-thread：仅 native]
flowie-sync      引擎状态机 + RecordStore trait + wire；feature http（ureq driver）
flowie-doc       Workspace（open / commit / apply_remote，实现 RecordStore）
                 + Op + Outcome + 查询；不依赖 GPUI
flowie-math      公式（GPUI element），只给 flowie-app 用
flowie-app       GPUI 桌面；macOS 且开启 cloudkit 时依赖 flowie-cloudkit
flowie-cloudkit  仅 macOS 依赖；build.rs 用 swift build 编 FlowieCloudKit
flowie-ffi       UniFFI：Workspace / Op / Outcome / 查询 / SyncEngine，给 iOS 用
flowie-server    自建服务器（axum），只依赖 flowie-sync::wire
flowie-wasm      最后做：在 Web Worker 里跑 core[store] + sync + doc
```

依赖方向：`flowie-app` / `flowie-ffi` / `flowie-wasm` → `flowie-doc` → `flowie-sync` → `flowie-core`。

### 3.2 flowie-doc

**R1（1.0 之前，限时 3 天，行为不变）**：把下面两块抽成 `Workspace`，`Outline` 改为持有 `ws`。
- `main.rs` 的打开流程：`store::open`、load、`Writer::spawn`。
- `outline/history.rs` 的提交路径：`commit_with_imports_and_trash`，即 History、`take_dirty`、Writer、trash。

P0.5、P0.6、P0.7 和 `apply_remote` 改的都是这条路径，先抽出来，就只需要改一次（见[同步 §7.1](Per-Node-Sync)）。

**Op**（iOS 用到哪个，搬哪个，桌面端在同一个 commit 里改为调用）：

| Op | 说明 |
|---|---|
| `SetText` / `SetNote` | 打字时节流发送，大约每 300 ms 一次 |
| `Create` | |
| `Enter{id, sel}` | 两层规则都在这里。底层是 `tree/ops.rs` 的 `split`：沿用列表类型、空的待办或编号项退回普通 bullet、展开且有子节点时在末尾新建第一个子节点。上层是 `structure.rs` 的 `newline`：在页面标题里回车新建第一个子节点、在镜像上回车新建普通兄弟、先删掉选中的文字 |
| `BackspaceAtStart{id}` | 底层是 `merge_into`：镜像行、图片行拒绝合并。上层是 `editing.rs` 203–226 行：当前缩放页的标题不能合并；无文字、无备注、无图片、不是镜像、也没有子节点的空行直接删除；有子节点时，如果上一行是它的父节点或上一行自己也有子节点，就拒绝合并。「上一行」取决于当前页的可见行，所以 Workspace 持有最小的视图状态 `View{zoom, opts}` |
| `Indent` / `Outdent` / `Move` | |
| `SetCompleted` / `SetCollapsed` / `SetStar` | |
| `Delete` | 软删除 |
| `JournalAppend` | 往今天的日记追加，App Intent 用 |
| `Undo` / `Redo` | 撤销分组和 MCP 一致：一次 `apply(Vec<Op>)` 是一个撤销步骤 |

每次 `apply` 返回 `Outcome { changed_ids, structure_changed, focus: (id, utf16) }`。`changed_ids` 先从 Tree 的变更记录里取，不依赖 P0.6。行的标识用节点 ID，镜像里的行用稳定的虚拟 ID，可以直接给 diffable data source 用。远端变更的 `ChangeSet` 也是这个类型。

**查询**：
- `page(root) -> PageView`：行带原始 markup 和解析好的 span，复用 `flatten.rs` 和 `markup.rs`。
- `search(q)`、`starred()`、`breadcrumbs(id)`、`journal_day(date)`、`resolve_link(id)`。

**生命周期与编辑状态**：
- `open(db, images_dir, actor_role)`、`flush()`、`observe(callback)`。
- `begin_edit(id)` / `end_edit(id, text)`：输入法组字期间不让远端改动焦点行，这条规则在 Rust 里执行。

**MCP**：`agent/tools.rs` 的 `apply_create`、`apply_update`、`apply_move`、`apply_delete`、`apply_journal` 本身就是一套 CRUD + journal + batch，以后按需改成调用 Op（R2）。R2 不排在任何事情前面。

**不下沉的部分**：
- `selection.rs`（块选择）。
- `structure.rs` 的 `DropTarget`：落点按像素计算。
- `text/rich.rs` 的 `EditMap`。
- `app/i18n.rs`：iOS 用 String Catalog。
- `settings/` 的 `Config`：主题、快捷键、accent 这些，原生界面用不上。

### 3.3 FFI 规则

- 边界上的偏移统一用 UTF-16（iOS 和浏览器都是 UTF-16），换算函数放在 `flowie-doc` 里，两边共用。
- 接口冻结：新增 API 必须先有第二个使用方。桌面端调用 `flowie-doc` 本身就算一个使用方。
- 用脚本把 Rust 打包成 XCFramework（`aarch64-apple-ios` 加模拟器两个 target）。Swift 端用一个 `StoreProtocol` 的 mock 来做 SwiftUI 预览，只改界面时不用重新编译 Rust。

### 3.4 边界怎么强制

- `deny.toml` 的 `[bans]` 加 wrappers（CI 本来就跑 cargo-deny，不增加成本）：
  - gpui-kit 只允许 `flowie-app`、`flowie-math` 依赖；
  - rusqlite 只允许 `flowie-core`、`flowie-server`；
  - tokio 只允许 `flowie-server`；
  - uniffi 只允许 `flowie-ffi`。
- CI 新增一个 targets job：
  - `cargo check -p flowie-core -p flowie-sync --no-default-features --target wasm32-unknown-unknown`；
  - 在 macOS runner 上跑 `cargo check -p flowie-ffi --target aarch64-apple-ios`。
- 兜底检查：`cargo tree -p flowie-doc -e normal` 的输出里不能出现 gpui。
- 时间和随机数由调用方注入，见[同步 §4](Per-Node-Sync)。

## 4. iOS 界面与交互

2026-11-27 讨论定下。第一版原型（SwiftUI inset-grouped List，一行约 53pt，一屏约 13 行，圆点画成待办的空心圆，左滑缩进、点圆点完成）全部推翻。

### 4.1 大纲页的密度

- **控件**：UICollectionView 的 plain 列表（`UICollectionLayoutListConfiguration(.plain)`）加 diffable data source，每行一个 UITextView 子类。不用 SwiftUI List：默认行高 44pt、插边距和分隔线，cell 复用时还会丢掉第一响应者。设置、搜索结果、星标、最近删除这些页面继续用 List。整页一个 TextKit 2 视图留作 v2 的研究方向（估 30–60 天）。
- **几何**（默认 Large 字号）：
  - 去掉卡片和分隔线，左边距 12pt，右边距 16pt。
  - 17pt 字，22pt 行高，上下各 3pt，行距 28pt。
  - 圆点是 20pt 槽位里的 6pt 实心点，对齐第一行；子项折叠时外面加一圈 16pt 的环，不用 chevron。整个槽位乘行高都是点击区域。
  - 换行后的续行对齐正文左侧，不缩回圆点下面。
  - 已完成：删除线加 45% 不透明度，不画勾选框。
  - 备注在行下显示一行 13pt 次要色的预览。
  - 不在编辑的行里，长链接从中间截断到约 28 个字符；正在编辑的行显示原文。
- **深层规则**：
  - 每级缩进 16pt，用 `@ScaledMetric` 随字号缩放，最多 22pt。
  - 正文那一栏至少保留屏幕宽度的 55%，到限度就停止缩进：Large 字号下最多 6 层，最大的无障碍字号下 3 层。
  - 更深的行照常显示，靠引导线和槽位里的深度数字标出层级，点数字缩放进去。
  - 引导线 0.33pt、10% 不透明度，画在每个祖先圆点的 x 位置；当前编辑行的祖先那几条提到 30%。
  - 打字时绝不自动缩放，也不弹提示。「缩放到这里」放在长按菜单、VoiceOver 操作和 ⌘→ 里。
- **新建**：点最后一行下方的空白处新建一行，不要「New bullet」输入框。

### 4.2 输入

- **回车**：在 `shouldChangeTextIn` 里拦截 `"\n"`，只在 `markedTextRange == nil` 时才发 `Enter`。
- **行首退格**：UITextView 在开头删除时不走 `shouldChangeTextIn`，要重写 `deleteBackward`，然后发 `BackspaceAtStart`。
- **焦点迁移**：先让新 cell `becomeFirstResponder`，再让旧的放弃。打字只 `reconfigureItems` 那一行，结构变化才换 id 快照，绝不 reload 焦点行。焦点行滚出屏幕时 `end_edit`，不硬保键盘。
- **打字不重载整页**：FFI 的编辑返回 Outcome（变了哪些 id、有没有结构变化、焦点的 UTF-16 偏移），Swift 只用 `rows(ids)` 重取变了的行，结构变化才重读整页（2026-11-27 已做）。行内容按需取，等 2 万行的性能测量之后再决定要不要做：Rust 侧 2 万行的 `page()` 约 5 ms，Swift 侧的开销留到 UIKit 大纲页实测。
- 每一行关掉智能引号和智能破折号（`smartQuotesType`、`smartDashesType = .no`）。
- 键盘收起方式 `.interactive`；底部钉在 `keyboardLayoutGuide` 上，SwiftUI 外层 `.ignoresSafeArea(.keyboard)`，免得两边各加一次键盘边距。

### 4.3 外壳、标题和启动

- **标签页**：`TabView` 放今天 / Home / 星标，再加系统放在最右侧的 `Tab(role: .search)`。往下滚动时标签栏收起（`tabBarMinimizeBehavior(.onScrollDown)`）。iPad 用 `.sidebarAdaptable` 得到侧栏。
- **标题**：只有今天、Home、星标这几个顶层页用大标题。缩放进去的页面用小标题，标题就是缩放进去的那个条目，面包屑放在 `navigationSubtitle` 里、从中间截断；长按返回键列出完整路径。若大标题在 UIKit 列表里收起不稳，就全部用小标题。
- **启动**：恢复到上次的页面和滚动位置；如果日期变了，或者离开超过一小时，就打开今天的日记。启动时不弹键盘，也不自动新建空行（两台设备同一天各建一个空行，有重复日记页的风险）。速记走 §5 的入口。
- **新用户**：空的 Home，一行灰色提示「点圆点进入」，第一次进入后消失。已有 Mac 的用户看到「正在从 iCloud 同步你的大纲…」，然后就是自己的内容。

### 4.4 工具栏、手势和设置

- **键盘工具栏**（`inputAccessoryView`，所有行共用一个，44pt 高，8 格各 44pt）：反缩进、缩进、上移、下移、完成、移动到…、撤销（长按重做）、收起键盘（钉在最右侧）。
- **导航栏**：右上角只有一个「…」菜单：星标、显示已完成、复制链接。撤销、重做和设置齿轮不放在页面顶部。
- **长按菜单**（长按圆点）：星标、移动到…、备注、复制链接、缩放到这里；有子项时加折叠 / 展开，最后是删除（滑动之外的删除入口）。双击有子项的圆点也能折叠 / 展开。
- **滑动**：从左往右滑是完成（可以整滑），从右往左滑是删除（不能整滑），删除后底部 toast 可撤销。左滑起点离屏幕边缘 20pt 以上，不和系统返回手势抢。
- **iPad 硬件键盘**：`UIKeyCommand` 接 Tab、⇧Tab、⌘Enter 和 Mac 键位，每个都带标题，好出现在 iPadOS 的菜单栏和按住 ⌘ 的浮层里。
- **设置**：从 Home 工具栏打开一个 sheet，不占标签页：iCloud 同步和状态、最近删除、外观、关于。自建服务器只出现在调试版和 TestFlight 里。系统自己提供的（语言、Siri、通知）留给「设置」App。
- **无障碍**：每行是一个元素，label 是正文，value 是「第 3 层，4 个子项，已折叠，已完成」；自定义操作包括缩进、反缩进、上移、下移、完成、缩放进入、折叠 / 展开、删除；加「同级」「父级」两个 rotor。

### 4.5 参考

- Workflowy：点圆点进入、折叠的环、整棵子树平铺、「移动到」选择器。
- 幕布：中文用户习惯的密度，界面元素少而安静。
- Things 3：克制的排版，完成时的触感反馈，一行备注预览。
- Drafts：打开就能写，把快捷指令当核心功能。
- Apple 自家：提醒事项点空白新建一行，备忘录的键盘工具栏，邮件 / 文件的搜索标签，长按返回键看历史。
- 反面教材：Logseq 手机版缩进太宽，到第 4 层就没地方。

## 5. 系统集成与生命周期

- **数据库位置**：从第一天起就放在 App Group 容器里，以后加扩展不用搬家。
- **App Intent**（v1，2026-11-27 已做）：「记到今天的日记」在主 App 进程里后台运行，调 flowie-doc 的 `capture::append`，不涉及多进程写库。速记入口还有主屏幕快捷操作、控制中心控件和 Action Button，都走「写今天的日记」：打开今天的日记、光标落在末尾空行（没有才新建）、弹出键盘。控件所在的 WidgetKit 扩展只请系统在 App 里运行 Intent，不打开数据库。
- **分享扩展**（iOS 1.1，上线后大约 4 周）：扩展把内容写进一个 inbox 文件，主 App 回到前台或后台刷新时导入。这样就不用多个进程同时写 SQLite，也不会遇到 `0xdead10cc`。
- **小组件**：以后再做，只读，届时用 `local_seq`（见[同步 §6](Per-Node-Sync)）。
- **生命周期**：进入后台前先 `end_edit`，再 `flush`，结束写事务，不持有文件锁。
- **后端**：CloudKit 通过 Swift 包 `FlowieCloudKit` 接入，和 macOS 共用（[同步 §5.2](Per-Node-Sync)）。自建服务器用 Rust 现有的 HTTP driver，只在调试版和 TestFlight 里提供，App Store 版不带。
- **App Review**：
  - Rust 静态库和自带的 SQLite 都没有问题。
  - 隐私清单复用 macOS 的。
  - App 内不创建账号，所以不涉及 5.1.1(v)（账号删除）。
  - 必须满足 4.2.3，见 §2.4。

## 6. 浏览器（最后做）

- **选原生 TS 界面加 wasm 核心**，不用 `gpui-pre-web`。`gpui-pre-web` 的问题：
  - `prompt_for_paths` 直接返回「不支持」，剪贴板只有文本；
  - 画在 canvas 上，没有无障碍；
  - 依赖 wasm_thread，需要 SharedArrayBuffer 和 COOP/COEP 头；
  - `flowie-app` 还依赖 interprocess、dirs、libc、Writer 线程，在 wasm 上要大量 cfg 改造。
- **界面**：每行一个 contenteditable。
- **核心**：`flowie-wasm` 在 Web Worker 里跑 core（`store`，不带 `writer-thread`）+ sync + doc。存储用 sqlite-wasm + OPFS（OPFS 的同步访问只能在 Worker 里用），schema 和桌面同一份。
- **后端**：只接自建，用 fetch driver。
- **复用**：浏览器是 Op 接口的第三个使用方，Enter/Backspace 的语义在做 iOS 时已经下沉了。
- **开工前先验证** rusqlite 能不能编译到 wasm。

## 7. 实施阶段

| 阶段 | 跟着哪个版本 | 内容 |
|---|---|---|
| A | 1.0 | P0.1 日记逻辑搬进 core；R1 抽出 Workspace；deny wrappers；core 拆 feature；时间注入；wasm CI 检查 |
| B | 同步 1.1 | Workspace 实现 `RecordStore`；`apply_remote` 返回 `ChangeSet` |
| C | CloudKit | `flowie-ffi` 骨架；Swift 包 `FlowieCloudKit`，iOS 的 FFI 从这里长出来 |
| D | iOS v1 | XCFramework 脚本；SwiftUI 外壳和 UIKit 大纲页；Op 按需搬进 `flowie-doc`，桌面在同一 commit 切换；App Intent；TestFlight 与同步 P3/P4 并行（Mac + iPhone 是测同步最真实的组合） |
| E | iOS 1.1 | 分享扩展（inbox 文件）；自建 beta 转正式 |
| F | 以后 | 浏览器；小组件；iPad 专项（侧栏、多窗口） |

## 8. 定价与发布

- 在现有 App 记录（`flowie.spokey.cn`）上加 iOS 平台，做 Universal Purchase，老用户自动获得 iOS 版。iCloud 容器 `iCloud.flowie.spokey.cn` 已建好，App ID 已开 iCloud（CloudKit）和推送（2026-11-27）。
- **发布门槛**：iCloud 在 Mac 和 iPhone 之间跑通、不出现重复的日记页，并且带 CloudKit 的 Mac App Store 版已经上线，iOS 版才发布。理由：通过 Universal Purchase 免费拿到 iOS 版的 Mac 用户最先写评论，「不跟 Mac 同步」的差评会一直挂在商店页面上。
- 不做订阅。
- **最低系统版本：iOS 26**（原定 iOS 17）。只测一套设计语言，搜索标签、标签栏收起、`navigationSubtitle` 都能直接用；首批用户是 Mac 付费用户，系统都比较新。CKSyncEngine 在 iOS 17 就有，不受影响。

## 9. 未决问题

- iPad 专项适配排在哪个版本（v1 至少要有侧栏和硬件键盘，不能是放大的手机布局）。

- Android：没有计划。真要做，可以复用 `flowie-ffi` 的接口形状，用 Kotlin 写原生界面。
