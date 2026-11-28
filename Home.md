# Flowie 路线图

> This wiki is Flowie's roadmap and design notes, written in Chinese and kept by the developer. Ideas and feedback are welcome in [Discussions](https://github.com/wesleyel/flowie/discussions); what shipped is in the [changelog](https://github.com/wesleyel/flowie/blob/main/CHANGELOG.md).

这个 Wiki 是 Flowie 路线图和设计记录的唯一来源：按领域分片存放于嵌套目录（`release/`、`sync/`、`ios/`、`web/`、`desktop/`、`archive/`），任务状态由 `to` CLI 维护并自动同步至本页和侧栏。已发布的改动以 [CHANGELOG](https://github.com/wesleyel/flowie/blob/main/CHANGELOG.md) 为准，建议和反馈请发到 [Discussions](https://github.com/wesleyel/flowie/discussions)。

<!-- to:home:start -->
## 桌面端、Linux 与用户反馈

待办：[TODO-desktop](TODO-desktop)（未完成 6 / 已完成 7） · 文档：[反链条目：行内样式、隐藏当前页链接、长条目折叠](Backlink-Entries) · [用户反馈汇总](Feedback) · [Linux 版（预览）](Linux)

### 待办 · Next

- [ ] 修复 Linux X11/Openbox 下永久删除确认框英文风险说明裁切 `low` `#linux`
  Ubuntu 预览验收发现的已知问题，取消/确认功能正常，不阻塞发布（见 [Linux](Linux)）。
- [ ] 修复 Linux AppImage 缺少 libxkbcommon-x11 动态库 `low` `#linux`
  AppImageHub 自动检测暴露 `libxkbcommon-x11.so.0` 缺失，无需专门发版，随下次桌面发版顺手修；文件名含 `-linux-` 的 Warning 为保持与 `release.yml`、`release-notes.sh` 及官网下载链路命名统一明确不改。
  原因：`scripts/bundle-linux.sh` 当前未打入任何动态库；`fontconfig`、`freetype`、`wayland-client`、`X11-xcb` 均属 AppImage 官方 excludelist，但 `libxkbcommon`、`libxkbcommon-x11`（及依赖 `libxcb-xkb`）不在基础库列表中，Debian/Ubuntu 轻量 X11 环境（i3 / Openbox / XFCE 等）可能未装独立拆包的 `libxkbcommon-x11-0`。
  做法：`scripts/linux-deps.sh` 的 `package` 模式补装 `patchelf`；`scripts/bundle-linux.sh` 构建 AppDir 时将构建机上的 `libxkbcommon.so.0*`、`libxkbcommon-x11.so.0*`、`libxcb-xkb.so.1*` 拷入 `$APPDIR/usr/lib/`，并对 `$APPDIR/usr/bin/flowie` 执行 `patchelf --set-rpath '$ORIGIN/../lib'`（不用 `linuxdeploy`，也不改 `AppRun` 设 `LD_LIBRARY_PATH`，避免污染子进程且不影响 `app/platform.rs` 通过 `APPIMAGE`/`APPDIR` 解析路径）。

### 长期 · Later

- [ ] 反链条目优化：行内样式、隐藏当前页链接、长条目默认 3 行折叠 `low` `#backlink`
  详见 [Backlink-Entries](Backlink-Entries)：底部引用来源（`outline/rows.rs:120`）与引用弹窗（`overlays/popover.rs:242`）当前经 `markup::plain_text` 去掉了行内样式。
- [ ] 全局快捷键呼出 Quick Capture 小窗（直接记入今天日记） `low` `#feedback`
  社区功能许愿（Discussion #7），按规则记录待排期，未明确要求前不实现。
- [ ] Linux 后续桌面环境与输入法兼容性覆盖 `low` `#linux`
  待补覆盖：KDE、fcitx5、X11 XIM、原生 GPU 与分数缩放、缺 xdg-desktop-portal 路径（见 [Linux](Linux)）。
- [ ] MCP `agent/tools.rs` 按需迁移调用 `flowie-doc` Op（R2） `low` `#refactor`
  不阻塞任何里程碑，按需重构（见 [iOS §3.2](iOS-Cross-Platform)）。

<details>
<summary>已完成记录（7 项）</summary>

- [x] 排查展开或删除大文档后内存不回落 (#18) `medium` `#feedback`
  已建大文档时间/内存基准（`071312d`），撤销部分已优化（`171d218`、`92b3d2c`）；剩余工作：分别测量撤销栈、`Tree` 与界面排版缓存占用，评估是否按字节限制撤销栈或大导入后清栈。详见 [Feedback](Feedback)。
- [x] 修复超长备注无法滚动 (#19) `medium` `#feedback`
  大型 Markdown 导入解析已修（`68d7ef3`）；剩余界面 bug：超长备注点开后在节点内和视口内都无法滚动。详见 [Feedback](Feedback)。
- [x] Linux 预览版实现、打包与 Ubuntu ARM64 验收（2026-11-26） `#linux`
  完成 Wayland 客户端装饰兜底、MCP socket 迁至 `$XDG_RUNTIME_DIR`、IBus 中文组字验证、tar.gz 与 AppImage 打包（含 `.desktop` 与 `.flowie` MIME）；Ubuntu 24.04 ARM64 预览验收通过（见 [Linux](Linux)）。
- [x] 社区反馈（Discussion #7）已修复与已处理项汇总（2026-11-26，基线 `70de32d`） `#feedback`
  - 代码块粘贴多行被拆成多节点（[#11](https://github.com/wesleyel/flowie/issues/11)，`aa51d05`）
  - 搜索过滤后复制/剪切/删除带上隐藏子节点（[#12](https://github.com/wesleyel/flowie/issues/12)，`9ed3107`）
  - 视口最后一行回车新行未滚入可见区（[#13](https://github.com/wesleyel/flowie/issues/13)，`7f39199`，未界面实测）
  - 正文 `Paragraph` 回车变回 `Bullet`（[#14](https://github.com/wesleyel/flowie/issues/14)，`d572fcb`）
  - 中文顿号 `、` 唤起斜杠菜单（[#15](https://github.com/wesleyel/flowie/issues/15)，`70ee5e8`）
  - 超大文档滚动条跳动：先以估计平均行高预填（[#16](https://github.com/wesleyel/flowie/issues/16)，`5c91efc`），随后补齐全行高度映射滚动条与增量同步（`4fce593`、`50ed36a`、`6f9e7f3`）
  - 清空回收站后执行 `VACUUM` 回收体积（[#17](https://github.com/wesleyel/flowie/issues/17)，`8ad52e3`）
  - 大文档导入撤销栈内存优化（[#18](https://github.com/wesleyel/flowie/issues/18) 撤销部分，`171d218`）
  - 大型 Markdown H4–H6 与标题下段落误入备注（[#19](https://github.com/wesleyel/flowie/issues/19) 导入部分，`68d7ef3`）
  - 内容区最大宽度三档设置与快捷键（`88475db`）
  - Windows README 说明保持简洁不写内存细节（已核对关闭）
- [x] Windows / Linux 系统托盘与关闭窗口行为 `#desktop`
  支持关闭窗口选择隐藏到托盘/直接退出并记住偏好，无托盘自动降级（`4f8b4f8`、`bb44d41`、`72f7801`，见 [System-Tray](System-Tray)）。
- [x] 页面标题滚动收起（类 Apple 大标题） `#desktop`
  大标题随滚动收起为两行吸顶面包屑（`9d4ded6`，见 [Large-Title-Collapse](Large-Title-Collapse)）。
- [x] Agent MCP 批量操作 `#desktop`
  新增原子 `batch` 工具及多 `ids` 支持（`bec40e2`，见 [MCP-Batch](MCP-Batch)）。

</details>

## iOS 原生版与跨平台

待办：[TODO-ios](TODO-ios)（未完成 4 / 已完成 49） · 文档：[iPad 双栏滑动页面](Sliding-Panes) · [iOS 原生版与跨平台解耦](iOS-Cross-Platform)

### 进行中 · Now

- [ ] iOS 真机实测、TestFlight 与 App Store 上架 `high` `#ios-v1` `#manual`
  App 图标、自动签名、生产 entitlements 与 `scripts/package-ios.sh` 打包脚本已完成（`533212c`、`1af95a1`），本地已备中英文商店文案与截图草稿（`appstore/fastlane/ios/`）。
  2026-11-28 已传 TestFlight：iOS 1.1.0 (276，`a77ac15`) 与 (278，`2b454f8`)，均 VALID、Internal 组可装（看到全部构建），出口合规已免（`ITSAppUsesNonExemptEncryption=false`），2027-02-25 过期。同日 Mac 1.1.0 (279，`cf37347`，带 iCloud Production) 也进了 Mac TestFlight，可以在 Production 环境测 Mac↔iPhone/iPad。
  剩余：用 TestFlight 版真机实测（Production iCloud：iPhone↔iPad、Mac↔iPhone，见 [TODO-sync](TODO-sync)；TestFlight 版设置里要显示自建同步）、核对并提交商店元数据与截图、满足 [iOS §8](iOS-Cross-Platform) 门槛（带 CloudKit 的 Mac App Store 版已上线）后正式上架。外部测试另需填 Test Information（Beta 描述、反馈邮箱、隐私政策 URL、审核联系人）并过 Beta App Review，目前全空，只做内部测试可不填。
  定价与地区安排见本地私有笔记 `_private/iOS-Launch.md`（不公开推送）。
  分享扩展（`8923852`）待真机实测：从 Safari、备忘录分享网页与文字，App 在前台（iPad 分屏）时即时导入、在后台时回到前台导入。

### 待办 · Next

- [ ] iPad 浮动小键盘也显示键盘工具栏 `low` `#ios-v1.0.2` `#needs-device`
  2026-11-28 真机反馈：浮动键盘下缩进、移动、完成、格式等按钮全都没有。开发者决定：**先记录、低优先级，不随 v1**；做完必须在 iPad 真机上测试（浮动键盘拖动、贴边、切回全尺寸键盘、接硬件键盘、Stage Manager 窗口）后才能勾选。方案：用 `keyboardLayoutGuide.followsUndockedKeyboard = true` 把一条紧凑工具栏（约 8 格、和 iPhone 栏同一套按钮）贴在浮动键盘上沿，随键盘拖动；全尺寸键盘和硬件键盘仍用系统快捷栏（`inputAssistantItem`），不重复显示。注意：工具栏会多遮挡约 44pt 正文，`keyboardMoved` 的遮挡计算要把它算进去（浮动时页面仍不推高）。

### 长期 · Later

- [ ] iPad 双栏滑动页面（目标 iOS 1.1，2027-02-26） `medium` `#ios-1.1`
  两栏 Matuschak 式页面（只在 iPad 横屏显示两栏，其余单栏），配一份浏览器式历史，横滑后退/前进，侧栏抽屉在历史最底层。设计见 [Sliding-Panes](Sliding-Panes)。
  - [x] `PageHistory` 模型（不依赖 UI），⌥⌘← / ⌥⌘→，导航栏前进后退按钮，长按列出历史；iPhone 与 iPad 共用 `medium` `#ios-1.1`
  - [x] 页面容器：只有 iPad 横屏显示双栏，其他情况单栏但照样能前进后退，转屏时历史不变；左栏高亮来源行，横屏可以切换成单栏，侧栏放今天 / Home / 星标 / 已存搜索 `medium` `#ios-1.1`
  - [x] 跟手横滑、左边缘拉侧栏、触控板两指滑动、VoiceOver `accessibilityScroll` `medium` `#ios-1.1`
  - [ ] 按窗口保存与恢复历史，真机实测 `medium` `#ios-1.1`
    2026-11-28：按窗口保存与恢复已完成（LaunchMemory 按 @SceneStorage 窗口 id 存 PageHistory，含滚动位置、光标、是否单栏；新窗口取最后离开的那个；截图脚本的 -launch.tab/-launch.path 参数仍优先）。模拟器上用临时 UI 测试验证过：横屏双栏、竖屏单栏、iPhone 标签页、横滑前进后退与回弹、⌥⌘←/→、⌘[、⌃⌘←/→、⌘\、杀进程后一小时内恢复历史与滚动。仍需真机人工确认：横滑手感（跟手、半栏提交、橡皮筋、触感）、选区/拼音组字时不抢手势、触控板两指横滑、VoiceOver 三指横扫、Stage Manager 拖窗口在宽/窄、横/竖之间切换时历史不丢、浮动键盘与硬件键盘下焦点切换。另：屏外的相邻页只在移动时才建出来（静止时移除，避免 VoiceOver 读到屏外导航栏），首次拖动可能有一帧卡顿，需真机看。日记的前一天/后一天按钮与后退/前进按钮图标相近，需人看要不要换。
  - [x] iPad 单页占满宽度、打开第二页时动画收窄 `medium` `#ios-1.1`
    2026-11-28 真机反馈：只有一个页面时页面占满整个屏幕、内容正常靠左，不再居中限宽；横屏双栏下打开第二页时，原页面以动画收窄成左栏、新页进右栏；后退到只剩一页时动画展开回全宽。见 [Sliding-Panes](Sliding-Panes) §1。
    2026-11-28 完成（2b454f8）：单页占满宽度、内容靠左；横屏打开第二页时以同一 .snappy 动画收窄成左栏，后退或滑回时展开；跟手滑动按进度插值（PaneLayout，ui-check 有单测）。模拟器 iPad Pro 13 横屏验证：换行重排、左栏光标在展开后保留。待真机确认手感；模拟器里前进再后退后 Home 的滚动位置回到了顶部，未查清是否本次引入。
  - [x] 修复双栏下点击前进/后退按钮时新栏宽度动画导致文字反复重排卡顿 `high` `#ios-1.1`
    2026-11-28 真机反馈：分双栏时点击左上 `<` / `>` 按钮，新滑入的一栏宽度不断变化，导致文字排版反复换行卡顿；用手指横滑则不会。
    根因定位：
    1. 按钮与手势的挂载时机差异（主因）：`PagesView`（`Shell.swift:577`）静止时 `nav.moving == false`，屏外相邻页不在视图树中。手指横滑时 `dragged()`（`Shell.swift:643-648`）在**无动画**事务下先设 `nav.moving = true`，相邻栏 `PaneContent`（`NavigationStack` → `OutlinePage`）直接以目标半屏宽 `W/2` 完成首次布局，后续拖动与松手 `.snappy` 动画只改 `.offset(x:)`，宽度恒定不重排。而点击 `<` / `>`（`nav.back()` / `forward()`，`Shell.swift:156-174`，以及 `go(to:)` / `open()`）在 `withAnimation(.snappy)` **动画事务内部**同时把 `nav.moving` 置 `true` 并改 `history.index`，新插入的 `UIViewControllerRepresentable`（`UINavigationController` + `OutlinePageController`）首次从初始 `0`（或默认 `390pt`）设到 `place.width`（`W/2`）的 frame 变化被并入 `.snappy` 动画逐帧插值。
    2. 逐帧重排放大开销：`OutlinePageController` 每帧宽度变化都会触发 `UICollectionViewCompositionalLayout` 对可见 `RowCell` 调 `preferredLayoutAttributesFitting` → `UITextView.sizeThatFits`（`OutlinePage.swift:1951-2003`）重新折行；且宽度每跨约 31pt 改变 `RowMetrics.maxIndent`（`OutlinePage.swift:102-103`）时，`viewWillLayoutSubviews`（`OutlinePage.swift:459-480`）调 `remeasure()` 对**整页全部 item** 执行 `reconfigureItems` + `dataSource.apply`。
    3. 另：`index` 在 `0 ↔ 1`（单页全宽 `W` ↔ 双栏半宽 `W/2`，`PageHistory.swift:256-272`）动画切换时，`entries[0]` 的 `.frame(width: place.width)` 也会逐帧插值触发上述重排。
  - [x] 双指扩张手势允许将当前页展开占满整个窗口 `medium` `#ios-1.1`
    2026-11-28 真机需求与确认。
    定位：`Navigation` 已有单栏开关 `@Published var singlePane = false` 与 `twoPanes`（`Shell.swift:51, 67`，并随 `LaunchMemory.Place` 按窗口持久化，`Shell.swift:300`），目前仅能从右上「…」菜单的「双栏」开关切换（`Shell.swift:1119-1124`）。手势层 `PageSwipe` 限定 `maximumNumberOfTouches = 1`（`PageSwipe.swift:19`），`UICollectionView` 与 `BulletTextView` 均未占用缩放手势，加 `UIPinchGestureRecognizer`（兼容触控板双指张开/捏合）无手势冲突。
    已确认交互：① 在左栏（`H[i-1]`）双指扩张时，先将历史游标切到左栏再设 `singlePane = true`（确保手指所在页展开占满整窗），在右栏扩张则展开右栏（`H[i]`）；② 单栏状态下（满足双栏宽度且历史 > 1 页）支持**双指捏合**对称恢复双栏（`singlePane = false`）；③ 宽度 `W/2 ↔ W` 过渡与 `ios:38` 的宽度重排优化一并处理。

<details>
<summary>已完成记录（24 项）</summary>

- [x] Apple 开发者后台配置 App Group 与扩展 App ID `high` `#ios-v1` `#manual`
  1. 注册 App Group `group.flowie.spokey.cn` 并加到 App ID `flowie.spokey.cn`。
  2. 为控制中心 WidgetKit 扩展注册 App ID `flowie.spokey.cn.JournalControl`。
  3. 为分享扩展注册 App ID `flowie.spokey.cn.Share`，并把 App Group `group.flowie.spokey.cn` 加到它上面（`8923852`；扩展靠它写 inbox）。2026-11-28 已注册并加上 App Group。
  `Project.swift` 已配置自动签名（`533212c`），Mac 开发包已支持 `scripts/package-appstore.sh --dev` 自动复用 Xcode profile（`3c8f02e`），后台注册完成后即可真机联调。
- [x] iPad 实测问题与键盘正确性修复（送审前必修，约 4 天） `high` `#ios-v1`
  2026-11-27 iPad 浮动键盘实测加三方讨论定下。
  - [x] 点空白新建行后页面跳到顶：`keyboardMoved`（OutlinePage.swift:235）把浮动键盘也算成遮挡，`contentInset.bottom` 接近整屏；改为键盘贴着窗口底边才算遮挡，坐标改用 `screen.coordinateSpace`（Stage Manager 下才不会错）；`place()` 在行已完全可见时不滚动 `high` `#ios-v1`
  - [x] iPad 键盘工具栏：浮动键盘时 `inputAccessoryView` 被系统钉在屏幕底部；iPad 改用 `inputAssistantItem` 左右按钮组，浮动键盘时命令走菜单和快捷键，iPhone 不变 `high` `#ios-v1`
  - [x] 补 `UIKeyCommand`（Tab / ⇧Tab / ⌘Enter / ⌘[ ⌘] 等，带 `discoverabilityTitle`）并过滤 `\t`：`shouldChangeTextIn`（:712）只拦 `\n`，硬件键盘 Tab 会把 `\t` 写进正文并同步出去 `high` `#ios-v1`
  - [x] 接管 `undoManager`：现在 ⌘Z、摇一摇、三指左滑撤销走的是 UITextView 自己的文本撤销，和 Rust 撤销栈脱节；改为代理到 `page.undo()` / `redo()` `high` `#ios-v1`
  - [x] 每行 textView 设 `scrollsToTop = false`，恢复点状态栏回到顶部 `medium` `#ios-v1`
  - [x] 核实 v1 收到不认识的 CloudKit 记录类型（以后的 `Blob`）时，修改和**删除**都会被忽略，而不是被当成删节点（CloudSync.swift:196、CloudRecordCodec.swift:52） `high` `#ios-v1` `#cloudkit`
  - [x] 图片占位文案写明「图片尚未通过 iCloud 同步」，商店描述同步调整 `medium` `#ios-v1`
- [x] iOS 1.0.1 体验补强（目标 2027-01-15） `medium` `#ios-v1.0.1`
  - [x] 「…」菜单加全部折叠 / 展开到第 1 层 / 第 2 层 / 全部展开：FFI 暴露 core 已有的 `Tree::expand_to_level`（tree/ops.rs:354）；回到顶部靠点状态栏和 ⌘↑，不加按钮；不做空白处长按菜单（难发现，会和行菜单抢手势） `medium` `#ios-v1.0.1`
  - [x] 圆点长按菜单加预览（`previewProvider` 显示子项），点预览即进入 `low` `#ios-v1.0.1`
  - [x] 指针悬停：圆点 `UIPointerInteraction`，右键直接出行菜单 `low` `#ios-v1.0.1`
- [x] iOS 1.0.2 阅读体验（目标 2027-01-29） `low` `#ios-v1.0.2`
  - [x] iPad regular 宽度使用更紧凑的默认行距：不加紧凑/常规开关，§2.2 仍有效 `low` `#ios-v1.0.2`
  - [x] 只读模式：先确认修好点空白跳动后还需不需要；要做的话，单拦 `onTextTap` 不够，`place()`、Tab、无障碍都还能让行获得焦点 `low` `#ios-v1.0.2`
- [x] 折叠改成工具栏里的三态切换按钮 `medium` `#ios-v1.0.1`
  2026-11-28 开发者决定：折叠命令不再放「…」菜单，也不再是四项（`e68ab8a` 的全部折叠 / 显示 2 层 / 显示 3 层 / 全部展开），改为三态：**全部折叠 → 展开两级 → 全部展开**，做成一个在导航栏工具栏里、与「…」并列的切换按钮，点一下切到下一态，图标显示当前状态（三个可区分的 SF Symbols，带无障碍值）。当前状态：页面刚执行过某一态就显示那一态；用户手动折叠或展开过某行后显示中性图标，下一次点击从「全部折叠」开始。快捷键保留 ⌃1 全部折叠、⌃2 展开两级、⌃0 全部展开，去掉 ⌃3。阅读模式下照常可用（折叠不算编辑）。
- [x] Home「点圆点进入」提示只给真正的新用户 `low` `#ios-v1`
  2026-11-28 iPhone 真机反馈：全新安装、从 iCloud 同步来大纲后，提示一直显示在行下面，打字时也在（规则是 `LaunchMemory.zoomedOnce` 之前一直显示，OutlinePage.swift `updateHint`）。开发者决定：只在本机新建、没有同步的大纲上显示；大纲来自 iCloud 或自建服务器、本机编辑过任何内容、或点圆点进入过一次，都立即并永久隐藏。
- [x] iOS v1 体验细节收尾与真机专项排查 `medium` `#ios-v1`
  汇总 Step 1–6 模拟器验收留下的已知限制与待补项，按优先级逐项确认是否随 v1 或 v1.0.x 补齐：
  - [x] 删除后底部撤销 toast（行内左滑完成、右滑删除已废弃，2026-11-27） `low` `#ios-v1.0.1`
  - [x] 硬件键盘模式下工具栏压在 Home 指示条上的布局修复 `medium` `#ios-v1`
  - [x] 真机排查中文系统下 App Intent 对话框（「要记些什么？」等）仍显示英文的问题，并实测 Siri / 快捷指令 / Action Button / 锁屏控件 `medium` `#ios-v1`
    2026-11-28 真机：快捷指令里 App Intent 对话框和「打开页面」选择器已是中文；Siri、Action Button、锁屏控件实测都没问题。
  - [x] 真机实测中文拼音输入法组字、双击折叠、长按返回路径列表 `medium` `#ios-v1`
    2026-11-28 iPad 真机：双击折叠、圆点长按菜单与预览正常；拼音组字与候选显示正常（截图）。2026-11-28 iPad 真机：拼音组字时按回车只上屏、不拆行；长按返回列出完整路径正常。只剩 iPhone 实测。
  - [x] 补齐 VoiceOver 自定义操作（缩进/折叠/删除等）与「同级」「父级」rotor `low` `#ios-v1`
  - [x] 实测 2 万行大纲在 Swift 侧转为 `RowView` 的开销，评估是否需要按需取行 `low` `#ios-v1`
    2026-11-28 实测（iPhone 17 模拟器，2000 个顶层 × 9 个子项 = 20 000 行，Home；Release，ms）：
    - Rust `page()` 本身仅 4–5（Mac `page_timing`）；瓶颈在 UniFFI 逐字段把 `Vec<RowView>` 读成 Swift：`page()` 45–80（Debug 约 95）。
    - 修复前：打开时 FFI 取行 50–77，`read()` 8，快照 16，首次布局 `remeasure` 对全部 2 万行 `reconfigureItems` 386（200 行时 235，多出约 150）；缩进 115–128（重读页面 71–77 + 视图 read 7 + 差异 7 + 动画快照 17–28）；单次按键 11–36（reconfigure 3–12，`dataSource.snapshot()` 复制 2 万项）；全部折叠 210–255，全部展开 320–330。
    - 修复（main 35dd8f5）：新增 `Outline::page_packed`，整页打包为一个字节缓冲区，Swift 端 `Outline.pageRows(root:)` 解码（`PageRows.swift`），取行降到 12–37（Debug 约 57）；首次布局前无可见 cell 时 `remeasure` 不再重配全部行（0.03）。之后：缩进 75–80，打开中与行数相关部分约 15+8+14；按键不变。
    - 结论：暂不做按 id 按需取行；打包读取已使打开和结构编辑低于 100 ms。
    - 仍超 100 ms：全部折叠/展开 190–310，其中 Rust `expand_to_level` 自身约 125（Mac 内存库 85，2000 次 set_collapsed + commit，桌面同样受影响），动画快照 reconfigure 1997 行 80–135（改为大差异不动画只省 30–60，未采用）。若需优化，先看 flowie-doc 的 commit/tracked。
  - [x] iPad 侧栏与硬件键盘专项实测 `low` `#ios-v1`
    2026-11-27 ios:4–8、ios:20 已在模拟器验证（XCUITest 发 Tab/⇧Tab/⌘Z/⇧⌘Z/⇧⌘↑/⌘↩，硬件键盘模式用私有开关模拟）；浮动键盘下不留白、Stage Manager 坐标、真机硬件键盘下快捷栏与 ⌘ 菜单仍待真机实测。键位按桌面：⌘↑/⌘↓ 折叠/展开、⇧⌘↑/↓ 移动、⇧⌘M 移动到、⌘] 进入、⇧⌘⌫ 删除（未加 ⌘.）。
    2026-11-28 iPad 真机：全尺寸键盘和硬件键盘下快捷栏（含「格式」菜单）正常；**浮动小键盘下没有任何工具栏**（ios:5 的设计是浮动时只走菜单和快捷键），开发者希望浮动键盘也有工具栏，另立任务。
- [x] 折叠切换按钮仅在页面层级超过 2 层时包含「全部展开」，否则只在「全部折叠 ↔ 展开一级」二态切换 `medium` `#ios-1.1`
  2026-11-28 真机反馈（截图左栏只有 2 层子项时，第 2 次点展开一级已完全展开，第 3 次点「全部展开」画面无变化）。
  定位：`OutlineStore.swift:761-772`（`FoldLevel.after` 固定三态循环 `.collapseAll → .two → .expandAll`）、`Shell.swift:1003-1007, 1076-1089`（`FoldButton`）、`crates/flowie-core/src/tree/ops.rs:354-364`（`Tree::expand_to_level`：`levels=1` 折叠顶层、`levels=2` 展开第一层子项并折叠孙项、`usize::MAX` 全部展开）。
  注意：不能只看当前 `page.rows` 的 `depth`（处于「全部折叠」时 `page.rows` 只有 `depth == 0` 行，`flatten.rs:78` 已跳过折叠子树），需由 Rust/FFI 按当前页 `root` 与 `hide_completed`（及镜像展开规则，忽略 `collapsed`）判断可见子树深度是否 > 2（即是否存在有可见子项的第 2 层节点）；仅当 > 2 层时才纳入 `.expandAll`，否则二态切换。
- [x] 右上角工具栏支持自定义配置（默认仅显示展开/折叠），其余功能收入「…」二级菜单，并统一优化图标语义 `medium` `#ios-1.1`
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
- [x] 「返回上一级」改为在当前栏原地切换，不新开页面 `high` `#ios-1.1`
  2026-11-28 真机反馈与确认。
  定位：`Shell.swift:994-1002`（`c389ed9` 新增的 `Up a Level` 按钮）调了 `open(info.path.last.map { .bullet($0.id) } ?? .home, opener: info.id)`，走 `nav.open(..., from: slot.position)`（`PageHistory.swift:141-156`）：在右栏点会压入新历史项把当前子页挤到左栏（若左栏本就是父页则变成 `[父, 子, 父]`）；在左栏点更会截断并冲掉右栏正在编辑的页面。此外直接包 `.bullet($0.id)` 未经 `store.pageRef(bullet:)`（`OutlineStore.swift:217`），父节点若是日记页会当普通条目打开。
  已确认范围：`Up a Level` 按钮、快捷键 `⌘[`（`Navigation.zoomOut`，`Shell.swift:190`）以及点击顶部标题弹出的面包屑路径菜单（`Breadcrumbs`，`Shell.swift:1038`）**全部改为当前栏原地切换** `nav.replace(at: slot.position, ...)`（`Shell.swift:136-142`、`PageHistory.swift:184-191`），保留另一栏与其余历史不动，支持传入 `reveal` 在父页高亮刚退出的行，并统一经 `store.pageRef(bullet:)` 识别日记页。
- [x] iPad 1.2：两栏间拖动圆点移动节点、在新窗口打开（`UIScene`） `low` `#ios-1.2`
  已完成（10a0fb5 拖动移动、eb3cf46 新窗口）：圆点拖动走 flowie_doc::drop（与桌面共用），整棵子树一次撤销，拒绝放进自己的后代；长按菜单改用 collection view 的菜单以便菜单与拖动衔接；可接收其他 app 拖来的文本/链接（每条一步撤销）。模拟器 UI 测试验证了跨栏拖动、位置与层级、撤销和新窗口。真机拖动手感、拖到屏幕边缘开窗、台前调度多窗口需真机确认。
- [x] iOS 1.1 增强功能 `low` `#ios-1.1`
  分享扩展（写 inbox 文件由主 App 导入，上线后约 4 周）。
  Mac 端接 iOS 的 Handoff（活动类型 flowie.spokey.cn.page）需要：Info.plist 声明 NSUserActivityTypes 同一类型、AppDelegate 实现 application(_:continue:restorationHandler:)（GPUI 没有这个回调，要在 flowie-app 的 macOS 平台层加 objc 钩子），读 userInfo 的 id（或 targetContentIdentifier `flowie:<id>`）后打开该页；Mac 发出活动则要在切换页面时 becomeCurrent。暂不做。
  iOS 状态恢复仍由 LaunchMemory 负责（整条历史、滚动与光标，离开一小时后回到今天），Handoff 活动不另作恢复，免得覆盖这条规则。
  分享扩展已完成（`8923852`）：扩展只写 App Group 下 `inbox/<UUID>.json`（临时文件再 rename），主 App 启动、回到前台或收到 Darwin 通知时导入到分享当天的日记，存盘后才删文件；首条的 id 由分享 UUID 派生（UUIDv5），重复导入不会重复添加。仅文字与网址，不含图片。剩余后台注册与真机实测见 ios:1、ios:2。
- [x] M3 地基：UniFFI、FlowieKit、XCFramework 与模拟器首跑（2026-11-27） `#ios-v1`
  `flowie-ffi`（`0bd0696`）+ `scripts/ffi-swift-smoke.sh`；`apple/FlowieCloudKit` 初始包（`629dffe`）；合并为 `apple/FlowieKit` 并新增可编 macOS 的 `FlowieUI` 与 `ui-check`（`6842794`）；缩进/反缩进与边打边存（`1fc33af`）；`scripts/build-ios-ffi.sh` 产出 `FlowieFFI.xcframework`（`4552dbb`）；Tuist 工程 `apple/FlowieApp`（`3d89a82`）。iOS 27.2 模拟器实测增删改缩进撤销及 `kill -9` 持久化通过。
- [x] M3 iOS v1 产品范围与高密度界面定稿（2026-11-27） `#ios-v1`
  重度用户、信息密度、iOS 平台、技术可行性、市场五角色两轮讨论拍板，推翻早期 SwiftUI List 原型，确定 UIKit 高密度大纲页、四标签、最低 iOS 26 与发布门槛（见 [iOS §2、§4、§8](iOS-Cross-Platform)）。
- [x] M3 Step 1：按键语义下沉、iOS 回车/退格与坏库保护（2026-11-27） `#ios-v1`
  回车拆行与行首退格合并下沉至 `flowie-doc::keys` 并切换桌面调用（`5d3d7e4`，500 组树与光标对照一致）；FFI 与 `OutlineStore` 接入并关闭智能引号/破折号、保护拼音组字（`9efaa2e`）；坏库/过新库改显中英文错误页而不删改原库（`547d5f1`）。模拟器实测全部通过（含 format 99 原库字节一致保护）。
- [x] M3 Step 2：UTF-16 换算与 FFI 返回 `EditOutcome`（2026-11-27） `#ios-v1`
  `flowie-doc::utf16`（`3134652`，桌面同步切换）与 `Workspace::tracked` / `EditOutcome` + `rows(ids)`（`d7dc174`）；打字仅替换单行，结构变化才重读整页，撤销还原光标。2 万行 release 基准：`page()` ~5 ms、`set_text + rows()` ~60 µs。模拟器与 `ui-check` 通过（已知限制：`page()` 暂不登记镜像虚拟 ID）。
- [x] M3 Step 3：UIKit 高密度大纲页、键盘工具栏与 App Group 迁库（2026-11-27） `#ios-v1`
  FFI 新增上移/下移（`c7feff2`）；大纲页改 `UICollectionView` plain 列表 + diffable data source + 每行 `UITextView`、20pt 圆点槽位与折叠环、深层缩进上限（正文 ≥55%）与深度数字/引导线、同步 `onChange` 焦点迁移修复连按回车问题、8 格键盘工具栏（`6714ae0`）；库迁至 App Group `group.flowie.spokey.cn` 且最低系统升 iOS 26（`6d51f27`）。iPhone Air 模拟器实测默认字号一屏 29 行、12 层嵌套与旧库原子搬迁均通过（截图 `shots/step3/`）。
- [x] M3 Step 4：四标签外壳、日记、导航、搜索与启动规则（2026-11-27） `#ios-v1`
  `flowie-doc::find` 下沉查找/搜索/复制链接并切换桌面（`7c0fec6`）；FFI 补齐日记、折叠、移动到、隐藏已完成、星标、搜索、最近删除恢复（`33d5507`）；iOS `TabView` 四标签、每页 `PageModel`、NavigationStack 压栈与 `navigationSubtitle` 面包屑、不建空日记页、一小时/跨天启动规则、设置 sheet 与 sandbox 自建入口（`0da5609`）。模拟器全流程通过（截图 `shots/step4/`；已知：`Tab(role: .search)` 搜索框固定搜索页顶部、`is:new` 无导入不生效）。
- [x] M3 Step 5：行内样式渲染、镜像编辑、备注页与图片占位（2026-11-27） `#ios-v1`
  复用 Rust `markup::parse` + UTF-16 渲染富文本、长链接截断约 28 字符、`flowie:` 跳转与仅允许 HTTP(S) 外链、等宽公式原文、镜像子行回写、独立撤销的多行备注页、按 `blobs` 宽高异步加载图片不跳动（`0a33747`）。模拟器浅/深色及缺图占位（102×64 / 85×64 / 96×64 pt）验收通过（截图 `shots/step5/`）。
- [x] M3 Step 6：速记 App Intent、控制中心扩展与后台 flush（2026-11-27） `#ios-v1`
  `flowie-doc::capture` 与 FFI `journal_append` / `journal_capture` 复用末尾空行与确定性 ID（`3119bfe`）；`AddToJournal` / `WriteInJournal` Intent、中英文 App Shortcut、主屏快捷操作、不链 Rust 的 `JournalControl` WidgetKit 扩展、进后台/非活跃先 `end_edit` 再 `flush`（`46eea40`）。模拟器聚焦搜索、控制中心、主屏快捷操作及 `kill -9` 验收通过（截图 `shots/step6/`）。
- [x] M3 Step 7：iOS CloudKit 同步接入（2026-11-27） `#ios-v1` `#cloudkit`
  见 [TODO-sync](TODO-sync) P4 记录（`af38e25`、`ebe3df7`）。未登录 Apple ID 的模拟器启动不崩溃并正确提示「iCloud 同步：未登录」（截图 `shots/step7/`）。
- [x] M3 Step 8a：iOS App 图标、自动签名、生产 entitlements 与打包脚本（2026-11-27） `#ios-v1`
  生成常规/深色/着色三变体 App 图标（`scripts/make-icon.swift --ios`），`Project.swift` 接入主 App 与 `JournalControl` 扩展自动签名、Debug/Release 区分 CloudKit Development/Production 与推送环境、打包隐私清单与 arm64 要求（`533212c`）；新增 `scripts/package-ios.sh` 自动归档导出并校验 `.ipa`，加 `--upload` 从干净工作区上传 App Store Connect（`1af95a1`）。
- [x] 按 Mac 版样式制作 iPhone、iPad 双语商店截图，并备齐上架文案与审核材料 `medium` `#ios-v1` `#release`
  已按当前版本重拍 iPhone 6.9 英寸和横屏 iPad 13 英寸的中英文截图，各 5 张，原图与商店成图分别保存。`scripts/ios-screenshots.py --frame-only` 可直接重排。商店文案、审核试用步骤及提交清单见 `appstore/`（`4da2588`）。
- [x] 修正翻页时的平移动画和打开搜索结果后的键盘收起 `high` `#ios-v1`
  已将前进、后退与横向拖动统一为整排页面平移。搜索时可点「收起键盘」，打开结果也会收起键盘，返回时保留搜索词。横屏 iPad 和竖屏 iPhone 已通过 UI 回归测试，覆盖手动收起、选择结果、按钮前进后退和双向拖动（`136285f`）。

</details>

## 排期与发布

待办：[TODO-release](TODO-release)（未完成 1 / 已完成 8） · 文档：[下一阶段排期：1.0 → 同步 → Linux → iOS → 浏览器](Release-Plan) · [截图脚本提速](Screenshot-Speed)

### 进行中 · Now

- [ ] Mac App Store 正式版上架（由维护者明确确认后执行） `medium` `#release` `#manual`
  在维护者明确确认之前，不增加 App Store build ID、不上传、不送审，也不自动上架。
  带 CloudKit 的 Mac App Store 版同时是 iOS v1 的发布门槛（见 [Release-Plan](Release-Plan) §3.11、[iOS §8](iOS-Cross-Platform)）。

<details>
<summary>已完成记录（5 项）</summary>

- [x] 截图脚本提速 `medium` `#tooling`
  只做时间优化，不做无头截图。计划与实测见 [Screenshot-Speed](Screenshot-Speed)。
  - [x] macOS：shot.idle 按动画结束截图，去掉固定等待
    见 [Screenshot-Speed](Screenshot-Speed) §2.1。
  - [x] iOS：少截帧（3 帧稳定、无光标不补拍）、相同构建不重装
    见 [Screenshot-Speed](Screenshot-Speed) §2.2。
  - [x] iOS：每个设备 × 语言一台模拟器，并行截
    见 [Screenshot-Speed](Screenshot-Speed) §2.3。
- [x] 官网改版：现代化首页（全平台、定价、GitHub Star、iCloud 同步） `medium` `#website`
  按设计系统 https://claude.ai/artifact/Levn6g7FqkZR4ixoQyrfVD 实现 website/：Hero 设备组合、全平台卡片、功能 bento、定价（Mac/iOS 同价 $4.99 早鸟，成熟后 $9.99；App Store 版含 iCloud 同步）、GitHub Star、FAQ、页脚；下载/隐私/条款页同步换样式。
- [x] M0 1.0.0 桌面三端验收结案（2026-11-26） `#m0` `#release`
  [PR #10](https://github.com/wesleyel/flowie/pull/10) [CI](https://github.com/wesleyel/flowie/actions/runs/45779682788) 通过，三端独立测试库验收结案，`BASELINE` 冻结为 5、`MIGRATIONS` 保持为空：
  - macOS（Apple Silicon 实机）：首启教程、编辑排序、确定性日记、星标、软删除与恢复、撤销/重做、重启持久化、永久删除取消/确认、过新库横幅不插教程、旧 RC 库保留原数据。未覆盖中文输入法、拖拽及文件对话框。
  - Windows 11 ARM64（UTM 运行 x64，CI 包 `711bc26`）：GUI 启动正常（DirectX 着色器崩溃不再复现）、首启教程、MCP 命名管道、编辑/嵌套/排序、日记、软删除与重启持久化通过；原生 Windows ARM64 不在 1.0 范围。
  - Ubuntu 24.04 LTS ARM64（UTM，`ebee55c`）：tar.gz 与 AppImage 启动、教程、编辑排序、日记星标、废纸篓、重启、过新库保护、MCP 读写、嵌套 GNOME Wayland 窗口按钮与 IBus 组字上屏通过。
- [x] 1.0.0 合并、GitHub Release 与 Homebrew 发布（2026-11-26） `#m0` `#release`
  PR #10 [最终 CI](https://github.com/wesleyel/flowie/actions/runs/45786047957) 通过并合并到 `main`（`6fb0dbe`），官网已从 `main` 部署。
  推送 `v1.0.0` 标签由[发布工作流](https://github.com/wesleyel/flowie/actions/runs/45788358082)在三端包与冒烟测试通过后公开 GitHub Release 并更新 Homebrew（Homebrew 跟随最新已发布版本，含 RC）。
- [x] 1.0.1 发布与长文档滚动/性能/格式兼容加固（2026-11-26–27） `#release`
  发布 `v1.0.1`（`ef4cfc4`）：补齐长文档全行高度映射滚动条（`4fce593`、`50ed36a`、`6f9e7f3`）、大子树无动画折叠（`0c18515`）、大纲性能与内存基准（`071312d`）、数据库格式快照与 `min_reader` 兼容性 CI 检查（`035a6df`、`0203ce9`、`2fedd46`、`3627bca`、`1ffc0b9`）及 App Store 开源声明 `CDLA-Permissive-2.0` 修复（`703c15c`）。

</details>

## 按节点同步

待办：[TODO-sync](TODO-sync)（未完成 3 / 已完成 10） · 文档：[按节点同步：分层设计与核心规范](Per-Node-Sync)

### 进行中 · Now

- [ ] 打包上线带 iCloud 的 Mac App Store 版 `high` `#cloudkit` `#manual`
  使用新的带 `iCloud.flowie.spokey.cn` 容器的 Mac App Store profile 打包上架，满足 iOS v1 发布门槛（见 [iOS §8](iOS-Cross-Platform)）。
  2026-11-28 决定：不撤回审核中的 Mac App Store 1.0.0（不带 iCloud），等它过审上架后，再把带 iCloud 的版本作为 **1.1.0** 单独送审。理由：iCloud 尚未真机验证（iPad 收不到图片 Blob 正在排查），撤回会重新排队，首审塞进 iCloud 权限、同步与数据库迁移风险更高；1.0.0 → 1.1.0 升级时迁移会自动备份。顺序：1.0.0 过审 → 修好 iPad 图片同步并完成 sync:4 真机实测 → 版本号改 1.1.0、整理 CHANGELOG、`scripts/package-appstore.sh` 送审 → 1.1.0 上线后 iOS 送审。
  2026-11-28 Mac 1.1.0 (279) 已传 Mac TestFlight（VALID，Internal 组可装），连 CloudKit Production，用于和 iOS TestFlight 版做 Mac↔iPhone 实测。首次上传被 App Store Connect 以 90046 拒收：发行 profile 的 `icloud-container-environment` 允许 Production 与 Development，签名里不写这个键会被当成空值；`cf37347` 让 `package-appstore.sh` 在 App Store 构建里显式写 `Production`。

### 长期 · Later

- [ ] iCloud 图片文件同步（新增 `Blob` CKRecord，目标 iOS 1.0.1 / 2027-01-15，Mac 与 iOS 同时发） `medium` `#cloudkit` `#p5`
  当前 iCloud 仅同步文本与元数据，另一端图片显示占位图；后续新增只增的 `Blob`（`CKAsset`）记录类型部署到 CloudKit。Production schema 只能增加不能删除，字段要一次定好；`CKAsset` 不能放进 `encryptedValues`；blob 先于节点上传由引擎 `next_saves` 保证；iOS 只需要下载端（不能插入图片）。约 4–5 天。
  2026-11-28 代码已完成（main 71de3c5、21e0704），等待手动步骤后才能勾选：① 用开发签名的 build 在 Development 环境保存一次 Blob，生成 schema；② 在 CloudKit Dashboard 把以下内容部署到 Production：记录类型 `Blob`（recordName = `flowie_sync::blob_name`，即 `<sha256>.<ext>`），字段 `file` Asset、`width` Int(64)、`height` Int(64)、`mime` String，均为普通字段、无需索引（见 docs/sync.md「CloudKit schema」）；③ Mac→iPhone 真机测试：图片先于条目上传、iPhone 上占位图换成图片且页面不跳。注意：本版之前已经同步过的图片条目不会补传文件，只有条目再次发送（编辑、重新登录、换账户、首次启用 iCloud）时才上传。Blob 删除照旧忽略，不做 GC。
  2026-11-28 ①② 已完成：Mac 开发签名版（`8923852`）在 Development 上传图片生成 `Blob`，已部署到 Production（`file` ASSET，`width`/`height` INT64，`mime` STRING；Dashboard 自动加的 QUERYABLE/SORTABLE/SEARCHABLE 索引无害）。只剩 ③ Mac→iPhone 真机测试。
  2026-11-28 iPad 收不到 Blob 已修（main fe4de43）：iPad 增量 fetch 拿到了「带」条目但文件没留下，根因未能复现确认（当时没有日志；iPad 上的 build 已含 Blob 代码，全量 fetch 和新装 iPhone 都正常，怀疑 CKSyncEngine 增量/后台 fetch 交来的 `Blob` 没带下载文件，被静默丢弃，change token 越过后不会再来）。修法：每次 fetch 结束后向 iCloud 按名补取「条目引用、本机却没有」的图片（`NativeSync::missing_files` → `CKDatabase.records(for:)`），Mac 同样生效；每个收发的 `Blob` 都写 os_log（subsystem `flowie.spokey.cn`，category `icloud`），Debug 版另写 App Group 里的 `sync-debug.log`（256 KB 轮转）。iPad 真机已验证：图片落到 `flowie.sqlite.images/77/…jpg`，`blobs` 有 258×258 一行，按名补取路径也在真机上走通。下次再丢文件，看日志里的 `fetched Blob …:` 一行即可定位。
  2026-11-28 iPhone Air 全新安装首次同步：Mac 上加的图片（「带」）正常下载并显示 ✅。iPad（加图前已在同步、增量收到该条）却没有存下文件，排查中。
- [ ] 同步 P5 增强项（按需排期） `low` `#p5`
  候选项：以 `sync_base` 为共同祖先的三方文本合并（diff3）、自建端到端加密（E2EE，信封已预留 `enc` 字段）、Docker 镜像与对外自建部署文档、服务端 blob GC、分享包导入状态（`imports`）同步、共享子树（独立 zone）、文件夹 driver。

<details>
<summary>已完成记录（10 项）</summary>

- [x] Mac + iPhone 真机 Development 环境 CloudKit 联调 `high` `#cloudkit` `#manual`
  前提：完成 Apple 开发者后台 App Group / 扩展 App ID 配置（见 [TODO-ios](TODO-ios)）；Mac 端已支持 `scripts/package-appstore.sh --dev`（`3c8f02e`）打开发签名包对接 CloudKit Development。
  验收矩阵：首次同步、两边同时编辑、离线后合并、同一天日记只有一页、换账户重发；验证 Mac 端静默推送与每分钟轮询兜底。
  2026-11-27 用户在 Mac（`package-appstore.sh --dev`）与 iPad（Xcode 开发签名）上实测双向同步通过。
- [x] 在 CloudKit Dashboard 核对 schema 并部署到 Production `high` `#cloudkit` `#manual`
  核对 Development 自动生成的 schema（自定义 zone `Outline`、记录类型 `Record`、加密字段 `envelope`，完整定义见仓库 `docs/sync.md`），确认无误后部署到 Production（部署后不可删字段）。
  2026-11-27 已从 Development 删掉排查 HTTP 500 时留下的测试类型 `Probe`；Development 对 Production 的差异只剩 `Record`（`envelope ENCRYPTED STRING`），核对无误，待打磨完成后由维护者部署。
  2026-11-28 维护者确认 `Record` 已部署到 Production（`Blob` 同日部署，见下）。
- [x] M1 树语义收敛模型与推导层 P0.4b（2026-11-26） `#m1`
  独立收敛模型（`708bdf6`，`crates/flowie-core/tests/sync_model.rs`）修正了三处核心设计：`position` 带 `from` 供解环、清除使用墓碑集合、`新增优先` 仅看未删除子节点 `created`。
  P0.4b（`f96b7ea`）在 `Tree` 推导层（`index.moved`、`index.revived`）完成解环、复活与缺父节点等待，一律不写回；随后合并评审修复（`a0652ef`）。
- [x] P0.6 按字段补丁与撤销/内存优化（2026-11-26–27） `#m1`
  `tree/change.rs` 改为按字段补丁（`d10f83f`），撤销仅在字段仍等于 `after` 时写回，星标不进撤销日志。
  rebase 到 1.0.1 后补三项性能/内存优化：撤销步骤按字段合并且新建只记父节点（`92b3d2c`，五本小说导入撤销步骤降到 0.7 MB）；删除不再全量重推导（`0a28e3d`，移到废纸篓回到 2.3 ms）；未单改字段前节点共用时钟（`7e3e698`，树内存从 15.9 MB 降到 12.8 MB）。
- [x] P0.7 HLC、format 6 迁移、outbox 与带时钟墓碑（2026-11-26） `#m1`
  落地 HLC 与字段时钟、format 6 迁移（`85e7981`）、outbox 与 `purged(id, at)` 墓碑（`c917899`）、解环与复活改用 HLC（`4b4f49d`、`d1d3774`）。
  关键定案：墓碑带时钟（晚于清除时钟的写入可复活，保撤销合并与离线编辑）；`dirty_mask` 用 `hlc::Reg` 位（第 15 位 `REMOVED`）；进程 actor 存 `actor.app`（0 留给旧数据推导）。
- [x] P1 同步引擎与三设备真实 Tree 收敛测试（2026-11-26） `#m1`
  完成 `flowie-sync` 线上格式与合并（`b948ea6`）、引擎与 `MemoryServer` 三设备真实 `Tree` 收敛测试（`f2d4ed2`）、`Workspace` 作为 `RecordStore` 落盘（`70e74b7`）。
  关键定案：发送「本地 ⊔ base」防覆盖（`tests/no_overwrite.rs`）；`bases(id, etag, record)` 独立建表以保留已删除记录；仅当本地包含于已发送记录时才清 outbox。
- [x] P2 自建同步服务器与 HTTP driver（2026-11-26） `#m1`
  实现 `crates/flowie-server`、桌面 HTTP driver（`ureq`，信任系统证书）、长轮询，以及双数据库 `Workspace` 经服务器跨重启同步的端到端测试（`22d8e7c`）。
- [x] P3 桌面同步 UI、冲突副本与端到端实测（2026-11-27） `#m1`
  完成编辑中行暂存远端修改与崩溃基线补回（`9cfb865`）、双线程 `SyncDriver`（`39f6ffe`）、设置 → 同步与顶栏图标、首次同步 `VACUUM INTO` 快照、丢弃未动教程、App Store `network.client` 权限、隐私政策与 `docs/sync.md`（`d61693a`）、图片同步（`3cd3055`）、冲突副本记录（`1fd6b5d`）与找回界面（`fe4195a`）、beta 标注（`b0d6430`）、`Prefs` 偏好同步 `saved_searches`（`a8f6dc5`）、「从服务器重新开始」（`343c2a2`）及令牌输入框折行修复（`1c1d415`）。
  两台真实实例连本地服务器验证通过：仅留一份教程，MCP 写入数秒同步到另一端。
- [x] P4 CloudKit 账号侧与双端代码落地（2026-11-27） `#m2` `#cloudkit`
  账号侧：已建容器 `iCloud.flowie.spokey.cn`，App ID `flowie.spokey.cn` 已开 iCloud（CloudKit）与推送，Mac App Store profile 已重签带容器。
  代码侧：换后端时整份入 outbox 重发 + `flowie-doc::NativeSync` + 假 CloudKit 后端测试（`af38e25`）；iOS `FlowieCloudKit` 解耦为 `CloudSyncHost` 协议、`CloudController` 与静默推送（`ebe3df7`）；Mac `crates/flowie-cloudkit` + 设置页三段切换 + `package-appstore.sh` 权限注入 + x86_64 Swift 链接通过（`867d4be`）。
  已知限制：无真机与带 CloudKit 开发签名，尚未与真实 iCloud 通信；单条超 1 MB 存不上；图片暂不同步。
- [x] Mac 开发签名包与 App Store 打包修复（2026-11-27） `#m2` `#cloudkit`
  `appstore/macos/about.toml` 接受 `CDLA-Permissive-2.0` 修复 `ThirdPartyNotices.txt` 生成中断（`703c15c`）；`scripts/package-appstore.sh --dev` 支持 Apple Development 自动签名并指向 CloudKit Development 环境，供 Mac + iPhone 联调（`3c8f02e`）。

</details>

## 浏览器端

待办：[TODO-web](TODO-web)（未完成 3 / 已完成 4） · 文档：[浏览器端（M4）](Web-Client)

### 待办 · Next

- [ ] 浏览器内上传图片 `medium` `#m4` `#web`
  当前已支持显示同步过来的图片（`f000c5b`），尚未支持在浏览器端上传新图片到自建服务器。
- [ ] 浏览器内备注编辑 `medium` `#m4` `#web`
  补齐节点备注查看与编辑交互。
- [ ] 浏览器内拖动排序 `low` `#m4` `#web`
  补齐浏览器大纲拖拽重排，与桌面结构操作对齐。

<details>
<summary>已完成记录（4 项）</summary>

- [x] M4 第一步：wasm 核心与 `sqlite-wasm-rs` 联调验证（2026-11-27） `#m4` `#web`
  验证 rusqlite 0.43 通过 `sqlite-wasm-rs` 在 `wasm32` 可用（构建需 rustup llvm-tools 的 `llvm-ar`）；`flowie-core` 无 `writer-thread` 时切为逐条 inline writer，`flowie-doc` 拆分 `native` feature（`35d9abf`）；`flowie-wasm` + `web/` + `flowie-server serve --web` 在内置浏览器与桌面双向实时同步验证通过（`5c635e2`）。
- [x] M4 Web Worker 与 OPFS 持久化（2026-11-27） `#m4` `#web`
  大纲与同步迁入 Web Worker，SQLite 经 `sqlite-wasm-vfs` sahpool 持久化至 OPFS（`5810631`），实测断开服务器刷新页面数据仍在。
- [x] M4 TypeScript 界面与桌面一致键盘交互（2026-11-27） `#m4` `#web`
  页面、Worker 与 fetch driver 迁至 `web/src` 按 `wasm-bindgen` 类型检查（`1156a6f`）；支持页面缩放与地址栏后退、面包屑、折叠及 Enter / Tab / Shift-Tab / Backspace / 方向键。
- [x] M4 搜索、星标、日记、撤销、图片显示与离线 PWA 缓存（2026-11-27） `#m4` `#web`
  补齐搜索、星标、今天日记与撤销（`3073351`）、图片显示（`f000c5b`）、Service Worker 与 Web Manifest（`741b9da`）；无头 Chrome 实测停服后可离线打开 OPFS 大纲。

</details>

> 由 `to` 自动同步 · 未完成 17 项 · 已完成 78 项
<!-- to:home:end -->

## 维护约定

- **任务管理（`to` CLI）**：在主仓库任意目录直接运行 `to open` / `to ls --json` / `to show <ref>` / `to add` / `to edit` / `to done` / `to archive`（通过仓库根 `.to` 指向 `wiki`）。写入操作会自动同步 `Home.md` 与 `_Sidebar.md`。
- **新想法**：先讨论清楚，再通过 `to add` 记录到对应 scope，必要时补设计文档。除非明确说要做，否则只记录不实现。
- **页面命名**：设计页用英文首字母大写加连字符（如 `Per-Node-Sync`），建好后不改名以保持 GitHub Wiki URL 与代码 `wiki: Page §n` 注释稳定；页面间用 `[文字](Page-Name)` 链接（不带 `.md`）。
- **归档**：已完成的阶段性任务保留在各 scope 的 `已完成 · Done` 折叠区中，定期用 `to archive` 归入 `Archive.md`；已完成的功能设计页移入 `archive/` 保留。
- **提交方式**：在 `wiki/`（Wiki 本地克隆，主仓库 `.git/info/exclude` 忽略它及本地 `.to`）里提交并推送；`_private/` 仅留本地，绝不推送。新 clone 主仓后可运行 `scripts/setup-wiki.sh` 一键初始化。
