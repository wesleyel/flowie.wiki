# iOS 原生版与跨平台解耦

状态：定稿（2026-11-26 重写架构；2026-11-27 五角色两轮讨论定下 v1 范围、UIKit 高密度界面、速记入口与发布门槛）。本文保留长期有效的产品规格、UI 规范与跨平台边界；实施记录与剩余待办见 [TODO-ios](TODO-ios)。

目标：
- 推出精简的 iOS 原生版：离线可用，能速记、能查阅、能同步。
- Rust 核心只写一份，供 GPUI 桌面、Swift iOS（UniFFI）、浏览器（wasm）三端复用。

## 0. 结论先行

- **iOS 用原生界面**：SwiftUI 做外壳，大纲页用 UIKit；不追求和桌面功能对齐。
- **大纲页要密**：默认字号下一屏 20 行以上，正文不被缩进挤窄（§4.1）。
- **最低 iOS 26**，App Store 版只走 iCloud，Mac 与 iPhone 之间 iCloud 跑通且带 CloudKit 的 Mac 版上线后才发布（§8）。
- **Swift 只做投影**：所有读写经 UniFFI 调 `flowie-doc`，Swift 不碰 SQLite schema、不自写合并。
- **薄的 `flowie-doc`**：`Workspace` + `Op` + `Outcome`，遵循「出现第二个使用方才下沉」并在同一 commit 切换桌面调用。
- **边界靠工具强制**：`cargo-deny` wrappers + CI 目标架构检查。

## 1. 为什么放弃 GPUI-on-iOS

`gpui-pre-ios`（旧方案调研见 wiki git 历史 `a3280c5`）虽具备基本 `UITextInput` 与触摸手势，但缺失原生自带的关键能力：VoiceOver（无 `UIAccessibility`）、`UITextInteraction`（选择手柄/放大镜/编辑菜单）、回车与硬件键盘快捷键投递、系统上下文菜单/触感/富剪贴板，且需另行维护私有 API 补丁。走原生只需单独写一层精简 UI，Rust 核心完全复用；桌面三端继续 GPUI。

## 2. iOS v1 范围

### 2.1 必须有

| 功能 | 说明 |
|---|---|
| 浏览大纲 | 从 Home 进入；点圆点 NavigationStack 压栈缩放；面包屑可点 |
| 编辑 | 回车拆行、行首退格合并、缩进/反缩进、上移/下移、完成、软删除（可撤销）、折叠/展开、撤销/重做 |
| 移动到… | 搜索选择器选目标移动（手机无拖拽时的核心整理手段） |
| 显示/隐藏已完成 | 页面「…」菜单切换，复用 `ViewOptions.hide_completed` |
| 最近删除 | 设置内列表，仅恢复不清空 |
| 图片 | 显示已同步图片的缩略图（§2.3），不插入新图片 |
| 今天的日记 | 支持前一天/后一天切换，无内容时不建空页 |
| 搜索 | 复用 `flowie-core/src/search.rs` 过滤语法 |
| 星标 | 列表、加星/取消 |
| 备注 | 行下 1 行预览，sheet 编辑 |
| 速记 | App Intent「记到今天的日记」（后台主进程写入）+「写今天的日记」（主屏快捷操作、控制中心控件、Action Button、Siri/聚焦） |
| 同步 | App Store 版仅 iCloud；自建服务器仅保留在调试版与 TestFlight |

### 2.2 明确不做

公式渲染、插入图片、新建镜像或链接、拖拽排序、多选、`/` 菜单与改块类型、导入导出/分享包、完整回收站清空/永久删除、日历、MCP、教程、显示密度设置（跟随系统 Dynamic Type）、小组件（以后再做）。

**放到 iOS 1.1**：分享扩展（inbox 文件）、AppEntity / IndexedEntity Intent（打开页面、搜索）、Spotlight 与 Handoff、页面底部只读反链、键盘工具栏 Aa 格式菜单。

### 2.3 未渲染内容展示与防坏数据

- **非焦点行**：Rust `markup::parse` + UTF-16 偏移映射为 `AttributedString`，渲染粗体、斜体、删除线、代码、高亮、颜色、标签、日期、链接；`flowie:ID` 跳转，外部链接仅允许 HTTP(S)。
- **焦点行**：显示原文可编辑。
- **公式**：带底色等宽 `$…$` 原文显示，不丢数据。
- **图片**：缩略图最高 64pt，按 `blobs` 宽高提前占位不跳动；缺文件显示占位。
- **镜像**：显示并编辑源节点内容，由 Rust `resolve`/`source` 回写。
- **三条防坏数据红线**：① 关闭正文与备注的智能引号/智能破折号；② 仅 `markedTextRange == nil` 时拦截回车拆行；③ Swift 永不直写 SQLite。

### 2.4 验收标准

- 仅装 iPhone 版的新用户可完整离线浏览、编辑、搜索、速记并恢复删除内容（满足 App Review 4.2.3）。
- 默认字号下 6.1 英寸 iPhone 一屏显示 20 行以上；中文拼音组字回车不拆行。
- Mac + iPhone 同时使用时，快捷指令记入今天日记 1 分钟内（前台约 5 秒内）到达 Mac。
- 双端日常使用一周无丢数据、无重复日记页、不破坏 markup 原文。

## 3. 代码复用与解耦

### 3.1 Crate 图

```
flowie-core      树 · 存储 · 图片 · 导入导出 · 搜索 · markup · flatten · 日记
                 [feature store: native/wasm] [feature writer-thread: 仅 native]
flowie-sync      引擎状态机 + RecordStore + wire；feature http（ureq driver）
flowie-doc       Workspace（open / commit / apply_remote / NativeSync）+ Op + Outcome + 查询；无 GPUI
flowie-math      公式（GPUI element），仅 flowie-app 用
flowie-app       GPUI 桌面；macOS 依赖 flowie-cloudkit
flowie-cloudkit  仅 macOS；build.rs 用 swiftc 编译 FlowieCloudKit
flowie-ffi       UniFFI：Outline / EditOutcome / 查询 / NativeSync，给 iOS 用
flowie-server    自建服务器（axum），仅依赖 flowie-sync::wire
flowie-wasm      浏览器端核心（Web Worker，core[store] + sync + doc）
```

依赖方向：`flowie-app` / `flowie-ffi` / `flowie-wasm` → `flowie-doc` → `flowie-sync` → `flowie-core`。

### 3.2 `flowie-doc`

- `Workspace` 封装打开、提交、撤销、`apply_remote`、`NativeSync`、`begin_edit`/`end_edit`、`flush`。
- 下沉逻辑：按键语义（`keys.rs`：回车拆行、行首退格合并）、UTF-16 换算（`utf16.rs`）、变更追踪 `Outcome { changed_ids, structure_changed, focus }`（`outcome.rs`，镜像行使用稳定虚拟 ID，与远端 `ChangeSet` 同类型）、查找与过滤（`find`）、日记速记（`capture`）。
- MCP `agent/tools.rs` 后续按需切换调用 Op（R2，不阻塞任何里程碑）。
- **不下沉**：`selection.rs`（块选择）、像素级 `DropTarget`、`text/rich.rs` 的 `EditMap`、`app/i18n.rs`（iOS 用 String Catalog）、桌面 `settings::Config`。

### 3.3 FFI 规则

- 边界偏移统一 UTF-16（iOS 与浏览器共用 `flowie-doc::utf16`）。
- 新增 API 须先有第二个使用方（桌面调 `flowie-doc` 算第一方）。
- `scripts/build-ios-ffi.sh` 打出 `build/ios/FlowieFFI.xcframework`（真机 + 模拟器）；`apple/FlowieKit` 支持 macOS 编检（`scripts/apple-package-check.sh`）以便脱离 Xcode 跑 `ui-check`。

### 3.4 边界强制

- `deny.toml` wrappers：`gpui-kit` 仅 `flowie-app`/`flowie-math`；`rusqlite` 仅 `flowie-core`/`flowie-server`；`tokio` 仅 `flowie-server`；`uniffi` 仅 `flowie-ffi`。
- CI 目标检查：`wasm32-unknown-unknown` 检查 `flowie-core`/`flowie-sync`；macOS runner 检查 `flowie-ffi`（`aarch64-apple-ios`）。
- 兜底：`cargo tree -p flowie-doc -e normal` 不得出现 `gpui`。

## 4. iOS 界面与交互

### 4.1 大纲页密度

- **控件**：`UICollectionView` plain 列表（`UICollectionLayoutListConfiguration(.plain)`）+ diffable data source + 每行一个 `UITextView` 子类（不用 SwiftUI `List`；整页单 TextKit 2 留作 v2 研究）。设置、搜索结果、星标、最近删除继续用 `List`。
- **几何（默认 Large 字号）**：无卡片/分隔线，边距左 12pt / 右 16pt；17pt 字、22pt 行高、上下各 3pt（行距 28pt）；20pt 槽位内 6pt 实心圆点，折叠且有子项时加 16pt 环（不用 chevron）；续行对齐正文左侧；已完成删除线 + 45% 不透明度；备注 1 行 13pt 次要色预览；非编辑行长链接中间截断到约 28 字符。regular 宽度（iPad 全屏、较宽的分屏与台前调度窗口）默认更紧凑：上下各 2pt（行距 26pt）、每级缩进 14pt，字号仍跟随 Dynamic Type；不是设置项（§2.2）。
- **深层缩进**：每级 16pt 随 Dynamic Type 缩放（上限 22pt）；正文至少保留 55% 屏宽，超限停止缩进并用槽位深度数字 + 0.33pt 引导线标示层级（编辑行祖先线 10% → 30%）；打字绝不自动缩放。
- **新建**：点最后一行下方空白处新建行，无「New bullet」输入框。

### 4.2 输入与局部刷新

- `shouldChangeTextIn` 在 `markedTextRange == nil` 时拦截 `"\n"` 发 `Enter`；重写 `deleteBackward` 发 `BackspaceAtStart`。
- 焦点迁移先让新 cell `becomeFirstResponder` 再让旧 cell 放弃；打字仅 `reconfigureItems` 该行（FFI 返回 `EditOutcome` + `rows(ids)` 按需取行），结构变化才换 id 快照；焦点行滚出屏幕即 `end_edit`。
- 关闭智能引号/破折号；键盘交互收起 `.interactive`，配合键盘通知处理内边距（避开 TabView 下 `keyboardLayoutGuide` 异常）。

### 4.3 外壳、标题和启动

- **标签页**：`TabView` 放今天 / Home / 星标 + `Tab(role: .search)`，`tabBarMinimizeBehavior(.onScrollDown)`、`.sidebarAdaptable`。
- **标题**：顶层页用大标题；缩放页用小标题 + `navigationSubtitle` 面包屑（中间截断），长按返回列出完整路径。
- **启动规则**：1 小时内恢复上次标签、页面与滚动位置；跨天或离开超过 1 小时打开今天日记，不弹键盘、不自动建空行。
- **新用户引导**：空 Home 显示一行灰色「点圆点进入」，首次进入后消失；已开 iCloud 空库顶部显示「正在从 iCloud 同步你的大纲…」。

### 4.4 工具栏、手势、设置与无障碍

- **键盘工具栏**（44pt 高，8 格各 44pt）：反缩进、缩进、上移、下移、完成、Aa、撤销（长按重做）、收起键盘。8 格是最窄 iPhone 的上限，Aa 占了原「移动到…」的格（2026-11-28）：移动到…在圆点菜单、VoiceOver 操作和 ⇧⌘M 里都有，而格式化只在键盘上才用得到；不做横向滚动，藏在屏外的按钮没人发现。
- **Aa 格式菜单**：`UIMenu`（iPhone 是工具栏按钮，iPad 是快捷栏 `inputAssistantItem` 里缩进组后的按钮）：粗体、斜体、删除线、行内代码、高亮、链接。写的标记与桌面完全一致，逻辑在 `flowie_core::markup::toggle_wrap` / `insert_link`（桌面 `wrap` / `insert_link` 也改调它们），经 FFI `toggle_format`（UTF-16 偏移）用：有选区则包裹并保持选中，已包裹则去掉；光标处插入一对标记、光标在中间；链接把选区（或 `link`）作标签并选中 `https://`。键位同桌面：⌘B、⌘I（走系统 Format 菜单的 `toggleBoldface:` / `toggleItalics:`，由 `BulletTextView` 接）、⌘E、⇧⌘Y、⌘K；删除线桌面无键。阅读模式下隐藏。
- **页面底部反链**：最后一行下方、行列表之外的只读区（`BacklinksView`），同桌面页脚：「N 处链接到这里」列出文字里有 `flowie:<本页>` 链接的条目，再「N 处镜像」列出镜像（FFI `backlinks`），各按大纲顺序；条目文字按行的方式渲染，下面是路径。点条目经页面历史打开：链接打开该条目自己的页面，镜像打开它所在的页面（顶层镜像回主页）；iPad 右栏里点会推入新栏。没有反链时隐藏。点行下方空白照旧加行：行与反链之间留 36pt、反链下方留 120pt 都可点，反链本身不加行。
- **导航栏**：右上仅「…」菜单（星标、显示/隐藏已完成、阅读模式、复制链接，非今天加「回到今天」）；阅读模式开启时旁边多一个 `book` 按钮，点它关闭。
- **阅读模式**：全 App、本机偏好（UserDefaults，跨启动保留）。开启时行不获得焦点、不弹键盘，点行下方空白不加行，编辑类按键、撤销与「最近删除」恢复不可用；链接、`flowie:` 链接、点圆点进入、折叠/展开、星标照常；圆点菜单与 VoiceOver 自定义操作只留不编辑的项，备注只读。拦截集中在 `PageModel.edit`（除折叠外的所有页面编辑）与 `BulletTextView.becomeFirstResponder`。速记（快捷操作、控制中心、Action Button 的「在今天的日记里写」）会关闭阅读模式；「添加到今天的日记」不打开页面，直接写入，阅读模式保持。
- **圆点交互**：长按出菜单（折叠/展开、星标、移动到…、备注、复制链接、进入、删除）；双击有子项圆点折叠/展开。
- **滑动**：行内左滑完成、右滑删除已废弃（2026-11-27）。横向滑动只用于后退/前进，见 [Sliding-Panes](Sliding-Panes)。
- **iPad 硬件键盘**：`UIKeyCommand` 接 Tab / ⇧Tab / ⌘Enter 与 Mac 键位并带菜单标题。
- **设置 sheet**（Home 工具栏进入）：iCloud 同步状态、最近删除、外观、关于（自建仅调试版/TestFlight）。
- **无障碍**：每行合并为单元素，带层级/子项数/折叠/完成 value，自定义操作与「同级」「父级」rotor。

### 4.5 设计参考

Workflowy（点圆点进入、折叠环、移动到选择器）、幕布（中文高密度安静界面）、Things 3（克制排版与备注预览）、Drafts（速记优先）、Apple 提醒事项/备忘录/邮件；反面教材：Logseq 手机版缩进过宽。

## 5. 系统集成与生命周期

- **App Group 容器**：数据库放 `group.flowie.spokey.cn` 下 `Library/Application Support/Flowie/`（自动从旧 Application Support 原子迁入），预留给未来扩展。
- **速记**：`AddToJournal`（后台主进程写入 `capture::append`）、`WriteInJournal`（打开今天并定位末尾空行，供主屏快捷操作、WidgetKit 控制中心扩展 `JournalControl`、Action Button 使用；扩展不链 Rust、不碰数据库）。
- **分享扩展（iOS 1.1）**：扩展 `Share` 只链 `FlowieInbox`（无 Rust），把文字与网址（不含图片，§2.2）原子写成 App Group 下 `inbox/<UUID>.json`；主 App 启动、回到前台或收到 Darwin 通知时导入到分享当天的日记（网址成为以首行为名的 `[标题](url)`，其余每行一条），存盘后才删文件。首条 id 由分享 UUID 派生，文件在存盘后、删除前遗留也不会重复添加。避免多进程写 SQLite。
- **后台生命周期**：进入后台与变为非活跃前必须先 `end_edit`（含组字与打开的备注）再 `flush`，释放锁防 `0xdead10cc`。
- **App Review**：Rust 静态库与自带 SQLite 无风险；复用 macOS 隐私清单；无 App 内账号不涉 5.1.1(v)；满足 4.2.3 独立离线可用。

## 6. 浏览器

已拆至独立文档：[浏览器端](Web-Client)，待办见 [TODO-web](TODO-web)。

## 7. 实施阶段

| 阶段 | 对应版本 | 内容 |
|---|---|---|
| A | 1.0 | 日记下沉 core；R1 抽出 `Workspace`；deny wrappers；core 拆 feature；wasm CI 检查（已完成） |
| B | 同步 1.1 | `Workspace` 实现 `RecordStore`；`apply_remote` 返回 `ChangeSet`（已完成） |
| C | CloudKit | `flowie-ffi` 骨架 + `FlowieCloudKit` Swift 包（已完成） |
| D | iOS v1 | XCFramework、UIKit 大纲页、外壳、渲染、速记、CloudKit 接入（代码已完成）→ 真机签名、TestFlight 与上架 |
| E | iOS 1.1 | 分享扩展（inbox 文件）；AppEntity/Spotlight/Handoff；只读反链；Aa 格式菜单 |
| F | 以后 | 浏览器收尾；小组件；iPad 专项（多窗口等） |

## 8. 定价与发布

- 在现有 App 记录（`flowie.spokey.cn`）增加 iOS 平台做 **Universal Purchase**，老用户自动获得；不做订阅。（具体定价与地区安排保存在本地私有文件 `_private/iOS-Launch.md`。）
- **发布门槛**：iCloud 在 Mac 与 iPhone 之间跑通、无重复日记页，且带 CloudKit 的 Mac App Store 版已上线后才发布 iOS 版。
- **最低系统版本：iOS 26**（单套设计语言，原生搜索标签、标签栏收起与 `navigationSubtitle`）。

## 9. 未决问题

- iPad 专项适配节奏：v1 只修正确性问题（浮动键盘、工具栏、Tab、撤销），1.1 做双栏滑动页面（[Sliding-Panes](Sliding-Panes)）。
- Android：暂无计划；若做可复用 `flowie-ffi` + Kotlin 原生界面。
