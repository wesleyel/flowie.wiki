# iOS 原生版与跨平台 TODO

## 进行中 · Now

- [ ] iOS 真机实测、TestFlight 与 App Store 上架 @high #ios-v1 #manual
  App 图标、自动签名、生产 entitlements 与 `scripts/package-ios.sh` 打包脚本已完成（`533212c`、`1af95a1`），本地已备中英文商店文案与截图草稿（`appstore/fastlane/ios/`）。
  2026-11-28 已传 TestFlight：iOS 1.1.0 (276，`a77ac15`) 与 (278，`2b454f8`)，均 VALID、Internal 组可装（看到全部构建），出口合规已免（`ITSAppUsesNonExemptEncryption=false`），2027-02-25 过期。同日 Mac 1.1.0 (279，`cf37347`，带 iCloud Production) 也进了 Mac TestFlight，可以在 Production 环境测 Mac↔iPhone/iPad。
  剩余：用 TestFlight 版真机实测（Production iCloud：iPhone↔iPad、Mac↔iPhone，见 [TODO-sync](TODO-sync)；TestFlight 版设置里要显示自建同步）、核对并提交商店元数据与截图、满足 [iOS §8](iOS-Cross-Platform) 门槛（带 CloudKit 的 Mac App Store 版已上线）后正式上架。外部测试另需填 Test Information（Beta 描述、反馈邮箱、隐私政策 URL、审核联系人）并过 Beta App Review，目前全空，只做内部测试可不填。
  定价与地区安排见本地私有笔记 `_private/iOS-Launch.md`（不公开推送）。
  分享扩展（`8923852`）待真机实测：从 Safari、备忘录分享网页与文字，App 在前台（iPad 分屏）时即时导入、在后台时回到前台导入。
  2026-11-28：iOS 1.1.0 (301) 与 Mac 1.1.0 同日重新提交（WAITING_FOR_REVIEW，过审自动发布）；之前的 292 已撤回。
- [x] App Store 审核合规修补（Mac 1.1.0 + iOS 1.1.0 送审前） @high #ios-v1 #appstore
  2026-11-28 完成（74d6b2b..2b705b9）。Mac 1.0.0 与 iOS 1.1.0(292) 撤回；Mac 1.1.0 (301) 与 iOS 1.1.0 (301) 同日重新提交，WAITING_FOR_REVIEW，过审自动发布。
  - [x] 隐私清单补 DiskSpace（E174.1），两个 appex 打包并校验 PrivacyInfo
  - [x] iOS 设置页同步文案「这台 iPhone」改为「本设备」，「与 Mac 同步」改为「在设备间同步」
  - [x] iOS 设置 → 关于：补 Support、Terms of Use、开源组件声明（打包 ThirdPartyNotices.txt）
  - [x] Mac 1.1.0 商店描述、更新说明、审核备注写明 iCloud / 自建服务器同步；iOS 审核备注说明图片
  - [x] 官网 privacy.md 补 iOS / iCloud 删除数据；terms.md 与页脚覆盖 Mac、iPhone、iPad
  - [x] 演示大纲去掉 Android / 安卓，重拍 iOS 商店截图与官网图
  - [x] fastlane 补 ios check / submit lane

## 待办 · Next

- [ ] iPad 浮动小键盘也显示键盘工具栏 @low #ios-v1.0.2 #needs-device
  2026-11-28 真机反馈：浮动键盘下缩进、移动、完成、格式等按钮全都没有。开发者决定：**先记录、低优先级，不随 v1**；做完必须在 iPad 真机上测试（浮动键盘拖动、贴边、切回全尺寸键盘、接硬件键盘、Stage Manager 窗口）后才能勾选。方案：用 `keyboardLayoutGuide.followsUndockedKeyboard = true` 把一条紧凑工具栏（约 8 格、和 iPhone 栏同一套按钮）贴在浮动键盘上沿，随键盘拖动；全尺寸键盘和硬件键盘仍用系统快捷栏（`inputAssistantItem`），不重复显示。注意：工具栏会多遮挡约 44pt 正文，`keyboardMoved` 的遮挡计算要把它算进去（浮动时页面仍不推高）。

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

## 已完成 · Done
