# 浏览器端（M4）

目标：提供可离线使用的浏览器版，复用同一份 Rust 核心与 SQLite schema，功能对齐 macOS 版（见 §3）。待办与已完成记录见 [TODO-web](TODO-web)。

## 1. 架构选择

- **原生 TypeScript 界面（`web/src`）+ wasm 核心（`crates/flowie-wasm`）**，放弃 `gpui-pre-web`（canvas 渲染无无障碍、缺文件选择器与富剪贴板、需 `SharedArrayBuffer` 与 COOP/COEP、`flowie-app` 桌面依赖过多）。
- **核心与存储**：`flowie-wasm` 运行在 Web Worker 中，加载 `flowie-core`（开 `store`、关 `writer-thread`，改用 inline writer）+ `flowie-sync` + `flowie-doc`（去 `native` feature）。SQLite 通过 `sqlite-wasm-rs` + `sqlite-wasm-vfs` sahpool 持久化在 **OPFS**，与桌面共用同一份 schema（不另做 IndexedDB）。
- **同步与部署**：本地优先、同步可选；构建产物 `web/dist`（`base: "./"`）自动随 `pages.yml` 部署到 `https://wesleyel.github.io/flowie/app/`，也可放到任意 HTTPS 静态站点（根路径或子路径）或由 `flowie-server serve --web web/dist` 托管。`flowie-server` 在 `/v1/*` 返回 CORS 头（`Authorization: Bearer` 令牌鉴权，无 Cookie），静态托管端可直接跨源同步（见仓库 `docs/sync.md`）。
- **构建与检查**：`scripts/build-web.sh`（wasm 静态库需 rustup llvm-tools 的 `llvm-ar`）、`scripts/wasm-check.sh`（Node 下跑 wasm 测试）、`cd web && npm run e2e`（Playwright 端到端测试，`FLOWIE_E2E_ALL=1` 额外跑 Firefox 与 WebKit）。

## 2. 现状（2026-11-28）

- **已实现**（`web/src` 约 500 行 TS，`flowie-wasm` 约 280 行）：双向实时同步、OPFS 离线持久化、页面缩放与地址栏历史、面包屑、折叠、Enter / Tab / Shift-Tab / 空行 Backspace / 上下方向键、搜索（桌面语法）、星标、今天日记、撤销重做、图片显示（只从服务器取）、Service Worker 离线缓存与 Web Manifest。
- **差距**：行是纯文本 `contenteditable`（不渲染 markup、Enter 不在光标处拆分、Backspace 不合并）、没有块类型、备注、选择模式、拖动、镜像、链接与反链、跳转面板、日历、废纸篓、导入导出、设置、i18n、主题；每次改动整页重绘；没有 token 就不能用。
- **可复用**：`flowie-ffi` 的 `Outline` 已有 iOS 所需的完整接口（`page_packed`、`enter`、`backspace_at_start`、`toggle_format`、`markup`、`move_to`、`drop_bullet`、`backlinks`、`quick_find`、`link`、`trashed`/`restore`、`journal_*`、`saved_searches`、`expand_to_level`、`hide_completed`…），且偏移已是 UTF-16（与 JS 字符串一致）。`flowie-wasm` 现在另写了一份精简版。

## 3. 对齐 macOS（2026-11-28 决定）

### 3.1 决定

1. **本地优先，同步可选**：不填 token 也能用，大纲只存在浏览器 OPFS；设置 → 同步里再开自建服务器（默认地址为当前站点）。因此可以纯静态托管，也继续可由 `flowie-server --web` 托管。
2. **引入轻量前端框架**：界面要长到接近桌面版规模，改用组件化写法，配打包工具（建议 Preact + Signals + Vite，开工前在 web:1 定稿）。
3. **一份接口，两端绑定**：把 `flowie-ffi` 里与平台无关的 `Outline` 门面下沉到 `flowie-doc`（如 `flowie_doc::api`），`flowie-ffi`（UniFFI）与 `flowie-wasm`（wasm-bindgen）都只做薄绑定，避免 iOS 与浏览器两套编辑逻辑走偏（wiki: iOS-Cross-Platform §3）。
4. **快捷键与桌面一致**，浏览器拦不住的组合键（⌘W / ⌘T / ⌘N / ⌘Q 等）给替代键，设置 → 快捷键里照样可改。
5. **新增**：关于页与顶栏放官网链接和 GitHub 仓库 star 数（离线或请求失败时不显示数字）。

### 3.2 不做

- Agent / MCP（浏览器跑不了 stdio；经服务器中转又与「服务器只存不读」冲突）。
- iCloud 同步（需 CloudKit JS + Web 版 Apple ID 登录，等于再写一个后端）。
- 快速捕获、全局快捷键、系统托盘。
- What's New 页面（Web 随部署更新，不按版本弹说明）。
- 自动更新、App Store 相关（由 Service Worker 更新代替）。

### 3.3 功能对照

| macOS 功能 | Web 现状 | 任务 |
|---|---|---|
| 共享接口、框架与打包 | 精简接口、无框架 | web:1、web:2 |
| 本地模式、同步设置、冲突副本、从服务器重来 | 必须连服务器 | web:3 |
| i18n（复用 `locales/*.json`）、主题、强调色、内容宽度 | 无 | web:4 |
| markup 渲染（加粗…颜色、链接、#tag、@mention、日期、数学） | 纯文本 | web:5 |
| Enter 拆分 / Backspace 合并 / 备注 / ⌘Enter / 折叠与层级 / 移动 / 删除 | 部分 | web:6 |
| 块类型、`/` 命令菜单、行内格式快捷键与格式菜单、#/@ 补全 | 无 | web:7 |
| 选择模式、剪贴板（多行 Markdown 互转）、拖动排序 | 无 | web:8 |
| 镜像、链接到 bullet、`[[`、反链、移动到… | 无 | web:9 |
| 前进后退（恢复搜索与滚动）、⌘P 跳转、页内搜索与 ⌘G、已存搜索、星标、隐藏已完成 | 部分 | web:10 |
| 日记前后一天、日历、废纸篓 | 只有今天 | web:11 |
| 导入 OPML / Markdown / 文本、导出、`.flowie` 分享包 | 无 | web:12 |
| 图片上传、粘贴、拖入，本地模式存图 | 只显示服务器上的图 | web:13 |
| 设置页（通用、外观、快捷键、同步、关于）、教程大纲 | 无 | web:14 |
| 虚拟滚动与增量渲染 | 整页重绘 | web:15 |
| 官网与 GitHub stars | 无 | web:16 |
| 端到端测试、CI、文档、静态托管 | 部分 | web:17 |

### 3.4 技术要点

- `ImageDir` 用 `std::fs`，在 `wasm32-unknown-unknown` 上不能写：本地模式的图片要换成 OPFS（经 JS）或 SQLite 里的 blob 存储，同步模式继续走服务器 `/v1/blobs/`。
- 数学：桌面用 `flowie-math`（RaTeX + GPUI 绘制），Web 直接用 KaTeX JS，语法相同。
- 编辑行显示源码、其余行渲染 markup，与桌面「只在正在编辑的 bullet 上显示标记符」一致，避免在 `contenteditable` 里维护富文本 DOM。
- `Outline::open` 现在要在打开时给 `remote`：改成运行中可开关同步、可换服务器。
- OPFS 需要安全上下文（HTTPS 或 localhost）；sahpool 不需要 `SharedArrayBuffer`，不必配 COOP/COEP。
