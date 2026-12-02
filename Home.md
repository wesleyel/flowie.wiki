# Flowie 路线图

> This wiki is Flowie's roadmap and design notes, written in Chinese and kept by the developer. Ideas and feedback are welcome in [Discussions](https://github.com/wesleyel/flowie/discussions); what shipped is in the [changelog](https://github.com/wesleyel/flowie/blob/main/CHANGELOG.md).

这个 Wiki 是 Flowie 路线图和设计记录的唯一来源：按领域分片存放于嵌套目录（`release/`、`sync/`、`ios/`、`web/`、`desktop/`、`archive/`），任务状态由 `to` CLI 维护并自动同步至本页和侧栏。已发布的改动以 [CHANGELOG](https://github.com/wesleyel/flowie/blob/main/CHANGELOG.md) 为准，建议和反馈请发到 [Discussions](https://github.com/wesleyel/flowie/discussions)。

<!-- to:home:start -->
## 桌面端、Linux 与用户反馈

待办：[TODO-desktop](TODO-desktop)（未完成 4 / 已完成 5） · 文档：[反链条目：行内样式、隐藏当前页链接、长条目折叠](Backlink-Entries) · [用户反馈汇总](Feedback) · [Linux 版（预览）](Linux)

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
<summary>已完成记录（5 项）</summary>

- [x] 修复 Linux X11/Openbox 下永久删除确认框英文风险说明裁切 `low` `#linux`
  2026-11-28 修复（601e47a）：Linux 上用 cx.set_prompt_builder 换成 Flowie 自己的 sheet（ui/prompt.rs），文字在 400px 内换行，跟随主题；GPUI 兜底框固定 288px 且说明不换行。Mac 上强制开启渲染核对过；Linux 真机待下次验收。
- [x] 修复 Linux AppImage 缺少 libxkbcommon-x11 动态库 `low` `#linux`
  2026-11-28 实现（6c8bcef）：bundle-linux.sh 用 ldd 找到构建机上的三个库拷进 usr/lib，patchelf --force-rpath 设 $ORIGIN/../lib（libxkbcommon-x11 设 $ORIGIN）；linux-deps.sh package 补 patchelf；release.yml 解包 AppImage 用 ldd 校验三个库都来自包内。待手动触发 Desktop Packages 或下次发版验证。
- [x] 图片支持 SVG、caption 开头删除转为普通节点、文本中插入图片转为图片节点 `medium` `#image`
- [x] 支持 PageUp/PageDown/Home/End 导航及 Shift+End 等选区快捷键 `medium` `#editor`
- [x] 设置页重设计：分类侧栏 + 搜索、分组卡片行、设置组件（PR #31） `medium` `#settings` `#ui`
  参考：侧栏顶部搜索设置，按分类分组（选项 / 集成），图标 + 名称，选中为灰色填充；右侧内容为分组卡片，每行左侧标题+说明、右侧控件，行间分隔线。
  组件放在 flowie-ui：SettingsGroup、SettingRow、NavItem、Switch，替换 SettingField。

</details>

## iOS 原生版与跨平台

待办：[TODO-ios](TODO-ios)（未完成 4 / 已完成 14） · 文档：[iPad 双栏滑动页面](Sliding-Panes) · [iOS 原生版与跨平台解耦](iOS-Cross-Platform)

### 进行中 · Now

- [ ] iOS 真机实测、TestFlight 与 App Store 上架 `high` `#ios-v1` `#manual`
  App 图标、自动签名、生产 entitlements 与 `scripts/package-ios.sh` 打包脚本已完成（`533212c`、`1af95a1`），本地已备中英文商店文案与截图草稿（`appstore/fastlane/ios/`）。
  2026-11-28 已传 TestFlight：iOS 1.1.0 (276，`a77ac15`) 与 (278，`2b454f8`)，均 VALID、Internal 组可装（看到全部构建），出口合规已免（`ITSAppUsesNonExemptEncryption=false`），2027-02-25 过期。同日 Mac 1.1.0 (279，`cf37347`，带 iCloud Production) 也进了 Mac TestFlight，可以在 Production 环境测 Mac↔iPhone/iPad。
  剩余：用 TestFlight 版真机实测（Production iCloud：iPhone↔iPad、Mac↔iPhone，见 [TODO-sync](TODO-sync)；TestFlight 版设置里要显示自建同步）、核对并提交商店元数据与截图、满足 [iOS §8](iOS-Cross-Platform) 门槛（带 CloudKit 的 Mac App Store 版已上线）后正式上架。外部测试另需填 Test Information（Beta 描述、反馈邮箱、隐私政策 URL、审核联系人）并过 Beta App Review，目前全空，只做内部测试可不填。
  定价与地区安排见本地私有笔记 `_private/iOS-Launch.md`（不公开推送）。
  分享扩展（`8923852`）待真机实测：从 Safari、备忘录分享网页与文字，App 在前台（iPad 分屏）时即时导入、在后台时回到前台导入。
  2026-11-28：iOS 1.1.0 (301) 与 Mac 1.1.0 同日重新提交（WAITING_FOR_REVIEW，过审自动发布）；之前的 292 已撤回。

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
<summary>已完成记录（1 项）</summary>

- [x] App Store 审核合规修补（Mac 1.1.0 + iOS 1.1.0 送审前） `high` `#ios-v1` `#appstore`
  2026-11-28 完成（74d6b2b..2b705b9）。Mac 1.0.0 与 iOS 1.1.0(292) 撤回；Mac 1.1.0 (301) 与 iOS 1.1.0 (301) 同日重新提交，WAITING_FOR_REVIEW，过审自动发布。
  - [x] 隐私清单补 DiskSpace（E174.1），两个 appex 打包并校验 PrivacyInfo
  - [x] iOS 设置页同步文案「这台 iPhone」改为「本设备」，「与 Mac 同步」改为「在设备间同步」
  - [x] iOS 设置 → 关于：补 Support、Terms of Use、开源组件声明（打包 ThirdPartyNotices.txt）
  - [x] Mac 1.1.0 商店描述、更新说明、审核备注写明 iCloud / 自建服务器同步；iOS 审核备注说明图片
  - [x] 官网 privacy.md 补 iOS / iCloud 删除数据；terms.md 与页脚覆盖 Mac、iPhone、iPad
  - [x] 演示大纲去掉 Android / 安卓，重拍 iOS 商店截图与官网图
  - [x] fastlane 补 ios check / submit lane

</details>

## 排期与发布

待办：[TODO-release](TODO-release)（未完成 1 / 已完成 0） · 文档：[下一阶段排期：1.0 → 同步 → Linux → iOS → 浏览器](Release-Plan) · [截图脚本提速](Screenshot-Speed)

### 进行中 · Now

- [ ] Mac App Store 正式版上架（由维护者明确确认后执行） `medium` `#release` `#manual`
  在维护者明确确认之前，不增加 App Store build ID、不上传、不送审，也不自动上架。
  带 CloudKit 的 Mac App Store 版同时是 iOS v1 的发布门槛（见 [Release-Plan](Release-Plan) §3.11、[iOS §8](iOS-Cross-Platform)）。

## 按节点同步

待办：[TODO-sync](TODO-sync)（未完成 3 / 已完成 0） · 文档：[按节点同步：分层设计与核心规范](Per-Node-Sync)

### 进行中 · Now

- [ ] 打包上线带 iCloud 的 Mac App Store 版 `high` `#cloudkit` `#manual`
  使用新的带 `iCloud.flowie.spokey.cn` 容器的 Mac App Store profile 打包上架，满足 iOS v1 发布门槛（见 [iOS §8](iOS-Cross-Platform)）。
  2026-11-28 决定：不撤回审核中的 Mac App Store 1.0.0（不带 iCloud），等它过审上架后，再把带 iCloud 的版本作为 **1.1.0** 单独送审。理由：iCloud 尚未真机验证（iPad 收不到图片 Blob 正在排查），撤回会重新排队，首审塞进 iCloud 权限、同步与数据库迁移风险更高；1.0.0 → 1.1.0 升级时迁移会自动备份。顺序：1.0.0 过审 → 修好 iPad 图片同步并完成 sync:4 真机实测 → 版本号改 1.1.0、整理 CHANGELOG、`scripts/package-appstore.sh` 送审 → 1.1.0 上线后 iOS 送审。
  2026-11-28 Mac 1.1.0 (279) 已传 Mac TestFlight（VALID，Internal 组可装），连 CloudKit Production，用于和 iOS TestFlight 版做 Mac↔iPhone 实测。首次上传被 App Store Connect 以 90046 拒收：发行 profile 的 `icloud-container-environment` 允许 Production 与 Development，签名里不写这个键会被当成空值；`cf37347` 让 `package-appstore.sh` 在 App Store 构建里显式写 `Production`。
  2026-11-28：Mac App Store 1.0.0 撤回，带 iCloud 的 1.1.0 (301) 已提交审核（WAITING_FOR_REVIEW，过审自动发布）。

### 长期 · Later

- [ ] iCloud 图片文件同步（新增 `Blob` CKRecord，目标 iOS 1.0.1 / 2027-01-15，Mac 与 iOS 同时发） `medium` `#cloudkit` `#p5`
  当前 iCloud 仅同步文本与元数据，另一端图片显示占位图；后续新增只增的 `Blob`（`CKAsset`）记录类型部署到 CloudKit。Production schema 只能增加不能删除，字段要一次定好；`CKAsset` 不能放进 `encryptedValues`；blob 先于节点上传由引擎 `next_saves` 保证；iOS 只需要下载端（不能插入图片）。约 4–5 天。
  2026-11-28 代码已完成（main 71de3c5、21e0704），等待手动步骤后才能勾选：① 用开发签名的 build 在 Development 环境保存一次 Blob，生成 schema；② 在 CloudKit Dashboard 把以下内容部署到 Production：记录类型 `Blob`（recordName = `flowie_sync::blob_name`，即 `<sha256>.<ext>`），字段 `file` Asset、`width` Int(64)、`height` Int(64)、`mime` String，均为普通字段、无需索引（见 docs/sync.md「CloudKit schema」）；③ Mac→iPhone 真机测试：图片先于条目上传、iPhone 上占位图换成图片且页面不跳。注意：本版之前已经同步过的图片条目不会补传文件，只有条目再次发送（编辑、重新登录、换账户、首次启用 iCloud）时才上传。Blob 删除照旧忽略，不做 GC。
  2026-11-28 ①② 已完成：Mac 开发签名版（`8923852`）在 Development 上传图片生成 `Blob`，已部署到 Production（`file` ASSET，`width`/`height` INT64，`mime` STRING；Dashboard 自动加的 QUERYABLE/SORTABLE/SEARCHABLE 索引无害）。只剩 ③ Mac→iPhone 真机测试。
  2026-11-28 iPad 收不到 Blob 已修（main fe4de43）：iPad 增量 fetch 拿到了「带」条目但文件没留下，根因未能复现确认（当时没有日志；iPad 上的 build 已含 Blob 代码，全量 fetch 和新装 iPhone 都正常，怀疑 CKSyncEngine 增量/后台 fetch 交来的 `Blob` 没带下载文件，被静默丢弃，change token 越过后不会再来）。修法：每次 fetch 结束后向 iCloud 按名补取「条目引用、本机却没有」的图片（`NativeSync::missing_files` → `CKDatabase.records(for:)`），Mac 同样生效；每个收发的 `Blob` 都写 os_log（subsystem `flowie.spokey.cn`，category `icloud`），Debug 版另写 App Group 里的 `sync-debug.log`（256 KB 轮转）。iPad 真机已验证：图片落到 `flowie.sqlite.images/77/…jpg`，`blobs` 有 258×258 一行，按名补取路径也在真机上走通。下次再丢文件，看日志里的 `fetched Blob …:` 一行即可定位。
  2026-11-28 iPhone Air 全新安装首次同步：Mac 上加的图片（「带」）正常下载并显示 ✅。iPad（加图前已在同步、增量收到该条）却没有存下文件，排查中。
- [ ] 同步 P5 增强项（按需排期） `low` `#p5`
  候选项：以 `sync_base` 为共同祖先的三方文本合并（diff3）、自建端到端加密（E2EE，信封已预留 `enc` 字段）、Docker 镜像与对外自建部署文档、服务端 blob GC、分享包导入状态（`imports`）同步、共享子树（独立 zone）、文件夹 driver。

## 浏览器端

待办：[TODO-web](TODO-web)（未完成 0 / 已完成 17） · 文档：[浏览器端（M4）](Web-Client)

_当前无未完成事项。_

<details>
<summary>已完成记录（17 项）</summary>

- [x] 共享接口：`flowie-ffi` 的 `Outline` 门面下沉到 `flowie-doc`，ffi 与 wasm 只做绑定 `high` `#web` `#web-p0` `#refactor`
  见 [Web-Client](Web-Client) §3.1 第 3 条。平台无关部分（`page_packed`、`enter`、`backspace_at_start`、`toggle_format`、`markup`、`move_*`、`drop_*`、`backlinks`、`quick_find`、`link`、`trashed`/`restore`、`journal_*`、`saved_searches`、`expand_to_level`、`hide_completed`、同步泵）移到 `flowie_doc::api`，UTF-16 偏移不变；`flowie-ffi` 的单测随之迁移，`scripts/ffi-swift-smoke.sh` 与 `scripts/wasm-check.sh` 都要过。
  2026-11-28 完成（da2f75d、dfd642a、4415608）：`flowie_doc::api`，ffi 用 uniffi remote 类型，Swift 接口不变；wasm 暴露全部方法（JSON 结果，UTF-16 偏移）。
- [x] 前端工程：引入轻量框架与打包工具，按功能拆模块 `high` `#web` `#web-p0`
  建议 Preact + Signals + Vite（开工前定稿）。保留类型化的 Worker RPC（`protocol.ts`），由 wasm 绑定生成或校验接口类型；`scripts/build-web.sh` 改走打包工具，Service Worker 缓存清单由构建生成；CI 加 `web` 类型检查与构建。
  2026-11-28 完成（0774e8b、3795840）：Preact 11 + @preact/signals + Vite 8，按 core/worker/state/outline/chrome 拆分；构建生成 sw.js 缓存清单；改为 `flowie-server serve --web web/dist`；CI 新增 web job。
- [x] 本地优先：无 token 也能用，同步在设置里开关 `high` `#web` `#web-p0` `#sync`
  `Outline::open` 不再要求 `remote`，运行中可开关同步、换服务器（默认当前站点）。对齐桌面 Settings → Sync：关闭 / 自建服务器、状态框（最新与时间、同步中、失败原因）、顶栏同步图标、冲突副本（恢复为 bullet / 忽略）、从服务器重来、首次同步前快照、新设备不把未改动的教程并进去。
  持久化：现在未调用 `navigator.storage.persist()`，OPFS 属 best-effort 存储，存储紧张时可能被清；Safari 对未安装的站点 7 天无交互会清脚本可写存储。本地优先后大纲可能只在浏览器里，必须申请持久化，并在设置里显示状态与导出提醒。
- [x] i18n 与外观：复用桌面 `locales/*.json`，主题、强调色、内容宽度 `medium` `#web` `#web-p0`
  文案走同一份 `en.json` / `zh-CN.json`（缺键检查纳入 `cargo test -p flowie-app i18n` 或 web 自己的检查）；语言默认跟随浏览器。主题 system / light / dark、强调色、窄 / 中 / 全宽（⌃⌘W 循环），视觉对齐桌面 macOS 风格。
- [x] 富文本行：渲染 markup，编辑行显示源码 `high` `#web` `#web-p1`
  `**粗**`、`*斜*`、`~~删~~`、`` `码` ``、`==高亮==`、`{red}颜色{/}`、`[label](url)`、`flowie:` 链接、裸 URL、`#tag`、`@mention`、日期（点击搜同日期 bullet）、行内与块数学（KaTeX，编辑时在行下预览）。标记符只在正在编辑的行显示，用 `markup` runs 渲染。
- [x] 键盘编辑对齐桌面 `high` `#web` `#web-p1`
  Enter 在光标处拆分（`keys::enter`）、行首 Backspace 合并到上一行、Shift-Enter 编辑 / 离开备注（含原「备注编辑」待办）、⌘Enter 完成、⌘↑/⌘↓ 折叠展开、⌃1–4 / ⌃0 层级、⌘⇧↑/↓ 移动、⌘⇧Backspace 删除、方向键跨行保持列、⌘⌥↑/↓ 页首页尾、撤销重做后恢复光标（`Outcome` 的 caret）。
- [x] 块类型、`/` 命令菜单、格式快捷键与格式菜单、#/@ 补全 `high` `#web` `#web-p1`
  H1–H3、正文、待办、编号、引用、代码块、图片；⌘⌥0–8；`/`（含中文输入法的 `、`）菜单：块类型、颜色、高亮、数学、日期、链接、镜像、移动；⌘B ⌘I ⌘E ⌘M ⌘K ⌘⇧Y（`toggle_format`）；选中文字时的浮动格式菜单；`#` / `@` 补全。注意输入法组字期间不触发。
- [x] 选择模式、剪贴板与拖动排序 `medium` `#web` `#web-p1`
  Esc 选整条，Shift-↑/↓ 与拖过多行扩展，批量缩进、移动、完成、删除；复制粘贴多行与 Markdown / 纯文本子树互转（对齐 `outline/clipboard.rs`）；拖动重排（`drop_place` / `drop_bullet`，含多选，原「拖动排序」待办）。
- [x] 镜像、链接到 bullet、反链、移动到… `medium` `#web` `#web-p1`
  ⌘⌥M 镜像（两处同步编辑）；⌘⇧K 或 `[[` 链接到 bullet 或在 Home 新建页；页底反链；⌘⇧M 移动到已有 bullet 或 Home 新页。
- [x] 导航：前进后退、⌘P 跳转、页内搜索、已存搜索、星标、隐藏已完成 `medium` `#web` `#web-p2`
  鼠标侧键与 ⌘⌥← / ⌘⌥→ 前进后退并恢复搜索与滚动位置；⌘[ / ⌘] / ⌘⇧H；⌘P 跳转（星标、已存搜索、任意 bullet、无匹配时在 Home 新建页）；⌘F 搜索、⌘G / ⌘⇧G 跳匹配、保存搜索；⌘⇧S 星标；⌘O 隐藏已完成；页面标题行（zoom title）可编辑。
- [x] 日记、日历与废纸篓 `medium` `#web` `#web-p2`
  ⌘⇧D 今天、前一天 / 后一天；⌘⇧C 日历（点日打开日记页，⌥点列出该日期的 bullet）；废纸篓页面（列出、恢复、30 天后清理）。
  2026-11-28 完成：日历弹窗按月浏览并标记已有日记；选择日期打开日记，⌥ 点击按 date:YYYY-MM-DD 搜索；⌘⇧D 打开今天、⌘⇧←/→ 切换相邻日记；⌘⇧C 打开日历；顶栏废纸篓可恢复条目，读取时清理 30 天前数据。cd web && npm run check && npm run build、cargo test -p flowie-doc --locked、scripts/wasm-check.sh 通过。补充 web/src/outline/rich.css 修复此次未提交 web 行渲染引用的缺失样式表。
- [x] 导入导出与 `.flowie` 分享包 `medium` `#web` `#web-p3`
  文件选择器与拖入导入 OPML / Markdown / 文本（Workflowy 导出可用，可多选）；导出 OPML / Markdown / 纯文本（选中或整页）为下载文件；`.flowie` 包预览、Import a Copy / Update（三方合并，预览期间大纲变化时刷新对照）与导出（含附件）。⌘⇧I / ⌘⇧E。
  2026-11-29 完成：顶栏 ⇅ 与 ⌘⇧I（直接弹文件选择）/ ⌘⇧E 打开「导入与导出」；选择或拖入的文件放到当前页面末尾；导出当前页面（未在页面内时为主页）为 Markdown / 纯文本 / OPML / `.flowie`。分享包预览后按桌面逻辑导入（首次保留 ID，已导入过则为新 ID 副本）或更新（冲突逐条显示「你的 / 分享包」并选择），提交前若大纲已变则刷新对照并提示。未做：选中多条导出（web 暂无多选）、导出对话框的标题 / 描述 / 作者、分享包图片（wasm 无 `image_dir`，随 web:13 处理）。`flowie-wasm` 新增 `import_export_and_packages` 测试；`scripts/wasm-check.sh`、`npm run check`、`scripts/build-web.sh` 通过。
- [x] 图片：上传、粘贴、拖入，本地模式存图 `medium` `#web` `#web-p3`
  含原「浏览器内上传图片」待办。`ImageDir` 在 wasm 上不能用 `std::fs`：本地模式改存 OPFS 或 SQLite blob，同步模式上传到 `/v1/blobs/` 并在 bullet 之前送出；离线时排队。
  2026-11-29 完成：图片文件存在 worker 的 OPFS `images/` 目录（按内容命名，同步访问句柄写入；无 OPFS 时放内存），Rust 只记 `blobs` 元数据（`stage_image` → `insert_images`，一次撤销，与桌面同样的插入位置：空 bullet 直接变图片，否则插在其后，否则页尾）。粘贴、拖到 bullet 上（插在其后）或拖到列表空白处（页尾）、斜杠菜单 Image 选择文件。同步：`next_saves` 的 body 先经 `save_images` 列出图片，HEAD 不在服务器就 PUT，再发 modify，失败则整批随退避重试（离线排队）；显示时本地没有就从服务器取，校验名字后存入 OPFS。分享包导出带图（`Package::export_with` 读调用方给的文件），导入前先把包里的图存好。未做：图片垃圾回收、点击放大预览、调整大小。`flowie-wasm` 新增 `images_are_staged_inserted_synced_and_packaged` 测试。
- [x] 设置页与教程大纲 `medium` `#web` `#web-p3`
  通用（语言）、外观（主题、强调色、宽度）、快捷键（点选重绑、`+` 加键盘或鼠标侧键绑定、录制时 Backspace 删除，浏览器拦不住的组合键给替代键）、同步（见 web:3）、关于（版本、官网、GitHub、开源声明）；没有菜单栏，用顶栏菜单列出全部命令与快捷键；首次打开导入 `tutorial/<locale>.md`，帮助里可再加一份。
  2026-11-29 完成：`web/src/app/keymap.ts` 一张表（id、分组、标签、默认键与桌面一致，记法相同，`flowie.keys` 存覆盖），页面命令（`app/commands.ts`）、行内按键（RowText / FormatBar）、顶栏 ☰ 命令菜单、设置 → 快捷键、教程 `{{key:…}}` 都从这里取。快捷键页：搜索、点选重录、`+` 加键、鼠标侧键、录制时 Esc 取消 / Backspace 删除、冲突标红、单条与全部恢复默认；浏览器占用的组合（⌘N/T/W/Q、⌘⌥←/→、Ctrl+Tab、⌘⇧⌫ 等）拒录并提示，桌面默认被占用的给了替代键（前进后退 ⌃⌘←/→，废纸篓 ⌘⇧⌥T）。顺带补上 ⌘↵ 完成、⌘↑/↓ 折叠展开、⌘⇧↑/↓ 移动（原为 ⌘⌥↑/↓，改为对齐桌面）、⌘⇧⌫ 删除、⌘[ / ⌘] 、⌘⇧H、⌘F、⌘⇧S、⌘O、⌘⌥↑/↓、⌘⌥I 插图等。关于页：版本与提交（构建注入）、官网、GitHub（含 star）、开源声明（`scripts/build-web.sh` 用 cargo-about 生成 Rust 部分，`web/scripts/notices.mjs` 追加 npm 包）。教程：逻辑从 `flowie-app` 移到 `flowie_doc::tutorial`（桌面同用），web 首次打开空大纲时加到首页顶部（不进撤销），命令菜单「帮助 → Flowie 教程」加到末尾；首次同步若服务器已有数据，未改动的教程不上传（`discard_tutorial`）。`npm run check` 新增 `check-keys.mjs`（教程用到的键都在 keymap 里）。未做：教程里提到的菜单栏、MCP 等桌面专有内容仍按原文显示；未在 web 实现的命令（镜像、链接到、块类型切换等）只提供提示文字，不在列表里。
- [x] 虚拟滚动与增量渲染 `medium` `#web` `#web-p3` `#perf`
  替换现在的整页重绘：按行增量更新、只渲染可见行（对齐桌面 `heights` 的行高缓存），收到同步改动时不打断正在编辑的行，大纲上万行时滚动与输入不卡。
  2026-11-29 完成：超过 300 行的页面只画窗口上下 800px 内的行，其余用占位撑高；行高按 bullet（图片行另加图片名）测量后缓存，未画过的按 30px / 图片尺寸估算，二分查找可见范围；正在输入的行始终保留（不在范围内时放在占位旁的屏外位置）；`pendingFocus` 指向未画的行时先滚过去再聚焦。行组件已按字段 memo，刷新只重画变了的行。同步改动不再在输入时整体跳过（原来会一直不显示到下次操作），改为照常刷新，编辑中的行由 worker 暂存来自服务器的改动、RowText 不覆盖其文字。拖放的下方行深度改从 `rows` 取（长页面里 DOM 兄弟可能未画）。观察：`import_text` 随行数超线性增长（debug wasm 2k 行 1.3s、10k 行 31s；release 10k 行 1.7s），大文件导入可能需要单独排查；每次刷新仍是整页 JSON（release 1 万行约几十毫秒），按 `changed_ids` 局部取行留待需要时再做。
- [x] 官网链接与 GitHub stars `low` `#web` `#web-p3`
  关于页与顶栏放官网链接和 GitHub 仓库 star 数（GitHub API，缓存，离线或失败时只显示链接不显示数字）。
  2026-11-29 完成（随 web:14）：`web/src/core/github.ts` 每 6 小时最多请求一次 GitHub API，结果存 localStorage，离线显示上次的数字，从未取到时只显示链接；顶栏与关于页都有。
- [x] 测试、CI、文档与静态托管 `medium` `#web` `#web-p4`
  端到端测试（键盘编辑、输入法组字、同步、离线重开）；扩充 `scripts/wasm-check.sh`；CI 构建 web；更新 `docs/sync.md`、`docs/building.md`、`docs/usage.md` 的浏览器部分；确定静态托管地址（需 HTTPS，OPFS 要安全上下文）与 Service Worker 更新提示；核对浏览器兼容（Safari、Firefox、Chromium 的 OPFS sahpool）。
  2026-11-29 完成（f9e9823）：
  - **端到端与单测**：新增 Playwright 套件（`web/playwright.config.ts`、`web/e2e/`）：覆盖新大纲教程星标、键盘编辑（Enter / Tab / Shift-Tab / `/` 块类型 / 完成 / 撤销，含 `caret.ts` 焦点切换期间的按键暂存重放）、输入法组字（CDP IME）、快捷键重绑（`useLayoutEffect` 修复录制竞态）、OPFS 重载与 Service Worker 离线重开、以及 `/flowie/app/` 子路径纯静态站点与 `flowie-server` 之间的跨源实时同步与未改动教程自动丢弃。`crates/flowie-wasm/tests/node.rs` 扩充 `set_kind` 与冲突副本（`lost` / `restore_lost`）共 13 项测试。
  - **静态托管与跨源同步**：`pages.yml` 构建 `web/dist` 并发布至 `https://wesleyel.github.io/flowie/app/`（官网导航、平台卡片、下载页、页脚及中英文 README 顶部均加醒目入口）；产物用相对路径（`base: "./"`、`sw.js` 修正 `.wasm` MIME、后台安装新版本后底部弹 `UpdateToast` 提示手动重载），可部署于任意 HTTPS 静态站点根或子路径，也可继续由 `flowie-server serve --web web/dist` 托管（开启同步时若同源 `/v1/health` 可用则自动填入当前站点）。`flowie-server` 的 `/v1/*` 新增 CORS 头与 `OPTIONS` 预检响应（`Authorization: Bearer` 鉴权无 Cookie），支持任意静态源跨源同步。
  - **收尾巡检修复**：启动时申请 `navigator.storage.persist()` 并在「设置 → 通用」显示持久化状态与 Safari 7 天导出提醒（web:3 补齐）；修复 `startOver` 未清空重建 `flowie.sqlite` 及首次同步前未拍 `before-sync` 快照（先 `opfs_reserve` 扩容槽位）；补齐 `flowie_doc::api::Outline::set_kind`、wasm 绑定与 `/`（含中文 `、`）块类型切换及样式；顶栏补官网链接（web:16）。
  - **浏览器兼容核对**：`sqlite-wasm-vfs` sahpool 在 Chromium 108+、Firefox 111+、Safari 16.4+ 的 Dedicated Worker 中均可用；Chromium 与 WebKit（持久化上下文）E2E 全绿，Safari 无痕窗口（Playwright WebKit 默认非持久上下文）OPFS 不可用时自动退回内存模式并在顶栏提示。
  - **CI 与文档**：`ci.yml` 的 `web` 任务串跑 `scripts/wasm-check.sh`、`scripts/build-web.sh` 与 Chromium `npm run e2e`；更新 `docs/sync.md`、`docs/building.md`、`docs/usage.md`、`docs/workspace.md`。

</details>

> 由 `to` 自动同步 · 未完成 12 项 · 已完成 36 项 · [Archive](Archive)
<!-- to:home:end -->

## 维护约定

- **任务管理（`to` CLI）**：在主仓库任意目录直接运行 `to open` / `to ls --json` / `to show <ref>` / `to add` / `to edit` / `to done` / `to archive`（通过仓库根 `.to` 指向 `wiki`）。写入操作会自动同步 `Home.md` 与 `_Sidebar.md`。
- **新想法**：先讨论清楚，再通过 `to add` 记录到对应 scope，必要时补设计文档。除非明确说要做，否则只记录不实现。
- **页面命名**：设计页用英文首字母大写加连字符（如 `Per-Node-Sync`），建好后不改名以保持 GitHub Wiki URL 与代码 `wiki: Page §n` 注释稳定；页面间用 `[文字](Page-Name)` 链接（不带 `.md`）。
- **归档**：已完成的阶段性任务保留在各 scope 的 `已完成 · Done` 折叠区中，定期用 `to archive` 归入 `Archive.md`；已完成的功能设计页移入 `archive/` 保留。
- **提交方式**：在 `wiki/`（Wiki 本地克隆，主仓库 `.git/info/exclude` 忽略它及本地 `.to`）里提交并推送；`_private/` 仅留本地，绝不推送。新 clone 主仓后可运行 `scripts/setup-wiki.sh` 一键初始化。
