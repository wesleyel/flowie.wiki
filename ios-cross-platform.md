# iOS 版与跨平台：GPUI 原型、移动端交互、多客户端解耦

状态：草案（2026-11-26 重写）。目标：推出 iOS / iPadOS 版 Flowie，交互符合手机直觉（滑动、长按、拖拽、键盘工具栏）；同时重构代码，让一套代码覆盖尽可能多的平台（macOS、iOS、Windows、Linux，以后 Android、浏览器），新功能尽量只写一次。

**当前决定：先用 GPUI 的 iOS 后端做小规模真机原型，用验收清单（§5）决定是否继续走 GPUI。**

## 0. 结论先行

- **跨端路线：Rust 核心 + 一套 GPUI 界面 + 按「设备形态」分的交互层 + 每个平台一层薄外壳。** 这是业界「自绘跨端界面」一类（Flutter / Figma / Zed），对单人项目来说是新功能适配成本最低的方案。
- **保留退路：** 编辑逻辑抽到不依赖界面的 `flowie-session`。哪个平台用 GPUI 不行（比如 iOS 的 VoiceOver 迟迟做不好），只把那一个平台的界面换成原生（Swift/Kotlin 通过 FFI 调核心），其他平台不受影响。
- **iOS 用原生界面并不要求 macOS 也原生**，但那样苹果两端会有两套界面；所以只有原型失败才考虑。
- **拆层两条路线都需要**，可以和原型并行；iOS 正式发布前要先完成「按节点同步」（[per-node-sync.md](per-node-sync.md)；手机版没有同步基本没用；浏览器版更是必须有同步和自建后端）。同步设计已按本条目的分层提前适配，见其中 §9。

## 1. 业界怎么做跨端（调研摘要）

| 做法 | 代表 | 复用 | 代价 |
|---|---|---|---|
| A. 全 Web 技术（Electron + Capacitor） | Obsidian、Logseq、Linear、Slack 桌面、Claude 桌面、ChatGPT Windows | 最高，浏览器版现成 | 手机手感和性能差；对 Flowie 等于用 TypeScript 重写 |
| B. 共享核心 + 每端原生界面 | 1Password、Signal（Rust 核心）、Office（C++）、ChatGPT Mac（SwiftUI）、Notion 手机端 | 只复用逻辑 | 每个功能做 N 遍，靠大团队；Dropbox 曾放弃 C++ 共享核心 |
| C. 自绘跨端界面 | AppFlowy（Rust + Flutter）、Figma（C++/WASM）、Zed（GPUI） | 界面也只写一遍 | 原生手感、无障碍、输入法要自己补；依赖框架成熟度 |
| D. 混合：主体 A/C，关键界面原生 | Notion 的演进（WebView 起步，逐个页面换原生，正迁移到 SwiftUI，编辑器最后） | 介于之间 | 需要清晰边界 |

规律：手机端越来越倾向原生，桌面端多用 Web 套壳；能每端原生的都有专门的平台团队。Flowie 选 C，用 `flowie-session` 预留走 D/B 的余地。

## 2. GPUI 移动端现状（2026-11-26，源码 + GitHub 核实）

**上游进度**
- [zed#60496](https://github.com/zed-industries/zed/pull/60496)（7/11 合入）：GPUI 核心加入触摸 / 移动端接口。
- [zed#64990](https://github.com/zed-industries/zed/pull/64990)（9/30）：Metal 渲染器和调度器由 macOS 与 iOS 共用（`gpui_apple`）。
- [zed#63068](https://github.com/zed-industries/zed/pull/63068)（10/14）：`gpui_ios` 后端合入，自述「初始支持，不追求功能对齐」。之后合入了 iPad 触控板滚动、`on_back_gesture`、屏幕圆角、Universal Links 等；11/21 触控板惯性 PR 因草稿过期被自动关闭。
- 官方没有发布路线图；最接近的是维护者的公开 tracker [gpui-projects/mobile.md](https://github.com/mikayla-maki/gpui-projects/blob/main/projects/mobile.md)（7 月后未更新）：进行中的有「长按与右键统一为次要操作」(#1，决定长按菜单)、「手势竞争机制」(#2)、「iOS 后端后续」(#3：文本交互、前后台与旋转、帧率、CI、真机签名)；之后是 Android (#12)、统一指针事件、Apple Pencil。**VoiceOver 不在路线里。**
- Zed 编辑器本身没有 iOS 计划（[zed#11889](https://github.com/zed-industries/zed/issues/11889) 未回应），社区的 iPad 版 PR 都被关了。
- Android 无官方后端，只有第三方 `gpui-mobile`、Zdroid 等早期项目。

**本机依赖里已经有的**（`gpui-pre-ios 0.3.12`，快照 zed@d2a4fb6）
| 能力 | 说明 |
|---|---|
| 生命周期 / 渲染 | UIApplication + UIScene，Metal，与 macOS 共用 `gpui_apple` |
| 文本输入 | 完整 `UITextInput`：输入法组字（marked text）、选区、caret/selection rects、自动更正 / 大小写 / 拼写 / 联想配置、return key 类型；每个输入框独立会话 |
| 软键盘 | 键盘高度、安全区作为 window insets；点空白收起键盘 |
| 触摸手势 | 原始 `TouchEvent`（多点、压力）；tap（含连击）合成点击；pan 转 ScrollEvent，惯性与 UIScrollView 相同（0.998 衰减），轴向锁定；long press 与 touch drag 可被元素认领；Pinch |
| 返回手势 | 屏幕边缘滑动 → `BackGestureEvent`（进度、提交/取消，按 UINavigationController 规则） |
| 其他 | 纯文本剪贴板、Keychain、open_url、状态栏样式、iPad 触控板滚动 |

**缺失 / 要自己补的**
- **无障碍**：核心有 AccessKit，但 iOS 后端没有接 UIAccessibility → VoiceOver 基本不可用。最大风险。
- **文本交互**：没有 `UITextInteraction` → 没有系统的选择手柄、放大镜、编辑菜单（拷贝/粘贴气泡）。
- **键盘**：回车和硬件键盘快捷键还不作为 key event 投递（回车可能以插入 `"\n"` 文本的形式到达，需要在 Flowie 里转成 Newline 命令）。
- **系统界面**：无原生上下文菜单、拖放、触感反馈、分享面板；文件选择器返回「未实现」。
- **滚动边界**：只有减速，没有回弹。
- **剪贴板**只支持字符串。
- **接入方式**：gpui-kit 在 iOS 上不导出 `application()`，要 `Application::with_platform(gpui_ios::current_platform(false))`，并给 iOS target 加 `gpui-pre-ios` 依赖。
- **上架**：要像 `third_party/gpui-pre-macos` 一样扫一遍私有 API。
- 浏览器：依赖里有 `gpui-pre-web`（WASM 后端），成熟度未评估。

## 3. 目标分层

```
┌──────────────────────────────────────────────────────────────────┐
│ 平台薄外壳（每个平台各写一点）                                      │
│  macOS 菜单栏 · iOS 分享扩展/小组件/快捷指令(Swift) · 文件选择器      │
│  触感、系统上下文菜单等需要时用 objc2 桥接                           │
├──────────────────────────────────────────────────────────────────┤
│ UI（GPUI，一套）                                                    │
│  内容渲染：行、行内富文本、公式、图片          ← 所有端共用          │
│  交互层：指针+键盘 / 触摸+软键盘               ← 只写两套           │
│  布局与导航：桌面 / 平板 / 手机                ← 按设备形态，不按 OS │
├──────────────────────────────────────────────────────────────────┤
│ flowie-session（新，不依赖 GPUI）                                   │
│  Session：当前页 / 缩放路径 / 选择 / 光标                            │
│  Command → Outcome{changes, focus, selection, undo 分组}            │
│  可见行模型 · 行内 span 解析 · 日记 · 剪贴板格式 · i18n · 设置 schema │
│  Agent 工具处理                                                     │
├──────────────────────────────────────────────────────────────────┤
│ flowie-ffi（UniFFI，按需）：iOS 扩展读写数据、退路时给原生界面用      │
├──────────────────────────────────────────────────────────────────┤
│ flowie-sync（按节点同步，见 per-node-sync.md）                       │
│ flowie-core：树 · 存储 · 图片 · 导入导出 · 搜索                      │
│ flowie-math：公式布局                                               │
└──────────────────────────────────────────────────────────────────┘
```

新功能的落点：逻辑写在 `flowie-session`（一次）；渲染写在内容层（一次）；交互最多两版（快捷键和手势发出同一个命令）；操作系统差异只在外壳里。

约定：
- `flowie-session` 不依赖 `gpui`，CI 检查 `cargo tree -p flowie-session` 里没有 gpui。
- 光标 / 选择用「节点 ID + UTF-8 偏移」表示；UTF-16 转换统一放在边界层。
- 变更通知按节点粒度，界面只刷新受影响的行。
- 写入仍走后台 writer，不阻塞主线程。

**现状与拆分**（哪些已能复用，哪些被 GPUI 绑住）
| 模块 | 位置 | 处理 |
|---|---|---|
| 树、存储、导入导出、搜索、history | `flowie-core` | 直接复用；数据目录改由宿主传入（iOS 沙盒 / App Group） |
| 编辑操作（换行、缩进、合并、删除、移动、拖拽落点） | `outline/editing.rs`、`structure.rs`、`blocks.rs`、`clipboard.rs` | 修改逻辑抽到 `flowie-session`，`Outline` 只留焦点、动画、像素 |
| 选择、导航、缩放、页面历史、撤销分组 | `outline/selection.rs`、`navigation.rs`、`documents.rs`、`history.rs` | 状态与逻辑抽出，滚动和像素留在界面 |
| 日记 | `outline/journal.rs` | 抽出 |
| 行内富文本解析 | `text/rich.rs`、`outline/display.rs` | 解析与 span 模型抽出，排版留在界面 |
| 文案、设置结构 | `app/i18n.rs`、`settings/mod.rs` | 抽出（扩展也要用） |
| Agent 工具 | `agent/tools.rs` | 改为调用 `flowie-session`，MCP 不再依赖 UI 线程 |
| 公式 | `flowie-math` | GPUI 路线下直接复用；退路时再拆出平台无关的绘制指令 |

## 4. 移动端交互设计

原则：单手可用、手势可发现、不依赖硬件键盘；接上硬件键盘（iPad）时快捷键与 macOS 一致。下表同时标出 GPUI 下的实现方式。

### 4.1 行上的滑动
| 手势 | 动作 | GPUI 实现 |
|---|---|---|
| 右滑（短） | 缩进 | 行认领 touch drag（水平方向锁定后），跟手位移，过阈值触感反馈（objc2 桥接 `UIImpactFeedbackGenerator`） |
| 左滑（短） | 反缩进 | 同上 |
| 右滑到底 | 完成 / 取消完成 | 同上，颜色和图标提示 |
| 左滑到底 | 删除（进回收站） | 底部 toast 提供撤销 |
| 左滑停住 | 露出星标、备注、移动到… | 自绘按钮 |

屏幕左边缘约 20pt 留给 `BackGestureEvent`；行内滑动从内部开始才触发。

### 4.2 点按、长按、拖拽
- 点文字：编辑，光标落在点击处。点圆点：缩放进入；折叠控件点按区域 ≥ 44×44pt。
- 长按：自绘上下文菜单（内容与桌面右键菜单一致；上游 #1 完成后接到「次要操作」）。
- 长按后拖动：重排，左右移动改层级，复用 `structure.rs` 的落点计算；拖到面包屑移到上级。
- 多选：长按菜单「选择」进入，底部工具栏批量操作。

### 4.3 导航
- 面包屑横向滚动；左边缘右滑返回上一页（与缩放路径打通）。
- 下拉出现搜索；底部 Tab（Home、今天、星标、搜索），iPad 用侧栏。
- 捏合收起 / 展开层级：实验项。

### 4.4 编辑与键盘
- 键盘上方工具栏（GPUI 自绘，贴在键盘 inset 上方）：缩进、反缩进、上移、下移、完成、备注、链接、公式、撤销/重做；可横向滚动。
- 回车新建同级，空行回车反缩进；行首退格合并，空行退格删除（与桌面一致）。
- 输入法组字期间不触发任何结构操作，要有测试。
- 选择手柄 / 放大镜 / 编辑气泡：上游缺 `UITextInteraction`，先自绘最小版本（双击选词、拖动手柄），或等上游。
- 撤销：接系统三指手势 / 摇一摇（需桥接 `UndoManager`）。

### 4.5 系统集成（Swift 写，走 App Group + `flowie-ffi`）
分享扩展（文本/链接/图片进今天的日记）、小组件、App Intents / 快捷指令、Spotlight。iPad：多窗口、指针悬停、硬件键盘。无障碍：动态字体、深色模式；VoiceOver 视原型结论决定自建 AccessKit→UIAccessibility 桥还是等上游。

## 5. 第一步：GPUI iOS 小规模原型

**范围**：独立的 example / 小 crate，依赖 `flowie-core` 和当前 gpui-kit，不改桌面端。读一份真实的大纲数据库（复制到模拟器 / 真机沙盒），实现：只读滚动 + 缩放进入 + 单行编辑 + 行内左右滑动缩进 + 长按自绘菜单 + 键盘工具栏。

**搭建**
- target：`aarch64-apple-ios`、`aarch64-apple-ios-sim`；参考 `gpui-pre-ios` 的 `examples/ios.rs` 和上游 `script/ios-example`。
- 启动：`Application::with_platform(gpui_ios::current_platform(false))`。
- 打包与签名：先模拟器，再用 xcodegen（或最小 Xcode 工程包 staticlib）上真机 TestFlight 内部测试。

**验收清单**（真机，iPhone + iPad）
1. 滚动：5000 行大纲在 120Hz 下流畅，惯性手感接近系统；没有回弹是否可以接受。
2. 输入法：中文拼音、日文组字、自动更正、听写、文本替换都正常；组字期间不误触结构操作。
3. 回车 / 退格：能可靠转成 Newline / 合并 / 删除命令。
4. 手势冲突：行内滑动、纵向滚动、边缘返回三者不打架（阈值、方向锁定）。
5. 长按与拖拽：长按菜单、长按拖动重排的手感。
6. 键盘 inset 与工具栏：键盘弹出 / 收起 / 旋转时布局正确。
7. 硬件键盘（iPad）：快捷键是否可用，缺什么。
8. 文本选择：没有系统手柄时，自绘方案是否够用。
9. VoiceOver：确认现状，估算自建桥接的工作量。
10. 上架风险：私有 API 扫描、包体大小、冷启动时间、内存。

**决策门**：1–6 达标 → 继续 GPUI 路线（§6）；1–4 有根本性问题 → iOS 界面改走原生（B），`flowie-session` 照做，macOS 保持 GPUI。7–10 的缺口记成上游跟进或自补任务。

## 6. 实施阶段

**阶段 0：原型**（§5，与阶段 A 并行）

**阶段 A：拆层（桌面端行为不变，每步独立 commit）**
1. 建 `flowie-session`，先搬纯逻辑：journal、i18n、设置 schema、行内 span 解析。其中日记逻辑由 同步计划的 P0.1 搬进 `flowie-core`（分享扩展也要用），这里不再重复。
2. 定义 `Command` / `Outcome`，搬 `editing.rs`、`structure.rs`、`blocks.rs` 的修改逻辑。前提：同步计划的 P0.6 已把 `Change` 改成按字段补丁，`Outcome` 和同步的 `ChangeSet` 用同一种变更描述。
3. 撤销分组、选择、导航状态搬过去。
4. `agent/tools.rs` 改为调用 `flowie-session`。
5. 给 `flowie-session` 补单元测试，覆盖现在只能手动测的编辑行为。

**阶段 B：界面按设备形态拆分**
1. 交互层抽象：指针+键盘 / 触摸+软键盘两套，发出同一组命令。
2. 布局层：桌面 / 平板 / 手机三种导航结构（侧栏、Tab、面包屑）。
3. macOS 构建保持不变；iOS target 进 CI（`cargo check --target aarch64-apple-ios`）。

**阶段 C：iOS 编辑与手势完整实现**
§4 的滑动、长按、拖拽、键盘工具栏、文本选择、撤销；TestFlight 内部测试迭代手感。

**阶段 D：同步、扩展与发布**
1. 接入 `flowie-sync`（CloudKit），macOS 与 iOS 互通。依赖 同步计划的 P0–P4；扩展只写库和 outbox，推送拉取只在主 App 里做（同步计划 §6）。
2. `flowie-ffi` + Swift 扩展：分享扩展、小组件、App Intents。
3. iPad：侧栏、多窗口、硬件键盘。
4. 无障碍（VoiceOver 方案）、App Store 元数据与隐私说明。

**以后**：Windows / Linux（GPUI 已支持，主要是外壳和打包）；浏览器（评估 `gpui-pre-web`，依赖同步自建后端与 OPFS 本地存储）；Android（等上游 #12 或评估第三方后端）。

## 7. 未决问题
- iOS 是否与 macOS 合并为 Universal Purchase。
- iOS 端是否需要 Agent/MCP，还是只提供快捷指令。
- 最低系统版本（倾向 iOS 17）。
- 跟随上游的方式：继续用 gpui-kit 的 gpui-pre 快照，还是在需要时打自己的补丁（像 `third_party/gpui-pre-macos` 一样）。
