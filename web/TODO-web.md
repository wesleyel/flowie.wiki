# 浏览器端 TODO

## 待办 · Next

- [ ] 浏览器内上传图片 @medium #m4 #web
  当前已支持显示同步过来的图片（`f000c5b`），尚未支持在浏览器端上传新图片到自建服务器。

- [ ] 浏览器内备注编辑 @medium #m4 #web
  补齐节点备注查看与编辑交互。

- [ ] 浏览器内拖动排序 @low #m4 #web
  补齐浏览器大纲拖拽重排，与桌面结构操作对齐。

## 已完成 · Done

- [x] M4 第一步：wasm 核心与 `sqlite-wasm-rs` 联调验证（2026-11-27） #m4 #web
  验证 rusqlite 0.43 通过 `sqlite-wasm-rs` 在 `wasm32` 可用（构建需 rustup llvm-tools 的 `llvm-ar`）；`flowie-core` 无 `writer-thread` 时切为逐条 inline writer，`flowie-doc` 拆分 `native` feature（`35d9abf`）；`flowie-wasm` + `web/` + `flowie-server serve --web` 在内置浏览器与桌面双向实时同步验证通过（`5c635e2`）。

- [x] M4 Web Worker 与 OPFS 持久化（2026-11-27） #m4 #web
  大纲与同步迁入 Web Worker，SQLite 经 `sqlite-wasm-vfs` sahpool 持久化至 OPFS（`5810631`），实测断开服务器刷新页面数据仍在。

- [x] M4 TypeScript 界面与桌面一致键盘交互（2026-11-27） #m4 #web
  页面、Worker 与 fetch driver 迁至 `web/src` 按 `wasm-bindgen` 类型检查（`1156a6f`）；支持页面缩放与地址栏后退、面包屑、折叠及 Enter / Tab / Shift-Tab / Backspace / 方向键。

- [x] M4 搜索、星标、日记、撤销、图片显示与离线 PWA 缓存（2026-11-27） #m4 #web
  补齐搜索、星标、今天日记与撤销（`3073351`）、图片显示（`f000c5b`）、Service Worker 与 Web Manifest（`741b9da`）；无头 Chrome 实测停服后可离线打开 OPFS 大纲。
