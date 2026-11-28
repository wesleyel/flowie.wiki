# Flowie 路线图

> This wiki is Flowie's roadmap and design notes, written in Chinese and kept by the developer. Ideas and feedback are welcome in [Discussions](https://github.com/wesleyel/flowie/discussions); what shipped is in the [changelog](https://github.com/wesleyel/flowie/blob/main/CHANGELOG.md).

这个 Wiki 是 Flowie 路线图和设计记录的唯一来源：按领域分片存放于嵌套目录（`release/`、`sync/`、`ios/`、`web/`、`desktop/`、`archive/`），任务状态由 `to` CLI 维护并自动同步至本页和侧栏。已发布的改动以 [CHANGELOG](https://github.com/wesleyel/flowie/blob/main/CHANGELOG.md) 为准，建议和反馈请发到 [Discussions](https://github.com/wesleyel/flowie/discussions)。

<!-- to:home:start -->
## 桌面端、Linux 与用户反馈

待办：[TODO-desktop](TODO-desktop)（未完成 6 / 已完成 0） · 文档：[反链条目：行内样式、隐藏当前页链接、长条目折叠](Backlink-Entries) · [用户反馈汇总](Feedback) · [Linux 版（预览）](Linux)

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

待办：[TODO-web](TODO-web)（未完成 3 / 已完成 0） · 文档：[浏览器端（M4）](Web-Client)

### 待办 · Next

- [ ] 浏览器内上传图片 `medium` `#m4` `#web`
  当前已支持显示同步过来的图片（`f000c5b`），尚未支持在浏览器端上传新图片到自建服务器。
- [ ] 浏览器内备注编辑 `medium` `#m4` `#web`
  补齐节点备注查看与编辑交互。
- [ ] 浏览器内拖动排序 `low` `#m4` `#web`
  补齐浏览器大纲拖拽重排，与桌面结构操作对齐。

> 由 `to` 自动同步 · 未完成 17 项 · 已完成 14 项 · [Archive](Archive)
<!-- to:home:end -->

## 维护约定

- **任务管理（`to` CLI）**：在主仓库任意目录直接运行 `to open` / `to ls --json` / `to show <ref>` / `to add` / `to edit` / `to done` / `to archive`（通过仓库根 `.to` 指向 `wiki`）。写入操作会自动同步 `Home.md` 与 `_Sidebar.md`。
- **新想法**：先讨论清楚，再通过 `to add` 记录到对应 scope，必要时补设计文档。除非明确说要做，否则只记录不实现。
- **页面命名**：设计页用英文首字母大写加连字符（如 `Per-Node-Sync`），建好后不改名以保持 GitHub Wiki URL 与代码 `wiki: Page §n` 注释稳定；页面间用 `[文字](Page-Name)` 链接（不带 `.md`）。
- **归档**：已完成的阶段性任务保留在各 scope 的 `已完成 · Done` 折叠区中，定期用 `to archive` 归入 `Archive.md`；已完成的功能设计页移入 `archive/` 保留。
- **提交方式**：在 `wiki/`（Wiki 本地克隆，主仓库 `.git/info/exclude` 忽略它及本地 `.to`）里提交并推送；`_private/` 仅留本地，绝不推送。新 clone 主仓后可运行 `scripts/setup-wiki.sh` 一键初始化。
