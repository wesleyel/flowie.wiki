# 桌面端、Linux 与用户反馈 TODO

## 待办 · Next

- [x] 排查展开或删除大文档后内存不回落 (#18) @medium #feedback
  已建大文档时间/内存基准（`071312d`），撤销部分已优化（`171d218`、`92b3d2c`）；剩余工作：分别测量撤销栈、`Tree` 与界面排版缓存占用，评估是否按字节限制撤销栈或大导入后清栈。详见 [Feedback](Feedback)。
- [x] 修复超长备注无法滚动 (#19) @medium #feedback
  大型 Markdown 导入解析已修（`68d7ef3`）；剩余界面 bug：超长备注点开后在节点内和视口内都无法滚动。详见 [Feedback](Feedback)。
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

- [x] Linux 预览版实现、打包与 Ubuntu ARM64 验收（2026-11-26） #linux
  完成 Wayland 客户端装饰兜底、MCP socket 迁至 `$XDG_RUNTIME_DIR`、IBus 中文组字验证、tar.gz 与 AppImage 打包（含 `.desktop` 与 `.flowie` MIME）；Ubuntu 24.04 ARM64 预览验收通过（见 [Linux](Linux)）。
- [x] 社区反馈（Discussion #7）已修复与已处理项汇总（2026-11-26，基线 `70de32d`） #feedback
  - 代码块粘贴多行被拆成多节点（[#11](https://github.com/wesleyel/flowie/issues/11)，`aa51d05`）
  - 搜索过滤后复制/剪切/删除带上隐藏子节点（[#12](https://github.com/wesleyel/flowie/issues/12)，`9ed3107`）
  - 视口最后一行回车新行未滚入可见区（[#13](https://github.com/wesleyel/flowie/issues/13)，`7f39199`，未界面实测）
  - 正文 `Paragraph` 回车变回 `Bullet`（[#14](https://github.com/wesleyel/flowie/issues/14)，`d572fcb`）
  - 中文顿号 `、` 唤起斜杠菜单（[#15](https://github.com/wesleyel/flowie/issues/15)，`70ee5e8`）
  - 超大文档滚动条跳动：先以估计平均行高预填（[#16](https://github.com/wesleyel/flowie/issues/16)，`5c91efc`），随后补齐全行高度映射滚动条与增量同步（`4fce593`、`50ed36a`、`6f9e7f3`）
  - 清空回收站后执行 `VACUUM` 回收体积（[#17](https://github.com/wesleyel/flowie/issues/17)，`8ad52e3`）
  - 大文档导入撤销栈内存优化（[#18](https://github.com/wesleyel/flowie/issues/18) 撤销部分，`171d218`）
  - 大型 Markdown H4–H6 与标题下段落误入备注（[#19](https://github.com/wesleyel/flowie/issues/19) 导入部分，`68d7ef3`）
  - 内容区最大宽度三档设置与快捷键（`88475db`）
  - Windows README 说明保持简洁不写内存细节（已核对关闭）
- [x] Windows / Linux 系统托盘与关闭窗口行为 #desktop
  支持关闭窗口选择隐藏到托盘/直接退出并记住偏好，无托盘自动降级（`4f8b4f8`、`bb44d41`、`72f7801`，见 [System-Tray](System-Tray)）。
- [x] 页面标题滚动收起（类 Apple 大标题） #desktop
  大标题随滚动收起为两行吸顶面包屑（`9d4ded6`，见 [Large-Title-Collapse](Large-Title-Collapse)）。
- [x] Agent MCP 批量操作 #desktop
  新增原子 `batch` 工具及多 `ids` 支持（`bec40e2`，见 [MCP-Batch](MCP-Batch)）。
