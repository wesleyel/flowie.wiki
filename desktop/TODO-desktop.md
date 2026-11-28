# 桌面端、Linux 与用户反馈 TODO

## 待办 · Next

- [ ] 修复 Linux X11/Openbox 下永久删除确认框英文风险说明裁切 @low #linux
  Ubuntu 预览验收发现的已知问题，取消/确认功能正常，不阻塞发布（见 [Linux](Linux)）。
- [ ] 修复 Linux AppImage 缺少 libxkbcommon-x11 动态库 @low #linux
  AppImageHub 自动检测暴露 `libxkbcommon-x11.so.0` 缺失，无需专门发版，随下次桌面发版顺手修；文件名含 `-linux-` 的 Warning 为保持与 `release.yml`、`release-notes.sh` 及官网下载链路命名统一明确不改。
  原因：`scripts/bundle-linux.sh` 当前未打入任何动态库；`fontconfig`、`freetype`、`wayland-client`、`X11-xcb` 均属 AppImage 官方 excludelist，但 `libxkbcommon`、`libxkbcommon-x11`（及依赖 `libxcb-xkb`）不在基础库列表中，Debian/Ubuntu 轻量 X11 环境（i3 / Openbox / XFCE 等）可能未装独立拆包的 `libxkbcommon-x11-0`。
  做法：`scripts/linux-deps.sh` 的 `package` 模式补装 `patchelf`；`scripts/bundle-linux.sh` 构建 AppDir 时将构建机上的 `libxkbcommon.so.0*`、`libxkbcommon-x11.so.0*`、`libxcb-xkb.so.1*` 拷入 `$APPDIR/usr/lib/`，并对 `$APPDIR/usr/bin/flowie` 执行 `patchelf --set-rpath '$ORIGIN/../lib'`（不用 `linuxdeploy`，也不改 `AppRun` 设 `LD_LIBRARY_PATH`，避免污染子进程且不影响 `app/platform.rs` 通过 `APPIMAGE`/`APPDIR` 解析路径）。

## 长期 · Later

- [ ] 反链条目优化：行内样式、隐藏当前页链接、长条目默认 3 行折叠 @low #backlink
  详见 [Backlink-Entries](Backlink-Entries)：底部引用来源（`outline/rows.rs:120`）与引用弹窗（`overlays/popover.rs:242`）当前经 `markup::plain_text` 去掉了行内样式。
- [ ] 全局快捷键呼出 Quick Capture 小窗（直接记入今天日记） @low #feedback
  社区功能许愿（Discussion #7），按规则记录待排期，未明确要求前不实现。
- [ ] Linux 后续桌面环境与输入法兼容性覆盖 @low #linux
  待补覆盖：KDE、fcitx5、X11 XIM、原生 GPU 与分数缩放、缺 xdg-desktop-portal 路径（见 [Linux](Linux)）。
- [ ] MCP `agent/tools.rs` 按需迁移调用 `flowie-doc` Op（R2） @low #refactor
  不阻塞任何里程碑，按需重构（见 [iOS §3.2](iOS-Cross-Platform)）。

## 已完成 · Done
