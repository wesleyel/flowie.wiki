# 浏览器端 TODO

对齐 macOS 版的需求分析、决定与功能对照见 [Web-Client](Web-Client) §3。

## P0 基础 · Foundation

- [x] 共享接口：`flowie-ffi` 的 `Outline` 门面下沉到 `flowie-doc`，ffi 与 wasm 只做绑定 @high #web #web-p0 #refactor
  见 [Web-Client](Web-Client) §3.1 第 3 条。平台无关部分（`page_packed`、`enter`、`backspace_at_start`、`toggle_format`、`markup`、`move_*`、`drop_*`、`backlinks`、`quick_find`、`link`、`trashed`/`restore`、`journal_*`、`saved_searches`、`expand_to_level`、`hide_completed`、同步泵）移到 `flowie_doc::api`，UTF-16 偏移不变；`flowie-ffi` 的单测随之迁移，`scripts/ffi-swift-smoke.sh` 与 `scripts/wasm-check.sh` 都要过。
  2026-11-28 完成（da2f75d、dfd642a、4415608）：`flowie_doc::api`，ffi 用 uniffi remote 类型，Swift 接口不变；wasm 暴露全部方法（JSON 结果，UTF-16 偏移）。
- [x] 前端工程：引入轻量框架与打包工具，按功能拆模块 @high #web #web-p0
  建议 Preact + Signals + Vite（开工前定稿）。保留类型化的 Worker RPC（`protocol.ts`），由 wasm 绑定生成或校验接口类型；`scripts/build-web.sh` 改走打包工具，Service Worker 缓存清单由构建生成；CI 加 `web` 类型检查与构建。
  2026-11-28 完成（0774e8b、3795840）：Preact 11 + @preact/signals + Vite 8，按 core/worker/state/outline/chrome 拆分；构建生成 sw.js 缓存清单；改为 `flowie-server serve --web web/dist`；CI 新增 web job。
- [x] 本地优先：无 token 也能用，同步在设置里开关 @high #web #web-p0 #sync
  `Outline::open` 不再要求 `remote`，运行中可开关同步、换服务器（默认当前站点）。对齐桌面 Settings → Sync：关闭 / 自建服务器、状态框（最新与时间、同步中、失败原因）、顶栏同步图标、冲突副本（恢复为 bullet / 忽略）、从服务器重来、首次同步前快照、新设备不把未改动的教程并进去。
  持久化：现在未调用 `navigator.storage.persist()`，OPFS 属 best-effort 存储，存储紧张时可能被清；Safari 对未安装的站点 7 天无交互会清脚本可写存储。本地优先后大纲可能只在浏览器里，必须申请持久化，并在设置里显示状态与导出提醒。
- [x] i18n 与外观：复用桌面 `locales/*.json`，主题、强调色、内容宽度 @medium #web #web-p0
  文案走同一份 `en.json` / `zh-CN.json`（缺键检查纳入 `cargo test -p flowie-app i18n` 或 web 自己的检查）；语言默认跟随浏览器。主题 system / light / dark、强调色、窄 / 中 / 全宽（⌃⌘W 循环），视觉对齐桌面 macOS 风格。

## P1 编辑 · Editing

- [x] 富文本行：渲染 markup，编辑行显示源码 @high #web #web-p1
  `**粗**`、`*斜*`、`~~删~~`、`` `码` ``、`==高亮==`、`{red}颜色{/}`、`[label](url)`、`flowie:` 链接、裸 URL、`#tag`、`@mention`、日期（点击搜同日期 bullet）、行内与块数学（KaTeX，编辑时在行下预览）。标记符只在正在编辑的行显示，用 `markup` runs 渲染。
- [x] 键盘编辑对齐桌面 @high #web #web-p1
  Enter 在光标处拆分（`keys::enter`）、行首 Backspace 合并到上一行、Shift-Enter 编辑 / 离开备注（含原「备注编辑」待办）、⌘Enter 完成、⌘↑/⌘↓ 折叠展开、⌃1–4 / ⌃0 层级、⌘⇧↑/↓ 移动、⌘⇧Backspace 删除、方向键跨行保持列、⌘⌥↑/↓ 页首页尾、撤销重做后恢复光标（`Outcome` 的 caret）。
- [x] 块类型、`/` 命令菜单、格式快捷键与格式菜单、#/@ 补全 @high #web #web-p1
  H1–H3、正文、待办、编号、引用、代码块、图片；⌘⌥0–8；`/`（含中文输入法的 `、`）菜单：块类型、颜色、高亮、数学、日期、链接、镜像、移动；⌘B ⌘I ⌘E ⌘M ⌘K ⌘⇧Y（`toggle_format`）；选中文字时的浮动格式菜单；`#` / `@` 补全。注意输入法组字期间不触发。
- [x] 选择模式、剪贴板与拖动排序 @medium #web #web-p1
  Esc 选整条，Shift-↑/↓ 与拖过多行扩展，批量缩进、移动、完成、删除；复制粘贴多行与 Markdown / 纯文本子树互转（对齐 `outline/clipboard.rs`）；拖动重排（`drop_place` / `drop_bullet`，含多选，原「拖动排序」待办）。
- [x] 镜像、链接到 bullet、反链、移动到… @medium #web #web-p1
  ⌘⌥M 镜像（两处同步编辑）；⌘⇧K 或 `[[` 链接到 bullet 或在 Home 新建页；页底反链；⌘⇧M 移动到已有 bullet 或 Home 新页。

## P2 导航与页面 · Pages

- [x] 导航：前进后退、⌘P 跳转、页内搜索、已存搜索、星标、隐藏已完成 @medium #web #web-p2
  鼠标侧键与 ⌘⌥← / ⌘⌥→ 前进后退并恢复搜索与滚动位置；⌘[ / ⌘] / ⌘⇧H；⌘P 跳转（星标、已存搜索、任意 bullet、无匹配时在 Home 新建页）；⌘F 搜索、⌘G / ⌘⇧G 跳匹配、保存搜索；⌘⇧S 星标；⌘O 隐藏已完成；页面标题行（zoom title）可编辑。
- [x] 日记、日历与废纸篓 @medium #web #web-p2
  ⌘⇧D 今天、前一天 / 后一天；⌘⇧C 日历（点日打开日记页，⌥点列出该日期的 bullet）；废纸篓页面（列出、恢复、30 天后清理）。
  2026-11-28 完成：日历弹窗按月浏览并标记已有日记；选择日期打开日记，⌥ 点击按 date:YYYY-MM-DD 搜索；⌘⇧D 打开今天、⌘⇧←/→ 切换相邻日记；⌘⇧C 打开日历；顶栏废纸篓可恢复条目，读取时清理 30 天前数据。cd web && npm run check && npm run build、cargo test -p flowie-doc --locked、scripts/wasm-check.sh 通过。补充 web/src/outline/rich.css 修复此次未提交 web 行渲染引用的缺失样式表。

## P3 文件与设置 · Files & Settings

- [x] 导入导出与 `.flowie` 分享包 @medium #web #web-p3
  文件选择器与拖入导入 OPML / Markdown / 文本（Workflowy 导出可用，可多选）；导出 OPML / Markdown / 纯文本（选中或整页）为下载文件；`.flowie` 包预览、Import a Copy / Update（三方合并，预览期间大纲变化时刷新对照）与导出（含附件）。⌘⇧I / ⌘⇧E。
  2026-11-29 完成：顶栏 ⇅ 与 ⌘⇧I（直接弹文件选择）/ ⌘⇧E 打开「导入与导出」；选择或拖入的文件放到当前页面末尾；导出当前页面（未在页面内时为主页）为 Markdown / 纯文本 / OPML / `.flowie`。分享包预览后按桌面逻辑导入（首次保留 ID，已导入过则为新 ID 副本）或更新（冲突逐条显示「你的 / 分享包」并选择），提交前若大纲已变则刷新对照并提示。未做：选中多条导出（web 暂无多选）、导出对话框的标题 / 描述 / 作者、分享包图片（wasm 无 `image_dir`，随 web:13 处理）。`flowie-wasm` 新增 `import_export_and_packages` 测试；`scripts/wasm-check.sh`、`npm run check`、`scripts/build-web.sh` 通过。
- [x] 图片：上传、粘贴、拖入，本地模式存图 @medium #web #web-p3
  含原「浏览器内上传图片」待办。`ImageDir` 在 wasm 上不能用 `std::fs`：本地模式改存 OPFS 或 SQLite blob，同步模式上传到 `/v1/blobs/` 并在 bullet 之前送出；离线时排队。
  2026-11-29 完成：图片文件存在 worker 的 OPFS `images/` 目录（按内容命名，同步访问句柄写入；无 OPFS 时放内存），Rust 只记 `blobs` 元数据（`stage_image` → `insert_images`，一次撤销，与桌面同样的插入位置：空 bullet 直接变图片，否则插在其后，否则页尾）。粘贴、拖到 bullet 上（插在其后）或拖到列表空白处（页尾）、斜杠菜单 Image 选择文件。同步：`next_saves` 的 body 先经 `save_images` 列出图片，HEAD 不在服务器就 PUT，再发 modify，失败则整批随退避重试（离线排队）；显示时本地没有就从服务器取，校验名字后存入 OPFS。分享包导出带图（`Package::export_with` 读调用方给的文件），导入前先把包里的图存好。未做：图片垃圾回收、点击放大预览、调整大小。`flowie-wasm` 新增 `images_are_staged_inserted_synced_and_packaged` 测试。
- [x] 设置页与教程大纲 @medium #web #web-p3
  通用（语言）、外观（主题、强调色、宽度）、快捷键（点选重绑、`+` 加键盘或鼠标侧键绑定、录制时 Backspace 删除，浏览器拦不住的组合键给替代键）、同步（见 web:3）、关于（版本、官网、GitHub、开源声明）；没有菜单栏，用顶栏菜单列出全部命令与快捷键；首次打开导入 `tutorial/<locale>.md`，帮助里可再加一份。
  2026-11-29 完成：`web/src/app/keymap.ts` 一张表（id、分组、标签、默认键与桌面一致，记法相同，`flowie.keys` 存覆盖），页面命令（`app/commands.ts`）、行内按键（RowText / FormatBar）、顶栏 ☰ 命令菜单、设置 → 快捷键、教程 `{{key:…}}` 都从这里取。快捷键页：搜索、点选重录、`+` 加键、鼠标侧键、录制时 Esc 取消 / Backspace 删除、冲突标红、单条与全部恢复默认；浏览器占用的组合（⌘N/T/W/Q、⌘⌥←/→、Ctrl+Tab、⌘⇧⌫ 等）拒录并提示，桌面默认被占用的给了替代键（前进后退 ⌃⌘←/→，废纸篓 ⌘⇧⌥T）。顺带补上 ⌘↵ 完成、⌘↑/↓ 折叠展开、⌘⇧↑/↓ 移动（原为 ⌘⌥↑/↓，改为对齐桌面）、⌘⇧⌫ 删除、⌘[ / ⌘] 、⌘⇧H、⌘F、⌘⇧S、⌘O、⌘⌥↑/↓、⌘⌥I 插图等。关于页：版本与提交（构建注入）、官网、GitHub（含 star）、开源声明（`scripts/build-web.sh` 用 cargo-about 生成 Rust 部分，`web/scripts/notices.mjs` 追加 npm 包）。教程：逻辑从 `flowie-app` 移到 `flowie_doc::tutorial`（桌面同用），web 首次打开空大纲时加到首页顶部（不进撤销），命令菜单「帮助 → Flowie 教程」加到末尾；首次同步若服务器已有数据，未改动的教程不上传（`discard_tutorial`）。`npm run check` 新增 `check-keys.mjs`（教程用到的键都在 keymap 里）。未做：教程里提到的菜单栏、MCP 等桌面专有内容仍按原文显示；未在 web 实现的命令（镜像、链接到、块类型切换等）只提供提示文字，不在列表里。
- [x] 虚拟滚动与增量渲染 @medium #web #web-p3 #perf
  替换现在的整页重绘：按行增量更新、只渲染可见行（对齐桌面 `heights` 的行高缓存），收到同步改动时不打断正在编辑的行，大纲上万行时滚动与输入不卡。
  2026-11-29 完成：超过 300 行的页面只画窗口上下 800px 内的行，其余用占位撑高；行高按 bullet（图片行另加图片名）测量后缓存，未画过的按 30px / 图片尺寸估算，二分查找可见范围；正在输入的行始终保留（不在范围内时放在占位旁的屏外位置）；`pendingFocus` 指向未画的行时先滚过去再聚焦。行组件已按字段 memo，刷新只重画变了的行。同步改动不再在输入时整体跳过（原来会一直不显示到下次操作），改为照常刷新，编辑中的行由 worker 暂存来自服务器的改动、RowText 不覆盖其文字。拖放的下方行深度改从 `rows` 取（长页面里 DOM 兄弟可能未画）。观察：`import_text` 随行数超线性增长（debug wasm 2k 行 1.3s、10k 行 31s；release 10k 行 1.7s），大文件导入可能需要单独排查；每次刷新仍是整页 JSON（release 1 万行约几十毫秒），按 `changed_ids` 局部取行留待需要时再做。
- [x] 官网链接与 GitHub stars @low #web #web-p3
  关于页与顶栏放官网链接和 GitHub 仓库 star 数（GitHub API，缓存，离线或失败时只显示链接不显示数字）。
  2026-11-29 完成（随 web:14）：`web/src/core/github.ts` 每 6 小时最多请求一次 GitHub API，结果存 localStorage，离线显示上次的数字，从未取到时只显示链接；顶栏与关于页都有。

## P4 发布 · Ship

- [x] 测试、CI、文档与静态托管 @medium #web #web-p4
  端到端测试（键盘编辑、输入法组字、同步、离线重开）；扩充 `scripts/wasm-check.sh`；CI 构建 web；更新 `docs/sync.md`、`docs/building.md`、`docs/usage.md` 的浏览器部分；确定静态托管地址（需 HTTPS，OPFS 要安全上下文）与 Service Worker 更新提示；核对浏览器兼容（Safari、Firefox、Chromium 的 OPFS sahpool）。
  2026-11-29 完成（f9e9823）：
  - **端到端与单测**：新增 Playwright 套件（`web/playwright.config.ts`、`web/e2e/`）：覆盖新大纲教程星标、键盘编辑（Enter / Tab / Shift-Tab / `/` 块类型 / 完成 / 撤销，含 `caret.ts` 焦点切换期间的按键暂存重放）、输入法组字（CDP IME）、快捷键重绑（`useLayoutEffect` 修复录制竞态）、OPFS 重载与 Service Worker 离线重开、以及 `/flowie/app/` 子路径纯静态站点与 `flowie-server` 之间的跨源实时同步与未改动教程自动丢弃。`crates/flowie-wasm/tests/node.rs` 扩充 `set_kind` 与冲突副本（`lost` / `restore_lost`）共 13 项测试。
  - **静态托管与跨源同步**：`pages.yml` 构建 `web/dist` 并发布至 `https://wesleyel.github.io/flowie/app/`（官网导航、平台卡片、下载页、页脚及中英文 README 顶部均加醒目入口）；产物用相对路径（`base: "./"`、`sw.js` 修正 `.wasm` MIME、后台安装新版本后底部弹 `UpdateToast` 提示手动重载），可部署于任意 HTTPS 静态站点根或子路径，也可继续由 `flowie-server serve --web web/dist` 托管（开启同步时若同源 `/v1/health` 可用则自动填入当前站点）。`flowie-server` 的 `/v1/*` 新增 CORS 头与 `OPTIONS` 预检响应（`Authorization: Bearer` 鉴权无 Cookie），支持任意静态源跨源同步。
  - **收尾巡检修复**：启动时申请 `navigator.storage.persist()` 并在「设置 → 通用」显示持久化状态与 Safari 7 天导出提醒（web:3 补齐）；修复 `startOver` 未清空重建 `flowie.sqlite` 及首次同步前未拍 `before-sync` 快照（先 `opfs_reserve` 扩容槽位）；补齐 `flowie_doc::api::Outline::set_kind`、wasm 绑定与 `/`（含中文 `、`）块类型切换及样式；顶栏补官网链接（web:16）。
  - **浏览器兼容核对**：`sqlite-wasm-vfs` sahpool 在 Chromium 108+、Firefox 111+、Safari 16.4+ 的 Dedicated Worker 中均可用；Chromium 与 WebKit（持久化上下文）E2E 全绿，Safari 无痕窗口（Playwright WebKit 默认非持久上下文）OPFS 不可用时自动退回内存模式并在顶栏提示。
  - **CI 与文档**：`ci.yml` 的 `web` 任务串跑 `scripts/wasm-check.sh`、`scripts/build-web.sh` 与 Chromium `npm run e2e`；更新 `docs/sync.md`、`docs/building.md`、`docs/usage.md`、`docs/workspace.md`。

## 已完成 · Done
