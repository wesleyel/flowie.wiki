# 排期与发布 TODO

## 进行中 · Now

- [ ] Mac App Store 正式版上架（由维护者明确确认后执行） @medium #release #manual
  在维护者明确确认之前，不增加 App Store build ID、不上传、不送审，也不自动上架。
  带 CloudKit 的 Mac App Store 版同时是 iOS v1 的发布门槛（见 [Release-Plan](Release-Plan) §3.11、[iOS §8](iOS-Cross-Platform)）。
- [x] 截图脚本提速 @medium #tooling
  只做时间优化，不做无头截图。计划与实测见 [Screenshot-Speed](Screenshot-Speed)。
  - [x] macOS：shot.idle 按动画结束截图，去掉固定等待
    见 [Screenshot-Speed](Screenshot-Speed) §2.1。
  - [x] iOS：少截帧（3 帧稳定、无光标不补拍）、相同构建不重装
    见 [Screenshot-Speed](Screenshot-Speed) §2.2。
  - [x] iOS：每个设备 × 语言一台模拟器，并行截
    见 [Screenshot-Speed](Screenshot-Speed) §2.3。
- [x] 官网改版：现代化首页（全平台、定价、GitHub Star、iCloud 同步） @medium #website
  按设计系统 https://claude.ai/artifact/Levn6g7FqkZR4ixoQyrfVD 实现 website/：Hero 设备组合、全平台卡片、功能 bento、定价（Mac/iOS 同价 $4.99 早鸟，成熟后 $9.99；App Store 版含 iCloud 同步）、GitHub Star、FAQ、页脚；下载/隐私/条款页同步换样式。

## 已完成 · Done

- [x] M0 1.0.0 桌面三端验收结案（2026-11-26） #m0 #release
  [PR #10](https://github.com/wesleyel/flowie/pull/10) [CI](https://github.com/wesleyel/flowie/actions/runs/45779682788) 通过，三端独立测试库验收结案，`BASELINE` 冻结为 5、`MIGRATIONS` 保持为空：
  - macOS（Apple Silicon 实机）：首启教程、编辑排序、确定性日记、星标、软删除与恢复、撤销/重做、重启持久化、永久删除取消/确认、过新库横幅不插教程、旧 RC 库保留原数据。未覆盖中文输入法、拖拽及文件对话框。
  - Windows 11 ARM64（UTM 运行 x64，CI 包 `711bc26`）：GUI 启动正常（DirectX 着色器崩溃不再复现）、首启教程、MCP 命名管道、编辑/嵌套/排序、日记、软删除与重启持久化通过；原生 Windows ARM64 不在 1.0 范围。
  - Ubuntu 24.04 LTS ARM64（UTM，`ebee55c`）：tar.gz 与 AppImage 启动、教程、编辑排序、日记星标、废纸篓、重启、过新库保护、MCP 读写、嵌套 GNOME Wayland 窗口按钮与 IBus 组字上屏通过。
- [x] 1.0.0 合并、GitHub Release 与 Homebrew 发布（2026-11-26） #m0 #release
  PR #10 [最终 CI](https://github.com/wesleyel/flowie/actions/runs/45786047957) 通过并合并到 `main`（`6fb0dbe`），官网已从 `main` 部署。
  推送 `v1.0.0` 标签由[发布工作流](https://github.com/wesleyel/flowie/actions/runs/45788358082)在三端包与冒烟测试通过后公开 GitHub Release 并更新 Homebrew（Homebrew 跟随最新已发布版本，含 RC）。
- [x] 1.0.1 发布与长文档滚动/性能/格式兼容加固（2026-11-26–27） #release
  发布 `v1.0.1`（`ef4cfc4`）：补齐长文档全行高度映射滚动条（`4fce593`、`50ed36a`、`6f9e7f3`）、大子树无动画折叠（`0c18515`）、大纲性能与内存基准（`071312d`）、数据库格式快照与 `min_reader` 兼容性 CI 检查（`035a6df`、`0203ce9`、`2fedd46`、`3627bca`、`1ffc0b9`）及 App Store 开源声明 `CDLA-Permissive-2.0` 修复（`703c15c`）。
