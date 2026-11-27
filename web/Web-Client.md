# 浏览器端（M4）

目标：提供可离线使用、对接自建服务器的浏览器预览版，复用同一份 Rust 核心与 SQLite schema。待办与已完成记录见 [TODO-web](TODO-web)。

## 架构选择

- **原生 TypeScript 界面（`web/src`）+ wasm 核心（`crates/flowie-wasm`）**，放弃 `gpui-pre-web`（canvas 渲染无无障碍、缺文件选择器与富剪贴板、需 `SharedArrayBuffer` 与 COOP/COEP、`flowie-app` 桌面依赖过多）。
- **核心与存储**：`flowie-wasm` 运行在 Web Worker 中，加载 `flowie-core`（开 `store`、关 `writer-thread`，改用 inline writer）+ `flowie-sync` + `flowie-doc`（去 `native` feature）。SQLite 通过 `sqlite-wasm-rs` + `sqlite-wasm-vfs` sahpool 持久化在 **OPFS**，与桌面共用同一份 schema（不另做 IndexedDB）。
- **同步与部署**：仅对接自建服务器（Worker 内 `fetch` driver），由 `flowie-server serve --web web` 托管静态资源，HTTPS 交给反向代理（见仓库 `docs/sync.md`）。
- **构建与检查**：`scripts/build-web.sh`（wasm 静态库需 rustup llvm-tools 的 `llvm-ar`）、`scripts/wasm-check.sh`（Node 下跑 wasm 测试）。

## 现状与剩余范围

- **已实现**：双向实时同步、OPFS 离线持久化、页面缩放与地址栏历史、面包屑、折叠、桌面一致的键盘操作（Enter / Tab / Shift-Tab / Backspace / 方向键）、搜索、星标、今天日记、撤销、图片显示、Service Worker 离线缓存与 Web Manifest。
- **尚未实现**：浏览器内上传图片、备注编辑、拖动排序（见 [TODO-web](TODO-web)）。
