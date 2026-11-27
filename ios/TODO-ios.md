# iOS 原生版与跨平台 TODO

## 进行中 · Now

- [ ] Apple 开发者后台配置 App Group 与扩展 App ID @high #ios-v1 #manual
  1. 注册 App Group `group.flowie.spokey.cn` 并加到 App ID `flowie.spokey.cn`。
  2. 为控制中心 WidgetKit 扩展注册 App ID `flowie.spokey.cn.JournalControl`。
  `Project.swift` 已配置自动签名（`533212c`），Mac 开发包已支持 `scripts/package-appstore.sh --dev` 自动复用 Xcode profile（`3c8f02e`），后台注册完成后即可真机联调。

- [ ] iOS 真机实测、TestFlight 与 App Store 上架 @high #ios-v1 #manual
  App 图标、自动签名、生产 entitlements 与 `scripts/package-ios.sh` 打包脚本已完成（`533212c`、`1af95a1`），本地已备中英文商店文案与截图草稿（`appstore/fastlane/ios/`）。
  剩余：真机联调（含 iCloud 同步，见 [TODO-sync](TODO-sync)）、`scripts/package-ios.sh --upload` 传 TestFlight、核对并提交商店元数据与截图、满足 [iOS §8](iOS-Cross-Platform) 门槛（带 CloudKit 的 Mac App Store 版已上线）后正式上架。
  定价与地区安排见本地私有笔记 `_private/iOS-Launch.md`（不公开推送）。

## 待办 · Next

- [ ] iOS v1 体验细节收尾与真机专项排查 @medium #ios-v1
  汇总 Step 1–6 模拟器验收留下的已知限制与待补项，按优先级逐项确认是否随 v1 或 v1.0.x 补齐：
  - [ ] 滑动手势（左滑完成、右滑删除）与底部撤销 toast @medium #ios-v1
  - [ ] 硬件键盘模式下工具栏压在 Home 指示条上的布局修复 @medium #ios-v1
  - [ ] 真机排查中文系统下 App Intent 对话框（「要记些什么？」等）仍显示英文的问题，并实测 Siri / 快捷指令 / Action Button / 锁屏控件 @medium #ios-v1
  - [ ] 真机实测中文拼音输入法组字、双击折叠、长按返回路径列表 @medium #ios-v1
  - [ ] 补齐 VoiceOver 自定义操作（缩进/折叠/删除等）与「同级」「父级」rotor @low #ios-v1
  - [ ] 实测 2 万行大纲在 Swift 侧转为 `RowView` 的开销，评估是否需要按需取行 @low #ios-v1
  - [ ] iPad 侧栏与硬件键盘专项实测 @low #ios-v1

## 长期 · Later

- [ ] iOS 1.1 增强功能 @low #ios-1.1
  分享扩展（写 inbox 文件由主 App 导入，上线后约 4 周）、AppEntity / IndexedEntity Intent（打开页面、搜索）、Spotlight 与 Handoff、页面底部只读反链、键盘工具栏 Aa 格式菜单。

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
