# 下一阶段排期：1.0 → 同步 → Linux → iOS → 浏览器

状态：定稿（2026-11-26）。四个角色（同步、平台解耦、iOS、交付节奏）讨论了两轮，每个角色都只和协调人对话，由协调人汇总分歧、交给各方反驳。这里只记顺序、范围、依赖和决定，各领域的细节在对应条目里：

- [按节点同步](Per-Node-Sync)
- [iOS 原生版与跨平台解耦](iOS-Cross-Platform)
- [Linux 版（预览）](Linux)

## 0. 结论先行

- **顺序**：
  1. 1.0.0 正式版：把会锁死格式的 P0 做完，加上迁移框架。
  2. 同步 1.1：自建服务器先开发，CloudKit 技术验证同时进行。
  3. iCloud。
  4. Linux 预览版：和 1、2 并行做。
  5. iOS 原生 v1。
  6. 浏览器。
- **合并逻辑全平台只有一份，用 Rust 写**：GPUI 桌面、Swift iOS（经 UniFFI）、浏览器（wasm）调的是同一个引擎、同一个 `flowie-doc`。
- **平台差异只放在两处**：每个平台各一个同步 driver，和一层界面外壳。新逻辑写一次，界面每个平台各写一次。
- **每个里程碑都能单独发布**，而且用户能感知到价值。同步在 beta 阶段放在设置里，先自己日常使用。
- **当前进度（2026-11-26）**：M0 的 P0.1–P0.5（P0.4 只做 a）、R1 和迁移框架已实现，三端验收结案。发版提交将 `BASELINE` 冻结为 5。macOS 为正式版，Windows x64、Linux x86_64 为预览版；Homebrew 跟随最新已发布版本，包括 RC。
- **M1 进度**：树语义收敛模型已完成（`383df44`，见[同步 §3.4](Per-Node-Sync)）。它把三处设计改准了：position 寄存器要带 `from` 才能撤销成环的移动；清除改成只增不减的 `purged` 集合，不再要求离线设备全量重新同步；「新增优先」只看子树里未删除节点的 `created`。P0.4b 已完成（`cb1539a`）：解环、「新增优先」和等待父节点都在 `Tree` 的推导层完成，不写回。P0.6 已完成（`db9ed26`）：日志改成按字段的补丁，撤销只在字段仍是当时写入的值时才写回。P0.7 已完成：HLC 与字段时钟、format 6 迁移、outbox 与墓碑、解环和复活改用时钟（`d48cdcb` `97f77d9` `72b5d09` `cecde15`）。另外合并了一轮推导层的评审修复（`ccb116d`）。P1 已完成：`flowie-sync` 的线上格式与合并（`39e6d17`）、引擎、`MemoryServer` 和真实 `Tree` 的三设备收敛测试（`0cbb5ac`）、`Workspace` 作为 `RecordStore` 落盘（`bdc1cad`）。P2 已完成（`1c54ffb`）：`flowie-server`、HTTP driver（`ureq`，信任系统证书）、长轮询，以及两个各带数据库的 `Workspace` 经服务器跨重启同步的端到端测试。2026-11-27 把分支 rebase 到 1.0.1 之后的 main，上面的提交号是 rebase 后的；同时补了三处：撤销步骤按字段合并、新建只记父节点（`9e8164e`，五本小说导入的撤销步骤 0.7 MB）；删除不再全量重推导（`dfb89d7`，移到废纸篓回到 2.3 ms）；节点时钟在字段单独写入前共用一个（`78b1475`，树从 15.9 MB 降到 12.8 MB，main 为 10.6 MB）。P3 大部分已完成（2026-11-27）：编辑中的行暂存远端修改、崩溃后用基线补回（`8e9b4d2`）；推送和拉取各一个线程的 `SyncDriver`（`879dfeb`）；设置 → 同步、顶栏状态图标、首次同步前 `VACUUM INTO` 快照、新设备丢弃未动过的教程、App Store 版加 network.client 权限、隐私政策和 `docs/sync.md`（`7f6f987`）；图片文件随行同步（`695938d`）；冲突副本只记录不展示（`c2ec8b7`）；同步页标 beta（`c99662e`）。两个真实实例连本地服务器验证过：只剩一份教程，MCP 写入几秒内到达另一端。同步偏好也已完成：`saved_searches` 走线上格式预留的 `Prefs` 记录，每个偏好按自己的时钟合并（`2bce78e`）。冲突副本的找回界面（设置 → 同步，恢复为条目或忽略，`0e670ec`）和「从服务器重新开始」（数据库连同图片改名保留，空大纲从服务器填满，`c99be5c`，已对本地服务器实测）也已完成。P3 的屏幕检查也已完成（2026-11-27）：同步页和顶栏图标在真实实例上显示正常，只有令牌输入框编辑时折行溢出边框，已改为随内容变高（`1c1d415`）。**M4 浏览器版第一步已完成（2026-11-27）**：rusqlite 0.43 在 wasm32 上通过 `sqlite-wasm-rs` 自带 SQLite，原「rusqlite 能否在 wasm 上用」的降险实验通过（构建时 wasm 的静态库要用 rustup llvm-tools 的 `llvm-ar`）；core 无 `writer-thread` 时改用逐条保存的 inline writer，`flowie-doc` 加默认的 `native` feature，去掉后能编进浏览器（`8e7ebd3`）；`flowie-wasm` + `web/`（纯 JS 页面和 fetch 同步驱动）+ `flowie-server serve --web`（`1e4ed9d`）在内置浏览器里和桌面实例经本地服务器双向实时同步验证通过。OPFS 持久化也已完成：大纲和同步放进 Web Worker，SQLite 用 `sqlite-wasm-vfs` 的 sahpool 存在 OPFS（`d9dc294`），实测服务器拒绝连接时刷新页面，大纲仍在。TypeScript 界面也已完成（`e81f20b`）：页面、worker 和同步驱动都在 `web/src`，按 wasm-bindgen 生成的类型检查；条目可打开为页面（地址栏记录，可后退）、面包屑、折叠，Enter / Tab / Shift-Tab / Backspace / 方向键和桌面一致，已在内置浏览器实测。随后补上了搜索、星标、今天的日记页和撤销（`0ad2ded`）、图片显示（`cc2cd94`），以及 service worker 缓存页面文件和 web manifest（`dea0908`）：在无头 Chrome 里实测，服务器停掉后页面照常打开，大纲来自 OPFS。浏览器版还没做：在浏览器里上传图片、备注编辑、拖动排序；HTTPS 部署交给反向代理（见 `docs/sync.md`）。

**P4 / M3 的地基已完成（2026-11-27）**：`flowie-ffi`（UniFFI，`96e2071`）提供 `Outline` 对象（打开、读页面、增改删、撤销、编辑状态、自建同步），`scripts/ffi-swift-smoke.sh` 只用 Command Line Tools 就能生成 Swift 绑定并跑通 Swift 程序；`apple/FlowieCloudKit` Swift 包（`a24c488`）里有 CKRecord 编解码（信封放一个加密字段，系统字段归档作 etag）和转发给引擎的 `CKSyncEngineDelegate`，`scripts/cloudkit-package-check.sh` 离线检查通过。M3 的 SwiftUI 层也写好了（`96f32b9`）：Swift 包改名 `apple/FlowieKit`，新增 `FlowieUI`（`OutlineStore` 经 flowie-ffi 读写，页面、编辑、撤销、自建同步，及对应视图）和 Mac 预览窗口，同时能编 macOS，所以这里不用 Xcode 也能编译并用 `ui-check` 检查（`@State` 的宏插件只随 Xcode 提供，所以视图状态放在小的 ObservableObject 里）。**M3 的 iOS App 已能在模拟器里跑（2026-11-27）**：flowie-ffi 和 FlowieUI 加了缩进 / 反缩进，打字边打边存（`1fc33af`）；`scripts/build-ios-ffi.sh` 把 flowie-ffi 编成设备和模拟器两个 target（bundled SQLite，iOS 17）并打包成 `build/ios/FlowieFFI.xcframework`，同时生成 Swift 绑定（`4552dbb`）；`apple/FlowieApp` 是 Tuist 工程，bundle id `flowie.spokey.cn`，大纲存在 App 的 Application Support，进后台时 flush（`3d89a82`）。在 iOS 27.2 模拟器里实测：新用户看到空的 Home，能加、改、缩进、反缩进、删除、撤销、打开页面，`kill -9` 后重开编辑都在（包括没按回车的正在输入的那行）。还没做：真机签名、TestFlight、App 图标、iOS v1 范围里的其余功能（日记、搜索、星标、App Intent 等）。**CloudKit 的账号侧已就绪（2026-11-27）**：iCloud 容器 `iCloud.flowie.spokey.cn` 已建，App ID `flowie.spokey.cn` 已开 iCloud（CloudKit）和推送，Mac App Store 的 provisioning profile 已重新生成并带上容器。还要做：开发环境里两台设备实测，最后在 Dashboard 把 schema 部署到 Production（`flowie-cloudkit` 已做，见下面第 7 步）。**2026-11-27 定下 iOS v1 的范围和界面**（五个产品角色两轮讨论，见 [iOS §2、§4](iOS-Cross-Platform)），剩下的工作按下面「M3 剩余步骤」的顺序做。

## 1. 里程碑

人周按「单人 + AI 辅助」估算。

| # | 版本 | 内容 | 人周 | 验收 | 明确不做 |
|---|---|---|---|---|---|
| **M0** | 1.0.0 | P0.1 确定性 ID → R1 抽出 Workspace → P0.2 星标字段 → P0.3 字符串分数索引 → P0.4a 可达性推导 → P0.5 软删除 → 迁移框架（见[同步 §7.1](Per-Node-Sync)） | 2–2.5 | 三端已验收；PR 检查通过并合并后发布 GitHub 三端包，再由维护者决定何时上架 Mac App Store | P0.4b、P0.6、P0.7 |
| **L** | Linux 预览 | 窗口装饰、MCP socket 路径、输入法冒烟测试、AppImage 和 tar.gz（见 [Linux](Linux)） | 1–2 | Ubuntu ARM64 预览验收已通过，待发包；其余桌面环境和输入法作为后续兼容性覆盖 | Flatpak、deb、官方支持 |
| **M1** | 1.1 同步 | P0.4b、P0.6、P0.7（走迁移），P1 引擎加收敛性质测试，P2 自建服务器，P3 App 集成（设置页、状态图标、首次同步向导、同步前快照） | 6–7，另加 2 周日常使用 | Mac、Windows、Linux 之间互相同步；CI 里有端到端集成测试 | 三方文本合并、E2EE、Docker 发布、CloudKit Web |
| **M2** | 1.1 或 1.2 | P4 CloudKit：最低系统升到 macOS 14，Swift 包 `FlowieCloudKit`，entitlements，在 Dashboard 部署 schema | 3–4 | 两台 Mac 通过 iCloud 同步 | — |
| **M3** | iOS v1 | SwiftUI 外壳 + UIKit 高密度大纲页，UniFFI 调 `flowie-doc`，本地 SQLite + outbox，「记到今天日记」的 App Intent，移动到…、最近删除、图片缩略图，App Store 版只走 iCloud，最低 iOS 26，Universal Purchase | 5–6 | 见 [iOS §2.4](iOS-Cross-Platform) | 公式渲染、插入图片、拖拽、MCP、分享扩展（放到 iOS 1.1） |
| M4 | 以后 | 浏览器：TS 界面 + wasm 核心，只接自建 | — | — | — |

合计约 18–21 人周，按日历算 5–6 个月。

### M3 剩余步骤（2026-11-27）

每一步完整做完再开始下一步。iOS 版的发布门槛见 [iOS §8](iOS-Cross-Platform)：iCloud 在 Mac 和 iPhone 之间跑通、带 CloudKit 的 Mac 版已上线。

1. **收尾按键语义下沉**（已完成，2026-11-27）：回车拆行、行首退格合并搬进 `flowie-doc`（`keys.rs`），桌面在同一个 commit 里改为调用它（`5d3d7e4`），行为不变：除了新增的边界测试，还拿改动前的桌面代码在约 500 种树和光标位置上逐一比对过。flowie-ffi 和 `OutlineStore` 提供回车、行首退格，每次一个撤销步骤；iOS 上每行暂用 UITextView，关掉智能引号和破折号，拼音组字时回车不拆行（`9efaa2e`）。数据库打不开时不再 `try!` 崩溃，而是显示中英文错误页，说明是格式过新、升级失败（附备份路径）还是备份失败，不删除、移动或重建文件（`547d5f1`）。在 iOS 27.2 模拟器里实测：行中、行尾、空行回车，退格合并（含带子项的行）和删除空行，逐个撤销，重开后编辑都在；把模拟器里的库改成 format 99 后显示错误页，文件前后字节一致。第一次尝试在会话中断时停下，留下的未提交改动已逐一核对：保留并修正了大部分，去掉了调试日志、临时测试、Tab 缩进和 SwiftUI 焦点重试。已知限制：连按两次回车时第二次可能落在原来那行（焦点异步转移），留给第 3 步的 UIKit 大纲页。
2. **FFI 返回 Outcome**（已完成，2026-11-27）：`flowie-doc` 新增 `utf16`（字节偏移与 UTF-16 互换，桌面的输入法换算改为调用它，行为不变，`3134652`）和 `Workspace::tracked`：从每次提交、撤销、重做记下的变更里算出 `Outcome`（内容变了的行：节点本身和显示它的镜像；行有没有增删移动；焦点）。镜像里的行用虚拟 ID，改到它们时按结构变化处理。flowie-ffi 的每个编辑（create、set_text、set_note、set_completed、indent、outdent、enter、backspace_at_start、delete、undo、redo）都返回 `EditOutcome`，焦点和 enter 的选区统一用 UTF-16；新增 `rows(ids, root)` 只取指定的行。`OutlineStore` 按 Outcome 更新：打字只替换那一行，结构变化才重读整页，光标落到 Outcome 给的位置（撤销也会把光标放回去），Swift 里的 UTF-8 换算删掉了（`d7dc174`）。Rust 测试覆盖各种编辑的变更 id、结构标记和中文 / emoji 的 UTF-16 焦点，`ui-check` 加了「打字不重读整页」和 emoji 后回车的检查。2 万行的页面（release，Mac）：`page()` 约 5 ms，`set_text` 加 `rows()` 约 60 µs（`page_timing`，默认忽略的测试）；Swift 侧把 2 万行转成 RowView 的开销还没量，按需取行仍留到第 3 步实测之后再定。在 iOS 27.2 模拟器里实测：打字、行中回车、行首退格合并（光标落在接缝处）、缩进、反缩进、连续撤销（光标回到原处），重开后编辑都在。已知限制：模拟器工具只能键入 ASCII，中文和 emoji 只在 Rust 和 Swift 检查里测过；`page()` 不登记镜像的虚拟 ID，所以还不能编辑镜像里的行（之前就是这样）。
3. **UIKit 大纲页**（已完成，2026-11-27）：flowie-ffi 新增上移、下移，即桌面的 Move Up / Move Down（`Tree::move_up` / `move_down`），不出当前页面，各一个撤销步骤（`c7feff2`）。大纲页换成 UICollectionView 的 plain 列表加 diffable data source，每行一个 UITextView，按 [iOS §4.1](iOS-Cross-Platform) 的几何：无卡片和分隔线、边距 12/16pt、17pt 字 22pt 行高上下各 3pt、20pt 槽位里的 6pt 圆点、折叠且有子项时加环、续行对齐正文、已完成删除线加 45%、一行 13pt 备注预览；缩进每级 16pt 随字号缩放（最多 22pt），正文不足 55% 宽度时停止缩进，更深的行在槽位里显示层级数字；0.33pt 引导线，编辑行的祖先线提到 30%；点圆点或数字进入该条目，点最后一行下方新建一行，去掉「New bullet」输入框。`OutlineStore` 在编辑返回之前同步通知页面（`onChange`，焦点已定），页面当场应用并移动光标，所以连按两次回车都落在新行上（第 1 步留下的问题已修）；打字只 reconfigure 那一行，结构变化换 id 快照，接手光标的行先成为第一响应者、旧行再放弃，行首退格合并时键盘不收起；编辑行滚出屏幕时结束编辑。键盘工具栏 8 格：反缩进、缩进、上移、下移、完成、移动到…（暂时禁用，等第 4 步的选择器）、撤销（长按重做）、收起键盘。新文案有中英文（`6714ae0`）。数据库改放 App Group 容器 `group.flowie.spokey.cn` 的 `Library/Application Support/Flowie/`，entitlement 写在 `Project.swift`；没有容器时退回 Application Support；旧位置有库而容器里没有时，整个文件夹（含 `-wal`、`-shm`、图片、备份）一次 rename 搬过去，容器里已有无库的文件夹就先改名留着，什么都不删；最低系统改为 iOS 26（App、FlowieKit、Rust 构建），`docs/building.md` 同步（`6d51f27`）。`ui-check` 覆盖上移下移、回车时同步拿到焦点、打字只通知那一行、点下方新建并获得焦点，以及库的搬迁（含没 flush 的编辑、图片、两边都有库、容器里有杂项文件夹）。在 iOS 27.2 的 iPhone Air 模拟器里实测：模拟器里原来放在 Application Support 的库启动后搬进了 App Group 容器（`xcrun simctl get_app_container booted flowie.spokey.cn groups` 下的 `Library/Application Support/Flowie/flowie.sqlite`），旧位置清空，内容不变；默认字号一屏 29 行（912pt 高；6.1 英寸约 26 行，按几何推算，没在 6.1 英寸机型上实测）；12 层嵌套显示引导线和层级数字、正文宽度不缩；折叠环、已完成样式、备注预览；打字、连按三次回车（三行都对）、行首退格连删空行、工具栏的缩进 / 反缩进 / 上移 / 下移 / 完成 / 撤销 / 长按重做、编辑行滚出屏幕时键盘收起、点空白处新建、点圆点进入；`kill` 后重开编辑都在。截图在本步的 side-session notes（`shots/step3/`）。已知限制：进入条目还是在同一页换内容（淡入淡出加返回按钮），真正的导航 push、标题和面包屑留给第 4 步，标题暂时都用小标题；FFI 没有折叠 / 展开，环只是显示，点它和点圆点一样进入；硬件键盘模式下工具栏贴着屏幕底边，压在 Home 指示条上；中文输入法只在 Rust 和 Swift 检查里测过（模拟器工具只能键入 ASCII）；VoiceOver 只有基本标签；2 万行时 Swift 侧的开销还没量。真机要用 App Group 时，要先在开发者网站注册 `group.flowie.spokey.cn` 并加到 App ID 上（见第 8 步）。
4. **外壳**（已完成，2026-11-27）：`flowie-doc` 新增 `find`：桌面调色板的条目查找（跳转、移动到、插入链接）、Agent 搜索（过滤语法）和「复制链接」的 Markdown 链接从 flowie-app 搬进来，桌面改为调用它，行为不变（`7c0fec6`）。flowie-ffi 按桌面的做法新增：`journal_day` / `open_day`（走 `flowie_core::journal`，各设备 id 相同，一天只有一页）、`set_collapsed`、`move_to`（移到目标末尾并展开目标）、`hide_completed` / `set_hide_completed`（与桌面同一个本机 meta 键，页面、按需取行和行首退格都跳过已完成的行）、`bullet`、`starred` / `set_starred`、`search`、`quick_find`、`link`、`trashed` / `restore`，每个都有 Rust 测试，Swift 冒烟测试也逐个调用（`33d5507`）。iOS 外壳（`0da5609`）：`TabView` 放今天 / Home / 星标和 `Tab(role: .search)`，`tabBarMinimizeBehavior(.onScrollDown)`、`.sidebarAdaptable`；每个标签一个 NavigationStack，点圆点压栈，缩放页用小标题（条目文字）加 `navigationSubtitle` 面包屑（中间截断），今天 / Home / 星标用大标题；从星标和搜索打开时把整条路径逐页压栈，返回上一级、长按返回列出路径。今天页显示当天日记，可切前一天 / 后一天，不存在的日子只显示提示、不建任何东西，写第一行时才按桌面的方式建页（带确定性 id 的空行）。启动规则：一小时内回到上次的标签、页面和滚动位置，日期变了或离开超过一小时就打开今天的日记，不弹键盘；调试版可用 `-FlowieNow` 假时钟。新用户的 Home 有一行灰色提示「点圆点进入」，第一次进入后消失。页面右上角只有「…」菜单（星标、显示 / 隐藏已完成、复制链接，其他日子加「回到今天」）；长按圆点出菜单（折叠 / 展开、星标、移动到…、复制链接、进入、删除），双击有子项的圆点折叠 / 展开；「移动到…」选择器按桌面调色板的规则查找，键盘工具栏的按钮已启用；搜索用桌面的过滤语法，点结果打开它所在的页面并高亮那一行；设置 sheet 从 Home 工具栏打开：iCloud（占位，第 7 步）、自建服务器（只在调试版和 TestFlight，用 `AppTransaction` 的 sandbox 环境判断）、最近删除（只能恢复）、外观、关于。`OutlineStore` 改为整份大纲共享的部分，每页一个 `PageModel`；一页的编辑同步到其他页，不在屏幕上的页回来时再重读。`ui-check` 加了日记、折叠、星标、搜索、移动到、隐藏已完成、最近删除、后台页追上和启动规则的检查。在 iOS 27.2 的 iPhone Air 模拟器里实测：四个标签；新用户提示及第一次进入后消失；缩放压栈、标题和面包屑、返回；工具栏「移动到…」搜索并移动；长按菜单折叠（出现环）、删除；「…」菜单加星后出现在星标标签、点开压入整条路径；隐藏 / 显示已完成；今天页前一天 / 后一天，写入后重开今天还是同一页（库里只有一个 2026-11-27 页，查看昨天和日期变更后的 11-28 都没有建页）；搜索 `#errand -milk` 并打开结果；设置 sheet、最近删除恢复到原处；启动规则三种情况（一小时内恢复到原页面、假时钟超过一小时、23:50 离开 00:05 回来都打开今天）；大标题随滚动收起、标签栏滚动时收起、打字时隐藏。截图在本步的 side-session notes（`shots/step4/`）。已知限制：模拟器里 `Tab(role: .search)` 没有变成标签栏里的搜索框（放在 TabView 上时搜索框跑到了 Home），所以搜索框固定在搜索页顶部；键盘布局参考线在 TabView 里贴在页面顶部，改用键盘通知设内边距；双击折叠和长按返回的路径列表在模拟器工具里没法操作，没实测；行的长按菜单只挂在圆点上（文字上长按仍是系统的文本选择）；滑动完成 / 删除和底部撤销 toast 没做；`is:new` 在 iOS 上不起作用（没有导入）；VoiceOver 的折叠等自定义操作还没加。
5. **渲染**（已完成，2026-11-27，`0a33747`）。非编辑行复用 Rust 的 `markup::parse`，由 `flowie-doc` 换算 UTF-16 偏移，经 UniFFI 交给 UIKit 显示粗体、斜体、删除线、代码、高亮、颜色、标签、日期和链接。长链接从中间截到约 28 个字符，点 `flowie:` 链接进入目标条目，标签和日期打开搜索，外部链接只允许 HTTP(S)。公式保留定界符，以带底色的等宽字显示。进入编辑时恢复原文，光标按点中的位置换算。镜像及其中的子行显示并编辑源内容。点备注预览或长按圆点可打开备注编辑页，关闭时保存为独立的一步撤销。正文和备注均关闭智能引号和破折号，新文案有中英文。
   在 iOS 27.2 的 iPhone Air 模拟器临时库实测了浅色和深色、长网址展开为原文、内部链接跳转、点标签搜索，以及带中文和 emoji 的镜像子行编辑。通过镜像预览编辑多行备注，源行和镜像同时更新，按一次撤销后两处均恢复。图片从 `blobs` 取宽高，预留位置后异步加载。把同一文件暂时移走并恢复，实图和占位均为 102 × 64 pt，图注和下一条图注的纵坐标分别保持在 689 和 785 pt。另一张已知尺寸的缺图占 85 × 64 pt，无尺寸信息时占 96 × 64 pt。Rust 和 Swift 检查覆盖长文本的 UTF-16 偏移、备注与正文的撤销边界、外链协议和镜像回写。截图见本步记录 `shots/step5/`。本步仅在模拟器验收，拼音组字未实测。
6. **速记**（已完成，2026-11-27）：`flowie-doc` 新增 `capture`：`append` 把文字按行拆成条目（去掉首尾空白，不解析 Markdown）追加到某天日记末尾，日记页按桌面的方式建（各设备 id 相同），末尾的空行（新页的空白首行或速记留下的空行）被替换，正在输入的那行除外，一次撤销；`capture_row` 找速记要写的那一行：末尾有空行就用它，没有才在末尾新建一行，新的一天用桌面那个确定性 id 的空白首行，所以反复打开速记不会堆空行；flowie-ffi 提供 `journal_append` / `journal_capture`，Rust 测试覆盖确定性 id、不重复建页、撤销、保留正在输入的行、恢复已删除的日子，Swift 冒烟测试也调用了（`3119bfe`）。iOS（`46eea40`）：App Intent「记到今天的日记」（`AddToJournal`，带文字参数）在后台、在主 App 进程里运行（没在运行时由系统在后台启动），写完 flush 再返回，已打开的页面随即更新；「写今天的日记」（`WriteInJournal`）打开今天的日记，光标落在末尾空行、弹出键盘，主屏幕快捷操作和控制中心控件都用它；两个 Intent 都有中英文 App Shortcut 短语，Siri 和聚焦搜索里能直接用。控制中心控件放在一个很小的 WidgetKit 扩展（`JournalControl`）里，只请系统在 App 里运行 `WriteInJournal`（iOS 27 起 `allowedExecutionTargets = .main`），扩展不链接 Rust、不打开数据库。Action Button：在「设置 → 操作按钮」里选「控制」，再选 Flowie 的「写今天的日记」（或选「快捷指令」里的「记到今天的日记」）。进后台时先结束编辑（拼音组字中的文字、打开的备注都保存），再 flush，不留写事务；变为非活跃时也 flush。`ui-check` 加了速记复用空行、保留正在输入的行、其他页面跟上、一次撤销的检查。在 iOS 27.2 的 iPhone Air 模拟器（中文系统）里实测：主屏幕长按图标出现「写今天的日记」，App 在运行和未运行时点它都打开今天的日记、光标在空行、键盘弹出，再点一次不新建空行；在控制中心添加 Flowie 的控件，App 未运行和停在主页标签时点它都切到今天、光标就位（日志显示 `WriteInJournal.perform()` 在 App 进程里执行）；聚焦搜索里运行「记到今天的日记」，App 未运行、在后台（界面已打开）两种情况都写入，回到 App 页面已更新；打字后按 Home 再 `kill -9`，重开文字都在；模拟器库里 2026-11-27 只有一个日记页，id 等于桌面的 UUIDv5。截图在本步的 side-session notes（`shots/step6/`）。已知限制：模拟器里的快捷指令 App 打不开（黑屏），所以 Intent 是从聚焦搜索里运行的，Siri 语音没测；Intent 的对话框（「要记些什么？」「已记到今天的日记。」）在中文系统的模拟器里仍显示英文，标题和短语是中文的，留到真机再查；两台设备在同一天都已有内容时离线各自打开速记，会各建一个空行（之后写入时会被填掉或留下一个空行），不会重复建页；Action Button 和锁屏控件只能在真机上设置；真机需要为扩展 `flowie.spokey.cn.JournalControl` 注册 App ID（第 8 步）。
7. **CloudKit**：Mac 和 iPhone 两端（M2，发布门槛）。**代码部分已完成（2026-11-27）**，剩下的要用户在开发者网站和真机上做，见下。
   - **换后端时整份发送**（`af38e25`）：`Workspace::use_remote` 记下上次同步的后端，换了（新服务器、服务器之后的 iCloud、同步之前就有的大纲）就把所有记录和墓碑放进 outbox、从头拉取。之前 1.0 的大纲打开同步后老条目永远不会上传（同步还没发布，在同一条 changelog 里补了一句）。`flowie-doc` 新增 `NativeSync`（原生引擎调用的那几步），flowie-ffi 和桌面共用。用模仿 CloudKit 的假后端（不透明的系统字段、`serverRecordChanged` 带服务器记录、只给最新版本的变更流、每批 400 条）测了：两台设备离线各写今天的日记，同步后只有一个日记页、id 相同、三行都在；两边都速记时只有一个空白首行；同步过服务器的 450 条大纲换到 iCloud 后全部上传，重开不再重发。
   - **iOS**（`ebe3df7`）：`FlowieCloudKit` 不再依赖 flowie-ffi，`CloudSync` 驱动一个 `CloudSyncHost` 协议；首次同步先拉后发；只发 outbox 里有的（CKSyncEngine 的 pending 只用来叫醒它）；装不下这一批的交还引擎；`unknownItem` 的记录不带系统字段重存；zone 被删（用户删了 iCloud 数据、重置加密数据）就重建并整份重发；换账户时丢掉状态重来。`CloudController` 先查账户（macOS 还查 entitlement），有账户才跑 CKSyncEngine，账户变了再查。App 启动时开始，注册静默推送（`remote-notification` 后台模式），推送到了就拉取并 flush；设置页显示 iCloud 状态（中英文），新装的空大纲在今天 / 主页顶部显示「正在从 iCloud 同步你的大纲…」直到第一次拉取完成。`Project.swift` 加了 iCloud 容器、CloudKit 和 `aps-environment`。自建服务器仍只在调试版和 TestFlight 里，它同步时 iCloud 关闭。`cloudkit-check` 覆盖保存、冲突合并、重发和没有 entitlement 的检查。模拟器（iPhone Air，iOS 27.2，没登录 Apple ID）里实测：启动不崩溃，设置页显示「iCloud 同步：未登录」和说明（截图 `shots/step7/ios-settings-icloud-not-signed-in.png`）。
   - **Mac**（`867d4be`）：新 crate `flowie-cloudkit`（做法见[同步 §5.2](Per-Node-Sync)）。设置 → 同步改成「关闭 / iCloud / 自己的服务器」三段；iCloud 显示账户状态，没签名的构建显示「此版本无法使用 iCloud…」；首次同步照旧先做快照、新设备丢掉没动过的教程；因为 GPUI 的 app delegate 不转发静默推送，另外每分钟拉取一次。`package-appstore.sh` 只给签名构建加 iCloud 容器、CloudKit 和 `aps-environment = production`（ad-hoc 签名带这些会启动不了），并检查 profile 带容器。`docs/sync.md` 写了要部署的完整 schema。用 `FLOWIE_DB` 的临时库跑 `cargo run` 的构建实测：选 iCloud 后显示「此版本无法使用 iCloud」，没崩溃，库里没写 `sync.remote`（截图 `shots/step7/desktop-sync-icloud-unavailable-in-this-build.png`）；x86_64 的 Swift 编译和链接也通过。
   - **已知限制**：图片文件还不走 iCloud（另一台设备上显示占位图），要加 `Blob` 记录类型，是一次只增的 schema 部署；记录超过 CloudKit 单条 1 MB 的条目（极长的文本）会存不上；退出 iCloud 后本机大纲保留、不删；换账户时把本机大纲整份发到新账户；Mac 上的推送没验证过，靠每分钟拉取兜底。没有真机和带 CloudKit 的开发签名，所以还**没有**真的和 iCloud 通过信。
   - **要用户做的**（顺序）：① 在开发者网站注册 App Group `group.flowie.spokey.cn` 并加到 App ID `flowie.spokey.cn`；注册扩展的 App ID `flowie.spokey.cn.JournalControl`；② 生成 iOS 开发用 profile（带 App Group、iCloud/CloudKit 容器、推送）和 Mac 开发用 profile（或让 Xcode 自动签名生成）；③ 两台设备（Mac + iPhone）在 Development 环境实测：首次同步、两边同时编辑、离线后合并、同一天的日记只有一页、换账户；④ 在 CloudKit Dashboard 核对 Development 里自动生成的 schema（zone `Outline`、记录类型 `Record`、加密字段 `envelope`）后部署到 Production；⑤ 用新的 Mac App Store profile 打包上线带 iCloud 的 Mac 版（iOS 发布门槛之一）。
8. **真机签名、TestFlight、商店文案和截图**。真机要用到 App Group 时，先注册 `group.flowie.spokey.cn` 并加到 App ID 上，provisioning profile 会再失效一次。

之后是 M4 浏览器版收尾：上传图片、备注编辑、拖动排序。

### M0 三端验收（2026-11-26）

[PR #10](https://github.com/wesleyel/flowie/pull/10) 的 [CI](https://github.com/wesleyel/flowie/actions/runs/45779682788) 已通过。按发布决定，三端验收结案，不再要求本轮补测。各端实测使用独立测试库，版本与覆盖范围如下：

| 平台 | 实测通过 | 边界与后续 |
|---|---|---|
| macOS（Apple Silicon 实机） | 首启教程、编辑与排序、确定性日记、星标、软删除与恢复、撤销/重做、重启持久化；修复后复验了永久删除的取消/确认和过新库横幅不插教程。旧 RC 库移开后保留原数据。 | 本轮未覆盖中文输入法、拖拽及文件对话框。 |
| Windows 11 ARM64（UTM，运行 x64 版） | 最新 CI 包 `711bc26` 正常创建 GUI 窗口，原 DirectX 着色器启动崩溃不再复现。首启教程、MCP 命名管道、编辑/嵌套/排序、日记、软删除和重启持久化均通过。 | 已观察到原生永久删除确认框；取消/确认和过新库界面未完成复验，按本轮验收决定不阻塞。原生 Windows ARM64 构建不在 1.0 验收范围。 |
| Ubuntu 24.04 LTS ARM64（UTM，`ebee55c`） | tar.gz 与 AppImage 启动、教程、编辑排序、日记与星标、废纸篓取消/确认、重启、过新库横幅与原库保护、MCP 读写；嵌套 GNOME Wayland 实测窗口按钮与 IBus 中文组字上屏。 | X11/Openbox 下永久删除确认框的英文风险说明被裁切，列为预览已知问题，不阻塞。KDE、fcitx5 和原生 GPU/缩放未覆盖。 |

本轮为本地功能验收，不包括跨设备同步。1.0 发版提交按 §3 将 `BASELINE` 定为 5，`MIGRATIONS` 保持为空；GitHub、Homebrew 和 App Store 的发布状态分别跟踪。

### 1.0 发布顺序

1. [PR #10](https://github.com/wesleyel/flowie/pull/10) 的[最终 CI](https://github.com/wesleyel/flowie/actions/runs/45786047957) 已通过，合并到 `main`（`6fb0dbe`）；官网已从 `main` 部署。
2. 从合并提交推送 `v1.0.0`，由[发布工作流](https://github.com/wesleyel/flowie/actions/runs/45788358082) 在三端包与冒烟测试全部通过后公开 GitHub Release，之后更新 Homebrew。
3. GitHub 正式发布之后，Mac App Store 由维护者另行决定何时处理。在维护者明确确认之前，不增加 App Store build ID、不上传、不送审，也不自动上架。

## 2. 先后与交错

```
M0  P0.1 ─ R1 ─ P0.2 ─ P0.3 ─ P0.4a ─ P0.5 ─ 迁移框架 ─▶ 1.0.0
       └─ deny wrappers · core 拆 feature · 时间注入 · wasm CI 检查（随 R1 一起）
    并行：CloudKit 技术验证（2–3 天）· Linux 预览
M1  P0.4b ─ P0.6 ─ P0.7 ─ P1 ─ P2 ─ P3 ─▶ 1.1（自建）
M2  P4（技术验证顺利 → 与 M1 同一版发布；否则 1.2）
M3  flowie-ffi ─ iOS 界面（Op 按需搬进 flowie-doc）─ TestFlight（与 P3/P4 并行）─▶ iOS v1
    iOS 1.1：分享扩展（inbox 文件）
M4  浏览器
```

- **R1 必须排在 P0.5 之前。** P0.5、P0.6、P0.7 和 `apply_remote` 改的都是同一条提交路径（`outline/history.rs` 的 `commit_with_imports_and_trash` 加 `main.rs` 的打开流程）。先把它抽到不依赖 GPUI 的地方，就只需要改一次。R1 限时 3 天，行为不变，一个 commit 完成，不能慢慢长成旧方案里的大 session。
- **P0.4 拆成两半。** 软删除需要「节点能不能显示」由视图层推导，所以 P0.4a 放在 1.0 里。解环、孤儿、「同步中」容器只有多设备才用得到，放在 P0.4b，随 1.1 一起做。
- **Linux 和数据层完全解耦**，可以插在 1.0 和同步的空档里做，比如等审核、等 CloudKit 配置的时候。自建同步上线那天，Linux 自动就能同步。

## 3. 已决定（2026-11-26）

1. **1.0 带哪些 P0**：P0.1、R1、P0.2、P0.3、P0.4a、P0.5，加迁移框架。理由是趁「迭代期不写迁移」的规则还有效，把会改变已有数据含义的项（ID、星标、rank、删除）一次做完，能少写 3 段迁移。P0.7 的列和表都是新增的，1.1 用 `ALTER TABLE` 补上即可，已有节点的时钟从 `modified` 推出来。
2. **从 1.0 起废除「不写迁移」**：迁移框架放在 `store::open` 里，按 `PRAGMA user_version` 逐步升级，升级前先把库复制成备份。CLAUDE.md 和对应的 memory 在发布 1.0 的那个 commit 里一起改。在那之前规则照旧。
   - 迁移框架保持现状：`BASELINE` + 有序的 `MIGRATIONS` 列表，用 `user_version` 记录版本，按顺序执行，不做乱序补缺。不换成 `rusqlite_migration` / `refinery`，开发流程里也不引入 Atlas（2026-11-26 决定）。
   - **发布 1.0 的那个 commit 里，把 `BASELINE` 定为 5。** 开发期间格式 4 出现过好几种表结构（P0.3、P0.2、P0.5 各改过一次），把 `BASELINE` 升到 5，这些开发库就会都被当作 rc 库挪到一边，不会被当成合法的 1.0 库打开。
3. **后端顺序**：
   - 自建先开发，它是第一个给用户用的后端。Linux、Windows、浏览器只能用它，它也能在 CI 里完整测通。
   - CloudKit 的技术验证从 M0 起并行做。验证顺利，两个后端同一版发布；不顺利，自建先发，iCloud 下一版再发。
   - iOS 的 App Store 版只走 iCloud；自建服务器只在调试版和 TestFlight 里保留，用来在 iCloud 跑通之前测同步（2026-11-27 改）。HTTP driver 就是 Rust 现成的那一份，iOS 不用另写。
4. **iOS 用原生界面**，放弃 GPUI-on-iOS。原因：VoiceOver、系统的文本选择手柄和编辑菜单、硬件键盘事件，GPUI 的 iOS 后端都缺；而 iOS 只需要一个精简版。桌面三端继续用 GPUI。
5. **旧的 flowie-session 大重构取消**，改成薄的 `flowie-doc`（Workspace + Op + Outcome）。按键语义等出现第二个使用方时再下沉，iOS 就是这个第二个使用方。
6. **文件夹后端不做**，指的是把每个 actor 的追加日志放进 iCloud Drive 或 Syncthing。原因：iOS 后台读不到 iCloud Drive；iOS 上没有 Syncthing；用户要的是「自建服务器」。以后可以作为第三个 driver（同步 P5）。
7. **`collapsed` 不同步**，每台设备各自记录。
8. **浏览器用原生 TS 界面加 wasm 核心**，不用 `gpui-pre-web`。浏览器端也用 SQLite（sqlite-wasm + OPFS），schema 只有一份。
9. **定价**：
   - 在现有 App 记录（`flowie.spokey.cn`）上加 iOS 平台，做 Universal Purchase，老用户自动获得 iOS 版。
   - 不做订阅：iCloud 用的是用户自己的配额，自建服务器是用户自己的机器，开发者没有持续成本。
10. **平台分级**：一级 macOS、iOS；二级 Windows；三级 Linux。1.0 的 Windows 和 Linux 均标为预览版，靠社区反馈补齐兼容性覆盖。
11. **iOS v1 的范围和界面**（2026-11-27）：五个产品角色两轮讨论后定下，细节在 [iOS §2、§4、§8](iOS-Cross-Platform)。要点：大纲页用 UIKit、默认字号下一屏 20 行以上；v1 加上「移动到…」、显示 / 隐藏已完成、最近删除和图片缩略图；四个标签（今天 / Home / 星标 + 搜索）；最低 iOS 26；App Store 版只走 iCloud，iCloud 在 Mac 和 iPhone 之间跑通后才发布。

## 4. 降险实验（技术验证）

| 实验 | 时机 | 时长 | 通过标准 |
|---|---|---|---|
| CloudKit + UniFFI 双平台链接 | M0 期间并行 | 2–3 天 | 用 stub 引擎导出 UniFFI 绑定，`FlowieCloudKit` 接开发容器。SwiftUI 空壳和 Rust macOS 二进制都能链接，Swift 调的 UniFFI 符号没被裁掉。两台设备同步 1000 条。记录冷启动全量上传 2 万条的耗时（每批上限 400 条，有限流）。弄清委托回调跑在哪个线程。确认 Developer ID 签名的构建能不能通过 provisioning profile 拿到 CloudKit |
| 树语义收敛模型（已完成，`383df44`） | M1 开工前 | 2 天 | 约 300 行的独立模型加 proptest：3 个副本随机移动、删除、恢复、新增子节点，最终状态一致、无环、不丢未删除的内容。另外覆盖一种情况：节点过保留期被真正清除后，离线设备回来往它下面加子节点 |
| wasm 编译 | 随 R1 | 1 天 | `cargo check -p flowie-core --no-default-features --target wasm32-unknown-unknown` 列出全部阻塞点，并确定 `store` / `writer-thread` 的 feature 怎么拆。rusqlite 能否在 wasm 上用，留到浏览器开工前再验证 |
| Wayland 窗口装饰 | Linux 预览开工时 | 1 天 | GNOME 上客户端装饰的拖动、关闭、缩放都可用 |

## 5. 风险

- **燃尽**：同步是一段好几周看不到新功能的长隧道。对策：每个里程碑单独发布；同步先藏在设置里，自己先用。
- **丢数据就是一星差评**：首次同步前自动快照，加冲突副本，界面上标「beta」，自建服务器的收敛测试进 CI。
- **CloudKit**：没法在 CI 里测；Dashboard 上的 schema 部署到 Production 后收不回来（所以 payload 打包成一个字段）；还要处理开发和生产环境分开、切换账号。
- **App Review**：iOS 是全新 App 送审，要满足 4.2.3「能独立使用」，所以 v1 必须能离线编辑。另外，GPL 和 App Store 条款有冲突，接受外部贡献前要先有 CLA。
- **GPUI 上游**：gpui-kit 锁在 `=0.10.0`，每次升级都要重做 macOS 私有 API 补丁。多支持一个 Linux 后端，就多一份要跟踪的上游。iOS 走原生正好绕开 `gpui-ios`。
- **长期负担**：五个平台只靠一次性买断养活，所以按第 3 节第 10 条分级投入。
