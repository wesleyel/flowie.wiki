# Linux 版（预览）

状态：草案（2026-11-26，见[下一阶段排期](release-plan.md)）。

目标：发布 Linux 本地版，标为「预览」。这件事和数据层完全解耦，可以插在 1.0 和同步开发的空档里做，比如等审核、等 CloudKit 配置的时候。自建同步（1.1）上线那天，Linux 自动就能同步。iCloud 在 Linux 上不提供，因为 CloudKit Web 不做。

## 现状

CI 已经在 Linux 上构建（`.github/workflows/ci.yml` 的 `check-linux`），但还没有打包发布。「最容易」只对一半：编译没问题，窗口和桌面集成还有几处必须补。

## 要做的事

| 项 | 问题 | 处理 |
|---|---|---|
| **窗口装饰（发布前提）** | `gpui-pre-linux` 在 Wayland 上默认用客户端装饰（`wayland/window.rs:626`）。GNOME 不提供服务端装饰，而 Flowie 没有处理 decorations，也没有调用 `start_window_move`。结果是在 GNOME（Ubuntu 默认桌面）上，窗口没有标题栏、拖不动、关不掉 | 先在 `WindowOptions` 里请求服务端装饰（SSD），KDE、sway、Hyprland 会提供。GNOME 退回客户端装饰：用现有的窗内菜单栏（`MENU_BAR_IN_WINDOW`）做拖动区，调 `start_window_move`；用 `WindowControlArea` 做关闭、最大化、最小化三个按钮，支持双击最大化；用 `client_inset` 做缩放边缘。大约 200 行。GPUI 只提供这些基础件，没有现成的标题栏组件。XWayland 只作为环境变量开关兜底，不设为默认，因为分数缩放下会发糊 |
| MCP socket | `agent/ipc.rs` 在没有沙盒时把 socket 写死在 `/tmp` | 改用 `$XDG_RUNTIME_DIR`，取不到时再退回 `/tmp` |
| 输入法 | README 链接了 LINUX DO 社区，中文用户是主力 | GPUI 支持 Wayland text-input-v3 和 X11 XIM。冒烟测试矩阵：fcitx5、ibus × Wayland、X11。有问题就写进已知问题 |
| 文件对话框 | 走 xdg-desktop-portal（ashpd） | 没装 portal 的 i3、sway 上，导入、导出、插入图片会失败，要给出错误提示 |
| 字体 | `.SystemUIFont` 和 `monospace` 交给 fontconfig 解析 | 中日韩字形依赖系统装了 Noto CJK，写进说明 |
| 渲染 | wgpu（Vulkan / GLES） | 在虚拟机和老显卡上实测 |
| 打包 | — | tar.gz 加 AppImage。`.desktop` 文件命名为 `flowie.spokey.cn.desktop`，和代码里的 app_id 一致，Wayland 才能对上图标。附 hicolor 图标和 `.flowie` 的 MIME 定义。在较老的 glibc 上构建。`release.yml` 加一个 job |
| 窗口位置 | Wayland 不允许客户端设置窗口位置 | 确认 `window_place` 恢复位置失败时不报错即可 |

## 不做

- Flatpak：它会把数据目录重定向到 `~/.var/app`，还要另外验证 MCP socket 能否和宿主共享。等有需求再做。
- deb、rpm。
- 官方的 AUR 包，交给社区维护。
- 官方支持承诺。Linux 是三级平台（[排期 §3](release-plan.md)），预览版靠社区反馈。

## 工作量与验收

- 工作量：1 到 2 人周。
- 验收：在 GNOME（Wayland）和 KDE 上，窗口都能拖动、缩放、关闭；fcitx5 能输入中文；MCP 能连上；AppImage 在一台干净的 Ubuntu LTS 上能直接运行。
- 文档：README、官网、`llms.txt` 只加 Linux 的下载入口和「预览」标注，不写 Linux 的 UX 细节。
