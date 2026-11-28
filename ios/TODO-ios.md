# iOS 原生版与跨平台 TODO

## 进行中 · Now

- [x] Apple 开发者后台配置 App Group 与扩展 App ID @high #ios-v1 #manual
  1. 注册 App Group `group.flowie.spokey.cn` 并加到 App ID `flowie.spokey.cn`。
  2. 为控制中心 WidgetKit 扩展注册 App ID `flowie.spokey.cn.JournalControl`。
  3. 为分享扩展注册 App ID `flowie.spokey.cn.Share`，并把 App Group `group.flowie.spokey.cn` 加到它上面（`8923852`；扩展靠它写 inbox）。2026-11-28 已注册并加上 App Group。
  `Project.swift` 已配置自动签名（`533212c`），Mac 开发包已支持 `scripts/package-appstore.sh --dev` 自动复用 Xcode profile（`3c8f02e`），后台注册完成后即可真机联调。
- [ ] iOS 真机实测、TestFlight 与 App Store 上架 @high #ios-v1 #manual
  App 图标、自动签名、生产 entitlements 与 `scripts/package-ios.sh` 打包脚本已完成（`533212c`、`1af95a1`），本地已备中英文商店文案与截图草稿（`appstore/fastlane/ios/`）。
  2026-11-28 已传 TestFlight：iOS 1.1.0 (276，`a77ac15`) 与 (278，`2b454f8`)，均 VALID、Internal 组可装（看到全部构建），出口合规已免（`ITSAppUsesNonExemptEncryption=false`），2027-02-25 过期。同日 Mac 1.1.0 (279，`cf37347`，带 iCloud Production) 也进了 Mac TestFlight，可以在 Production 环境测 Mac↔iPhone/iPad。
  剩余：用 TestFlight 版真机实测（Production iCloud：iPhone↔iPad、Mac↔iPhone，见 [TODO-sync](TODO-sync)；TestFlight 版设置里要显示自建同步）、核对并提交商店元数据与截图、满足 [iOS §8](iOS-Cross-Platform) 门槛（带 CloudKit 的 Mac App Store 版已上线）后正式上架。外部测试另需填 Test Information（Beta 描述、反馈邮箱、隐私政策 URL、审核联系人）并过 Beta App Review，目前全空，只做内部测试可不填。
  定价与地区安排见本地私有笔记 `_private/iOS-Launch.md`（不公开推送）。
  分享扩展（`8923852`）待真机实测：从 Safari、备忘录分享网页与文字，App 在前台（iPad 分屏）时即时导入、在后台时回到前台导入。

## 待办 · Next

- [x] iPad 实测问题与键盘正确性修复（送审前必修，约 4 天） @high #ios-v1
  2026-11-27 iPad 浮动键盘实测加三方讨论定下。
  - [x] 点空白新建行后页面跳到顶：`keyboardMoved`（OutlinePage.swift:235）把浮动键盘也算成遮挡，`contentInset.bottom` 接近整屏；改为键盘贴着窗口底边才算遮挡，坐标改用 `screen.coordinateSpace`（Stage Manager 下才不会错）；`place()` 在行已完全可见时不滚动 @high #ios-v1
  - [x] iPad 键盘工具栏：浮动键盘时 `inputAccessoryView` 被系统钉在屏幕底部；iPad 改用 `inputAssistantItem` 左右按钮组，浮动键盘时命令走菜单和快捷键，iPhone 不变 @high #ios-v1
  - [x] 补 `UIKeyCommand`（Tab / ⇧Tab / ⌘Enter / ⌘[ ⌘] 等，带 `discoverabilityTitle`）并过滤 `\t`：`shouldChangeTextIn`（:712）只拦 `\n`，硬件键盘 Tab 会把 `\t` 写进正文并同步出去 @high #ios-v1
  - [x] 接管 `undoManager`：现在 ⌘Z、摇一摇、三指左滑撤销走的是 UITextView 自己的文本撤销，和 Rust 撤销栈脱节；改为代理到 `page.undo()` / `redo()` @high #ios-v1
  - [x] 每行 textView 设 `scrollsToTop = false`，恢复点状态栏回到顶部 @medium #ios-v1
  - [x] 核实 v1 收到不认识的 CloudKit 记录类型（以后的 `Blob`）时，修改和**删除**都会被忽略，而不是被当成删节点（CloudSync.swift:196、CloudRecordCodec.swift:52） @high #ios-v1 #cloudkit
  - [x] 图片占位文案写明「图片尚未通过 iCloud 同步」，商店描述同步调整 @medium #ios-v1
- [x] iOS 1.0.1 体验补强（目标 2027-01-15） @medium #ios-v1.0.1
  - [x] 「…」菜单加全部折叠 / 展开到第 1 层 / 第 2 层 / 全部展开：FFI 暴露 core 已有的 `Tree::expand_to_level`（tree/ops.rs:354）；回到顶部靠点状态栏和 ⌘↑，不加按钮；不做空白处长按菜单（难发现，会和行菜单抢手势） @medium #ios-v1.0.1
  - [x] 圆点长按菜单加预览（`previewProvider` 显示子项），点预览即进入 @low #ios-v1.0.1
  - [x] 指针悬停：圆点 `UIPointerInteraction`，右键直接出行菜单 @low #ios-v1.0.1
- [x] iOS 1.0.2 阅读体验（目标 2027-01-29） @low #ios-v1.0.2
  - [x] iPad regular 宽度使用更紧凑的默认行距：不加紧凑/常规开关，§2.2 仍有效 @low #ios-v1.0.2
  - [x] 只读模式：先确认修好点空白跳动后还需不需要；要做的话，单拦 `onTextTap` 不够，`place()`、Tab、无障碍都还能让行获得焦点 @low #ios-v1.0.2
- [x] 折叠改成工具栏里的三态切换按钮 @medium #ios-v1.0.1
  2026-11-28 开发者决定：折叠命令不再放「…」菜单，也不再是四项（`e68ab8a` 的全部折叠 / 显示 2 层 / 显示 3 层 / 全部展开），改为三态：**全部折叠 → 展开两级 → 全部展开**，做成一个在导航栏工具栏里、与「…」并列的切换按钮，点一下切到下一态，图标显示当前状态（三个可区分的 SF Symbols，带无障碍值）。当前状态：页面刚执行过某一态就显示那一态；用户手动折叠或展开过某行后显示中性图标，下一次点击从「全部折叠」开始。快捷键保留 ⌃1 全部折叠、⌃2 展开两级、⌃0 全部展开，去掉 ⌃3。阅读模式下照常可用（折叠不算编辑）。
- [x] Home「点圆点进入」提示只给真正的新用户 @low #ios-v1
  2026-11-28 iPhone 真机反馈：全新安装、从 iCloud 同步来大纲后，提示一直显示在行下面，打字时也在（规则是 `LaunchMemory.zoomedOnce` 之前一直显示，OutlinePage.swift `updateHint`）。开发者决定：只在本机新建、没有同步的大纲上显示；大纲来自 iCloud 或自建服务器、本机编辑过任何内容、或点圆点进入过一次，都立即并永久隐藏。
- [ ] iPad 浮动小键盘也显示键盘工具栏 @low #ios-v1.0.2 #needs-device
  2026-11-28 真机反馈：浮动键盘下缩进、移动、完成、格式等按钮全都没有。开发者决定：**先记录、低优先级，不随 v1**；做完必须在 iPad 真机上测试（浮动键盘拖动、贴边、切回全尺寸键盘、接硬件键盘、Stage Manager 窗口）后才能勾选。方案：用 `keyboardLayoutGuide.followsUndockedKeyboard = true` 把一条紧凑工具栏（约 8 格、和 iPhone 栏同一套按钮）贴在浮动键盘上沿，随键盘拖动；全尺寸键盘和硬件键盘仍用系统快捷栏（`inputAssistantItem`），不重复显示。注意：工具栏会多遮挡约 44pt 正文，`keyboardMoved` 的遮挡计算要把它算进去（浮动时页面仍不推高）。
- [x] iOS v1 体验细节收尾与真机专项排查 @medium #ios-v1
  汇总 Step 1–6 模拟器验收留下的已知限制与待补项，按优先级逐项确认是否随 v1 或 v1.0.x 补齐：
  - [x] 删除后底部撤销 toast（行内左滑完成、右滑删除已废弃，2026-11-27） @low #ios-v1.0.1
  - [x] 硬件键盘模式下工具栏压在 Home 指示条上的布局修复 @medium #ios-v1
  - [x] 真机排查中文系统下 App Intent 对话框（「要记些什么？」等）仍显示英文的问题，并实测 Siri / 快捷指令 / Action Button / 锁屏控件 @medium #ios-v1
    2026-11-28 真机：快捷指令里 App Intent 对话框和「打开页面」选择器已是中文；Siri、Action Button、锁屏控件实测都没问题。
  - [x] 真机实测中文拼音输入法组字、双击折叠、长按返回路径列表 @medium #ios-v1
    2026-11-28 iPad 真机：双击折叠、圆点长按菜单与预览正常；拼音组字与候选显示正常（截图）。2026-11-28 iPad 真机：拼音组字时按回车只上屏、不拆行；长按返回列出完整路径正常。只剩 iPhone 实测。
  - [x] 补齐 VoiceOver 自定义操作（缩进/折叠/删除等）与「同级」「父级」rotor @low #ios-v1
  - [x] 实测 2 万行大纲在 Swift 侧转为 `RowView` 的开销，评估是否需要按需取行 @low #ios-v1
    2026-11-28 实测（iPhone 17 模拟器，2000 个顶层 × 9 个子项 = 20 000 行，Home；Release，ms）：
    - Rust `page()` 本身仅 4–5（Mac `page_timing`）；瓶颈在 UniFFI 逐字段把 `Vec<RowView>` 读成 Swift：`page()` 45–80（Debug 约 95）。
    - 修复前：打开时 FFI 取行 50–77，`read()` 8，快照 16，首次布局 `remeasure` 对全部 2 万行 `reconfigureItems` 386（200 行时 235，多出约 150）；缩进 115–128（重读页面 71–77 + 视图 read 7 + 差异 7 + 动画快照 17–28）；单次按键 11–36（reconfigure 3–12，`dataSource.snapshot()` 复制 2 万项）；全部折叠 210–255，全部展开 320–330。
    - 修复（main 35dd8f5）：新增 `Outline::page_packed`，整页打包为一个字节缓冲区，Swift 端 `Outline.pageRows(root:)` 解码（`PageRows.swift`），取行降到 12–37（Debug 约 57）；首次布局前无可见 cell 时 `remeasure` 不再重配全部行（0.03）。之后：缩进 75–80，打开中与行数相关部分约 15+8+14；按键不变。
    - 结论：暂不做按 id 按需取行；打包读取已使打开和结构编辑低于 100 ms。
    - 仍超 100 ms：全部折叠/展开 190–310，其中 Rust `expand_to_level` 自身约 125（Mac 内存库 85，2000 次 set_collapsed + commit，桌面同样受影响），动画快照 reconfigure 1997 行 80–135（改为大差异不动画只省 30–60，未采用）。若需优化，先看 flowie-doc 的 commit/tracked。
  - [x] iPad 侧栏与硬件键盘专项实测 @low #ios-v1
    2026-11-27 ios:4–8、ios:20 已在模拟器验证（XCUITest 发 Tab/⇧Tab/⌘Z/⇧⌘Z/⇧⌘↑/⌘↩，硬件键盘模式用私有开关模拟）；浮动键盘下不留白、Stage Manager 坐标、真机硬件键盘下快捷栏与 ⌘ 菜单仍待真机实测。键位按桌面：⌘↑/⌘↓ 折叠/展开、⇧⌘↑/↓ 移动、⇧⌘M 移动到、⌘] 进入、⇧⌘⌫ 删除（未加 ⌘.）。
    2026-11-28 iPad 真机：全尺寸键盘和硬件键盘下快捷栏（含「格式」菜单）正常；**浮动小键盘下没有任何工具栏**（ios:5 的设计是浮动时只走菜单和快捷键），开发者希望浮动键盘也有工具栏，另立任务。
- [x] 折叠切换按钮仅在页面层级超过 2 层时包含「全部展开」，否则只在「全部折叠 ↔ 展开一级」二态切换 @medium #ios-1.1
  2026-11-28 真机反馈（截图左栏只有 2 层子项时，第 2 次点展开一级已完全展开，第 3 次点「全部展开」画面无变化）。
  定位：`OutlineStore.swift:761-772`（`FoldLevel.after` 固定三态循环 `.collapseAll → .two → .expandAll`）、`Shell.swift:1003-1007, 1076-1089`（`FoldButton`）、`crates/flowie-core/src/tree/ops.rs:354-364`（`Tree::expand_to_level`：`levels=1` 折叠顶层、`levels=2` 展开第一层子项并折叠孙项、`usize::MAX` 全部展开）。
  注意：不能只看当前 `page.rows` 的 `depth`（处于「全部折叠」时 `page.rows` 只有 `depth == 0` 行，`flatten.rs:78` 已跳过折叠子树），需由 Rust/FFI 按当前页 `root` 与 `hide_completed`（及镜像展开规则，忽略 `collapsed`）判断可见子树深度是否 > 2（即是否存在有可见子项的第 2 层节点）；仅当 > 2 层时才纳入 `.expandAll`，否则二态切换。
- [x] 右上角工具栏支持自定义配置（默认仅显示展开/折叠），其余功能收入「…」二级菜单，并统一优化图标语义 @medium #ios-1.1
  2026-11-28 方案调整并确认图标：
  1. 工具栏自定义卡片：点击右上角「…」菜单中的「配置工具栏…」弹出 sheet 卡片，通过 `Toggle` 让用户选择哪些操作常驻在右上角工具栏（本机偏好 `UserDefaults` 持久化）。
  2. 默认精简：除「…」外，右上角默认只额外显示**「展开/折叠」**（`FoldButton`）这一个按钮。
  3. 二级菜单收纳：未固定到右上角的功能收入「…」（`PageMenu`），通过二级菜单（「折叠层级」「显示与布局」）分组组织。
  4. 已定稿图标方案：
     - 返回上一级：`arrow.turn.left.up`
     - 整页展开/折叠：中性态 `arrow.down.and.line.horizontal.and.arrow.up`、全部折叠 `list.bullet`、展开一级 `list.bullet.indent`、展开全部 `arrow.up.and.line.horizontal.and.arrow.down`
     - 配置工具栏：`slider.horizontal.3`
     - 阅读模式：`eyeglasses`
     - 已完成显隐：`checklist`（隐藏时可配合 `eye.slash` / 状态提示）
     - 日记前一天 / 后一天：`calendar.day.timeline.left` / `calendar.day.timeline.right`
- [x] 「返回上一级」改为在当前栏原地切换，不新开页面 @high #ios-1.1
  2026-11-28 真机反馈与确认。
  定位：`Shell.swift:994-1002`（`c389ed9` 新增的 `Up a Level` 按钮）调了 `open(info.path.last.map { .bullet($0.id) } ?? .home, opener: info.id)`，走 `nav.open(..., from: slot.position)`（`PageHistory.swift:141-156`）：在右栏点会压入新历史项把当前子页挤到左栏（若左栏本就是父页则变成 `[父, 子, 父]`）；在左栏点更会截断并冲掉右栏正在编辑的页面。此外直接包 `.bullet($0.id)` 未经 `store.pageRef(bullet:)`（`OutlineStore.swift:217`），父节点若是日记页会当普通条目打开。
  已确认范围：`Up a Level` 按钮、快捷键 `⌘[`（`Navigation.zoomOut`，`Shell.swift:190`）以及点击顶部标题弹出的面包屑路径菜单（`Breadcrumbs`，`Shell.swift:1038`）**全部改为当前栏原地切换** `nav.replace(at: slot.position, ...)`（`Shell.swift:136-142`、`PageHistory.swift:184-191`），保留另一栏与其余历史不动，支持传入 `reveal` 在父页高亮刚退出的行，并统一经 `store.pageRef(bullet:)` 识别日记页。

## 长期 · Later

- [ ] iPad 双栏滑动页面（目标 iOS 1.1，2027-02-26） @medium #ios-1.1
  两栏 Matuschak 式页面（只在 iPad 横屏显示两栏，其余单栏），配一份浏览器式历史，横滑后退/前进，侧栏抽屉在历史最底层。设计见 [Sliding-Panes](Sliding-Panes)。
  - [x] `PageHistory` 模型（不依赖 UI），⌥⌘← / ⌥⌘→，导航栏前进后退按钮，长按列出历史；iPhone 与 iPad 共用 @medium #ios-1.1
  - [x] 页面容器：只有 iPad 横屏显示双栏，其他情况单栏但照样能前进后退，转屏时历史不变；左栏高亮来源行，横屏可以切换成单栏，侧栏放今天 / Home / 星标 / 已存搜索 @medium #ios-1.1
  - [x] 跟手横滑、左边缘拉侧栏、触控板两指滑动、VoiceOver `accessibilityScroll` @medium #ios-1.1
  - [ ] 按窗口保存与恢复历史，真机实测 @medium #ios-1.1
    2026-11-28：按窗口保存与恢复已完成（LaunchMemory 按 @SceneStorage 窗口 id 存 PageHistory，含滚动位置、光标、是否单栏；新窗口取最后离开的那个；截图脚本的 -launch.tab/-launch.path 参数仍优先）。模拟器上用临时 UI 测试验证过：横屏双栏、竖屏单栏、iPhone 标签页、横滑前进后退与回弹、⌥⌘←/→、⌘[、⌃⌘←/→、⌘\、杀进程后一小时内恢复历史与滚动。仍需真机人工确认：横滑手感（跟手、半栏提交、橡皮筋、触感）、选区/拼音组字时不抢手势、触控板两指横滑、VoiceOver 三指横扫、Stage Manager 拖窗口在宽/窄、横/竖之间切换时历史不丢、浮动键盘与硬件键盘下焦点切换。另：屏外的相邻页只在移动时才建出来（静止时移除，避免 VoiceOver 读到屏外导航栏），首次拖动可能有一帧卡顿，需真机看。日记的前一天/后一天按钮与后退/前进按钮图标相近，需人看要不要换。
  - [x] iPad 单页占满宽度、打开第二页时动画收窄 @medium #ios-1.1
    2026-11-28 真机反馈：只有一个页面时页面占满整个屏幕、内容正常靠左，不再居中限宽；横屏双栏下打开第二页时，原页面以动画收窄成左栏、新页进右栏；后退到只剩一页时动画展开回全宽。见 [Sliding-Panes](Sliding-Panes) §1。
    2026-11-28 完成（2b454f8）：单页占满宽度、内容靠左；横屏打开第二页时以同一 .snappy 动画收窄成左栏，后退或滑回时展开；跟手滑动按进度插值（PaneLayout，ui-check 有单测）。模拟器 iPad Pro 13 横屏验证：换行重排、左栏光标在展开后保留。待真机确认手感；模拟器里前进再后退后 Home 的滚动位置回到了顶部，未查清是否本次引入。
  - [x] 修复双栏下点击前进/后退按钮时新栏宽度动画导致文字反复重排卡顿 @high #ios-1.1
    2026-11-28 真机反馈：分双栏时点击左上 `<` / `>` 按钮，新滑入的一栏宽度不断变化，导致文字排版反复换行卡顿；用手指横滑则不会。
    根因定位：
    1. 按钮与手势的挂载时机差异（主因）：`PagesView`（`Shell.swift:577`）静止时 `nav.moving == false`，屏外相邻页不在视图树中。手指横滑时 `dragged()`（`Shell.swift:643-648`）在**无动画**事务下先设 `nav.moving = true`，相邻栏 `PaneContent`（`NavigationStack` → `OutlinePage`）直接以目标半屏宽 `W/2` 完成首次布局，后续拖动与松手 `.snappy` 动画只改 `.offset(x:)`，宽度恒定不重排。而点击 `<` / `>`（`nav.back()` / `forward()`，`Shell.swift:156-174`，以及 `go(to:)` / `open()`）在 `withAnimation(.snappy)` **动画事务内部**同时把 `nav.moving` 置 `true` 并改 `history.index`，新插入的 `UIViewControllerRepresentable`（`UINavigationController` + `OutlinePageController`）首次从初始 `0`（或默认 `390pt`）设到 `place.width`（`W/2`）的 frame 变化被并入 `.snappy` 动画逐帧插值。
    2. 逐帧重排放大开销：`OutlinePageController` 每帧宽度变化都会触发 `UICollectionViewCompositionalLayout` 对可见 `RowCell` 调 `preferredLayoutAttributesFitting` → `UITextView.sizeThatFits`（`OutlinePage.swift:1951-2003`）重新折行；且宽度每跨约 31pt 改变 `RowMetrics.maxIndent`（`OutlinePage.swift:102-103`）时，`viewWillLayoutSubviews`（`OutlinePage.swift:459-480`）调 `remeasure()` 对**整页全部 item** 执行 `reconfigureItems` + `dataSource.apply`。
    3. 另：`index` 在 `0 ↔ 1`（单页全宽 `W` ↔ 双栏半宽 `W/2`，`PageHistory.swift:256-272`）动画切换时，`entries[0]` 的 `.frame(width: place.width)` 也会逐帧插值触发上述重排。
  - [x] 双指扩张手势允许将当前页展开占满整个窗口 @medium #ios-1.1
    2026-11-28 真机需求与确认。
    定位：`Navigation` 已有单栏开关 `@Published var singlePane = false` 与 `twoPanes`（`Shell.swift:51, 67`，并随 `LaunchMemory.Place` 按窗口持久化，`Shell.swift:300`），目前仅能从右上「…」菜单的「双栏」开关切换（`Shell.swift:1119-1124`）。手势层 `PageSwipe` 限定 `maximumNumberOfTouches = 1`（`PageSwipe.swift:19`），`UICollectionView` 与 `BulletTextView` 均未占用缩放手势，加 `UIPinchGestureRecognizer`（兼容触控板双指张开/捏合）无手势冲突。
    已确认交互：① 在左栏（`H[i-1]`）双指扩张时，先将历史游标切到左栏再设 `singlePane = true`（确保手指所在页展开占满整窗），在右栏扩张则展开右栏（`H[i]`）；② 单栏状态下（满足双栏宽度且历史 > 1 页）支持**双指捏合**对称恢复双栏（`singlePane = false`）；③ 宽度 `W/2 ↔ W` 过渡与 `ios:38` 的宽度重排优化一并处理。
- [x] iPad 1.2：两栏间拖动圆点移动节点、在新窗口打开（`UIScene`） @low #ios-1.2
  已完成（10a0fb5 拖动移动、eb3cf46 新窗口）：圆点拖动走 flowie_doc::drop（与桌面共用），整棵子树一次撤销，拒绝放进自己的后代；长按菜单改用 collection view 的菜单以便菜单与拖动衔接；可接收其他 app 拖来的文本/链接（每条一步撤销）。模拟器 UI 测试验证了跨栏拖动、位置与层级、撤销和新窗口。真机拖动手感、拖到屏幕边缘开窗、台前调度多窗口需真机确认。
- [x] iOS 1.1 增强功能 @low #ios-1.1
  分享扩展（写 inbox 文件由主 App 导入，上线后约 4 周）。
  Mac 端接 iOS 的 Handoff（活动类型 flowie.spokey.cn.page）需要：Info.plist 声明 NSUserActivityTypes 同一类型、AppDelegate 实现 application(_:continue:restorationHandler:)（GPUI 没有这个回调，要在 flowie-app 的 macOS 平台层加 objc 钩子），读 userInfo 的 id（或 targetContentIdentifier `flowie:<id>`）后打开该页；Mac 发出活动则要在切换页面时 becomeCurrent。暂不做。
  iOS 状态恢复仍由 LaunchMemory 负责（整条历史、滚动与光标，离开一小时后回到今天），Handoff 活动不另作恢复，免得覆盖这条规则。
  分享扩展已完成（`8923852`）：扩展只写 App Group 下 `inbox/<UUID>.json`（临时文件再 rename），主 App 启动、回到前台或收到 Darwin 通知时导入到分享当天的日记，存盘后才删文件；首条的 id 由分享 UUID 派生（UUIDv5），重复导入不会重复添加。仅文字与网址，不含图片。剩余后台注册与真机实测见 ios:1、ios:2。

## 已完成 · Done

- [x] M3 地基：UniFFI、FlowieKit、XCFramework 与模拟器首跑（2026-11-27） #ios-v1
  `flowie-ffi`（`0bd0696`）+ `scripts/ffi-swift-smoke.sh`；`apple/FlowieCloudKit` 初始包（`629dffe`）；合并为 `apple/FlowieKit` 并新增可编 macOS 的 `FlowieUI` 与 `ui-check`（`6842794`）；缩进/反缩进与边打边存（`1fc33af`）；`scripts/build-ios-ffi.sh` 产出 `FlowieFFI.xcframework`（`4552dbb`）；Tuist 工程 `apple/FlowieApp`（`3d89a82`）。iOS 27.2 模拟器实测增删改缩进撤销及 `kill -9` 持久化通过。
- [x] M3 iOS v1 产品范围与高密度界面定稿（2026-11-27） #ios-v1
  重度用户、信息密度、iOS 平台、技术可行性、市场五角色两轮讨论拍板，推翻早期 SwiftUI List 原型，确定 UIKit 高密度大纲页、四标签、最低 iOS 26 与发布门槛（见 [iOS §2、§4、§8](iOS-Cross-Platform)）。
- [x] M3 Step 1：按键语义下沉、iOS 回车/退格与坏库保护（2026-11-27） #ios-v1
  回车拆行与行首退格合并下沉至 `flowie-doc::keys` 并切换桌面调用（`5d3d7e4`，500 组树与光标对照一致）；FFI 与 `OutlineStore` 接入并关闭智能引号/破折号、保护拼音组字（`9efaa2e`）；坏库/过新库改显中英文错误页而不删改原库（`547d5f1`）。模拟器实测全部通过（含 format 99 原库字节一致保护）。
- [x] M3 Step 2：UTF-16 换算与 FFI 返回 `EditOutcome`（2026-11-27） #ios-v1
  `flowie-doc::utf16`（`3134652`，桌面同步切换）与 `Workspace::tracked` / `EditOutcome` + `rows(ids)`（`d7dc174`）；打字仅替换单行，结构变化才重读整页，撤销还原光标。2 万行 release 基准：`page()` ~5 ms、`set_text + rows()` ~60 µs。模拟器与 `ui-check` 通过（已知限制：`page()` 暂不登记镜像虚拟 ID）。
- [x] M3 Step 3：UIKit 高密度大纲页、键盘工具栏与 App Group 迁库（2026-11-27） #ios-v1
  FFI 新增上移/下移（`c7feff2`）；大纲页改 `UICollectionView` plain 列表 + diffable data source + 每行 `UITextView`、20pt 圆点槽位与折叠环、深层缩进上限（正文 ≥55%）与深度数字/引导线、同步 `onChange` 焦点迁移修复连按回车问题、8 格键盘工具栏（`6714ae0`）；库迁至 App Group `group.flowie.spokey.cn` 且最低系统升 iOS 26（`6d51f27`）。iPhone Air 模拟器实测默认字号一屏 29 行、12 层嵌套与旧库原子搬迁均通过（截图 `shots/step3/`）。
- [x] M3 Step 4：四标签外壳、日记、导航、搜索与启动规则（2026-11-27） #ios-v1
  `flowie-doc::find` 下沉查找/搜索/复制链接并切换桌面（`7c0fec6`）；FFI 补齐日记、折叠、移动到、隐藏已完成、星标、搜索、最近删除恢复（`33d5507`）；iOS `TabView` 四标签、每页 `PageModel`、NavigationStack 压栈与 `navigationSubtitle` 面包屑、不建空日记页、一小时/跨天启动规则、设置 sheet 与 sandbox 自建入口（`0da5609`）。模拟器全流程通过（截图 `shots/step4/`；已知：`Tab(role: .search)` 搜索框固定搜索页顶部、`is:new` 无导入不生效）。
- [x] M3 Step 5：行内样式渲染、镜像编辑、备注页与图片占位（2026-11-27） #ios-v1
  复用 Rust `markup::parse` + UTF-16 渲染富文本、长链接截断约 28 字符、`flowie:` 跳转与仅允许 HTTP(S) 外链、等宽公式原文、镜像子行回写、独立撤销的多行备注页、按 `blobs` 宽高异步加载图片不跳动（`0a33747`）。模拟器浅/深色及缺图占位（102×64 / 85×64 / 96×64 pt）验收通过（截图 `shots/step5/`）。
- [x] M3 Step 6：速记 App Intent、控制中心扩展与后台 flush（2026-11-27） #ios-v1
  `flowie-doc::capture` 与 FFI `journal_append` / `journal_capture` 复用末尾空行与确定性 ID（`3119bfe`）；`AddToJournal` / `WriteInJournal` Intent、中英文 App Shortcut、主屏快捷操作、不链 Rust 的 `JournalControl` WidgetKit 扩展、进后台/非活跃先 `end_edit` 再 `flush`（`46eea40`）。模拟器聚焦搜索、控制中心、主屏快捷操作及 `kill -9` 验收通过（截图 `shots/step6/`）。
- [x] M3 Step 7：iOS CloudKit 同步接入（2026-11-27） #ios-v1 #cloudkit
  见 [TODO-sync](TODO-sync) P4 记录（`af38e25`、`ebe3df7`）。未登录 Apple ID 的模拟器启动不崩溃并正确提示「iCloud 同步：未登录」（截图 `shots/step7/`）。
- [x] M3 Step 8a：iOS App 图标、自动签名、生产 entitlements 与打包脚本（2026-11-27） #ios-v1
  生成常规/深色/着色三变体 App 图标（`scripts/make-icon.swift --ios`），`Project.swift` 接入主 App 与 `JournalControl` 扩展自动签名、Debug/Release 区分 CloudKit Development/Production 与推送环境、打包隐私清单与 arm64 要求（`533212c`）；新增 `scripts/package-ios.sh` 自动归档导出并校验 `.ipa`，加 `--upload` 从干净工作区上传 App Store Connect（`1af95a1`）。
- [x] 按 Mac 版样式制作 iPhone、iPad 双语商店截图，并备齐上架文案与审核材料 @medium #ios-v1 #release
  已按当前版本重拍 iPhone 6.9 英寸和横屏 iPad 13 英寸的中英文截图，各 5 张，原图与商店成图分别保存。`scripts/ios-screenshots.py --frame-only` 可直接重排。商店文案、审核试用步骤及提交清单见 `appstore/`（`4da2588`）。
- [x] 修正翻页时的平移动画和打开搜索结果后的键盘收起 @high #ios-v1
  已将前进、后退与横向拖动统一为整排页面平移。搜索时可点「收起键盘」，打开结果也会收起键盘，返回时保留搜索词。横屏 iPad 和竖屏 iPhone 已通过 UI 回归测试，覆盖手动收起、选择结果、按钮前进后退和双向拖动（`136285f`）。
